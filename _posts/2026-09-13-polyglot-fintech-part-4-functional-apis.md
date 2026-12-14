---
layout: post
title: "Polyglot Fintech Part 4: Functional Horizons: Comprehensions, Enumerable, Streams & Iterators"
description: "Transforming financial ledgers with functional pipelines: Comparing Python 3.14 comprehensions, Ruby 3.4 Enumerable, Java 26 Streams, and Rust 1.85 Iterator zero-cost abstractions."
date: 2026-09-13 10:00:00 -0500
image: '/images/functional-pipelines.svg'
image_caption: 'A ledger pipeline filtered, converted, grouped and summed, then split across cores and merged'
tags: [Technologies, Fintech, Polyglot, FunctionalProgramming, Performance, Architecture]
---

In banking and quantitative finance, procedural `for` loops filled with mutable accumulators, temporary variables, and nested `if` statements are notorious sources of bugs. A single off-by-one indexing error or unexpected mutation can miscalculate daily interest, misstate risk exposure, or drop transactions during portfolio rebalancing.

Modern enterprise runtimes have converged on **declarative, functional data manipulation**:
* Treating collections as immutable data streams.
* Composing pure transformations (`map`, `filter`, `fold`, `group_by`).
* Leveraging lazy evaluation to process multi-gigabyte files without memory spikes.

In this fourth installment of our **Polyglot Fintech Architecture Series**, we compare how **Python 3.14+**, **Ruby 3.4+**, **Java 26+**, and **Rust 1.85+** process financial ledger data using functional idioms.

---

## Declarative Pipelines Compared

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              FUNCTIONAL DATA PIPELINES                                 │
├──────────────────┬───────────────────┬─────────────────────────────────┬───────────────┤
│ Python 3.14+     │ Ruby 3.4+         │ Java 26+                        │ Rust 1.85+    │
├──────────────────┼───────────────────┼─────────────────────────────────┼───────────────┤
│ • Comprehensions │ • Enumerable      │ • java.util.stream.Stream       │ • Iterator    │
│   [x for x in L] │ • Chained blocks  │ • Lazy evaluation pipelines     │   trait       │
│ • Dict / Set     │   (.select.map)   │ • Collectors.groupingBy         │ • Zero-cost   │
│   comprehensions │ • Lazy enumerator │ • Primitive stream specializers │   abstractions│
│ • Generator exp. │   (enum.lazy)     │ • Parallel streams              │ • Rayon par_it│
└──────────────────┴───────────────────┴─────────────────────────────────┴───────────────┘
```

---

## The Fintech Problem: Multi-Currency Expense Aggregation

Given a raw stream of banking transactions across international cards, our pipeline must:
1. Filter out all non-settled entries (`CANCELLED`, `PENDING`).
2. Convert foreign currency amounts to USD using an FX exchange lookup table.
3. Group settled spending by expense category (`GROCERIES`, `TRAVEL`, `UTILITIES`).
4. Sum total expenditure per category with strict decimal precision.

---

### 1. Python 3.14+ Implementation (Comprehensions & Generators)

```python
# python/expense_aggregator.py
from collections import defaultdict
from decimal import Decimal
from dataclasses import dataclass

@dataclass(frozen=True)
class Transaction:
    tx_id: str
    status: str
    category: str
    currency: str
    amount: Decimal

FX_RATES = {
    "USD": Decimal("1.0000"),
    "EUR": Decimal("1.0850"),
    "GBP": Decimal("1.2750"),
    "JPY": Decimal("0.0065"),
}

def aggregate_expenses_by_category(transactions: list[Transaction]) -> dict[str, Decimal]:
    # 1. Generator expression: Filter and normalize to USD without creating intermediate lists
    normalized_items = (
        (tx.category, tx.amount * FX_RATES[tx.currency])
        for tx in transactions
        if tx.status == "SETTLED" and tx.currency in FX_RATES
    )

    # 2. Accumulate totals by category
    category_totals = defaultdict(Decimal)
    for category, usd_amount in normalized_items:
        category_totals[category] += usd_amount

    return dict(category_totals)
