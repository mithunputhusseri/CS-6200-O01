# P3L5 — I/O Management

## Overview

So far the course focused on CPUs and memory. This lesson covers how OSes **represent and manage I/O devices**, with emphasis on the **block-device stack** (storage) and **file systems** as the main abstraction processes use to talk to disks. Linux (VFS + ext2) is the concrete example.

| Theme | Idea |
| ----- | ---- |
| Protocols & interfaces | How apps/OS talk to device classes |
| Dedicated handlers | Device drivers, interrupt handlers |
| Abstraction | Hide device details from apps and upper software |

```mermaid
flowchart TB
  APP[Applications / processes]
  FS[File system / VFS]
  GBL[Generic block layer]
  DRV[Device drivers]
  DEV[Block / character / network devices]

  APP -->|POSIX open/read/write| FS
  FS -->|read/write block| GBL
  GBL --> DRV
  DRV -->|PIO / DMA / interrupts| DEV
```

---

## 1. Visual Metaphor — Toy Shop Shipping

I/O management ≈ a toy shop’s **shipping department**:

1. **Protocols** — how parts come in and finished toys go out (order, carriers, timing).
2. **Dedicated staff** — people who enforce shipping rules (≈ drivers / interrupt handlers).
3. **Separation from core work** — making toys does not depend on carrier details.

Same in the OS: standardized interfaces + drivers abstract devices so apps and other kernel components need not know hardware specifics.

---

## 2. I/O Devices

Apps need more than CPU + RAM: keyboards, mics, displays, speakers, mice, NICs, disks, flash, etc.

### Quiz: input / output / both

| Device | Role |
| ------ | ---- |
| Keyboard, microphone | Input |
| Speaker, display | Output |
| HDD, NIC, flash | Both |

Huge diversity within each category → OS must integrate many device types **efficiently and uniformly**.

---

## 3. Device Features (Common Abstraction)

Despite diversity, every device can be abstracted as:

| Feature | Role |
| ------- | ---- |
| **Command registers** | CPU tells the device what to do |
| **Data registers** | Move data in/out of the device |
| **Status registers** | CPU learns what the device is doing |
| **Microcontroller** | On-device “CPU” that runs device logic |
| **On-device memory / special HW** | Buffers, A/D conversion, PHY chips, etc. |

---

## 4. CPU–Device Interconnect

Devices attach via a **controller** (often in the device package) to a CPU–device interconnect.

- **PCI** (Peripheral Component Interconnect) — classic bus linking peripherals to the CPU complex.
- **PCIe** (PCI Express) — today’s norm: more bandwidth, lower latency, more devices than PCI / PCI-X.
- Platforms often keep older buses for compatibility (e.g. PCI-X).
- Other buses appear too: **SCSI** (disks), peripheral buses (keyboards), etc.
- Device controllers decide which interconnect the device can attach to; **bridges** translate between interconnect types.

---

## 5. Device Drivers

Device drivers are **device-specific** software that own access, management, and control:

- Path from apps / kernel stacks → actual device
- Responses to errors, completions, status changes
- Configuration and operation details

Manufacturers supply drivers for each OS. The OS provides a **driver framework** with stable interfaces so:

- Drivers know how the rest of the kernel will call them
- Swapping one NIC/disk for another swaps the driver only — apps and most of the OS stay unchanged

Outcomes: **device independence** + **device diversity** (new device ≈ new driver).

---

## 6. Types of Devices

| Category | Examples | Access model |
| -------- | -------- | ------------ |
| **Block** | Disks, SSDs | Fixed-size blocks; **random** access to any block |
| **Character** | Keyboards | Serial get/put character stream |
| **Network** | NICs | In between: streams of variable-sized chunks (not fixed blocks) |

OS standardizes interfaces by type (e.g. read/write block vs get/put char).

### Devices as files

Unix-like systems represent devices as **special files** under `/dev` (not real FS storage; often `devfs` / `tmpfs`). Ops like `read`/`write` are interpreted in a **device-specific** way.

**Quiz:** writing to `/dev/lp0` (line printer 0) → **print** to that printer.

### Pseudo / virtual devices

Not real HW, still useful:

| Path | Behavior |
| ---- | -------- |
| `/dev/null` | Accepts and discards all output |
| `/dev/random` (and `/dev/urandom`) | Pseudo-random bytes |

**`ls /dev` examples:** `sda`/`hda` (drives), `tty*` (terminals), `null`, `lp*`, …

---

## 7. CPU–Device Interactions

### Addressing device registers

