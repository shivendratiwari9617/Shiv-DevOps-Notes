# GCP Interview Notes – Services Index (Sr. Platform / DevOps / SRE)

> We cover one service at a time. Each service file has: technical definition → entities and sub-entities → product-company interview Q&A (including step-by-step console clicks).

## Foundation and Identity
1. **Resource Hierarchy** – Organization, Folders, Projects, Billing Account, Labels/Tags
2. **Cloud IAM** – Principals, Roles, Policies, Service Accounts, Workload Identity Federation, Org Policies

## Networking
3. **VPC Networking** – VPC, Subnets, Routes, Firewall Rules/Policies, Shared VPC, VPC Peering, Private Google Access, PSC
4. **Cloud Load Balancing** – Global/Regional, External/Internal LBs, Forwarding Rule, Target Proxy, URL Map, Backend Service, NEG, Health Check
5. **Cloud NAT and Cloud Router** – NAT Gateway, NAT IP allocation, BGP sessions
6. **Cloud DNS** – Managed Zones (Public/Private), Record Sets, DNS Peering/Forwarding, DNSSEC
7. **Hybrid Connectivity** – Cloud VPN (HA VPN), Cloud Interconnect (Dedicated/Partner)
8. **Cloud Armor and Cloud CDN** – Security Policies, WAF rules, Rate limiting, Cache modes

## Compute
9. **Compute Engine (GCE)** – VM Instance, Machine Types, Persistent Disk, Images, Snapshots, Instance Templates, MIGs, Autoscaler
10. **Google Kubernetes Engine (GKE)** – Cluster (Standard/Autopilot), Control Plane, Node Pools, Nodes, Pods, Workload Identity, Networking, Autoscaling
11. **Cloud Run** – Service, Revision, Job, Traffic Splitting, Concurrency, VPC Connector
12. **Cloud Functions** – Gen1/Gen2, HTTP and Event Triggers (Eventarc)

## Storage and Databases
13. **Cloud Storage (GCS)** – Bucket, Object, Storage Classes, Lifecycle, Versioning, Retention, Signed URLs
14. **Cloud SQL** – Instance, HA (Regional), Read Replicas, Backups/PITR, Private IP, Auth Proxy
15. **Cloud Spanner, Firestore, Bigtable and Memorystore** – Overview and when to use which
16. **BigQuery** – Dataset, Table, Partitioning, Clustering, Slots/Reservations

## Messaging and Integration
17. **Pub/Sub** – Topic, Subscription (Pull/Push/BigQuery), Ack Deadline, Dead Letter Topic, Ordering, Retention

## DevOps / CI-CD
18. **Artifact Registry** – Repositories, Formats, Vulnerability Scanning, Cleanup Policies
19. **Cloud Build** – Triggers, cloudbuild.yaml, Steps, Private Pools, Substitutions
20. **Cloud Deploy** – Delivery Pipeline, Targets, Releases, Rollouts, Canary
21. **Infrastructure as Code** – Terraform on GCP (State in GCS, Modules), Config Connector

## Security
22. **Secret Manager and Cloud KMS** – Secrets, Versions, Key Rings, Keys, CMEK, Rotation
23. **Security Posture** – VPC Service Controls, Security Command Center, Binary Authorization, IAP

## Observability and SRE
24. **Cloud Monitoring** – Metrics, Dashboards, Alerting Policies, Uptime Checks, SLOs/Error Budgets
25. **Cloud Logging** – Log Router, Sinks, Log Buckets, Log-based Metrics, Exclusions
26. **Cloud Trace, Profiler and Error Reporting**
27. **SRE Practices on GCP** – SLI/SLO/SLA, Incident Management, DR (RTO/RPO), Capacity Planning, Cost Optimization

## Notes Files
[01](./01-Resource-Hierarchy.md) · [02](./02-Cloud-IAM.md) · [03](./03-VPC-Networking.md) · [04](./04-Cloud-Load-Balancing.md) · [05](./05-Cloud-NAT-and-Cloud-Router.md) · [06](./06-Cloud-DNS.md) · [07](./07-Hybrid-Connectivity.md) · [08](./08-Cloud-Armor-and-Cloud-CDN.md) · [09](./09-Compute-Engine.md) · [10](./10-GKE.md) · [11](./11-Cloud-Run.md) · [12](./12-Cloud-Functions.md) · [13](./13-Cloud-Storage.md) · [14](./14-Cloud-SQL.md) · [15](./15-Spanner-Firestore-Bigtable-Memorystore.md) · [16](./16-BigQuery.md) · [17](./17-PubSub.md) · [18](./18-Artifact-Registry.md) · [19](./19-Cloud-Build.md) · [20](./20-Cloud-Deploy.md) · [21](./21-Infrastructure-as-Code.md) · [22](./22-Secret-Manager-and-Cloud-KMS.md) · [23](./23-Security-Posture.md) · [24](./24-Cloud-Monitoring.md) · [25](./25-Cloud-Logging.md) · [26](./26-Cloud-Trace-Profiler-Error-Reporting.md) · [27](./27-SRE-Practices-on-GCP.md)
