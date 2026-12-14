---
layout: post
title: "Polyglot Fintech Part 2: Coroutines, Asynchronous I/O & Actor Models"
description: "High-throughput asynchronous I/O across Python 3.14+, Ruby 3.4+, Java 26+, and Rust 1.85+: Comparing asyncio TaskGroups, Ruby Fibers, Java Loom, and Tokio Actors in banking aggregators."
date: 2026-09-11 10:00:00 -0500
image: '/images/coroutines-async-actors.svg'
image_caption: 'One aggregator, 50 bank APIs, 10 in flight: asyncio, fibers, virtual threads and Tokio tasks'
tags: [Technologies, Fintech, Polyglot, Concurrency, AsyncIO, ActorModel, Architecture]
---

In modern financial infrastructure, high I/O throughput is paramount. Consider an Open Banking Aggregator (like Plaid, Yodlee, or MX): when a retail user links their financial profile, your backend must query 50 separate upstream banking institutions concurrently—retrieving checking accounts, credit cards, mortgages, and investment balances over slow, rate-limited HTTP APIs.

Allocating a dedicated operating system thread for each slow network socket wastes megabytes of RAM and quickly exhausts OS thread limits. To scale to tens of thousands of simultaneous aggregations, modern runtimes leverage **cooperative multitasking**, **fibers**, **virtual threads**, and the **actor model**.

In this article, we evaluate how **Python 3.14+**, **Ruby 3.4+**, **Java 26+**, and **Rust 1.85+ (Tokio)** handle high-concurrency asynchronous I/O and isolated state.

---

## Architecture: Event Loops vs Fibers vs Virtual Threads vs Tokio

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              ASYNC RUNTIME PROFILES (2026)                             │
├──────────────────┬───────────────────┬─────────────────────────────────┬───────────────┤
│ Python 3.14+     │ Ruby 3.4+         │ Java 26+                        │ Rust 1.85+    │
├──────────────────┼───────────────────┼─────────────────────────────────┼───────────────┤
│ • Event Loop     │ • Fiber Scheduler │ • Project Loom Schedulers       │ • Tokio       │
│ • async / await  │ • Async Gem /     │ • Uncolored Synchronous Code    │   Multi-thread│
│   (Colored code) │   Falcon server   │ • Virtual Threads unmount       │   Work-Steal  │
│ • TaskGroups     │ • Cooperative     │   from carrier threads on I/O   │ • async/await │
│ • Single-thread  │   lightweight     │ • 1,000,000+ threads in memory  │ • Zero-cost   │
│   cooperative    │   execution units │ • Native non-blocking I/O       │   state mach. │
└──────────────────┴───────────────────┴─────────────────────────────────┴───────────────┘
```

1. **Python 3.14+ (`asyncio` & TaskGroups)**:
   Python uses an explicit event loop (`epoll`/`kqueue`). Functions that perform I/O must be declared `async def` and awaited with `await`. Since Python 3.11, `asyncio.TaskGroup` provides structured concurrency out of the box: if one bank call throws an unhandled network error, all other in-flight bank requests in the group are immediately cancelled. (We covered this scope model for the thread-versus-async comparison in [Part 1b](/blog/polyglot-fintech-part-1b-structured-concurrency/).)
2. **Ruby 3.4+ (Fibers & `Async` Gem)**:
   Ruby supports **Fibers**—lightweight execution units whose scheduling can be cooperative or managed by a fiber scheduler. Using the `Async` gem (the engine powering the high-performance Falcon web server), Ruby achieves asynchronous I/O **without** syntax changes. Standard network calls automatically suspend the fiber and hand control back to the event loop.
3. **Java 26+ (Project Loom & Virtual Threads)**:
   Java took a fundamentally different architectural path: **it rejected the `async`/`await` paradigm**. Instead, the JVM's runtime rewrites blocking system calls (`Socket.read()`, `HttpClient.send()`) at the bytecode level. When a Virtual Thread waits for a network packet, the JVM unmounts it from its carrier OS thread and parks it in memory (~1KB footprint). When data arrives, the carrier thread resumes execution.
4. **Rust 1.85+ (Tokio & Zero-Cost Futures)**:
   In Rust, async functions compile down to **state machines with zero heap allocation overhead**. The **Tokio** runtime runs a multi-threaded work-stealing scheduler where tasks are scheduled cooperatively across CPU cores. Rust gives you the throughput of an event loop with the multi-core utilization of thread pools and the compile-time safety of the borrow checker.

---

## Fintech Code Benchmark: Multi-Bank Account Aggregator

We need to fetch financial account balances from 50 upstream institutional banking APIs concurrently, limiting outbound concurrent connections to 10 to avoid triggering bank rate limits.

### 1. Python 3.14+ (Asyncio + TaskGroup / gather + Semaphore)

```python
# python/bank_aggregator.py
import asyncio
import httpx
from decimal import Decimal
from dataclasses import dataclass

