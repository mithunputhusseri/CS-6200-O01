# P3L4 - Synchronization Constructs

Paper: The Performance of Spin Lock Alternatives (Thomas Anderson)

## Visual Metaphor (toy shop)

Waiting hurts performance.

1. May repeatedly check to continue - sync using spinlocks
2. May wait for a signal to continue - sync using mutexes and condition variables

Either way wastes productive time (CPU cycles spinning, or cache effects when a blocked process wakes).

## Why more sync beyond mutex / condvar?

Already covered mutexes + condition variables (Birrell + Pthreads). Still need more because:

1. Error-prone - forget unlock, signal wrong CV -> correctness issues; not ease-of-use friendly
2. Lack expressive power - need helper vars for reader/writer invariants, priorities; hard to express arbitrary sync conditions
3. Need hardware support - all software sync needs atomic instructions underneath

Lesson: other constructs + how atomics implement efficient spinlocks.

## Spinlocks

Like a mutex:
- mutual exclusion for a critical section
- lock / unlock

Difference from mutex:
- if lock busy -> thread spins (runs on CPU, repeatedly checks) instead of blocking
- burns CPU until lock free or preempted (timeslice / higher priority)

Simple -> building block for more complex sync. Revisited later for impl strategies.

## Semaphores

Traffic-light analogy: allow threads to go, or block them.

More formal:
- integer counter, initialized to some positive max value
- arrive: if value != 0 -> decrement and proceed; if 0 -> wait
- # threads allowed through = init value
- good for count-related sync (e.g. 5 producers at once -> init = 5)
- init = 1 -> binary semaphore == mutex
- leaving CS: post / signal -> increments counter

History (Dijkstra):
- wait / post historically P and V
- P = proberen (try/test), V = verhogen (increase)

### POSIX Semaphores

- sem_t in semaphore.h
- sem_init(sem, pshared, value) - value = init count; pshared = shared across processes vs threads in one process
- sem_wait(sem), sem_post(sem)

### Quiz: mutex via semaphore

For mutex-like behavior among threads in one process:
- pshared = 0 (not process-shared)
- value = 1 (binary)

sem_wait == lock, sem_post == unlock.

Textbooks often show implementing one sync construct with another (mutex/CV <-> semaphore, etc.).

## Reader / Writer Locks

Distinguish access types:
- read - no modify -> can share concurrently
- write - modifies -> needs exclusive access

OS / language runtimes support RW locks. Use like a mutex but always specify read vs write.

### Using RW locks (Linux)

- type for RW lock
- read_lock / write_lock + matching unlocks
- sometimes called shared vs exclusive locks

Semantics differ across implementations:
1. Recursive read_lock - usually allowed; unlock may release all recursive holds or need one unlock per lock
2. Upgrade - some allow reader to upgrade to writer with priority over new writers; others: release then re-acquire as writer
3. Priority / scheduling coupling - waiting high-priority writer may block new readers from joining current readers

## Monitors

Problem with lock/unlock, wait/signal: easy to misuse pair-wise ops.

Monitors = higher-level construct:
- explicitly name the protected resource
- entry procedures (e.g. readers vs writers)
- condition variables for different waiter types
- enter -> locking/checks automatic; exit -> unlock / signal automatic (hidden from programmer)

History / examples:
- MESA (Xerox PARC)
- Java: every object has internal lock; synchronized methods = monitor entry; compiler inserts locking; notify still explicit

Also refers to programming style: enter/exit CS with mutex + CV (as in threads lesson).

## More synchronization constructs

- Serializers - easier priorities; hide explicit signaling / CVs
- Path expressions - specify regex of allowed interleavings (e.g. many reads OR one write); runtime enforces
- Barriers - reverse of semaphore: block all until n arrive (semaphore allows n then blocks)
- Rendezvous - wait for multiple threads to meet at a point
- Wait-free / optimistic - concurrency without explicit lock/wait; bet no conflicting writes; e.g. RCU (read-copy-update) in Linux

All still need hardware atomics at the bottom for safe state updates / agreement on lock state.

Rest of lesson: build sync (esp. spinlocks) on hardware support. Anderson paper.

