# Midterm Sample Questions and Answers

Study guide based on course notes for Introduction to Operating Systems (process and thread lectures, Sun operating system kernel papers, and the Flash web server paper). Abbreviations are expanded in full throughout.

---

# Part 1 — Introduction to Operating Systems

---

## Question 1. What are the key roles of an operating system?

**Answer**

An operating system is a layer of systems software that sits between applications and hardware. Its key roles are:

1. **Abstract hardware** — Present a simpler view of complex devices (for example, files instead of disk blocks, sockets instead of raw network packets, memory pages instead of raw physical addresses).
2. **Arbitrate hardware** — Allocate and control shared resources (central processing unit time, physical memory, disks, network devices) among many applications.
3. **Enforce policies** — Apply rules for fairness, safety, and limits (for example, maximum open files per process, scheduling priorities, memory usage thresholds).
4. **Provide isolation and protection** — Keep processes from reading or overwriting each other’s memory unless sharing is explicitly set up.
5. **Hide complexity** — Let applications request services through a system-call interface so developers do not manage low-level hardware details themselves.

---

## Question 2. Can you make a distinction between operating system abstractions, mechanisms, and policies?

**Answer**


| Element         | Meaning                                         | Examples                                                                                         |
| --------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Abstraction** | High-level concept the operating system exposes | Process, thread, file, socket, memory page                                                       |
| **Mechanism**   | Operation that acts on an abstraction           | Create, schedule, open, write, allocate, map a page                                              |
| **Policy**      | Decision about *how* a mechanism is used        | Least-recently-used page replacement; maximum sockets per process; which ready process runs next |


**Memory example**

- Abstraction: memory page (fixed-size addressable region, often four kilobytes).
- Mechanisms: allocate the page in dynamic random access memory; map it into a process address space; copy it to disk if needed.
- Policy: keep recently used pages in physical memory; swap least-recently-used pages to disk.

---

## Question 3. What does the principle of separation of mechanism and policy mean?

**Answer**

Build flexible mechanisms that can support many different policies, instead of hard-wiring one policy into the mechanism.

For memory management, the operating system should be able to track access timing or frequency so it can implement least-recently-used, least-frequently-used, or even random replacement — and choose the policy that fits the setting. Different workloads and platforms need different policies; flexible mechanisms make that possible without redesigning the core operations.

---

## Question 4. What does the principle “optimize for the common case” mean?

**Answer**

Understand how the system will actually be used, then tune design and policy for the frequent path, not for rare edge cases.

You need to know:

- Where the operating system runs (desktop, server, embedded).
- What the machine looks like (number of processors, memory size, devices).
- What applications and workloads are typical.
- What those workloads require.

Example from the Sun operating system kernel work: mutex enter and exit happen far more often than interrupts, so the design made the common mutex path cheap (no interrupt-priority raise on every lock) even if the interrupt path became slightly more expensive.

---

## Question 5. What happens during a user–kernel mode crossing?

**Answer**

Hardware distinguishes at least two modes:

- **Kernel mode (privileged)** — A special bit in the processor is set; instructions that manipulate hardware are allowed.
- **User mode (unprivileged)** — That bit is clear; privileged instructions and forbidden memory accesses are not allowed.

During a crossing:

1. Control transfers from the user process into the operating system (or back).
2. Privilege mode flips (user to kernel, or kernel to user).
3. Registers and execution context are saved or restored as needed.
4. Arguments or results may be copied between user address space and kernel.
5. Execution jumps to the right kernel handler or resumes at the next user instruction.

Crossings are not free: on a roughly two-gigahertz Linux machine they can take on the order of fifty to one hundred nanoseconds, and kernel code can also evict application data from the hardware cache, causing later cache misses.

---

## Question 6. What are some of the reasons why user–kernel mode crossing happens?

**Answer**

Common reasons include:

- The application issues a **system call** (open a file, read, write, allocate memory, send on a socket, and so on).
- The application attempts a **privileged instruction** or illegal memory access → hardware **trap**.
- A **hardware interrupt** arrives (timer, disk completion, network packet).
- A **page fault** or other exception that the operating system must handle.
- The operating system delivers a **signal** into the process (which may involve mode changes around handler setup).

Only the kernel may perform direct hardware access and change resource allocations, so applications must cross into the kernel for those services.