@dataclass(frozen=True)
class InstitutionAccount:
    bank_id: str
    account_type: str
    balance: Decimal

class OpenBankingAggregator:
    def __init__(self, max_concurrent: int = 10):
        self.semaphore = asyncio.Semaphore(max_concurrent)

    async def fetch_bank_feed(
        self, client: httpx.AsyncClient, bank_id: str
    ) -> list[InstitutionAccount]:
        async with self.semaphore:
            url = f"https://api.upstream-bank.com/v1/{bank_id}/accounts"
            response = await client.get(url, timeout=5.0)
            response.raise_for_status()
            data = response.json()
            
            return [
                InstitutionAccount(
                    bank_id=bank_id,
                    account_type=item["type"],
                    balance=Decimal(str(item["balance"]))
                )
                for item in data["accounts"]
            ]

    async def aggregate_all_institutions(
        self, bank_ids: list[str]
    ) -> list[InstitutionAccount]:
        results: list[InstitutionAccount] = []
        async with httpx.AsyncClient() as client:
            async with asyncio.TaskGroup() as tg:
                tasks = [
                    tg.create_task(self.fetch_bank_feed(client, b_id))
                    for b_id in bank_ids
                ]
            for t in tasks:
                results.extend(t.result())
        return results
```

**How `TaskGroup` behaves here:**

* **Fail-fast by default.** If any one of the 50 fetches raises, the group cancels the other in-flight requests, waits for them, and raises an `ExceptionGroup` (handle it with `except*`). That is right for an all-or-nothing operation such as verifying a payment.
* **An aggregator usually wants partial results.** A single failing bank should not discard the other 49. The `gather` version below does exactly that.
* **Bound the whole scope.** Wrap the group in `async with asyncio.timeout(10.0):` so a slow upstream cannot hold the request open. Cancellation reaches every task at its next `await`.
* **The semaphore and the group do different jobs.** The `TaskGroup` owns task *lifetime* (nothing outlives the scope), while the `Semaphore` limits how many tasks do I/O at once.

#### 1b. Partial Results: `asyncio.gather(return_exceptions=True)`

For a feed that should show whichever banks answered, `gather` with `return_exceptions=True` is a better fit. Failures come back as values, in input order, instead of cancelling the other requests:

```python
# python/bank_aggregator_partial.py
@dataclass(frozen=True)
class AggregatedFeed:
    accounts: list[InstitutionAccount]
    failed_banks: dict[str, str]  # bank_id -> reason, so the UI can show "Bank X unavailable"

class PartialAggregator(OpenBankingAggregator):
    async def aggregate_available_institutions(
        self, bank_ids: list[str]
    ) -> AggregatedFeed:
        async with httpx.AsyncClient() as client:
            outcomes = await asyncio.gather(
                *(self.fetch_bank_feed(client, b_id) for b_id in bank_ids),
                return_exceptions=True,
            )

        accounts: list[InstitutionAccount] = []
        failed: dict[str, str] = {}
        for bank_id, outcome in zip(bank_ids, outcomes):  # gather preserves input order
            if isinstance(outcome, Exception):
                failed[bank_id] = f"{type(outcome).__name__}: {outcome}"
            else:
                accounts.extend(outcome)
        return AggregatedFeed(accounts, failed)
