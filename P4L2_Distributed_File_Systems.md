# P4L2 — Distributed File Systems

## Overview

A distributed file system (DFS) hides the fact that files live on another machine, or on many machines, behind the same virtual file system (VFS) interface as a local disk. This lesson is about where to put client and server, how to cache, and what “a write is visible” means once the network sits between processes. NFS is the production example. Sprite is the research example whose design is justified by measured access patterns.

| Source | What it adds |
| ------ | ------------ |
| Lecture (GT CS-6200) | Upload/download vs remote access vs caching, stateless vs stateful, sharing semantics, replication vs partitioning, NFS v3/v4, Sprite’s 30-second write-back and cache disable |
| Nelson, Welch, Ousterhout, *Caching in the Sprite Network File System* (ACM TOCS, Feb 1988) | Delayed write-back, sequential vs concurrent write sharing, measured payoff of client caches. The access-pattern numbers come from the earlier BSD trace study |
| Ousterhout et al., *A Trace-Driven Analysis of the UNIX 4.2 BSD File System* (SOSP 1985) | The measurements Sprite’s authors designed against |
| Silberschatz, Galvin, Gagne — *Operating System Concepts*, 10th ed., §15.6–15.8 and Ch. 19.6–19.8 | Remote file systems, consistency semantics (UNIX, session, immutable), NFS, caching vs remote service, cache location and update policy |

The same choices (cache or not, who tracks state, replicate or partition) apply to distributed services that are not file systems. The next lesson takes the peer-to-peer case, using memory as the example.

```mermaid
flowchart LR
  APP[Application] --> VFS
  VFS -->|local path| LFS[Local FS]
  VFS -->|remote path| CL[NFS client]
  CL -->|Sun RPC| SRV[NFS server]
  SRV --> SVFS[Server VFS]
  SVFS --> DISK[Server disk]
```

---

## 1. What a DFS Is

Modern kernels already hide device and on-disk layout differences behind the VFS. They can also hide the absence of a local disk: the bytes live on a remote server, and the client may only cache them. A client machine plus a server machine is enough to call the result a distributed file system.

### Models

| Model | Idea | Scaling note |
| ----- | ---- | ------------ |
| **Client + separate server** | The case this lesson develops | Caching and consistency are the hard parts |
| **Replicated servers** | Every server stores every file | Survives a server crash; requests can be spread out. Capacity is still one machine’s disk, because each replica holds everything |
| **Partitioned servers** | Each machine stores a subset (by name range, or by a cut of the directory tree) | Add a machine to store more bytes. A crash loses that machine’s files. A popular file becomes a hotspot |
| **Partition + replicate** | Split into volumes, then replicate each volume, sometimes to different degrees | Read-only or hot volumes can have more copies than cold, write-heavy ones. Common in large storage systems |
| **Peers** | Every node stores some files and serves requests, usually for what it stores | No clean client/server split. Deferred to the DSM lesson |

### Toy-shop picture

A DFS is a set of parts warehouses for one shop. Each warehouse is reached through a defined interface (the VFS). Each must keep an inventory that managers can trust (consistency). Warehouses may be storage-only, storage plus processing, or specialized by part type (different distribution models).

---

## 2. Remote Service: Two Extremes and the Middle

Assume one client and one server.

| Model | Behavior | Gain | Cost |
| ----- | -------- | ---- | ---- |
| **Upload / download** | On use, copy the whole file down; work locally; write the whole file back. Closer to FTP or a version-control checkout than to a POSIX file system | After the download, operations are local and fast | Even a one-byte edit moves the entire file. The server loses track of what the client is doing, so sharing is hard |
| **True remote access** | Every read and write goes to the server. No client cache, no client disk | The server sees every access and can keep one consistent file | Network latency on every operation, including repeated reads of a read-only file. The server saturates sooner, so fewer clients fit |
| **Caching compromise** | Clients keep blocks (and may prefetch, as a local file system does). They tell the server about their writes, and they ask whether a cached copy is still current | Lower latency, and the server does less work, so it scales further. The server is still in the path and can refuse accesses | The server must store extra state and run a consistency protocol. Clients see sharing rules that are weaker than a local Unix file system |

### Stateless vs stateful servers

| | **Stateless** | **Stateful** |
| --- | --- | --- |
| What the server remembers | Nothing about who has which file | Which clients cache or lock which files, and whether those accesses are reads or writes |
| Request shape | Self-contained: file identity, absolute offset, and the bytes | Can be incremental (“next 1 KB of this open file”) |
| Fits | Upload/download, or pure remote access | Caching with consistency; also locking |
| Crash | Restart and continue. Clients reissue timed-out requests and get the same kind of answer. No recovery protocol | State must be checkpointed or rebuilt, or the file system is inconsistent after restart |
| Other cost | More bytes per request, because nothing is implied by “this session.” No RAM spent on client tables | CPU and memory for the tables and the protocol. The exact cost depends on when caches are allowed and how strict the sharing rules are |