---

## Question 7. What is a kernel trap? Why does it happen? What are the steps that take place during a kernel trap?

**Answer**

A **kernel trap** is a hardware-forced transfer of control from user mode to the operating system when something illegal or privileged is attempted (or when certain exceptions occur).

**Why it happens**

- Privileged instruction executed in user mode.
- Forbidden memory access (for example, bad address → segmentation fault style exception).
- Other exceptions that require operating system intervention.

**Typical steps**

1. Hardware interrupts the current instruction stream.
2. Hardware saves enough state to resume later and switches the processor into privileged (kernel) mode.
3. Control jumps to a predefined trap entry point in the operating system.
4. The operating system inspects the trap cause.
5. The operating system either grants the needed access according to policy, fixes the condition (for example, bring in a page), or terminates the process if the action was illegal.
6. If the process continues, the operating system restores user context and returns to user mode.

---

## Question 8. What is a system call? How does it happen? What are the steps that take place during a system call?

**Answer**

A **system call** is an explicit request by an application for an operating system service through a published interface (for example, open, read, write, send, fork).

**How it happens (typical synchronous flow)**

1. The application places arguments in a well-defined location (registers and/or memory) and selects a system-call number.
2. The application invokes the system-call instruction / trap into the kernel.
3. Mode switches from user to kernel; control enters the kernel at the system-call dispatcher.
4. The kernel validates arguments, performs the privileged operation (file input/output, memory allocation, and so on).
5. The kernel writes results (and/or an error code) back.
6. Mode switches from kernel to user; execution resumes at the instruction after the call.

Passing arguments can be by value or by address. In the synchronous model, the process waits until the call completes. System calls are necessary but costly because of mode switches, argument marshaling, and cache pollution.

---

## Question 9. Contrast the design decisions and performance tradeoffs among monolithic, modular, and microkernel-based operating system designs.

**Answer**


| Criterion               | Monolithic                                                 | Modular                                             | Microkernel                                                      |
| ----------------------- | ---------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------- |
| Core idea               | Almost all services live in one large kernel address space | Core kernel plus loadable modules behind interfaces | Tiny kernel; most services run as user-level servers             |
| Kernel size             | Large                                                      | Medium (core + modules)                             | Small                                                            |
| Common-path performance | Excellent (direct function calls)                          | Good (some interface indirection)                   | Often slower (message passing and extra mode crossings)          |
| Customization           | Poor (rebuild/patch whole kernel)                          | Strong (load/replace modules)                       | Strong (swap user-level servers)                                 |
| Fault isolation         | Weak (one bug can crash the machine)                       | Moderate                                            | Strong (crashing file system or driver need not kill the kernel) |
| Footprint control       | Weak                                                       | Strong                                              | Strong                                                           |
| Verifiability           | Hard                                                       | Hard                                                | Best (small trusted base)                                        |
| Typical examples        | Classic Unix, early Linux                                  | Modern Linux with loadable kernel modules           | Mach, QNX, MINIX 3, L4                                           |


**Summary tradeoff:** monolithic designs optimize for speed and integration; modular designs balance flexibility and performance; microkernels optimize isolation and verifiability at the cost of inter-process communication and user–kernel crossings. Linux is often described as a modular monolithic kernel; macOS is a hybrid (Mach-influenced core plus Berkeley Software Distribution Unix layer).

---

# Part 2 — Processes, Threads, Synchronization, and Servers

---

## Question 10. Process versus thread: describe the distinctions. What happens on a process versus thread context switch?

**Answer**


|               | Process                                                               | Thread                                                                   |
| ------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Address space | Private virtual memory                                                | Shares the process’s virtual memory                                      |
| What it owns  | Address space, open files, credentials, signal handlers (heavy state) | Program counter, registers, stack, signal mask, attributes (light state) |
| Creation cost | High (new address space, page tables, resources)                      | Lower (mostly a stack and a control block)                               |
| Isolation     | Operating system isolates processes by default                        | Threads of one process intentionally share; programmer must synchronize  |
| Communication | Inter-process communication (messages or explicit shared segments)    | Direct loads and stores of shared memory                                 |


**Process context switch**

1. Save current process registers into its process control block.
2. Possibly switch address-space mappings (page tables / translation lookaside buffer effects).
3. Restore the next process’s process control block into the processor.
4. Resume. Cost includes direct register work plus indirect costs (cold cache, translation lookaside buffer misses, pipeline flush).

