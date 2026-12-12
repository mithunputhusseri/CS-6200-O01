# P4L4 — Datacenter Technologies

## Overview

The last lesson is a map, not a deep dive. Internet-scale services run in data centers; their usual shape is a multi-tier, scale-out architecture; that shape has hard limits; cloud computing is the industry’s answer to those limits; and a small set of stacks (virtualization, schedulers, MapReduce/Spark, distributed file systems) is what makes the cloud able to store and process large data.

| Source | What it adds |
| ------ | ------------ |
| Lecture (GT CS-6200) | Three-tier services, homogeneous vs heterogeneous scale-out, Animoto on EC2, NIST-style requirements, failure arithmetic, Hadoop and BDAS |
| Brewer, *Lessons from Giant-Scale Services* (IEEE Internet Computing, 2001) | How large Internet services choose replication vs partitioning, and what they give up under failure (yield and harvest). The lecture points at this paper from the heterogeneous-design discussion |
| NIST SP 800-145, *The NIST Definition of Cloud Computing* (2011) | The definition, the five essential characteristics, deployment models, and service models used in the quizzes |
| Silberschatz, Galvin, Gagne — *Operating System Concepts*, 10th ed., Ch. 18 and Ch. 19 | Virtual machines as the fungibility mechanism (Ch. 18); distributed-system advantages, DFS, and the 10th-edition additions on cloud storage, GFS/Hadoop, GPFS, and Lustre (Ch. 19) |

Mechanisms from earlier lessons show up here as ordinary plumbing: RPC or RMI between tiers, shared memory when two tiers share a machine, VFS-style distributed storage, and virtualization so one server can be resold as many.

---

## 1. Scale of the Subject

The opening quiz asks for a 2015 worldwide count of data centers and their floor space. The lecture does not use a 2015 census. It switches to **2011** figures it treats as solid, from datacenterknowledge.com:

- about **510,000** data centers
- about **285.5 million** square feet

The spoken follow-up (“1 to 1.5 billion data centers”) does not match later published estimates and should not be memorized. The point of the quiz is the order of magnitude: this is a large, changing installed base, which is why the management problems below dominate.

---

## 2. Internet Services and Tiers

An Internet service is anything reached through the web: a forecast, search, mail, a bank transfer, a flight booking. The user sends a request from a browser and gets a response. The usual decomposition is three tiers:

| Tier | Job |
| ---- | --- |
| **Presentation** | The user-facing page; mostly static layout |
| **Business logic** | Request-specific work and dynamic content |
| **Database** | Storage and management of the data |

They are logical components, not always separate processes or machines. Apache httpd can serve the static page and, in the same process, run PHP for the dynamic part. Each tier has a crowd of open-source and proprietary products. Middleware fills the gaps between them: messaging, configuration, security, accounting, persistence, recovery.

When the tiers are separate processes, they talk with the IPC from earlier in the course: **RPC, Java RMI**, or **shared memory** if they happen to be on one machine.

### Scale-out

High or spiky request rates are handled by running more copies, not by making one process infinitely fast. A **front end** (dispatcher / load balancer) routes each request to a machine that can take it. This is the boss–worker pattern from the threading lessons:

- **Functionally homogeneous** — every worker can run every step of every request. Like general-purpose workers.
- **Functionally heterogeneous** — a node runs only some steps, or only some request types. Like specialized workers.

---

## 3. Homogeneous vs Heterogeneous

### Homogeneous

Any node can do any step. The front end stays simple: round-robin, or round-robin biased by CPU load. It does not need a table of “who implements what.”

Data need not be copied onto every node. It can be replicated or partitioned, as long as every node knows how to reach any record it needs.

The loss is **cache affinity**. A front end that sprays requests round-robin will not send “the user who just touched this account” back to the node that already has that account in memory.

**Quiz.** Toy shop where every worker can build every toy, and orders speed up. Balance it by adding more **workers** (processes), **benches** (servers), and **parts** (storage). You do not decide which specialty to hire. Management is mostly “more of everything.”

### Heterogeneous

