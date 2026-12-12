IPC"

1. Process share memory
2. Process exhange message
3. Requires sync eg: Mutexes, waiting

OS supported mechanism for interaction among processes.

1. Message passing: socket, pipes, message queues
2. Memory based: Shared memory, mem mapped files, files, RPC (remote )
3. Synchrnization primitives

Message Based IPC:

send/recv of messages:
OS creates and maintains a cahnnel

OS provides an interface to process - a port

Kernel required to establish communication, perform each IPC op.

Send: System call + data copy
Recv: System call + data copy

Request overhead: 4 kernel crossing and 4 data copyging
POsitive: Kernel does channel management and sync.

Forms of message passing:

Pipes: carry byte stream between 2 process. Eg: Connect output fomr one process to input of another

Message queues:
 1. Carr messages among processes
 2. OS management includes priorities, scheduling of msg deliverly

 Socket api: 

  - send, recv
  - socker create kernel level socket buffer
  - associate necessary kernel-level processing(TCP/Ip)
  If different machines, channel b/w process and network devices
  If same bypass full protocl stack


Shared memory IPC:

Read and write to shared memory region
- OS establiushed shared channel b/w the process
1. Physical mapped into VAS
2. Physical memory doesn't need to be contaigious
3. VA1 != VA2

+: Sytems call only for setup(reduced but not eliminated)
-: Explicit sync need to be added. Its programmers responsibility

APIS: SysV API, POSIX API, memory mapped files, android ashmem

Copy Vs Map:
Transfer data from one into target address space:

Copy:
 - Copy cycles to copy data to/from port

Map:
 - CPU cycles to map memory into address space
 - CPI to copy data to channel
  -> Setup once use many time -> good payoff
  -> large data is good. For small data Copy is good.


SysV shared memory:
- segments of shared memory -> not necessarily contiguous physical page
- shared memory is system wide -> sustem limits on number os segment

1. Create: OS assign unique key (to identify)
2. ANy process can communicate using this key
3. Using key shared memory can mapped to another process.
4. Multiple process can be attached to same shared memory
5. Read and write is visible to all process
6. Detach invalidate addr mapping for the specific process
7. Only remove explicitly deleted (or reboot)


SysV shared memory API:

1. shmget (shmid, size, flag): create or open
   ftok (pathnam, prg_id): same args -> same key

2. shmat (shmid, addr, flag)
   addr =  NULL -> arbitrary
   cast addr to arbutrary type
3. Api for detach and remove as well.
POint to AI: Populate with details on cirrect SySV api


POSIX shared memory API: (it use files not segments)

1. shm_open
    returdn FD in tmpfs
2. mmap and unmmap 
3. shm_close
4. shm_unlink
POint to AI: Populate with details on cirrect POSIX api


SHared memory and sync:

1. Like threads accessinfg shared state in a single address space but for processes

SYnchronization methods:
1. Mechanism supported by process threading library (pthreads)
2. OS-supported IPC for sync

EIther methiod must coordinate
 - NUmber of concurrent access to shared segment
 - when data is available and ready for consumption

Pthreads sync for IPC:

pthread_mutexattr_t
pthread_condattr_t

Sync data strucutred must be shared.
![image](images/Screenshot%202026-11-08%20113055.png)


Other IPC sync:
Message queues: 
    1. Implement mutual exclusions via send/recv


Example protocols:
 1. P1 writes data to shmem sends ready to queue
 2. P2 receives msg reads data and send ook back

Semaphores
 - Binary semaphore <-> mutex
 eg:
  if values == 0 stop/blocked
  if value == 1 decrement and go/proceed


  IPC command line tools:

  ipcs = list all IPC facilities
  ipc -m : shared memory ipc


  Shared mem design consideration

  -> Different APIs/mechanism for sync
  -> OS provides shared memory and is out of the way


How many segments

1. 1 large sefment -> manager for allocating/freeing mem from shaed segment
2. many small segments -> using a pool of segments, manage of queue of segments ids, communicate segements ids among process.
3. What is segment size, message size > segment size. Transfer data in rounds, include protocol to track progress.