# P4L3 — Distributed Shared Memory

## Overview

Distributed shared memory (DSM) gives processes on many machines the illusion of one shared address space, the way an SMP would. It is the lecture’s example of a **peer** distributed service: every node stores some of the state, serves it, and also requests state that lives elsewhere. The design questions — granularity, migration versus replication, and consistency — apply to any shared distributed state, not only to RAM.

| Source | What it adds |
| ------ | ------------ |
| Lecture (GT CS-6200) | Hardware vs software vs hybrid DSM, page granularity and false sharing, home node vs owner, MMU traps as the intercept, strict / sequential / causal / weak consistency |
| Protic, Tomasevic, Milutinovic, *Distributed Shared Memory: Concepts and Systems* (IEEE Parallel & Distributed Technology, 1996) | Survey the lecture’s implementation quiz is taken from. Hybrid systems leave **prefetch** to software |
| Li & Hudak, *Memory Coherence in Shared Virtual Memory Systems* (ACM TOCS, 1989; IVY) | The classic page-based software DSM: trap on a missing or read-only page, directory at a manager, invalidate on write. The lecture’s home-node design is this family |
| Lamport, *How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs* (IEEE TC, 1979) | The definition of sequential consistency |
| Silberschatz, Galvin, Gagne — *Operating System Concepts*, 10th ed. | DSM is not a chapter of its own. Ch. 19.5 (design issues: transparency, scalability, fault tolerance) and Ch. 6 (memory models and synchronization on one machine) are the nearby material. Consistency models here are stronger than anything the file-system chapters require |

```mermaid
flowchart TB
  subgraph n1 [Node 1 - home of page P]
    M1[Physical frames]
    D1[Directory: readers, owner, dirty]
  end
  subgraph n2 [Node 2]
    C2[Cached copy of P]
  end
  subgraph n3 [Node 3]
    C3[Cached copy of P]
  end
  C2 -->|miss or write| D1
  C3 -->|miss or write| D1
  D1 -->|page or invalidation| C2
  D1 -->|page or invalidation| C3
```

---

## 1. From File Servers to Peers

A DFS stores files on servers and lets clients cache them. That lesson did not cover several servers coordinating one file, or a system in which every node is both a server and a client.

Big-data services look like the second picture. Web indexes, photos, and videos are spread across machines, and the code that searches or transcodes them also runs on those machines. Each node **owns** the bytes it stores or computes. The application’s state is the union of those pieces. Any node may read any other node’s state.

The lecture puts “peer” in quotes. Some nodes may still be special and run control-plane or configuration work. A true peer-to-peer system would distribute that control as well. The systems below are the first kind.

### What DSM promises

Each node owns some physical memory and performs reads and writes that may originate anywhere. A consistency protocol orders those accesses so the result is meaningful — ideally what the same program would have seen on one SMP.

Why bother:

- A multithreaded program that needs more RAM eventually hits a price cliff. Machines with very large memories become extremely expensive (the lecture’s illustration is on the order of hundreds of thousands of dollars).
- DSM adds nodes instead. Remote RAM is slower than local RAM. Placement, migration, and the sharing rule are how that gap is hidden.
- Data-center interconnects with **RDMA** (remote direct memory access) cut remote-read latency enough that the approach is practical on commodity clusters, not only on supercomputers.

### Toy-shop picture

Workers at many benches share tools and parts. Three decisions match the DSM ones: **where** to put a tool (near the worker who is using it), **when to move** it (as soon as someone else needs it — copy the page), and **the rules** for how long one worker may keep it and when others must be told it changed.

---

## 2. Hardware, Software, and Hybrid

| Implementation | How a remote access happens | Where it is used |
| -------------- | --------------------------- | ---------------- |
| **Hardware** | The OS on each node is told it has one large physical memory spanning the cluster. A local miss goes to a special NIC, which turns the load/store into a message. NICs also run coherence and atomics | Expensive interconnects; supercomputers and high-end machines |
| **Software** | Software detects local vs remote, sends the message, performs the operation for the requester, and runs coherence. This can live in the OS or in a language runtime | Commodity clusters |
| **Hybrid** | Hardware does the common, well-defined path (translation, invalidation). Software does what depends on the application | Mid-range clusters |

