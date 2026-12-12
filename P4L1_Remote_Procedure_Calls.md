# P4L1 — Remote Procedure Calls

## Overview

Earlier IPC (shared memory, message queues, sockets) moves bytes between address spaces and leaves the protocol to the programmer. **Remote procedure call (RPC)** makes that interaction look like an ordinary procedure call: the caller blocks until the result comes back. The lecture follows Birrell and Nelson for the design space, then walks through **Sun RPC** (ONC RPC) and XDR, with a short comparison to Java RMI.

| Source | What it adds |
| ------ | ------------ |
| Lecture (GT CS-6200) | Stubs, IDL, marshalling, binding and registries, pointers, partial failure, Sun RPC / `rpcgen` / portmapper, XDR layout |
| Birrell & Nelson, *Implementing Remote Procedure Calls* (ACM TOCS, 1984; Xerox CSL-83-7) | The Cedar RPC system at Xerox PARC: why RPC, stubs, binding via Grapevine, call semantics under failure |
| Silberschatz, Galvin, Gagne — *Operating System Concepts*, 10th ed., Ch. 19.3 (Communication Structure) and Ch. 3 (IPC background) | Sockets as the transport under higher-level schemes; RPC as the client/server communication model (stubs, marshalling, binding). NFS in Ch. 15 is the system that made Sun RPC ubiquitous |

```mermaid
sequenceDiagram
  participant C as Client thread
  participant CS as Client stub
  participant RT as RPC runtime / transport
  participant SS as Server stub
  participant S as Server procedure

  C->>CS: k = add(i, j) then block
  CS->>CS: marshal args into a buffer
  CS->>RT: send
  RT->>SS: deliver bytes
  SS->>SS: unmarshal into local i, j
  SS->>S: local add(i, j)
  S-->>SS: result
  SS->>RT: marshal result
  RT->>CS: deliver
  CS-->>C: return k, thread resumes
```

---

## 1. Why RPC

Two client/server programs — “get a file” over a small HTTP-like protocol, and “upload an image and run grayscale / low-resolution / face detection” — force the same chores on the programmer:

- create and initialize sockets
- allocate buffers and fill in protocol fields (`GET`, algorithm name, parameters)
- copy names, files, or images into and out of those buffers

In the 1980s, faster networks and more distributed applications made that boilerplate the common case. RPC is the system facility that captures it once.

### Benefits

- A **procedure-call interface** covers connection setup, requests, replies, and acknowledgements.
- Much of the **error handling** is in the runtime, so each application does not reimplement it.
- **Machine differences** (word size, endianness, floating-point format, a network that fails, a host that fails) stay inside the runtime.

### What the runtime must provide

| Requirement | Why |
| ----------- | --- |
| **Client/server** | A server offers a service (a fast computation, a file store). Clients issue requests; they need not hold the data or the code |
| **Synchronous call semantics** | The calling thread blocks until the procedure returns, exactly as a local call does. Languages of the time were procedural (Fortran, Pascal, C, BASIC), so the interface matches what programmers already wrote |
| **Type checking** | Wrong argument types are rejected, as in a local call. Types also tell the runtime how to slice a byte stream into integers, arrays, or images |
| **Data representation** | Machines differ in endianness, negative-number encoding, and floating point. Endpoints can avoid negotiating by agreeing on one **canonical** form (the “network” format) and converting at each end |
| **Above transport** | The same call should work over TCP, UDP, or another transport. The runtime can also add access control, authentication, and retries (same server, or a replica) |

Birrell and Nelson’s extra design point, beyond the lecture’s checklist: the call should be **as much like a local call as the network allows**, and the programmer should not write the stubs. Their Cedar implementation generated stubs, bound through the Grapevine distributed database, and used unique call identifiers so a retry did not run the procedure twice (at-most-once in the common case). They also treated **orphans** — a call still running after the caller has given up — as a first-class problem. Sun RPC’s retry-and-timeout behavior is the practical descendant of that discussion.

