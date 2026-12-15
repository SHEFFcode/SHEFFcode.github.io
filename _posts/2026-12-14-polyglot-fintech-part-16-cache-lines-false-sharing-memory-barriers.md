---
layout: post
title: "Polyglot Fintech Part 16: Cache Lines, False Sharing & Memory Barriers: Java, Python, Ruby and Rust"
description: "Why two threads that never touch the same variable can still slow each other down, why a cache line matters for both pointer chasing and multithreading, and how Java's volatile, final fields, VarHandles and @Contended compare with Python, Ruby and Rust."
date: 2026-12-14 11:30:00 -0500
image: '/images/cache-lines-sharing-ordering.svg'
image_caption: 'One cache line, two problems: false sharing between cores, and memory ordering across them'
tags: [Tradeoffs, Hardware, JVM]
---

Two threads update two different counters. They share no lock, no variable and no object. Yet adding the second thread makes the program *slower* than running one. The cause is not in your code at all: it is a 64-byte unit of memory that the hardware treats as indivisible, the **cache line**.

[Part 15](/blog/polyglot-fintech-part-15-pointer-chasing-memory-layout/) showed how the cache line punishes **pointer chasing** on a single thread: a scattered linked list pays a full memory trip for every hop. This sixteenth installment of the **Polyglot Fintech Architecture Series** covers the other half of the same hardware fact. When several threads are involved, the cache line is also the unit of **sharing**, and it explains false sharing, why memory barriers exist, and what Java's memory primitives (including `final` fields) really guarantee. We then compare **Java 26+** with **Python 3.14+**, **Ruby 3.4+** and **Rust 1.85+**.

---

## 1. One Hardware Fact, Two Problems

As [Part 15](/blog/polyglot-fintech-part-15-pointer-chasing-memory-layout/) explained, a CPU moves memory in whole **cache lines**: 64 bytes on most x86 and many ARM server cores, 128 on Apple's M-series. What changes with several cores is that each core keeps its own cached copy of a line, and a **coherence protocol** (a variant of MESI) keeps those copies consistent.

| Line state | Meaning | Who may do what |
|---|---|---|
| **Modified** | This core changed it; main memory is stale | Only this core holds it |
| **Exclusive** | Only this core holds it, unchanged | It can write without telling anyone |
| **Shared** | Several cores hold read-only copies | Anyone may read; a write must first invalidate the others |
| **Invalid** | The copy is out of date | Must be fetched again before use |

The rule that matters here: **before a core writes to a line, every other core's copy must be invalidated.** Reads of Shared lines are cheap and scale. Writes to a line that other cores use are expensive and do not.

That gives two distinct failure modes with one cause:

| Problem | Thread count | What goes wrong | Cost shows up as |
|---|---|---|---|
| **Pointer chasing** (Part 15) | One | Each hop lands on a line that is not cached | Memory latency, one miss per hop |
| **False sharing** | Two or more | Unrelated variables share a line, so writes invalidate each other | Coherence traffic, lines bouncing between cores |
| **True sharing** | Two or more | Threads really do update the same variable | The same bouncing, but unavoidable without redesign |

Part 15 has the single-core latency table. The number that matters here is the extra one: a line that must travel from another core's cache is often in the tens to low hundreds of nanoseconds, and worse across sockets.

---

## 2. False Sharing in a Ledger

Imagine a metrics object that a payment service updates from two worker threads: one counts settled transfers, the other counts failures. Each thread only ever writes its own field.

```
┌────────────────────────────────────────────────────────────────────────┐
│ FALSE SHARING: two counters, one 64-byte line, two cores               │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Core 0 writes settled   Line: Modified in Core 0, Invalid in Core 1 │
│ 2. Core 1 writes failed    Core 1 fetches the line; Core 0's copy dies │
│ 3. Core 0 writes settled   Core 0 fetches it back; Core 1's copy dies  │
│ 4. ...and so on. Neither thread reads the other's variable, yet every  │
│    write has to take the line away from the other core first           │
├────────────────────────────────────────────────────────────────────────┤
│ Fix: put settled and failed on different lines (padding), or give each │
│ thread its own copy and sum them only when asked for the total.        │
└────────────────────────────────────────────────────────────────────────┘
```

