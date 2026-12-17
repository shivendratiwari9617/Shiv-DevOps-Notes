# 12. Amazon ECS and AWS Fargate

## Main Service – Amazon ECS (Elastic Container Service) with Fargate
ECS is AWS's **native, fully managed container orchestrator** (a proprietary control plane with no Kubernetes to operate, and no control-plane charge). You define **task definitions**, and ECS **schedules tasks/services** onto **Fargate (serverless, per-task microVM)** or onto **EC2 container instances** that you manage via capacity providers. It integrates deeply with **ALB/NLB, IAM task roles, CloudWatch, Secrets Manager, ECR, Cloud Map, EFS and CodeDeploy**. It is chosen for lower operational overhead compared with EKS, when you don't need the Kubernetes ecosystem or portability.

---

## Entities and Sub-Entities

### 1. Cluster
- A **logical grouping of tasks/services and capacity** (Fargate and/or EC2 capacity providers). It is regional, has no cost by itself, and offers settings such as **Container Insights** and **ECS Exec logging**/encryption, default **Service Connect namespace**.
- Use clusters to separate environments or teams (e.g., `prod-apps`), and the IAM/tagging boundary is typically the account, not the cluster.

### 2. Task Definition
- A **versioned (family:revision) blueprint** in JSON: one or more **container definitions** (image, CPU/memory, ports, env vars, secrets, command, healthCheck, logConfiguration, dependsOn, `essential` flag, `stopTimeout`), **network mode**, **task-level CPU/memory** (required for Fargate), volumes, **task role** and **execution role**, runtime platform (Linux/Windows, **x86_64/ARM64**), and **ephemeral storage** (Fargate 20–200 GiB).
- Revisions are **immutable**, so any change = new revision. Deployments reference `family:revision`. Use **sidecar containers** (log router, proxy, agent) within the same task (same network namespace).

### 3. Task and Container Lifecycle
- A **task** is a running instance of a task definition (one or more containers that share a lifecycle and network). Run it **standalone** (`RunTask` for batch/one-off, scheduled) or as part of a **service** (long-running).
- Lifecycle: `PROVISIONING → PENDING → ACTIVATING → RUNNING → DEACTIVATING → STOPPING → DEPROVISIONING → STOPPED`. The **stoppedReason** and container exit code in the task details explain failures. When an **essential** container stops, the whole task stops.

### 4. Task Role vs Task Execution Role
- **Task execution role**: used by the **ECS agent/Fargate** to pull the image from ECR, send logs to CloudWatch, and **fetch secrets** from Secrets Manager/SSM (`AmazonECSTaskExecutionRolePolicy` plus secret/KMS permissions).
- **Task role**: assumed by **your application code** (via the container credentials endpoint) for AWS API calls (S3, DynamoDB, SQS). Keep it least-privilege per service. Mixing these two is a very common interview trap.

### 5. Service
- Maintains a **desired count** of tasks, replaces failed ones (self-healing), and integrates with **load balancers (target groups)**, service discovery and autoscaling. Types: **REPLICA** (N copies) and **DAEMON** (one per container instance, EC2 only).
- Key settings: **deployment configuration** (`minimumHealthyPercent`, `maximumPercent`), **health check grace period** (for ALB), **deployment circuit breaker with automatic rollback**, **placement strategy/constraints** (EC2), **enable ECS managed tags**, **propagate tags**, **execute command** (ECS Exec).

### 6. Deployment Types
- **Rolling update** (ECS native): new tasks are started and old tasks stopped according to min/max percent, with the **circuit breaker** (roll back after repeated task launch failures) and **CloudWatch alarm-based rollback**.
- **Blue/green**: native ECS blue/green (weighted target-group switching with test listener and bake time) or **AWS CodeDeploy** (appspec, canary/linear/all-at-once traffic shifting with lifecycle hooks and automatic rollback). **External** controller for third-party tools.

### 7. Capacity Providers and Launch Types
- **Fargate** (serverless, no instances to manage, per-second billing on vCPU/memory/storage), **Fargate Spot** (up to ~70% cheaper, interruptible with a SIGTERM and a 2-minute warning), and **EC2 Auto Scaling Group capacity providers** (you manage the instances, with **managed scaling** and **managed termination protection**).
- A **capacity provider strategy** sets `base` and `weight` (e.g., base 2 on FARGATE, then weight 1:3 FARGATE vs FARGATE_SPOT) per service/cluster. Choose **EC2** for GPUs, large/special instance types, cost-optimized steady load (Savings Plans), daemon tasks and privileged access, and **Fargate** for simplicity.