```

#### Parallel version: chunk, aggregate per chunk, merge

Comprehensions and generators run on one thread. To use every core, split the ledger into chunks, run the same function on each chunk (map), and merge the partial totals (reduce), the same shape as the Rayon version below:

```python
# python/expense_aggregator_parallel.py
import os
from collections import defaultdict
from concurrent.futures import Executor, ProcessPoolExecutor
from decimal import Decimal

def aggregate_expenses_parallel(
    transactions: list[Transaction],
    workers: int = os.cpu_count() or 1,
    executor_cls: type[Executor] = ProcessPoolExecutor,
) -> dict[str, Decimal]:
    size = max(1, -(-len(transactions) // workers))  # ceiling division
    chunks = [transactions[i:i + size] for i in range(0, len(transactions), size)]

    totals: dict[str, Decimal] = defaultdict(Decimal)
    with executor_cls(max_workers=workers) as pool:
        for partial in pool.map(aggregate_expenses_by_category, chunks):  # map: one chunk per task
            for category, amount in partial.items():                       # reduce: merge partial totals
                totals[category] += amount
    return dict(totals)

if __name__ == "__main__":  # required: worker processes re-import this module
    print(aggregate_expenses_parallel(load_ledger()))
```

* **Standard build:** the GIL means threads would not speed up this CPU-bound work, so use `ProcessPoolExecutor`. The cost is pickling each chunk to the workers, which works because `Transaction` is a frozen dataclass.
* **Free-threaded 3.14 build:** pass `executor_cls=ThreadPoolExecutor`. Threads now run on all cores and share the ledger with no pickling. Python 3.14 also adds `InterpreterPoolExecutor` (separate sub-interpreters in one process) as a middle option.

---

### 2. Ruby 3.4+ Implementation (`Enumerable` Pipeline)

Ruby's `Enumerable` provides fluent, highly readable method chaining:

```ruby
# ruby/expense_aggregator.rb
require 'bigdecimal'
require 'bigdecimal/util'

Transaction = Struct.new(:tx_id, :status, :category, :currency, :amount, keyword_init: true)

FX_RATES = {
  'USD' => '1.0000'.to_d,
  'EUR' => '1.0850'.to_d,
  'GBP' => '1.2750'.to_d,
  'JPY' => '0.0065'.to_d
}.freeze

def aggregate_expenses_by_category(transactions)
  transactions
    .select { |tx| tx.status == 'SETTLED' && FX_RATES.key?(tx.currency) }
    .group_by(&:category)
    .transform_values do |txs|
      txs.sum { |tx| tx.amount.to_d * FX_RATES[tx.currency] }
    end
end
```

#### Parallel version: Ractors (or the `parallel` gem)

`Enumerable` has no parallel mode, and threads are serialized by the GVL for CPU-bound work. Ractors (see Part 1) give each slice its own GVL. Each Ractor receives a copy of its slice, runs the same method, and returns a partial result to merge:

```ruby
# ruby/expense_aggregator_parallel.rb
require 'etc'

def aggregate_expenses_parallel(transactions, workers: Etc.nprocessors)
  return {} if transactions.empty?

  Ractor.make_shareable(FX_RATES) # constants read inside a Ractor must be shareable
  slice_size = (transactions.size / workers.to_f).ceil

  ractors = transactions.each_slice(slice_size).map do |slice|
    Ractor.new(slice) { |txs| aggregate_expenses_by_category(txs) } # map: one slice per Ractor
  end

  ractors
    .map(&:take)                                              # collect partial results
    .reduce { |a, b| a.merge(b) { |_category, x, y| x + y } } # reduce: add per-category totals
end
```

* `Ractor#take` is the Ruby 3.4 API. Ruby 4.0 reworks it (`Ractor::Port` and `Ractor#value`), and Ractors are still experimental, so pin your Ruby version.
* The simpler, battle-tested option is the **`parallel` gem**, which forks processes: `Parallel.map(transactions.each_slice(size).to_a, in_processes: Etc.nprocessors) { |slice| aggregate_expenses_by_category(slice) }`, followed by the same `reduce`. It costs a serialization round trip per slice but works with any gem and any Ruby version.

---

### 3. Java 26+ Implementation (Streams & Collectors)

Java's Streams provide strict compile-time types with declarative collector reductions:

```java
// java/src/main/java/com/fintech/ledger/ExpenseAggregator.java
package com.fintech.ledger;

import java.math.BigDecimal;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class ExpenseAggregator {

    public record Transaction(String txId, String status, String category, String currency, BigDecimal amount) {}

    private static final Map<String, BigDecimal> FX_RATES = Map.of(
        "USD", new BigDecimal("1.0000"),
        "EUR", new BigDecimal("1.0850"),
        "GBP", new BigDecimal("1.2750"),
        "JPY", new BigDecimal("0.0065")
    );

    public static Map<String, BigDecimal> aggregateByCategory(List<Transaction> transactions) {
        return transactions.stream()
            .filter(tx -> "SETTLED".equals(tx.status()))
            .filter(tx -> FX_RATES.containsKey(tx.currency()))
            .collect(Collectors.groupingBy(
                Transaction::category,
                Collectors.reducing(
                    BigDecimal.ZERO,
                    tx -> tx.amount().multiply(FX_RATES.get(tx.currency())),
                    BigDecimal::add
                )
            ));
    }

    // Parallel version: the pipeline is identical, only the stream source changes
    public static Map<String, BigDecimal> aggregateByCategoryParallel(List<Transaction> transactions) {
        return transactions.parallelStream()
            .filter(tx -> "SETTLED".equals(tx.status()))
            .filter(tx -> FX_RATES.containsKey(tx.currency()))
            .collect(Collectors.groupingBy(
                Transaction::category,
                Collectors.reducing(
                    BigDecimal.ZERO,                                        // identity
                    tx -> tx.amount().multiply(FX_RATES.get(tx.currency())),
                    BigDecimal::add                                         // associative combiner
                )
            ));
    }
}
```

#### Parallel version: why only the stream source changes

`parallelStream()` splits the list across the common `ForkJoinPool`. Each worker builds its own per-category map, and the collector merges them at the end. This is correct because `BigDecimal::add` is associative with `BigDecimal.ZERO` as its identity, and because `FX_RATES` is an immutable `Map`.

* **Keep the lambdas pure.** Never mutate a shared `HashMap` from inside a parallel stream. Let the collector do the merging.
* **CPU-bound work only.** The common pool is shared by the whole JVM, so a blocking call inside a parallel stream stalls other parallel work. Use virtual threads for I/O, as in Part 2.
* **Skip `groupingByConcurrent` here.** It looks tempting, but with a non-concurrent downstream collector such as `reducing` it synchronizes on the shared map, which can be slower than the default per-thread maps.

---

### 4. Rust 1.85+ Implementation (`Iterator` Trait & Rayon)

In Rust, iterators are **zero-cost abstractions**: the compiler optimizes chained iterator methods into vectorised loops with zero heap allocation. Using **Rayon**, we can parallelize this calculation across all CPU cores with one keyword:

```rust
// rust/src/expense_aggregator.rs
use rayon::prelude::*;
use rust_decimal::Decimal;
use std::collections::HashMap;

pub struct Transaction {
    pub tx_id: String,
    pub status: String,
    pub category: String,
    pub currency: String,
    pub amount: Decimal,
}

pub struct FxRates {
    rates: HashMap<&'static str, Decimal>,
}

impl FxRates {
    pub fn new() -> Self {
        let mut rates = HashMap::new();
        rates.insert("USD", Decimal::ONE);
        rates.insert("EUR", Decimal::new(10850, 4));
        rates.insert("GBP", Decimal::new(12750, 4));
        rates.insert("JPY", Decimal::new(65, 4));
        Self { rates }
    }

    pub fn get_rate(&self, currency: &str) -> Option<Decimal> {
        self.rates.get(currency).copied()
    }
}

pub fn aggregate_by_category(
    transactions: &[Transaction],
    fx: &FxRates,
) -> HashMap<String, Decimal> {
    // Zero-cost lazy iterator pipeline
    transactions
        .iter()
        .filter(|tx| tx.status == "SETTLED")
        .filter_map(|tx| {
            let rate = fx.get_rate(&tx.currency)?;
            Some((tx.category.clone(), tx.amount * rate))
        })
        .fold(HashMap::new(), |mut acc, (category, usd_amount)| {
            *acc.entry(category).or_insert(Decimal::ZERO) += usd_amount;
            acc
        })
}

// Parallel processing for millions of transactions via Rayon
pub fn aggregate_by_category_parallel(
    transactions: &[Transaction],
    fx: &FxRates,
) -> HashMap<String, Decimal> {
    transactions
        .par_iter()
        .filter(|tx| tx.status == "SETTLED")
        .filter_map(|tx| {
            let rate = fx.get_rate(&tx.currency)?;
            Some((tx.category.clone(), tx.amount * rate))
        })
        .fold(HashMap::new, |mut acc, (category, usd_amount)| {
            *acc.entry(category).or_insert(Decimal::ZERO) += usd_amount;
            acc
        })
        .reduce(HashMap::new, |mut acc1, acc2| {
            for (k, v) in acc2 {
                *acc1.entry(k).or_insert(Decimal::ZERO) += v;
            }
            acc1
        })
}
```

**What makes the Rust version parallel-safe:** `par_iter()` only compiles if the closures are `Send + Sync`, so a data race on `acc` is a compile error. Each Rayon worker folds into its own `HashMap` (`fold`), and the maps are merged afterwards (`reduce`). That is the same map-reduce shape the Python, Ruby and Java versions above use explicitly.

---

## What Must Be True for a Parallel Aggregation to Be Correct

All four parallel versions rest on the same rules:

* **Associative merge with an identity.** Partial results from different workers are combined in an arbitrary order. `+` over decimals and a per-category map merge are fine. An order-dependent step (such as "keep the last transaction") is not.
* **Exact money arithmetic.** `Decimal`, `BigDecimal` and `rust_decimal` addition is exact, so the parallel total equals the sequential total. With floating point, different merge orders give slightly different cents, which is a reconciliation failure.
* **Enough data to pay for the split.** Chunking, copying, thread startup and merging cost real time. For a few thousand transactions the sequential pipeline usually wins, so measure before parallelizing.

---

## Readability, Performance & Allocation Comparison

| Dimension | Python 3.14+ | Ruby 3.4+ | Java 26+ | Rust 1.85+ |
|---|---|---|---|---|
| **Syntactic Conciseness** | ⭐⭐⭐⭐ (Comprehensions) | ⭐⭐⭐⭐⭐ (`.group_by.transform`) | ⭐⭐⭐ (Nested `Collectors`) | ⭐⭐⭐⭐ (Fluent `.iter().fold()`) |
| **Intermediate Allocation** | High (lists) / Low (gens) | High (intermediate arrays) | Low (Stream pipeline) | **Zero (Compiler optimizes to loop)** |
| **Data Parallelism** | `ProcessPoolExecutor` (or threads on free-threaded 3.14) | Ractors / `parallel` gem | `transactions.parallelStream()` | **`transactions.par_iter()` (Rayon)** |
| **Type Safety** | Mypy optional hints | Dynamic duck typing | Compile-time generic safety | **Strict compile-time ownership** |
| **Decimal Precision Support** | Built-in `Decimal` | Built-in `BigDecimal` | Built-in `BigDecimal` | `rust_decimal` crate |

---

In **Part 5**, we evaluate **Developer Tooling, Type Systems & Testing**: Catching floating-point currency bugs with `mypy`, `Sorbet`, `ArchUnit`, and `cargo clippy`.
