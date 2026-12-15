---
layout: post
title: "Polyglot Fintech Part 15: Pointer Chasing & Memory Layout: Python, Ruby, Java (Project Valhalla), and Rust"
description: "Two loops with the same Big-O can differ by an order of magnitude. How Python lists, Ruby arrays, Java object references (and what Project Valhalla value classes change) and Rust Vecs lay out a financial ledger, and what that means for cache misses."
date: 2026-12-14 10:00:00 -0500
image: '/images/pointer-chasing.svg'
image_caption: 'An array scan streams through cache lines; a linked list waits on every hop'
tags: [Tradeoffs, Hardware, JVM]
---

Take a ledger of ten million transactions and add up the settled amounts. Store the data in an array and the loop finishes in a few milliseconds per million entries. Store the same data in a linked list and the loop does the same number of additions, yet it can run an order of magnitude slower or worse. Big-O says the two are identical, because both are O(n). The difference is **pointer chasing**, and it shapes how every runtime in this series lays out data.

In this fifteenth installment of our **Polyglot Fintech Architecture Series**, we explain what the CPU is doing, why contiguous memory wins, how **Python 3.14+**, **Ruby 3.4+**, **Java 26+** (including what **Project Valhalla** will change) and **Rust 1.85+** each store a list of transactions, and how to measure the effect in your own code instead of taking anyone's word for it.

---

## What Pointer Chasing Is

