# P3L1 — CPU Scheduling

## Overview

The **CPU scheduler** decides *which* ready thread/process runs next, and *when*. Scheduling is the heart of multiprogramming: while one task waits on I/O, another uses the CPU so the machine stays busy.

| Source | What it adds |
| ------ | ------------ |
| Lecture (GT / Udacity) | Runqueues, timeslices, Linux O(1) & CFS, SMP affinity, SMT/CMT |
| Silberschatz, Galvin, Gagne — *Operating System Concepts*, Ch. 5 | Criteria, classical algorithms, MLFQ, dispatcher, multiprocessor scheduling |
| Fedorova et al. — *Chip Multithreading Systems Need a New OS Scheduler* | CPI-aware co-scheduling; why naïve SMT/CMT schedulers waste ~½ of throughput |

```mermaid
flowchart LR
  subgraph Ready["Ready queue(s)"]
    T1[Thread A]
    T2[Thread B]
    T3[Thread C]
  end
  SCH["CPU Scheduler<br/>(policy + runqueue DS)"]
  DISP["Dispatcher<br/>(context switch)"]
  CPU[(CPU / core)]

  Ready --> SCH
  SCH -->|"select next"| DISP
  DISP -->|"run"| CPU
  CPU -->|"block / preempt / exit"| Ready
```

> **Restaurant analogy (lecture):** FIFO maximizes *number* of simple orders finished. Complex-orders-first keeps workbenches busy. Same tension: throughput vs utilization vs fairness.

---

## 1. Basic Concepts (Silberschatz §5.1)

### 1.1 CPU–I/O Burst Cycle

Almost every process alternates between:

1. **CPU burst** — compute
2. **I/O burst** — wait for disk, network, sync, etc.

```mermaid
stateDiagram-v2
  [*] --> CPU_Burst
  CPU_Burst --> I_O_Burst: I/O request
  I_O_Burst --> CPU_Burst: I/O complete
  CPU_Burst --> [*]: terminate
```

Empirical CPU-burst histograms are heavily skewed toward **short** bursts (interactive / I/O-bound work), with a long tail of CPU-bound jobs. That skew is why favoring short bursts (SJF / MLFQ) often helps response time.

```text
Frequency of CPU bursts (sketch from textbook histogram)

  High │ ████
       │ ████
       │ ████ ██
       │ ████ ██ ██
       │ ████ ██ ██ ██ ██
  Low  │ ████ ██ ██ ██ ██ ██ ██ … (long bursts rare)
       └──────────────────────────────────────────► Burst length
         short                              long
```

### 1.2 When Does the Scheduler Run?

Scheduling decisions may occur when a process:

| # | Transition | Preemptive? |
| - | ---------- | ----------- |
| 1 | Running → Waiting (I/O, `wait`) | Non-preemptive (must pick someone else) |
| 2 | Running → Ready (timer / higher-priority interrupt) | Preemptive |
| 3 | Waiting → Ready (I/O done) | Preemptive (optional) |
| 4 | Terminates | Non-preemptive (must pick someone else) |

- **Non-preemptive / cooperative:** only (1) and (4).
- **Preemptive:** also (2) and (3). Needs a timer interrupt.

Lecture adds common practical triggers:

1. New task created (may be higher priority)
2. Timeslice expired
3. CPU becomes idle

### 1.3 Dispatcher

The **dispatcher** hands the CPU to the process the scheduler chose:

1. Context switch
2. Switch to user mode
3. Jump to the saved PC / restart point

**Dispatch latency** = time to stop one process and start another. Ideal: timeslice ≫ context-switch cost.

```mermaid
sequenceDiagram
  participant T as Running thread
  participant S as Scheduler
  participant D as Dispatcher
  participant C as CPU
  T->>S: timeslice / block / yield
  S->>S: pick next from runqueue
  S->>D: selected thread
  D->>C: restore regs, user mode, jump
  C->>T: (or next thread) resumes
```

### 1.4 What Is Scheduled?

In modern OSes the schedulable entity is usually a **kernel thread** (KLT). User-level threads (ULTs) are invisible to the kernel unless mapped 1:1 (or via LWPs). Scheduler policy + **runqueue data structure** together answer: *which task next?*

---

## 2. Scheduling Criteria (Silberschatz §5.2)