A stateless server **cannot** keep caches coherent, because coherence is exactly the state of “who has a copy.” That is the main argument against it, given how much caching is worth.

---

## 3. Caching and Sharing Semantics

Clients may operate on cached blocks (open, read, write) without a server round trip. Coherence is the problem: clients 1 and 2 both cache file F; client 2 writes F′ and updates the server; when does client 1 notice?

Multiprocessor caches use write-invalidate or write-update on every store. A data-center round trip is too expensive, and file workloads often do not need per-write coherence. DFS protocols instead run:

- **on demand** (at open, or when the client is about to use the file), or
- **periodically**, and
- either **client-driven** (the client asks “has this changed?”) or **server-driven** (the server pushes an invalidation to clients that hold a copy).

The schedule has to match the sharing semantics the file system promises.

### From one machine to many

On one Unix machine, process A’s write of `c` is immediately visible to process B’s read, even before the block reaches disk, because both use the **same buffer cache**. That is **UNIX semantics**.

Across machines, the message that carries the write takes time. Process B can read `ab` after A has already written `c`. There is no finite delay you can insert before every read that guarantees every in-flight write has arrived. DFSes therefore **relax** visibility and publish the rule so programmers can reason about it.

| Semantics | Rule |
| --------- | ---- |
| **UNIX** | Every write is immediately visible to every reader |
| **Session** | A **session** is open-to-close. On close, the client writes its changes back. On open, it does not trust the cache; it checks the server for a newer version. Two overlapping sessions may see different bytes. Concurrent writers are possible; the rule does not say whether the last close wins, the copies merge, or the client gets an error. Bad fit when many clients must see each other’s writes without closing, or when files stay open for a long time |
| **Periodic** | Clients push dirty data on a timer; servers push invalidations on a timer. Think of a **lease on freshness**, not an exclusive lock. The window of inconsistency is bounded, so conflicts are smaller and easier to repair. The client does not know the window, so the API also offers an explicit flush and an explicit sync, as local file systems do for disk |
| **Immutable files** | No in-place update. Replace a file by writing a new one (photo-sharing style) |
| **Transactional** | The client marks a set of operations that must become visible atomically |

Files and directories are different workloads (locality, lifetime, size, sharing). It is normal to give them different semantics, or the same periodic protocol with different periods. Directories are often shared more widely than the files inside them. NFS and Sprite both special-case directories.

### Server state for session semantics, server-driven

Per-file server metadata that matches this design:

- the set of **current readers** (invalidations must reach them)
- **all current writers**, not a single writer (sessions may overlap)
- a **version number**, so the server can tell a client that is still on an old copy from one that has the new copy

“The one current writer” is the wrong record, because session semantics allows concurrent writers.

### Where blocks can be cached

1. **Client memory** (the buffer cache), the same place a local file system puts disk blocks.
2. **Client local disk** (HDD or SSD), when a local read is cheaper than the network.
3. **Server memory.** Useful only while requests from many clients still hit the same blocks. Heavy interleaving destroys that locality, and the server cache stops helping.

---

## 4. Replication and Partitioning

**Replication.** Every machine holds a full copy.

- Reads spread across replicas (better latency and availability).
- A failed replica does not take data with it.
- Writes are the hard part. They must stay consistent both with client caches and with the other replicas. Writing every replica before the call returns slows every write. Writing one replica and pushing the rest in the background is faster and can diverge; one repair rule is **majority vote**. The lecture stops there.

**Partitioning.** Each machine holds a subset, by filename range (`a–m` vs `n–z`) or by a cut of the directory tree.

- Each server has fewer files, so those requests return faster.
- Total bytes scale by adding machines. Replication cannot do that: every server must still hold every byte, so capacity is the largest single disk.
- A write hits one machine.
- Failure loses that partition. Load balancing has to follow the access pattern or one file becomes a hotspot.

**Both together.** Partition into volumes, then replicate each volume. Read-only data can have more copies than data that is also written. Hot files can sit in smaller, more heavily replicated partitions so each machine sees a similar request rate.

**Quiz.** Three servers, 100 files each.

| | Replicated | Partitioned |
| --- | --- | --- |
| Files stored | **100** (every machine holds the same 100) | **300** |
| Fraction lost if one machine dies | **0%** | **33%** (one machine’s files, rounded) |

Replication buys fault tolerance. Partitioning buys capacity. Using both is how you get some of each.

---

## 5. NFS

**Network File System**, from Sun, is the production DFS in this lesson. Sun RPC exists in large part because NFS needed it. Clients call the usual VFS operations. The VFS sends local files to the local file system and remote files to the NFS client, which uses RPC to an NFS server. The server turns the RPC into an ordinary VFS operation on its own disk. From the server kernel’s point of view, an NFS request looks like any other file operation.