### 8. Networking Modes
- **`awsvpc`** (required for Fargate, recommended for EC2): **each task gets its own ENI, private IP and security group**, giving task-level isolation and VPC-native networking. **`bridge`** (Docker NAT, dynamic host ports) and **`host`** are for EC2 only.
- Fargate tasks in **private subnets** need a route to ECR/CloudWatch/Secrets (**NAT or VPC endpoints**: `ecr.api`, `ecr.dkr`, `s3` gateway, `logs`, `secretsmanager`/`ssm`), otherwise you get `CannotPullContainerError` or `ResourceInitializationError`. Subnet IP capacity limits task counts (one IP per task).

### 9. Load Balancing and Service Discovery
- Register tasks to an **ALB/NLB target group** (target type **`ip`** for awsvpc) with a container name and port. ALB supports **dynamic port mapping** in bridge mode and **multiple target groups** per service.
- **Service discovery** with **AWS Cloud Map** (DNS A/SRV records auto-registered per task) and **ECS Service Connect** (short service names like `http://orders:8080` across services, with a managed Envoy proxy sidecar providing **retries, outlier detection, connection draining, and metrics/traffic telemetry**, with no extra mesh to run).

### 10. Service Auto Scaling
- Uses **Application Auto Scaling** on the service's `DesiredCount`: **target tracking** (`ECSServiceAverageCPUUtilization`, `ECSServiceAverageMemoryUtilization`, `ALBRequestCountPerTarget`), **step scaling**, **scheduled scaling**, and custom metrics (SQS backlog per task).
- **Two layers**: task scaling (service) and, for EC2, **capacity** scaling (ASG capacity provider with `targetCapacity` e.g., 90–100% for headroom control). Fargate has no instance layer to manage.

### 11. Storage and Secrets
- **Volumes**: **ephemeral task storage** (Fargate 20–200 GiB, shared between containers in the task), **EFS** (persistent shared, Fargate and EC2), **EBS** (single-attach volumes managed by the ECS service, for data-heavy workloads), **bind mounts**/Docker volumes on EC2, and instance store.
- **Secrets**: inject from **Secrets Manager or SSM Parameter Store** into environment variables (`secrets: [{name, valueFrom}]`) through the **execution role** (no secrets in the image or plain env vars). Rotation requires a **new deployment** to re-read the value. **Environment files** from S3 are also supported.

### 12. Logging and Observability
- **`awslogs` driver** → CloudWatch Logs (simple), or **FireLens** (Fluent Bit/Fluentd sidecar) to route logs to **OpenSearch, S3, Datadog, Splunk**. **Container Insights** (cluster/service/task CPU, memory, network, restarts), **CloudWatch metrics** `CPUUtilization`/`MemoryUtilization` per service, **X-Ray/ADOT** sidecar for traces, and **Managed Prometheus** via the ADOT collector.
- **ECS events** (EventBridge: task/service state changes, `SERVICE_DEPLOYMENT_FAILED`) to alert on failures. **Service events** tab shows scheduling errors.

### 13. ECS Exec, Scheduled Tasks and Batch
- **ECS Exec** gives an interactive shell in a running container through **SSM** (needs the task role with `ssmmessages:*` permissions, `enableExecuteCommand`, and VPC endpoints for private tasks), and the sessions are logged to CloudWatch/S3 (an alternative to SSH).
- **Scheduled/triggered tasks**: **EventBridge Scheduler/rules** run `RunTask` on a cron or event (cron jobs, ETL). For big batch workloads use **AWS Batch** on Fargate/EC2 and **Step Functions** (`ecs:runTask.sync`) for workflows.

### 14. Task Placement (EC2 launch type) and ECS Anywhere
- **Placement strategies**: `spread` (by AZ/instance for HA), `binpack` (cost, fills instances), `random`. **Constraints**: `distinctInstance`, `memberOf` (cluster query language). Fargate handles placement and AZ spread automatically across the chosen subnets.
- **ECS Anywhere** runs ECS tasks on **your on-prem servers**/VMs under the same control plane (SSM agent + ECS agent, external launch type).

