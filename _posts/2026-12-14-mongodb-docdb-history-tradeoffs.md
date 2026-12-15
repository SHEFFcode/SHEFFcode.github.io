---
layout: post
title: "MongoDB and Stripe's DocDB: History, Strengths, Weaknesses, and Payments at Scale"
description: "Why the DoubleClick veterans behind 10gen built MongoDB, how Stripe turned MongoDB Community into DocDB, and the advantages and disadvantages of a document database for money."
date: 2026-12-14 09:30:00 -0500
image: '/images/payment-ledger-sharding.svg'
image_caption: 'A document database, turned into an internal platform with its own proxy and migration service'
tags: [Product, History, Tradeoffs]
---

The surprise in my comparison of [payment ledger and money movement architectures](/blog/payment-ledger-sharding-architectures/) is that one of the largest payment processors runs on a document database. Stripe's **DocDB** is built on MongoDB Community.

One naming note: Stripe's DocDB is its own internal service. It is not Amazon DocumentDB.

---

## Video Presentation & Narration Guide

*This section provides speaking cues and slide outlines for the companion video presentation.*

### Slide Breakdown & Speaker Cues
* **Slide 1: Born From Ad Tech**:
  * *Speaker Hook*: "The founders had served hundreds of thousands of ads a second and were tired of bending relational databases to do it."
* **Slide 2: Documents and Shards**:
  * *Speaker Hook*: "Store what you read together, and split it by a shard key from the start."
* **Slide 3: DocDB**:
  * *Speaker Hook*: "Stripe did not just run MongoDB. It built a database service around it."
* **Slide 4: The Trade**:
  * *Speaker Hook*: "Flexibility moves responsibility for data rules into your code."

---

## 1. Who Created It and Why

MongoDB was created by **10gen**, founded in **2007** by **Dwight Merriman, Eliot Horowitz and Kevin Ryan**. Merriman and Ryan had led **DoubleClick**, where Horowitz also worked, and the team had hit the limits of relational databases while scaling an ad platform.

The database was originally one component of a planned platform-as-a-service product. The team saw that the database was the valuable part, dropped the platform, and open sourced MongoDB in **2009**.

| Year | Event |
|---|---|
| 2007 | 10gen founded |
| 2009 | MongoDB released as open source |
| 2013 | Company renamed MongoDB, Inc. |
| 2018 | Multi-document transactions arrive in 4.0; license changes from AGPL to the **SSPL**, which the Open Source Initiative does not consider open source |

---

## 2. From MongoDB to DocDB

Stripe's [DocDB post](https://stripe.dev/blog/how-stripes-document-databases-supported-99.999-uptime-with-zero-downtime-data-migrations) describes a database service with more than **2,000 shards**, holding thousands of collections.

```
┌────────────────────────────────────────────────────────────────────────┐
│                         DOCDB, SIMPLIFIED                              │
├────────────────────────────────────────────────────────────────────────┤
│  Product services                                                      │
│        ▼                                                               │
│  Database proxy (Go)  ──── looks up ───► chunk metadata service        │
│        ▼                                                               │
│  mongod shards                                                         │
│        ▼                                                               │
│  oplog ──► Kafka ──► S3     (change data capture)                      │
│                                                                        │
│  Data movement service migrates chunks between shards while serving    │
└────────────────────────────────────────────────────────────────────────┘
```

The lesson is that the engine is a small part of the design. Routing, chunk metadata and online migration are what make it work at that size.

A caution: Stripe has described its [Ledger](https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement) and DocDB separately. The Ledger post does not say which storage engine it uses.

---

## 3. Advantages

* **Flexible schema.** Different products can evolve their records without a central migration for every field.
* **Single-document atomicity.** A payment and its embedded details update together with no join.
* **Sharding is part of the design.** MongoDB was built with shard keys and balancing in mind.
* **Good change stream.** The oplog makes change data capture straightforward.
* **Transactions when needed.** Multi-document transactions exist, including across shards since version 4.2.

## 4. Disadvantages

* **Integrity rules mostly live in your code.** Schema validation exists, but there are no foreign keys. A double-entry invariant spanning documents needs application discipline.
* **Cross-shard transactions cost latency** and add failure cases. Design so that the common path avoids them.
* **Shard key choice is hard to change.** A poor key creates hot shards.
* **Document size limit of 16 MB.** An ever-growing array of ledger entries inside one document will not work; entries need to be their own documents.
* **Licensing.** SSPL matters if you plan to offer the database as a service.

---

## Sources

* [MongoDB: our story](https://www.mongodb.com/company/our-story) · [MongoDB Inc. on Wikipedia](https://en.wikipedia.org/wiki/MongoDB_Inc.)
* [Stripe: DocDB and zero-downtime data migrations](https://stripe.dev/blog/how-stripes-document-databases-supported-99.999-uptime-with-zero-downtime-data-migrations)