On open, the server builds a **file handle**: a byte string that names the server and the server-local file. The client stores it and sends it with every later call. If the file is removed, or the binding no longer matches, the handle is **stale** and the call fails.

| “Stale handle” candidate | Verdict |
| ------------------------ | ------- |
| File contents are out of date | No. That is a consistency problem, not a stale handle |
| Server is not responding | No. That is an RPC or network error |
| **The file on the server has been removed** | **Yes** |
| The file has been open too long | No. Some systems use time-limited opens. NFS does not |

Write payloads travel in the RPC request. Read payloads travel in the RPC reply.

### Versions and cache rules

Linux distributions commonly ship **NFSv3** and **NFSv4**.

| | NFSv3 | NFSv4 |
| --- | --- | --- |
| Protocol | **Stateless** by specification | **Stateful** by specification |
| Caching and locking | Not in the core protocol; real implementations add modules that provide them | In the protocol: caching, locking, **delegations** |

Sharing behavior that implementations actually provide:

- For files that are **not** updated concurrently, behavior is **session-like**: flush on close; on open, revalidate and replace cached blocks if the server has a newer copy.
- **Periodic revalidation** is also on, which breaks pure session semantics as soon as two clients write the same file during one session. The period is configurable and can be turned off (then the system stays session-like).
- Defaults used in the lecture: about **3 seconds** for regular files and **30 seconds** for directories. Directories change less often, and their changes merge more easily, so they are checked less often. (The usual Linux mount knobs are `acregmin` / `acdirmin` in this range; attribute cache timeouts are not one number in the protocol.)

NFSv4 **delegation** hands a client full management of a file for a while, so those checks can stop.

Locking is **lease-based**. The server grants the lock for a time. The client releases it or renews it before the lease ends. If the client crashes or the network splits, the lease expires and the server may grant the lock to someone else. When the client returns, it learns the lease is gone and must redo work that was not applied under a still-valid lock. NFSv4 also has a reader/writer **share reservation**, with upgrades and downgrades between the two.

**Quiz — which semantics does NFS implement?** Not immutable (files are updated in place). Not UNIX (a write is not instantly visible everywhere). It has a session-style flush on close and check on open, and a periodic check in the middle. With the periodic checks disabled it is session semantics; with them enabled it is not purely session and not purely periodic. The lecture’s keyed answer is **neither**.

The textbook (§15.7–15.8) draws the same three-way contrast — UNIX semantics, session semantics, immutable files — and then describes NFS as a remote file system reached through the VFS, with client-side caching whose consistency is weaker than a local disk. Chapter 19.8’s cache-update policies (write-through, delayed write, write-on-close) are the design space Sprite and NFS occupy below.

---

## 6. Sprite

**Sprite** is a research network OS from Berkeley, built and actually used there, not a product like NFS. The design discussion follows Nelson, Welch, and Ousterhout, *Caching in the Sprite Network File System*.

The paper’s useful feature is that the policy is derived from traces, not from a hoped-for workload. The traces are the 1985 BSD study (Ousterhout et al.): three days of program development, text processing, and CAD on 4.2 BSD, analyzed again for Sprite.

### What the traces said

| Observation | Design consequence |
| ----------- | ------------------ |
| About **one third** of file accesses are writes | A cache helps the other two thirds. **Write-through** still sends every write to the server, so it cannot cut traffic by more than about two thirds. Not good enough |
| **75%** of files are open **&lt; 0.5 s**; **90%** are open **&lt; 10 s** | **Write-on-close** (session semantics, also used by NFS and Andrew) still talks to the server almost immediately. It does not remove the traffic, and it stalls the process that closes the file |
| **20–30%** of new data is deleted within **30 s**; about **50%** within **5 minutes** | Delaying the write-back lets a lot of data die in the cache and never move |
| Concurrent write sharing is **rare** | Do not optimize the common path for many simultaneous writers. Do still handle the rare case correctly |

Sprite therefore does **not** write back on close. A file may be opened, written, closed, and opened again several times before any byte reaches the server. That is how they attack the one-third of operations that are writes.

### The policy

- **Delayed write-back**, same idea as local Unix: every **30 seconds**, write back dirty blocks that have **not** been modified in the last 30 seconds. Recently dirtied blocks are probably still being edited, so sending them now would send them again. The 30-second threshold matches the “deleted within 30 seconds” observation. A client write reaches the server cache in 30–60 seconds and the server disk 30–60 seconds after that.
- **Every open goes to the server.** The client cannot resolve and open a file from a cached directory alone. In the lecture’s account, **directories are not cached** for this reason.
- If the opener is a new writer and some previous client still holds dirty blocks, the server **recalls** those blocks first.
- **Concurrent writers: turn caching off** for that file and serialize every operation at the server. Sharing is rare, so the penalty is rare. When only one writer remains, caching can be turned back on.