## Sync building block: spinlocks (Anderson)

Focus: how spinlocks are implemented; techniques also apply to other constructs that use spinlocks internally.

## Naive spinlock (software only) - incorrect

Init: free = 0, busy = 1.

### Version 1 (check then set + goto spin)

```text
spin:
  if lock == free:
    lock = busy
  else:
    goto spin
unlock: lock = free
```

- Inefficient: continuous spin wastes CPU
- Incorrect: two threads can both see free, both set busy -> both in CS

### Version 2 (while busy then set)

```text
while lock == busy: /* spin */
lock = busy
```

Still inefficient + incorrect: multiple threads exit while, set busy concurrently. Pure software cannot close the check/set race -> need hardware atomics.

## Need for hardware support

Check + set must be indivisible / atomic so only one thread acquires.

Multi-cycle check/set allows arbitrary interleaving (or true overlap on multiple CPUs).

## Atomic instructions

Examples: test-and-set, read-and-increment, compare-and-swap.

Not every arch has every atomic; efficiency varies -> port + optimize sync code per platform.

Hardware guarantees:
- whole multi-step op or none
- mutual exclusion among concurrent atomics (others queued)

Atomic op ~ tiny critical section implemented in HW.

### Test-and-set spinlock

```text
while test_and_set(lock) == busy: /* spin */
```

- TAS: atomically return old value, set location to 1 (busy)
- first thread: old=0 -> exits loop, lock now busy
- others: TAS returns 1 -> keep spinning (also keep rewriting 1 - OK, still busy)

Anderson paper: alternatives using available atomics.

## Shared memory multiprocessors (SMP refresh)

- >1 CPU + memory accessible to all
- single equidistant memory, or multiple memory modules
- interconnect (common today; multiple refs in flight) vs bus (older; one ref at a time on shared bus)
- aka symmetric multiprocessors (SMPs)
- each CPU has caches (hide latency; latency worse under memory contention)

Writes:
1. may disallow cache write -> write memory + invalidate cached copies
2. write-through - write cache + memory
3. write-back - write cache; memory update later (e.g. on eviction)

## Cache coherence

Same data x in multiple caches.

- Non-cache-coherent: software must keep caches coherent
- Cache-coherent: HW keeps caches coherent

Methods:
1. Write-invalidate - writer invalidates other caches; next access = miss -> memory. Lower interconnect BW (send address only); further mods to already-invalid line need no more traffic -> amortize over many writes
2. Write-update - writer updates other caches with new value -> subsequent hits get correct value immediately. Better if others need x soon

Programmer doesn't choose - property of the architecture.

## Cache coherence and atomics

Atomics must order concurrent updates across CPUs.

If atomics operated on cached copies -> hard to coordinate (where cached? update vs invalidate? latency).

So atomics typically bypass caches, go to memory controller -> single ordering point.

Cost:
- atomics slower (always hit memory + contend)
- still generate coherence traffic (invalidate/update) even if value didn't change - for safety
- more expensive on SMP than uniprocessor (bus/interconnect contention)

## Spinlock performance metrics

Objectives for a good spinlock:

1. Low latency - acquire free lock ASAP (ideally one atomic)
2. Low delay / waiting time - when lock frees, stop spinning and acquire ASAP
3. Low contention - on shared bus/interconnect (atomics + coherence traffic). Contention delays other CPUs and the lock owner finishing CS / unlock

### Conflicting metrics quiz

- (1) low latency conflicts with (3) low contention - immediate atomic -> network contention
- (2) low delay conflicts with (3) - continuous spin to notice free ASAP -> contention
- (1) vs (2): depends on algorithm; not marked as general conflict

## Test-and-set spinlock

```text
while test_and_set(lock) == busy: /* spin */
```

- portable (TAS common)
- latency: best (single atomic)
- delay: potentially good (continuous TAS notices free ASAP)
- contention: bad - every spinner hammers interconnect/memory every spin; delays lock owner -> delays unlock
- even with coherent caches, atomics bypass cache -> every spin hits memory

## Test-and-test-and-set (TTS) / spin-on-read

Separate plain test (cache) from atomic:

