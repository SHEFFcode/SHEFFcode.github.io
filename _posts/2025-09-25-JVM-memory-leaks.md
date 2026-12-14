---
layout: post
title: JVM Memory Leaks
description: "The most common sources of memory leaks on the JVM, how to recognize them in production, and how to find and fix them with GC logs, JFR, heap dumps and Eclipse MAT."
date: 2025-09-25 15:01:35 +0300
image: '/images/jvm-memory-leaks.svg'
image_caption: 'A healthy heap returns to the same floor after every GC; a leaking heap climbs until OutOfMemoryError'
tags: [Technologies, Java, JVM, Performance]
---

A garbage-collected language cannot leak memory the way C does, so why do JVM services still run out of heap at 3 a.m.? Because the collector frees objects that are **unreachable**, not objects that are **no longer needed**. A JVM memory leak is an object that your program will never use again but that is still reachable from a GC root, so the collector is not allowed to reclaim it.

This article covers how to recognize a leak, the sources behind most real-world leaks, and how to find the one in your service. It is a companion to [JVM Garbage Collection Deep Dive](/blog/jvm-garbage-collection/), which explains how the collector decides what is reachable, and to [Part 10 of the Polyglot Fintech series](/blog/polyglot-fintech-part-10-garbage-collection-latency/), which compares memory behavior across languages.

---

## What a Leak Looks Like

The collector starts from **GC roots** (static fields, live thread stacks, JNI references) and keeps everything it can reach from them. A leak is a reachable path you did not intend:

```
┌──────────────────────────────────────────────────────────────────────┐
│                      HOW A LEAK STAYS REACHABLE                      │
├──────────────────────────────────────────────────────────────────────┤
│  GC roots                    Heap                                    │
│  ┌──────────────┐                                                    │
│  │ static field │──► HashMap ──► entry ──► Session ──► 40 MB graph   │
│  │ (class lives │              ──► entry ──► Session ──► 40 MB graph │
│  │  forever)    │              ──► entry ──► Session ──► 40 MB graph │
│  └──────────────┘              ...grows with every request...        │
│                                                                      │
│  The sessions ended hours ago. Nothing will ever read them again,    │
│  but the map still points at them, so the GC must keep them.         │
└──────────────────────────────────────────────────────────────────────┘
```

**The symptom is not high heap usage, it is a rising floor.** A healthy service uses a lot of heap between collections and drops back to roughly the same level after each one. A leaking service drops back to a *higher* level every time:

| Signal | Healthy | Leaking |
|---|---|---|
| Heap after each full/mixed GC | Flat | Climbs steadily (a staircase) |
| GC frequency | Stable | Increases over days |
| GC pause time | Stable | Grows as the old generation fills |
| End state | Runs indefinitely | `OutOfMemoryError`, or a restart loop |

A service that restarts weekly "because of memory" is leaking. Restarts hide the problem until traffic grows.

---

## The Common Sources of Memory Leaks

### 1. Unbounded static collections and caches

A `static` collection lives as long as its class loader, which is usually the whole life of the process. Anything added to it and never removed is a leak:

```java
// LEAK: grows with every customer, never evicts
public class QuoteService {
    private static final Map<String, List<Transaction>> HISTORY = new HashMap<>();

    public void record(String customerId, Transaction tx) {
        HISTORY.computeIfAbsent(customerId, id -> new ArrayList<>()).add(tx);
    }
}
```

The same shape hides behind memoization maps, "recently seen" sets and deduplication tables. **The fix is a cache with an explicit bound and eviction policy:**

```java
// FIX: bounded size and time-based eviction (Caffeine)
private static final Cache<String, List<Transaction>> HISTORY = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterAccess(Duration.ofMinutes(30))
    .build();
```

Ask of every static collection: *what removes entries from this, and what is its maximum size?* If the answer is "nothing", it is a leak waiting for enough traffic.

### 2. Unclosed resources