---

## 2. Structure of a Call

Example: the client can evaluate `k = add(i, j)` but only the server implements `add`.

1. **Registration (step 0).** The server publishes the procedures it offers, their argument types, and how to reach it (address, port).
2. **Binding.** The client finds a server for the service and version it wants. For TCP, the connection is established here.
3. The client calls what looks like `add`. Control enters the **client stub**, and the rest of the client blocks. The stub is generated; the programmer does not write it.
4. The stub **marshals** arguments into one contiguous buffer: a procedure id plus `i` and `j`. Arguments in the caller’s address space need not be adjacent; the socket API wants one buffer.
5. The runtime sends that buffer with the transport chosen at bind time (TCP, UDP, or shared memory if both processes are local). The client already knows a machine address and port, or learns them from the registry.
6. The server runtime picks the right **server stub** and may apply access checks.
7. The stub **unmarshals**: it reads the procedure id, copies the right number of bytes, and builds local `i` and `j` in the server address space.
8. The stub calls the real `add`. The result travels back through the server stub, the transport, and the client stub, which writes `k` and returns. Only then does the client thread continue.

### Interface definition language

Client and server may be written by different people, in different languages, and shipped separately. They still need an agreement: procedure names, argument types, result types. An **IDL** is that agreement. The RPC compiler reads it and emits stubs, marshalling code, and the records used for discovery. The IDL is **not** the implementation of the service.

An IDL specification is at least a prototype, plus a **version**. Versions let a client pick a compatible server and let operators upgrade incrementally: old clients keep talking to old versions while new servers appear.

| IDL style | Example | Tradeoff |
| --------- | ------- | -------- |
| Language-agnostic | Sun RPC’s **XDR** | Any language can use it. Callers must learn XDR’s syntax (variable-length arrays in angle brackets, and so on) |
| Language-specific | **Java RMI** uses Java interfaces | Java programmers write an interface they already know. Anyone else must learn Java anyway |

---

## 3. Marshalling, Pointers, and Failure

**Marshalling** serializes arguments into the send buffer in an agreed layout. For an `array_add(int i, int j[])` the layout might be: procedure id, then `i`, then a length, then the elements. Another agreement is “elements, then a terminator” (C strings use a null). **Encoding** is that layout, plus conversions such as big-endian ↔ little-endian.

**Unmarshalling** is the inverse: from the procedure id and the IDL types, pull the right bytes out of the receive buffer and construct the server-side values. A compiler (`rpcgen` for Sun RPC) emits both directions from the IDL. The programmer links the generated code with the client and with the server.

### Pointers

A local procedure can take `int *` or an array pointer. The bits of that pointer are an address in the **caller’s** address space. The server cannot dereference it.

Two policies:

1. Forbid pointers in exported procedures.
2. Allow them, and generate marshalling code that **follows** the pointer and serializes the target. On the server, the runtime rebuilds the object and passes a pointer to *that* copy into the local procedure.

### Partial failure

A hung call can mean any of: client request lost, reply lost, link down, server machine down, server process crashed, server overloaded. A timeout plus a retry does not identify which one happened. Distinguishing them reliably is expensive and still often inconclusive. RPC runtimes therefore raise a **catch-all** error (a timeout or a dedicated exception) that means “this call did not complete in a way the caller can interpret,” including the case where some of the work may have been done (**partial failure**).

**Quiz.** A timeout proves **any of the above**, and only that. Each listed cause is possible. All of them at once is possible in principle, but the runtime cannot assert “all of them,” so “all of the above” is not something it may conclude.

### Design space (summary)

| Issue | Choices |
| ----- | ------- |
| Binding | Global distributed registry, or a registry process **per machine** |
| IDL | Language-neutral (XDR) or language-specific (Java) |
| Pointers | Disallow, or serialize the referent |
| Failure | Special error that does not claim a precise cause; optional retries |