**Thread context switch (same process)**

1. Save current thread’s program counter, registers, and stack pointer into its thread control block.
2. Restore the next thread’s registers and stack.
3. Usually **no** full address-space change if both threads belong to the same process — cheaper than a process switch.

---

## Question 11. Describe the states in a lifetime of a process.

**Answer**

Classic five-state model:


| State                 | Meaning                                             |
| --------------------- | --------------------------------------------------- |
| **New**               | Process is being created                            |
| **Ready**             | Admitted and waiting for a processor                |
| **Running**           | Instructions executing on a central processing unit |
| **Waiting (blocked)** | Waiting for input/output or an event                |
| **Terminated**        | Finished or killed; resources being reclaimed       |


**Transitions**

- New → Ready (admitted)
- Ready → Running (scheduler dispatch)
- Running → Ready (time slice expired / preempted)
- Running → Waiting (input/output or event wait)
- Waiting → Ready (event completion)
- Running → Terminated (exit)

---

## Question 12. Describe the lifetime of a thread.

**Answer**

A thread is a sequential flow of control inside a process. Typical lifetime:

1. **Create** — Library or kernel creates a thread object (identifier, stack, registers, attributes) and makes it runnable (`Fork` / `pthread_create`).
2. **Ready** — Eligible to run on a kernel-level thread / processor.
3. **Running** — Executing its start procedure.
4. **Blocked / waiting** — Waiting on a mutex, condition variable, input/output, join, and so on.
5. **Runnable again** — Wakeup moves it back to ready.
6. **Terminated** — Start procedure returns or the thread exits; a joinable thread is reaped by `Join` / `pthread_join`, or a detached thread’s resources are freed automatically.

Throughout its life the thread shares the process address space, open files, and other process-wide resources with sibling threads.

---

## Question 13. Describe all the steps which take place for a process to transition from a waiting (blocked) state to a running (executing on the central processing unit) state.

**Answer**

1. The awaited event completes (disk read finishes, message arrives, lock becomes available, and so on).
2. The operating system moves the process from the **waiting** queue to the **ready** queue (it is still not on a processor).
3. The **central processing unit scheduler** eventually selects that process (based on priority, fairness, time-sharing policy, and so on).
4. If another process is currently running, the operating system **preempts** it: saves its context into its process control block.
5. The operating system **restores** the waiting-turned-ready process’s process control block into the processor (registers, program counter, address-space context as needed).
6. The process is now in the **running** state and resumes execution at the point it left off.

So the path is: **Waiting → Ready → (schedule + dispatch) → Running**. There is no direct jump from waiting to running without becoming ready and being selected by the scheduler.

---

## Question 14. What are the pros and cons of message-based versus shared-memory-based inter-process communication?

**Answer**


| Aspect                       | Message passing                                                                          | Shared memory                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| How data moves               | Through an operating-system channel (pipe, socket, mailbox): copy into channel, copy out | Operating system maps a shared region; processes read and write directly |
| Operating system involvement | High on every send/receive                                                               | Mostly at setup                                                          |
| Ease of use                  | Often simpler; operating system helps with synchronization model                         | Harder; applications must implement locks, barriers, and so on           |
| Performance                  | Higher overhead (copies and system calls)                                                | Usually faster on the hot path                                           |
| Isolation                    | Stronger (kernel mediates)                                                               | Weaker (shared writable memory)                                          |
| Errors                       | Mis-send / mis-receive bugs                                                              | Races and corruption if synchronization is wrong                         |


**Message passing:** safer and clearer; slower.  
**Shared memory:** faster; more error-prone.

---

## Question 15. What are benefits of multithreading? When is it useful to add more threads, when does adding threads lead to pure overhead? What are the possible sources of overhead associated with multithreading?

**Answer**

**Benefits**

- Parallel speedup on multiple processors.
- Hide idle time on one processor when t_{\text{idle}} > 2 \times t_{\text{context switch}}.
- Specialization (hotter caches when a thread always does the same kind of work).
- Cheaper sharing than multiple processes (shared address space).
- Better responsiveness (user interface, servers handling many clients).
- Latency hiding (return quickly; finish leftover work in a background thread).