Nodes are assigned functions or request classes: file names `a–m` vs `n–z`, or eBay-style **browse** vs **bid**. Shared storage is still possible, but a specialized node often needs only a slice of the data, which is an optimization.

| Gain | Cost |
| ---- | ---- |
| Each node’s working set is smaller, so caches and locality actually hit | The front end must parse enough of the request to choose a node |
| | Adding capacity means knowing **which** function is short, and configuring the new machines for it |
| | A shift in the mix (more bids, fewer browses) cannot be absorbed by idle nodes of the wrong type |
| | Hotspots and long queues appear easily |

**Quiz.** Every worker builds one kind of toy. Adding people is not enough. First **profile** which toys are selling and which resources those toys consume, then add the matching processes, servers, and storage. Management is much heavier than in the homogeneous shop.

Brewer’s *Lessons from Giant-Scale Services* is the paper the lecture attaches to this design space. It is about the same replication-vs-partitioning choice as the DFS lesson, at Internet scale. Two of its terms are worth keeping:

- **Yield** — fraction of requests that are answered.
- **Harvest** — fraction of the complete answer that a successful response contains.

Under failure you can trade them: drop traffic (lose yield, keep each answer complete) or answer from the replicas you still have (keep yield, return a partial result). Replication multiplies copies of the same data; partitioning spreads different data around. Brewer’s survey of production services is the source for “there is no single right point in that tradeoff; it depends on the query.”

### When scale-out stops

The homogeneous shop cannot grow forever. One manager runs out of attention. The building runs out of floor. Outsourcing fails if the manager will not trust anyone else’s workers.

The service versions of those limits:

- the data center runs out of space, power, or racks
- the operations team cannot manage more moving parts
- you insist on your own OS and your own software stack, so you cannot hand the overflow to someone else

Cloud computing is the attempt to get past that wall.

---

## 4. Cloud Computing

### Animoto, the early poster child

Through the mid-2000s Amazon provisioned for the US holiday peak (Thanksgiving through Christmas) and had idle capacity the rest of the year, some of it reused for internal forecasting and analytics. By 2006 the internal APIs that reprovisioned those machines were opened to outside customers for a fee. That is the start of **Amazon Web Services** and **EC2**.

**Animoto** (pictures → a smoothed video; compute-heavy image processing) rented EC2 instances instead of buying servers. A steady load fit in about **50** instances. Instances here are **virtual machines**; the customer does not choose the physical host. In April 2008 the service launched on Facebook.

| When | Instances |
| ---- | --------- |
| Before the launch (Monday, in the lecture’s telling) | 50 |
| Tuesday | 400 |
| Friday | 3,400 |

About **750,000** new users in three days, and about two orders of magnitude more machines in a week. Buying, racking, cabling, and powering 3,400 servers in a few days was not available to them. Renting VMs was.

### Requirements

A business that owns hardware sizes it for **expected peak** demand. If the guess is low, requests are dropped (lost revenue) — Animoto’s spike would have been almost entirely lost. If the guess is high, capacity sits idle and the bill does not track revenue.

The ideal the lecture draws:

- capacity tracks demand in both directions, and the change is immediate
- cost tracks demand
- this happens without hand-crafted operations
- the resources are reachable from anywhere

You may not own the machines. That is acceptable if the elastic behavior is real and the failure and security story is explicit.

Distilled requirements:

| Requirement | Meaning |
| ----------- | ------- |
| **On-demand elastic resources** | Create and release capacity as load moves |
| **Fine-grained, usage-based pricing** | Pay for use, not for a parked physical server in a colocation cage |
| **Professionally hosted** | Someone else’s operators run the facility |
| **API access** | All of the above is programmable, remotely |

### What providers actually sell

A **pool of shared resources**, not a dedication of a physical box:

- **Infrastructure** — compute, storage, network, often as VMs that can be wired into a virtual cluster, plus a quota of storage.
- **Software resources** — a managed email service, a database, a language runtime — so the customer does not install and patch the stack.

