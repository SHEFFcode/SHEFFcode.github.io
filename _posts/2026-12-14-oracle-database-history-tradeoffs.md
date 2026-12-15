---
layout: post
title: "Oracle Database: History, Strengths, Weaknesses, and PayPal's Scale"
description: "How Larry Ellison, Bob Miner and Ed Oates turned a research paper into a commercial database, and the advantages and disadvantages of Oracle for payment systems."
date: 2026-12-14 09:10:00 -0500
image: '/images/payment-ledger-sharding.svg'
image_caption: 'The commercial database that carried a generation of financial systems'
tags: [Product, History, Tradeoffs]
---

Much of the world's money still moves through Oracle. In my comparison of [payment ledger and money movement architectures](/blog/payment-ledger-sharding-architectures/), it appears under PayPal: a 2016 PayPal deck cites more than 800 Oracle databases (I saw that figure only as a search excerpt, so treat it with care).

---

## 1. Who Created It and Why

In **1977**, **Larry Ellison, Bob Miner and Ed Oates** founded Software Development Laboratories. The founders had met at Ampex, and the name "Oracle" came from a CIA project code name they had worked with.

The opportunity was **E.F. Codd's 1970 paper** on the relational model. IBM had the research, but had not yet shipped a commercial product built on it. Ellison bet that a small company could get there first, with a database that used SQL and ran on many kinds of hardware.

| Year | Event |
|---|---|
| 1977 | Software Development Laboratories founded |
| Late 1970s | First commercial release, famously marketed as "Version 2" |
| 1979 | Company becomes Relational Software, Inc. |
| 1982 | Renamed Oracle Systems Corporation |

---

## 2. Advantages

* **Mature concurrency.** Multiversion reads mean readers do not block writers.
* **Real Application Clusters (RAC).** Several servers can work against one shared database.
* **High availability tooling.** Data Guard standby databases and online operations are long proven.
* **Rich features.** Partitioning, advanced indexing, PL/SQL, detailed diagnostics, and native sharding in recent releases.
* **Vendor support.** A contract and an escalation path, which regulated institutions value.

## 3. Disadvantages

* **Cost.** Core-based licensing and paid options shape how you scale.
* **Lock-in.** PL/SQL and Oracle-specific features make migration slow and risky.
* **Complexity.** It needs experienced administrators.
* **Clustering has limits.** RAC shares storage, and heavy writes to the same blocks cause traffic between nodes.
* **Connections are costly** when thousands of application servers each want a pool.

---

## 4. PayPal: Scale Through a Gateway

PayPal's open-source **Hera** gateway addresses the last three points from outside the database.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        WHAT HERA ADDS IN FRONT                         │
├────────────────────────────────────────────────────────────────────────┤
│ Connection multiplexing   use a database connection only while busy    │
│ Read/write split          send writes to one RAC node                  │
│ Sharding                  hash the shard key to a bin, map to a shard  │
│ Protection                evict bad queries, fail over between copies  │
└────────────────────────────────────────────────────────────────────────┘
```

The sharding rule is strict: one shard key per transaction, and no cross-shard joins. Hera also supports MySQL and PostgreSQL. How PayPal's ledger moves money across shards is not published.

---
## Sources

* [History of Information: Ellison founds SDL](https://historyofinformation.com/detail.php?id=935) · [EBSCO: Oracle Corporation](https://ebsco.com/research-starters/business-and-management/oracle-corporation) · [Computer History Museum](https://www.computerhistory.org/revolution/memory-storage/8/265)
* [PayPal Hera](https://github.com/paypal/hera) · [Hera at QCon 2019](https://www.slideshare.net/slideshow/hera-presentation-at-qcon-new-york-2019/153127218)