| Criterion | Goal | Notes |
| --------- | ---- | ----- |
| **CPU utilization** | Maximize | Light load ~40%; heavy ~90% |
| **Throughput** | Maximize | Completions per unit time |
| **Turnaround time** | Minimize | Submission → completion |
| **Waiting time** | Minimize | Time spent in ready queue |
| **Response time** | Minimize | Submission → first response (interactive) |

Often optimize the **average**; sometimes minimize **variance** (predictability) or the **maximum** (real-time / fairness).

```mermaid
flowchart TB
  subgraph Maximize
    U[CPU utilization]
    TH[Throughput]
  end
  subgraph Minimize
    TA[Turnaround]
    W[Waiting]
    R[Response]
  end
```

---

## 3. Run-to-Completion Scheduling (Lecture)

Assumptions for classical offline examples:

1. Batch of jobs known up front
2. Exact runtimes known
3. No preemption
4. Single CPU

Metrics: throughput, avg completion (turnaround), avg wait, CPU utilization.

### 3.1 First-Come, First-Served (FCFS / FIFO)

**Policy:** serve in arrival order. **DS:** simple FIFO queue — only need the head.

**Example (lecture):** t1=1s, t2=10s, t3=1s

```text
Gantt (FCFS, arrive t1→t2→t3)
| t1 |        t2         | t1 |
0    1                 11   12

Throughput      = 3/12 = 0.25 tasks/s
Avg completion  = (1 + 11 + 12)/3 = 8 s
Avg wait        = (0 + 1 + 11)/3 ≈ 4 s
```

**Textbook convoy effect** (Silberschatz): a long CPU hog arrives first; short I/O-bound jobs pile up → I/O devices idle, then everyone stampedes to I/O and CPU goes idle. Order matters a lot.

**Textbook FCFS example:**

| Process | Burst |
| ------- | ----- |
| P1 | 24 |
| P2 | 3 |
| P3 | 3 |

```text
Order P1,P2,P3:  |====P1====|P2|P3|   avg wait = (0+24+27)/3 = 17
Order P2,P3,P1:  |P2|P3|====P1====|   avg wait = (6+0+3)/3  = 3
```

### 3.2 Shortest-Job-First (SJF)

**Policy:** run shortest next CPU burst first. **Optimal** for average waiting time among non-preemptive algorithms (given known bursts).

**DS:** ordered queue or tree by remaining/predicted time; pick leftmost / minimum. Selection O(1) or O(log n); insert more expensive.

**Textbook example:**

| Process | Burst |
| ------- | ----- |
| P1 | 6 |
| P2 | 8 |
| P3 | 7 |
| P4 | 3 |

```text
SJF: |P4|  P1  |  P3  |   P2   |
     0  3      9     16       24
Avg wait = (3+16+9+0)/4 = 7  (vs FCFS ~10.25)
```

```mermaid
flowchart TB
  subgraph Tree["Runqueue as ordered tree"]
    N8["8"]
    N6["6"]
    N10["10"]
    N3["3 ★ shortest"]
    N7["7"]
    N8 --> N6
    N8 --> N10
    N6 --> N3
    N6 --> N7
  end
  Pick["Always pick leftmost / min"]
  Tree --> Pick
```

---

## 4. Predicting Burst Length (Silberschatz)

We rarely know the next burst. Use **exponential averaging**:

$$
\tau_{n+1} = \alpha \, t_n + (1-\alpha)\, \tau_n
$$

| Symbol | Meaning |
| ------ | ------- |
| $t_n$ | Actual length of $n$th CPU burst |
| $\tau_n$ | Predicted value for $n$th burst |
| $\alpha$ | Weight on recent history, $0 \le \alpha \le 1$ |

| $\alpha$ | Behavior |
| ---------- | -------- |
| 0 | Ignore measurements; fixed prediction |
| 1 | Only last burst matters |
| ~0.5 | Common balance of history vs recent |

Lecture heuristics match this idea:

1. How long did the task run last time?
2. Windowed average over last *n* runs?

---

## 5. Preemptive SJF — Shortest Remaining Time First (SRTF)

Add arrivals over time. Preempt if a new job’s remaining time is shorter than the current job’s remaining time.

| Process | Arrival | Burst |
| ------- | ------- | ----- |
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 9 |
| P4 | 3 | 5 |

