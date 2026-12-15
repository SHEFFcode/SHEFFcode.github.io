---
layout: post
title: "Amazon DynamoDB: History, Strengths, Weaknesses, and Uber's Balance Rows"
description: "From Amazon's 2004 holiday outages and the Dynamo paper to DynamoDB, with the advantages and disadvantages for payments and why Uber moved its ledger records off it."
date: 2026-12-14 09:20:00 -0500
image: '/images/payment-ledger-sharding.svg'
image_caption: 'A key-value store born from a shopping cart, later holding account balances'
tags: [Product, History, Tradeoffs]
---

Uber keeps each entity's balance in a single DynamoDB row. It also moved more than a trillion ledger entries **out** of DynamoDB. Both facts are instructive. This article is part of my comparison of [payment ledger and money movement architectures](/blog/payment-ledger-sharding-architectures/).

---

## 1. Who Created It and Why

Amazon's e-commerce platform suffered outages during the **2004 holiday season**, with overloaded relational databases a major cause. Amazon engineers, with CTO **Werner Vogels** among the authors, built **Dynamo**, an internal key-value store designed for predictable performance and availability, first used for services such as the shopping cart. They published the [Dynamo paper](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html) in 2007.

Many internal teams still avoided running it themselves, because provisioning and partition management were real work. **DynamoDB**, launched by AWS in **January 2012**, turned the ideas into a fully managed service. **Swami Sivasubramanian** was among its leaders.

Do not confuse the two. The original Dynamo was leaderless and eventually consistent. DynamoDB replicates each partition with a leader and offers strongly consistent reads.

---

## 2. Advantages

* **No servers to run.** No patching, failover or resharding to operate.
* **Predictable latency** at very large scale for key-based access.
* **Conditional writes.** `update only if version = 7` gives optimistic concurrency on a balance without explicit locks.
* **Strongly consistent reads** within a region, on request.
* **Transactions** across multiple items, up to 100 per call.
* **Streams** for change data capture, and replicated global tables.

## 3. Disadvantages

* **Design the access patterns first.** No joins and little ad-hoc querying. A new question may need a new index or a pipeline.
* **Global secondary indexes are eventually consistent** and cost extra throughput and storage.
* **400 KB item limit.** A row that collects sub-accounts must be pruned.
* **Hot partitions.** One very busy key is limited by per-partition throughput.
* **Cost at scale.** Per-request and index pricing adds up for large, write-heavy, long-retention data.
* **Lock-in.** It runs on AWS only.

---

## 4. Uber: Keeping Balances, Moving Records

```
┌────────────────────────────────────────────────────────────────────────┐
│                     UBER'S SPLIT, AS PUBLISHED                         │
├────────────────────────────────────────────────────────────────────────┤
│ BALANCES         DynamoDB: one row per entity, sub-accounts inside it, │
│                  plus a changelog that can rebuild the ledger          │
│ LEDGER RECORDS   moved from DynamoDB to LedgerStore, Uber's own        │
│                  append-only store built on Docstore                   │
└────────────────────────────────────────────────────────────────────────┘
```

In 2016 Uber chose DynamoDB because no sharded MySQL option it had then gave strong consistency for balances. Busy business accounts became hot rows, so Uber [batches their updates](https://www.uber.com/blog/high-throughput-processing/) in 250 millisecond windows: one read and one conditional write for many operations.

Ledger records went the other way. Uber's [migration to LedgerStore](https://www.uber.com/blog/migrating-from-dynamodb-to-ledgerstore/) moved over a trillion entries across two years without downtime and reports more than $6M a year in index savings.

---
## Sources

* [Werner Vogels: A Decade of Dynamo](https://www.allthingsdistributed.com/2017/10/a-decade-of-dynamo.html) · [AWS: Happy Birthday, DynamoDB](https://aws.amazon.com/blogs/aws/happy-birthday-dynamodb/)
* [Uber: Money movements with strong data consistency](https://www.uber.com/blog/money-scale-strong-data/)
