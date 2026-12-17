# 9. Amazon EC2 Auto Scaling

## Main Service – EC2 Auto Scaling Group (ASG)
An **Auto Scaling Group** keeps a fleet of EC2 instances at the **desired capacity** across multiple AZs, **replaces unhealthy instances automatically**, and **scales out/in** based on metrics, schedules or predictions. It launches instances from a **Launch Template**, registers them with **ELB target groups**, and applies **lifecycle hooks and rolling updates (instance refresh)**. ASG is a free service (you pay only for the resources), and it is the foundation of self-healing, elastic, immutable-infrastructure designs (also under EKS managed node groups, ECS capacity providers and Elastic Beanstalk).

---

## Entities and Sub-Entities

### 1. Auto Scaling Group and Capacity Settings
- Core settings: **Minimum, Desired and Maximum** capacity. The ASG always maintains desired within [min, max]. The group spans **multiple subnets/AZs** and balances instances evenly (**AZ rebalancing**).
- **Capacity units**: instance count by default, or **weights** (vCPU/memory units per instance type) with the mixed-instances policy. Immutable: replace instances, don't patch them in place (cattle, not pets).

### 2. Launch Template (and Version)
- Defines **what** to launch: AMI, instance type, SGs, IAM instance profile, user data, EBS mappings, IMDS options, tags (the legacy **Launch Configuration is deprecated**).
- The ASG references a template **version** (`$Latest`, `$Default` or a fixed number). **Pinning to a version** and bumping it through IaC makes rollouts auditable. A new version doesn't affect running instances until an **instance refresh** or natural replacement.

### 3. Mixed Instances Policy and Spot
- Combines **multiple instance types/families** and **On-Demand + Spot** in one ASG: `OnDemandBaseCapacity`, `OnDemandPercentageAboveBaseCapacity`, **allocation strategy** (`price-capacity-optimized` for Spot, `prioritized` for On-Demand), and **Capacity Rebalancing** (proactively replaces Spot instances that get a rebalance recommendation).
- **Attribute-based instance type selection** (specify vCPU/memory/arch ranges, and ASG picks all matching types) maximizes the Spot pools, so it improves availability and lowers cost.

### 4. Scaling Policies
- **Target tracking** (recommended): keep a metric at a target (e.g., `ASGAverageCPUUtilization` = 50%, `ALBRequestCountPerTarget` = 1000). ASG creates and manages the CloudWatch alarms and scales proportionally. **Step scaling** (alarm → step adjustments by breach size) and **Simple scaling** (single adjustment + cooldown, legacy).
- **Scheduled scaling** (cron: pre-scale for known peaks such as a 9 AM login rush or a sale) and **Predictive scaling** (ML on up to 14 days of history to **pre-provision** for cyclical traffic, with forecast-only mode to validate first).
- **Scale on a custom metric** (queue depth per instance for SQS workers: *backlog per instance* = `ApproximateNumberOfMessages / InServiceInstances`).