Nothing in the source reveals this. Both fields sit next to each other in memory because the compiler or runtime put them there. The program is *correct*, only slow, and the slowdown grows with the number of cores.

Three standard cures:

1. **Pad** hot, independently written fields so each owns its line.
2. **Shard**: give each thread or core its own counter and sum them on read.
3. **Batch**: accumulate locally and publish once per batch rather than once per event.

---

## 3. Cache Coherence Is Not Memory Ordering

These two ideas are often confused, so it is worth separating them before looking at any language.

* **Coherence** is the hardware promise that all cores agree on the value of *one* location over time. It is what the protocol above provides, and you cannot turn it off.
* **Ordering** is about the *sequence* in which different locations' changes become visible to other cores. Cores buffer their writes in a **store buffer** and compilers reorder instructions, so thread B may see thread A's second write before its first.

A **memory barrier** (fence) constrains ordering. It does not make caches coherent; they already are. Different CPUs promise different amounts for free:

| CPU family | Ordering model | What this means |
|---|---|---|
| x86-64 | Total Store Order (strong) | Stores stay in order. Only a store followed by a load to a different address can appear reordered. |
| ARM64 / POWER / RISC-V | Weakly ordered | Loads and stores may be reordered in most combinations unless a barrier or acquire/release instruction says otherwise. |

Code that happens to work on an x86 laptop can break on an ARM server because the missing barrier cost nothing on x86. This is why languages define a **memory model**: a contract that lets you write portable code and lets the compiler insert the right barrier for each CPU.

---

## 4. Java 26+: The Java Memory Model and Its Primitives

The Java Memory Model (JMM) defines **happens-before**: if action A happens-before action B, then B sees everything A wrote. The primitives below create those edges. The JIT compiler turns them into the right instructions for the CPU it is running on.

### 4.1 `volatile`, locks and VarHandles

```java
// java/src/main/java/com/fintech/ledger/Settlement.java
package com.fintech.ledger;

import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public class Settlement {

    private long amountCents;      // plain field
    private volatile boolean ready; // volatile flag

    // Writer thread
    public void publish(long cents) {
        amountCents = cents;   // 1. plain write
        ready = true;          // 2. volatile write: everything before it becomes visible
    }

    // Reader thread
    public Long tryRead() {
        if (ready) {           // volatile read: sees all writes made before the volatile write
            return amountCents; // guaranteed to be the published value
        }
        return null;
    }

    // Finer control: acquire/release modes avoid the full cost of volatile
    private static final VarHandle READY;
    static {
        try {
            READY = MethodHandles.lookup().findVarHandle(Settlement.class, "readyFlag", boolean.class);
        } catch (ReflectiveOperationException e) {
            throw new ExceptionInInitializerError(e);
        }
    }
    private boolean readyFlag;

    public void publishRelease(long cents) {
        amountCents = cents;
        READY.setRelease(this, true);    // release: earlier writes cannot move after this
    }

    public boolean isReadyAcquire() {
        return (boolean) READY.getAcquire(this); // acquire: later reads cannot move before this
    }
}
```

What the JIT emits is CPU-specific, and the cost is real:

* A `volatile` **write** is the expensive one. On x86 it is followed by a full fence (typically a locked instruction) so that later loads cannot pass it; on ARM it uses release-store instructions.
* A `volatile` **read** is nearly free on x86 and an acquire-load on ARM.
* `synchronized` and `java.util.concurrent.locks` give the same happens-before edges on lock and unlock.
* `VarHandle` access modes (`plain`, `opaque`, `acquire/release`, `volatile`) let you pay only for the ordering you need, much like Rust's `Ordering` (section 7).

Note what `volatile` does **not** do. It guarantees visibility and order. It does nothing about which cache line a field lives on, so two adjacent `volatile` counters still false-share.

### 4.2 `final` fields: the quiet barrier

Immutable objects are the cheapest thing to share between threads, and the JMM gives `final` fields a special guarantee for exactly that reason.