Two sharing modes:

| Mode | What Sprite does |
| ---- | ---------------- |
| **Sequential sharing** | Clients take turns. Caching stays on. Semantics are sequential: the next opener sees the previous writer’s bytes, because the server collected them |
| **Concurrent sharing** | Two writers at once. Caching is disabled until one closes |

The paper states the mechanism in server state. For each file the server tracks whether it is uncached, cached read-only by several clients, or cached writable by **one** client. A second writer causes a callback that forces the first writer’s dirty blocks back and then marks the file uncacheable. The lecture’s walk-through is that state machine in time order.

Paper results worth remembering next to the policy: with client caches, diskless Sprite workstations ran within about **0–12%** of workstations that had local disks; client caching cut **server load by about half** and **network traffic by about 90%**. The file cache and the virtual-memory system also negotiate RAM, so the cache can grow when VM pressure is low.

### Walk-through and the state it needs

Start with readers plus one writer. Opens go to the server and are allowed. Everyone may cache blocks. The writer timestamps dirty blocks so the 30-second write-back knows which ones have gone quiet.

The writer may close and reopen. The open still hits the server, and the client compares its version with the server’s.

| Client, per file | Server, per file |
| ---------------- | ---------------- |
| Whether the file is cached | Current readers |
| Which blocks are cached | Current writer |
| Last-modified time of each dirty block | Version number |
| Version number | Whether the file is currently cacheable |

**Sequential writer.** W1 has closed. W2 opens. The server pulls dirty blocks from W1 (W1 can list them), installs W2 as the writer, bumps the version, and lets W2 cache.

**Concurrent writer.** W2 still has the file open. W3 opens to write. The server recalls W2’s dirty blocks, sees that W2 has not closed, and sets **cacheable = no**. W2 and W3 keep the file, but every access goes to the server. When one of them closes — the server sees the close because nothing is cached — it sets cacheable again, and the remaining client may cache.

That dynamic on/off switch is Sprite’s distinctive mechanism.

---

## 7. Lesson Summary

- A DFS is a file service split across machines, usually behind the VFS. This lesson’s model is clients plus servers; replication, partitioning, and peers are the other shapes.
- Upload/download and pure remote access are the extremes. Production systems cache, which forces a stateful server and an explicit sharing rule (session, periodic, immutable, or transactional) because UNIX semantics do not survive network delay.
- Replication favors survival of failures and caps capacity at one disk. Partitioning favors capacity and loses a fraction of the files with each crash. Real systems combine them.
- NFS is stateless in v3 and stateful in v4, uses file handles over Sun RPC, and in practice mixes session flushes with periodic revalidation (about 3 s for files, 30 s for directories) plus leases for locks.
- Sprite caches aggressively, writes back blocks that have been quiet for 30 seconds, recalls dirty data on the next open, and disables caching only while two writers overlap. The numbers that justify this are the BSD traces: one-third writes, most files open for a fraction of a second, much new data deleted within minutes, concurrent writing uncommon.

---

## Quick Reference — Quizzes

1. **Where can file blocks be cached with one server and many clients?** **Client memory** (buffer cache), **client local disk**, and **server memory**. The server cache helps only when client requests still share locality.
2. **Per-file server state for server-driven invalidations and session semantics.** **Readers**, **current writers** (plural), and a **version number**. Not a single “current writer.”
3. **Three machines × 100 files.** Replicated: **100** files stored, **0%** lost if one machine fails. Partitioned: **300** files stored, **33%** lost.
4. **When is an NFS file handle stale?** When **the file on the remote server has been removed**. Not merely because the contents changed, the server is silent, or the file stayed open.
5. **Which sharing semantics does NFS’s cache protocol implement?** **Neither** pure UNIX, session, periodic, nor immutable. It borrows the close/open behavior of session semantics and the timed checks of periodic semantics, and the mix depends on configuration. The keyed choice is neither.
6. **Lesson review.** Open reflection. No keyed answer.

### References

- Nelson, Welch, and Ousterhout, [Caching in the Sprite Network File System](https://dl.acm.org/doi/10.1145/35037.42183), ACM TOCS 6(1), 1988. Berkeley tech report UCB/CSD-87-345.
- Ousterhout et al., [A Trace-Driven Analysis of the UNIX 4.2 BSD File System](https://dl.acm.org/doi/10.1145/323647.323631), SOSP 1985. Source of the 75% / 90% open-time figures and the deletion rates.
- Silberschatz, Galvin, Gagne, *Operating System Concepts*, 10th ed., §15.5–15.8 and §19.6–19.8. Official contents: [os-book.com TOC](https://www.os-book.com/OS10/toc-dir/toc.pdf).