```text
SRTF Gantt (sketch):
|P1|  P2  |  P4  | P1 |     P3     |
0  1      5     10   17           26

Avg wait ≈ 6.5  (better than non-preemptive SJF ≈ 7.75, FCFS ≈ 8.75)
```

---

## 6. Priority Scheduling

- Each task has a priority; run highest next (preemptive or not).
- **SJF is priority scheduling** where priority ∝ 1/(predicted burst).
- Silberschatz convention: **smaller integer = higher priority** (0 = highest).

**Multi-level runqueues (lecture):** one queue per priority band → O(1) pick of highest nonempty band.

### Starvation & Aging

Low-priority tasks may never run (**indefinite blocking / starvation**).

**Aging:** boost priority as a function of time spent waiting:

$$
\text{effective priority} = f(\text{base priority},\; \text{time in runqueue})
$$

Eventually every task runs.

### Priority Inversion

Classic pattern (lecture):

```text
Priorities: T1 (high) > T2 (med) > T3 (low)
Arrival:    T3 → T2 → T1

T3 holds lock L
T1 needs L → blocks
T2 (no lock) runs and starves T3 → T1 waits forever-ish

Effective order becomes T2, then T3, then T1 — inverted!
```

```mermaid
sequenceDiagram
  participant T3 as T3 (low)
  participant T2 as T2 (med)
  participant T1 as T1 (high)
  T3->>T3: acquire lock L
  T2->>T2: runs (CPU-bound)
  T1->>T3: needs L → blocks
  Note over T2: T2 preempts T3 (no lock)
  Note over T1,T3: inversion: high waits on low,<br/>medium runs
```

**Solution — priority inheritance:** temporarily boost the lock holder (T3) to the priority of the waiter (T1). When L is released, restore T3’s priority. Common in many OSes / real-time kernels.

---

## 7. Round Robin (RR) & Time Sharing

Each ready task gets a **time quantum / timeslice**. On expiry → preempt → end of ready queue (circular).

| Property | Behavior |
| -------- | -------- |
| Large *q* | ≈ FCFS |
| Small *q* | Fair sharing, but context-switch overhead dominates if *q* ≈ switch cost |
| Typical *q* (textbook) | 10–100 ms; switch ~10 µs |

**Rule of thumb:** ~80% of CPU bursts should finish within one quantum.

```text
RR, q=4; bursts P1=24, P2=3, P3=3

|P1|P2|P3|P1|P1|P1|P1|P1|
0  4  7 10 14 18 22 26 30
```

### Benefits of Time Slicing (Lecture)

1. Short tasks finish sooner
2. Better interactive response
3. I/O ops issued sooner → devices stay busy

### Costs

1. Interrupt + schedule + context switch overhead
2. Need **timeslice ≫ context_switch_time**

RR + priorities = multilevel / preemptive priority with per-band RR.

---

## 8. Choosing Timeslice Length (Lecture Worked Examples)

### CPU-bound (prefer longer slices)

Two ~10 s compute tasks; context switch = 0.1 s.

| Timeslice | Throughput | Avg wait | Avg completion |
| --------- | ---------- | -------- | -------------- |
| 1 s | $2/(10+10+19\times0.1)=0.091$ /s | 0.55 s | 21.35 s |
| 5 s | $2/(10+10+3\times0.1)=0.098$ /s | 2.55 s | 17.75 s |
| ∞ (FCFS-like) | $2/(10+10+0.1)\approx0.1$ /s | ~5 s | ~15 s |

```mermaid
xychart-beta
  title "CPU-bound: longer timeslice → better completion"
  x-axis ["1s", "5s", "inf"]
  y-axis "Avg completion (s)" 0 --> 25
  bar [21.35, 17.75, 15.05]
```

**Takeaway:** CPU-bound users care about finishing sooner → **longer** timeslices cut switch overhead.

### I/O-bound (prefer shorter slices)

Shorter slices let interactive / I/O tasks issue device ops sooner → keep **CPU and I/O** overlapping.

```mermaid
flowchart LR
  subgraph Short["Short timeslice"]
    A1[CPU task A] --> IO1[I/O starts early]
    B1[CPU task B] --> IO1
  end
  subgraph Long["Long timeslice"]
    A2[CPU hog A] --> Late[I/O starts late]
    B2[Task B waits]
  end
```

