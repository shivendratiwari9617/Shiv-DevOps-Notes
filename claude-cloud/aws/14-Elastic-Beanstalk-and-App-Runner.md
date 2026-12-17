# 14. AWS Elastic Beanstalk and AWS App Runner (Light Coverage)

> Light-coverage note: these are PaaS-style abstractions. In product-company interviews they are asked mostly as "why/when would you use or not use them versus ECS/EKS/Lambda" and for basic hands-on flow.

## Main Service A – AWS Elastic Beanstalk
Elastic Beanstalk is a **PaaS orchestration layer**: you upload application code (or a Docker image), and it **provisions and manages the underlying AWS resources for you** (EC2, Auto Scaling Group, ELB, security groups, CloudWatch, S3) through a **CloudFormation stack**. It handles deployment, health monitoring, scaling and platform patching, while **you still own the resources** (they're visible and customizable in your account). It suits legacy or lift-and-shift web apps and small teams, while modern platform teams usually prefer containers (ECS/EKS) and IaC.

## Main Service B – AWS App Runner
App Runner is a **fully managed service to run containerized web apps and APIs** directly from a **container image (ECR)** or **source code (GitHub)**, with **built-in load balancing, TLS, auto scaling (including scale to zero-like paused state), and deployments**, and no VPC/cluster/ALB to configure. You specify CPU/memory and concurrency, and AWS runs it on managed infrastructure. It is the simplest way to host a stateless HTTP service, with less control than ECS/Fargate.

---

## Entities and Sub-Entities

### Elastic Beanstalk

#### 1. Application and Application Version
- An **application** is the logical container (like a project). An **application version** is a **labeled, immutable source bundle** (ZIP/WAR/Docker config stored in an S3 bucket managed by Beanstalk) that you deploy to an environment. Old versions are cleaned with an **application version lifecycle policy**.

#### 2. Environment and Environment Tiers
- An **environment** is a running deployment of one application version with its own AWS resources and URL (`myapp.region.elasticbeanstalk.com`). Create separate environments for dev/stage/prod.
- **Web server tier** (serves HTTP via an ELB + ASG, or a single instance) and **Worker tier** (processes jobs from an **SQS queue** using the `sqsd` daemon that POSTs messages to your app). Types: **load-balanced, auto-scaled** (production) or **single instance** (dev).

#### 3. Platform (Platform Branch)
- A **platform** = OS + runtime + web server + Beanstalk tooling (e.g., *Python 3.12 on Amazon Linux 2023*, *Docker*, *Node.js*, *Java Corretto*, *.NET Core on Linux*, *Tomcat*). AWS releases **platform versions** (patches) within a **platform branch**, and retires old branches, so plan upgrades.
- **Managed platform updates** apply minor/patch platform versions in a maintenance window (using immutable/rolling updates).

#### 4. Environment Configuration (Options, Saved Configs, `.ebextensions`, `.platform`)
- **Configuration options** (namespaces such as `aws:autoscaling:asg`, `aws:elasticbeanstalk:environment`) control instance type, scaling, load balancer, health, env vars, and networking. **Saved configurations** and **environment manifests** replicate the settings across environments.
- **`.ebextensions/*.config`** (YAML/JSON) customize resources and run commands, and **`.platform/hooks`** (prebuild/predeploy/postdeploy scripts), `Procfile`, `Buildfile`, and `.platform/nginx` customize the AL2023/AL2 platforms. Prefer IaC (CloudFormation/Terraform) around the environment for infrastructure customization.

#### 5. Deployment Policies
- **All at once** (fastest, downtime, same instances), **Rolling** (batches, reduced capacity), **Rolling with additional batch** (keeps full capacity), **Immutable** (a new ASG with new instances, then swapped, so it's safest, and a quick rollback by terminating the new ones), **Traffic splitting** (canary, a percentage of traffic to new instances for an evaluation time with automatic rollback on health failure).
- **Blue/green** via two environments and **Swap environment URLs** (CNAME swap), which gives instant rollback, but it is DNS-based (TTL effect), and the database should be external to the environment.

#### 6. IAM Roles, Health and Monitoring
- **Service role** (Beanstalk manages resources and health) and **EC2 instance profile** (the app's AWS access, e.g., S3/SQS), and don't give broad permissions. **Enhanced health reporting** (health agent on instances) gives colour status (Green/Yellow/Red/Grey) with causes, and publishes metrics to CloudWatch (requests, latency, 4xx/5xx).
- **Logs**: request logs from the console (**Logs → Request logs → Last 100 lines / Full logs**), streaming to **CloudWatch Logs**, and **environment events**.

#### 7. Beanstalk Pitfalls (what interviewers expect you to know)
- **Don't attach an RDS database to the environment** in production (its lifecycle is tied to the environment, so deleting the environment deletes the DB). Create RDS separately. Manual changes to resources outside Beanstalk (ASG/ELB) can be overwritten or cause **configuration drift**.
- Limited container-orchestration features compared to ECS/EKS, slower platform updates, a less common skill set, and the cost is only the underlying resources (Beanstalk itself is free).

### App Runner

#### 8. Service (Source, Build and Deployments)
- Source: **ECR image (private/public)** or **source repository** (GitHub/Bitbucket via a connection; managed runtimes Python, Node.js, Java, Go, .NET...) with a **`apprunner.yaml`**. Deployments: **automatic** (a new image push/commit triggers a deployment) or **manual**.
- Deployments are **zero-downtime** (health-checked before traffic shift) with **automatic rollback** if the new revision fails the health check. Each deployment creates an **operation** with logs.

#### 9. Instance Configuration, Auto Scaling and Health Checks
- **Instance configuration**: vCPU (0.25–4) and memory (0.5–12 GB), **port**, environment variables and **secrets** (from Secrets Manager/SSM), start command. **Auto scaling configuration**: **max concurrency per instance** (requests), **min size** (provisioned instances kept warm) and **max size**.
- **Pricing**: you pay for **active** instances (vCPU + memory while handling requests) and a lower rate for **provisioned (idle but warm)** memory, and it can be **paused**. **Health check**: HTTP path or TCP, with interval/timeout/thresholds.

#### 10. Networking, Security and Observability
- **Incoming**: public endpoint (`*.awsapprunner.com`, custom domains with managed TLS) or **private endpoint** (accessible only through a **VPC interface endpoint**). **Outgoing**: public internet by default, or a **VPC connector** (subnets + SGs) to reach private resources (RDS, ElastiCache), with **NAT** if internet access is also needed.
- **IAM roles**: **access role** (App Runner pulls from ECR) and **instance role** (your app's AWS API access). Integrates with **AWS WAF**, **CloudWatch Logs/metrics**, **X-Ray** tracing, and **Auto-scaling metrics** (`ActiveInstances`, `RequestCount`, `2xx/4xx/5xxStatusResponses`, latency).
- **Availability note**: AWS has been steering new container-hosting use cases to ECS (including ECS Express Mode) and recommends checking the **current App Runner availability/roadmap** for new accounts before choosing it for a new design.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you deploy a web app on Elastic Beanstalk from the console? Step by step.**
**A:** **Elastic Beanstalk → Create application** → **Environment tier: Web server environment**, enter the **application name** and **environment name** → **Platform** (e.g., Python on Amazon Linux 2023) → **Application code: Upload your code** (ZIP) → **Presets: High availability** (load-balanced + auto scaling) → **Next**. On *Configure service access* choose or create the **service role** and **EC2 instance profile** (and key pair or leave blank to use SSM) → **Next**. Choose the **VPC, public subnets for the ELB and private subnets for instances**, set instance type/scaling, **Health reporting: Enhanced**, **Deployment policy: Immutable** → **Review → Submit**. When the health turns **Green**, open the environment URL.

**Q2. Compare Beanstalk deployment policies and choose one for production.**
**A:** **All at once**: fastest, but has downtime if it fails. **Rolling**: batch-wise, with reduced capacity during the update. **Rolling with additional batch**: keeps full capacity. **Immutable**: launches a **new set of instances in a temporary ASG**, and only after they pass health checks are they merged and the old ones terminated, so it has the safest rollback, at the cost of temporary double capacity. **Traffic splitting** adds canary-style validation. For production I choose **Immutable or Traffic splitting**, and for risky changes a **blue/green with environment URL swap**.

**Q3. How do you do blue/green on Beanstalk, and what do you watch out for?**
**A:** Clone the production environment (**Actions → Clone environment**), deploy the new version to the clone, test it at its own URL, then **Actions → Swap environment URLs** (select the target environment) to switch the CNAMEs, and swap back to roll back. Watch out for: DNS TTL/caching during the swap, **database schema compatibility** (use expand/contract migrations), the database must be **outside** the environments, sticky sessions/in-flight requests, and keeping the old environment until the bake period is over (then terminate it to save cost).

**Q4. What are the Beanstalk anti-patterns that cause outages or data loss?**
**A:** (1) Creating **RDS inside the environment** (the database is deleted with the environment). (2) Manual changes to the ASG/ELB/SG outside Beanstalk, which get overwritten or cause **drift**. (3) Using **all-at-once** deploys in production. (4) Long-lived SSH-patched instances (instances should be replaceable, so bake everything in `.ebextensions/.platform` or a custom AMI). (5) Ignoring **platform retirement**, which leads to forced migrations. (6) Storing state on the instance disk instead of S3/RDS/ElastiCache.

**Q5. Why would a product company move from Beanstalk to ECS/EKS, and when is Beanstalk still fine?**
**A:** Moves are driven by **containers and microservices standardization**, finer-grained scaling and cost optimization (bin-packing, Spot), better deployment control (GitOps, blue/green, service mesh), richer observability and security (IAM per task/pod), and an IaC-first approach, whereas Beanstalk adds a layer of abstraction that is harder to customize. Beanstalk is still fine for **small teams, a handful of monolithic web apps, internal tools** or fast migrations (lift-and-shift of Java/.NET/PHP apps) where the operational simplicity beats flexibility.

**Q6. How do you create an App Runner service from an ECR image? Step by step.**
**A:** **App Runner → Create service** → **Source: Container registry → Amazon ECR** → **Browse** to select the image and tag → **Deployment trigger: Automatic** (or Manual), and create/select the **ECR access role** → **Next**. Configure the service: name, **vCPU/memory** (e.g., 1 vCPU, 2 GB), **Port**, env vars/secrets → **Auto scaling: Custom configuration** (max concurrency 100, min size 1, max size 10) → **Health check** (HTTP, `/health`) → **Security**: instance role → **Networking**: public or private endpoint, **Custom VPC → add VPC connector** (subnets + SG) for the DB access → **Observability**: tracing on → **Review → Create & deploy**. Add a **custom domain** under *Custom domains*.

**Q7. How does App Runner scale and how do you avoid cold-start latency and surprise bills?**
**A:** It scales **instances based on concurrent requests per instance** (set the **max concurrency** to what one instance can handle comfortably), between **min size and max size**. Keeping a **min size ≥ 1** keeps warm (provisioned) instances so first requests aren't slow (you pay the lower provisioned rate for idle memory). Control cost with **max size**, right-sized vCPU/memory, **pausing** non-prod services, and CloudWatch alarms on `ActiveInstances` and request counts. For steady heavy traffic, compare against ECS/Fargate costs, and add WAF/rate limits to prevent abusive traffic from driving up instances.

**Q8. Elastic Beanstalk vs App Runner vs ECS Fargate vs Lambda: how do you choose?**
**A:** **Beanstalk**: code-first PaaS on EC2 for existing monoliths (Java/.NET/PHP), moderate control. **App Runner**: the simplest container/HTTP service hosting, with no VPC/ALB/cluster work, but less control over networking/sidecars/placement and limited to request-driven web workloads. **ECS Fargate**: full container features (sidecars, any protocol, queues/workers, service discovery, blue/green, VPC-native), and the pragmatic default for product teams. **Lambda**: event-driven, spiky, short tasks. A platform team usually standardizes on ECS/EKS, and allows App Runner/Beanstalk only for small or legacy use cases.
