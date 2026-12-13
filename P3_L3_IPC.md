# P3L3 — Inter-Process Communication (IPC)

## Overview

**IPC** = the set of OS-supported mechanisms that let processes **interact**: communicate, coordinate, and synchronize, even though each has its own isolated address space.

| Source | What it adds |
| ------ | ------------ |
| Lecture (GT / Udacity P3L3) | Message vs memory IPC, copy vs map, SysV and POSIX shared-memory APIs, sync for shared memory, design considerations |
| Silberschatz, Galvin, Gagne, *Operating System Concepts*, Ch. 3 (§3.5–3.8) | Producer–consumer, message-passing design choices (direct/indirect, blocking, buffering), pipes, Mach, Windows ALPC |
| Linux man pages (`shmget(2)`, `shm_open(3)`, `mmap(2)`, `msgget(2)`, `sem_overview(7)`) | Exact API signatures and flags |

**Toy shop metaphor (lecture):** workers interact by

1. **sharing a work area**: parts and tools left on a common table → *shared memory*
2. **calling each other**: explicit request and response → *message passing*
3. **synchronizing**: "I'll start my step once you finish yours" → *mutexes, waiting*

```mermaid
flowchart TB
  IPC[IPC mechanisms]
  IPC --> MSG["Message-based<br/>sockets, pipes, message queues"]
  IPC --> MEM["Memory-based<br/>shared memory, memory-mapped files"]
  IPC --> HL["Higher-level semantics<br/>RPC (later lesson)"]
  IPC --> SYN["Synchronization primitives<br/>(P3L4)"]
```

- **Files** also work as IPC (processes read and write the same file). Covered in the file systems lesson.
- **RPC** gives *higher-level semantics*: it prescribes the protocol, the data format, and how data is exchanged, not just a channel.
- **Sync is IPC too.** Sending and receiving messages synchronizes processes, and taking a mutex tells others where you are in execution.
- **This lesson focuses on message passing and shared memory.**

---

## 1. Message-Based IPC

Processes **create** messages, then **send** or **receive** them.

- The **OS creates and maintains the channel** (a buffer or FIFO queue in the kernel).
- The **OS provides an interface to processes: a port.** Processes write (send) to a port and read (recv) from a port.
- The **kernel is required** both to establish the channel **and to perform every IPC operation.**

```mermaid
sequenceDiagram
  participant P1 as P1 (user)
  participant K as Kernel channel
  participant P2 as P2 (user)
  P1->>K: send(req): syscall + copy ①
  K->>P2: recv(req): syscall + copy ②
  P2->>K: send(resp): syscall + copy ③
  K->>P1: recv(resp): syscall + copy ④
```

**One request–response = 4 user/kernel crossings + 4 data copies.**

| ➕ Pros | ➖ Cons |
| ------ | ------ |
| **Simple.** Kernel handles channel management and synchronization | Overhead: every op is a **system call + data copy** |
| Kernel ensures data isn't overwritten or corrupted by concurrent send/recv | |

### 1.1 Forms of Message Passing

| Mechanism | Endpoints | Unit | Notes |
| --------- | --------- | ---- | ----- |
| **Pipes** (POSIX) | Exactly **2** | **Byte stream** (no message boundaries) | Classic use: connect stdout of P1 → stdin of P2 (`ls \| grep x`) |
| **Message queues** | Many | **Messages** (properly formatted) | OS also handles **priorities** and **scheduling of delivery**. APIs: **SysV** and **POSIX** |
| **Sockets** | Many | Messages or stream | Socket = the *port*. `send()`/`recv()` move buffers in and out of a **kernel socket buffer** |

**Sockets in more detail:**

- `socket()` creates a **kernel-level socket buffer** and associates any **kernel processing** needed (e.g., the full **TCP/IP stack** for a TCP socket).
- **Different machines:** the channel runs between the process and a **network device**.
- **Same machine:** the OS is smart enough to **bypass the full protocol stack**. This is hidden from the programmer but visible in performance measurements.