Different RPC systems pick different points. Java RMI is one of the other points (next section).

---

## 4. Sun RPC

Sun RPC (now **ONC RPC**) was built in the 1980s for **NFS** and spread with Unix. Oracle’s current documentation is **TI-RPC** (transport-independent: the transport can be chosen at run time). The programming model and XDR match the original. On Linux, `man rpc` lists the local API.

Design choices:

| Axis | Sun RPC |
| ---- | ------- |
| Registry | **Per machine.** The client must already know the host, then ask that host’s registry which port and protocol the service uses |
| IDL and encoding | **XDR**, language-neutral, used for both the interface and the on-wire layout |
| Pointers | Allowed; the referent is serialized |
| Errors | Retry a timed-out call a bounded number of times. Return distinct errors when possible (server unavailable, version or protocol mismatch) and a timeout for everything else |

### Pieces

- The server describes the interface in a **`.x` file**.
- **`rpcgen`** compiles it to C: a header, a client stub, a server skeleton (including `main` and the dispatch loop), and `*_xdr.c` marshalling routines. It cannot invent the procedure body.
- On startup the server **registers** with the local **portmapper** (`rpcbind`): program number, version, protocols, and the port it is listening on.
- The client calls the portmapper on the target host, then **`clnt_create`**, and keeps the returned **`CLIENT *`** handle on every call. The handle carries status, errors, and authentication material.

The same machinery works between processes on **one** machine. It is still IPC, with procedure-call semantics rather than raw messages.

### The square example

```c
struct square_in  { int arg1; };
struct square_out { int res1; };

program SQUARE_PROG {
    version SQUARE_VERS {
        square_out SQUAREPROC(square_in) = 1;   /* procedure number 1 */
    } = 1;                                      /* version 1 */
} = 0x31230000;                                 /* program number */
```

- **Program name** (`SQUARE_PROG`) is what the client looks up. **Program number** is what the runtime puts on the wire. User-defined program numbers occupy a reserved range; well-known services such as NFS have assigned numbers; the rest are reserved.
- **Procedure number** (here `1`) identifies the procedure inside the program. Callers use the name; packets carry the number.
- **Version** applies to a set of procedures. One server can offer several versions so clients and servers need not be upgraded in lockstep. A client that asks for a version the server does not have is rejected.
- In XDR, `int` is a 32-bit integer. The names `square_in` / `square_out` are ordinary structs; wrapping a single `int` is a style choice, not a syntax rule.

### What `rpcgen` emits

`rpcgen -c square.x` (the lecture’s command; the usual flag spelling is `-C` for ANSI C) produces:

| File | Contents |
| ---- | -------- |
| `square.h` | C types and prototypes |
| Client stub | Wrapper the client calls. It looks like an ordinary function: no sockets, no buffers |
| `square_svc.c` | Server `main` (registration and housekeeping) plus the dispatch loop: parse the request, unmarshal, call the implementation |
| `square_xdr.c` | Shared marshal and unmarshal routines, and cleanup helpers |

The developer writes:

- the server body, named with the version suffix, e.g. `squareproc_1_svc`
- the client, which calls the generated wrapper (`squareproc_1`)
- and links both against the generated objects and the RPC library

**Thread safety.** `rpcgen -C` alone emits a wrapper that keeps the result in **static** storage. Two threads calling it race. **`rpcgen -M`** (multithread-safe) allocates the result dynamically and changes the prototype. `-M` does **not** make the server multithreaded. On Solaris, **`-a`** asks for a multithreaded server skeleton; Linux rpcgen does not support `-a`, so a threaded server is written by hand on top of the `-M` stubs.

### Registry and binding

The portmapper is started with administrative rights (`portmap` / `rpcbind` under `/sbin`). Servers register through the code `rpcgen` put in `main`. Clients, who already know the IP address, learn the **port**, and whether the requested **version and protocol** exist.

