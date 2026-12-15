---
layout: post
title: "How Seven Companies Shard Money: Ledger and Money Movement Architectures Compared"
description: "What Cash App, Stripe, Adyen, Airbnb, Shopify, Uber and PayPal have published about sharding, atomicity, consistency and ledgers, what they have not published, and which database each one builds on."
date: 2026-12-14 10:00:00 -0500
image: '/images/payment-ledger-sharding.svg'
image_caption: 'One payment, two accounts, two shards: every architecture here is an answer to that problem'
tags: [Real-World]
---

A payment touches at least two accounts. Once your data is too big for one database, those two accounts can live on different shards, and the database can no longer make the whole thing atomic for you. Every payment company eventually has to decide what to do about that.

I compared seven of them: **Cash App, Stripe, Adyen, Airbnb, Shopify, Uber and PayPal**. They give very different answers. This article summarizes what I found, and it is just as careful about what I did **not** find, because several of these companies have never published how their ledger works.

**How to read the markers:**

* **†** means the sources I checked do not confirm the point. Treat it as my inference.
* **‡** means the detail comes mostly from third-party summaries (this applies to Airbnb).
* **Not published** means I found no public description.

Many sources are several years old. Any of these systems may have changed since.

**Slides:** a 20-slide deck covering the same companies is available to download: [PowerPoint](/downloads/payment-ledger-sharding-architectures.pptx) or [PDF](/downloads/payment-ledger-sharding-architectures.pdf).

---

## First, Three Words That Get Mixed Up

Before comparing companies, it helps to separate three things that engineers often blur together.

* **Money movement (physical).** Real funds moving between real accounts: a card network settling with an acquirer, an ACH or wire to a merchant's bank, a partner paying out to a wallet. It is slow (batches, cut-off times, days), it happens outside your systems, and it can fail or come back.
* **The ledger (logical).** Your own record of who is owed what: balanced entries and balances, kept inside your systems. A balance can change instantly, even though the cash behind it will not arrive for days. Entries are meant to be immutable.
* **Accounting (the rules and the process).** The logic that turns business events (a charge, a refund, a payout) into ledger entries, closes a period, produces financial reports, and **reconciles** the ledger against what banks and partners actually did.

```
┌────────────────────────────────────────────────────────────────────────┐
│  BUSINESS EVENT       "customer paid 100, fee 3, merchant owed 97"     │
│        │                                                               │
│        ▼  accounting rules (templates, handlers, money orders)         │
│  LEDGER (logical)     entries that sum to zero, balances change NOW    │
│        │                                                               │
│        ▼  settlement and payout instructions                           │
│  MONEY MOVEMENT       banks, card networks, partners; days, can fail   │
│  (physical)                                                            │
│        │                                                               │
│        ▼  bank files, network reports, statements                      │
│  RECONCILIATION       compare the ledger with what really happened     │
└────────────────────────────────────────────────────────────────────────┘
```

Why keep them apart? The customer expects the logical side to be instant and exact, while the physical side is late, batched and sometimes wrong. A partner's report can be malformed or arrive days late, and the ledger must still be right. **Reconciliation is the bridge**, and the differences it finds are where the interesting engineering lives.

Companies do not use these words the same way. Stripe's "Ledger" also models systems that never touch money. Adyen says "accounting system" and Square says "Books". In section 4, every company gets the same four questions: how its logical and physical movements are split, how the ledger works, what that costs, and why it probably chose this trade-off.

---

## 1. The Companies and Their Databases

Each database below has its own article with its history and trade-offs.

| Company | Main data store | How it is split | Deep dive on the database |
|---|---|---|---|
| Cash App | MySQL | Vitess, by customer | [MySQL and Vitess](/blog/mysql-vitess-history-tradeoffs/) |
| Square (Books ledger) | Google Cloud Spanner | Handled by Spanner | [Google Spanner](/blog/google-spanner-history-tradeoffs/) |
| Stripe | DocDB, built on MongoDB Community | Chunks behind a proxy | [MongoDB and DocDB](/blog/mongodb-docdb-history-tradeoffs/) |
| Adyen | PostgreSQL | Round-robin accounting clusters | [PostgreSQL](/blog/postgresql-history-tradeoffs/) |
| Airbnb | MySQL on Amazon RDS ‡ | By business domain † | [MySQL and Vitess](/blog/mysql-vitess-history-tradeoffs/) |
| Shopify | MySQL | Pods, by `shop_id` | [MySQL and Vitess](/blog/mysql-vitess-history-tradeoffs/) |
| Uber | DynamoDB (balances) and LedgerStore | One row per entity | [Amazon DynamoDB](/blog/dynamodb-history-tradeoffs/) |
| PayPal | Oracle (800+ databases in a 2016 deck †), plus MySQL and PostgreSQL support in its gateway | Hera gateway | [Oracle Database](/blog/oracle-database-history-tradeoffs/) |

