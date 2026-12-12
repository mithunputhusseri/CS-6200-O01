# P3L6 — Virtualization

## Overview

System virtualization lets several operating systems share one physical machine. Each guest has the illusion that it owns a machine of the same kind as the real hardware. A **virtual machine monitor (VMM)** or **hypervisor** allocates the real CPU, memory, and devices and isolates the guests.

| Source | What it adds |
| ------ | ------------ |
| Lecture (GT CS-6200) | Popek/Goldberg goals, type 1 vs type 2, the 17 non-trapping x86 instructions, binary translation vs paravirtualization, shadow page tables, three device models, Intel VT / AMD-V |
| Rosenblum & Garfinkel, *Virtual Machine Monitors: Current Technology and Future Trends* (IEEE Computer, 2005) | Survey of VMM designs circa 2005 (VMware binary translation, Xen paravirtualization). The lecture treats it as the overview paper; hardware support has moved well past it |
| Popek & Goldberg, *Formal Requirements for Virtualizable Third Generation Architectures* (CACM, 1974) | Formal definition of a virtual machine and the trap-and-emulate theorem |
| Silberschatz, Galvin, Gagne — *Operating System Concepts*, 10th ed., Ch. 18 (Virtual Machines); also §1.7 | History, benefits, type 0/1/2 and paravirtualization, trap-and-emulate, binary translation, hardware assists (VT-x, EPT), examples (VMware, Xen, KVM) |

```mermaid
flowchart TB
  subgraph guests [Guest VMs]
    G1[Guest OS + apps]
    G2[Guest OS + apps]
  end
  VMM[Hypervisor / VMM]
  HW[CPU, memory, devices]

  G1 --> VMM
  G2 --> VMM
  VMM --> HW
```

A **guest** (also called a **domain**) is one OS, its applications, and the virtual resources it believes it owns. Capacity may be smaller than the physical machine (two virtual CPUs on a four-CPU host). The *kind* of CPU and devices should match.

---

## 1. What Virtualization Is

The idea is from IBM in the 1960s. A few mainframes were shared by many users and workloads. Rather than force every application onto one OS, the machine ran several operating systems at once, each believing it owned the hardware (or a slice of it).

### Popek and Goldberg (1974)

A virtual machine is an **efficient, isolated duplicate of the real machine**. The VMM has three properties:

| Property | Meaning |
| -------- | ------- |
| **Fidelity** (equivalence) | Software sees essentially the same machine: same ISA, same kinds of devices. Quantity of CPU or RAM may differ |
| **Performance** (efficiency) | Most instructions run on the hardware. Slowdown is minor. If the VM is given the full machine, it should run near native speed |
| **Safety** (resource control) | The VMM decides who may touch which resource. A guest cannot rewrite that policy and harm another guest. Not every access is inspected; direct access is allowed only when the VMM has granted it |

The paper’s construction theorem: a VMM can be built for an architecture when every **sensitive** instruction is also **privileged**.

- **Privileged:** traps if executed outside the most privileged mode.
- **Sensitive:** changes resource-control state, or behaves differently depending on the processor mode.

If a sensitive instruction does not trap, the VMM never sees it and cannot emulate it. That is exactly the pre-2005 x86 problem below.

### What is *not* system virtualization

| Technology | Why it fails the classical test |
| ---------- | ------------------------------- |
| **Java Virtual Machine** | A language runtime. The machine it presents is not the physical CPU |
| **Virtual Game Boy** and similar emulators | They reproduce a *different* machine (the Game Boy), not a duplicate of the host |
| **VirtualBox** | System virtualization: the guest sees hardware of the same kind as the host |

---

## 2. Why It Came Back

Virtualization was not ubiquitous after the 1960s for two practical reasons:

- Most organizations did not run mainframes. They ran x86 servers.
- Extra hardware was cheap enough that the simple answer was “buy another machine” for another OS or application.

That habit produced large, lightly used data centers:

