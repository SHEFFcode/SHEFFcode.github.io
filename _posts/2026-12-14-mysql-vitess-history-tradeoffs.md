---
layout: post
title: "MySQL and Vitess: History, Strengths, Weaknesses, and Sharding Payments"
description: "Who created MySQL and why, how InnoDB made it safe for money, what YouTube built Vitess to solve, what MyRocks changes underneath, and the advantages and disadvantages for a payment ledger."
date: 2026-12-14 09:50:00 -0500
image: '/images/payment-ledger-sharding.svg'
image_caption: 'MySQL underneath, a routing layer on top: the most common shape in this series'
tags: [Product, History, Tradeoffs]
---

MySQL shows up more than any other engine in my comparison of [payment ledger and money movement architectures](/blog/payment-ledger-sharding-architectures/). Cash App shards it with Vitess, Shopify splits it into pods, third-party summaries put it under Airbnb, and Uber's Docstore is built on top of it.

---

## 1. Who Created It and Why

**MySQL** was created by **Michael "Monty" Widenius, David Axmark and Allan Larsson**, with a first release in 1995. Widenius had been using a lightweight database called mSQL with his own low-level indexed storage routines, but mSQL lacked the indexing he needed. The team wrote a new SQL layer that kept an API similar to mSQL's, which made it easy for developers to switch. It is named after Widenius's daughter, My.

Its timing was ideal. It was fast, free to start with and simple to run, and it became the "M" in the LAMP stack that powered much of the early web.

| Year | Event |
|---|---|
| 1995 | First release by the founders of MySQL AB |
| 2008 | Sun Microsystems acquires MySQL AB for about $1 billion |
| 2009–2010 | Widenius starts the **MariaDB** fork; Oracle completes its purchase of Sun |

**InnoDB**, a storage engine created by Heikki Tuuri's company Innobase, brought transactions, crash recovery and row-level locking. It became the default engine in MySQL 5.5. For financial data, InnoDB is the part that matters.

---

## 2. Vitess: Sharding as a Layer