```

Why this works for an aggregator:

* **One bad bank doesn't sink the feed.** A 500, a timeout or a malformed payload from one institution ends up in `failed_banks`, and the other 49 are still returned.
* **Order is preserved.** Results line up with `bank_ids`, so each failure can be attributed to its bank without extra bookkeeping.
* **Each call is already bounded.** The per-request `timeout=5.0` stops a slow bank from stalling the rest. Avoid wrapping the whole `gather` in `asyncio.wait_for`, because its cancellation would also discard the banks that had already answered.

The trade-off is that `gather` is not a structured scope. Failures are handled only because you opted in with `return_exceptions=True`, and an unexpected bug inside a task is reported as just another failed bank unless you check for it. Pick `TaskGroup` when any failure should abort the whole operation, and `gather` when partial results are the product.

---

### 2. Ruby 3.4+ (Fibers + `Async` Gem + Barrier)

```ruby
# ruby/bank_aggregator.rb
require 'async'
require 'async/semaphore'
require 'async/barrier'
require 'net/http'
require 'json'
require 'bigdecimal'
require 'bigdecimal/util'

InstitutionAccount = Struct.new(:bank_id, :account_type, :balance, keyword_init: true)

class OpenBankingAggregator
  def initialize(max_concurrent = 10)
    @max_concurrent = max_concurrent
  end

  def aggregate_all_institutions(bank_ids)
    all_accounts = []

    Async do |task|
      barrier = Async::Barrier.new
      semaphore = Async::Semaphore.new(@max_concurrent, parent: barrier)

      bank_ids.each do |bank_id|
        semaphore.async do
          accounts = fetch_bank_feed(bank_id)
          all_accounts.concat(accounts)
        end
      end

      barrier.wait
    end

    all_accounts
  end

  private

  def fetch_bank_feed(bank_id)
    uri = URI("https://api.upstream-bank.com/v1/#{bank_id}/accounts")
    response = Net::HTTP.get_response(uri)
    raise "Bank #{bank_id} error" unless response.is_a?(Net::HTTPSuccess)

    payload = JSON.parse(response.body)
    payload['accounts'].map do |item|
      InstitutionAccount.new(
        bank_id: bank_id,
        account_type: item['type'],
        balance: item['balance'].to_s.to_d
      )
    end
  end
end
```

---

### 3. Java 26+ (Loom Virtual Threads + Semaphore + HttpClient)

```java
// java/src/main/java/com/fintech/aggregator/OpenBankingAggregator.java
package com.fintech.aggregator;

import java.math.BigDecimal;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.List;
import java.util.concurrent.*;

public class OpenBankingAggregator {

    public record InstitutionAccount(String bankId, String accountType, BigDecimal balance) {}

    private final Semaphore rateLimiter;
    private final HttpClient httpClient;

    public OpenBankingAggregator(int maxConcurrent) {
        this.rateLimiter = new Semaphore(maxConcurrent);
        this.httpClient = HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(3))
                .build();
    }

    public List<InstitutionAccount> aggregateAll(List<String> bankIds) throws InterruptedException {
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            List<Future<List<InstitutionAccount>>> futures = bankIds.stream()
                .map(bankId -> executor.submit(() -> fetchBankWithLimit(bankId)))
                .toList();

            // flatMap, not map: each future yields a List<InstitutionAccount> (one bank's accounts).
            // map would give a List<List<InstitutionAccount>>; flatMap turns each list into a stream
            // and merges them into one flat List<InstitutionAccount> across all banks.
            return futures.stream()
                .flatMap(f -> {
                    try {
                        return f.get().stream();
                    } catch (Exception e) {
                        throw new CompletionException(e);
                    }
                })
                .toList();
        }
    }

    private List<InstitutionAccount> fetchBankWithLimit(String bankId) throws Exception {
        rateLimiter.acquire();
        try {
            var request = HttpRequest.newBuilder()
                .uri(URI.create("https://api.upstream-bank.com/v1/" + bankId + "/accounts"))
                .timeout(Duration.ofSeconds(5))
                .GET()
                .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            return parseJsonAccounts(bankId, response.body());
        } finally {
            rateLimiter.release();
        }
    }

    private List<InstitutionAccount> parseJsonAccounts(String bankId, String json) {
        return List.of(new InstitutionAccount(bankId, "CHECKING", new BigDecimal("1250.75")));
    }
}
```

#### 3.1 Structured Alternative: `StructuredTaskScope`

The executor version needs a `try/catch` inside the stream, because `Future.get()` throws checked exceptions. `StructuredTaskScope` (a preview API in Java 26, so it needs `--enable-preview`) is itself a try-with-resources scope, and `Subtask.get()` throws nothing checked. It replaces `aggregateAll` and leaves the rest of the class unchanged:

```java
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Joiner;