```java
// java/src/main/java/com/fintech/ledger/FeeSchedule.java
package com.fintech.ledger;

public final class FeeSchedule {
    private final long basisPoints;
    private final String currency;

    public FeeSchedule(long basisPoints, String currency) {
        this.basisPoints = basisPoints;
        this.currency = currency;
    } // <-- "freeze": final fields become visible together with the reference

    public long basisPoints() { return basisPoints; }
    public String currency() { return currency; }
}

class Config {
    static FeeSchedule current;   // NOT volatile, a deliberate data race

    static void writer() {
        current = new FeeSchedule(25, "USD");
    }

    static void reader() {
        FeeSchedule f = current;
        if (f != null) {
            // Because the fields are final, this is guaranteed to be 25 and "USD".
            // If they were not final, a racing reader could in theory see 0 and null.
            long bp = f.basisPoints();
        }
    }
}
```

The Java Language Specification describes a **freeze** at the end of the constructor. Any thread that obtains a reference to the object, even through a data race, sees the final fields (and anything reachable only through them) as they were at the freeze. The reader may still see `current == null`, because the field itself is racy. It will never see a **half-built** `FeeSchedule`.

How this is implemented:

* The JSR-133 Cookbook describes it as a **StoreStore barrier** between the field writes and the publication of the reference. Aleksey Shipilev notes the Cookbook is one conservative implementation, not the definition of the model.
* The practical rule of thumb from the OpenJDK memory-model list is that a class with a final field behaves as if it has a `storeStoreFence` at or before constructor return.
* On x86, stores are already ordered, so this mostly stops the compiler from reordering. On ARM and other weak CPUs it needs a real barrier instruction, executed at every constructor of a class with final fields.

Limits worth remembering:

* **Do not let `this` escape the constructor** (registering a listener, starting a thread). Then the freeze guarantee no longer covers you.
* The guarantee covers `final` fields only. A non-final field in the same object has no such protection.
* It makes **safe publication** free for immutable data, not safe *mutation*. It is why records and immutable config snapshots are the idiomatic way to share data between threads.

### 4.3 `@Contended`: padding for false sharing

The JDK solves false sharing for its own classes with an internal annotation, `jdk.internal.vm.annotation.Contended` (JEP 142), which makes HotSpot surround a field or class with padding. Concurrent counters such as `LongAdder` use the same idea by spreading updates across several cells.

```java
// java/src/main/java/com/fintech/ledger/LedgerMetrics.java
package com.fintech.ledger;

import java.util.concurrent.atomic.LongAdder;
import jdk.internal.vm.annotation.Contended;

public class LedgerMetrics {

    // Shared line: both counters land in the same 64-byte line
    static final class Naive {
        volatile long settled;
        volatile long failed;
    }

    // Padded: each field gets its own padded region
    static final class Padded {
        @Contended volatile long settled;
        @Contended volatile long failed;
    }

    // Idiomatic, no internal API: sharded cells that sum on read
    static final LongAdder settled = new LongAdder();
    static final LongAdder failed = new LongAdder();
}
```

* `@Contended` is internal. Application code needs `--add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED` to compile and `-XX:-RestrictContended` to run.
* HotSpot pads by 128 bytes by default (`ContendedPaddingWidth`), twice the typical line size, to defeat the adjacent-line prefetcher. Some discussions recommend more for the hottest data.
* For application code, `LongAdder` or a manually padded `long[]` (one element per 8 to 16 slots) is usually the portable choice. A plain `long[]` of counters packs **eight counters per line**, which is false sharing by design.

Related: Project Valhalla's value classes (see [Part 15](/blog/polyglot-fintech-part-15-pointer-chasing-memory-layout/)) also have implicitly final fields and no identity, so they make both flat layout and safe sharing easier.

---

## 5. Python 3.14+

### What the cache line does to CPython

Every Python object starts with a header containing a **reference count**, and that count is written whenever a reference is taken or dropped, **even when the code only reads the object**. So in an ordinary build, reading a shared object from many threads dirties its cache line. With the Global Interpreter Lock (GIL), only one thread runs Python bytecode at a time, so cores rarely fight over the line concurrently, but the GIL handoff itself moves lines between cores.

