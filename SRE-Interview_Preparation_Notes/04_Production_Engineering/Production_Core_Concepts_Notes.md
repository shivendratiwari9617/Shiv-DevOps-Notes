# Production Engineering — Core Concepts: Revision Notes

**Scope:** Section 4 (Production Engineering) → Concepts → **Core** (8 topics). Companion files: `Production_Growing_Niche_Concepts_Notes.md`, `Production_Terms_Actions_Behaviors_Notes.md`, `Production_Design_Problems_Notes.md`.
**Format per topic:** **Say it in the interview** (spoken, first person) → **How it works** (mechanics, defaults, limits) → **Hands-on** (commands / code / config) → **Follow-ups** (spoken answers) → **Gotchas** → **Sources**.

**Verification policy**
- Facts quoted from primary sources (kernel docs, man pages, MySQL 8.4 / Redis / Kafka / etcd docs, Google SRE book, AWS Builders' Library, Meta engineering posts, outage postmortems) were fetched on 2026-12-12. Links are at the end of each topic.
- **(general knowledge)** = standard industry knowledge I did not re-verify in this session.
- Code marked *tested* was run before inclusion. Commands and config marked *composed* are built from verified flags but not executed here.
- **Not verified:** the exact adaptive-throttling formula text in the SRE book (the K=2 multiplier is verified; the formula image could not be read), the AWS "full jitter" formula text (the concept is verified), any Meta source on SEV review mechanics, Kafka's default `min.insync.replicas`, ZooKeeper session/ephemeral-node definitions, RoCE v1/v2 wording.

**A note on the role.** "Production Engineer" is a Meta job family; other companies use "SRE", "Production Systems", or "Infrastructure" for the same work. Meta's own posting (fetched 2024-05-24 version) says PEs "Own back-end services like our Hadoop data warehouses, front-end services like Messenger and Newsfeed, infrastructure components like our Memcache infrastructure", "Write and review code, develop documentation and capacity plans, and debug the hardest problems, live", and "share an on-call rotation and be an escalation contact for service incidents." Qualifications include internet service architectures (load balancing, CDN), operating MySQL, memcached, DNS and others, "7+ years of experience in UNIX and TCP/IP network fundamentals", "guerilla capacity planning", and coding in PHP, Python, C++, Java (a junior posting adds Rust). **Check the exact posting for the team you target; there are also network, hardware and fleet tracks.**

| # | Core topic |
|---|---|
| C1 | Large-scale distributed systems operations (ownership, on-call, escalation, overload) |
| C2 | Deep Linux internals and networking troubleshooting |
| C3 | Capacity, efficiency and cost at scale |
| C4 | Database operations at scale (MySQL) |
| C5 | Caches and messaging in production (Redis, Kafka) |
| C6 | Strong coding in at least one language |
| C7 | Scalability: sharding, partitioning, read replicas, consistent hashing |
| C8 | Data consistency and replication: CAP/PACELC, quorum, Raft, etcd, ZooKeeper |

---

## C1. Large-Scale Distributed Systems Operations

### Say it in the interview
"At scale, operating means owning a service end to end: I carry the pager for what I run, I write the code and the capacity plan, and I debug live. The failures that matter are rarely 'a server died'; they are **overload and feedback loops**. Google's SRE book says the most common cause of cascading failure is overload, and the fixes are the same patterns I apply everywhere: load shedding, degraded results, bounded retries with a retry budget, and deadline propagation. During incidents I follow the Incident Command model: one commander holds the overall state, the operations team is the only group changing the system, and I mitigate first and root-cause later. Afterwards every issue, big or small, gets a blameless review with owned follow-ups."

### How it works
- **Service ownership:** the team that builds a service operates it ("my service, my pager"): shared on-call rotation, escalation contact for incidents, runbooks, SLOs, capacity plan, postmortem follow-ups. (Meta posting: "share an on-call rotation and be an escalation contact for service incidents.")
- **Cascading failure (Google SRE book, ch. 22):** "A cascading failure is a failure that grows over time as a result of positive feedback." "The most common cause of cascading failures is overload." Resources that run out include CPU, memory, threads and file descriptors.
- **Mitigations (verified quotes):**
  - Load shedding "drops some proportion of load by dropping traffic as the server approaches overload conditions"; also "Serve degraded results."
  - Retries: "Always use randomized exponential backoff… Limit retries per request… Consider having a server-wide retry budget. For example, only allow 60 retries per minute in a process"; do not retry "at multiple levels".
  - **Deadline propagation:** "if server A selects a 30-second deadline, and processes the request for 7 seconds before sending an RPC to server B, the RPC from A to B will have a 23-second deadline."
  - "Load test the server's capacity limits" is called "the most important exercise."
- **Overload handling (ch. 21):**
  - Per-customer quotas so "the service only delivers error responses to misbehaving customers, while other customers remain unaffected."
  - **Adaptive throttling:** each client tracks `requests` and `accepts` over the last two minutes and "can continue to issue requests to the backend until `requests` is K times as large as `accepts`"; beyond that new requests are rejected locally with a probability. "We generally prefer the 2x multiplier." Criticality classes: CRITICAL_PLUS, CRITICAL, SHEDDABLE_PLUS, SHEDDABLE.
- **AWS on load shedding:** "keep latency low for the requests that the server decides to accept", measured as **goodput**: "the subset of the throughput that is handled without errors and with low enough latency for the client to make use of the response."
- **AWS on health checks:** shallow (liveness) vs deeper (local, dependency) checks; dependency checks "can also have false positives when there are problems with the dependency itself"; and the load balancer **fails open**: "when all servers fail health checks at the same time, the load balancer fails open, allowing traffic to all servers."
- **Incident command (ch. 14):** based on the Incident Command System; roles are command, operations, communication, planning; "The incident commander holds the high-level state… De facto, the commander holds all positions that they have not delegated"; "The operations team should be the only group modifying the system during an incident."
- **Postmortems (ch. 15):** "A blamelessly written postmortem assumes that everyone involved in an incident had good intentions and did the right thing with the information they had."
- **Case study, Meta outage of 4 Oct 2021 (Meta engineering blog):** a command during backbone maintenance "unintentionally took down all the connections in our backbone network"; the audit tool meant to stop it had a bug; DNS servers withdrew their BGP advertisements when they could not reach the data centers, so "our DNS servers became unreachable even though they were still operational"; internal tools broke with DNS; engineers had to go on site because "primary and out-of-band network access was down." Recovery was staged because "flipping our services back on all at once could potentially cause a new round of crashes due to a surge in traffic." Lessons: a safety net (audit) can itself be the failure; **out-of-band access must not depend on the thing it recovers**; restore gradually.

### Hands-on
**Adaptive client throttle** (formula from the SRE book's description; *tested* numerically):
```python
def reject_probability(requests, accepts, K=2.0):
    return max(0.0, (requests - K * accepts) / (requests + 1))

reject_probability(100, 100)  # 0.0   healthy backend: no local rejection
reject_probability(100, 40)   # ~0.198 backend rejecting a lot: client sheds ~20%
reject_probability(100, 0)    # ~0.99 backend down: client stops hammering it
```
(The book's formula is rendered as an image; K=2 is the verified part, so treat the exact expression as "standard, verify against the chapter".)

**Retry with full jitter** (*tested*):
```python
import random
def backoff(attempt, base=0.1, cap=10.0):
    return random.uniform(0, min(cap, base * 2 ** attempt))
```
AWS: jitter "adds some amount of randomness to the backoff to spread the retries around in time" so retried calls don't all land together. (The library article describes jitter in prose; the formula above is the commonly cited "full jitter" variant from AWS's separate Architecture Blog post, which I could not extract as text.)

### Follow-ups
- **"A downstream dependency is slow, not down. What happens to your service?"** "Threads and connections pile up waiting, my latency rises, my callers time out and retry, and the overload spreads upstream. I put timeouts on every call, propagate the caller's remaining deadline, cap retries with a budget, shed low-priority load, and degrade gracefully, for example serving cached data."
- **"How do you stop retries from making an outage worse?"** "Retry at one layer only, use randomized exponential backoff, and enforce a budget, like the SRE book's example of at most 60 retries per minute per process. Clients also throttle themselves adaptively, so when a backend is rejecting most requests they stop sending."
- **"What do you do first in a Sev-1?"** "Declare it, make sure there is one incident commander, and mitigate on symptoms: roll back the latest change, shift traffic, shed load. Only operators change the system; I keep a timeline. Root cause comes after service is restored. When recovering from a big outage I bring traffic back in stages, like Meta did in 2021, so the surge doesn't cause a second outage."

### Gotchas
- Health checks that call dependencies can take every instance out of rotation when a dependency blips; know the fail-open behaviour of your load balancer.
- Retrying non-idempotent calls or at several layers multiplies load.
- Recovery can trigger a new failure (thundering herd on cold caches and databases). Ramp up gradually.
- Remediation tooling that depends on the failed system (DNS, auth, network) leaves you locked out.

**Sources:** [Google SRE book: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/) · [Handling Overload](https://sre.google/sre-book/handling-overload/) · [Managing Incidents](https://sre.google/sre-book/managing-incidents/) · [Postmortem Culture](https://sre.google/sre-book/postmortem-culture/) · [AWS: load shedding](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/) · [AWS: health checks](https://aws.amazon.com/builders-library/implementing-health-checks/) · [AWS: timeouts, retries, backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · [Meta: more details about the October 4 outage](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/) · [Meta Production Engineer posting](https://www.metacareers.com/jobs/959228449078140/)

---

## C2. Deep Linux Internals and Networking Troubleshooting

### Say it in the interview
"I debug from first principles with a method rather than tool tricks. I start with the **USE method**: for every resource, check utilization, saturation, and errors; Brendan Gregg says it solves about 80% of server issues with 5% of the effort. Then I narrow with the right tool: `vmstat`, `iostat`, `ss`, `strace`, `perf`, `tcpdump`. I know the traps: Linux **load average counts tasks in uninterruptible I/O wait, not just CPU demand**, so high load with idle CPU usually means blocked I/O. A container's **memory limit is a cgroup `memory.max`**, and when it can't reclaim, the OOM killer fires inside that cgroup. **CPU limits throttle** through `cpu.max`, which shows up as latency without high CPU. And in networking, `TIME_WAIT`, `CLOSE_WAIT`, conntrack and listen-backlog problems each have a distinct signature."

### How it works (verified unless marked)

**Load average and the USE method**
- `proc_loadavg(5)`: "load average figures giving the number of jobs in the run queue (state R) or waiting for disk I/O (state D) averaged over 1, 5, and 15 minutes." Gregg: "Linux load averages track not just runnable tasks, but also tasks in the uninterruptible sleep state"; they "show the running thread (task) demand on the system as an average number of running plus waiting threads. This measures demand, which can be greater than what the system is currently processing." They are exponentially damped, so the 1-minute figure "only reaches about 0.62 by the one minute mark" after a step.
- **USE definitions:** utilization = "the average time that the resource was busy servicing work"; saturation = "the degree to which the resource has extra work which it can't service, often queued"; errors = "the count of error events". Averages can hide bursts ("100% for seconds at a time").
- **Gregg's Linux checklist:**

| Resource | Utilization | Saturation | Errors |
|---|---|---|---|
| CPU | `vmstat 1` (us+sy+st), `mpstat -P ALL 1` | `vmstat 1` r > CPU count, `perf sched latency` | (machine-check logs) |
| Memory | `free -m`, `vmstat 1` | `vmstat 1` si/so, `sar -B` pgscan, **OOM killer: `dmesg \| grep killed`** | |
| Disk | `iostat -xz 1` %util | `iostat -xnz 1` aqu-sz > 1 or high await | `smartctl`, ioerr_cnt |
| Network | `sar -n DEV 1`, `ip -s link` | `netstat -s` retransmits, overruns/dropped | `ip -s link`, `netstat -i` |

**Memory, OOM, and cgroups v2 (kernel docs)**
- `memory.max` (default `max`): hard limit; "If a cgroup's memory usage reaches this limit and can't be reduced, the OOM killer is invoked in the cgroup."
- `memory.high`: throttle limit; over it "the processes of the cgroup are throttled and put under heavy reclaim pressure. Going over the high limit never invokes the OOM killer."
- `memory.min` (hard protection) and `memory.low` (best-effort protection) shield a cgroup from reclaim.
- `memory.events`: `oom` ("usage was reached the limit and allocation was about to fail") and `oom_kill` ("number of processes belonging to this cgroup killed by any kind of OOM killer").
- `memory.oom.group`: when 1, "all tasks belonging to the cgroup… are killed together or not at all"; tasks with `oom_score_adj` -1000 are never killed; a cgroup OOM "is not going to kill any tasks outside of this cgroup".
- OOM scoring: `oom_score` "A higher score means that the process is more likely to be selected"; `oom_score_adj` ranges -1000 to +1000, added to the badness score; -1000 "is equivalent to disabling OOM-killing entirely for that task."
- `dmesg` line (kernel source `mm/oom_kill.c`): `Out of memory: Killed process 1234 (java) total-vm:…kB, anon-rss:…kB, file-rss:…kB, shmem-rss:…kB, UID:… pgtables:…kB oom_score_adj:0`; a cgroup OOM starts with `Memory cgroup out of memory`.
- **PSI** (`/proc/pressure/{cpu,memory,io}`): `some avg10=… avg60=… avg300=… total=…`; "some" = share of time at least some tasks are stalled; "full" = "all non-idle tasks are stalled… simultaneously. In this state actual CPU cycles are going to waste, and a workload that spends extended time in this state is considered to be thrashing."
- *(general knowledge)* Kubernetes translates `resources.limits.memory` to `memory.max` and `resources.limits.cpu` to `cpu.max`.

**CPU throttling**
- `cpu.max` default `max 100000`; format `$MAX $PERIOD` ("the group may consume up to $MAX in each $PERIOD duration").
- `cpu.stat` fields `nr_periods nr_throttled throttled_usec nr_bursts burst_usec`. CFS bandwidth doc: "nr_throttled: Number of times the group has been throttled/limited."
- A multithreaded service can burn its quota early in the period and then sit throttled for the remainder, so p99 latency rises while average CPU looks low. Check `nr_throttled / nr_periods`.

**THP and NUMA**
- THP: `echo always|madvise|never > /sys/kernel/mm/transparent_hugepage/enabled`; "madvise" limits huge pages to `MADV_HUGEPAGE` regions. The **defrag** knob decides stalls: "always means that an application requesting THP will stall on allocation failure and directly reclaim pages and compact memory"; `madvise` (the default) enters direct reclaim only for madvised regions. An app that maps a large region and touches 1 byte may get a 2M page instead of 4k. (Advice to disable THP for specific databases is vendor guidance, not in the kernel doc.)
- NUMA policies: **local** is the default ("starts at the node containing the cpu where the allocation takes place"); `bind` (allocation "will fail when there is not enough memory" on those nodes), `interleave` (round robin across nodes), `preferred` (falls back to other nodes "in order of increasing distance"). Inspect with `numactl --hardware`.

**TCP and sockets**
- `TIME_WAIT` lasts 60 s: `#define TCP_TIMEWAIT_LEN (60*HZ)` in `include/net/tcp.h`; a compile-time constant, not a sysctl. Purpose (RFC 9293): wait "to be sure the remote TCP peer received the acknowledgment of its connection termination request and to avoid new connections being impacted by delayed segments from previous connections."
- `ip_local_port_range` default 32768–60999 → 28,232 ephemeral ports. **Arithmetic:** with one (source IP, dest IP, dest port) tuple and 60 s TIME_WAIT, sustained new connections are limited to about 28,232 / 60 ≈ **470 per second** before ports run out.
- `tcp_tw_reuse`: 0 disable, 1 global enable, **2 loopback only; "Default: 2"** in the current docs (older kernels defaulted to 0). `tcp_max_tw_buckets`: when exceeded, time-wait sockets are destroyed immediately and a warning is printed.
- `CLOSE_WAIT` (RFC 9293): waiting for a termination request from the local user. In practice: the peer sent FIN and **your application never called `close()`**, a leak/bug signature (the practical reading is my inference from the definition).
- Backlog: `somaxconn` "Limit of socket listen() backlog… Defaults to 4096. (Was 128 before linux-5.4)"; `tcp_max_syn_backlog` is a per-listener limit on SYN_RECV requests ("Remember to also check /proc/sys/net/core/somaxconn"); `tcp_syncookies` default 1 is a fallback for SYN-queue overflow: "It MUST NOT be used to help highly loaded servers."
- Congestion control: stock kernel config defaults to **cubic** (distro-dependent); BBR is selectable with `net.ipv4.tcp_congestion_control=bbr` when built; BBR "computes the sending rate based on the delivery rate… The core algorithm does not react directly to packet losses or delays."

**conntrack**
- `nf_conntrack_max`: "Maximum number of allowed connection tracking entries"; `nf_conntrack_count`: "Number of currently allocated flow entries" at `/proc/sys/net/netfilter/nf_conntrack_count`. When full the kernel logs `nf_conntrack: table full, dropping packet` and drops new flows, so you see intermittent connection failures while the host looks idle. (Not verified: `conntrack -S` field meanings.)

**iowait and disk**
- `mpstat`: `%iowait` = "the percentage of time that the CPU or CPUs were idle during which the system had an outstanding disk I/O request." It is a share of idle time, not a direct disk-saturation metric (my inference).
- `iostat`: `await` = average time for I/O requests "including the time spent by the requests in queue and the time spent servicing them"; `aqu-sz` = average queue length; `%util`: "Device saturation occurs when this value is close to 100% for devices serving requests serially. But for devices serving requests in parallel, such as RAID arrays and modern SSDs, this number does not reflect their performance limits."

### Hands-on
**First 60 seconds on a slow host** (*composed* from the checklist):
```bash
uptime                      # load averages: demand, includes D-state
vmstat 1 5                  # r (runnable), si/so (swap), us/sy/id/wa
mpstat -P ALL 1 3           # per-CPU utilization, one hot core?
iostat -xz 1 3              # await, aqu-sz, %util per device
free -m                     # memory; page cache vs used
ss -s                       # socket summary (counts by state)
dmesg | grep -iE 'killed|oom|conntrack|error' | tail
cat /proc/pressure/{cpu,memory,io}   # PSI: who is stalled
```

**Socket and process inspection** (flags from man pages):
```bash
ss -tanp                    # TCP, all states, numeric, with processes
ss -tan state close-wait | wc -l     # CLOSE_WAIT count (app not closing)
strace -f -c -p <PID>       # -f follow threads/children, -c summary: time/calls/errors per syscall
strace -f -T -e trace=%network -p <PID>   # time in each network syscall
tcpdump -i eth0 -nn -w cap.pcap 'tcp port 443'   # capture; -n no name resolution, -w raw file
```
(`-e trace=network` without the percent sign is the deprecated spelling on current man pages; use `%network`.)

**Container memory / CPU throttle check** (cgroup v2 paths; *composed*):
```bash
cat /sys/fs/cgroup/<path>/memory.max
cat /sys/fs/cgroup/<path>/memory.events      # oom, oom_kill counters
cat /sys/fs/cgroup/<path>/cpu.max            # e.g. "200000 100000" = 2 CPUs
cat /sys/fs/cgroup/<path>/cpu.stat           # nr_periods, nr_throttled, throttled_usec
```

**Ephemeral-port / TIME_WAIT sizing** (arithmetic): 60999 − 32768 + 1 = 28,232 ports; ÷ 60 s ≈ 470 connections/s per destination tuple. Fix by connection pooling and keep-alive first; widen the range or add destination IPs second.

### Follow-ups
- **"Load average is 50 on 8 cores but CPU is 80% idle. Why?"** "On Linux load average counts uninterruptible (D) tasks as well as runnable ones, so many tasks are blocked on I/O, NFS, or a stuck device. I'd check `vmstat` b column and `iostat -xz` for await and queue size, look at `/proc/pressure/io`, and find the D-state processes. The CPU is idle because nothing is runnable."
- **"A container keeps getting OOMKilled but the app's heap looks fine."** "The limit is a cgroup `memory.max` that counts the whole cgroup, so native memory, thread stacks, mapped files, and page cache can push it over even if the heap is small. I check `memory.events` for `oom_kill`, compare usage to `memory.max`, and look at non-heap memory. `memory.high` would throttle instead of killing."
- **"p99 doubled but CPU is flat."** "I suspect CPU throttling: check `cpu.stat` `nr_throttled` against `nr_periods`. Other suspects are GC pauses, lock contention, connection-pool waits, retries, and cold caches. I'd use a flame graph and traces to confirm."
- **"Intermittent connection failures to a service; the backend is healthy."** "Check the load balancer idle timeouts, conntrack (`nf_conntrack: table full` in dmesg and count vs max), ephemeral port exhaustion from many short-lived connections (TIME_WAIT counts in `ss -s`), SYN or accept backlog overflow (`netstat -s`, `somaxconn`), and DNS."
- **"Lots of CLOSE_WAIT. Whose bug?"** "The peer closed; our application hasn't called `close()`. It's a resource leak in our code, usually an unclosed response body or a connection not returned to a pool."

### Gotchas
- Reading `%iowait` as "disk is saturated"; read `await`, `aqu-sz`, and PSI instead, and remember `%util` is misleading on SSD and RAID.
- Treating `tcp_tw_reuse`/TIME_WAIT tuning as the fix when the real problem is no connection reuse.
- Tuning sysctls from old blog posts; defaults changed (`somaxconn` was 128 before Linux 5.4, `tcp_tw_reuse` default is 2 in current docs).
- `strace` slows the traced process significantly **(general knowledge)**; avoid on hot production paths, prefer `perf` or eBPF tools.

**Sources:** [proc_loadavg(5)](https://man7.org/linux/man-pages/man5/proc_loadavg.5.html) · [Gregg: Linux load averages](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html) · [USE method](https://www.brendangregg.com/usemethod.html) · [USE Linux checklist](https://www.brendangregg.com/USEmethod/use-linux.html) · [cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) · [CFS bandwidth](https://docs.kernel.org/scheduler/sched-bwc.html) · [PSI](https://docs.kernel.org/accounting/psi.html) · [oom_score_adj(5)](https://man7.org/linux/man-pages/man5/proc_pid_oom_score_adj.5.html) · [THP](https://docs.kernel.org/admin-guide/mm/transhuge.html) · [NUMA policy](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html) · [ip-sysctl](https://docs.kernel.org/networking/ip-sysctl.html) · [nf_conntrack sysctl](https://docs.kernel.org/networking/nf_conntrack-sysctl.html) · [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html) · [strace(1)](https://man7.org/linux/man-pages/man1/strace.1.html) · [tcpdump(1)](https://www.tcpdump.org/manpages/tcpdump.1.html) · [ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html)

---

## C3. Capacity, Efficiency and Cost at Scale

### Say it in the interview
"Capacity planning is forecasting demand per region and keeping enough headroom that spikes and failures never wait on autoscaling. Meta's 2026 World Cup writeup is a good example: they pre-provisioned buffers across all serving tiers so 'spikes never had to wait on autoscaling to catch up', calling those buffers their single most effective lever. They forecast every region separately because every region peaked at the same instant, so there was no idle capacity to borrow. They also shed non-critical background load in the highest-traffic countries and load-tested over a hundred internal services beforehand. For efficiency I look at utilization targets, because latency rises sharply near saturation, and at bin-packing, right-sizing, and cost per unit of work."

### How it works
- **Meta World Cup post (verified):** "These dedicated buffers were our single most effective lever of the tournament." "Every region peaked in the same instant, so there was no idle capacity to borrow", so regions were forecast separately. Cascade prevention: "spikes at the serving layer couldn't propagate into downstream data systems." Degradation: "we shed non-critical background load in the top-traffic nations." Early warning "alerted us before we approached capacity thresholds, rather than after." They skipped the deploy freeze: "Teams shipped on their normal cadence throughout the entire event window." More than 100 internal services were load-tested and resized; WhatsApp peaked at 30M+ messages per second.
- **Process:** forecast (growth, seasonality, launches) → measure per-instance capacity with load tests → add headroom (N+1 plus spike margin) → check failure-domain loss → track forecast error → feed cost.
- **Headroom for N+1 (math):** with *n* nodes and a post-failure utilization target *u*, normal utilization must stay ≤ `u × (n−1)/n`. Example: 5 nodes, 80% post-failure target → ≤ 64% normally. 
- **Latency vs utilization (queueing, M/M/1):** response time `R = S/(1−ρ)`; at ρ = 0.5 → 2S, 0.8 → 5S, 0.9 → 10S, 0.95 → 20S. This is why target utilization for latency-sensitive tiers sits well below 100%.
- **Little's Law:** `L = λ × W` (items in system = arrival rate × time in system). Use it to size thread pools and connection pools: 2,000 req/s × 50 ms = 100 concurrent requests in flight.
- **Efficiency levers (general knowledge):** bin packing, right-sizing requests to measured usage, autoscaling and consolidation, spot/preemptible for fault-tolerant work, caching, code-level optimisation guided by profiles, reserved capacity for the steady baseline.
- **Autoscaling limits:** scale-up takes time (boot, image pull, warm-up); so buffers beat reactive scaling for known peaks (that is Meta's lesson).
- **Guerilla capacity planning** (from the Meta posting) means quick, approximate, data-driven estimates when you don't have a perfect model: measure the bottleneck, extrapolate, add margin, validate with a test.

### Hands-on
**Worked example, event capacity** (*composed*): baseline peak 40k QPS per region; event forecast 3× → 120k QPS. One instance handles 1,500 QPS at the target latency (from a load test). Needed = 120,000 / 1,500 = 80 instances. Add N+1 across 4 zones with a 75% post-failure target: normal utilization ≤ 0.75 × 3/4 = 56%, so provision 80 / 0.56 ≈ **143 instances** (round up to 144 for 36 per zone). Also check downstream limits (database connections, cache, quotas) and pre-warm.

**Pool sizing with Little's Law:** 2,000 req/s × 0.05 s = 100 in-flight; add margin, set thread pool ~150 and DB pool to match the database's connection ceiling divided across instances.

### Follow-ups
- **"How would you plan for a 10x traffic event?"** "Forecast per region, load-test to find the first bottleneck, pre-provision buffers instead of relying on autoscaling, pre-warm caches, raise quotas and limits, protect downstream systems from cascading load, define what to shed, set early-warning alerts below capacity thresholds, and run a rehearsal. Meta's approach is the model: buffers, per-region forecasts, load shedding, and a test of 100+ services."
- **"How do you decide utilization targets?"** "From the latency curve: measure latency vs load in a test, pick the point before the knee, then subtract failure headroom using `u(n−1)/n`."
- **"Cost vs reliability trade-off?"** "I express headroom as a number tied to SLOs and failure domains, then optimise elsewhere, such as right-sizing, bin-packing, and spot for tolerant work, rather than cutting protection that backs the SLO."

### Gotchas
- Assuming regions can borrow from each other during a global event.
- Planning on averages instead of peaks; ignoring downstream capacity and quotas.
- Autoscaling without scale-up lag in the model.
- A change freeze is not the only way to be safe; Meta skipped the freeze because of years of reliability work (don't copy it without that foundation).

**Sources:** [Meta: 2026 World Cup traffic and reliability](https://engineering.fb.com/2026/10/15/production-engineering/2026-world-cup-record-traffic-reliability-at-scale/) · [Meta Production Engineer posting](https://www.metacareers.com/jobs/959228449078140/) · [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/); queueing and Little's Law formulas: general knowledge.

---

## C4. Database Operations at Scale (MySQL)

### Say it in the interview
"Meta and GitHub both run MySQL at huge scale, so I think about the operational pieces: replication and how far behind replicas are, failover and what it may lose, online schema changes that don't block production, and backups that I've actually restored. Replication is asynchronous by default, so there is no guarantee an event reaches any replica; **semi-synchronous replication** makes the source wait for at least one replica to receive and log the event, but it falls back to asynchronous after a timeout (10 seconds by default), so durability is conditional. For schema changes, MySQL 8.4 does `ADD COLUMN` as `ALGORITHM=INSTANT` by default, but any online DDL still needs a brief metadata lock and can queue behind a long transaction and block everyone behind it. For large rebuilds I use `gh-ost`, which reads the binary log instead of using triggers, throttles on replica lag, and lets me postpone the cut-over. And a backup isn't real until it's restored: GitLab learned that in 2017."

### How it works (MySQL 8.4 docs; fetched via Wayback copies because dev.mysql.com blocks direct fetches)
**Replication**
- The source writes changes to the **binary log**; replicas execute the events from it: "repeating the original changes just as they were made on the source." A receiver thread writes the **relay log** and applier threads execute it; with `replica_parallel_workers = N ≥ 1` there are N appliers plus a coordinator. (Terminology: 8.4 uses *source/replica*; old *master/slave* names remain as deprecated synonyms.)
- **GTID:** "a unique identifier created and associated with each transaction committed on the server of origin… unique across all servers in a given replication topology." `gtid_mode` defaults to OFF (values OFF, OFF_PERMISSIVE, ON_PERMISSIVE, ON); `enforce_gtid_consistency` must be ON before `gtid_mode=ON`. Replicas attach with `CHANGE REPLICATION SOURCE TO … SOURCE_AUTO_POSITION=1`, so failover doesn't require computing binlog file and position by hand.
- **Semisync:** "MySQL replication by default is asynchronous… there is no guarantee that any event ever reaches any replica." Semisync: the source waits until "at least one replica has received and logged the events" (count set by `rpl_semi_sync_source_wait_for_replica_count`, default 1); it needs only acknowledgment of receipt, "not that the events have been fully executed and committed on the replica side." `rpl_semi_sync_source_timeout` "controls how long the source waits… before timing out and reverting to asynchronous replication", default **10000 ms**. After a crash and failover, "the failed source should not be reused as the replication source, and should be discarded."
- **Group Replication / InnoDB Cluster:** Group Replication "enables you to create elastic, highly-available, fault-tolerant replication topologies" in single-primary (automatic primary election) or multi-primary mode; InnoDB Cluster is an integrated HA solution of at least three server instances.
- **Lag:** `Seconds_Behind_Source` is computed from event timestamps; the manual notes it "often shows a value of 0, even if the replication receiver thread is late", is only useful "on fast networks", can be unreliable under clock changes, is NULL if the applier isn't running. Prefer a heartbeat table or tool-measured lag (gh-ost measures lag from heartbeat events it injects).

**Online schema change**
- `ADD COLUMN … ALGORITHM=INSTANT` is the **default in 8.4**, can place the column anywhere, but is not supported for `ROW_FORMAT=COMPRESSED`, `FULLTEXT` tables, or temporary tables, and can't be combined with non-instant actions in one statement. Dropping a column is also instant by default. Changing a column's data type "only supported with ALGORITHM=COPY". Extending a VARCHAR can be INPLACE with `LOCK=NONE` if the length-byte count stays the same.
- **Metadata-lock risk (quote):** "an online DDL operation may have to wait for concurrent transactions that hold metadata locks on the table to commit or rollback… In the case of a long running or inactive transaction, an online DDL operation can time out waiting for an exclusive metadata lock. Additionally, a pending exclusive metadata lock requested by an online DDL operation blocks subsequent transactions on the table." Translation: one forgotten open transaction plus an `ALTER` = a table-wide stall.
- **gh-ost** (maintained: latest release v1.1.11 on 2026-08-17): "differs from all existing tools by not using triggers… Instead, gh-ost uses the binary log stream to capture table changes, and asynchronously applies them onto the ghost table." It acts like a replica ("pretend[s] to be a replica"), can be paused, and decouples load from the primary. Flags: `--max-lag-millis` ("perhaps the most important migration throttling factor"), `--postpone-cut-over-flag-file` (cut-over waits while the file exists), `--test-on-replica` ("Issue the migration on a replica; do not modify data on master"). **pt-online-schema-change:** copies rows into a new table and "creates triggers on the original table"; won't work if triggers already exist; finishes with an atomic `RENAME TABLE`.

**Failover and HA at scale**
- **GitHub** (orchestrator + Consul + GLB): semisync timeout set to 500 ms ("perfect semi-sync behavior (no fallback to asynchronous replication)"); failover outage "between 10 and 13 seconds… up to 20 seconds… up to 25 seconds in extreme cases"; lossless failover "expected (though not strictly enforced)."
- **Meta** replaces semisync with **MySQL Raft** (`kuduraft`, based on Apache Kudu's Raft): "a Raft consensus engine that was integrated with MySQL to build a replicated state machine"; the Raft log *is* the binlog.
- **orchestrator:** `openark/orchestrator` is **archived**; the README points to the Percona fork (`percona/orchestrator`, active as of 2026-12-09). Treat tooling choice as part of due diligence.

**Backups**
- **PITR (MySQL):** "recovery of data changes up to a given point in time", done by restoring a full backup then replaying changes from the binary log. **PostgreSQL** equivalent: file-system backup plus replay of archived WAL.
- **GitLab 2017 postmortem:** about 300 GB of production data removed; "the process of both finding and using backups failed completely." The pg_dump job's "S3 bucket was empty" (it used pg_dump 9.2 against a Postgres 9.6 database and errored); failure emails were rejected because DMARC wasn't enabled: "we were never aware of the backups failing, until it was too late." Replication "was broken" and was meant for failover, not DR. LVM snapshots were "not really meant to be used for disaster recovery" but were the only usable source (a staging snapshot 6 hours old). Root issue: "there was no ownership, as a result nobody was responsible for testing this procedure." (I did not verify the commonly repeated "five backup methods, none working" phrasing in the post.)

### Hands-on
**Replication health and GTID setup** (syntax from the 8.4 manual; field names *composed*):
```sql
SHOW REPLICA STATUS\G
-- look at: Replica_IO_Running, Replica_SQL_Running, Seconds_Behind_Source, Auto_Position

CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='db-primary', SOURCE_USER='repl', SOURCE_PASSWORD='***',
  SOURCE_AUTO_POSITION=1;
START REPLICA;
```
**Instant column add vs risky change:**
```sql
ALTER TABLE orders ADD COLUMN note VARCHAR(100), ALGORITHM=INSTANT;   -- metadata-only
-- Before ANY online DDL, look for long transactions that hold metadata locks:
SELECT trx_id, trx_started, trx_mysql_thread_id FROM information_schema.innodb_trx ORDER BY trx_started;
```
**gh-ost invocation shape** (verified flags in bold in the doc; the rest *composed*, check `gh-ost --help`):
```bash
gh-ost --host=replica1 --database=shop --table=orders \
  --alter="ADD INDEX idx_created (created_at)" \
  --max-lag-millis=1500 \
  --postpone-cut-over-flag-file=/tmp/ghost.postpone \
  --test-on-replica        # first rehearse on a replica; then run with --execute
```
Delete `/tmp/ghost.postpone` when ready to cut over.

**Backup discipline checklist:** full backup + binlog/WAL archive; automated restore test on a schedule that reports restore time and verifies row counts/checksums; alert on backup failure through an independent channel; named owner; RPO/RTO measured, not assumed.

### Follow-ups
- **"Primary dies and the semisync replica is the only one with the data. What do you do?"** "I promote the replica that has the most complete relay log; with GTIDs, `SOURCE_AUTO_POSITION` lets other replicas re-point without hand-computing positions. The old primary must not be reused as a source without rebuilding, because it may hold transactions the replicas don't. I measure the data-loss window and report it."
- **"How do you add an index to a 2 TB table with no downtime?"** "Use gh-ost (triggerless, throttles on lag, postponable cut-over). I rehearse with `--test-on-replica`, set a max-lag, check for long-running transactions before cut-over, and watch replica lag and primary load during the copy."
- **"Why can an instant `ADD COLUMN` still hurt?"** "It needs a brief exclusive metadata lock. If a long or idle transaction holds a metadata lock, the `ALTER` waits, and then it blocks every later transaction on that table. I check for long transactions first and set a lock wait timeout."
- **"How do you prove backups work?"** "I restore them on a schedule into a scratch environment, verify data, measure restore time against RTO, and alert on failure through a separate channel. GitLab's 2017 incident is the cautionary tale."

### Gotchas
- Assuming semisync means no data loss; it falls back to async on timeout (default 10 s) unless you tune it, and it only guarantees receipt, not apply.
- `Seconds_Behind_Source = 0` doesn't mean caught up.
- Reusing a crashed source as a replica without rebuilding.
- Running DDL during peak or with long transactions open.
- Using `master/slave` names in new docs; 8.4 deprecates them.

**Sources:** [MySQL 8.4: replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html) · [GTID concepts](https://dev.mysql.com/doc/refman/8.4/en/replication-gtids-concepts.html) · [Semisync](https://dev.mysql.com/doc/refman/8.4/en/replication-semisync.html) · [Online DDL operations](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html) · [PITR](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html) · [gh-ost](https://github.com/github/gh-ost) · [Percona pt-osc](https://docs.percona.com/percona-toolkit/pt-online-schema-change.html) · [GitHub MySQL HA](https://github.blog/engineering/infrastructure/mysql-high-availability-at-github/) · [Meta MySQL Raft](https://engineering.fb.com/2023/05/16/data-infrastructure/mysql-raft-meta/) · [PostgreSQL continuous archiving](https://www.postgresql.org/docs/current/continuous-archiving.html) · [GitLab 2017 postmortem](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)

---

## C5. Caches and Messaging in Production (Redis, Kafka)

### Say it in the interview
"For caches, I care about what happens when they fail or evict: Redis replication is asynchronous by default, so acknowledged writes can be lost on failover, and Redis Cluster explicitly does not guarantee strong consistency. I pick the persistence mode by the loss I can tolerate, RDB snapshots or AOF with `everysec`, which can lose a second of writes. For Kafka, durability is a joint setting: `acks=all` plus a topic `replication.factor=3` and `min.insync.replicas=2` means a write succeeds only if two replicas have it, and with unclean leader election off, a lagging replica can't become leader and lose data. Ordering is guaranteed only within a partition, so the partition key defines what's ordered. And 'exactly-once' means idempotent producers and transactions inside Kafka; anything with external side effects still needs idempotent consumers."

### How it works (official docs)

**Redis**
- **Persistence:** "RDB persistence performs point-in-time snapshots of your dataset at specified intervals. AOF persistence logs every write operation received by the server." `appendfsync always`: "Very very slow, very safe."; `everysec` (the default): "you may lose 1 second of data if there is a disaster."; `no`: "Normally Linux will flush data every 30 seconds."
- **Replication:** "Redis uses by default asynchronous replication." Replicas resync with `PSYNC` using replication ID and offset; if the backlog is insufficient, a full resync happens. `WAIT` "does not turn a set of Redis instances into a CP system with strong consistency: acknowledged writes can still be lost during a failover."
- **Sentinel:** monitoring, notification and automatic failover ("a replica is promoted to master").
- **Cluster:** "The cluster's key space is split into 16384 slots", `HASH_SLOT = CRC16(key) mod 16384`; **hash tags**: "If the key contains a '{...}' pattern only the substring between { and } is hashed", used to co-locate keys for multi-key operations. "Redis Cluster does not guarantee strong consistency… it is possible that Redis Cluster will lose writes that were acknowledged by the system to the client." Loss windows are larger for clients in a minority partition.
- **Eviction** (`maxmemory-policy`): noeviction, allkeys-lru, allkeys-lfu, allkeys-random, volatile-lru, volatile-lfu, volatile-random, volatile-ttl (the latest docs add `-lrm` variants). "allkeys-lru is a good default option if you have no reason to prefer any others." "The volatile-xxx policies behave like noeviction if no keys have an associated expiration."
- **Execution model:** "Redis is, mostly, a single-threaded server from the POV of commands execution (actually modern versions of Redis use threads for different things)." So one slow command (large `KEYS`, huge `SMEMBERS`) blocks everyone; `redis-cli --bigkeys` exists to find big keys. (Hot-key guidance: not verified.)
- **Licensing (status as of the docs fetched):** from Redis 7.4 dual-licensed RSALv2/SSPLv1 (no longer BSD); Redis 8 added AGPLv3 as an option; the **Valkey** fork under the Linux Foundation keeps BSD 3-clause (Valkey 9.2.2 listed Dec 9, 2026). Check your company's license policy.

**Kafka** (docs section for the current line; ZooKeeper mode removed from 4.0)
- **Replication/ISR:** "A message is considered committed only when all replicas in the in-sync replicas (ISR) for that partition have applied it to their log"; a follower that lags beyond `replica.lag.time.max.ms` leaves the ISR.
- **Producer `acks`:** 0 (no wait), 1 (leader only), `all` ("the leader will wait for the full set of in-sync replicas to acknowledge the record… the strongest available guarantee"); the default is `all`.
- **`min.insync.replicas`:** "minimum number of in-sync replicas (including the leader) required for a write to succeed when a producer sets acks to 'all'." If the ISR is smaller, "the producer will raise an exception (either NotEnoughReplicas or NotEnoughReplicasAfterAppend)." With RF=3 and a full ISR, all three still acknowledge an `acks=all` write.
- **`unclean.leader.election.enable`:** default **false**; enabling lets an out-of-ISR replica become leader "as a last resort, even though doing so may result in data loss."
- **Ordering:** "Kafka guarantees that any consumer of a given topic-partition will always read that partition's events in exactly the same order as they were written." Same key → same partition. Ordering is **per partition**, not per topic.
- **Consumer groups:** default assignors `[RangeAssignor, CooperativeStickyAssignor]` (cooperative rebalancing avoids stop-the-world); static membership via `group.instance.id`; the KIP-848 consumer protocol is GA and enabled on the server since Kafka 4.0 ("no longer relies on a global synchronization barrier").
- **Retention vs compaction:** `cleanup.policy=delete` (time/size) vs compaction, which "will always retain at least the last known value for each message key".
- **Exactly-once:** idempotent producer (broker assigns a producer ID and deduplicates by sequence number; `enable.idempotence` requires `acks=all`, `retries>0`, `max.in.flight.requests.per.connection<=5`, and is on by default if there are no conflicting settings); transactions write atomically to multiple partitions.
- **No built-in DLQ in Kafka core.** Kafka Connect has `errors.deadletterqueue.topic.name` for sink connectors; blank by default ("no messages are to be recorded in the DLQ").
- **KRaft:** "Kafka 4.0 only supports KRaft mode - ZooKeeper mode has been removed."

### Hands-on
**Durable Kafka write path** (settings verified by docs; file layout *composed*):
```properties
# topic
replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false     # default false; keep it false for durability
# producer
acks=all
enable.idempotence=true
```
Failure arithmetic: RF=3, `min.insync.replicas=2`, `acks=all` → tolerates **1** broker down for both reads and writes; if two replicas are lost the ISR drops below 2, producers get `NotEnoughReplicas`, and writes stop rather than risk silent loss. That is the intended trade: **availability for durability**.

**Redis config picks** (*composed* from verified options):
```conf
appendonly yes
appendfsync everysec          # may lose ~1 second on disaster
maxmemory 8gb
maxmemory-policy allkeys-lru  # docs' suggested default when unsure
```
**Cache stampede defence** (general knowledge): single-flight per key, jittered TTLs, serve stale while revalidating, probabilistic early refresh.

### Follow-ups
- **"Is Redis durable enough to be a primary store?"** "Not by default. Replication is asynchronous and acknowledged writes can be lost during failover, and AOF `everysec` can lose about a second of writes. For a cache that's fine. For a primary store I'd use `appendfsync always` at a latency cost or a different store, and design for loss."
- **"Explain Kafka's durability knobs together."** "`acks=all` makes the leader wait for the ISR, `min.insync.replicas` sets the minimum ISR size for a write to succeed, and `unclean.leader.election.enable=false` prevents a stale replica from becoming leader. With RF=3 and min ISR 2, one broker can fail without losing writes or availability; two failures stop writes instead of losing data."
- **"Messages are processed out of order. Why?"** "Ordering is only guaranteed within a partition, so related events need the same key. Retries with multiple in-flight requests can reorder unless the idempotent producer is on, which bounds in-flight to 5 and preserves order."
- **"How do you get exactly-once?"** "Inside Kafka: idempotent producers and transactions. Across systems: make the consumer's effect idempotent, for example dedupe by event ID in the database write, since end-to-end exactly-once with external side effects isn't something the broker can give you."
- **"What breaks consumers during rebalances?"** "Stop-the-world rebalances pause the whole group. I use cooperative sticky assignment or the new KIP-848 protocol, static membership for restarts, and keep processing time per poll bounded."

### Gotchas
- Treating `acks=all` alone as durable: without `min.insync.replicas`, a one-replica ISR still acknowledges.
- A hot key defeats partitioning/slot sharding; Redis Cluster multi-key operations need hash tags.
- `volatile-*` eviction with no TTLs behaves like `noeviction` and starts failing writes.
- A "DLQ" for Kafka consumers is something you build (a retry/dead topic), not a broker feature.
- Using a large single Redis command in a single-threaded server.

**Sources:** [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) · [Redis replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) · [Redis cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) · [Redis eviction](https://redis.io/docs/latest/develop/reference/eviction/) · [Redis licensing blog](https://redis.io/blog/redis-adopts-dual-source-available-licensing) · [Kafka documentation](https://kafka.apache.org/documentation/) · [Kafka design](https://kafka.apache.org/documentation/#design)

---

## C6. Strong Coding in At Least One Language

### Say it in the interview
"Production engineering is software engineering applied to operations, so I write real code: tools that remove manual work, services, and parsers for the data I debug with. Meta's own description says engineers write and review code and 'debug the hardest problems, live'. I pick the language that fits the job, Python for tooling and glue, Go or C++ or Java for services, and I write it like production code: tests, error handling, bounded memory, and clear complexity. In a coding interview I clarify input size, state the approach and complexity, handle edge cases like malformed lines, and test with examples."

### How it works
- **What's asked (verified from postings):** Meta's posting lists development languages PHP, Python, C++, Java; a junior posting says "4+ years experience coding in higher-level languages (e.g. PHP, Python, C++, Rust or Java)". Expect algorithms and data-structure questions plus operations-flavoured coding (log analysis, concurrency, API clients, simple servers). The round structure itself is **not** published in the postings: general knowledge.
- **Habits that read as senior:** streaming over large inputs (bounded memory), correct complexity (O(n log k) top-K with a heap), robust parsing (regex or a real parser, skip malformed lines), idempotent and retry-safe operations, timeouts on I/O, tests, and clear naming.
- **Common production-flavoured problems (general knowledge):** top-K from a huge log, rate limiter (token bucket), LRU cache, consistent hashing, retry with backoff, concurrent fetch with a worker pool, merge intervals, sliding-window counters, parse and aggregate metrics.

### Hands-on (all *tested*)
**1) Top-K error IPs from a 50 GB access log, streaming** — memory is O(unique IPs), time O(n + m log k):
```python
import heapq, re
from collections import Counter

LINE = re.compile(r'^(\S+) \S+ \S+ \[[^\]]+\] "[^"]*" (\d{3}) ')

def top_errors(lines, k=3):
    c = Counter()
    for line in lines:                      # iterate lazily: pass an open file, not f.readlines()
        m = LINE.match(line)
        if m and m.group(2).startswith("5"):
            c[m.group(1)] += 1
    return heapq.nlargest(k, c.items(), key=lambda kv: kv[1])
```
Tested output on sample data: `[('1.1.1.1', 5), ('2.2.2.2', 3), ('4.4.4.4', 1)]`; malformed lines are skipped; empty input returns `[]`. (My first version split on spaces and silently returned nothing, because the timestamp is one or two tokens depending on the timezone. Parse with a regex, and **test with a real-format line**.) If the number of distinct IPs is too large for memory, use a count-min sketch or partition by hash of IP into files and process each.

**2) Consistent hashing with virtual nodes**:
```python
import bisect, hashlib

class Ring:
    def __init__(self, nodes, vnodes=100):
        self.ring = sorted((self._h(f"{n}#{i}"), n) for n in nodes for i in range(vnodes))
        self.keys = [h for h, _ in self.ring]

    @staticmethod
    def _h(s):
        return int(hashlib.md5(s.encode()).hexdigest(), 16)

    def get(self, key):
        i = bisect.bisect(self.keys, self._h(key)) % len(self.keys)
        return self.ring[i][1]
```
Measured on 20,000 keys: adding a 5th node moved **20.7%** of keys (ideal 20%), versus **80.1%** with `hash(key) % N`. That's the whole point of consistent hashing.

**3) Retry with full jitter** and **4) adaptive throttle**: see C1.

### Follow-ups
- **"Your solution reads the whole file into memory. Fix it."** "Iterate the file object lazily, keep only a counter per IP; if distinct keys are too many, shard by hash into temporary files or use an approximate structure, and use a heap of size k for the top-K."
- **"How do you test this?"** "Unit tests with real-format lines, malformed lines, empty input, and ties; a property check that output is sorted and ≤ k; and a performance test on a generated large file."
- **"Which language would you use for a latency-critical proxy vs an ops tool?"** "Compiled languages like C++, Go, or Rust for latency-critical, concurrent services; Python for glue and tooling where development speed matters. Meta's own listing includes PHP, Python, C++, Java, and Rust for different roles."

### Gotchas
- Splitting log lines on whitespace; use a regex or proper parser and test with real data.
- Unbounded memory growth and O(n²) behaviour on large inputs.
- No timeouts or retry limits in tools that call production systems.

**Sources:** [Meta Production Engineer posting](https://www.metacareers.com/jobs/959228449078140/); code in this section was run before inclusion.

---

## C7. Scalability: Sharding, Partitioning, Read Replicas, Consistent Hashing

### Say it in the interview
"I scale reads with replicas and caches and scale writes by sharding, and each comes with an operational cost. Read replicas are asynchronous, so reads can be stale and I must route read-your-writes traffic to the primary. For sharding the key question is the shard key and how data rebalances: hash mod N reshuffles about 80% of keys when going from 4 to 5 nodes, whereas **consistent hashing** with virtual nodes moves only about 1/N, which I measured at 20.7% in a quick test. The other big risks are **hot keys and hot partitions**, where one key gets a disproportionate share of traffic and no amount of adding shards helps unless I split or cache that key."

### How it works
- **Consistent hashing (verified):** Karger et al. 1997: "a consistent hash function is one which changes minimally as the range of the function changes." Dynamo (SOSP 2007): "the output range of a hash function is treated as a fixed circular space or ring"; **virtual nodes**: "each node can be responsible for more than one virtual node… when a new node is added… it is assigned multiple positions (tokens) in the ring", and virtual nodes help spread load evenly when a node becomes unavailable.
- **Redis Cluster slots:** 16384 hash slots, `CRC16(key) mod 16384`, slots assigned to nodes and moved to rebalance; hash tags co-locate related keys.
- **Katran (Meta's L4 load balancer):** "uses an extended version of the Maglev hash to select the backend server"; a consistent hash on the 5-tuple "removes the need for any state synchronization across multiple L4LBs."
- **Strategies (general knowledge):** range sharding (good for scans, risk of hot ranges, e.g. monotonic keys), hash sharding (even spread, no range scans), directory/lookup sharding (flexible, lookup service is a dependency), geo sharding (latency/regulation).
- **Rebalancing:** fixed number of logical shards much larger than nodes (move whole shards), or consistent hashing with vnodes; throttle data movement; keep old and new routing during migration.
- **Read replicas:** asynchronous replication means staleness; use replication lag-aware routing; send read-after-write to the primary or use session stickiness.
- **Hot keys / hot partitions / fan-out (general knowledge):** detect by per-key/partition metrics; mitigate with local caching, key splitting (`key#0..N`), request coalescing, rate limits, or dedicated capacity; for fan-out systems (one write → many reads or timelines), choose fan-out-on-write vs on-read per workload and special-case celebrity accounts.
- **Cross-shard operations:** avoid; if unavoidable, use a saga or two-phase approaches knowing the cost; design the shard key so most operations stay within one shard.

### Hands-on
Ring implementation and measurement: see C6 (*tested*; 20.7% vs 80.1% moved).

**Hot key mitigation sketch** (*composed*): reads of `trending:v1` at 500k QPS → local in-process cache with 1 s TTL and jitter, plus single-flight refresh → backend sees roughly (instances × 1/TTL) requests per second instead of 500k.

### Follow-ups
- **"Why not `hash(key) % N`?"** "Changing N remaps almost every key; adding one node to four moved 80% of keys in my test. Consistent hashing with virtual nodes moves about 1/N and spreads the moved keys over all nodes."
- **"What is a hot partition and how do you fix it?"** "One partition receives disproportionate traffic, so it saturates while others idle. Fixes: cache the hot key, split it across sub-keys, add rate limits, change the shard key, or give it dedicated capacity."
- **"How do you add a shard with no downtime?"** "Dual-write or replicate to the new shard, verify, switch reads then writes in steps, and keep the ability to roll back."

### Gotchas
- A shard key that correlates with time or a popular entity creates hot spots.
- Cross-shard joins and transactions silently kill scalability.
- Resharding without throttling saturates the cluster.

**Sources:** [Karger et al. 1997](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf) · [Dynamo paper](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) · [Redis cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) · [Meta: Katran](https://engineering.fb.com/2018/05/22/open-source/open-sourcing-katran-a-scalable-network-load-balancer/)

---

## C8. Data Consistency and Replication: CAP/PACELC, Quorum, Leader Election, etcd/ZooKeeper

### Say it in the interview
"CAP says that in a network with partitions a system can't guarantee both consistency and availability, but it says nothing about normal operation. **PACELC** completes it: if there's a partition, trade availability against consistency; **else**, trade latency against consistency, which is the trade-off you pay every day. For coordination I use Raft-based stores like etcd: a write needs a **quorum**, `⌊n/2⌋+1`, so a 3-node cluster tolerates one failure and a 5-node cluster two, and an even size adds cost without extra tolerance. Raft elects a leader with randomized timeouts, replicates a log, and keeps safety guarantees such as 'no two servers apply different entries at the same index'. In production I watch etcd's storage quota, because hitting it puts the whole cluster into a read-and-delete-only maintenance mode."

### How it works (verified)
- **CAP** (Gilbert and Lynch's proof): "in a network subject to communication failures, it is impossible for any web service to implement an atomic read/write shared memory that guarantees a response to every request." (The popular "pick any two" phrasing: not verified from the paper text.)
- **PACELC** (Abadi, IEEE Computer, 2012): "if there is a partition (P), how does the system trade off availability and consistency (A and C); else (E), when the system is running normally in the absence of partitions, how does the system trade off latency (L) and consistency (C)?" "The latency/consistency tradeoff (ELC) only applies to systems that replicate data." Examples from the paper: PNUTS is PC/EL, VoltDB/H-Store and Megastore are PC/EC, MongoDB is PA/EC.
- **Raft** (Ongaro and Ousterhout): "Raft separates the key elements of consensus, such as leader election, log replication, and safety." "Raft uses randomized election timeouts to ensure that split votes are rare and that they are resolved quickly" (chosen from an interval such as 150–300 ms). Safety properties: Election Safety, Leader Append-Only, Log Matching, Leader Completeness, State Machine Safety ("if a server has applied a log entry at a given index to its state machine, no other server will ever apply a different log entry for the same index"). Membership changes use overlapping majorities.
- **etcd (docs):** "An etcd cluster needs a majority of nodes, a quorum, to agree on updates… For a cluster with n members, quorum is (n/2)+1." Failure tolerance:

| Members | Quorum | Tolerates |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

  "An odd-size cluster tolerates the same number of failures as an even-size cluster but with fewer nodes"; adding a member to make the size even "doesn't buy additional fault tolerance." Practical size: "no more than seven nodes" (Chubby suggests five); larger clusters hurt write performance.
- **etcd storage:** "The default storage size limit is 2 GiB, configurable with `--quota-backend-bytes`. 8 GiB is a suggested maximum." If the quota is exceeded, "etcd raises a cluster-wide alarm that puts the cluster into a maintenance mode which only accepts key reads and deletes" (alarm `NOSPACE`, error `mvcc: database space exceeded`). Recovery: compact (`etcdctl compact <rev>`), defragment (`etcdctl defrag`), then disarm the alarm. Compaction leaves gaps; "deleting application data does not reclaim the space on disk" until defrag, which is done per member to avoid cluster-wide latency spikes.
- **ZooKeeper (docs):** "a distributed, open-source coordination service" providing primitives for "synchronization, configuration maintenance, and groups and naming"; a hierarchy of znodes; "As long as a majority of the servers are available, the ZooKeeper service will be available." (Ephemeral nodes/sessions and leader election are the standard use; the definitions were not captured in my fetch.)
- **Leader election and fencing (general knowledge):** elect with a lease in a consensus store; a paused old leader may still think it's leader, so use **fencing tokens** (monotonically increasing numbers checked by the resource) to reject stale writers. Split brain = two leaders both accepting writes.
- **Kubernetes tie-in (general knowledge):** etcd holds cluster state; slow disks (fsync latency) cause leader churn and API slowness.

### Hands-on
**Quorum arithmetic:** 5 members, quorum 3, tolerates 2 failures. If a network partition splits 3 and 2, the 3-side keeps a leader and serves writes; the 2-side cannot reach quorum and stops accepting writes (consistency over availability, i.e. CP in the partition case).

**etcd NOSPACE recovery** (verbs from the docs; command shapes *composed*):
```bash
etcdctl endpoint status -w table          # DB size per member
etcdctl alarm list                        # shows NOSPACE
rev=$(etcdctl endpoint status -w json | jq '.[0].Status.header.revision')   # composed
etcdctl compact "$rev"
etcdctl defrag                            # per member, one at a time
etcdctl alarm disarm
```
Prevent it: monitor DB size vs quota, auto-compaction, limit large objects and event churn.

### Follow-ups
- **"Explain CAP vs PACELC."** "CAP is only about behaviour during a partition. PACELC adds that even without a partition, replicated systems trade latency for consistency, which is the more common choice day to day. For example Megastore is PC/EC, while PNUTS is PC/EL."
- **"Why odd cluster sizes?"** "Quorum is `⌊n/2⌋+1`. Four members need 3 and tolerate 1, the same as three members, so the fourth adds cost and write latency, not tolerance."
- **"How do you prevent two leaders after a long GC pause?"** "Leases plus fencing tokens: every leader gets a monotonically increasing token, and the storage layer rejects writes with an older token."
- **"What happens if etcd runs out of space?"** "A NOSPACE alarm puts the cluster in maintenance mode that only accepts reads and deletes. I compact, defragment member by member, and disarm the alarm; the long-term fix is monitoring size against the quota and controlling write volume."

### Gotchas
- Saying "CAP: pick two" without noting P isn't optional on a network.
- Even-sized consensus clusters, or spanning high-latency regions with one Raft group (write latency = cross-region RTT).
- Forgetting defrag after compaction; running defrag on all members at once.
- Assuming a lock lease prevents a stale holder from writing without fencing.

**Sources:** [Gilbert and Lynch](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf) · [Abadi PACELC](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf) · [Raft paper](https://raft.github.io/raft.pdf) · [etcd FAQ](https://etcd.io/docs/latest/faq/) · [etcd limits](https://etcd.io/docs/latest/dev-guide/limit/) · [etcd maintenance](https://etcd.io/docs/latest/op-guide/maintenance/) · [ZooKeeper overview](https://zookeeper.apache.org/doc/r3.9.3/zookeeperOver.html)
