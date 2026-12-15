---
layout: post
title: "Google Spanner: History, Strengths, Weaknesses, and Square's Books Ledger"
description: "Why Google built a globally distributed, strongly consistent database for its advertising business, how TrueTime works, and the trade-offs of using Cloud Spanner for a ledger."
date: 2026-12-14 09:00:00 -0500
image: '/images/payment-ledger-sharding.svg'
image_caption: 'Sharding handled by the database: the price is paid in commit latency and cloud commitment'
tags: [Product, History, Tradeoffs]
---

Most companies in my comparison of [payment ledger and money movement architectures](/blog/payment-ledger-sharding-architectures/) built something to get atomicity across shards, or to avoid needing it. Square's **Books** ledger took a third route: use a database that does it for you.

---

## Video Presentation & Narration Guide

*This section provides speaking cues and slide outlines for the companion video presentation.*

### Slide Breakdown & Speaker Cues
* **Slide 1: Ads Were the Money**:
  * *Speaker Hook*: "Google's advertising backend ran on manually sharded MySQL, and resharding it was painful."
* **Slide 2: TrueTime**:
  * *Speaker Hook*: "Instead of pretending clocks agree, measure how wrong they might be, and wait that long."
* **Slide 3: Books**:
  * *Speaker Hook*: "No application-level sharding: add nodes."
* **Slide 4: No Free Lunch**:
  * *Speaker Hook*: "Global consistency costs round trips."

---

## 1. Who Created It and Why

Spanner was built at **Google** and described in an [OSDI 2012 paper](https://research.google/pubs/spanner-googles-globally-distributed-database-2/) by a large team, with James C. Corbett as first listed author and Jeff Dean and Sanjay Ghemawat among the others.

Its first major customer was **F1**, a rewrite of Google's advertising backend that had been running on a manually sharded MySQL deployment. Google wanted horizontal scale **and** strong transactions, replicated across data centers, without application teams managing shards. SQL support grew over time, and it became a public service, **Cloud Spanner**, in 2017.

### TrueTime

Ordering transactions across the world needs agreement about time. TrueTime is an API that returns a time **interval** rather than a single instant, backed by several kinds of reference clocks. Spanner waits out the uncertainty before making a commit visible. The result is **external consistency**: if one transaction commits before another starts, everyone sees them in that order.

---

## 2. Advantages

* **Automatic sharding.** Data is split and rebalanced by the database.
* **ACID across shards,** with no application-level two-phase commit or sagas inside one database.
* **Strong consistency** across replicas and regions.
* **SQL, secondary indexes and interleaved tables** that keep child rows next to parents.
* **Managed operations** and very high availability.

## 3. Disadvantages

* **Commit latency.** Consensus, and especially multi-region replication, adds round trips.
* **Cost.** It is priced for systems that need what it offers.
* **Google Cloud only.**
* **Schema habits matter.** Sequential keys create write hotspots, so keys need to be spread out, for example with UUIDs.
* **Not a drop-in MySQL or PostgreSQL.** There is a PostgreSQL-compatible dialect, but behavior and features differ.

---

## 4. Square's Books

[Books](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/) is an immutable, double-entry accounting service on Spanner.

```
┌────────────────────────────────────────────────────────────────────────┐
│                       SCHEMA CHOICES SQUARE DESCRIBED                  │
├────────────────────────────────────────────────────────────────────────┤
│ UUID keys                     avoid write hotspots                     │
│ cursor_shard + timestamp      spread time-ordered writes               │
│ Interleaved book entries      co-located with their journal entries    │
│ Insert-only entries           corrections are new entries              │
└────────────────────────────────────────────────────────────────────────┘
```

Cash App, part of the same company, took the other path and sharded [MySQL with Vitess](/blog/mysql-vitess-history-tradeoffs/). The Books post dates from 2019, so current systems may differ.

---

## Sources

* [Spanner: Google's Globally-Distributed Database](https://research.google/pubs/spanner-googles-globally-distributed-database-2/)
* [Square: Books](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/)