`rpcinfo -p` lists program id, name, version, protocol, and port. The portmapper itself listens on **port 111** for both TCP and UDP (two sockets, same port number).

```c
CLIENT *clnt_handle = clnt_create(host, SQUARE_PROG, SQUARE_VERS, "tcp");
```

`SQUARE_PROG` and `SQUARE_VERS` are macros from the generated header, so a new version number means a recompile of the client, not an edit of the call sites. The handle is passed on every later call.

### Binding in the abstract

A **registry** is a database of services. The client looks up a name and version and gets an address, a port, and a protocol. It can be:

- one well-known global service any server may join, or
- a daemon on each machine that only knows local services (Sun RPC). The client must already know which machine to ask; the registry still supplies the port.

Naming can be exact (name + version) or fuzzy (“sum”, “add”, and “addition” match). The lecture mentions ontologies only as the fuzzy end of that spectrum and does not develop them.

The toy-shop picture: a manager checks a directory of assembly shops (who can build train cars, which shipping options they offer) the way a client checks a registry (service name, version from the IDL, TCP vs UDP) before binding.

---

## 5. XDR Types and Encoding

XDR is both the IDL **syntax** and the **binary encoding**.

Built-ins include the C-like scalars (`int`, `float`, `char`, …), plus:

| XDR | Meaning |
| --- | ------- |
| `const` | Becomes a C `#define` |
| `hyper` | 64-bit integer |
| `quadruple` | 128-bit float |
| `opaque` | Uninterpreted bytes (an image is an array of `opaque`) |

**Fixed array** `int a[5]`: the compiler knows the byte count. The runtime allocates that much and reads that many bytes from the stream.

**Variable-length array** `int a<5>`: `5` is the **maximum**, not the length. In C this becomes a struct with `int len` and a pointer `val`. The sender sets `len` and points `val` at the elements. The receiver reads 4 bytes of length, allocates, and copies the rest.

**Strings** are the exception in memory and the same on the wire. In C, `string` is a `char *` holding a normal null-terminated array, because `strlen` and `strcpy` need the null. On the wire a string is encoded as **(length, bytes)** with **no null**, like any other variable-length array.

Generated `xdr_*` routines live in `square_xdr.c`. After a call, the runtime invokes a user-supplied `*_freeresult` (for example `square_prog_1_freeresult`) so the program can free argument and result memory. `xdr_free` is the helper for that.

### What is actually in the packet

1. A transport header (protocol, addresses).
2. An **RPC header**: program, version, procedure, and a transaction id so a retry can be recognized as a repeat. The reply header echoes that identity.
3. The **XDR encoding** of the arguments or the result, which is not a raw memcpy of C objects. The receiver rebuilds real objects before the server procedure (or the client) runs.

Encoding rules:

- Every value is a multiple of **4 bytes**. A single byte is sent as 1 data byte + 3 bytes of padding, so copies between memory and the NIC stay aligned.
- Integers are **big-endian** on the wire, even if both hosts are little-endian. Each side converts to and from the canonical form. The extra conversion is accepted so there is never an ambiguity about layout.
- Integers use **two’s complement**. Floats use **IEEE** formats.

**String example.** The C string `"hello"` occupies 6 bytes (5 characters + null). On the wire it occupies **12 bytes**: a 4-byte length of 5, the five characters, and 3 bytes of padding. The null is not transmitted.

**Integer-array quiz (maximum 5, array full, 32-bit machine).**

In the client’s address space the variable-length array is `len` (4) + `val` pointer (4) + five `int`s (20) = **28 bytes**.

On the wire there is no pointer: 4-byte element count + 20 bytes of integers. 20 is already a multiple of 4, so no padding. **24 bytes**, not counting RPC or transport headers.

---

## 6. Java RMI

Java objects talk by **method invocation**, so the Java analogue of RPC is **Remote Method Invocation**. Sun designed it for Java-to-Java calls.