1. **Memory-mapped I/O (MMIO)**  
   Device registers appear as physical addresses. CPU loads/stores; memory/PCI controller routes them to the device. Region sized/placed via **Base Address Registers (BARs)**, configured at boot (PCI config protocol).

2. **I/O ports** (e.g. x86 `in`/`out`)  
   Special instructions target an I/O port + value in a register.

### Interrupts vs polling

| Method | Pros | Cons |
| ------ | ---- | ---- |
| **Interrupts** | Prompt notification when device is ready | Handler overhead, mask mgmt, cache pollution |
| **Polling** | OS chooses when to check (can reduce pollution) | Delay if infrequent; continuous poll burns CPU |

Choice depends on device type, latency vs throughput goals, handler cost, and load (data rates).

---

## 8. Device Access: PIO vs DMA

### Programmed I/O (PIO)

No extra HW beyond basic interconnect/controllers.

- CPU writes **commands** and moves **every word of data** via device data registers.
- Example: 1500-byte packet, 8-byte-wide path → ~1 command + ~188 data stores ≈ **189** CPU accesses.

### DMA (Direct Memory Access)

Needs a **DMA controller**.

- CPU still writes the command, but configures DMA with **buffer address + size**.
- Controller moves data CPU memory ↔ device without per-word CPU stores.
- Same NIC example: ~1 store + 1 DMA setup ≪ 189 stores.
- DMA setup itself is **expensive** → for **small** transfers, PIO can still win.
- DMA buffers must stay in **physical memory** until transfer completes → regions are **pinned** (not swappable).

### Quiz (hypothetical: store = 1 cycle, DMA setup = 5 cycles, bus = 8 B)

| Device | Prefer |
| ------ | ------ |
| Keyboard (tiny transfers) | **PIO** |
| NIC | **Depends** — PIO if few stores (&lt; ~5); DMA for large transfers |

---

## 9. Typical Device Access Path

```text
User process
  → system call (send / read / …)
  → in-kernel stack (TCP/IP, file system, …)
  → device driver
  → PIO or DMA to configure device
  → device performs request
  → completions / events reverse the path upward
```

The driver knows register layout and pending requests so commands are not overwritten or lost.

---

## 10. OS Bypass

Some devices can be mapped for **direct user-level access** (OS bypass):

1. OS maps device registers / shared memory into the process once.
2. Thereafter, a **user-level driver/library** (usually vendor-supplied) talks to the device without kernel crossings per I/O.
3. OS keeps **coarse-grain** control: enable/disable, permissions, who may attach.

Requirements / issues:

- Enough registers to split **data-path** (mapped to users) from **control** (OS-only).
- Multiplex one device across processes (partition registers).
- Device must **demultiplex** completions (e.g. NIC peeks at port numbers) — work the kernel normally does.

---

## 11. Synchronous vs Asynchronous I/O

| Mode | Calling thread | Completion |
| ---- | -------------- | ---------- |
| **Synchronous** | Blocked; OS puts it on device wait queue until response | Wake when ready |
| **Asynchronous** | Continues after issuing I/O | Later poll for results, or get notified |

Async I/O here means **true OS async support**, not only spawning helper threads that do blocking sync I/O (as in the Flash paper discussion). Analogous tradeoff to polling vs interrupts.

---

## 12. Block Device Stack

Apps think in **files**, not disk sectors:

```text
Applications  (POSIX open/read/write/…)
      ↓
File system   (layout, permissions, map file offset → block)
      ↓
Generic block layer  (uniform block API across device types)
      ↓
Device drivers       (SCSI / SATA / USB / SSD protocols, errors)
      ↓
Block devices
```

- POSIX APIs stabilize the app ↔ FS boundary → FS can be swapped without changing apps.
- Generic block layer hides differences among block devices (error reporting, etc.); full features remain reachable via the driver when needed.
- Path for a read/write: FS finds device + block → generic read/write block → driver → device protocol.

---

## 13. Virtual File System (VFS)

**Problem:** one seamless namespace over multiple devices, FS types, and even remote storage.

**VFS** sits above concrete file systems:

- Apps still use one API (POSIX).
- Every underlying FS must implement VFS abstractions so VFS can translate.

### VFS abstractions

| Abstraction | Meaning |
| ----------- | ------- |
| **File** | Named via **file descriptor** after `open`; ops: read, write, lock, sendfile, close, … |
| **inode** | Persistent index for a file: data-block list, permissions, size, locks, … Files need not be contiguous on disk. |
| **Directory** | Special file whose contents are names → inodes. |
| **dentry** | In-memory object for one path component during lookup (`/`, `users`, `ada`, …). **dentry cache** avoids re-walking; soft state only (not on disk). |
| **Superblock** | Map of how this FS is laid out on a device (where inodes/data live) + FS-specific metadata. |