**When adding threads helps**

- There is idle time to hide (input/output waits).
- There is parallel work and free processors.
- Stages or roles benefit from specialization.

**When adding threads is pure overhead**

- Work is already central-processing-unit-bound on all cores with no idle time.
- Extra threads only contend on the same lock.
- Context-switch and cache-thrash cost exceeds useful work.
- Too many ready threads cause scheduler thrash (blocked threads are cheap; many *runnable* threads are not).

**Sources of overhead**

- Thread create / destroy / stack memory.
- Context switches.
- Lock contention and cache-line bouncing.
- Synchronization system calls (or futex wakes).
- False sharing.
- Extra scheduling and signal coordination in many-to-many models.

---

## Question 16. Describe the boss–worker multithreading pattern. If you need to improve a performance metric like throughput or response time, what could you do in a boss–worker model? What are the limiting factors in improving performance with this pattern?

**Answer**

**Structure**

- **Boss** accepts work and assigns it.
- **Workers** perform entire tasks.

Throughput is roughly limited by how fast the boss can hand out work:




\text{Throughput} \approx \frac{1}{\text{boss time per order}}


**Variants**

- Boss tracks free workers and signals one directly (workers need little mutual synchronization; boss does more work).
- Boss enqueues to a shared queue; idle workers dequeue (usually lower boss time per order; everyone syncs on the queue).
- Specialized workers (better locality and quality of service; harder load balancing).

**How to improve throughput or response time**

- Make the boss thinner (queue handoff instead of heavy tracking).
- Add workers when idle time or parallel work exists (static pool or dynamic pool).
- Specialize workers for hot task types (disk versus compute).
- Size the queue and apply back-pressure when full.

**Limiting factors**

- Boss becomes the bottleneck.
- Queue synchronization overhead.
- Weak locality if similar work is not pinned to the same worker.
- Pool-management cost if growing and shrinking dynamically.
- If the queue is full, the boss blocks.

---

## Question 17. Describe the pipelined multithreading pattern. If you need to improve a performance metric like throughput or response time, what could you do in a pipelined model? What are the limiting factors in improving performance with this pattern?

**Answer**

**Structure**

- Work is split into **stages** (parse → compute → write, and so on).
- Each stage is one or more threads.
- Many tasks are in flight in different stages.
- Stages usually communicate through shared buffers (elasticity) or explicit handoff.

Throughput is limited by the **weakest (slowest) stage**.

**How to improve throughput or response time**

- Put a **thread pool** on the slow stage (not only one thread).
- Rebalance work across stages.
- Tune buffer sizes between stages.
- Specialize stages for cache locality.
- On one processor, still useful if stages hit real delays (page faults, input/output).

**Limiting factors**

- Pipeline balance is brittle; one slow stage caps the system.
- Number of stages statically caps concurrency structure.
- Buffer synchronization cost.
- End-to-end latency can look worse even when total completion improves via specialization.

---

## Question 18. What are mutexes? What are condition variables? Can you quickly write the steps/code for entering/exiting a critical section for problems such as reader/writer, reader/writer with selective priority (for example, reader priority versus writer priority)? What are spurious wake-ups, how do you avoid them, and can you always avoid them? Do you understand the need for using a `while()` loop for the predicate check in the critical section entry code examples in the lessons?

**Answer**

### Mutexes

A **mutex** (mutual exclusion lock) allows at most one thread into a critical section at a time. It typically tracks locked/unlocked status, owner, and a queue of blocked waiters. Shared mutable data should be accessed only while holding the associated mutex.

### Condition variables

A **condition variable** lets threads wait for a *predicate* on shared data to become true. Used with a mutex:

- `Wait(mutex, condition)` — atomically release the mutex, block, later re-acquire the mutex and return.
- `Signal(condition)` — wake at least one waiter.
- `Broadcast(condition)` — wake all waiters.

### Canonical critical-section pattern

```text
Lock(mutex)
    while (predicate is not true):
        Wait(mutex, condition)
    // predicate is true — update shared state
    Signal and/or Broadcast the waiters who might now proceed
Unlock(mutex)
```

Always use `**while**`, not `if`, around `Wait`. Under Mesa / Portable Operating System Interface style semantics, a wakeup does not mean the predicate is still true: another thread may have taken the resource, `Signal` may wake extras, or a spurious wakeup may occur. Correctness is local to the wait site if you re-check the predicate.