**Quiz (Protic, Tomasevic, Milutinovic, hybrid-DSM discussion).** The software task that shows up across their hybrid examples is **prefetching pages**. Prefetch pays off only for some access patterns, so it belongs in software. Address translation and triggering invalidations are fixed operations and are the ones hardware is good at.

The paper’s hybrid section names the pattern explicitly: even “hardware” DSMs expose software-controlled latency tricks — prefetch, update, and deliver on **DASH**; prefetch and poststore on **KSR1** — while page movement and protection changes stay tied to the MMU. IVY, the best-known software DSM, is the other way around: almost everything is software, and the hardware contribution is the existing virtual-memory traps.

---

## 3. Design Choices

### Sharing granularity

An SMP tracks coherence at **cache-line** size. Sending a network message per cache line is too expensive for a cluster.

| Grain | Fit |
| ----- | --- |
| Variable | Meaningful to the programmer, who can say what is shared. Most variables are a few bytes, so the overhead problem remains |
| **Page** | What an OS understands. Modifications are noticed with the MMU; one message is amortized over kilobytes. A compiler can place one object per page if you want object-sized sharing on top of pages |
| Language-level object | The runtime knows local vs remote objects and emits the messages. The OS need not change. The mechanism only exists for languages that grew a DSM runtime |

**False sharing.** Page (or object) holds `x` and `y`. Node A only writes `x`. Node B only writes `y`. The DSM sees two writers of one page and runs invalidations or updates that help neither side. Avoid it by layout (programmer or compiler): put independently written data on different pages.

### Access pattern

| Pattern | What DSM must do |
| ------- | ---------------- |
| Single reader, single writer | Mostly just find the remote bytes. No coherence puzzle |
| Multiple readers, one writer | A simpler special case of the next row |
| Multiple readers, multiple writers | Deliver the right value to each read and present one coherent order of writes. The rest of the lesson assumes this case |

### Migration vs replication

The performance number that matters is **access latency**. Local memory is faster, so the design should turn remote accesses into local ones.

| Technique | When it helps | When it hurts |
| --------- | ------------- | ------------- |
| **Migration** | One reader/writer at a time: move the page to that node | A single touch does not repay the copy. With many readers and writers the page bounces and latency goes **up** |
| **Caching** | A copy is made where the page was used, so the next accesses are local | Concurrent writers require coherence. Sprite turned the cache off in the analogous situation |
| **Replication** | Copies sit near the users, including copies made ahead of time for load, hot spots, or survival of a crash | Coherence cost grows with the number of copies. Cap the number of replicas |

If latency is the primary metric, **caching and replication** are the techniques that apply to the general (many readers, many writers) case. Migration does not.

### Consistency actions: push and pull

Per-write invalidate or update, as on a multiprocessor bus, does not pay for itself across a network. DSM coherence looks more like the DFS protocols:

| Style | Also called | Behavior |
| ----- | ----------- | -------- |
| **Push** | Eager, pessimistic | On a write, tell the other copies now. Assumes someone else needs the new value immediately |
| **Pull** | Lazy, optimistic | Ask when you need the value, or on a timer. Assumes you can batch modifications before anyone pays for a message |

There is no separate client and server. Any peer can push or pull. Whether the trigger is every write, 1 ms, or 5 s is decided by the **consistency model**.

---

## 4. A Page-Based Architecture

Each node donates some of its physical frames to the DSM pool (the rest may be private cache, replicas, or metadata). The pool is the global shared memory.

A page address can be **node id + local frame number**. That node is the page’s **home**. Anyone who sees the address knows which manager to ask, so the “where is the manager?” map is effectively present on every node. Per-page metadata (who has a copy, whether it is dirty) stays **partitioned** at the homes. If homes must move — failure, rebalance — do not bake the node id into the address. Put a **replicated mapping table** on every node: hash or index the object id, read the current manager, and update the table when the manager changes. Object ids stay stable.