```text
while (lock == busy) || (test_and_set(lock) == busy):
  /* spin */
```

- while busy: only read cached copy; short-circuit -> no TAS
- when free: evaluate TAS
- aka spin and read / spin on cached value (Anderson term)

Latency/delay: OK, slightly worse than plain TAS (extra cache check).

Contention not fully solved:
- no cache coherence: same as TAS (every read -> memory)
- write-update: all see free at once -> thundering herd of TAS
- write-invalidate (worst): each TAS invalidates everyone; spinners must refetch from memory even if lock still busy -> compounds contention

Root issue: everyone sees free at once -> everyone tries acquire at once.

### Quiz: contention when lock freed (N processors)

- write-update: O(N) - all issue TAS
- write-invalidate: O(N^2) - release + failed TAS invalidations cascade; many refetch + more TAS attempts invalidating others again

## Spinlock delay alternatives

Add delay so not everyone issues TAS at once after seeing free.

### Delay after release

When see free -> delay -> recheck -> maybe TAS.

- fewer simultaneous TAS; fewer invalidate storms while spinning on cache
- latency: still OK (like TTS)
- delay metric: worse; under no contention delay is pure waste

### Delay after every lock reference

Delay each spin-loop iteration.

- helps non-cache-coherent machines (don't constantly pound memory)
- hurts delay even more (delay accumulates even without contention)

### Picking a delay

1. Static - e.g. based on CPU ID x critical-section length
   - simple; under high load spreads atomics
   - bad under low contention (CPU 32 delayed a lot vs CPU 1 even if only two contenders)

2. Dynamic (backoff) - random delay from range based on perceived contention
   - low contention -> small range; high -> large range
   - high load ~ static behavior
   - estimate contention via # failed TAS
   - careful: if delaying every reference, long CS looks like high contention -> delay grows wrongly

## Queueing lock (Anderson lock)

Goal: not everyone sees free / tries acquire at once.

Structure:
- array of flags size N (# processors): each has_lock or must_wait
- pointers: current holder; last index in queue
- arrive -> get ticket = atomically bump queue_last (read-and-increment atomic - less common than TAS)
- spin on private flags[ticket] while must_wait
- release -> set next flag (myplace+1) to has_lock; reset own to must_wait (wrap with modular arithmetic)

Each array slot ~ private lock. Size O(N) vs O(1) for other spinlocks.

### Implementation notes

- init: flags[0] = has_lock, rest must_wait; queue_last global
- atomic only once up front on queue_last; spinning on different vars -> invalidations from atomic don't disturb spin locations
- latency: worse (read-and-inc + mod more expensive than TAS)
- delay: excellent (next waiter signaled directly; can spin continuously on own flag)
- contention: much better (atomic not in spin loop; spin != atomic var)

Requirements for benefits:
1. cache-coherent architecture (else spin may hit remote memory)
2. each array element in separate cache line (else updating one invalidates neighbors' lines)

Solves: only one thread sees free / acquires at a time.

### Quiz: array size for 32 CPUs

Not 32 bits or 32 bytes - neither.
Need one cache line per element -> size = 32 x cache_line_size (e.g. 32 x 64B).

## Spinlock performance comparisons (Anderson Fig. 3)

Setup:
- Sequent Symmetry, 20 CPUs, cache-coherent write-invalidate
- 1 process per processor; each runs CS in loop 1M times
- metric: overhead vs theoretical ideal (no lock contention effects)
- compared TTS / delay variants / queuing (plain TAS off charts - worst)

High load:
- queuing best (most scalable)
- TTS worst (O(N^2) on write-invalidate)
- static delay slightly better than dynamic (no random collisions)
- delay-every-ref slightly better than delay-on-release only (fewer invalidations)

Light load:
- TTS / simple check+TAS good (low latency)
- dynamic delay better than static (less wasted delay)
- queuing worst (high latency of read-and-inc + modular work)

Takeaway: no single best design - choose based on expected workload, arch (write-invalidate vs update), # processors, etc.

## Lesson summary

- sync constructs beyond mutex / CV, and problems they fit
- Anderson spinlock alternatives
- hardware atomics as foundation for implementing locks