### Reader / writer (basic)

Shared state: `resource_counter` = 0 (free), greater than 0 (that many readers), −1 (one writer). Conditions: `read_phase`, `write_phase`.

**Reader enter / exit**

```text
Lock(counter_mutex)
    while resource_counter == -1:
        Wait(counter_mutex, read_phase)
    resource_counter = resource_counter + 1
Unlock(counter_mutex)
// ... read ...
Lock(counter_mutex)
    resource_counter = resource_counter - 1
    if resource_counter == 0:
        Signal(write_phase)   // last reader: a writer may proceed
Unlock(counter_mutex)
```

**Writer enter / exit**

```text
Lock(counter_mutex)
    while resource_counter != 0:
        Wait(counter_mutex, write_phase)
    resource_counter = -1
Unlock(counter_mutex)
// ... write ...
Lock(counter_mutex)
    resource_counter = 0
Unlock(counter_mutex)
Broadcast(read_phase)         // prefer signal after unlock
Signal(write_phase)
```

### Selective priority

- **Reader priority (can starve writers):** new readers enter whenever no writer is active, even if writers wait — `resource_counter` may never return to 0.
- **Writer priority / anti-starvation:** if a writer is waiting, new readers wait as well (extra flag or waiting-writer count checked in the reader’s `while` predicate). Writers then get a fair chance when the last reader leaves.

### Spurious wake-ups

A thread wakes even though it **still cannot** proceed (wrong condition, broad `Broadcast`, Mesa extra wake).

**Mitigations (performance, not only correctness)**

- Always re-check the predicate in a `while` loop (correctness).
- Prefer `Signal` when only one waiter can make progress.
- Split conditions (readers versus writers) to cut useless wakes.
- Signal **after** unlock when possible to avoid “wake then immediately re-block on the mutex.”

You cannot always eliminate every spurious or useless wakeup in a Mesa-style system; the `while` loop makes them safe. Reducing them is mainly for performance.

---

## Question 19. What is a simple way to prevent deadlocks? Why?

**Answer**

**Simple approach: lock (resource) ordering.**

For every pair of mutexes (or resources) that a thread may hold together, every thread must acquire them in the **same fixed order**. That breaks cycles in the wait-for graph.

**Why it works:** A cycle in the wait-for graph is necessary and sufficient for deadlock among those waiters. A global order makes a cycle impossible.

Other approaches (more restrictive or expensive): one mega-lock; static/runtime prevention checks; detection and rollback; or the “ostrich” approach (ignore until rare). Nested-monitor deadlocks also require care: do not hold a high-level mutex while calling a lower layer that might block needing that same mutex.

---

## Question 20. Can you explain the relationship among kernel versus user-level threads? Think through a general many-to-many scenario (as described in the Solaris papers), and in the current Linux model. What happens during scheduling, synchronization, and signaling in these cases?

**Answer**

### Layers


|             | Kernel-level threads                 | User-level threads                        |
| ----------- | ------------------------------------ | ----------------------------------------- |
| Who manages | Operating system scheduler           | User thread library                       |
| Visibility  | Kernel sees each kernel-level thread | Kernel may not see each user-level thread |
| Switch cost | Heavier (privileged path)            | Often cheap (user mode)                   |
| Scope       | System-wide                          | Process-local                             |


### Mapping models


| Model        | Mapping                                                          | Tradeoff                                                    |
| ------------ | ---------------------------------------------------------------- | ----------------------------------------------------------- |
| One-to-one   | Each user thread ↔ one kernel thread                             | Simple visibility; more kernel resources                    |
| Many-to-one  | Many user threads → one kernel thread                            | Cheap; one blocking system call can stall the whole process |
| Many-to-many | Many user threads ↔ fewer kernel threads / lightweight processes | Mix of both; needs library–kernel coordination              |


### Solaris-style many-to-many (user threads on lightweight processes)

- **User-level threads** are library-scheduled.
- **Lightweight processes** are kernel-supported execution contexts; each has a kernel thread.
- **Kernel threads** are what the dispatcher runs on processors (also used for interrupts and system work).

**Scheduling:** Library multiplexes user-level threads onto lightweight processes; kernel schedules kernel threads onto processors. If all lightweight processes block in input/output, runnable user-level threads can stall unless the library requests more concurrency (for example, set-concurrency / upcalls).