### On disk (conceptual)

- File data → scattered data blocks  
- inodes → persistent blocks indexing those data blocks  
- Superblock → overall map (free vs used; used for alloc + lookup)  
- dentries → **not** persistent

---

## 14. ext2 (Second Extended Filesystem)

Former Linux default (later ext3/ext4). Available on other OSes too.

### Partition layout

- **Block 0** — unused by Linux FS; often boot code.
- Rest split into **block groups** (logical, not tied to cylinders/sectors).

Each block group roughly:

```text
[ Superblock ][ Group descriptor ][ Block bitmap ][ inode bitmap ][ inodes ][ Data blocks ]
```

| Piece | Role |
| ----- | ---- |
| Superblock | # inodes, # blocks, free-block info for the group |
| Group descriptor | Bitmap locations; free inode/dir counts (helps balance dirs/files across groups) |
| Bitmaps | Fast free-block / free-inode search |
| inodes | Numbered; in ext2 each inode is **128 bytes** (owner, `stat` info, pointers to data blocks) |
| Data blocks | File (and directory) contents |

Directories are files; upper layers create dentries for path components.

---

## 15. inodes and Indirect Pointers

- A file is identified by its **inode number**.
- inode lists (indexes) the disk blocks that form the file + metadata (permissions, locks, …).
- Easy sequential and random access via the index.
- **Limit** if only a flat list of pointers fits in a small inode.

Example (all pointers, no metadata): 128 B inode, 4 B pointers → 32 pointers × 1 KB blocks → max file **32 KB** — too small.

### Indirect addressing

Keep inode small; grow addressable size:

| Pointer type | Points to | Approx. capacity (1 KB blocks, 4 B ptrs → 256 ptrs/block) |
| ------------ | --------- | -------------------------------------------------------- |
| Direct | Data block | 1 KB each |
| Single indirect | Block of pointers → data | 256 × 1 KB |
| Double indirect | Block of ptrs → blocks of ptrs → data | 256² × 1 KB = 64 MB |
| Triple indirect | One more level | 256³ × 1 KB |

**Tradeoff:** larger files, but more disk I/Os for deep indirection (inode + up to 3 pointer blocks + data ≈ up to **4** accesses vs ~2 with only direct).

### Quiz (12 direct + 1 single + 1 double + 1 triple; 4 B pointers)

| Block size | Max file size (rounded as asked) |
| ---------- | -------------------------------- |
| 1 KB | **~16 GB** |
| 8 KB | **~64 TB** |

Math sketch (1 KB):  
`(12 + 256 + 256² + 256³) × 1 KB ≈ 16 GB`  
(8 KB / 4 B → 2048 ptrs/block → nonlinear blow-up → ~64 TB).

---

## 16. Disk Access Optimizations

| Technique | What it does |
| --------- | ------------ |
| **Buffer cache** | Keep hot file data in RAM; amortize disk I/O; flush dirty pages periodically. `fsync` forces durability. |
| **I/O scheduling** | Reorder requests to cut expensive seeks; prefer sequential over random (e.g. head at 15: write 17 then 25, not 25 then 17). |
| **Prefetching** | On access, read following blocks too (locality) → more bandwidth, higher hit rate, lower latency. |
| **Journaling** | Append updates to a log first (fewer random writes), then replay into final locations. Used by **ext3/ext4** and many others. Journal must be checkpointed or it grows forever. |

Together: more hits from memory, fewer waits on head motion, fewer (especially random) disk accesses.

---

## 17. Lesson Summary

- OSes manage I/O via interfaces, drivers, and interrupt/poll paths.
- Block storage path: apps → FS/VFS → generic block layer → drivers → devices (PIO/DMA).
- Files + VFS abstractions (inode, dentry, superblock) hide layout and device diversity.
- ext2 shows on-disk structure; indirect inodes scale file size; caches, schedulers, prefetch, and journaling cut disk cost.

---

## Quick Reference — Quizzes

1. **I/O roles:** keyboard/mic = in; speaker/display = out; disk/NIC/flash = both.  
2. **`/dev/lp0` writes:** print to line printer 0.  
3. **Pseudo devices:** `/dev/null`, `/dev/random`.  
4. **PIO vs DMA:** keyboard → PIO; NIC → depends on transfer size.  
5. **inode max size:** 1 KB blocks → ~16 GB; 8 KB blocks → ~64 TB (given 12+1+1+1 pointer layout).