For many readers and writers the practical accelerator is a **cache** of the page on the node that touched it. The home tracks readers, writers, and which cached copies are dirty, and it drives coherence. That table is the DFS server’s per-file table, except every node is home for some pages and a client for others. Caching can be disabled dynamically, for the same reason Sprite disables it. Locks are another useful column in that table.

**Home vs owner.** If one non-home node is the exclusive writer for a long time, calling home on every update is wasteful. The **owner** is the node currently allowed to drive coherence (the exclusive writer). Ownership moves as the writer moves. The home’s remaining job is to remember who the owner is.

Replicas, separate from demand caches, exist for load balance, hotspot avoidance, and reliability. A data-center pattern is three copies: the original, a neighbor in the same rack, and one farther away (another rack or another site). The home or a designated manager keeps those copies coherent.

Summary of the architecture:

- Every node contributes frames.
- Local caches cut latency.
- Every node manages the pages it is home for, including “who owns this page now.”
- Extra replicas are optional, for load and for not losing the page when a node dies.

### Implementing the intercept

The DSM layer must see every access to shared state (is it local? is it an update that needs a coherence message?) and must **not** see accesses to ordinary private pages.

Use the MMU, the same way demand paging does:

- No valid local mapping for a remote page → fault → OS → DSM sends a request.
- A cached copy is installed **read-only** → a write faults → DSM runs the coherence action (invalidate or update the other copies).

Dirty and accessed bits already maintained by the MMU are enough to build several write-back and invalidation policies.

An object-based runtime can do the same checks in software, with the compiler emitting a test on each reference: remote or local, about to be written or not.

IVY (Li and Hudak) is the concrete system this shape comes from: pages, a manager for each page, write faults that invalidate other copies, and the MMU as the only hardware requirement. Later hardware DSMs (DASH and the like) move the directory lookup into the interconnect and add a weaker memory model so the processor does not stall on every remote write.

---

## 5. Consistency Models

A consistency model is a contract. The memory promises an ordering and a visibility rule **if** the software follows the model’s rules (which APIs it uses, which races it tolerates). This is already true on one CPU: two threads racing on a variable have no defined order unless they lock, use an atomic, or otherwise synchronize. The model says what is guaranteed; the programmer adds locks when that is not enough.

Diagrams in the lecture are real-time timelines drawn by an outside observer who sees every operation at the instant it happens. Notation:

- `R_m1(x)` — read of location `m1` returned `x`
- `W_m1(y)` — write of `y` to `m1`
- Initially every location is `0`

### Strict consistency

Every write is visible everywhere immediately, and every node sees writes in real-time order. A read that happens “just after” a write on a distant node still returns the new value. A node closer to one writer than another may not observe the farther write first.

Even a single multiprocessor does not promise this across cores without extra synchronization. Networks add delay, loss, and reordering. Strict consistency is a theoretical ceiling, not a system you can build.

### Sequential consistency

If two writes are unrelated, real-time order need not be the order anyone observes. What is required:

- All processes see **the same** interleaving of writes.
- Writes from **one** process stay in program order. If P1 writes `m1 = x` and later `m3 = z`, nobody may observe `z` before `x`.

The interleaving need not match the wall clock. It must be one that could have happened on a single shared memory. That is Lamport’s definition: the result is the same as if the operations of all processors were executed in some sequential order, and each processor’s own operations appear in that sequence in program order.

It is illegal for P3 to see `m1 = x` before `m2 = y` while P4 sees `m2 = y` while `m1` is still `0`. If every processor could invent its own order, programs would be impossible to reason about.

### Causal consistency

Forcing one global order on **all** writes is often more than the program needs. If an update of `m2` was computed from a value read out of `m1`, those two writes are **causally related** and every processor must see them in that order. Writes with no such chain are **concurrent** and may appear in different orders on different processors. Writes from one processor are still not reordered.