---

## 2. Shared-Memory IPC

Processes **read and write a shared memory region** directly.

- The OS **establishes the channel**: it maps the **same physical pages** into the virtual address spaces of both processes.
- **VA in P1 ≠ VA in P2** (the region can sit at different virtual addresses).
- The backing physical memory does **not** need to be **contiguous**.
- This uses ordinary MMU and page-table support.

```mermaid
flowchart LR
  subgraph P1["P1 virtual address space"]
    V1["VA 0x7f00…"]
  end
  subgraph PM["Physical memory"]
    F1[frame 17]
    F2[frame 42]
  end
  subgraph P2["P2 virtual address space"]
    V2["VA 0x5a00…"]
  end
  V1 --> F1 & F2
  V2 --> F1 & F2
```

| ➕ Pros | ➖ Cons |
| ------ | ------ |
| After setup, the **OS is out of the way**. System calls only in the **setup phase** | **Explicit synchronization** is the programmer's job (same as threads in one address space) |
| **Fewer data copies** (reduced, not eliminated). E.g., P2 can sum two args in place without copying them out | Programmer defines the **protocol**: message format, delimiters, headers |
| | Programmer manages **buffer allocation**: which process uses which part of the region, and when |

> Copies aren't always avoided: data must be **allocated in the shared region** to be visible. Data that lives elsewhere in the address space still has to be copied in or out.

**APIs:** SysV shared memory, POSIX shared memory, **memory-mapped files** (essentially the same as the POSIX API), Android **ashmem** (mentioned for reference only).

---

## 3. Message Passing vs Shared Memory: Copy vs Map

**Quiz: which performs better?** → **It depends.**
Message passing pays for **copies** through the kernel. Shared memory pays for the kernel **setting up mappings** (page tables). Both have overheads.

Either way, the result is that **data moves from one address space to another**:

| | **Copy** (message passing) | **Map** (shared memory) |
| - | -------------------------- | ----------------------- |
| CPU cost | CPU cycles to copy data **to/from the port** on *every* message | CPU cycles to **map** physical memory into address spaces (costly) + copy data into the channel when needed |
| Kernel crossings | Every send/recv | **Setup only** (no user↔kernel switches per transfer) |
| Best for | **Small** messages, one-off exchanges | **Set up once, use many times** → good payoff. Also **large data**, even for one-time use, since copy cost ≫ map cost |

**Real-world example: Windows LPC (Local Procedure Calls).**
- Data **below a threshold** → **copied** through a port-like channel.
- Data **above the threshold** → copied **once** into a page-aligned area, and that area is **mapped** into the target process.

---

## 4. SysV Shared Memory

### 4.1 Concepts

- The OS supports **segments** of shared memory. They are not necessarily backed by contiguous physical pages.
- Shared memory is a **system-wide resource** with **system-wide limits**: number of segments and total size. Linux today allows ~4000 (`SHMMNI` = 4096). Older systems allowed 128, and some allowed as few as 6.

**Lifecycle:**

```mermaid
stateDiagram-v2
  [*] --> Created: create (OS allocates memory,<br/>segment identified by unique key)
  Created --> Attached: attach (map VA → PA)
  Attached --> Detached: detach (invalidate PTEs<br/>for this process only)
  Detached --> Attached: re-attach (any process, any time)
  Detached --> Destroyed: explicit destroy (or reboot)
  Destroyed --> [*]
```

1. **Create.** The OS allocates physical memory (if limits allow) and identifies the segment by a **unique key**.
2. **Share the key.** Other processes learn it via other IPC, a file, a command-line arg, and so on.
3. **Attach.** The OS maps virtual addresses of that process to the segment's physical pages. **Many processes** can attach, and each can map it at a **different VA**.
4. **Read/write.** Changes are **visible to all** attached processes, just like threads sharing memory.
5. **Detach.** Invalidates **this process's** address mappings (PTEs). The segment is **not** destroyed.
6. **Destroy.** Only by **explicit removal** or **reboot**.