### Summary

| Workload | Prefer | Why |
| -------- | ------ | --- |
| CPU-bound | Longer timeslice | Fewer switches; higher throughput / lower completion time |
| I/O-bound | Shorter timeslice | Responsiveness; device utilization |

---

## 9. Multilevel Queue & Multilevel Feedback Queue (Silberschatz + Lecture)

### 9.1 Multilevel Queue (fixed classes)

Partition ready tasks into classes that **do not migrate**, e.g.:

| Queue | Typical class | Algorithm |
| ----- | ------------- | --------- |
| Foreground | Interactive | RR |
| Background | Batch | FCFS |

Between queues: strict priority (risk starvation) or time-slice sharing (e.g. 80% FG / 20% BG).

```mermaid
flowchart TB
  FG["Foreground queue — RR"]
  BG["Background queue — FCFS"]
  CPU[(CPU)]
  FG -->|"higher priority / 80%"| CPU
  BG -->|"lower / 20%"| CPU
```

### 9.2 Multilevel Feedback Queue (MLFQ) — Corbató

Processes **move** between queues based on behavior. Fernando Corbató (Turing Award) pioneered this style.

Classic 3-level example (book + lecture):

| Queue | Timeslice | Typical occupant |
| ----- | --------- | ---------------- |
| Q0 | 8 ms | New / interactive / I/O-heavy |
| Q1 | 16 ms | Mixed |
| Q2 | ∞ / FCFS | CPU-bound |

**Rules:**

1. New tasks enter **top** (shortest slice)
2. Yield / block before slice ends → stay (or move up) — looks interactive
3. Exhaust full slice → demote to next level
4. Become I/O-heavy again → promote

```mermaid
flowchart TB
  Q0["Q0 — 8 ms RR<br/>highest priority"]
  Q1["Q1 — 16 ms RR"]
  Q2["Q2 — FCFS / long slice<br/>lowest priority"]
  New([new task]) --> Q0
  Q0 -->|"used full 8 ms"| Q1
  Q1 -->|"used full 16 ms"| Q2
  Q2 -->|"I/O-ish / aging"| Q1
  Q1 -->|"I/O-ish / aging"| Q0
```

**Parameters that define an MLFQ** (Silberschatz):

1. Number of queues  
2. Per-queue algorithm  
3. When to upgrade  
4. When to demote  
5. Which queue a job enters initially  

History heuristics distinguish I/O vs CPU bound → different effective timeslices without manual classification.

---

## 10. Linux Schedulers (Lecture)

### 10.1 O(1) Scheduler (older 2.6)

Select / enqueue in **constant time** regardless of task count.

| Priority range | Role |
| -------------- | ---- |
| 0–99 | Real-time |
| 100–139 | Time-sharing |
| Default 120 | `nice` from −20 … +19 maps into this |

- Higher priority → larger timeslice  
- Lower priority → smaller timeslice  

**Interactivity feedback via sleep time:**

- Long sleep → interactive → priority boost (e.g. +5)
- Little sleep → compute-heavy → less boost / demote

**Runqueue:** two priority arrays

```mermaid
flowchart LR
  Active["Active array<br/>tasks with remaining slice"]
  Inactive["Expired / inactive array"]
  Active -->|"all slices exhausted"| Swap["Swap pointers O(1)"]
  Swap --> Inactive
  Inactive --> Active
```

Tasks stay in **active** until timeslice expires, then move to inactive. When active empty → **pointer swap**.

**Problems:** interactive fairness awkward; fairness only over coarse epochs. Replaced by **CFS**.

### 10.2 Completely Fair Scheduler (CFS)

Uses a **red-black tree** ordered by **virtual runtime (`vruntime`)**.

| Operation | Cost |
| --------- | ---- |
| Pick next (leftmost) | O(1) amortized / O(log n) tree ops |
| Add / rebalance | O(log n) |

```mermaid
flowchart TB
  subgraph RB["RB-tree ordered by vruntime"]
    R["v=30"]
    L["v=10 ★ leftmost = next"]
    M["v=20"]
    RR["v=50"]
    R --> L
    R --> RR
    L --> M
  end
```

**Behavior:**