Scale and plumbing differ as much as the engine does:

| Company | Scale (as published) | How a query finds its shard | Change data and analytics | Holds customer funds? † |
|---|---|---|---|---|
| Cash App | About 400 shards † | `vtgate` proxy; etcd plus a Vitess database for discovery † | Not detailed | Yes |
| Stripe | 2,000+ shards | Custom Go proxy; config and chunk-metadata service | oplog, then Kafka, then S3 | Yes |
| Adyen | Largest cluster 74 TB (2018) | Application round-robin; no lookup layer † | Own streams, then Spark | Yes |
| Airbnb ‡ | 9 payment domains | Per service † | CDC store; Scala and Spark | Yes, until payout |
| Shopify | 100+ shards (2021) | "Sorting Hat" in the load balancers; an unsharded routing database | MySQL binlog CDC, then Kafka | No, mostly partners (such as Stripe) hold the funds |
| Uber | 1.2B+ entities | Not published | Flux (Kafka), then Spark | Yes |
| PayPal | 2,000+ database instances | Key from SQL binds, then the Hera shard map | Kafka; BigQuery | Yes |

No single database wins. What differs far more than the engine is the layer **around** it: who routes a query, what is allowed to cross a shard, and how a half-finished payment gets finished.

---

## 2. Sharding Strategies

```
┌────────────────────────────────────────────────────────────────────────┐
│                     FOUR WAYS TO DECIDE WHERE DATA LIVES               │
├────────────────────────────────────────────────────────────────────────┤
│ BY OWNER        Cash App (customer_id), Shopify (shop_id),             │
│                 Uber (one row per entity)                              │
│ BY ROTATION     Adyen (round-robin across accounting clusters)         │
│ BY DOMAIN       Airbnb (each payment service owns its data) †          │
│ BY A PLATFORM   Stripe (DocDB chunks), PayPal (Hera scuttle bins)      │
└────────────────────────────────────────────────────────────────────────┘
```

### Cash App: shard by customer

Cash App moved a MySQL monolith onto **Vitess**, keyed by customer, so a customer's data stays together. A transfer between two customers can therefore cross shards. Vitess cross-shard commits are best effort, which [Cash App judged unacceptable for money](https://developer.squareup.com/blog/sharding-cash/), so money-moving code was rewritten to keep each transaction on one shard.

### Stripe: a document database platform

Stripe runs **DocDB**, its own database service built on MongoDB Community, with more than 2,000 shards behind a custom Go proxy. Data is split into more than 5,000 collections, each with its own shard key †, serving more than 10,000 query shapes. Chunks can be migrated between shards with very high availability.

### Adyen: round-robin accounting clusters

Adyen's single PostgreSQL accounting database stopped scaling. It moved to several clusters and assigns accounting writes **round-robin**, with no lookup layer †. Jobs then exchange messages to move money between clusters, for example when assembling merchant payouts.

### Airbnb: split by domain

Airbnb broke a monolith into payment services, each owning its own data † ‡. Its idempotency data is sharded by idempotency key. The engine behind each service is not confirmed by Airbnb's own material that I could read.

### Shopify: pods

A **pod** is a slice of Shopify with its own MySQL, Redis and memcached. `shop_id` picks the pod, and a router in the load balancers sends the request there. Moving a shop between pods uses Ghostferry. Payments code avoids cross-pod actions.

### Uber: one row per entity

Each spender, earner or business is an **entity**, and all of its sub-ledger accounts sit in a single DynamoDB row. Anything that touches only one entity is a single-row write.

### PayPal: sharding in a gateway

PayPal's open-source **Hera** sits between applications and databases. It reads the shard key from the SQL bind names, hashes it into a "scuttle bin", and uses a shard map to pick the database. It also multiplexes connections, splits reads from writes and handles failover. The rules are strict: **one shard key per transaction** and no cross-shard joins. Resharding copies a bin, blocks its writes briefly, then updates the shard map. The point of the design is that shard rules are enforced in one place for many applications.

---

## 3. Atomicity: What Happens When a Payment Crosses a Boundary

| Company | Mechanism | Guarantee | Recovery after a crash | Final backstop |
|---|---|---|---|---|
| Cash App | TwinLock (custom) | Eventual between the two rows, often under a second | Stale flag and retry † | Hibernate `@Version` check |
| Stripe † | Application-level two-phase commit | Linearizable | Resolve in-doubt transactions and retry | Row-level atomicity |
| Adyen | Asynchronous messages | ACID inside a cluster † | Postgres-backed queue | Verified accounting templates |
| Airbnb ‡ | Orpheus idempotency library | ACID inside a service † | Retry with the same key | Row lock and lease |
| Shopify † | No cross-pod writes | ACID inside a pod | ULIDs and circuit breakers | Idempotency key |
| Uber | Zero-sum money orders † | Strong per entity | Deterministic IDs | Optimistic lock |
| PayPal | Not published | ACID inside one shard † | Not published | `PayPal-Request-Id` at the API |