> 🔑 A segment is **persistent, like a file**: it outlives the processes that created it. This is very different from `malloc`'d memory, which disappears when the process exits.

### 4.2 SysV API

| Op | Call | Notes |
| -- | ---- | ----- |
| Make key | `key_t ftok(const char *pathname, int proj_id)` | Like a **hash**: **same args → same key**. This is how unrelated processes agree on a key. The key comes from the **application**, not the OS |
| Create / open | `int shmget(key_t key, size_t size, int shmflg)` | Returns `shmid`. Flags: `IPC_CREAT`, `IPC_EXCL`, permissions (e.g. `0666`) |
| Attach | `void *shmat(int shmid, const void *shmaddr, int shmflg)` | `shmaddr = NULL` → **OS picks** a suitable VA. Returns an untyped address: **cast** it to your struct. `SHM_RDONLY` for read-only. Error → `(void *)-1` |
| Detach | `int shmdt(const void *shmaddr)` | Mappings for this process become invalid |
| Control / destroy | `int shmctl(int shmid, int cmd, struct shmid_ds *buf)` | `cmd = IPC_RMID` → **remove** segment. Also `IPC_STAT`, `IPC_SET` |

```c
#include <sys/ipc.h>
#include <sys/shm.h>

key_t key  = ftok("/tmp/myapp", 120);                 // same path + id → same key
int   shmid = shmget(key, 1024, IPC_CREAT | 0666);    // create or open 1 KB segment
char *buf  = (char *) shmat(shmid, NULL, 0);          // OS chooses the VA
/* ... read/write buf ... */
shmdt(buf);                                           // detach
shmctl(shmid, IPC_RMID, NULL);                        // destroy (one process does this)
```

> Linux detail: `IPC_RMID` **marks** the segment for destruction. It is actually freed once the **last process detaches**.

---

## 5. POSIX Shared Memory

- Supported on Linux since kernel **2.4**. It is the *standard*, but historically **less widely supported** than SysV.
- **Biggest difference: no segments, uses files** instead.
  - These files live in **tmpfs**, which looks and feels like a file system but is really just **state in volatile physical memory**. On Linux it is mounted at `/dev/shm`.
  - The OS reuses the **file data structures** to represent the shared pages.
- **No awkward key generation.** Regions are referenced by a **name** and a **file descriptor**.

| Op | Call | Notes |
| -- | ---- | ----- |
| Create / open | `int shm_open(const char *name, int oflag, mode_t mode)` | `name` like `"/myshm"`. `oflag`: `O_CREAT \| O_RDWR`, … Returns an **fd** |
| Set size | `int ftruncate(int fd, off_t length)` | **Required after creation**: a new object has size 0 |
| Attach | `void *mmap(NULL, len, PROT_READ\|PROT_WRITE, MAP_SHARED, fd, 0)` | Same call used to map regular files. Must be `MAP_SHARED` |
| Detach | `int munmap(void *addr, size_t len)` | |
| Close fd | `close(fd)` | Lecture calls it "shm close". There is no `shm_close()`: it's plain `close()`. Removes the fd only, **not** the memory. Safe to call right after `mmap` |
| Destroy | `int shm_unlink(const char *name)` | **Required** to free the region and kernel data structures (freed once all mappings are gone) |

```c
#include <sys/mman.h>
#include <fcntl.h>
#include <unistd.h>

int fd = shm_open("/myshm", O_CREAT | O_RDWR, 0666);
ftruncate(fd, 4096);
void *p = mmap(NULL, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
close(fd);                     // mapping stays valid
/* ... use p ... */
munmap(p, 4096);
shm_unlink("/myshm");          // actually destroy
// older glibc: link with -lrt
```

### 5.1 SysV vs POSIX at a Glance

| | SysV | POSIX |
| - | ---- | ----- |
| Abstraction | Segment | File in tmpfs |
| Identifier | `key_t` from `ftok` → `shmid` | Name `"/x"` → fd |
| Create | `shmget` | `shm_open` + `ftruncate` |
| Attach / detach | `shmat` / `shmdt` | `mmap` / `munmap` |
| Destroy | `shmctl(IPC_RMID)` | `shm_unlink` |
| Inspect | `ipcs -m` | `ls /dev/shm` |