1. Always pick leftmost (smallest `vruntime`)
2. Running task accumulates `vruntime`
3. Periodically compare to leftmost; preempt if fair share exceeded
4. `vruntime` advances **faster** for low-priority (nice) tasks → they appear “further ahead” and run less
5. Advances **slower** for high-priority tasks → they stay left and run more

---

## 11. Multiprocessor & Multicore Scheduling (Silberschatz §5.5 + Lecture)

### Architectures

```mermaid
flowchart TB
  subgraph SMP["Shared-memory multiprocessor"]
    C1[Core 0<br/>L1/L2]
    C2[Core 1<br/>L1/L2]
    DRAM[(Shared DRAM)]
    C1 --- DRAM
    C2 --- DRAM
  end
```

```mermaid
flowchart TB
  subgraph Chip["Multicore chip"]
    A[Core 0 private cache]
    B[Core 1 private cache]
    LLC[Shared last-level cache]
    A --- LLC
    B --- LLC
  end
  MEM[(Memory)]
  LLC --- MEM
```

### Cache Affinity

A thread’s working set lives in cache. Migrating to another CPU → **cold cache** → slowdown.

| Affinity | Meaning (Silberschatz) |
| -------- | ---------------------- |
| Soft | Prefer same CPU; may migrate for load balance |
| Hard | Must run only on specified CPU set |

**Hierarchical design (lecture):**

- Per-CPU runqueue + local scheduler (keeps cache hot)
- Periodic / event-driven **load balance** by queue length

### NUMA-Aware Scheduling

On NUMA, memory attached to a node is faster for local CPUs (e.g. Intel QPI/UPI links).

```mermaid
flowchart LR
  subgraph Node0
    CPU0[CPUs]
    M0[(Memory)]
  end
  subgraph Node1
    CPU1[CPUs]
    M1[(Memory)]
  end
  CPU0 -.->|"slow remote"| M1
  CPU1 -.->|"slow remote"| M0
  CPU0 --- M0
  CPU1 --- M1
```

Keep a task on CPUs **near the memory node** holding its state.

### Asymmetric vs Symmetric Multiprocessing

| Model | Idea |
| ----- | ---- |
| Asymmetric | One master CPU runs OS scheduler / data structures |
| Symmetric (SMP) | Each CPU self-schedules; common or per-CPU ready queues |

---

## 12. Hyperthreading / SMT / CMT (Lecture + Fedorova Paper)

### Why Hardware Multithreading?

Modern server workloads (web, OLTP) have frequent branches and poor locality → pipeline utilization can drop to **~19%**. Chip Multiprocessing (CMP) + hardware Multithreading (MT) → **Chip Multithreading (CMT)**: many hardware contexts on chip.

When one thread stalls on memory, another issues instructions on the same core.

### Toy Pipeline Model (Lecture)

Assumptions:

1. At most 1 instruction issued per cycle per functional unit set
2. Memory access ≈ 4 cycles
3. Hardware context switch ≈ instantaneous

| Co-schedule | Effect |
| ----------- | ------ |
| Two compute-bound | Pipeline contention — both want ALU every cycle |
| Two memory-bound | Latency hidden, but may under-use ALU / thrash cache |
| **Mixed compute + memory** | Best: fill stalls; utilize ALU and memory |

```text
CPU-bound co-schedule (contention):     Memory-bound (latency hide):
Cycle:  1  2  3  4  5                    Cycle:  1  2  3  4  5  6  7
T1:     A  A  A  A  A                    T1:     L  -  -  -  L  -  -
T2:     .  .  .  .  .  (starved)         T2:     .  L  -  -  -  L  -
                                         → slots filled while loads drain
```

### Fedorova et al. — Key Results

Paper: *Chip Multithreading Systems Need a New Operating System Scheduler* (Fedorova, Small, Nussbaum, Seltzer).

**Problem:** Existing SMT “try all co-schedules and measure” methods (e.g. symbiotic scheduling) **do not scale** to dozens of hardware contexts (combinatorial explosion).

**Insight:** Use **single-threaded CPI** (cycles per instruction) as a proxy for pipeline demand:

| CPI | Resource need | Intuition |
| --- | ------------- | --------- |
| Low (≈1) | High | Rarely stalls; hog pipeline |
| High (6–16) | Low | Often blocked on memory; leaves ALU free |