**Synchronization:** Fast path can stay in the user library; contended locks may sleep in the kernel. Adaptive mutexes spin while the owner still runs on another processor, else sleep. Cross-processor priority issues may need signals so the right central processing unit runs library reschedule code.

**Signaling:** Signal handlers are process-wide; masks are per execution context. User-level and kernel-level masks must be coordinated: updating only the user-level mask is cheap but invisible to the kernel, so delivery may require library redirection or system calls when all user-level threads have the signal masked.

### Current Linux model (Native Portable Operating System Interface Thread Library)

- Primarily **one-to-one**: each `pthread` is a kernel **task** created with `clone` and sharing flags (`CLONE_VM`, `CLONE_FILES`, `CLONE_SIGHAND`, and so on).
- Kernel sees and schedules every thread.
- Synchronization often uses futexes (fast uncontended path in user space).
- Signals: shared handler table; per-thread signal masks. Much of the old many-to-many coordination complexity goes away because the kernel already sees each thread.

---

## Question 21. Can you explain why some of the mechanisms described in the Solaris papers (for configuring the degree of concurrency, for signaling, the use of lightweight processes) are not used or necessary in the current threads model in Linux?

**Answer**

Those Solaris mechanisms existed to bridge a **visibility gap** in many-to-many threading:

- Configure concurrency / grow lightweight process count when user-level threads would otherwise stall.
- Special signals/upcalls so the library learns about blocking and can reschedule.
- Lightweight processes as an intermediate multiplexing layer between many user threads and kernel threads.

**Modern Linux (Native Portable Operating System Interface Thread Library) is one-to-one:**

- Every user thread is a schedulable kernel task — the kernel already knows who is runnable or blocked.
- No need for a user-level scheduler to multiplex many threads onto fewer kernel entities for correctness of blocking input/output.
- No need for “please give me another lightweight process” when one thread blocks.
- Signal delivery targets kernel-visible threads with per-thread masks; the complex user-versus-kernel mask dance of many-to-many is greatly simplified.
- Cheap user-level synchronization uses futexes rather than a full user-level thread package for ordinary scheduling.

Lightweight-process-style multiplexing still appears in some research or specialty runtimes, but it is not required for the standard Linux Portable Operating System Interface threads model.

---

## Question 22. What is an interrupt? What is a signal? What happens during interrupt or signal handling? How does the operating system know what to execute in response to an interrupt or a signal? Can each process configure its own signal handler? Can each thread have its own signal handler?

**Answer**


|          | Interrupt                                              | Signal                                                                        |
| -------- | ------------------------------------------------------ | ----------------------------------------------------------------------------- |
| Source   | Hardware (devices, timers, inter-processor interrupts) | Software / exceptions (`kill`, faults like bad memory access, divide by zero) |
| Timing   | Asynchronous                                           | Asynchronous or synchronous (tied to an instruction)                          |
| Delivery | Interrupt vector → interrupt handler                   | Signal number → default action or installed handler                           |


**Interrupt handling (high level)**

1. Device raises interrupt; processor consults the vector / interrupt controller routing.
2. Current context is interrupted; handler (or interrupt thread) runs at elevated priority.
3. Handler does minimal work (acknowledge device; possibly wake a bottom-half / thread).
4. Interrupted work resumes (unless a higher-priority thread is dispatched).

**Signal handling (high level)**

1. Signal is generated and marked pending for a process or thread.
2. When the target context is willing (mask allows it), the kernel arranges to run the handler or apply the default (terminate, ignore, core dump, stop, continue).
3. After the handler returns (if catchable), normal execution continues.

**How the operating system knows what to run**

- Interrupts: hardware vector table / registered kernel handlers for that interrupt line.
- Signals: per-process disposition table (default or `sigaction`-installed handler) plus per-thread masks.

**Handlers per process / per thread**

- **Signal handlers** are typically configured **per process** (shared handler table among threads of the process — for example, `CLONE_SIGHAND` on Linux).
- **Signal masks** are **per thread** (each thread can block different signals).
- So: processes (and thus all their threads collectively) set the handler; individual threads control which signals they will accept. Threads do not each get a completely independent handler table in the usual Portable Operating System Interface model.