“Potential causality” is what the memory can see: P2 read `m1` and observed `x`, then wrote `m2 = y`. The memory cannot know whether `y` was actually computed from `x`. Causal consistency orders them anyway. That over-ordering is the motivation for weak models, which let the program say which updates matter.

### Weak consistency

The earlier models have only reads and writes, so the memory must guess which updates are important. Weak consistency adds **synchronization operations**.

A sync does two things:

- Updates this processor performed **before** the sync become visible to others.
- Updates other processors have already published become visible to this processor **after** its own sync.

Calling sync on the writer does not help a reader who has not synced, even if the reader’s operation is later in real time. Both sides must participate. After the reader’s sync, a later read is guaranteed to see the published updates.

Refinements, which exist so the DSM sends fewer messages:

- One sync for all of memory, or a sync per page (or other subset).
- Split the operation into **entry / acquire** (pull in everyone else’s updates) and **exit / release** (push this processor’s updates out).

The memory system must track which operation is which. That bookkeeping is the cost of the tighter control. Release consistency, used by DASH and by many later DSM and language runtimes, is this acquire/release split.

---

## 6. Lesson Summary

- DSM is a peer service: each node owns, serves, and consumes part of one logical address space. It extends shared-memory programs past the cost of huge single-node memories, at the price of remote latency that placement and caching try to hide.
- Hardware DSM needs a special interconnect. Software DSM uses MMU faults. Hybrid designs keep prefetch in software.
- Share at page (or object) granularity, watch for false sharing, prefer caching or replication over migration when there are many readers and writers, and drive coherence by push or pull according to the model.
- Homes track owners and copies. A replicated map lets homes move without renaming pages.
- Strict consistency is not implementable. Sequential consistency gives one common order. Causal consistency orders only related writes. Weak consistency orders only what the program brackets with synchronization.

---

## Quick Reference — Quizzes

1. **Software task common to the hybrid DSMs in Protic, Tomasevic, and Milutinovic.** **Prefetching pages.** Not address translation, and not triggering invalidations.
2. **Best latency techniques for a general DSM (many readers and writers).** **Caching** and **replication**. Migration is reasonable only for a single reader/writer; otherwise the page thrashes and latency rises. Concurrent writers can still make caching expensive enough to turn off, as in Sprite.
3. **Consistency quiz 1.** One processor performs the writes. The other sees `m1 = x` before `m3 = y`, which is program order. **Sequentially consistent: yes.**
4. **Consistency quiz 2.** P3 and P4 observe updates of `m1` and `m2` in opposite orders, and those writes are **not** causally related. **Sequentially consistent: no** (not one common order). **Causally consistent: yes** (concurrent writes may be seen in different orders).
5. **Consistency quiz 3.** P3 and P4 see the updates of `m2` and `m3` in opposite orders. Before writing `m3 = z`, P1 read `m2` and got `y`, so the two writes are potentially causal. **Sequentially consistent: no. Causally consistent: no.**
6. **Consistency quiz 4.** Readers observe writes in arbitrary orders and **do not synchronize**. **Weakly consistent: yes.** Weak consistency promises an order only across sync operations.
7. **Consistency quiz 5.** The same execution with the syncs removed. **Causally consistent: no.** Causal consistency still forbids reordering the writes of a single processor.
8. **Lesson review.** Open reflection. No keyed answer.

### References

- Protic, Tomasevic, and Milutinovic, *Distributed Shared Memory: Concepts and Systems*, IEEE Parallel & Distributed Technology, 1996. The hybrid section is the one the lecture points at (prefetch on DASH and KSR1).
- Li and Hudak, *Memory Coherence in Shared Virtual Memory Systems*, ACM TOCS 7(4), 1989 (IVY).
- Lamport, *How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs*, IEEE Transactions on Computers, 1979 (sequential consistency).
- Silberschatz, Galvin, Gagne, *Operating System Concepts*, 10th ed., Ch. 6 and §19.5. Official contents: [os-book.com TOC](https://www.os-book.com/OS10/toc-dir/toc.pdf). DSM itself is outside that book; the consistency models above are the standard ones the lecture draws.