public List<InstitutionAccount> aggregateAll(List<String> bankIds) throws InterruptedException {
    try (var scope = StructuredTaskScope.open(
            Joiner.<List<InstitutionAccount>>awaitAllSuccessfulOrThrow(),
            cf -> cf.withTimeout(Duration.ofSeconds(10)))) {

        var subtasks = bankIds.stream()
            .map(bankId -> scope.fork(() -> fetchBankWithLimit(bankId)))
            .toList();

        scope.join();  // waits for all banks; throws FailedException (unchecked) on the first failure or on timeout

        return subtasks.stream()
            .flatMap(t -> t.get().stream())  // flatMap still needed: each subtask returns one bank's List
            .toList();
    } // zero orphaned virtual threads escape this scope
}
```

What changes compared with the executor version:

* **No checked-exception plumbing.** The `try/catch` and `CompletionException` wrapper are gone, and the original cause is kept inside `FailedException`.
* **Fail-fast, like `TaskGroup`.** The first failing bank cancels the remaining requests, and the 10-second timeout bounds the whole scope.
* **The semaphore still does the rate limiting.** The scope has no concurrency limit of its own, so the `Semaphore` inside `fetchBankWithLimit` is unchanged. All 50 virtual threads start, ten hold a permit and call the bank, and the rest park cheaply on `acquire()`. The scope owns task lifetime and cancellation, and the semaphore caps concurrent calls.
* **Partial results are opt-in.** To keep the banks that answered, as in the Python `gather` example, catch the error inside the forked task and return an empty list or a failure record, so no subtask ever fails.

---

### 4. Rust 1.85+ (Tokio + JoinSet + Semaphore + Reqwest)

In Rust, **`tokio::task::JoinSet`** provides structured concurrency over async tasks, and `tokio::sync::Semaphore` regulates network calls with zero allocation overhead:

```rust
// rust/src/bank_aggregator.rs
use reqwest::Client;
use rust_decimal::Decimal;
use serde::Deserialize;
use std::sync::Arc;
use std::time::Duration;
use tokio::sync::Semaphore;
use tokio::task::JoinSet;

#[derive(Debug, Clone)]
pub struct InstitutionAccount {
    pub bank_id: String,
    pub account_type: String,
    pub balance: Decimal,
}

#[derive(Deserialize)]
struct BankApiResponse {
    accounts: Vec<RawAccount>,
}

#[derive(Deserialize)]
struct RawAccount {
    #[serde(rename = "type")]
    account_type: String,
    balance: Decimal,
}

pub struct OpenBankingAggregator {
    client: Client,
    semaphore: Arc<Semaphore>,
}

impl OpenBankingAggregator {
    pub fn new(max_concurrent: usize) -> Self {
        Self {
            client: Client::builder()
                .timeout(Duration::from_secs(5))
                .build()
                .expect("Failed to build HTTP client"),
            semaphore: Arc::new(Semaphore::new(max_concurrent)),
        }
    }