- Typical utilization was about **10–20%**.
- More machines meant more administrators and higher power and cooling bills.
- Around that period, firms were spending on the order of **70% of the IT budget on operating cost** rather than on new hardware and software.

Consolidation (many VMs on fewer hosts) cuts space, power, and administrative load. Packaging an OS plus its applications as a VM also gives:

| Benefit | How |
| ------- | --- |
| **Migration and cloning** | Move or copy a VM to another host without reinstalling |
| **Availability** | Add VM copies when load rises |
| **Reliability** | Leave a host that is overheating or failing by migrating its VMs |
| **Containment** | A bug or a compromise stays inside the VM’s resources |
| **OS research** | Test a kernel inside a VM instead of rebooting bare hardware and digging through logs |
| **Legacy OSes** | Keep an old OS for one application without dedicating a whole server |

Textbook (Ch. 18) adds the same list in product language: consolidation, isolation for test and security, live migration, snapshots, and running multiple environments on a laptop.

---

## 3. Two Models

| | **Type 1 — bare metal** | **Type 2 — hosted** |
| --- | --- | --- |
| What sits on the hardware | The hypervisor | A full host OS |
| Who owns devices | The hypervisor, often via a privileged service VM | Host drivers; the VMM module calls into the host |
| Other software on the machine | Guest VMs (and the service VM) | Native host applications *and* guest VMs |
| Examples | Xen, VMware ESX, Microsoft Hyper-V | KVM, VMware Workstation / Fusion / Player, VirtualBox |

### Type 1 and the driver problem

A pure hypervisor would need a driver for every device, and vendors would have to ship drivers for every hypervisor. The usual fix is a **privileged service VM** that runs a normal OS and the real drivers, plus management and configuration.

**Xen** (Barham et al., originally Cambridge; commercialized as XenSource, now Citrix; an open-source line continues and has diverged from the Citrix product):

- Hypervisor is Xen.
- Privileged domain is **dom0** (drivers and control).
- Guests are **domU**.

**VMware ESX** was first to the server market and still runs a large share of virtualized server cores. VMware could require vendors to supply hypervisor drivers. Server platforms have far fewer device types than laptops, which makes that tractable. Configuration that once lived in a Linux-based control domain is done through remote APIs. VMware also exports APIs so third parties can set hypervisor policy.

### Type 2

The host OS manages hardware. A VMM module presents the virtual platform and does scheduling and context switches, calling host drivers when it must.

**KVM** (kernel-based virtual machine) is the Linux example:

- Linux is the host and can still run ordinary processes.
- Guest support is a **KVM kernel module** plus **QEMU** used as a *virtualizer*, not as an emulator of some unrelated board. The guest sees the real x86 (Intel or AMD) machine.
- QEMU steps in on critical operations (especially I/O) and hands control to KVM and the host, which owns the drivers.
- KVM absorbs new devices, CPU features, and fixes as fast as mainline Linux does. It began as a way for Linux processes to use new virtualization hardware; within a few months it was a general virtualization solution in the kernel.

KVM is hosted, but the host switches into a hypervisor-like mode. The rest of Linux then behaves more like a privileged partition.

| Product | Model |
| ------- | ----- |
| VMware ESX, Citrix XenServer, Microsoft Hyper-V | Hypervisor (type 1) |
| KVM, VMware Fusion, VirtualBox, VMware Player | Hosted (type 2). KVM is the special case above |

---

## 4. Requirements and Protection Rings

A virtualization stack has to do all of the following:

1. Present a virtual platform (CPU, memory, devices) to each guest.
2. Isolate guests from each other (preemption, MMU checks and translation — the same ideas an OS uses between processes).
3. Keep protecting the **guest OS from its own applications**. A crashing app must not take down the guest. Apps and the guest OS need different privilege levels, just as they do on bare metal.
4. Protect the **VMM from guest operating systems**. A bad guest must not take down the hypervisor, so the guest OS and the VMM cannot share one privilege level.

