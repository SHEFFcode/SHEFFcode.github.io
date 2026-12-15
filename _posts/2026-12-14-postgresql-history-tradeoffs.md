---
layout: post
title: "PostgreSQL: History, Strengths, Weaknesses, and Life as a Ledger Database"
description: "Why Michael Stonebraker's team built POSTGRES at Berkeley, how it gained SQL, and the advantages and disadvantages of PostgreSQL for payment systems like Adyen's and Revolut's."
date: 2026-12-14 09:40:00 -0500
image: '/images/payment-ledger-sharding.svg'
image_caption: 'From a Berkeley research project to the accounting database behind global payments'
tags: [Product, History, Tradeoffs]
---

Adyen runs its accounting on PostgreSQL clusters, Revolut built an event store on it, and PayPal's Hera gateway supports it. This article is part of my comparison of [payment ledger and money movement architectures](/blog/payment-ledger-sharding-architectures/).

---

## 1. Who Created It and Why

PostgreSQL began as **POSTGRES** at the **University of California, Berkeley**, led by **Michael Stonebraker**, who had earlier led the Ingres project. Implementation began in **1986**, sponsored by DARPA, the Army Research Office, the National Science Foundation and ESL.

The goal was to move past the limits of the relational systems of the time: support for richer data types, the ability for users to **extend** the database with their own types, operators and index methods, and rules that let the database react to changes. That extensibility is still PostgreSQL's signature.

| Year | Event |
|---|---|
| 1986 | POSTGRES implementation begins at Berkeley |
| 1994 | **Andrew Yu and Jolly Chen** add an SQL interpreter; released as Postgres95 |
| 1996 | Renamed **PostgreSQL** |

The Berkeley project ended because maintaining the prototype was taking time away from database research. An open-source community picked it up and has run it since. No single company owns it. See the [official history](https://www.postgresql.org/docs/current/history.html).

---

## 2. Advantages

* **Strong transactions.** MVCC means readers do not block writers. The `SERIALIZABLE` level uses Serializable Snapshot Isolation, which also catches write skew.
* **The database enforces your rules.** Check constraints, unique and exclusion constraints, foreign keys and triggers keep bad ledger rows out even when application code is wrong.
* **Declarative partitioning.** Range partitioning by time suits append-only tables. Old partitions can be detached and archived. Revolut described monthly partitions managed with `pg_partman`.
* **Transactional DDL.** Most schema changes can roll back.
* **Extensible and permissively licensed.** Extensions add time series, vectors and more, under a BSD-style license.
* **Useful primitives.** `LISTEN/NOTIFY`, logical replication and `SKIP LOCKED` let you build queues and outboxes inside the database.

## 3. Disadvantages

* **Vacuum.** Updates and deletes leave dead row versions. Autovacuum must keep up, and transaction ID wraparound has to be monitored on busy systems.
* **Connections are expensive.** Each is a server process, so large fleets need a pooler such as PgBouncer.
* **No built-in sharding.** You shard in the application or add an extension such as Citus. Cross-server atomicity needs two-phase commit or an asynchronous design.
* **Major upgrades take planning.** At large sizes this is a serious project; Adyen wrote about [updating a 50 TB database](https://www.adyen.com/knowledge-hub/updating-a-50-terabyte-postgresql-database).
* **Default isolation is Read Committed.** A read-then-write balance check without a lock can lose updates.

---

## 4. Who in the Series Uses It

```
┌────────────────────────────────────────────────────────────────────────┐
│                      TWO VERY DIFFERENT USES                           │
├────────────────────────────────────────────────────────────────────────┤
│ ADYEN     accounting clusters, written round-robin;                    │
│           jobs exchange messages to move money across clusters         │
│                                                                        │
│ REVOLUT   an event store: monthly partitions, 4-year retention,        │
│           chosen over Kafka so events stay consistent with state       │
└────────────────────────────────────────────────────────────────────────┘
```

Revolut has not published its ledger design, so the event store should not be read as one.

---

## Sources

* [PostgreSQL: A Brief History](https://www.postgresql.org/docs/current/history.html)
* [Adyen: accounting and reporting systems](https://dev.to/adyen/design-to-duty-the-accounting-and-reporting-systems-at-adyen-3fae)
* [Revolut: Event Streaming, the hard way](https://www.slideshare.net/slideshow/event-streaming-the-hard-way-by-csar-luis-alvargonzlez-revolut/234255607)