**Vitess** started inside **YouTube** around 2010, when peak traffic was about to exceed what the MySQL deployment could serve. Engineers including **Sugu Sougoumarane and Mike Solomon** first split reads from writes, then built a system that moved routing out of application code and into a proxy. It joined the Cloud Native Computing Foundation in 2018 and [graduated in 2019](https://www.cncf.io/announcements/2019/11/05/cloud-native-computing-foundation-announces-vitess-graduation/).

```
┌────────────────────────────────────────────────────────────────────────┐
│                          VITESS IN ONE PICTURE                         │
├────────────────────────────────────────────────────────────────────────┤
│   Application                                                          │
│        │  speaks the MySQL protocol                                    │
│        ▼                                                               │
│     vtgate          routes each query using the sharding key           │
│      │   │                                                             │
│      ▼   ▼                                                             │
│  vttablet  vttablet     one per MySQL instance                         │
│   MySQL     MySQL       each shard has a primary and replicas          │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 3. MyRocks: Swapping the Storage Engine

MySQL separates the SQL layer from the **storage engine**, so you can change how rows are stored on disk and keep SQL, replication and client protocols as they are. InnoDB stores data in B+ trees. **MyRocks** stores it in **RocksDB**, an embedded key-value store built on a **log-structured merge-tree (LSM tree)**.

**Where it came from.** Facebook ran MySQL with InnoDB across many petabytes, and on flash storage it hit two limits: space and write amplification. Updating one row in a B+ tree can read several pages, dirty several pages and write them back, and InnoDB also writes dirty pages twice to survive partial-page writes. Leaf pages that are only half full waste space, and compressed pages round up to a fixed size (a page that compresses to 5 KB still takes 8 KB). RocksDB had been built at Facebook for fast storage but had no replication or SQL layer, so Yoshinori Matsunobu's team integrated it as a MySQL storage engine, starting research in 2014 and [announcing MyRocks in 2016](https://engineering.fb.com/2016/08/31/core-data/myrocks-a-space-and-write-optimized-mysql-database/).

**How it differs from InnoDB.**

| | InnoDB (B+ tree) | MyRocks (LSM tree) |
|---|---|---|
| Writes | Update pages in place, so random reads and writes | Append to a log and in-memory buffer, then flush sorted files; compaction merges them in the background |
| Compression | Fixed page sizes, so some wasted space | No fixed pages; prefix-encoded keys, compressed per-key metadata |
| Per-row overhead | 13 bytes of metadata per record, uncompressed | 8 bytes per key and value, compressed, zeroed when not needed |
| Replication | Needs random reads to apply many updates | Can apply changes without reading first ("read-free replication", with row-based binary logging) |
| Bulk loading | Normal write path | Can write straight to the bottom level and skip compaction |
| Reads | Usually one tree lookup | May check several levels, so reads cost more |

**What it bought.**

* **Facebook:** about 50% less storage than compressed InnoDB for the same data on its user database (UDB) tier, which let it use roughly half as many servers. The migration was completed in 2017. In Facebook's LinkBench tests, MyRocks was about two times smaller than compressed InnoDB, with competitive throughput and orders of magnitude fewer bytes written. Those figures come from Facebook's own workloads.
* **Uber:** [Uber moved Schemaless and Docstore to MyRocks](https://www.uber.com/blog/mysql-to-myrocks-migration-in-uber-distributed-datastores/) starting in 2019. Disk was the bottleneck for them: InnoDB compression saved only about 5%, because the data was already compressed in their query engine layer, while MyRocks saved over 30% in benchmarks. Their posts say Docstore, where data is stored uncompressed, saw larger savings than Schemaless.

**What it cost.**

* **Migration work.** Uber had to upgrade its whole fleet from MySQL 5.7 to 8.0 first, because its backup tool (XtraBackup) only supports MyRocks from 8.0. The 5.7 to 8.0 upgrade took over a year. It then converted each table with bulk loading, compared per-table checksums, replayed live production queries and migrated partition by partition. It hit a case where the same query returned different results on InnoDB and RocksDB (a Percona bug, PS-7722) and said not every workload is a good candidate.
* **Locking differences.** Facebook's migration notes list queries that relied on InnoDB gap locks as something to remove, and row-based binary logging as a requirement. For a ledger, any `SELECT ... FOR UPDATE` pattern needs retesting on the new engine.
* **Read cost and CPU.** Reads may touch several levels, and compression and compaction use CPU. Facebook noted that decompression on read is not free, and that once space is no longer the bottleneck, CPU can become one. Uber describes the read performance as "acceptable", not better.
* **Availability.** MyRocks is not part of Oracle's MySQL builds. It ships in distributions such as Percona Server for MySQL and MariaDB †, so choosing it also means choosing the distribution.

**When it fits a ledger.** A ledger is mostly inserts, which suits an LSM tree well, and it keeps data for years, so space matters. The risks are the ones above: operational maturity (fewer people have run it), different locking behavior, and tooling that has to support it. It is a storage cost optimization, not a change to the SQL model or to how Vitess shards.

---

## 4. Advantages

* **Mature transactions.** InnoDB gives ACID transactions, `SELECT ... FOR UPDATE` and unique constraints, which cover most single-shard ledger needs.
* **Well understood.** Decades of tooling, documentation and hiring pool.
* **Fast primary-key access.** InnoDB clusters rows by primary key, which suits reading an account and its recent entries together.
* **Replication everywhere.** Read replicas and binlog-based change data capture are standard. Shopify streams its binlogs into Kafka.
* **A proven path to scale.** Vitess, or application-level pods, take it to hundreds of shards.

## 5. Disadvantages

* **No native horizontal scaling.** A single primary takes all writes until you add sharding, which is a project of its own.
* **Cross-shard atomicity is your problem.** Vitess cross-shard commits are best effort by default. [Cash App](https://developer.squareup.com/blog/sharding-cash/) rewrote money movement so it never needed one.
* **Locking surprises.** The default isolation level is Repeatable Read, and InnoDB's gap locks can cause deadlocks that are hard to predict. [Cash App also wrote about distributed deadlocks](https://developer.squareup.com/blog/abstracting-sharding-with-vitess-and-distributed-deadlocks/) caused by locks held across shards.
* **Abstraction leaks.** A query without the sharding key fans out to every shard. It looks innocent in code and is expensive in production.
* **Licensing and stewardship.** Oracle owns MySQL. The community edition is GPL, and MariaDB has diverged enough that it is not a drop-in equivalent for every feature.

---

## 6. Who in the Series Uses It

| Company | How |
|---|---|
| Cash App | Vitess, keyed by customer, with [TwinLock](https://developer.squareup.com/blog/remodeling-cash-app-payments/) to keep the two sides of a payment in step |
| Shopify | [Pods](https://shopify.engineering/a-pods-architecture-to-allow-shopify-to-scale) keyed by `shop_id`, each with its own MySQL |
| Airbnb | MySQL on Amazon RDS, according to third-party summaries |
| Uber | [Docstore](https://www.uber.com/blog/dynamodb-to-docstore-migration/), built on MySQL, stores financial records; Uber has also moved Schemaless and some Docstore instances to the [MyRocks engine](https://www.uber.com/blog/mysql-to-myrocks-migration-in-uber-distributed-datastores/) (see section 3) |
| PayPal | Supported by the Hera gateway |

---

## Presentation Slide Summary & Video Outro

* **Use it when** your money movement can be designed to stay on one shard and you have people who can operate sharded MySQL.
* **Be careful when** transfers routinely cross shards, or queries often lack the sharding key.
* **Closing hook**: "Vitess can hide the shards from your code. Your ledger still has to know they are there."

**Read next:** [the architecture comparison](/blog/payment-ledger-sharding-architectures/) · [PostgreSQL](/blog/postgresql-history-tradeoffs/) · [Google Spanner](/blog/google-spanner-history-tradeoffs/)

## Sources

* [The History of MySQL AB](https://dri.es/node/1516) · [MySQL at 30](https://www.theregister.com/2025/05/06/30_years_mysql/) · [MySQL on Wikipedia](https://en.wikipedia.org/wiki/MySQL)
* [Vitess history](https://vitess.io/docs/overview/history/)
* MyRocks: [MyRocks: a space- and write-optimized MySQL database](https://engineering.fb.com/2016/08/31/core-data/myrocks-a-space-and-write-optimized-mysql-database/) (Facebook, 2016), [Migrating a database from InnoDB to MyRocks](https://engineering.fb.com/2017/09/25/core-data/migrating-a-database-from-innodb-to-myrocks/) (Facebook, 2017), [MySQL to MyRocks migration in Uber's distributed datastores](https://www.uber.com/blog/mysql-to-myrocks-migration-in-uber-distributed-datastores/)