---

## Question 23. What is the potential issue if an interrupt or signal handler needs to lock a mutex? What is the workaround described in the Solaris papers?

**Answer**

**Issue:** Deadlock / reentry hazard.

If a thread holds a mutex and an interrupt or signal handler runs on that same context (or must take the same lock) and tries to lock the same mutex again, it can block forever — the lock holder cannot run to unlock.

Also, classic kernels raised interrupt priority around many mutexes so interrupt handlers would never see a locked synchronization object; that is expensive when mutexes are common.

**Solaris / Sun operating system workaround (interrupts as threads)**

- Treat most interrupts as **high-priority kernel threads** that use normal synchronization primitives.
- If the interrupt thread finds a mutex busy, it **blocks** (passivates into a full thread) and returns to the pinned interrupted thread so the critical section can finish and unlock.
- Interrupt threads are **preallocated** so the common path is cheap; full thread separation cost is paid mainly when contention forces a block.
- Result: no need to raise interrupt priority on every mutex enter/exit; optimize the common case.

For **signals** in user code: keep handlers tiny; avoid taking ordinary application mutexes; or mask signals in unsafe windows. Mask updates are common, actual signal delivery is rarer — prefer updating user-level masks without system calls when possible (optimize the common case).

---

## Question 24. Contrast the pros and cons of a multithreaded and multiprocess implementation of a web server, as described in the Flash paper.

**Answer**

Both models typically assign **one request per worker**, but differ in process versus thread.


|                          | Multiprocess                                                | Multithreaded                                                                                       |
| ------------------------ | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Isolation                | Strong (crash of one process is contained)                  | Weak (bug can corrupt shared address space)                                                         |
| Shared caches / stats    | Hard — need inter-process communication or replicate caches | Easy — one address space (needs locks)                                                              |
| Memory cost              | High (full process per concurrent request)                  | Medium (stack + thread control block per request)                                                   |
| Context switch           | More expensive                                              | Cheaper                                                                                             |
| Programming              | Simple (little shared-state synchronization)                | Must synchronize correctly                                                                          |
| Blocking input/output    | Natural overlap via operating system                        | Needs **kernel** threads; pure user-level threads fail if one blocks and siblings are not scheduled |
| Long-lived / slow client | Holds an entire process                                     | Holds an entire thread                                                                              |


Flash rebuilt both from the same codebase (`Flash-multiproccess` and `Flash-multithreaded`) to compare architecture fairly. On FreeBSD 2.2.6, Flash-multithreaded results could not even be reported because only user-level threads were available.

---

## Question 25. What are the benefits of the event-based model described in the Flash paper over multithreaded and multiprocess? What are the limitations? Would you convert the asymmetric multi-process event-driven model into an asymmetric multi-threaded event-driven model? How do you think an asymmetric multi-threaded event-driven version of Flash would compare to the asymmetric multi-process event-driven version of Flash?

**Answer**

### Single-process event-driven (and the event core of Flash)

**Benefits versus multiprocess / multithreaded**

- Tiny footprint (one process, small per-connection state: file descriptor + state machine).
- No per-request thread/process; no thread synchronization on the main path.
- Excellent on **cached** workloads (lowest overhead).
- Long-lived connections are cheap (do not pin a whole worker).

**Limitations**

- Any **blocking** call stalls the **entire** server.
- On many Unix systems, non-blocking input/output works for sockets/pipes but **disk** `read` / `open` / `stat` may still block.
- Only one outstanding disk operation → poor multi-disk overlap.
- Multi-processor scaling needs multiple event-driven processes.

### Asymmetric multi-process event-driven (Flash)

Main event loop like single-process event-driven; **helper processes** perform blocking disk work and notify via pipes so `select` still drives the main loop. Preserves event-driven efficiency on cache hits; overlaps disk like multiprocess/multithreaded on misses, without a worker per connection.

### Convert to asymmetric multi-threaded event-driven?

Yes, in principle: helpers as **threads** instead of processes (asymmetric multi-threaded event-driven).


|             | Helpers as processes (Flash choice)                         | Helpers as threads                                         |
| ----------- | ----------------------------------------------------------- | ---------------------------------------------------------- |
| Portability | Works without kernel threads (reason Flash chose processes) | Needs kernel threads                                       |
| Sharing     | Map file; helper touches pages; return completion only      | Even easier sharing of caches/state                        |
| Isolation   | Helper crash more contained                                 | Helper bug can corrupt main process                        |
| Overhead    | Inter-process communication and separate address spaces     | Usually cheaper handoff; shared caches without replication |