| | Sun RPC | Java RMI |
| --- | --- | --- |
| IDL | XDR | Java itself |
| Server-side stub | Server stub | **Skeleton** |
| Who can participate | Any language | Java programs only |

The runtime splits in two:

- **Transport** — TCP, UDP, or shared memory on one machine.
- **Remote reference layer** — reference semantics that sit on any transport: **unicast** to one server; **broadcast** to many, returning on the first reply or only when every reply matches. A programmer can pick a supplied policy or replace this layer and leave the rest of RMI alone.

The lecture introduces RMI only as the other corner of the design space (language-specific IDL, richer reference semantics). It is not developed further.

---

## 7. Textbook cross-check

Chapter 19 treats RPC as the layer above raw message passing: the client stub marshals and sends, the server stub unmarshals and invokes, and a binder matches names to addresses. That is the same skeleton as sections 2–3. Chapter 15 then shows the historical payload of this machinery: NFS clients and servers speak Sun RPC, and the file handle returned by the server is what later calls carry. The failure discussion in the lecture (a timeout is not a diagnosis) is the practical form of the textbook’s warning that RPC cannot give local-call semantics once messages and hosts can fail.

---

## 8. Lesson Summary

- RPC hides sockets, buffers, and much of the error handling behind a blocking procedure call, with an IDL so separately written programs still agree.
- Binding uses a registry. Marshalling encodes arguments, including pointed-to data if pointers are allowed. Failures are reported coarsely because the runtime often cannot tell a lost reply from a dead server.
- Sun RPC is the concrete system: `.x` files, `rpcgen`, a per-host portmapper on port 111, `clnt_create`, and XDR’s 4-byte big-endian layout.
- Java RMI is the same shape with a Java IDL, skeletons, and a separate remote-reference layer.

---

## Quick Reference — Quizzes

1. **An RPC returns a timeout. What can the runtime conclude?** **Any of the above** (lost client packet, lost server packet, link down, server machine down, server process failed, server overloaded). It cannot know which, and it cannot assert that all of them happened.
2. **Return type of `squareproc_1` after `rpcgen`.** The transcript asks about `rpcgen -C` and `rpcgen -C -N`, and the spoken solution says the non-thread-safe and thread-safe prototypes differ (that distinction is the **`-M`** flag from the previous segment). Standard ONC `rpcgen` signatures:

   | Flags | Client prototype | Return type |
   | ----- | ---------------- | ----------- |
   | `-C` | `square_out *squareproc_1(square_in *argp, CLIENT *clnt)` | `square_out *` (often backed by static storage) |
   | `-C -N` | arguments passed by value; a struct result is still returned as `square_out *` | `square_out *` |
   | `-M` (thread-safe) | `enum clnt_stat squareproc_1(square_in *argp, square_out *result, CLIENT *clnt)` | `enum clnt_stat`; the result is an out-parameter and is allocated dynamically |

3. **In-memory size of a full variable-length `int` array of max 5, on a 32-bit machine.** **28 bytes** (`len` 4 + pointer 4 + 5×4).
4. **On-wire size of that same array (no RPC or transport headers).** **24 bytes** (4-byte length + 20 bytes of integers, no padding, no pointer).
5. **Lesson review.** Open reflection. No keyed answer.

### References

- Birrell and Nelson, [Implementing Remote Procedure Calls](https://birrell.org/andrew/papers/ImplementingRPC.pdf) (author-hosted copy of the 1984 paper).
- Oracle ONC+ Developer’s Guide, `rpcgen` and the XDR/RPC protocol (the TI-RPC manuals the lecture points at).
- Silberschatz, Galvin, Gagne, *Operating System Concepts*, 10th ed., Ch. 19.3 and Ch. 15.6–15.8. Official contents: [os-book.com TOC](https://www.os-book.com/OS10/toc-dir/toc.pdf).