Python 3.14 made the **free-threaded build officially supported** (PEP 779), so threads can run bytecode in parallel and the problem becomes real. Free-threaded CPython uses several techniques, described in PEP 703:

| Technique | What it does for cache lines |
|---|---|
| **Biased reference counting** | The owning thread updates a local count without atomics; other threads use a separate shared count with atomics |
| **Immortal objects** | `None`, `True`, small ints and interned strings skip reference counting, so their lines stay read-only and shared |
| **Deferred reference counting** | Long-lived objects such as functions and modules skip most counting inside the interpreter |

The free-threaded interpreter is an optional build, not the default, and PEP 779 states that making it the default is a separate future decision.

### What Python guarantees

Python has no formal memory model like the JMM. With the GIL, acquiring and releasing it acts as a full barrier, which is why simple code behaves well. In the free-threaded build, built-in containers are protected with per-object locking and atomics, but **your own check-then-act sequences still race**. Python's `int` is an object too, so there is no 8-byte counter to pad: `counts[0] += 1` creates and replaces objects, and the list stores pointers, eight per line.

```python
# python/src/ledger/metrics.py
import threading

class ShardedCounter:
    """Each thread increments its own cell; totals are summed on demand.
    Avoids contention on one shared object and one shared cache line."""

    def __init__(self) -> None:
        self._local = threading.local()
        self._cells: list[list[int]] = []
        self._lock = threading.Lock()

    def add(self, n: int = 1) -> None:
        try:
            self._local.cell[0] += n
        except AttributeError:
            cell = [0]
            self._local.cell = cell
            with self._lock:          # taken once per thread, not once per event
                self._cells.append(cell)
            cell[0] += n

    def total(self) -> int:
        with self._lock:
            return sum(c[0] for c in self._cells)
```

Cells allocated by different threads usually land in different memory, since the free-threaded build's allocator keeps per-thread heaps. That is a tendency, not a guarantee.

**Practical position:** in CPython the dominant costs are interpreter overhead and object indirection, which dwarf cache-line effects. Cache-line control matters when you drop into NumPy, C extensions or multiprocessing with shared memory, where you can choose layout and stride.

---

## 6. Ruby 3.4+

Ruby has the **Global VM Lock (GVL)**: one thread runs Ruby code at a time, and the lock's acquire and release give the same implicit barrier that the GIL gives Python. Parallelism comes from processes (Puma workers, Unicorn) or from **Ractors**, which Ruby 3.4 still labels experimental.

Where cache lines show up in Ruby:

* **Object size.** Ruby objects live in fixed-size slots. The base slot is 40 bytes, with larger size pools at 40, 80, 160, 320 and 640 bytes (variable width allocation, since Ruby 3.2). A 40-byte slot means about 1.6 objects per 64-byte line, so objects regularly straddle two lines.
* **GC mark bits.** Early Ruby stored the "marked" flag inside each object, so garbage collection **wrote to every live object**, dirtying its line and, after `fork`, breaking copy-on-write sharing between worker processes. Ruby 2.0 moved the mark bits into a separate bitmap (bitmap marking, by Narihiro Nakamura), so marking no longer writes to the objects themselves. That is a cache-line and copy-on-write optimisation in one.
* **Frozen shareable objects.** Ractors can share only deeply frozen objects. Freezing plays a role similar to Java's `final`: immutable data can be shared without locks.

```ruby
# ruby/lib/ledger/shard_counts.rb
# Ruby 3.4: Ractor#take collects each Ractor's result.
config = Ractor.make_shareable({ fee_bps: 25, currency: "USD" }) # deep-frozen, safe to share

workers = 4.times.map do |i|
  Ractor.new(config, i) do |cfg, id|
    settled = 0                      # owned by this Ractor only, no shared cache line
    1_000_000.times { settled += 1 }
    [id, settled, cfg[:fee_bps]]
  end
end

total = workers.sum { |r| r.take[1] }
puts total
```

**Practical position:** each Ractor owns its counter, so there is nothing to false-share. Ruby has no formal memory model for unsynchronised shared mutable data; on CRuby the GVL hides most hazards, while JRuby and TruffleRuby run Ruby threads in parallel on the JVM and inherit its rules.