A processor is far faster than main memory, so it keeps recently used data in small, fast **caches**. Memory moves between levels in **cache lines**, typically 64 bytes (Apple's M-series cores use 128). Asking for one `i64` brings its whole neighbourhood along, which means the next seven are already in the cache.

Approximate costs, which vary by CPU but not by much in order of magnitude:

| Level | Typical latency | Size |
|---|---|---|
| L1 data cache | ~4–5 cycles (about 1 ns) | tens of KB per core |
| L2 cache | ~12–15 cycles (a few ns) | hundreds of KB to a few MB |
| L3 cache | ~40–70 cycles (10–25 ns) | tens of MB, shared |
| Main memory (DRAM) | ~200–300+ cycles (60–100+ ns) | gigabytes |

A cache miss that goes to DRAM costs as much as a hundred or more arithmetic instructions. Pointer chasing is the access pattern that suffers it repeatedly: **following a reference to find the next piece of data, where the address of that data is only known after the previous load completes**.

```
┌────────────────────────────────────────────────────────────────────────┐
│  CONTIGUOUS ARRAY: one 64-byte cache line holds 8 x i64                │
│                                                                        │
│  ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐                     │
│  │ 125 │  99 │  45 │   7 │ 800 │  23 │  61 │   5 │ ◄ one fetch,        │
│  └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘   8 elements        │
│  The next line is predictable, so the hardware prefetches it early.    │
├────────────────────────────────────────────────────────────────────────┤
│  LINKED DATA: every hop depends on the one before it                   │
│                                                                        │
│  [head] ───► [node A] ───────► [node B] ──────► [node C] ───► ...      │
│  0x1000      0x7f3a20          0x2b9c10         0x61e040               │
│                                                                        │
│  The CPU cannot start loading B until A has arrived, because B's       │
│  address is inside A. Each hop can be a full cache miss.               │
└────────────────────────────────────────────────────────────────────────┘
```

Two separate effects make the array so much faster:

* **Spatial locality.** One cache line serves several elements, so a scan pays one miss per eight 8-byte values instead of one per value.
* **Memory-level parallelism.** The addresses of an array scan are independent and predictable, so the CPU's hardware prefetcher and out-of-order engine keep many loads in flight at once. In a dependent chain, there is exactly one outstanding load at a time, so each miss's full latency is paid in sequence.

A linked list is not *always* slow. If its nodes were allocated back to back (a bump-pointer allocator or a fresh arena), the nodes sit close together in memory and the list behaves almost like an array. The cost appears when nodes are scattered, after the heap has been used, fragmented or reordered. That is why microbenchmarks on a freshly built list can look better than the same list in a production process that has been running for days.

---

## The Fintech Task

One task in four layouts per language: **sum the settled transaction amounts** over a large ledger. For the hot loop we use integer minor units (cents) rather than a decimal object. That is standard practice for money anyway, and it keeps the comparison about memory layout rather than decimal arithmetic.

For each language you will see two shapes of the same data:

* **Array of structures (AoS):** a collection of transaction objects, which is how most application code models data.
* **Structure of arrays (SoA, "columnar"):** one packed array per field, so a loop that only needs `amount` and `settled` touches only those.

---

## 1. Python 3.14+

A Python `list` is an array of **pointers** to separate heap objects. Even a list of plain integers is a list of references. `Decimal` instances and dataclass objects are each their own allocation, so iterating a `list[Transaction]` loads a pointer, then the object, then its attributes:

```python
# python/ledger_scan.py
from dataclasses import dataclass
from decimal import Decimal
import numpy as np

@dataclass(frozen=True, slots=True)
class Transaction:
    tx_id: str
    settled: bool
    amount: Decimal

# Array of structures: the list holds pointers; each Transaction and Decimal lives elsewhere
def total_settled_objects(txs: list[Transaction]) -> Decimal:
    return sum((tx.amount for tx in txs if tx.settled), Decimal(0))

# Structure of arrays: two contiguous NumPy columns, scanned in C with no per-element objects
def total_settled_columns(amount_cents: np.ndarray, settled: np.ndarray) -> int:
    return int(amount_cents[settled].sum())

amount_cents = np.fromiter((int(tx.amount * 100) for tx in txs), dtype=np.int64)
settled = np.fromiter((tx.settled for tx in txs), dtype=np.bool_)
```

* The standard library's `array.array('q', ...)` also stores values packed, but iterating it in a Python loop still creates a Python `int` per element. For real speed you need the loop to run in C, which is what NumPy (or a similar library) provides.
* `__slots__` (used above) removes the per-instance `__dict__`, which shrinks each object and removes one more pointer to follow.
* Python's `dict` is already cache-friendly: since 3.6 it stores entries in a compact array with a separate index table, rather than chaining nodes.

---

## 2. Ruby 3.4+

A Ruby `Array` stores `VALUE` slots. Small integers (Fixnums), `true`, `false`, `nil`, symbols and most floats are **immediate values**: the data is encoded in the slot itself, so there is nothing to follow. Strings, `BigDecimal` and instances of your own classes are heap objects and need a pointer chase:

```ruby
# ruby/ledger_scan.rb
Transaction = Struct.new(:tx_id, :settled, :amount_cents)

# Array of structures: every element is a reference to a separate Struct object
def total_settled_objects(txs)
  txs.sum { |tx| tx.settled ? tx.amount_cents : 0 }
end

# Structure of arrays: Arrays of Integers and booleans hold their data directly in the slots,
# so scanning them follows no pointers
def total_settled_columns(amount_cents, settled)
  total = 0
  amount_cents.each_with_index { |cents, i| total += cents if settled[i] }
  total
end

amount_cents = txs.map(&:amount_cents)
settled      = txs.map(&:settled)
```

* An `Array` of Fixnums is effectively contiguous, which is why columnar layouts help Ruby more than you might expect from its reputation.
* `BigDecimal` is a heap object, so a list of `BigDecimal` amounts is a list of pointers. Integer cents avoid this.
* The interpreter overhead per iteration is large compared with the memory cost, so the layout matters less than in compiled languages for small data, and more as the ledger outgrows the cache.

---

## 3. Java 26+

A Java `List<Transaction>` is an array of **references**, and every `Transaction` is a separate heap object with a 12 to 16 byte header. A single element can fan out into several hops: the reference, the record, its `String` (which points to a `byte[]`) and its `BigDecimal` (which may point to a `BigInteger`):

```java
// java/src/main/java/com/fintech/ledger/LedgerScan.java
package com.fintech.ledger;

import java.math.BigDecimal;
import java.util.List;

public class LedgerScan {

    public record Transaction(String txId, boolean settled, BigDecimal amount) {}

    // Array of structures: reference -> Transaction -> BigDecimal, scattered across the heap
    public static BigDecimal totalSettledObjects(List<Transaction> txs) {
        BigDecimal total = BigDecimal.ZERO;
        for (Transaction tx : txs) {
            if (tx.settled()) {
                total = total.add(tx.amount());
            }
        }
        return total;
    }

    // Structure of arrays: two primitive arrays, laid out contiguously with no object headers
    public record LedgerColumns(long[] amountCents, boolean[] settled) {

        public long totalSettled() {
            long sum = 0;
            for (int i = 0; i < amountCents.length; i++) {
                if (settled[i]) {
                    sum += amountCents[i];
                }
            }
            return sum;
        }
    }
}
```

* `long[]` and `boolean[]` are the only contiguous, header-free storage the JVM gives you today. A simple loop over them is also a candidate for JIT auto-vectorization.
* **Allocation order helps, but does not guarantee anything.** HotSpot allocates by bumping a pointer in the young generation, and copying collectors tend to keep related objects close together, so a freshly built `ArrayList<Transaction>` is often better laid out than the worst case. Long-lived, churned heaps lose that.
* `LinkedList<Transaction>` is worse still: each element adds a node object (with `prev` and `next` pointers) on top of the transaction object.
* Project Valhalla is about to change this model. See the next section.

### Project Valhalla: Value Classes and Memory Layout

The root cause on the JVM is **object identity**. Every Java object has an identity (a header, a unique address, a lock), so the JVM must keep each one as a separate heap object and refer to it by pointer, even when it is just two numbers. Project Valhalla attacks that cause directly with **value classes**, defined in JEP 401. A value class gives up identity, and in exchange the JVM is allowed to change how it is stored.

```java
// Today: an identity class. Every Cents lives in its own heap object behind a reference.
record Cents(long amount) {}

// With JEP 401 (preview, --enable-preview): a value class. No identity, so the JVM MAY store it inline.
value record Cents(long amount) {}

Cents[] amounts = new Cents[1_000_000]; // may be laid out like a long[] instead of an array of references

long total = 0;
for (Cents c : amounts) {
    total += c.amount();                // may compile to a plain scan over packed longs
}
```

**Array versus `ArrayList`: where the benefit shows up first.** The same value class behaves very differently depending on the container:

```java
value record Cents(long amount) {}

Cents[] array = new Cents[1_000_000];            // the JVM MAY flatten this: packed values, no per-element pointer
List<Cents> list = new ArrayList<>(1_000_000);   // still an array of REFERENCES until generics can specialize
```

| | `Cents[]` | `ArrayList<Cents>` |
|---|---|---|
| **Today (identity `record`)** | An array of references to separate heap objects | An array of references to separate heap objects, plus a wrapper |
| **With a value class (JEP 401)** | May be flattened into a packed layout, so a scan streams through memory | Elements may be scalarized in short-lived code, but the list's internal storage stays an array of references because generics are still erased |
| **Why** | The array's element type is known to the JVM, so it can choose an inline layout | `ArrayList<E>` stores `Object` internally. Fixing that needs generics specialization, which is separate planned work |

So the practical order of benefit is: **arrays of value classes first, `ArrayList<ValueType>` later, if and when generics specialization arrives.** If you want flat storage as early as possible, hold small domain types in arrays (or in your own array-backed structure), not in `List`.

**What a value class is:**

* Declared with the `value` modifier (`value class`, or `value record`).
* All instance fields are implicitly `final` and must be assigned before construction completes.
* No `synchronized` methods, and no identity-based operations. `==` on two value objects of the same class compares their **field values**, not addresses (use `equals` for domain equality).
* With preview enabled, several value-based JDK classes, including the primitive wrappers and `LocalDate`, become value classes.

**What the JVM may do with it:**

* **Scalarize** a value object into its fields in registers and locals, so no allocation happens for short-lived values such as intermediate `Cents` or a pair returned from a method.
* **Flatten** it into a compact inline representation inside a field or array element, which removes the pointer and the object header and restores contiguous layout.

These are optimizations, not guarantees. Reports on the JEP say flattening is limited by atomicity (the JVM must not let a reader see a half-written value), and that the encoding available on typical hardware may be as small as 64 bits including a null flag. In practice that means **small values flatten best**, while a wide `Transaction` that contains a `String` and a `BigDecimal` still holds references to identity objects. Flattening it would inline the references themselves, not the text or the number behind them.

**What to expect, and what not to expect yet:**

* **Status.** JEP 401 is a preview feature, reported as integrated into JDK 28 and disabled unless you run with `--enable-preview`. Check [openjdk.org/jeps/401](https://openjdk.org/jeps/401) and your JDK's release notes for the current state, because this area moves between releases.
* **Layout wins are conditional.** The JVM flattens when it can and falls back to ordinary allocation otherwise, especially during warmup. Measure instead of assuming.
* **Nulls are the hard part.** A reference can be `null`, which needs a spare bit that a packed `long` does not have. Fully dense arrays and fields depend on planned follow-up work on null-restricted types. I could not confirm the status of that follow-up work, so treat it as not yet available.
* **Generics are the other half.** `List<Cents>` is still a list of erased references until generics can specialize over value types. Planned work on this is separate from JEP 401, so do not assume `ArrayList<Money>` becomes flat.
* **Migration risk.** Code that relies on identity breaks on value classes: `synchronized` on a wrapper, `==` expecting reference comparison, identity-keyed maps and weak references. Money and ID types are the likely first candidates for `value record`, and also where an identity assumption would be most dangerous.

**Practical guidance for a Java ledger today:**

* Keep hot loops on `long[]` and `double[]` columns. That works on every JDK and is the layout the JVM will be best at flattening to later.
* Model small domain types (`Cents`, `AccountId`, `Quantity`) as plain `record`s now, in a way that does not depend on identity, so that adding `value` later is a one-word change.
* Do not store money as `Double` or rely on `Integer`/`Long` identity.
* Re-run your JMH benchmarks when you adopt value classes. The benefit depends on the data shape, and it is mostly an allocation and GC win (fewer objects means a smaller graph for the collector, as discussed in [Part 10](/blog/polyglot-fintech-part-10-garbage-collection-latency/)).

---

## 4. Rust 1.85+

A `Vec<T>` stores `T` **inline** in one allocation, so scanning it is a sequential read. Rust makes the cost of each alternative explicit in the type:

```rust
// rust/src/ledger_scan.rs
use std::collections::LinkedList;

pub struct Transaction {
    pub tx_id: String,    // pointer + length + capacity inline; the text itself is on the heap
    pub settled: bool,
    pub amount_cents: i64,
}

// Array of structures: Transactions stored inline, 40 bytes apart (about 1.6 per cache line)
pub fn total_vec(txs: &[Transaction]) -> i64 {
    txs.iter().filter(|t| t.settled).map(|t| t.amount_cents).sum()
}

// Pointer chasing: every element is its own heap allocation behind a pointer
pub fn total_boxed(txs: &[Box<Transaction>]) -> i64 {
    txs.iter().filter(|t| t.settled).map(|t| t.amount_cents).sum()
}

// Pointer chasing in the extreme: each node holds next/prev pointers to scattered nodes
pub fn total_list(txs: &LinkedList<Transaction>) -> i64 {
    txs.iter().filter(|t| t.settled).map(|t| t.amount_cents).sum()
}

// Structure of arrays: 8 amounts per cache line, and the scan never touches tx_id
pub struct LedgerColumns {
    pub amount_cents: Vec<i64>,
    pub settled: Vec<bool>,
}

pub fn total_columns(c: &LedgerColumns) -> i64 {
    c.amount_cents
        .iter()
        .zip(&c.settled)
        .filter(|(_, &settled)| settled)
        .map(|(&cents, _)| cents)
        .sum()
}
```

* The four functions have the same body and wildly different memory behaviour. In Rust the layout is a property of the **type** (`Vec<T>` versus `Vec<Box<T>>` versus `LinkedList<T>`), which makes it visible in code review.
* Rust's own documentation says of `LinkedList` that it is almost always better to use `Vec` or `VecDeque`, because they are faster, use less memory and are more cache-friendly.
* The array-of-structures version still drags `tx_id` through the cache, because each 40-byte struct is loaded whole. The columnar version reads about five times fewer cache lines for the same sum.

---

## Cross-Language Summary: Can You Store Small Structs Inline?

| | Python 3.14+ | Ruby 3.4+ | Java 26+ today | Java with Valhalla | Rust 1.85+ |
|---|---|---|---|---|---|
| **Default list of records** | Array of pointers to objects | Array of `VALUE` slots; objects are pointers | Array of references to objects | Same, until a type is made `value` | Inline contiguous structs (`Vec<T>`) |
| **Per-object overhead** | Large (header, refcount, `__dict__` unless `slots`) | Heap slot per object | 12 to 16 byte header | None for flattened values | None |
| **Immediate small values** | No (ints are objects, small ones cached) | Yes: Fixnum, flonum, `true`/`false`/`nil` | Only primitives (`long`, `double`) | Small value classes may be flattened | Everything is a value |
| **Packed numeric arrays** | NumPy, `array.array` | None in core (parallel Integer arrays, `pack`) | `long[]`, `double[]` | Arrays of value classes (conditional) | `Vec<i64>` |
| **Explicit linked option** | `collections.deque` (blocks), custom nodes | Custom nodes | `LinkedList` | Unchanged | `LinkedList`, `Box` |
| **Who decides layout** | Interpreter and libraries | Interpreter | JVM (fixed today) | **JVM, when you opt in with `value`** | **You, in the type** |
| **Layout visible in the code** | Weakly | Weakly | Barely | Only through the `value` modifier | Fully (`T`, `Box<T>`, `Vec<T>`) |

The pattern: **Rust gives you control of layout in the type system**, the dynamic languages rely on libraries (NumPy) or parallel arrays to get it, and Java is moving from "the JVM decides, and it always uses references" toward "you declare identity-free types, and the JVM decides how densely to pack them".

---

## Where Else Pointer Chasing Hides

The linked list is just the clearest case. The same cost appears whenever a data structure is made of small nodes linked by references. Here is how the everyday structures look in each language we cover, and what that means for the cache. (Details vary by version and implementation, so treat these as the typical layout, not a guarantee.)

### Sequences (lists and arrays)

| | Python (CPython) | Ruby (MRI) | Java | Rust |
|---|---|---|---|---|
| **Common type** | `list` | `Array` | `ArrayList<T>` | `Vec<T>` |
| **What is stored** | A contiguous array of **pointers** to separate objects | A contiguous array of `VALUE`s. Small integers and most floats are stored inline; other objects are pointers | A contiguous array of **references** to objects (`Long`, `Account`, ...) | The **values themselves**, inline |
| **Cache behavior** | Scanning the pointer array is fast, but each element is a dereference. Large ints and floats are separate heap objects | Good for integers and floats, a dereference per element for strings and other objects | Same as Python: one dereference per element. `long[]` avoids it but only for primitives | Best: a true sequential scan, and the prefetcher streams it |
| **Contiguous alternative** | `array.array`, NumPy | `Array#pack`, native extensions | `long[]`, `double[]`; later, arrays of Valhalla value classes (not `ArrayList`) | Already the default. `Vec<Box<T>>` is the pointer-heavy exception |
| **Linked structure** | `collections.deque` (a linked list of blocks of pointers) | None built in | `LinkedList` (one node object per element: avoid on hot paths) | `LinkedList` (a node per element: rarely worth it) |

**Verdict:** Rust wins by default. Ruby is surprisingly good for numbers. Python and Java pay a dereference per element unless you switch to NumPy or primitive arrays.

### Hash maps

| | Python (CPython) | Ruby (MRI) | Java | Rust |
|---|---|---|---|---|
| **Common type** | `dict` | `Hash` | `HashMap<K,V>` | `HashMap<K,V>` |
| **Layout** | A compact index table plus a dense array of entries (insertion ordered) | Small hashes kept as a flat array; larger ones use an open-addressing table with an entries array | A table of buckets. Each entry is a separate `Node` object, and long collision chains become trees | Open addressing (a SwissTable design) with keys and values stored inline in the table |
| **Cache behavior** | Probing hits compact arrays, which is good. Keys and values are still pointers to objects | Similar to Python: compact probing, pointers to the objects | Several hops: table, then `Node`, then the key object, then the value object | Fewest hops: control bytes are scanned together, and small keys and values are in the same memory |

**Verdict:** Rust's map is the most cache-friendly. Python's and Ruby's compact designs are a big improvement over chaining. Java's `HashMap` is the pointer-heaviest, which is the price of its simple, general design.

### Ordered maps

| | Python | Ruby | Java | Rust |
|---|---|---|---|---|
| **Built-in sorted map** | None. `dict` keeps insertion order, not sort order | None. `Hash` keeps insertion order | `TreeMap` (a red-black tree) | `BTreeMap` (a B-tree) |
| **Layout** | Common approach is a sorted `list` plus `bisect`, or the `sortedcontainers` library (lists of lists) | A sorted `Array` plus `bsearch`, or a gem | One node object per entry, with left, right and parent references | Nodes hold several sorted keys inline (up to 11), with child pointers between nodes |
| **Cache behavior** | Binary search over a contiguous array of pointers: few misses on the structure, dereferences for the keys | Same as Python | Roughly one miss per tree level (about log₂ n), and each node is a separate object | About one miss per node, and each node holds many keys, so far fewer misses than a binary tree |

**Verdict:** Rust's `BTreeMap` is the best general-purpose ordered map for cache. Java's `TreeMap` is the weakest on this measure. In Java, a sorted array with binary search is often faster for read-mostly data.

### Records and domain objects

| | Python | Ruby | Java | Rust |
|---|---|---|---|---|
| **Typical form** | A class instance (a `__dict__`, or fixed `__slots__`) | An object with instance variables, or a `Struct` | A class or `record`: a header plus fields | A `struct` |
| **Fields stored** | Each field is a pointer to another object | Each field is a `VALUE`: inline for small ints and floats, a pointer otherwise | Primitive fields inline; reference fields are pointers; a list of them is a list of references | Inline, including nested structs |
| **Cache behavior** | One or more dereferences per field, per record | Better for numeric fields, a dereference for the rest | A dereference per object. A `Vec<Account>` equivalent is an array of references to objects scattered across the heap | A `Vec<Account>` is one contiguous block. Reading a field is an offset, not a hop |
| **Cache-friendly alternative** | NumPy structured arrays, columnar data (Arrow, pandas) | Columnar libraries or parallel arrays | Parallel primitive arrays today; Valhalla value classes later | Struct-of-arrays when you scan only some fields |

**Verdict:** Rust again, because layout is part of the type system. Java is the language most likely to change, once Project Valhalla lets small types be stored inline.

---

## Rules of Thumb

* **Default to contiguous.** Arrays, vectors and packed columns first. Reach for a linked structure only when you need O(1) splicing in the middle and have measured that it matters.
* **In Java, design small types for Valhalla now.** Keep `record`s such as `Cents` free of identity assumptions, so `value` is a one-word change later.
* **Prefer value types over references on hot paths.** `long[]` over `List<Long>`, `Vec<T>` over `Vec<Box<T>>`, NumPy over a Python `list` of objects.
* **Pack the fields you scan together.** If a loop reads two of ten fields, a columnar layout loads a fraction of the memory.
* **Store money as integer minor units in hot loops**, and convert to a decimal type at the edges.
* **Be suspicious of nested objects.** Each level of `a.b.c` on a scattered object graph can be another miss.
* **Measure before and after.** Layout changes make code more specialised. Keep them where the profile says they pay.

---

In **Part 16**, we cover the other half of the same hardware fact: when several threads are involved, the cache line becomes the unit of **sharing**. We look at false sharing, memory barriers, and what Java's `volatile`, `final` fields and `@Contended` really guarantee, compared with Python, Ruby and Rust.

---

Sources:
* [What Every Programmer Should Know About Memory (Ulrich Drepper)](https://akkadia.org/drepper/cpumemory.pdf)
* [Rust std::collections::LinkedList documentation](https://doc.rust-lang.org/std/collections/struct.LinkedList.html)
* [JMH: Java Microbenchmark Harness](https://github.com/openjdk/jmh)