Access is over the Internet: web APIs, language libraries (Java and others), and command-line tools. Pricing is a marketplace (on-demand, **spot**, reservations). Billing is usually **not** per CPU-cycle. Metering that finely costs more than it saves. Providers publish sizes (**tiny / medium / large / extra large**, each a price) and bill in steps.

The provider’s control plane is itself a large software stack. The lecture names **OpenStack** and **VMware vSphere**.

### Why the economics work

**Law of large numbers.** Many customers whose peaks are not simultaneous average out to a fairly smooth load. The provider sizes the cloud for that average and still covers each customer’s peak, because the peaks are staggered.

**Economies of scale.** Hardware bought and operated in bulk, and shared by many tenants, costs less per tenant than the same server in a private closet. The fees cover the hardware.

### McCarthy’s utility, and what is still missing

In 1961 John McCarthy described computation as a public utility, like the telephone system: if you need more, you turn it on, and you do not know or care which plant produced it. Cloud computing is that vision applied to IT resources. Virtualization is what makes a CPU or a disk **fungible** — the guest does not depend on the particular chip underneath.

Remaining gaps the lecture lists:

- some hardware dependencies cannot be virtualized away; software that needs a specific platform still needs that platform
- **API lock-in** — providers do not expose one standard
- unlike electricity, the customer sends **data and core services** out, so privacy and security dominate
- **latency** follows from geographic distance

### NIST definition (25 October 2011)

NIST Special Publication 800-145:

> Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction.

The lecture’s mapping of that sentence onto the four requirements:

| Requirement | Phrases that support it |
| ----------- | ----------------------- |
| Elastic resources | on-demand network access; shared pool; rapidly provisioned |
| API-based access | ubiquitously available |
| Professionally managed | minimal management effort (or service-provider interaction) |
| Usage-based pricing | **nothing in the definition** |

NIST itself lists five essential characteristics — on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service — plus the deployment and service models below. “Measured service” is the pricing-shaped item. The lecture’s point is narrower: **this particular excerpt** does not state a pricing model, and the community has never settled on a single definition.

### Deployment models (NIST)

| Model | Who owns the hardware | Who runs on it |
| ----- | --------------------- | -------------- |
| **Public** | The provider (EC2) | Any tenant with an account |
| **Private** | The same organization that runs the workloads | That organization’s own services. Amazon used this pattern internally before opening the APIs |
| **Hybrid** | Both | Private cloud plus public capacity for failover, extra redundancy, or a spike. Some companies also put synthetic load generators in the public cloud and point them at a privately hosted core |
| **Community** | Shared, like a public cloud | A restricted population, not arbitrary customers |

### Service models

| Model | You manage | The provider manages | Example in the lecture |
| ----- | ---------- | -------------------- | ---------------------- |
| On-premises | Everything: application, data, runtime, middleware, OS, virtualization, hardware | — | The baseline |
| **IaaS** | Application, data, runtime, middleware, OS | Virtual machines, storage, network (and the physical machines under them) | Amazon EC2, including GPU instance types. High-performance and GPU offerings are often pinned to hardware that is not shared, because virtualizing them well enough is still hard |
| **PaaS** | Application and its data | The runtime, libraries, and OS | Google App Engine. Windows Azure began as a PaaS for .NET and later added other service types |
| **SaaS** | Nothing operational; you use the application | Application through hardware | Gmail for a company’s mail: no mail-server administration, quotas, or patching |

IaaS gives you virtual resources. You are normally a tenant next to other tenants, not the sole user of a server.

---

## 5. What the Platform Must Do

| Requirement | Why |
| ----------- | --- |
| **Fungible resources** | A provider that reserved a matching physical server for each customer’s imagined hardware would have no economic advantage. Customers also should not see mixed server generations |
| **Elastic resource management** | Allocation changes with demand, at the scale of thousands to tens of thousands of nodes |
| **Scale for the customer** | Many customers come to a cloud because they cannot assemble a large pool themselves. The provider must be able to hand one customer a large slice |
| **Failure as normal** | More components ⇒ a higher chance that something is broken right now. Software needs timeouts, retry, restart, backup, and checkpointing |
| **Multi-tenant isolation** | One tenant must not be able to consume the pool and slow everyone else. Performance isolation and security isolation are both required |
| **State isolation** | Tenant data stays private from other tenants **and** from the provider’s operators. The converse matters too: one tenant’s vulnerability must not become a way to attack the platform |