**Heuristic:** Co-schedule **low-CPI with high-CPI** threads on the same core so pipelines stay busy without mutual ALU war.

**Experiment setup:**

- 4 cores × 4-way SMT = **16** hardware contexts
- 4 threads each of CPI ∈ {1, 6, 11, 16}
- Metric: aggregate IPC (max ideal ≈ 4 per core scale)

| Schedule | Assignment idea | Relative throughput |
| -------- | --------------- | ------------------- |
| (a)/(b) | Mixed CPI per core | **Best** (~2× vs worst) |
| (c) | Some cores all-low / all-high | Medium |
| (d) | Homogeneous CPI per core | **Worst** |

```mermaid
xychart-beta
  title "Fedorova Fig.5 sketch — mixed CPI wins"
  x-axis ["(a) mixed", "(b) mixed", "(c) partial", "(d) homo"]
  y-axis "Relative throughput" 0 --> 2.2
  bar [2.0, 2.0, 1.3, 1.0]
```

```text
Table 1 style (CPI per core contexts):

(a) each core: 1, 6, 11, 16     ← diverse → good
(d) cores:   all-1 | all-6 | all-11 | all-16  ← bad imbalance
```

**Caveats from paper + lecture:**

1. CPI is a **heuristic** — ignores cache contention, FP unit conflicts, etc.
2. On real apps, CPIs often **cluster** → less discriminative than synthetic 1 vs 16
3. Measuring CPI on an already-contended core biases the estimate
4. LLC miss / working-set metrics may complement or beat CPI alone
5. Still: schedulers must consider **resource contention**, not only runqueue length

**Hardware counters** (lecture): L1/L2 misses, IPC/CPI, energy — via `oprofile`, `perf`, etc. Feed models with per-architecture thresholds.

### Memory-Bound Working Set Trap

Even when CPI says “memory-bound threads should overlap,” four threads sharing L1 can thrash. Fedorova Fig. 4: as working set grows, MT core falls behind true multiprocessor performance despite similar CPI — **cache contention**.

---

## 13. Thread Scheduling Scopes (Silberschatz §5.4)

| Scope | Where competition happens |
| ----- | ------------------------- |
| **PCS** (process-contention) | ULTs within one process (many-to-one / many-to-many libraries) |
| **SCS** (system-contention) | Kernel threads system-wide (one-to-one models: Linux, modern Windows) |

POSIX: `PTHREAD_SCOPE_PROCESS` vs `PTHREAD_SCOPE_SYSTEM`.

---

## 14. Algorithm Evaluation (Silberschatz §5.8)

| Method | Pros | Cons |
| ------ | ---- | ---- |
| Deterministic modeling | Exact for a given trace | Only that workload |
| Queueing theory | Analytic averages | Strong assumptions |
| Simulation | Flexible, realistic traces | Costly to build |
| Implementation | Ground truth | Expensive / risky |

Fedorova’s work is a **simulation** study on a CMT extension of Simics — exactly this evaluation style.

---

## 15. Big-Picture Summary

```mermaid
mindmap
  root((CPU Scheduling))
    Criteria
      Utilization
      Throughput
      Wait / Turnaround / Response
    Classical
      FCFS
      SJF / SRTF
      Priority + Aging
      Round Robin
      MLFQ
    Linux
      O1 arrays
      CFS RB-tree vruntime
    Multiprocessor
      Affinity
      Load balance
      NUMA
    SMT / CMT
      Mixed CPI co-schedule
      Hardware counters
      Cache awareness
```

| Layer | Main idea |
| ----- | --------- |
| Policy | FCFS, SJF, Priority, RR, MLFQ, CFS fairness |
| Mechanism | Runqueue DS (FIFO, heap/tree, priority arrays, RB-tree) |
| Timeslice | Long for CPU-bound; short for I/O-bound |
| SMP | Affinity + load balance + NUMA |
| SMT/CMT | Balance **resource types** (CPI / LLC), not just queue lengths |
| Pitfalls | Convoy effect, starvation, priority inversion, cold cache, pipeline contention |

**One-line synthesis:** Good scheduling keeps CPUs busy *and* devices busy *and* shared pipelines/caches uncontended — using history (bursts, sleep, `vruntime`, hardware counters) because the future is never fully known.