x86 has four **rings**. Ring 0 is most privileged (native OS). Ring 3 is least privileged (applications). A privileged operation from ring 3 traps into ring 0.

One software-only layout puts the hypervisor in ring 0, the guest OS in ring 1, and applications in ring 3.

Hardware virtualization (from about 2005) adds a second axis: **root** (host) and **non-root** (guest). Each mode still has four rings.

| Mode | Who runs there |
| ---- | -------------- |
| Root, ring 0 | Hypervisor. All instructions and devices are available |
| Non-root, ring 0 | Guest OS, as if it were native |
| Non-root, ring 3 | Guest applications |

A privileged operation in non-root mode causes a **VM exit** into root mode. When the hypervisor finishes, a **VM entry** returns to non-root ring 0. Intel calls the root/non-root split **VMX**; AMD uses a similar host/guest split. The per-VM description of the virtual CPU lives in a **VM control structure** (Intel VMCS) or **VM control block** (AMD).

---

## 5. Processor Virtualization

Guest instructions run **directly on the CPU**. The VMM does not sit on every instruction or every memory reference, any more than an OS does. While the guest stays inside the resources it was given, execution is at hardware speed.

A **privileged** instruction traps to the most privileged level. The hypervisor then:

- rejects an illegal operation (and may kill the VM), or
- **emulates** a legal one so the guest believes the hardware did what the instruction specified.

That **trap-and-emulate** path is the basic CPU-virtualization technique. It worked on the mainframe ISAs Popek and Goldberg had in mind.

### The 17 x86 instructions

Pre-2005 x86 had only the four rings, no root/non-root split. The plan was hypervisor in ring 0 and guest OS in ring 1. **Seventeen** instructions were not allowed outside ring 0, but they **did not trap**. They failed silently and the pipeline continued.

The lecture’s example is interrupt state in the flags register, changed with **POPF / PUSHF**. Issued from ring 1 they did nothing. The hypervisor never learned that the guest wanted interrupts on or off, and the guest assumed the request had worked. Later code then ran with the wrong interrupt state and could corrupt itself or deadlock.

Consequences of that silent failure: the guest cannot reliably

- request that interrupts be enabled,
- request that they be disabled, or
- read the interrupt-enable bit (it may treat unrelated stack data as the flags value).

All three fail. Trap-and-emulate does not apply to these instructions. (The textbook states the same defect: some x86 instructions that should trap in user mode do not, so a pure trap-and-emulate VMM was not possible.)

### Full virtualization by binary translation

**Full virtualization** runs an **unmodified** guest. VMware’s goal as a startup was to run Windows without asking Microsoft to change it.

**Binary translation**, from Mendel Rosenblum’s group at Stanford and then commercialized as VMware:

1. Just before execution, capture a chunk of guest code (a basic block: a loop body or a function). This is dynamic because the path depends on runtime inputs; a static rewrite of the whole binary is not enough.
2. If the block contains none of the 17 instructions, mark it safe and run it natively.
3. If it contains one, rewrite that instruction into a sequence that emulates the intended effect, sometimes without a trap into the hypervisor.

Overhead is cut by caching translated blocks and by translating kernel code rather than every application instruction. Rosenblum was later cited specifically for reinventing virtualization; he was VMware’s chief scientist for about ten years.

### Paravirtualization

**Paravirtualization** drops the unmodified-guest goal. The guest OS is changed so it knows it is on a hypervisor. It does not issue operations it knows will fail. It makes a **hypercall** instead: pack the request and the relevant context, trap to the VMM (the way a system call traps to an OS), and resume when the VMM returns data.

Xen popularized this. Hypercalls avoid the binary-translation tax. The cost is a modified guest kernel. Applications can stay unmodified if the front-end interfaces they use do not change.

---

## 6. Memory Virtualization

### Full virtualization

A native OS expects a **contiguous physical address space starting at 0**. Full virtualization preserves that illusion with three address spaces:

| Address | Who uses it |
| ------- | ----------- |
| **Virtual** | Guest applications |
| **Guest physical** | What the guest OS believes is RAM |
| **Machine** | Real host physical addresses |