**Expected comparison:** On a system with good kernel threads, an asymmetric multi-threaded event-driven Flash would likely match or beat asymmetric multi-process event-driven on helper handoff cost and memory, while behaving similarly architecturally (event main loop + helpers for disk). Flash avoided that for **portability** on platforms lacking kernel threads.

---

## Question 26. There are several sets of experimental results from the Flash paper discussed in the lesson. Do you understand the purpose of each set of experiments (what was the question they wanted to answer)? Do you understand why the experiment was structured in a particular way (why they chose the variables to be varied, the workload parameters, the measured metric)?

**Answer**

Flash compared Flash (asymmetric multi-process event-driven), Flash–single-process event-driven, Flash–multithreaded, Flash–multiprocess, Zeus, and Apache on Solaris and FreeBSD, often from **one codebase** so architecture—not coding quality—was isolated.


| Experiment set                                                                   | Question they wanted to answer                                                       | Why structured that way                                                                                                                                                                                               |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Synthetic single-file, fully cached** (vary file size)                         | What is peak capacity when architecture differences for disk do not matter?          | Same file repeatedly → everything hits memory; isolate per-request overhead. File size varies amortization of fixed costs. Metrics: bandwidth and connection rate (bandwidth rises with size; connection rate falls). |
| **Real traces** (Computer Science log, Owlnet, and so on)                        | How do architectures behave under realistic locality and size mix?                   | Trace replay captures real access patterns. Different traces stress disk versus cache differently (Computer Science more disk-heavy; Owlnet better locality).                                                         |
| **Dataset-size sweep** (truncate / grow working set versus random-access memory) | Where is the transition from cache-bound to disk-bound, and who wins in each regime? | Varies working set relative to memory so you can see single-process event-driven collapse and asymmetric multi-process event-driven hold up. Bandwidth preferred because truncation changes size mix.                 |
| **Optimization breakdown** (disable caches)                                      | How much do Flash’s caches matter versus concurrency architecture?                   | Shows pathname-translation cache as largest win; explains Apache gap even versus Flash–multiprocess.                                                                                                                  |
| **Many concurrent clients** (persistent connections)                             | What happens with wide-area-network-like concurrency?                                | Inflates concurrent connections on a local testbed; shows multiprocess/multithreaded decline (worker per connection) versus event-driven flatten (cheap per-client state).                                            |


**Headline lessons:** architecture matters little when fully cached; optimizations matter a lot; on disk-bound loads single-process event-driven collapses while asymmetric multi-process event-driven matches or beats multiprocess/multithreaded; Flash aims to be strong in **both** regimes.

---

## Question 27. If you ran your server from the class project for two different traces — (i) many requests for a single file, and (ii) many random requests across a very large pool of very large files — what do you think would happen as you add more threads to your server? Can you sketch a hypothetical graph?

**Answer**

### Trace (i) — many requests for a single file

Hot file stays in cache / memory. Extra threads mostly add switching and lock contention without much useful overlap.

- Throughput rises slightly at first (some overlap of network wait), then **flattens or drops**.
- Best thread count is small.

### Trace (ii) — many random requests across a very large pool of very large files

Working set far exceeds memory → frequent disk waits. Extra threads hide disk latency until you saturate disks, memory, or locks.

- Throughput rises more steeply as threads increase.
- Then flattens when disk or other resources saturate; may fall if too many threads thrash.

### Hypothetical graph

```text
Throughput
   ^
   |                         ************  Trace (ii) large random files
   |                    *****
   |                ****
   |             ***
   |          ***
   |       ***
   |    ***          ******** Trace (i) single hot file
   |  **        *****
   | *     *****
   |* *****
   +---------------------------------------> Number of threads
        small                         large
```


| Trace                  | Shape as threads increase    | Why                                           |
| ---------------------- | ---------------------------- | --------------------------------------------- |
| (i) Single hot file    | Quick plateau / mild decline | Cache hits; threads add overhead              |
| (ii) Huge random files | Longer rise, later plateau   | Disk latency hiding until resource saturation |