### 5. Warm-up, Cooldown and Metrics
- **Instance warm-up** prevents newly launched instances from being counted in the metrics until ready (it avoids over-scaling), and **cooldown** (default 300 s) is for simple scaling only. Target tracking scale-**in** is deliberately conservative (it won't scale in if it would put the metric over target).
- Metrics: `GroupDesiredCapacity`, `GroupInServiceInstances`, `GroupPendingInstances`, `GroupTerminatingInstances`, `GroupTotalInstances` (enable **group metrics collection**, 1-min granularity).

### 6. Health Checks and Self-Healing
- Types: **EC2** (status checks, default), **ELB** (target group health, recommended for web tiers), **EBS** and **VPC Lattice**. Unhealthy instances are terminated and replaced automatically.
- **Health check grace period** (default 300 s) gives a new instance time to boot before health checks count, and so it must be longer than your bootstrap time (or you get a **launch-terminate loop**). **Instance maintenance policy** (min healthy %, max healthy %) controls replacement behavior.

### 7. Load Balancer Integration
- Attach one or more **target groups** (ALB/NLB/GWLB) so that instances register on launch and **deregister (with draining/deregistration delay)** on termination, so scale-in doesn't drop connections.
- Uses the target group **health checks** when the ASG health-check type is ELB. For ECS/EKS, the orchestrator manages registration instead.

### 8. Termination Policies and Scale-in Protection
- **Default termination policy**: first rebalance across AZs (terminate in the AZ with the most instances), then choose instances with the **oldest launch template/configuration**, then those **closest to the next billing hour** (for older billing), and so on. Others: `OldestInstance`, `NewestInstance`, `AllocationStrategy`.
- **Scale-in protection** (instance-level or group-level) prevents termination during scale-in (e.g., a long-running batch job), but not health-check replacement or manual termination.

### 9. Lifecycle Hooks
- Pause an instance in **`Pending:Wait`** (before `InService`, to bootstrap, join a cluster, run config management) or **`Terminating:Wait`** (before termination, to drain, upload logs, deregister from a service registry). Notification goes to **EventBridge, SNS or SQS**.
- Configure **heartbeat timeout** (up to 48 h total) and **default result** (`CONTINUE` or `ABANDON`), and your automation completes it with `complete-lifecycle-action`. Common use: Kubernetes node drain, Consul deregistration, and keeping logs safe.

### 10. Instance Refresh (Rolling Updates)
- Replaces instances **in batches** to apply a new launch template version/AMI, with **MinHealthyPercentage** (e.g., 90%), **InstanceWarmup**, **checkpoints** (pause for validation at e.g. 20%, 50%), **auto rollback** on CloudWatch alarm, and **skip matching** (skip instances already on the desired config).
- Alternatives: blue/green with two ASGs or two target groups (CodeDeploy), and **maximum instance lifetime** (e.g., 14 days) to force regular recycling with fresh AMIs.

### 11. Warm Pools
- A pool of **pre-initialized instances** (**Stopped, Running or Hibernated**) kept beside the ASG. On scale-out, the ASG takes from the pool, which is a lot faster than a cold launch (bootstrap done in advance), and is cheaper than running instances (stopped = only EBS cost).
- Useful for apps with long boot times (large AMIs, heavy init, Windows) and for sudden spikes. Use lifecycle hooks to run init when a warm instance is launched.

### 12. Suspend/Resume Processes and Notifications
- Processes: `Launch`, `Terminate`, `HealthCheck`, `ReplaceUnhealthy`, `AZRebalance`, `AlarmNotification`, `ScheduledActions`, `AddToLoadBalancer`. Suspending (e.g., `ReplaceUnhealthy`) is useful for **debugging a sick instance** without it being killed.
- **Notifications** (SNS) for launch/terminate/fail events, and **EventBridge** events for automation. Tags can be **propagated** to instances for cost allocation.

### 13. Application Auto Scaling, Karpenter and Cluster Autoscaler (related)
- **Application Auto Scaling** scales other resources: ECS service tasks, DynamoDB capacity, Aurora replicas, Lambda provisioned concurrency, SageMaker endpoints (target tracking/scheduled).
- **EKS**: managed node groups are ASGs and are scaled by **Cluster Autoscaler** (adds nodes when pods are unschedulable, by ASG) or by **Karpenter** (groups-less, picks the best-fit instance types directly through EC2 Fleet API, faster, consolidates nodes). Details in note #10.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create an Auto Scaling Group behind an ALB from the console? Step by step.**
**A:** First create a **Launch template** (**EC2 → Launch Templates → Create**: AMI, type, SG, instance profile, IMDSv2, user data). Then **EC2 → Auto Scaling Groups → Create Auto Scaling group** → name, select the **launch template and version** → **Next**. Under **Network** select the VPC and **private subnets in 3 AZs** (Availability Zone distribution: *Balanced best effort*), optionally select **Mixed instances / instance type requirements**. **Next → Attach to an existing load balancer → choose the target group**, tick **Turn on Elastic Load Balancing health checks**, set the grace period → **Next**. Set **Desired/Min/Max** (e.g., 3/3/12), pick **Target tracking** (Average CPU 50% or `ALBRequestCountPerTarget`), add **notifications and tags** → **Create Auto Scaling group**.

**Q2. Which scaling policy do you use and how do you tune it to avoid flapping?**
**A:** **Target tracking** by default on a metric that truly reflects load (`ALBRequestCountPerTarget` for web, *queue backlog per instance* for workers, not only CPU). Set **instance warm-up** to the real boot-and-warm time so new instances aren't double-counted, keep `min` ≥ 1 per AZ, and rely on the built-in conservative scale-in. Add **scheduled actions** for known peaks and **predictive scaling** for cyclical traffic, then test with load tests (k6/Locust) and review the **Activity history** for oscillations.

**Q3. Instances keep launching and terminating in a loop. What's wrong?**
**A:** Typical causes: the **health-check grace period is shorter than the bootstrap time** (ASG kills the instance before the app is ready), the **ELB health check fails** (wrong port/path, SG from the ALB to the instance blocked, app not started), user-data failing, an AMI/IAM/KMS key permission error (the **service-linked role `AWSServiceRoleForAutoScaling` lacks KMS grant** for encrypted AMIs/EBS) or insufficient capacity/quota. Look at **ASG → Activity** tab (status message), the instance's cloud-init logs and target health reason codes. For debugging, **suspend `ReplaceUnhealthy`/`HealthCheck` processes** or set scale-in protection so the instance stays for inspection.

**Q4. How do you deploy a new AMI with zero downtime? Describe instance refresh.**
**A:** Publish a **new launch template version** with the new AMI (from Image Builder), then **ASG → Instance refresh → Start instance refresh** → set **Minimum healthy percentage 90%**, **Instance warmup** (e.g., 180 s), enable **Checkpoints** (20%, 50%) with a bake time, **Skip matching**, and **Auto rollback** tied to a CloudWatch alarm (5XX/latency). ASG replaces instances in batches while the ALB deregisters old ones with connection draining. For higher risk releases use blue/green (a second ASG + weighted target groups), and use `MaxInstanceLifetime` to keep the fleet fresh.

**Q5. How do you run Spot safely in an ASG for cost saving?**
**A:** Configure a **mixed instances policy**: `OnDemandBaseCapacity` for the critical minimum (e.g., 2), `OnDemandPercentageAboveBaseCapacity` 20–30%, **many instance types** (attribute-based selection, e.g., 4+ vCPU, 8+ GiB, `m/c/r` 5th–7th gen) across all AZs, allocation strategy **price-capacity-optimized**, and **Capacity Rebalancing** on. Make the app handle the **2-minute interruption** (drain via lifecycle hook, deregistration delay, stateless design). Monitor `GroupInServiceInstances`, Spot interruption events, and the fallback to On-Demand when Spot is not available.

**Q6. What are lifecycle hooks and give a real use case?**
**A:** They pause the instance in `Pending:Wait` or `Terminating:Wait` so your automation can act first. A real case: on **launch** the hook triggers an SSM Automation/Lambda that registers the node in the monitoring/config system and validates it before the ALB gets traffic. On **terminate**, the hook triggers **draining** (for example, `kubectl drain`, finishing queue jobs, flushing logs to S3, deregistering from Consul) before the instance dies. Create it in **ASG → Instance management → Create lifecycle hook** (transition, heartbeat timeout, default result `CONTINUE/ABANDON`, notification target EventBridge/SQS), and your code calls `complete-lifecycle-action`.

**Q7. How do you scale an SQS worker fleet properly?**
**A:** CPU is a poor signal for queue workers. Publish a **custom metric "backlog per instance"** = `ApproximateNumberOfMessagesVisible / GroupInServiceInstances` (a Lambda/CloudWatch metric math), then create a **target tracking policy** with target = acceptable backlog (processing time ÷ acceptable latency). Use **scale-in protection** while an instance is processing, or a **termination lifecycle hook** to finish the in-flight work, visibility timeout > processing time, a DLQ for poison messages, and **Spot** capacity since the work is idempotent.

**Q8. Compare Cluster Autoscaler, Karpenter and plain ASG scaling for EKS nodes.**
**A:** **Cluster Autoscaler** scales **pre-defined ASGs/node groups** when pods are Pending, so it's tied to fixed instance types per group (slower, and many node groups to manage). **Karpenter** watches unschedulable pods and **directly provisions the best-fit instance** (right size, Spot/On-Demand, Graviton) through the EC2 Fleet API without ASGs, in tens of seconds, and **consolidates/replaces** underutilized nodes to save cost, and it uses `NodePool` + `EC2NodeClass`. Product companies commonly use **Karpenter** for the workload nodes, and a small managed node group for system add-ons (Karpenter controller, CoreDNS).

**Q9. How do you handle capacity that takes too long to become ready (large AMI/heavy init)?**
**A:** Move the work from boot to build: **bake dependencies into the AMI**, pre-pull container images, keep user data minimal and use **Instance Warm Pool** (**ASG → Warm pool → Create** → pool state *Stopped*, min size, reuse on scale-in) so scale-out uses pre-initialized instances (only EBS cost while stopped). Raise the **warm-up** accordingly, use **predictive/scheduled scaling** to pre-provision before the spike, keep headroom (target 50–60% not 90%), and use fast EBS (gp3 provisioned throughput, EBS fast snapshot restore) if the volumes are large.

**Q10. How do you keep the fleet balanced and resilient during an AZ failure?**
**A:** Span **at least 3 AZs** with equal min capacity, ensure ELB health checks are on, and size the remaining AZs to handle the extra load (N+1 AZ capacity: with 3 AZs, run ≤ ~66% utilization per AZ). When an AZ fails, ASG launches replacements in healthy AZs, and the ALB with cross-zone routes there. Verify quotas (vCPU limits, EIPs, subnet IPs) in each AZ and use many instance types to avoid capacity shortage. Validate with **AWS FIS** (the *"Stop instances / disrupt AZ network"* scenario) and with Route 53/Global Accelerator for regional failover.

**Q11. How do you keep a debugging instance from being killed, and how do you remove a bad instance safely?**
**A:** To keep it: **EC2 → Auto Scaling Groups → Instance management → select the instance → Actions → Set to Standby** (removes it from service and the load balancer, and the ASG launches a replacement if needed) or enable **scale-in protection**, and then use SSM to debug and take a snapshot. To remove a bad one: **Detach** (with or without decrementing the desired capacity) or **Terminate** (ASG replaces it). Use `suspend-processes` for `ReplaceUnhealthy` only temporarily and resume afterward, and record the root cause as a runbook.

**Q12. How do you manage ASG changes as code, and what do you monitor for the SLO?**
**A:** Terraform (`aws_launch_template`, `aws_autoscaling_group` with `instance_refresh`, `mixed_instances_policy`, `warm_pool`, `lifecycle` hooks) or CloudFormation `UpdatePolicy`, with PR reviews, and tag-based cost allocation. Monitor: `GroupInServiceInstances` vs desired, scaling activity failures (**EventBridge** `EC2 Instance Launch Unsuccessful`), `UnHealthyHostCount`, scaling latency (time from alarm to InService), Spot interruption rate, quota usage, and app SLIs (availability, latency, saturation). Alert on **launch failures and capacity-limit errors**, and review the cost per request weekly.
