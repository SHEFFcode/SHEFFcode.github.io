---
layout: post
title: "Redis in Payment Systems: History, Strengths, and Where It Should Not Be Trusted"
description: "Why Salvatore Sanfilippo built Redis, how its license has changed, and the advantages and disadvantages of using it alongside a payment ledger."
date: 2026-12-14 08:50:00 -0500
image: '/images/payment-ledger-sharding.svg'
image_caption: 'Fast locks, checkpoints and caches next to the ledger, not instead of it'
tags: [Product, History, Tradeoffs]
---

Redis appears in my comparison of [payment ledger and money movement architectures](/blog/payment-ledger-sharding-architectures/) as a helper, never as the ledger. Revolut keeps consumer checkpoints in it, Shopify gives each pod its own, and Uber uses it for speed in processing.

For internals, pipelining, clustering and the Valkey fork, see my deep dive: [Redis vs. Valkey](/blog/redis-vs-valkey-architecture-internals-history/). This article covers origins and trade-offs.

---

## 1. Who Created It and Why

**Salvatore Sanfilippo** (antirez), an Italian programmer, built Redis in **2009**. He was trying to scale a real-time web log analyzer, LLOOGG, and the traditional database approach was struggling with the workload. He prototyped an in-memory store that could maintain lists and update them quickly, and that became Redis.

| Year | Event |
|---|---|
| 2009 | First release, under the BSD license |
| 2020 | Sanfilippo steps back as maintainer |
| 2024 | Redis Ltd. moves to source-available licenses; the Linux Foundation launches the **Valkey** fork; Sanfilippo rejoins Redis late in the year |
| 2025 | Redis 8 adds **AGPLv3** as a licensing option |

---

## 2. Advantages

* **Very low latency.** Data is in memory.
* **Atomic operations** on rich structures; commands execute one at a time on the main thread.
* **Expiry built in,** which suits sessions, rate limits and short-lived keys.
* **Useful coordination tools:** `SET ... NX PX` locks, Lua scripts, streams.
* **Simple to adopt.**

## 3. Disadvantages

* **Durability is configurable and limited.** With periodic fsync, recent writes can be lost in a crash.
* **Asynchronous replication.** A failover can drop acknowledged writes, including a lock.
* **Memory is expensive** compared with disk.
* **Multi-key operations in a cluster** require the keys to share a hash slot.
* **Locks are not safety.** A paused process can act after its lock has expired.

---

## 4. Using It Safely Next to a Ledger

```
┌────────────────────────────────────────────────────────────────────────┐
│                     WHERE THE TRUTH SHOULD LIVE                        │
├────────────────────────────────────────────────────────────────────────┤
│ REDIS      rate limits, caches, checkpoints, a first-line lock         │
│ DATABASE   balances, postings, idempotency keys, unique constraints    │
└────────────────────────────────────────────────────────────────────────┘
```

The test: if Redis lost everything right now, would any money be wrong? If the answer is yes, that data belongs in the database. Where a Redis lock protects a money operation, back it with a database constraint or a fencing token.

---

## Presentation Slide Summary & Video Outro

## Sources

* [Valkey: history of the project](https://valkey.io/topics/history/) · [Redis: AGPLv3 announcement](https://redis.io/blog/agplv3/) · [Redis: welcome back, antirez](https://redis.io/blog/welcome-back-to-redis-antirez/)