### 15. ECS vs EKS (decision framework)
- **ECS**: simpler, tight AWS integration, no control-plane fee, faster to adopt, less ecosystem and portability (no Helm/operators/CRDs). **EKS**: Kubernetes standard, huge ecosystem (Helm, Argo CD, Istio, operators), multi-cloud portability, more operational complexity, plus a control-plane fee.
- Product companies with small platform teams and AWS-only workloads often choose **ECS on Fargate**, while larger platform organizations with diverse needs choose **EKS**.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a Fargate cluster, task definition and service behind an ALB from the console? Step by step.**
**A:** **ECS → Clusters → Create cluster** → name, **Infrastructure: AWS Fargate (serverless)**, optionally enable **Container Insights** → **Create**. **Task definitions → Create new task definition** → *Family*, **Launch type: AWS Fargate**, OS/arch (Linux/ARM64), **CPU/Memory** (e.g., 0.5 vCPU, 1 GB), **Task role** and **Task execution role** → **Container details**: name, **Image URI** (ECR), **Container port** 8080, env vars/secrets, **Log collection (awslogs)**, health check → **Create**. Then **Cluster → Services → Create** → *Compute: Capacity provider strategy (FARGATE)*, select the task definition and revision, **Desired tasks 3**, **Deployment: Rolling + circuit breaker rollback** → **Networking**: VPC, private subnets (3 AZs), SG, **Public IP off** → **Load balancing: Application Load Balancer → Create new / use existing**, listener, target group, health check path, **grace period** → **Service auto scaling**: min 3, max 20, target tracking CPU 60% → **Create**.

**Q2. Task role vs execution role: what is the difference and what goes wrong when mixed?**
**A:** The **execution role** is for ECS/Fargate itself: pull from ECR, write logs to CloudWatch, and read secrets to inject at startup. The **task role** is for the application's AWS SDK calls (S3, DynamoDB). If the app gets `AccessDenied` calling S3, fix the **task role**, but if the task can't start with `CannotPullContainerError`/`unable to retrieve secret`, fix the **execution role** (and `kms:Decrypt` for the secret key). Mixing them leads to over-privileged execution roles, so keep them separate and scoped per service.

**Q3. A task keeps stopping. How do you find out why?**
**A:** **ECS → cluster → service → Tasks tab → Stopped tasks → open the task → Stopped reason + container exit code + Logs tab**. Common: `CannotPullContainerError` (ECR permission, no NAT/endpoints, wrong image/tag, arm64 vs amd64), `ResourceInitializationError` (secret/SSM fetch, ENI or EFS mount failure, no route to Secrets Manager), `Essential container in task exited` (app crash, exit **137 = OOM kill**: raise the memory), ALB health check failures (**wrong path/port, SG from the ALB to the task, too short a grace period**), and `Task failed ELB health checks`. Also check the **service Events** tab and CloudWatch logs, and use **ECS Exec** on a running task for live debugging.

**Q4. How do you do blue/green or canary deployments on ECS with automatic rollback?**
**A:** For ECS-native deployments, keep the **rolling update with the deployment circuit breaker (rollback on)** plus **CloudWatch alarms** (5XX, latency) for rollback. For traffic-shifting, use **blue/green**: ALB with two target groups (blue/green), a production listener (:443) and a test listener (:8443), with traffic shifted by **CodeDeploy** (`Canary10Percent5Minutes` or `Linear`) or the native ECS blue/green with a **bake time** and lifecycle hooks (Lambda smoke tests). Keep the old task set until the bake time finishes, so a rollback = traffic back to blue instantly. Create it in the service wizard under **Deployment options → Blue/green**.

**Q5. How do you make Fargate cost-efficient?**
**A:** Right-size task CPU/memory using **Container Insights** utilization, use **ARM64 (Graviton) Fargate** (about 20% cheaper, needs multi-arch images), **Fargate Spot** for stateless/batch (capacity provider strategy: `base: 2` On-Demand, rest on Spot, handle `SIGTERM` within `stopTimeout`), **Compute Savings Plans** for the steady baseline, scale non-prod to zero/off-hours (scheduled scaling), avoid over-provisioned tasks and chatty NAT traffic (**VPC endpoints**), and compare to EC2 capacity providers for large steady workloads where bin-packing is cheaper.

**Q6. Fargate vs ECS on EC2 vs EKS. How do you choose?**
**A:** **Fargate**: no servers to patch, per-task isolation, fast to run, but costlier at sustained high density, with no GPUs (limited) or privileged/daemon workloads, and limited sizes (max 16 vCPU/120 GB). **ECS on EC2**: cheaper at scale (bin-packing, Spot/Savings Plans), GPUs, custom AMIs, but you own patching and capacity. **EKS**: standard Kubernetes ecosystem and portability at the cost of complexity. My default: **ECS on Fargate** for most AWS-only services, **EC2 capacity providers** for heavy steady or GPU jobs, **EKS** when we need the Kubernetes ecosystem, multi-cloud or advanced scheduling/operators.