---

## 6. Shared Memory and Synchronization

Concurrent access to a shared region → **race conditions**, exactly like threads in one address space. Synchronize with mutexes and condition variables, but **across processes**.

**Two options:**

1. Mechanisms from the **threading library** (pthreads)
2. **OS-supported IPC** synchronization (message queues, semaphores)

**Either way, you must coordinate:**

- the **number of concurrent accesses** → mutual exclusion (*mutex*)
- **when data is available and ready** for the peer → notification or signaling (*condition variable*)

### 6.1 Pthreads Sync for IPC

- Set the attribute **`PTHREAD_PROCESS_SHARED`** on `pthread_mutexattr_t` / `pthread_condattr_t`.
- 🔑 **The sync variables themselves must live in the shared memory region.** In a multithreaded program a mutex must be global to be shared, and the same reasoning applies across processes.
- After init, use them **exactly like normal** mutexes and condition variables.

Lecture slide:

![Lecture slide: shm struct + PTHREAD_PROCESS_SHARED mutex](images/Screenshot%202026-11-08%20113055.png)

The slide has several typos. Here is a **corrected** version:

```c
typedef struct {
    pthread_mutex_t mutex;     // sync variable INSIDE shared memory
    char data[1000];           // inline array, NOT char*: a pointer from P1 is meaningless in P2
} shm_data_struct, *shm_data_struct_t;

/* create segment (key from executable path + 120), 1 KB */
int seg = shmget(ftok(argv[0], 120), 1024, IPC_CREAT | IPC_EXCL | 0666);
void *shm_address = shmat(seg, (void *) 0, 0);
shm_data_struct_t shm_ptr = (shm_data_struct_t) shm_address;

/* create & init process-shared mutex */
pthread_mutexattr_t m_attr;
pthread_mutexattr_init(&m_attr);
pthread_mutexattr_setpshared(&m_attr, PTHREAD_PROCESS_SHARED);
pthread_mutex_init(&shm_ptr->mutex, &m_attr);   // mutex lives in the segment
```

Slide fixes: `IPC_CREATE` → `IPC_CREAT`, `pthread_mutexattr_t(&m_attr)` → `pthread_mutexattr_init`, `set_pshared` → `setpshared`, `&shm_prt.mutex` → `&shm_ptr->mutex`, and `char *data` → inline buffer.

### 6.2 OS-Supported Sync (when `PROCESS_SHARED` isn't available)

`PTHREAD_PROCESS_SHARED` is **not supported on every platform**. You can use OS IPC instead.

**Message queues:** implement mutual exclusion through send/recv.

```mermaid
sequenceDiagram
  participant P1
  participant SHM as Shared memory
  participant MQ as Message queue
  participant P2
  P1->>SHM: write data
  P1->>MQ: send "ready"
  MQ->>P2: recv "ready"
  P2->>SHM: read data
  P2->>MQ: send "ok"
  MQ->>P1: recv "ok" → safe to write again
```

**Semaphores:** an OS-supported sync construct. A **binary semaphore** (values 0/1) behaves like a mutex:

- value **0** → process **blocks**
- value **1** → process **atomically decrements** to 0 and **proceeds** (≈ acquiring the lock)

| Construct | SysV API | POSIX API |
| --------- | -------- | --------- |
| Message queue | `msgget`, `msgsnd`, `msgrcv`, `msgctl` | `mq_open`, `mq_send`, `mq_receive`, `mq_close`, `mq_unlink` |
| Semaphore | `semget`, `semop`, `semctl` | named: `sem_open`/`sem_close`/`sem_unlink`; unnamed in shm: `sem_init(&s, 1, val)` (pshared = 1); then `sem_wait`/`sem_post` |

---

## 7. IPC Command-Line Tools (Linux)