### Failure arithmetic

Independent components, each with failure probability `p`. The probability that a given component survives is `1 − p`. The probability that **all** `n` survive is `(1 − p)^n`. The probability that **at least one** fails is

\[
1 - (1 - p)^n
\]

(The spoken formula drops a pair of parentheses; the arithmetic that follows matches this expression.)

With `p = 0.03`:

| `n` | Chance that something fails |
| --- | --------------------------- |
| 10 | \(1 - 0.97^{10} \approx 0.26\) → **26%** |
| 100 | \(1 - 0.97^{100} \approx 0.95\) → **95%** |

Clouds have thousands or hundreds of thousands of components. Even if each is far more reliable than 3%, something is always failing. The software has to detect it and recover, not assume a fault-free cluster.

---

## 6. Enabling Technologies

| Need | Technology the lecture names |
| ---- | ---------------------------- |
| Fungible, repurposable servers | **Virtualization** (P3L6) |
| Dynamic provisioning and scheduling | **Mesos**, Hadoop **YARN** |
| Compute on large data | **Hadoop MapReduce**, **Spark** |
| Storage | Distributed file systems, often **append-only** (write new data; do not rewrite in place). Plus **NoSQL** stores, as a break from single-node relational SQL, and data kept in distributed memory so the job does not reread disk |
| A private slice of a shared cloud | Software-defined data center, storage, and network |
| See what the system is doing | **Flume** (open source), Amazon **CloudWatch**, VMware **Log Insight** — real-time log and metric pipelines, both for the operator and as a service for interactive queries |

### The cloud as a data engine

The lecture’s 2011 illustrations, for scale rather than for a formula: about **1.8 zettabytes** created that year, compared in the talk to every person in the US tweeting thousands of times a day, to on the order of **200 billion** two-hour HD movies (tens of millions of years of watching), or to a stack of 32 GB iPads many times the height of Mt. Fuji. Most applications do not read all of it. Scientific, social, and similar workloads do read a great deal, and they are why the stack below exists.

A platform offered as big-data PaaS needs, from the bottom:

1. **Storage and access** across many nodes.
2. A way to write the application as **parallel work** without a heroic programming effort.
3. A **cache / in-memory** layer. Local memory beats disk, and beats another node’s disk even more. (This is the DFS and DSM lesson applied to analytics.)
4. A **query front end** (SQL-like) for people who used to ask smaller questions that way.
5. **Analytics libraries** (machine learning and similar), because pattern search is the common job.
6. **Streaming** in and out, because the data set is not a single frozen snapshot. Answers are updated as inputs arrive.

### Two stacks

Not the only options. **HPCC** (LexisNexis) predates Hadoop and was little used outside that company. Hadoop and the Berkeley Data Analytics Stack are the ones the lecture treats as dominant in both industry and research.

**Hadoop**

| Layer | Piece |
| ----- | ----- |
| Storage | **HDFS** — split, replicate, avoid hotspots and silent loss |
| Compute | **MapReduce** — schedule the task on the node that already has the data, so the bytes do not move for every job |
| Table view | **HBase** — a table on top of the files, not a SQL relational schema |
| SQL front end | **Hive** — a SQL query compiled into MapReduce over HBase/HDFS |
| Higher-level | **R**, **Mahout** (machine-learning algorithms), and other interfaces, all of which bottom out in those primitive operations |
| Support | Coordination/locking, and a path to stream data in |

**BDAS (Berkeley)**

| Layer | Piece |
| ----- | ----- |
| Storage | A distributed store, plus an **in-memory** file system so jobs are not limited to the disk cache |
| Compute | Hadoop MapReduce **or Spark** |
| Front ends on Spark | SQL, streaming, graph processing, machine learning |
| Bottom scheduler | **Mesos** — partitions the cluster among frameworks (a Hadoop slice, a Spark slice, an MPI slice) and lets them negotiate. Elasticity across frameworks is the point |