Streams, connections, statements and result sets hold buffers and native handles. If an exception skips the `close()` call, they stay reachable through the pool or the finalizer queue:

```java
// LEAK: if executeQuery() throws, neither the statement nor the connection is closed
Connection conn = dataSource.getConnection();
PreparedStatement ps = conn.prepareStatement(SQL);
ResultSet rs = ps.executeQuery();
// ... read rows ...
conn.close();
```

```java
// FIX: try-with-resources closes everything in reverse order, even on exceptions
try (var conn = dataSource.getConnection();
     var ps = conn.prepareStatement(SQL);
     var rs = ps.executeQuery()) {
    // ... read rows ...
}
```

Watch for resources that are easy to miss: `Files.lines()` and `Files.list()` return streams that must be closed, and `HttpResponse` bodies of type `InputStream` hold the connection until read or closed. A leaked JDBC connection often shows up first as *pool exhaustion* ("Timeout waiting for a connection") before the heap fills up.

### 3. Listeners and callbacks that are never unregistered

A long-lived publisher holds a reference to every subscriber. If short-lived objects subscribe and never unsubscribe, each one is retained forever, along with everything it references:

```java
// LEAK: every Dashboard ever created stays reachable through the feed
public class Dashboard {
    public Dashboard(PriceFeed feed) {
        feed.subscribe(this::onTick); // the feed now holds a reference to this Dashboard
    }
}
```

```java
// FIX: make subscription a closeable resource and release it with the owner
public class Dashboard implements AutoCloseable {
    private final Subscription subscription;

    public Dashboard(PriceFeed feed) {
        this.subscription = feed.subscribe(this::onTick);
    }

    @Override
    public void close() {
        subscription.cancel(); // removes the listener from the feed
    }
}
```

The same mechanism hides in **inner classes and lambdas**. A non-static inner class (and a lambda that uses an instance method) captures `this`, so a small callback can keep a large outer object, such as a whole HTTP request, alive.

### 4. `ThreadLocal` values in thread pools

A `ThreadLocal` value lives as long as its thread. Pool threads live as long as the application, so a value that is set and never removed is retained forever:

```java
// LEAK: the context stays attached to the pooled thread after the request ends
private static final ThreadLocal<RequestContext> CONTEXT = new ThreadLocal<>();

void handle(Request request) {
    CONTEXT.set(new RequestContext(request)); // may hold the request body, user, caches...
    process(request);
}
```

```java
// FIX: always remove in finally
void handle(Request request) {
    CONTEXT.set(new RequestContext(request));
    try {
        process(request);
    } finally {
        CONTEXT.remove();
    }
}
```

On modern Java, prefer `ScopedValue` (final in Java 25), which is bound to a block and cannot outlive it. Be careful with virtual threads too: with millions of them, a `ThreadLocal` that caches an expensive object per thread multiplies that cost millions of times.

### 5. Keys without correct `equals()` and `hashCode()`

If a key class has no `equals()` and `hashCode()`, every lookup misses, so code like "get it, and if missing, add it" adds a new entry each time:

```java
// LEAK: no equals/hashCode, so each new AccountKey("A1") is a different key
class AccountKey {
    final String id;
    AccountKey(String id) { this.id = id; }
}

Map<AccountKey, Balance> balances = new HashMap<>();
balances.computeIfAbsent(new AccountKey("A1"), k -> loadBalance(k)); // adds a new entry every call
```

```java
// FIX: a record gives you correct equals/hashCode for free
record AccountKey(String id) {}
```

A related trap is a **mutable key**: if a field used in `hashCode()` changes after the key is inserted, the entry lands in a bucket nobody will look in again. It is unreachable by lookup but still reachable by the map.

### 6. Unbounded queues and missing backpressure