| Command | Does |
| ------- | ---- |
| `ipcs` | List **all** IPC facilities (shm, message queues, semaphores) |
| `ipcs -m` | Shared memory only (`-q` queues, `-s` semaphores) |
| `ipcrm -m <shmid>` | Remove a shared memory segment |
| `ls /dev/shm` | (POSIX) list shared memory objects |

---

## 8. Shared Memory Design Considerations

The OS provides the shared area and **then gets out of the way**. **Data passing and synchronization protocols are up to the programmer.** The choice of API and sync mechanism is only the start.

Example setting: **two multithreaded processes** whose threads talk through shared memory.

### 8.1 How Many Segments?

| Option | Implication |
| ------ | ----------- |
| **One large segment** | Need a **memory manager** to allocate and free chunks for threads in both processes |
| **Many small segments** (one per pairwise communication) | **Preallocate a pool** of segments (avoid creation cost per communication). Manage a **queue of segment IDs** that threads pick from. A thread doesn't know its segment upfront, so if the peer needs to know, **send the segment ID** via another mechanism (e.g., a message queue) |

### 8.2 What Size?

- **Segment size = data size** works only if data size is **known and static**.
- But data can be **dynamic**, and the OS has a **max segment size**, which caps message size.
- **Message size > segment size** → **transfer in rounds**: P1 writes a chunk, P2 consumes it, then the next round.
  - Needs a **protocol to track progress**, so cast the region to a struct with **data buffer + sync construct + progress flags**:

```c
typedef struct {
    pthread_mutex_t mtx;          // PROCESS_SHARED
    pthread_cond_t  cv;           // PROCESS_SHARED
    size_t total_len;             // whole message size
    size_t offset;                // how much transferred so far
    size_t chunk_len;             // bytes valid in buf this round
    int    ready;                 // 1 = writer filled buf, 0 = reader consumed
    char   buf[SEG_DATA_SIZE];
} shm_chan_t;
```

---

## 9. Cheat Sheet