The guest page tables map virtual → guest physical. The hypervisor maps guest physical → machine. Walking both in software on every access would destroy native speed, because the hardware MMU and TLB only understand one page table.

The practical structure is a **shadow page table**: virtual → machine, installed in the hardware MMU. The hypervisor keeps it consistent with the guest’s tables:

- On a context switch, drop or rebuild the shadow.
- **Write-protect** the guest page tables. An update traps, and the hypervisor installs the corresponding virtual → machine entry. The guest does not see this.

### Paravirtualized memory

The guest no longer needs physical memory that starts at 0. It **registers** its page tables with the hypervisor, so there is no second shadow table. It still must not write those tables directly (it could map another VM’s memory). Each update would trap; a modified guest can **batch** updates into one hypercall and spread the exit cost across many mappings. Later CPU features removed much of this overhead for both styles.

### What still traps in both styles

A reference to a page that is not present is raised by the **hardware MMU** and reaches the hypervisor whether the guest is fully virtualized or paravirtualized.

An update of a page-table entry traps only when the guest **lacks write permission** on that table. If the guest is allowed to write the table, the update does not by itself exit the VM. So “PTE update always exits” is not true for both techniques.

---

## 7. Device Virtualization

CPUs are standardized at the ISA: virtualizing x86 means supporting that ISA, and the vendor hides microarchitecture. Devices are not standardized that way. Interface details and the meaning of an operation (“send this packet”) differ across cards. Three models, all designed before virtualization-friendly chipsets, cover that diversity.

### Passthrough (VMM-bypass)

The VMM grants a guest access to the device’s control registers. The guest driver talks to the real device; the hypervisor is not on the data path.

| Advantage | Cost |
| --------- | ---- |
| Exclusive control, no hypervisor latency | No concurrent sharing. Reassigning the device over time is clumsy or impossible |
| | The physical device must be the exact model the guest driver expects |
| | Migration breaks. Device-specific and device-resident state has to move, so migration is no longer a hypervisor-only operation |

### Hypervisor-direct

The hypervisor intercepts every device access, turns it into a generic I/O operation for that device family, and runs it through the hypervisor’s own I/O stack and real driver. The guest’s idea of the device need not match the card.

This is the original **VMware ESX** model. Sharing and migration get simpler because emulation lives in the hypervisor. The costs are extra latency, a driver ecosystem inside the hypervisor, and exposure to every driver bug. VMware’s market position made vendors supply those drivers.

### Split device driver

A **front-end** driver in the guest and a **back-end** driver in the service VM (type 1) or the host OS (type 2) share the work. The back-end is an ordinary OS driver and need not be rewritten. The front-end is special: applications keep the normal device API, but the front-end does not touch the card. It builds a message and hands it to the back-end.

This fits **paravirtualized** guests, which can install that front-end. There is no need to reverse-engineer what the guest was trying to do, so the emulation tax of the hypervisor-direct model goes away. Because every request meets in one back-end, the service VM can apply fairness and priority across guests.

### Why the split model survived hardware support

With VT-x and device assignment, an unmodified guest can reach real devices. The split model is still useful: requests are gathered in the service VM, where sharing policy can be enforced without depending on the card to implement that policy itself.

---

## 8. Hardware Support (x86, from about 2005)

Intel **VT** (Vanderpool) and AMD **Pacifica** (AMD-V) closed the trap-and-emulate holes and added machinery the software techniques had been faking.

| Feature | Role |
| ------- | ---- |
| The 17 instructions trap | Trap-and-emulate works for unmodified guests |
| Root and non-root | Hypervisor and guest OS can both sit at “ring 0” of their own mode |
| VMCS / VMCB | Hardware holds virtual-CPU state. The hypervisor can say which events exit (for example, a system call can stay inside the guest OS) |
| **Extended page tables** (Intel EPT; AMD nested page tables) and **tagged TLBs** | Hardware walks guest-physical → machine. TLB entries are tagged with a VM id, so a world switch does not require a full TLB flush. The MMU matches virtual address *and* VM id |
| I/O virtualization | Changes on the CPU, the chipset, and the device |