**Q7. How do services talk to each other on ECS? Explain Service Connect vs Cloud Map vs ALB.**
**A:** **Service Connect**: enable a **namespace** on the cluster and the services (`portMappings` with names, client/server config), and the calls use short names (`http://payments:8080`) through a managed **Envoy** sidecar with retries, outlier detection, and per-connection metrics, ideal for east-west traffic in a cluster/namespace. **Cloud Map DNS**: simple A/SRV-record discovery with no proxy (client-side load-balancing, DNS TTLs). **Internal ALB/NLB**: central L7/L4 front for cross-VPC/account or when you need WAF, path routing and auth. In short: Service Connect inside the platform, ALB at boundaries.

**Q8. How do you handle secrets and config for ECS tasks securely?**
**A:** Store secrets in **Secrets Manager/SSM Parameter Store (SecureString)** and reference them in the task definition (`secrets: [{ "name": "DB_PASSWORD", "valueFrom": "arn:aws:secretsmanager:...:secret:prod/db-xxxx:password::" }]`), with the **execution role** allowed `secretsmanager:GetSecretValue` (+ `kms:Decrypt`). Don't bake secrets into images or env vars in plain text. Rotation: Secrets Manager rotates, then you **force a new deployment** (`aws ecs update-service --force-new-deployment`), or the app can fetch it at runtime with the task role (and cache it). Audit access with CloudTrail.

**Q9. How do you scale an ECS service based on an SQS queue?**
**A:** Create a **custom metric**: backlog per task = `ApproximateNumberOfMessagesVisible / RunningTaskCount` (a metric-math or a Lambda publishing it every minute). In **Service → Update → Service auto scaling**, add a **target tracking policy** on that custom metric (target = acceptable backlog, e.g., `processing time ÷ acceptable latency`), with min/max tasks and **scale-in cooldown**. Make the worker idempotent, set the visibility timeout above the processing time, handle `SIGTERM` gracefully (finish the message), use Fargate Spot, add a DLQ, and consider **scale to zero** with a Step Scaling/EventBridge approach for idle periods.

**Q10. How do you give developers a shell into a running container securely?**
**A:** Use **ECS Exec**, not SSH. Enable `enableExecuteCommand` on the service (`aws ecs update-service --enable-execute-command --force-new-deployment`), add `ssmmessages:CreateControlChannel/CreateDataChannel/OpenControlChannel/OpenDataChannel` to the **task role**, ensure VPC endpoints for `ssmmessages` in private subnets, and optionally set cluster **execute command logging** to CloudWatch/S3 with KMS. Then `aws ecs execute-command --cluster c --task <id> --container app --interactive --command "/bin/sh"`. Restrict via IAM (`ecs:ExecuteCommand` with tag conditions) for prod, and audit with CloudTrail and session logs.

**Q11. What happens in a rolling deployment with `minimumHealthyPercent=100` and `maximumPercent=200`, and how do you tune it?**
**A:** ECS starts new tasks up to 200% of desired capacity (so the old tasks keep serving), waits until the new tasks are **healthy (ALB target group + container health check)**, then stops old tasks, which gives zero capacity loss but needs spare subnet IPs and (for EC2) cluster headroom. With `min 50 / max 100` it replaces in place with reduced capacity (cheaper but riskier). Tune with the **health check grace period**, ALB **deregistration delay** (drain), `stopTimeout` (graceful shutdown) and enable the **circuit breaker** so a bad image fails fast and rolls back instead of looping.

**Q12. How would you design a highly available, secure production ECS platform?**
**A:** Multi-AZ VPC with **private subnets** for tasks and public subnets only for the ALB, **WAF** on the ALB, **VPC endpoints** (ECR, S3, Logs, Secrets Manager, SSM) to avoid NAT dependence, services spread across 3 AZs with an **awsvpc SG per service** (SG-to-SG), least-privilege **task roles**, secrets from Secrets Manager, **immutable image tags** from ECR with scanning, **circuit-breaker/blue-green deploys** via the CI/CD pipeline (GitHub Actions OIDC), autoscaling on request count/queue depth, **Fargate + Fargate Spot** mix, **Container Insights + alarms**, dashboards for the SLO (availability, latency), IaC with Terraform, and tested **AZ-failure** and rollback runbooks (FIS).