---

## 7. Rust 1.85+

Rust prevents **data races** at compile time through ownership and the `Send` and `Sync` traits. It does **not** prevent false sharing: the compiler packs fields tightly, and a `Vec<AtomicU64>` stores eight counters per cache line.

### Memory ordering is explicit

Rust's atomics use the C++20 memory model. You choose the ordering on each operation:

| `Ordering` | Guarantee | Typical use |
|---|---|---|
| `Relaxed` | Atomic, but no ordering with other memory | Counters and statistics |
| `Release` (store) / `Acquire` (load) | Writes before the release are visible after the matching acquire | Publishing data behind a flag |
| `AcqRel` | Both, for read-modify-write | Locks, reference counts |
| `SeqCst` | A single global order | When you cannot reason about weaker modes |

```rust
// rust/src/metrics.rs
use crossbeam_utils::CachePadded;
use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};

// Adjacent atomics: both counters share a cache line (false sharing)
pub struct Naive {
    pub settled: AtomicU64,
    pub failed: AtomicU64,
}

// Padded: each counter owns its own line(s)
pub struct Padded {
    pub settled: CachePadded<AtomicU64>,
    pub failed: CachePadded<AtomicU64>,
}

// Manual alternative, no crate needed
#[repr(align(64))]
pub struct Line(pub AtomicU64);

static AMOUNT_CENTS: AtomicU64 = AtomicU64::new(0);
static READY: AtomicBool = AtomicBool::new(false);

pub fn publish(cents: u64) {
    AMOUNT_CENTS.store(cents, Ordering::Relaxed);
    READY.store(true, Ordering::Release);       // like Java's volatile write or setRelease
}

pub fn try_read() -> Option<u64> {
    if READY.load(Ordering::Acquire) {          // like Java's volatile read or getAcquire
        Some(AMOUNT_CENTS.load(Ordering::Relaxed))
    } else {
        None
    }
}
```

* `crossbeam_utils::CachePadded` aligns to **128 bytes** on x86-64 and AArch64, because Intel's spatial prefetcher fetches pairs of lines. The docs call the size a reasonable guess that may not match the real line size.
* `#[repr(align(64))]` is the standard-library way to do it yourself.
* **There is no `final`.** Values are immutable by default, and moving or sharing a value (`thread::spawn`, a channel, `Arc<T>`, `OnceLock`) creates the same happens-before edge that Java's freeze provides, so a thread never sees a partly built value.

### The hidden hot spot: `Arc`

`Arc::clone` performs an atomic increment on a counter in one place. Sharing one `Arc` across many threads that clone and drop it constantly makes that counter's line the busiest in the program. It is the Rust equivalent of CPython's shared reference count. Clone once per task, pass `&T` into hot loops, or shard.

**Practical position:** Rust catches the correctness bugs at compile time and leaves layout and ordering strength to you. Wrong `Relaxed` on a publication flag compiles fine and fails only on weakly ordered CPUs.

---

## Cross-Language Summary

| Concern | Java 26+ | Python 3.14+ | Ruby 3.4+ | Rust 1.85+ |
|---|---|---|---|---|
| **Memory model** | Formal JMM with happens-before | Informal; GIL acts as a barrier, free-threaded uses internal locks and atomics | Informal; GVL acts as a barrier | C++20 atomics model, explicit `Ordering` |
| **Visibility primitive** | `volatile`, `synchronized`, `VarHandle` modes | Locks, queues | Mutex, Queue, Ractor messages | `Acquire`/`Release`, channels, `Mutex` |
| **Immutable publication** | `final` fields freeze, records | `tuple`, frozen dataclass (convention) | `freeze`, `Ractor.make_shareable` | Ownership, `Arc<T>`, `OnceLock` |
| **Padding control** | `@Contended` (internal), `LongAdder`, manual stride | None for objects (use NumPy or C) | None for objects | `#[repr(align)]`, `CachePadded` |
| **Shared-count hotspot** | None (tracing GC); GC card marking | Reference counts in object headers | GC marking (bitmap since 2.0) | `Arc` reference counts |
| **Parallelism for pure Ruby/Python code** | Yes | Yes in free-threaded build only | Ractors (experimental) or processes | Yes |
| **Who inserts barriers** | JIT, per CPU | Interpreter | Interpreter | You choose, compiler emits |

