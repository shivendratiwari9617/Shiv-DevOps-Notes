# AWS Interview Notes – Services Index (Sr. Platform / DevOps / SRE)

> We cover one service at a time. Each service file has: technical definition (2–3 lines) → entities and sub-entities (1–2 lines each) → product-company interview Q&A (including step-by-step AWS Console clicks, 4–6 lines per answer).

## Foundation and Identity
1. **AWS Organizations and Account Structure** – Management Account, OUs, Member Accounts, SCPs, Consolidated Billing, Control Tower, Landing Zone
2. **IAM** – Users, Groups, Roles, Policies (Identity/Resource/Boundary), STS AssumeRole, Trust Policy, Access Analyzer, IAM Identity Center (SSO), OIDC/IRSA

## Networking
3. **VPC** – VPC, Subnets (Public/Private), Route Tables, Internet Gateway, NAT Gateway, Security Groups, NACLs, VPC Endpoints (Gateway/Interface), Flow Logs
4. **VPC Connectivity** – VPC Peering, Transit Gateway, PrivateLink, Site-to-Site VPN, Direct Connect
5. **Elastic Load Balancing** – ALB, NLB, GWLB, Listeners, Rules, Target Groups, Health Checks
6. **Route 53** – Hosted Zones (Public/Private), Record Types, Routing Policies, Health Checks, Resolver
7. **CloudFront and Edge Security** – Distributions, Origins, Behaviors, Cache Policies, OAC, WAF, Shield

## Compute
8. **EC2** – Instances, AMI, Instance Types, EBS, Key Pairs, User Data, Placement Groups, Launch Templates
9. **Auto Scaling** – ASG, Launch Templates, Scaling Policies (Target Tracking/Step), Lifecycle Hooks, Instance Refresh
10. **EKS (Elastic Kubernetes Service)** – Control Plane, Managed Node Groups, Fargate Profiles, Karpenter, Add-ons, VPC CNI, IRSA/Pod Identity, Access Entries
11. **ECR (Elastic Container Registry)** – Repositories, Image Scanning, Lifecycle Policies, Replication, Pull-through Cache
12. **ECS and Fargate** – Cluster, Task Definition, Task, Service, Capacity Providers, Fargate
13. **Lambda** – Function, Layers, Triggers, Versions/Aliases, Concurrency, Event Source Mapping, VPC Config
14. **Elastic Beanstalk and App Runner** (light coverage) – Application, Environment, Platform

## Storage and Databases
15. **S3** – Buckets, Objects, Storage Classes, Versioning, Lifecycle, Replication (CRR/SRR), Bucket Policy, Block Public Access, Encryption, Presigned URLs
16. **EBS, EFS and FSx** – Volume Types (gp3/io2), Snapshots, Multi-Attach, EFS Mount Targets, Throughput Modes
17. **RDS and Aurora** – DB Instance, Cluster, Multi-AZ, Read Replicas, Parameter Groups, Subnet Groups, Backups/PITR, RDS Proxy, Global Database
18. **DynamoDB** – Tables, Partition/Sort Key, GSI/LSI, RCU/WCU, On-demand, Streams, TTL, DAX, Global Tables
19. **ElastiCache** – Redis/Valkey/Memcached, Cluster Mode, Replication Groups, Subnet Groups

## Messaging and Integration
20. **SQS, SNS and EventBridge** – Standard/FIFO Queues, DLQ, Visibility Timeout, Topics, Subscriptions, Event Bus, Rules, Pipes
21. **API Gateway** – REST/HTTP/WebSocket APIs, Stages, Authorizers, Usage Plans, Integrations
22. **Step Functions and Kinesis** – State Machines, Standard/Express, Kinesis Data Streams (Shards), Firehose

## DevOps / CI-CD
23. **CodePipeline, CodeBuild and CodeDeploy** – Pipelines, Stages, Actions, buildspec, appspec, Deployment Groups, Blue/Green
24. **GitHub Actions and Jenkins on AWS** – OIDC to AWS, Runners, Self-hosted on EKS
25. **Infrastructure as Code** – CloudFormation (Stacks, StackSets, Drift, Change Sets), Terraform on AWS (S3 + DynamoDB state), CDK

## Security
26. **KMS, Secrets Manager and SSM Parameter Store** – CMKs, Key Policies, Grants, Envelope Encryption, Rotation, External Secrets / CSI Driver
27. **Security Posture** – GuardDuty, Security Hub, Inspector, Config, Macie, CloudTrail, ACM

## Observability and SRE
28. **CloudWatch** – Metrics, Alarms, Logs (Log Groups/Insights), Dashboards, Container Insights, Synthetics, Composite Alarms
29. **Managed Prometheus, Grafana, X-Ray and OpenTelemetry** – AMP Workspaces, AMG, X-Ray Traces, ADOT Collector
30. **SRE Practices on AWS** – SLI/SLO/SLA, Error Budgets, DR Strategies (Backup/Pilot Light/Warm Standby/Active-Active), RTO/RPO, AWS Backup, FIS (Chaos), Well-Architected, Cost Explorer/Budgets

## Notes Files (created as we progress)
Files are in this folder as `NN-Service-Name.md`, following the numbering above.

[01](./01-AWS-Organizations-and-Account-Structure.md) · [02](./02-IAM.md) · [03](./03-VPC.md) · [04](./04-VPC-Connectivity.md) · [05](./05-Elastic-Load-Balancing.md) · [06](./06-Route-53.md) · [07](./07-CloudFront-and-Edge-Security.md) · [08](./08-EC2.md) · [09](./09-Auto-Scaling.md) · [10](./10-EKS.md) · [11](./11-ECR.md) · [12](./12-ECS-and-Fargate.md) · [13](./13-Lambda.md) · [14](./14-Elastic-Beanstalk-and-App-Runner.md) · [15](./15-S3.md) · [16](./16-EBS-EFS-FSx.md) · [17](./17-RDS-and-Aurora.md) · [18](./18-DynamoDB.md) · [19](./19-ElastiCache.md) · [20](./20-SQS-SNS-EventBridge.md) · [21](./21-API-Gateway.md) · [22](./22-Step-Functions-and-Kinesis.md) · [23](./23-CodePipeline-CodeBuild-CodeDeploy.md) · [24](./24-GitHub-Actions-and-Jenkins-on-AWS.md) · [25](./25-Infrastructure-as-Code.md) · [26](./26-KMS-Secrets-Manager-SSM-Parameter-Store.md) · [27](./27-Security-Posture.md) · [28](./28-CloudWatch.md) · [29](./29-AMP-AMG-XRay-OpenTelemetry.md) · [30](./30-SRE-Practices-on-AWS.md)