If producers outpace consumers, an unbounded queue turns the difference into heap. The default executors are the classic source: `Executors.newFixedThreadPool(n)` uses an **unbounded** `LinkedBlockingQueue`, and `newCachedThreadPool()` creates an **unbounded number of threads**:

```java
// LEAK: when downstream slows down, queued tasks (and their captured data) pile up forever
ExecutorService pool = Executors.newFixedThreadPool(8);
```

```java
// FIX: bound the queue and decide what happens when it is full
ExecutorService pool = new ThreadPoolExecutor(
    8, 8, 0L, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(1_000),
    new ThreadPoolExecutor.CallerRunsPolicy() // slows the producer down instead of buffering without limit
);
```

The same applies to in-memory buffers in front of Kafka consumers, batching layers and retry queues. A bounded queue turns a memory leak into explicit **backpressure**, which is the failure you want.

### 7. High-cardinality metrics and logging context

Metrics libraries keep one object per unique label combination. Tagging a metric with a value that is unbounded, such as a user ID, transaction ID or URL with path parameters, creates a new meter for every request:

```java
// LEAK: one Counter per transaction, kept by the registry forever
meterRegistry.counter("payments.processed", "txId", tx.id()).increment();
```

```java
// FIX: tag only with values from a small, fixed set
meterRegistry.counter("payments.processed", "currency", tx.currency(), "status", tx.status()).increment();
```

Put the high-cardinality identifier in logs or traces, where it is written out and forgotten, not in a metric dimension.

### 8. ClassLoader leaks (and `Metaspace` growth)

In application servers and plugin systems, redeploying an app drops its class loader. If *anything* in the parent class loader still references one class from the old app (a registered JDBC driver, a `ThreadLocal`, a thread the app started, a shutdown hook), the whole class loader and every class it loaded stays in memory. After a few redeploys, the symptom is `OutOfMemoryError: Metaspace` even though the heap looks fine.

### 9. Off-heap and native memory

Sometimes the heap is flat but the process keeps growing and the container is killed with an OOM from the operating system. The leak is outside the heap:

* **Direct `ByteBuffer`s** are freed only when their small heap-side owner is collected, so they can outlive heap pressure.
* **Netty `ByteBuf`s** are reference counted. A missing `release()` leaks the buffer permanently. Run with `-Dio.netty.leakDetection.level=paranoid` in a test environment to find the allocation site.
* **Threads** each reserve stack memory outside the heap. An unbounded pool or a thread created per request ends with `unable to create native thread`.
* **JNI and native libraries** (compression, crypto, image processing) have their own allocators.

Use Native Memory Tracking to see where it goes:

```bash
java -XX:NativeMemoryTracking=summary -jar app.jar
jcmd <pid> VM.native_memory summary
```

### 10. Finalizers and slow-to-release objects

Classes with a `finalize()` method are not freed in the first collection that finds them unreachable. They are queued for a finalizer thread first, which can fall behind and let the heap fill. Replace finalizers with `try-with-resources` or `java.lang.ref.Cleaner`.

---

## Reading the Out-Of-Memory Message

The text after `OutOfMemoryError` points at the area to investigate:

| Message | Usual cause |
|---|---|
| `Java heap space` | Heap leak (sections 1 to 7), or the heap is simply too small for the workload |
| `GC overhead limit exceeded` | The JVM spends nearly all its time in GC recovering almost nothing: a leak in progress |
| `Metaspace` | Class loader leak or runaway class generation (proxies, scripting) |
| `Direct buffer memory` | Direct `ByteBuffer` or Netty leak, or `-XX:MaxDirectMemorySize` too low |
| `unable to create native thread` | Thread leak or an unbounded pool; also hits OS and container limits |
| `Requested array size exceeds VM limit` | A single oversized allocation, not a leak |

---

## Finding the Leak