**Be careful with the Stripe row.** Stripe's published DocDB and Ledger posts do not state a two-phase commit or linearizability. That is my inference, not a Stripe claim.

### TwinLock, step by step

A Cash App payment is recorded as two movement rows, one for the sender and one for the recipient, possibly on different shards. Shared fields such as the payment state must change together. TwinLock does it with three single-shard transactions and no coordinator:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        TWINLOCK: THREE LOCAL COMMITS                   │
├────────────────────────────────────────────────────────────────────────┤
│ TXN 1  (your shard)   apply the change, bump lock_version,             │
│                       set twin_stale_at                                │
│ TXN 2  (twin shard)   copy the shared fields and the version           │
│ TXN 3  (your shard)   clear twin_stale_at                              │
└────────────────────────────────────────────────────────────────────────┘
```

If the process dies after TXN 1, the stale marker shows that the twin still needs the update. The pair acts as a distributed mutex: the row with the **lower `lock_version` wins**, and each side holds a state such as `DEFINITELY_MINE` or `PROBABLY_YOURS` until the twin catches up. An optimistic version check (`@Version`, a compare-and-set at the database row) on each row is the last line of defense. See [Remodeling Cash App Payments](https://developer.squareup.com/blog/remodeling-cash-app-payments/).

---

## 4. Ledgers: System of Record, Derived View, or Someone Else's

Each company below follows the same pattern: **logical vs physical**, **how it works**, **what it costs**, and **why this trade-off, probably**. The last part is my inference, built from what each company says about its own constraints. Where a company has published nothing, the section says so and stays short.

### Stripe: the ledger is the system of record for money movement

**Logical vs physical.** Stripe separates them explicitly. Its [Ledger post](https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement) describes the "physical money movement between financial partners" in 185 countries and 135+ currencies and payment methods, and says Ledger models a **logical fund flow**: balances (events) moving between accounts (states). It goes further and models internal systems that "may have nothing to do with physical movement of money", such as currency conversion, report parsing, estimation and billing analysis. Ledger is described as a projection of the producer systems, built from what they report, not a replacement for them.

**How it works.**

* **Accounts and events.** An account is a bucket of money defined by a type (for example `charge_unsubmitted`) and properties (`id`, `business`). An event moves money between accounts, for example `charge.creation` into an undisbursed account and later `charge.release` into `business_balance`.
* **Independent events.** Creation and release are independent. They can come from different systems and arrive out of order, and Ledger still joins them by business and id.
* **Clearing.** Stripe's pipes-and-reservoirs model says that at steady state the intermediate (clearing) accounts should be zero. A missing, late or mislabeled event leaves a nonzero balance, and one query ("find clearing accounts with nonzero balance") shows it.
* **Three data-quality checks.** Clearing (did the flow complete?), timeliness (a hard delivery threshold, 99.999% on time) and completeness (every ID in a producer database must have a matching Ledger event, plus statistical models of when data should arrive).
* **Immutable log.** Nothing is deleted or edited. Past state is rebuilt by replaying events, and Stripe can trace individual transactions through their whole lifecycle across billions of daily events.
* **Corrections.** Because the log is immutable, fixing data means reverting and reprocessing. A purpose-built tool runs migrations under a two-phase review and commit, with an out-of-band report of the data-quality impact first.
* **Numbers.** 5 billion events a day, 99.99% of dollar volume ingested and verified within four days, and over 99.9999% explainability of money movement. The storage engine under Ledger is not described.

**What it costs.**

* Ledger is only as good as the events its producers publish. A wrong ID leaves money stranded in a different clearing account until someone notices.
* Verification is not instant. The headline figure is 99.99% within four days, and a long tail still needs manual analysis. Stripe lists minute-level analysis as future work.
* Immutability makes repairs heavy: revert, reprocess and review.

**Why this trade-off, probably.** Stripe's producers differ wildly: some are real time and produce billions of events a day, others are monthly and produce a few hundred. The partners are messy too: Stripe mentions malformed reports and banks collapsing. Making every service post synchronously into one strict ledger would tie the payments API's availability to the ledger. Having each team keep its own books would make month-end reconciliation slow and hard to explain. So Stripe chose a single semantic log that is allowed to be late and is checked continuously. In its own words, it built a system that keeps imperfections "manageable and bounded" and did not try to prevent them.

### Square: Books

**Logical vs physical.** Books is the logical side. Square's [Books post](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/) (2019) says the goal is that "every dollar, euro, or pound we move is accounted for". The physical side is settlement: deciding how much to pay each merchant nightly or through Instant Deposit, then executing the bank transfer (ACH). The old design mixed the two. Settlement tables stamped each accounting adjustment with a `payout_id`, and nothing stopped that value from being nulled out.

**How it works.**

* **Three tables.** `books` (one row per book, holding a balance and a version counter), `journal_entries` (one row per accounting transaction) and `book_entries` (a debit `+` or credit `-` amount linking a journal entry to a book).
* **Books as states.** The example has books named Payments, Refunds, Pending Balance and Payouts. Think of them as states in a state machine, with money moving between them in bulk. Every journal entry must balance to zero.
* **Payouts become one row.** The Pending Balance book already holds the exact amount owed, so a payout is a single row read. The old approach needed an expensive group-by per merchant, and a payment could not be split across payouts.
* **Tenancy.** Each internal client gets a "shelf", and secondary indexes are namespaced by shelf so one tenant cannot degrade another.
* **Immutability.** Journal and book entries are insert-only. Only the `books` row, which caches the current balance, is updated. A mistake is fixed by writing a correcting entry.
* **On Cloud Spanner.** To scale horizontally, monotonically increasing integers became UUIDs, timestamp-ordered queries were designed around hotspots (a `cursor_shard` plus `commit_timestamp`), and `book_entries` are interleaved with `journal_entries` so related rows live together.
* **Size.** About 20 TB of data, run by a team of three (at the time of the post).

**What it costs.**

* The `books` balance row is mutable and updated on every operation, so it is the hot spot in an otherwise append-only design.
* Spanner's scaling rules shape the schema (UUIDs, interleaving, hotspot avoidance), and it took trial and error to get right.
* Square deliberately relaxed standard accounting conventions: debits are always positive and credits negative, which is unintuitive for accountants and took the team time to absorb.

**Why this trade-off, probably.** Square had already lived through the alternative. It sharded its old SQL settlement database itself and then had to deal with cross-shard transactions between merchants, a risk model bolted on as "unsettleable" entries, and a database that was "unprotected from accidental corruption". Books goes the other way: use a primitive (double entry) that makes inconsistent states impossible to write, and rent a managed, globally distributed SQL database so that no one writes application-level sharding again. A journal entry that touches several books has to commit atomically, which is exactly what Spanner provides †.

### Adyen: accounting templates and round-robin clusters

Everything in this section comes from Adyen's own post, [Accounting and Reporting Systems at Adyen](https://dev.to/adyen/design-to-duty-the-accounting-and-reporting-systems-at-adyen-3fae) (2021), plus an Adyen post on its [50 TB PostgreSQL upgrade](https://www.adyen.com/knowledge-hub/updating-a-50-terabyte-postgresql-database). Adyen does not describe the routing code, so the mechanics marked † are my reading.

**Logical vs physical.** After a payment is processed, Adyen "receives the money from our partners" and has to work out how much to settle to each merchant. That calculation, and reporting, are the accounting system's job. So the physical money arrives from card schemes and banks, and the accounting system is the logical record that decides who is owed what. The same accounting framework also runs Adyen's banking platform, and it is written in-house because "nothing in the open-source landscape came close".

**How the ledger works.**

* **Templates are the only way in.** The only way to add records is through templates: recipes that take amounts and accounts as input and produce journals for the ledger.
* **Templates are proven.** Input amounts are represented as logical entities, and Adyen proves that every combination nets to zero. The check is automated and runs on every template change, so summing the whole ledger always gives 0, and an unbalanced posting is caught when the template is defined.
* **Cost per payment.** About 50 rows are inserted for each payment. That makes the accounting insert rate an order of magnitude higher than the hundreds of transactions per second the platform processes.
* **The outage-tolerant queue.** The payment processing layer (PAL) does not write straight into accounting. It saves the payment in a local Postgres database, and a separate process forwards it to accounting when it is safe to. That process "will run behind" if consistency is in doubt or a cluster is down, and the PAL stays available. Because the queue lives in a database, a PAL crash loses no payments.
* **Reporting.** A reporting database was split off early to cut reads. Later, data was streamed from the clusters into specialized processes that preprocess it per use case, using a custom Postgres-backed streaming framework (Kafka lacked exactly-once at the time). Spark and Hadoop with Airflow handle analysis.

**How round-robin sharding works.** The single accounting database stopped scaling even with reads split off, so Adyen **sharded it into several accounting clusters** running side by side. New writes are spread across clusters in rotation, with "some parameters we can adjust" (not specified). I assume all rows of one posting land in the same cluster so each posting still nets to zero locally †. No lookup layer is described: nothing records where a given merchant's data lives †. In 2018 Adyen reported more than 5,000 Postgres transactions per second across clusters, a largest cluster of 74 TB, and each cluster running one primary and at least three replicas.

```
┌────────────────────────────────────────────────────────────────────────┐
│                  ADYEN: ROUND-ROBIN ACCOUNTING CLUSTERS                │
├────────────────────────────────────────────────────────────────────────┤
│  Payment Processing Layer (PAL)                                        │
│      │  saves the payment in a local Postgres queue                    │
│      ▼                                                                 │
│  separate process picks it up when it is safe to do so                 │
│      │  round-robin, with adjustable parameters                        │
│      ├──────────────┬──────────────┬──────────────┐                    │
│      ▼              ▼              ▼              ▼                    │
│  Cluster A      Cluster B      Cluster C      Cluster N                │
│  (primary + replicas, each a full accounting database)                 │
│      │              │              │              │                    │
│      └─────── streams ──▶ reporting tables ──▶ Spark / Hadoop          │
└────────────────────────────────────────────────────────────────────────┘
```

**What it costs.** Adyen is candid that the migration "was quite painful".

* **Code that assumed one database had to be rewritten.** A payout to a merchant must come from one account, but its payments were processed on different clusters. So money has to move between clusters. Adyen built several jobs and processes that exchange messages between clusters until everything lines up, without giving up strict correctness. There is no cross-cluster transaction.
* **Reconciliation became two steps.** A partner's report used to be parsed and matched directly against transactions. Now one step parses the file and splits it per cluster, and a second step matches inside each cluster. Because every partner integration is custom, Adyen calls this "a real team effort".
* **Availability multiplies.** Any process that needs all clusters up to date becomes a liability. The back office used to read the accounting databases directly, and a single unreachable cluster broke it. The more clusters there are, the likelier one is down, so Adyen wants an intermediate layer between such tools and the clusters.
* **No rebalancing.** A new cluster starts empty while the old ones keep growing, and Adyen asks openly how to stop the original clusters getting too big. Rotation balances new writes only.
* **Aggregates need a fan-out.** Round-robin gives no locality, so anything per merchant or per payment method touches every cluster. Streaming is the answer.

| | What round-robin gives Adyen | What it costs |
|---|---|---|
| Routing | Trivial and robust; no balancing logic | No locality; no way to find a merchant's data from the key † |
| Capacity | Add a cluster any time; drain a misbehaving one | New clusters start empty; old ones are not rebalanced |
| Cross-cluster money | Each posting stays inside one cluster † | Payouts need message-passing jobs, not a transaction |
| Reporting | Parallel inserts across clusters | Aggregates fan out, so reporting needs its own streaming layer |
| Availability | Accounting can lag without stopping payments | More clusters means a higher chance one is unreachable |
| Reconciliation | Simple per-cluster matching | A two-step parse-then-split step for every custom integration |

**Why this trade-off.** Adyen gives three reasons itself. First, every business-key rule has its own problem: keep each merchant in one database and you still visit every shard for per-payment-method totals that go to partners, and split by payment method and you visit every shard for per-merchant totals. Second, business logic complicates routing, while round-robin is "very simple and robust" and needs no balancing thought. Third, flexibility: a cluster can be added when capacity is needed or removed from the routing to investigate strange behavior. It concluded that the benefits of domain routing "were not worth the loss of flexibility and increased complexity".

My reading of the deeper reasons †: accounting is allowed to lag. The edge systems must stay up, but accounting only has to be correct. That priority is what lets Adyen accept asynchronous queues and message-passing between clusters instead of cross-shard commits. And because templates prove each posting balances, the invariant is enforced where the posting is defined, not by a global transaction across shards. Finally, Adyen is a Postgres shop: it reports being pleasantly surprised how far one-size-fits-all Postgres has gone (transactional databases of hundreds of terabytes), so a distributed database would have added a new technology for a problem it could solve with the one it knew.

### Airbnb: a subledger built from events ‡

**Logical vs physical.** Airbnb's [own post](https://airbnb.tech/payments/pay-as-a-local/) says its payments platform coordinates guest pay-ins and host payouts "by working with regulated payment service providers and financial partners". Airbnb itself does not move the physical money. The core payment domain includes subdomains for Pay-in, Payout, Processing, Wallet and instruments, **Ledger**, Incentives and Stored Value, Issuing, and **Settlement and Reconciliation**. Its Processing subdomain integrates PSPs through connectors and plugins (API and file based), and each local payment vendor behaves differently across charge, refund and settlement flows. Money is held until payout, so the logical record has to track a booking that may be paid days before the stay and paid out days after check-in †.

**How it works.** The details below come mostly from third-party summaries, not an Airbnb ledger post, so treat them as ‡.

* A double-entry **subledger** built in Scala and Spark from two inputs: platform events (reservations) and payment events (money moved).
* Handlers per product type turn events into accounting entries. A bill-based orchestration service reverses earlier accounting events when something changes.
* Retry safety comes from the Orpheus idempotency library, which keys every step of a payment (its data is read from the primary). Idempotency data is sharded by idempotency key.
* Operational state in the services is kept separate from the ledger †. The accounting view is derived after the fact and reconciled against bank statements †.

**What it costs.** The ledger lags the payment by design, so a bug in an event handler shows up later as an accounting difference. Three sources (platform events, payment events and bank statements) have to be reconciled, and a change to a booking means reversing and reposting accounting events instead of editing a row.

**Why this trade-off, probably.** A stay is a multi-day, multi-party lifecycle: a guest pays at booking, the host is paid after check-in, and fees, taxes, incentives and refunds all intervene. Airbnb's own post describes a deliberate move from a monolith to domain services (Payments LTA) so teams can move independently. Deriving the ledger from events keeps accounting off the hot path, which means a slow or wrong accounting job can never block a guest from booking, and it fits Spark-scale batch processing †. The price is that correctness depends on events and reconciliation rather than on a transaction.

### Shopify: reconciliation over money that partners move

**Logical vs physical.** Shopify Payments hands the physical movement to partners. Press reports say Stripe moves the money, with balances held at Fifth Third Bank †, and that Shopify holds money transmitter licences in 18 states and Puerto Rico (2026 reports †). What Shopify keeps is a record that must agree with its partners. Its [engineering post on resilient payments](https://shopify.engineering/building-resilient-payment-systems) says it reconciles "individual records such as charges or refunds, and aggregates such as the current balance not yet paid out to a merchant". Those records also feed tax forms Shopify must generate for merchants in some jurisdictions.

**How it works.** Shopify has not published a ledger. What it has published is the resilience layer around payments:

* **Idempotency.** A payment service tracks attempts with an idempotency key (a ULID). The key looks up which steps already completed, so a retry recreates the same state and sends only one request to the partner. ULIDs sort by time, which suits B-tree indexes: in one high-throughput system, switching from UUIDv4 cut INSERT duration by 50%.
* **Timeouts and circuit breakers.** A starting point of 1 second to open and 5 seconds to read or write, and Semian circuit breakers whose identifiers include the merchant's country code, so a local outage does not trip every merchant.
* **Reconciliation with anomalies.** A mismatch (for example `MismatchCaptureStatusAnomaly`, where a captured charge's status differs from the partner's) is recorded in the database, auto-remediated where possible, and investigated by developers otherwise.
* **Pods.** Each pod has its own MySQL, Redis and memcached, and `shop_id` picks the pod. Payments code avoids cross-pod actions, which is why Shopify is a modular monolith running over sharded pods, not an unsharded one.
* **A likely ledger shape †.** One MySQL transaction holding the payment, a debit and credit pair and an outbox row, published to Kafka. This is my reconstruction, not something Shopify has said.

**What it costs.** Shopify's balance is partly the partner's number, confirmed after the fact. Mismatches are a normal, first-class object with their own tracking. The design leans on partners' data quality, and Shopify says it prefers solutions that stop anomalies being created and treats anomaly-fixing as a last resort.

**Why this trade-off, probably †.** When partners hold and move the money, the authoritative record of funds is theirs. Building a full custody ledger on top would duplicate it and bring heavier regulation. So Shopify spends its effort on what it controls: safe retries (idempotency), failing fast (timeouts, breakers) and proving agreement with partners (reconciliation). It is a Rails and MySQL company with pods already isolating each shop, so keeping every money-moving write inside one pod is the cheapest way to stay consistent.

### Uber: sealed and signed

**Logical vs physical.** Uber's [payments post](https://www.uber.com/blog/ubers-payments-platform/) (2026) defines a **money order** as "a series of debits and credits between the entities involved in the real-world commerce transaction" (a trip, a food order, a freight shipment, an Uber Cash top-up). The platform collects from customers and disburses to drivers, couriers and merchants, and moves nearly 2x gross bookings in total (annualized gross bookings grew from $50B to $217B). The physical side goes through a generic **payment instrument** interface (charge, disburse, refund), with cards, wallets, UPI, PIX, iDEAL and dozens more plugged in behind it. The ledger itself has no instrument-specific logic, and keeps balances for more than 1.2 billion entities.

**How it works.**

* **Immutable, zero-sum money orders.** Before a money order is written, pre-commit validation checks that all entries sum to zero. Orders are never changed: a trip adjustment or a missing food item becomes a new money order.
* **Three core models.** Money order (money movement between two or more entities), ledger (an entity with one or more accounts, each with a balance) and entity changelog (every balance update, so an entity's ledger can be rebuilt from the beginning).
* **Strongly consistent balances.** In 2016 Uber had a homegrown sharded MySQL but no way to guarantee strong consistency for ledger balances, so it built the store on DynamoDB. Each entity (spender, earner or business) is one row of about 1 KB with several sub-ledger accounts, and zero-balance sub-accounts are pruned to keep rows small.
* **Async, stateless services.** Money order creation, processing, collection and disbursement run as independent services over Kafka, with the money order store and the entity balance store as the two shared sources of truth. In-session flows use Cadence for synchronous payments.
* **Entity Fares.** Upstream systems did not enforce zero-sum, so Uber records a fare for every participating entity and enforces zero-sum at the point of computation.
* **Hot entities.** As B2B grew, many writes hit the same ledger row. A serialized batch-write mechanism gave a 10x throughput gain for these entities.
* **LedgerStore.** As audit requirements deepened, Uber built a custom append-only store that is verifiably immutable through cryptographic signatures, has tiered storage and shorter index lag. Writes fall into sealing windows of about 30 minutes. A signed manifest lists the records and their checksums, so any record changed, added or removed outside the system can be detected, and a window counts as closed only when four checksums match across two regions (LedgerStore 2.0). Corrections to a closed window go into a separate revision with a business justification, never into the window itself.
* **The migration.** Gulfstream launched in 2017 on DynamoDB, which became expensive. For a while it kept 12 weeks of hot data in DynamoDB and older data in TerraBlob, with LedgerStore receiving writes. Moving all ledger data since 2017 (1.2 PB of immutable records and 0.5 PB of indexes, more than a trillion entries) took two years with no downtime, using shadow validation and offline Spark validation of 760 billion records in a single job.
* **Ledger-as-a-Service.** Uber Cash, Uber Money and invoice-based settlement for Uber for Business reuse the same primitives as multi-tenant ledgers, some running for over seven years.

**What it costs.** Row-per-entity strong consistency made hot entities a real problem and forced row-size housekeeping. DynamoDB at Uber's scale was expensive enough to justify a tiered scheme and then a custom store. And a custom, signed ledger store is a platform team's worth of work to build and operate.

**Why this trade-off, probably.** Uber says it needed strongly consistent balances in 2016 and had no off-the-shelf answer, so it wrote its own store on DynamoDB. SOX-style audit then changed the requirement from "do not update rows" to "prove nothing was altered", which off-the-shelf databases do not offer, so it built LedgerStore. Generic, product-agnostic money orders and an instrument-agnostic payment interface let Uber add freight, grocery, hotels and ads without re-architecting. One row per entity keeps most money movements single-row writes †.

### PayPal: sharding and streaming infrastructure, no published ledger

**Logical vs physical.** Not published. PayPal has not described how its ledger records balances or how it settles with banks and networks.

**What is public.**

* **Hera.** The open-source [Hera](https://github.com/paypal/hera) data access gateway multiplexes connections for MySQL, Oracle and PostgreSQL. It protects databases from exhaustion by evicting poorly performing queries, routes read and write traffic, fails over transparently between replicas, and provides domain-agnostic sharding. Sharding reads the shard key from SQL bind names, hashes it into a "scuttle bin", and looks the bin up in a shard map. Rules: one shard key per transaction and no cross-shard joins. Resharding copies a bin, blocks its writes briefly, and updates the map.
* **Scale.** 2,000+ database instances, with Oracle at 800+ in a 2016 deck †.
* **Kafka.** Introduced in 2015, now more than 1,500 brokers, 20,000+ topics, about 2,000 MirrorMaker nodes and 85+ clusters, with about 1.3 trillion messages a day at the 2022 peak ([Scaling Kafka](https://developer.paypal.com/community/blog/scaling-kafka-to-support-paypals-data-growth/)). Uses include database synchronization, risk detection, application metrics and log aggregation. PayPal's APIs accept a `PayPal-Request-Id` header on POSTs for idempotency where supported.
* **JunoDB.** PayPal also open sourced a key-value store, [JunoDB](https://github.com/paypal/junodb), which is not described as its ledger.

**What it costs.** The rules fall on application teams: one shard key per transaction, and no joins across shards. The gateway is a critical dependency, and PayPal's own post notes that multiple frameworks, tech stacks and legacy applications make operating Kafka hard.

**Why this trade-off, probably †.** With a very large, old Oracle estate and thousands of applications, rewriting every app to understand sharding was not realistic. Putting the shard rules in one gateway let PayPal scale horizontally without changing each application's data model, at the cost of strict constraints on what a transaction may touch. Without a published ledger, I will not guess how it separates logical and physical money.

---

## 5. Consistency in Practice

| Company | Writes | Balance reads | Audit and reconciliation |
|---|---|---|---|
| Cash App | ACID per shard, eventual across | Not detailed | Books ledger |
| Stripe | Linearizable † | Cached projection † | 99.99% verified within four days |
| Adyen | ACID per cluster, async across † | Reporting database † | Spark and Hadoop batch |
| Airbnb ‡ | ACID per service, eventual across † | Read store under 10 s behind | Scala and Spark batch |
| Shopify | ACID per pod † | Pod MySQL and partners † | Reconcile with partners |
| Uber | Strong per entity, eventual across † | Strongly consistent | Sealed, signed windows |
| PayPal | ACID per shard † | Not published | Not published |

---

## 6. Designing Your Own

If you face this problem in a design review or an interview, these are the moves in the order I would try them.

1. **Keep the transaction on one shard.** Pick the shard key so the common money movement never leaves it.
2. **When it must cross, make each step local and retry-safe.** Claim an idempotency key first, post balanced entries, write an outbox row in the same transaction, and apply the other side asynchronously.
3. **Fix mistakes with new entries.** Never update or delete a posting.
4. **Reconcile continuously.** Compare cached balances to the sum of entries, and your records to your partners'.
5. **Reach for distributed transactions last,** or use a database that provides them, and budget for their latency and failure modes.

For the concurrency rules inside one shard, see [Isolation Levels for a Financial Ledger](/blog/ledger-isolation-levels-postgres-cockroachdb-django-rails-spring/).

---

## Presentation Slide Summary

Download the full deck: [PowerPoint](/downloads/payment-ledger-sharding-architectures.pptx) or [PDF](/downloads/payment-ledger-sharding-architectures.pdf) (20 slides).

Or page through it here:

<div style="position:relative;width:100%;padding-top:56.25%;margin:1.5rem 0;">
  <iframe src="/downloads/payment-ledger-sharding-architectures.pdf#view=Fit&amp;pagemode=none"
          title="Payment ledger sharding architectures slide deck"
          style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;"
          loading="lazy"></iframe>
</div>

* **Summary**: Seven companies, seven different answers: TwinLock, two-phase commit †, round-robin clusters, domain splits, pods, entity rows, and a sharding gateway.
* **The invariant**: Double-entry, entries summing to zero, appears in the Square, Stripe, Adyen, Airbnb and Uber ledgers.
* **Logical vs physical**: the ledger is the instant, exact record of who is owed what, money movement is the slow, external part, and reconciliation is the bridge between them.
* **The ledger is not always the database**: for Stripe and Adyen it is the system of record, for Airbnb it is derived from events ‡.
* **Custody shapes the problem** †: Shopify leans on reconciliation because its partners move the money.
* **Tamper evidence**: Uber's signed, sealed windows go beyond "we do not update rows".
* **The gap**: PayPal has not published a ledger design. Do not present anyone's guess as their architecture.
* **Closing hook**: "Choosing the database is the easy part. Deciding what happens between two shards is the architecture."

---

## Sources

* Cash App and Square: [Sharding Cash](https://developer.squareup.com/blog/sharding-cash/), [Remodeling Cash App Payments](https://developer.squareup.com/blog/remodeling-cash-app-payments/), [Books](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/)
* Stripe: [DocDB](https://stripe.dev/blog/how-stripes-document-databases-supported-99.999-uptime-with-zero-downtime-data-migrations), [Ledger](https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement)
* Adyen: [Accounting and reporting systems](https://dev.to/adyen/design-to-duty-the-accounting-and-reporting-systems-at-adyen-3fae), [Updating a 50 TB PostgreSQL database](https://www.adyen.com/knowledge-hub/updating-a-50-terabyte-postgresql-database)
* Airbnb: [Pay as a Local](https://airbnb.tech/payments/pay-as-a-local/), plus third-party summaries such as [GeeksforGeeks on idempotency](https://www.geeksforgeeks.org/system-design/airbnb-idempotency-avoiding-double-payments-in-a-distributed-payments-system/)
* Shopify: [Pods architecture](https://shopify.engineering/a-pods-architecture-to-allow-shopify-to-scale), [Resilient payment systems](https://shopify.engineering/building-resilient-payment-systems)
* Uber: [10 years of Uber's payments platform](https://www.uber.com/blog/ubers-payments-platform/), [LedgerStore migration](https://www.uber.com/blog/migrating-from-dynamodb-to-ledgerstore/), [How LedgerStore supports trillions of indexes](https://www.uber.com/blog/how-ledgerstore-supports-trillions-of-indexes/)
* PayPal: [Hera](https://github.com/paypal/hera), [Hera at QCon 2019](https://www.slideshare.net/slideshow/hera-presentation-at-qcon-new-york-2019/153127218), [Scaling Kafka](https://developer.paypal.com/community/blog/scaling-kafka-to-support-paypals-data-growth/)