Intel’s own summary of a decade of VT, as used in the lecture, is three vectors:

| Vector | Examples | Names |
| ------ | -------- | ----- |
| CPU | Non-virtualizable instructions fixed; extended page tables | **VT-x**, then VT-x2, VT-x3 |
| Chipset | **SR-IOV**, interrupt routing, direct device assignment | **VT-d** |
| Device | DMA remapping into the right VM’s memory; multiple logical queues so each VM gets an interface | **IOV**, **VMDq** (virtual machine device queues) |

New instructions enter and leave root mode and edit the per-VM control block. Further features harden isolation of VMs from each other and from the hypervisor, and expose management interfaces that are cheaper to virtualize.

The textbook’s building blocks (Ch. 18.4–18.5) are the same three techniques in product order: trap-and-emulate where the ISA allows it, binary translation where it does not, and hardware assistance (VT-x / AMD-V, EPT/NPT) once CPUs grew a root mode. Silberschatz also separates **programming-environment** virtualization (the JVM) from system virtualization, which matches the lecture quiz.

---

## 9. Lesson Summary

- A system VM is an efficient, isolated duplicate of the real machine. The VMM provides fidelity, near-native speed, and control of resources.
- Type 1 hypervisors (Xen, ESX, Hyper-V) own the hardware, usually with a privileged domain for drivers. Type 2 (KVM, VirtualBox, VMware hosted products) runs on a host OS.
- Trap-and-emulate is the CPU technique. Old x86 broke it with 17 sensitive instructions that did not trap. Binary translation (VMware, unmodified guests) and paravirtualization (Xen, hypercalls) were the software repairs. VT-x and AMD-V made trap-and-emulate work again.
- Memory uses guest physical addresses plus shadow page tables, or registered page tables and batched hypercalls. Hardware nested page tables replaced much of that software.
- Devices use passthrough, hypervisor-direct emulation, or a split front-end/back-end driver. The split model remains useful for sharing policy even when hardware can assign devices directly.

---

## Quick Reference — Quizzes

1. **Which of VirtualBox, the JVM, and Virtual Game Boy are virtualization in the Popek/Goldberg sense?** Only **VirtualBox**. The JVM is a language runtime. Virtual Game Boy emulates a different machine.
2. **Why was virtualization not ubiquitous after the 1960s?** **Mainframes were not ubiquitous**, and **other hardware was cheap**. “It was inefficient” and “everyone used Windows” are not the lecture’s answers.
3. **What changed?** All of these: servers were **under-utilized** (about 10–20%), **data centers grew too large**, firms **hired more administrators**, and **power and cooling bills** rose. Operating spend was on the order of 70% of the IT budget.
4. **Bare metal or hosted?** Hypervisor: **VMware ESX, Citrix XenServer, Microsoft Hyper-V**. Hosted: **KVM, Fusion, VirtualBox, VMware Player**. KVM’s host still switches into a hypervisor-like mode; the rest of the OS acts like a privileged partition.
5. **Virtualization requirements?** All four: virtual platform interface, isolation among guests, protect the guest OS from its applications, protect the hypervisor from guest operating systems.
6. **POPF/PUSHF failing silently from outside ring 0.** **All of the above**: the guest cannot enable interrupts, disable them, or read the interrupt-enable bit.
7. **What exits the VM for both binary translation and paravirtualization?** Access to a **swapped-out / not-present page** (the MMU traps either way). An **update of a page-table entry** does not always trap; it depends on whether the guest may write that table.
8. **Is the split device-driver model still useful once hardware lets unmodified guests touch devices?** **Yes.** The service VM sees every request and can enforce a sharing policy that the device itself may not provide.
9. **Lesson review.** Open reflection: what you learned, and how the lesson could be improved. There is no keyed answer.