```
┌────────────────────────────────────────────────────────────────────────┐
│                       LEAK DIAGNOSIS WORKFLOW                          │
├────────────────────────────────────────────────────────────────────────┤
│ 1. CONFIRM    GC logs / metrics: does heap AFTER GC keep climbing?     │
│ 2. NARROW     Class histogram: which type's instance count grows?      │
│ 3. CAPTURE    Heap dump (or JFR old-object samples) under load         │
│ 4. TRACE      MAT: dominator tree + "path to GC roots" for the type    │
│ 5. FIX        Bound it, close it, or unregister it. Then soak-test.    │
└────────────────────────────────────────────────────────────────────────┘
```

**1. Confirm with GC logs.** Enable unified GC logging and look at the heap occupancy *after* collections, not the peaks:

```bash
java -Xlog:gc*:file=gc.log:time,uptime,level,tags -jar app.jar
```

**2. Narrow with a class histogram.** Take two histograms several minutes apart under load and compare. The leaking type is the one whose count only grows:

```bash
jcmd <pid> GC.class_histogram | head -20
# jmap -histo:live <pid> also works, but it forces a full GC first
```

**3. Capture a heap dump.** Take one on demand, and configure the JVM to write one automatically when it dies:

```bash
jcmd <pid> GC.heap_dump /tmp/heap.hprof
# On the command line, so the evidence exists when the process crashes:
java -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/dumps/ -jar app.jar
```

A heap dump pauses the JVM and can be as large as the heap, so take it from an instance that has been drained from the load balancer if you can, and make sure the disk has room. **Treat dumps as sensitive data**: they contain everything in memory, including tokens and account numbers.

**Or use Java Flight Recorder.** JFR's old-object sampling is low-overhead enough for production and can record the path from a GC root to the suspected leak, without a full dump:

```bash
jcmd <pid> JFR.start name=leak settings=profile duration=30m \
     path-to-gc-roots=true filename=/tmp/leak.jfr
```

**4. Trace with Eclipse MAT.** Open the `.hprof` in the Memory Analyzer Tool:

* **Leak Suspects report** gives a first guess at the biggest accumulation points.
* **Dominator Tree** lists the objects that keep the most memory alive. A single `HashMap` or `ArrayList` retaining 80% of the heap is almost always the answer.
* **Path to GC Roots, excluding weak/soft references** on a suspect object shows exactly which static field, thread or listener list is holding it. That chain is the line of code to fix.

| Tool | Best for | Cost |
|---|---|---|
| GC logs and metrics | Confirming a leak exists | Negligible |
| `jcmd GC.class_histogram` | Finding which type is growing | Brief pause |
| JFR old-object sampling | Production, with root paths | Low |
| Heap dump + Eclipse MAT | Pinpointing the retaining path | Pause and large file |
| VisualVM / JConsole | Quick looks in development | Low to medium |
| `jcmd VM.native_memory` | Off-heap and native growth | Low |

---

## Preventing Leaks

* **Bound everything that grows.** Every cache, queue, buffer and map needs a maximum size and an eviction or backpressure policy.
* **Tie every acquisition to a scope.** Use `try-with-resources` for resources, `finally { remove() }` for `ThreadLocal`s, and `AutoCloseable` subscriptions for listeners.
* **Avoid mutable state in `static` fields.** If you need it, write down what removes entries from it.
* **Keep metric labels low-cardinality.** Identifiers belong in logs and traces.
* **Alert on the floor, not the peak.** Track old-generation occupancy *after* GC, and alert when its trend rises over hours.
* **Soak-test before release.** Run a realistic load for hours with GC logging on, and check that the heap floor stays flat.
* **Do not "fix" a leak with soft or weak references.** `WeakHashMap` and `SoftReference` caches can help in narrow cases, but their eviction is up to the garbage collector and is hard to predict. A bounded cache with a clear policy is more reliable.

---

Sources:
* [Memory Leaks in Java (Baeldung)](https://www.baeldung.com/java-memory-leaks)
* [Eclipse Memory Analyzer (MAT)](https://eclipse.dev/mat/)