    pub async fn aggregate_all_institutions(&self, bank_ids: Vec<String>) -> Vec<InstitutionAccount> {
        let mut join_set = JoinSet::new();

        for bank_id in bank_ids {
            let client = self.client.clone();
            let sem = self.semaphore.clone();

            // Spawn lightweight Tokio task onto multi-threaded work-stealing pool
            join_set.spawn(async move {
                let _permit = sem.acquire().await.unwrap();
                let url = f!("https://api.upstream-bank.com/v1/{bank_id}/accounts");
                
                let response = client.get(&url).send().await?.error_for_status()?;
                let data: BankApiResponse = response.json().await?;

                let accounts = data.accounts.into_iter().map(|a| InstitutionAccount {
                    bank_id: bank_id.clone(),
                    account_type: a.account_type,
                    balance: a.balance,
                }).collect::<Vec<_>>();

                Ok::<_, reqwest::Error>(accounts)
            });
        }

        let mut aggregated = Vec::new();
        // JoinSet ensures clean completion and cancellation propagation
        while let Some(result) = join_set.join_next().await {
            if let Ok(Ok(accounts)) = result {
                aggregated.extend(accounts);
            }
        }
        aggregated
    }
}
```

---

## The Actor Model: High-Frequency Order Matching

When managing a high-frequency trading matching engine or a stateful ledger cache, locks cause contention and thread starvation. **The Actor Model** solves this by encapsulating state inside an isolated process that only interacts via asynchronous message queues:

```
┌─────────────────────────────────────────────────────────────┐
│                    THE ACTOR PATTERN IN FINTECH             │
├─────────────────────────────────────────────────────────────┤
│  Incoming Orders ───> [ Message Mailbox ]                   │
│                                │                            │
│                                ▼                            │
│                   ┌────────────────────────┐                │
│                   │      Actor State       │                │
│                   │ (Single-threaded queue │                │
│                   │  processing, NO LOCKS) │                │
│                   └────────────────────────┘                │
└─────────────────────────────────────────────────────────────┘
```

* **Ruby 3.4+ Ractors**: Isolated execution units with strictly partitioned object spaces. Ractors can run in parallel across CPU cores without the GVL locking them, communicating via `Ractor.yield` and `Ractor.receive`.
* **Java 26+ (Apache Pekko / Akka)**: Proven enterprise actors handling millions of messages per second with supervision trees (automatic self-healing and retry policies for financial transactions).
* **Python 3.14+ (Ray / Async Queues)**: Async worker actors communicating over `asyncio.Queue` or distributed Ray actors.
* **Rust 1.85+ (Tokio Channels)**: The idiomatic Rust actor pattern uses `tokio::sync::mpsc` channels paired with a dedicated background task. The actor owns the financial wallet state completely—no locks, no data races, and requests receive replies over `tokio::sync::oneshot` channels at hardware wire speeds.

**The actor model in production: RabbitMQ.** The popular message broker RabbitMQ is written in Erlang, the language that pioneered actors. Erlang "processes" are lightweight actors with isolated memory and a private mailbox, scheduled preemptively across CPU cores by the BEAM VM. Inside RabbitMQ, every client connection, channel and queue is its own Erlang process, and publishing a message is one process sending a message to another. If a process crashes, an OTP supervisor restarts it without taking down the broker, the same supervision-tree idea Akka and Pekko borrowed. Note the distinction: RabbitMQ is *built with* actors, but what it gives your services is durable queues over AMQP rather than actors. It is the cross-service version of the in-process mailbox pattern above.

---

## Readability, Performance & Ergonomics Matrix

| Category | Python 3.14+ (`asyncio`) | Ruby 3.4+ (`Fibers/Async`) | Java 26+ (`Virtual Threads`) | Rust 1.85+ (`Tokio`) |
|---|---|---|---|---|
| **Code Coloring** | **High** (`async`/`await`) | **Zero** (standard syntax) | **Zero** (synchronous code) | **High** (`async`/`await`) |
| **Concurrency Ceiling** | ~50,000 tasks / loop | ~100,000 fibers / process | **1,000,000+** virtual threads | **1,000,000+** tasks |
| **Structured Concurrency** | Built-in `asyncio.TaskGroup` | `Async::Barrier` / `Async::Semaphore` | Native `try (Executor/Scope)` | **`tokio::task::JoinSet`** |
| **Memory per Unit** | ~2–4 KB | ~1–2 KB | ~1 KB | **~300–500 Bytes (Zero-cost)** |
| **Ecosystem Compatibility** | Needs async libraries | Most gems work via scheduler | **100% backward compatible** | Rich async ecosystem |