The lecture explicitly does not teach MapReduce. The diagrams are a catalogue of how wide the software stack is, and of how the earlier OS topics (scheduling, file systems, memory, isolation) reappear inside it.

The 10th-edition textbook’s distributed-systems chapter makes the same connection in a few pages: a DFS under a data-parallel engine (MapReduce on the Google File System, Hadoop) and the other cluster file systems (GPFS, Lustre). Read Ch. 19.6–19.9 as the short textbook version of sections 5 and 6, and Ch. 18 as the reason EC2 can sell “a machine” without selling a specific server.

---

## 7. Lesson Summary

- Internet services split into presentation, business logic, and data. They scale out behind a load balancer, either as identical workers or as specialized ones. Homogeneous systems are easier to grow and worse for caches. Heterogeneous systems cache well and are harder to rebalance. Both hit a wall of space, power, and operations.
- Cloud computing sells elastic, API-driven, professionally hosted capacity from a shared pool, priced in coarse steps. It works because peaks are uncorrelated across customers and because bulk operation is cheaper. Virtualization makes the resources fungible; it does not remove API lock-in, data-security exposure, or distance latency.
- NIST’s 2011 definition covers elasticity, broad access, and low management effort. It is the source of the public/private/community/hybrid and IaaS/PaaS/SaaS vocabulary. The excerpt used in class does not mention price.
- At cloud scale, failure probability approaches 1. Platforms add virtualization, cluster schedulers, append-oriented distributed file systems, NoSQL and in-memory stores, and log pipelines. Hadoop and BDAS are two concrete big-data stacks built from those pieces.

---

## Quick Reference — Quizzes

1. **How many data centers, and how much floor space, in 2015?** The lecture does not answer for 2015. For **2011** it uses about **510,000** data centers and **285.5 million** square feet (datacenterknowledge.com). Treat anything beyond that as a moving estimate.
2. **Homogeneous toy shop, orders increasing.** Add more workers, workbenches, and parts — more processes, servers, and storage — **without** choosing a specialty. “More of everything.”
3. **Heterogeneous toy shop, orders increasing.** Profile which toys (request types) are arriving and what resources they need, **then** add those specific processes, servers, and storage. Idle workers of the wrong specialty do not absorb the surge.
4. **How long can homogeneous scale-out continue?** Until one manager cannot watch more resources, or the shop cannot physically hold more people and stock. Refusing to outsource makes the ceiling lower. In a data center the analogues are floor space and power, operational complexity, and insisting on your own software stack.
5. **Map the NIST excerpt onto the four requirements.** Elastic: on-demand network access, shared pool, rapid provisioning. API-based: ubiquitous availability. Professionally managed: minimal management effort. Pricing: **no phrase in the excerpt** — leave that box empty.
6. **Failure probability, `p = 0.03` per component.** Use \(1 - (1 - p)^n\). **10 components → 26%. 100 components → 95%.**
7. **Lesson review.** Open reflection. No keyed answer.

### References

- Brewer, *Lessons from Giant-Scale Services*, IEEE Internet Computing, July/August 2001. DOI: [10.1109/4236.939450](https://doi.org/10.1109/4236.939450).
- NIST SP 800-145, *The NIST Definition of Cloud Computing*, September 2011 (the lecture dates a reading of it to 25 October 2011). [csrc.nist.gov](https://csrc.nist.gov/publications/detail/sp/800-145/final).
- Silberschatz, Galvin, Gagne, *Operating System Concepts*, 10th ed., Ch. 18 and Ch. 19. Official contents: [os-book.com TOC](https://www.os-book.com/OS10/toc-dir/toc.pdf). The preface notes that Ch. 19’s DFS material now includes MapReduce on GFS, Hadoop, GPFS, and Lustre: [preface](https://www.os-book.com/OS10/preface-dir/preface.pdf).