| Topic | Key idea |
| ----- | -------- |
| IPC types | Message-based (pipes, MQs, sockets) vs memory-based (shm, mmap'd files). RPC is higher level |
| Message passing cost | Request + response = **4 crossings + 4 copies**. Kernel does sync → simple |
| Pipe vs MQ | Pipe: 2 endpoints, byte stream. MQ: formatted messages, priorities |
| Sockets same host | Kernel bypasses full TCP/IP stack |
| Shared memory | Same frames mapped into both VAS. Syscalls only at setup. **You** sync and define protocol |
| Copy vs map | Small/one-off → copy. Large or reused channel → map. Windows **LPC** switches on a size threshold |
| SysV shm | `ftok` → `shmget` → `shmat` → `shmdt` → `shmctl(IPC_RMID)`. Persistent until removed or reboot |
| POSIX shm | `shm_open` → `ftruncate` → `mmap` → `munmap`/`close` → `shm_unlink`. Files in tmpfs |
| Pthread sync across processes | `PTHREAD_PROCESS_SHARED` + **allocate the mutex/CV inside the shm region** |
| OS sync | Message queue ready/ok protocol. Binary semaphore ≈ mutex |
| MQ syscalls | `msgsnd`, `msgrcv`, `msgctl`, `msgget` |
| Tools | `ipcs`, `ipcs -m`, `ipcrm -m id` |
| Design | One big segment + allocator vs pool of small segments + ID queue. Large data → rounds + progress flags |

---

## 10. Quiz

### Lecture Quizzes

**Q1. Which performs better: message-passing or shared-memory IPC?**
<details><summary>Answer</summary>

**It depends.** Message passing pays for repeated copies and kernel crossings. Shared memory pays a costly up-front mapping. Shared memory wins when the channel is reused or data is large. Message passing wins for small, one-off messages.
</details>

**Q2. Linux system calls for message queues: (a) send, (b) receive, (c) control, (d) get an identifier?**
<details><summary>Answer</summary>

(a) `msgsnd` (b) `msgrcv` (c) `msgctl` (d) `msgget`
</details>

### Practice Questions

**Q3. How many user/kernel crossings and data copies does one request–response exchange take with message passing? Why?**
<details><summary>Answer</summary>

4 and 4. Each of send(req), recv(req), send(resp), and recv(resp) is a syscall that copies between user space and the kernel channel.
</details>

**Q4. Process A detaches a SysV segment and exits. Is the data still there for process B?**
<details><summary>Answer</summary>

Yes. Detach only invalidates A's mappings. The segment persists until `shmctl(IPC_RMID)` (and the last detach) or a reboot, like a file.
</details>

**Q5. Two processes attach the same segment. P1 stores a `char *` pointing into the segment. P2 dereferences it. What goes wrong?**
<details><summary>Answer</summary>

The segment can be mapped at **different virtual addresses** in each process, so P1's pointer is garbage in P2. Store **offsets** relative to the segment base (or inline arrays) instead of raw pointers.
</details>

**Q6. You initialize a mutex with `PTHREAD_PROCESS_SHARED`, but the `pthread_mutex_t` is a global variable in each process. Does it work?**
<details><summary>Answer</summary>

No. Each process has its own private copy, so there is no mutual exclusion. The mutex must be **allocated inside the shared region**.
</details>

**Q7. Name the two things any shared-memory sync scheme must coordinate, and the construct for each.**
<details><summary>Answer</summary>

(1) Number of concurrent accesses → mutex (mutual exclusion). (2) When data is ready for the peer → condition variable (signaling).
</details>

**Q8. In POSIX shm, what does `close(fd)` do vs `shm_unlink(name)`?**
<details><summary>Answer</summary>

`close` releases only the file descriptor. The mapping and object remain. `shm_unlink` removes the name and frees the memory once all mappings are gone.
</details>

**Q9. A new POSIX shm object is created and immediately `mmap`'d with length 4096. Writing to it causes `SIGBUS`. Why?**
<details><summary>Answer</summary>

A new object has size 0. You must call `ftruncate(fd, 4096)` before accessing the mapping.
</details>

**Q10. You must send 10 MB messages, but the OS max segment size is 1 MB. Sketch a design.**
<details><summary>Answer</summary>

Transfer in rounds. The shared struct holds a buffer, a process-shared mutex + CV, and progress fields (`total_len`, `offset`, `chunk_len`, `ready` flag). The writer fills a chunk, sets `ready = 1`, and signals. The reader copies the chunk, advances `offset`, sets `ready = 0`, and signals. Repeat until `offset == total_len`.
</details>

**Q11. 100 thread pairs across two processes communicate via shared memory. Compare one big segment vs a pool of small segments.**
<details><summary>Answer</summary>

One big segment needs a custom allocator (complex, but one setup). A pool of pre-created segments plus a queue of free segment IDs avoids per-communication creation cost and needs no allocator. The peer must learn which segment ID was chosen, e.g., via a message queue.
</details>

**Q12. Why does Windows LPC copy small messages but map large ones?**
<details><summary>Answer</summary>

Mapping has a fixed high cost (page-table updates). Copying costs grow with size. Below the threshold, copying is cheaper. Above it, one copy into a page-aligned area plus a map is cheaper.
</details>

---

## 11. Additional Info: Textbook & Beyond

### 11.1 Producer–Consumer via Shared Memory (Silberschatz §3.5)

The canonical shared-memory IPC example is a **bounded circular buffer** shared by a producer and a consumer:

```c
#define BUFFER_SIZE 10
item buffer[BUFFER_SIZE];
int in = 0, out = 0;          // all of this lives in shared memory

/* producer */
while (((in + 1) % BUFFER_SIZE) == out) ;   // full → wait
buffer[in] = next_produced;
in = (in + 1) % BUFFER_SIZE;

/* consumer */
while (in == out) ;                         // empty → wait
next_consumed = buffer[out];
out = (out + 1) % BUFFER_SIZE;
```

- Holds at most `BUFFER_SIZE − 1` items (one slot is kept empty to tell "full" from "empty").
- Busy-waits. Real code uses process-shared mutex/CV or semaphores (§6), which is exactly the lecture's point.

### 11.2 Message-Passing Design Dimensions (Silberschatz §3.6)

| Dimension | Options |
| --------- | ------- |
| **Naming** | **Direct**: `send(P, msg)` names the peer, one link per pair. **Indirect**: via **mailboxes/ports** (`send(A, msg)`), so many processes can share a mailbox. SysV/POSIX message queues are indirect |
| **Synchronization** | **Blocking (synchronous)** or **non-blocking (asynchronous)** send and receive. Blocking send + blocking receive = **rendezvous** |
| **Buffering** | **Zero capacity** (sender must block until receiver takes it), **bounded** (block when full), **unbounded** (never blocks) |

### 11.3 Pipes (Silberschatz §3.7.4)

| | **Ordinary (anonymous) pipe** | **Named pipe (FIFO)** |
| - | ----------------------------- | --------------------- |
| Create | `pipe(int fd[2])`: `fd[0]` read end, `fd[1]` write end | `mkfifo(path, mode)`, then `open` |
| Who can use | **Related** processes only (parent creates, child inherits via `fork`) | **Any** processes. Has a name in the file system |
| Direction | **Unidirectional** (two pipes for two-way) | Half-duplex on UNIX |
| Lifetime | Gone when processes close it | Persists until deleted |

Typical pattern: parent `pipe()` → `fork()` → each side **closes the unused end** → reader gets EOF when all write ends close.

### 11.4 Copy vs Map in Real Systems

- **Mach** (Silberschatz §3.8.2): *everything* is a message through **ports** (mailboxes). To avoid double copying, Mach uses **virtual-memory remapping**: it maps the sender's message pages into the receiver's address space instead of copying. This is the lecture's "map" idea applied to message passing (works only within one system).
- **Windows ALPC** (Advanced LPC, successor to the lecture's LPC). Three tiers by size:
  1. **Small** (≤ 256 bytes): copied through the port's **message queue**
  2. **Larger**: passed through a **section object** (shared memory tied to the channel)
  3. **Too big for a section**: the server **reads/writes the client's address space directly**

  Connection setup: the client opens the server's **connection port**, and the server creates a private **communication port pair** for that client.

### 11.5 Practical Gotchas

- **Pointers in shared memory.** The region can sit at different VAs per process. Store **offsets from the base**, not pointers.
- **Crashed lock holder.** If a process dies while holding a process-shared mutex, the others deadlock. Use `pthread_mutexattr_setrobust(&a, PTHREAD_MUTEX_ROBUST)`: the next locker gets `EOWNERDEAD` and calls `pthread_mutex_consistent()`.
- **Leaks.** SysV segments and POSIX objects outlive processes. Forgetting `IPC_RMID`/`shm_unlink` leaks memory until reboot (clean up with `ipcrm` or `rm /dev/shm/x`).
- **Related processes only?** `mmap(NULL, n, PROT_READ|PROT_WRITE, MAP_SHARED|MAP_ANONYMOUS, -1, 0)` before `fork()` gives parent and child shared memory with no name or key at all.
- **Unix domain sockets** (`AF_UNIX`) are the same-host socket path the lecture alludes to: socket API, no network stack, and they can even pass file descriptors between processes.
- **Android:** ashmem has been largely replaced by **`memfd_create`** (anonymous file-backed shared memory) in newer Android and Linux versions.

### 11.6 Links to Other Lessons

- **P2L1 (Processes):** introduced message passing vs shared memory at a high level.
- **P3L2 (Memory Management):** page tables are *how* shared memory works. Same frames, different PTEs, and COW is a related trick.
- **P3L4 (Synchronization):** semaphores, RW locks, monitors, and spinlocks, i.e., the constructs used to guard shared memory.
- **P4L1 (RPC):** the "higher-level semantics" IPC mentioned in the Overview.