---

## Pointer Chasing Meets Sharing

The two problems compound. A concurrent linked structure pays pointer-chasing latency on every hop **and** coherence traffic on every write. That is why high-performance queues use contiguous ring buffers with padded head and tail indices (the LMAX Disruptor pattern, `crossbeam`'s queues) rather than linked nodes, and why read-mostly data is published as an immutable snapshot that readers can hold in Shared state on every core.

---

## Measuring It

You cannot see false sharing in the source, so measure.

```java
// JMH: compare Naive and Padded with one writer thread per field
@State(Scope.Group)
public class FalseSharingBench {
    LedgerMetrics.Padded padded = new LedgerMetrics.Padded();

    @Benchmark @Group("padded") @GroupThreads(1)
    public void settled() { padded.settled++; }

    @Benchmark @Group("padded") @GroupThreads(1)
    public void failed() { padded.failed++; }
}
```

```bash
# Linux: find cache lines that several cores write to
perf c2c record -- ./ledger-bench
perf c2c report

# Rust: statistical benchmarking
cargo bench
```

* **Test with real thread counts.** False sharing barely shows with two threads on one core pair and grows with core count.
* **Check cores, not just clocks.** If adding threads slows the program, suspect a shared line.
* Treat any figure you see in a blog post as a hint about direction, not as a number for your hardware.
* For general layout benchmarking, such as `perf stat` cache-miss counters and realistic data sizes, see "Measuring It" in [Part 15](/blog/polyglot-fintech-part-15-pointer-chasing-memory-layout/).

---

## Rules of Thumb

* **Write on your own line.** Hot fields written by different threads should not sit within 64 bytes of each other, and 128 is the safer assumption on some chips.
* **Shard, then sum.** Per-thread counters beat one shared counter, and `LongAdder` already does it for Java.
* **Share immutable data.** In Java use `final` fields and records, in Ruby frozen objects, in Rust ownership and `Arc`. Readers then never cause invalidations.
* **Do not confuse visibility with layout.** `volatile` and `Ordering` fix *what readers see*, not *how fast cores share*.
* **Use the weakest ordering you can prove,** and the strongest one when you cannot.
* **Do not rely on x86 behaviour.** Test concurrent code on ARM too.
* **Layout rules live in [Part 15](/blog/polyglot-fintech-part-15-pointer-chasing-memory-layout/).** Keeping hot data contiguous helps both problems, but that part owns the details.

---

In **Part 17**, we compare the **memory models** themselves: what Java, Rust and free-threaded Python each promise about visibility, ordering and data races, and how Python stays memory safe without a published model.

---

Sources:
* [JEP 142: Reduce Cache Contention on Specified Fields](https://openjdk.org/jeps/142)
* [JLS 17: Threads and Locks (final field semantics)](https://docs.oracle.com/javase/specs/jls/se24/html/jls-17.html)
* [Aleksey Shipilev: All Fields Are Final](https://shipilev.net/blog/2014/all-fields-are-final/)
* [The JSR-133 Cookbook and final fields (jmm-dev)](https://mail.openjdk.org/pipermail/jmm-dev/2016-November/000390.html)
* [PEP 779: Criteria for supported status for free-threaded Python](https://peps.python.org/pep-0779/)
* [LWN: Making the GIL optional (PEP 703)](https://lwn.net/Articles/872869)
* [Ruby variable width allocation (Shopify Engineering)](https://shopify.engineering/ruby-variable-width-allocation)
* [Bitmap marking GC in Ruby 2.0 (InfoQ)](https://www.infoq.com/news/2012/01/bitmap-marking-gc)
* [crossbeam_utils::CachePadded](https://docs.rs/crossbeam-utils/latest/crossbeam_utils/struct.CachePadded.html)
* [What Every Programmer Should Know About Memory (Ulrich Drepper)](https://akkadia.org/drepper/cpumemory.pdf)
