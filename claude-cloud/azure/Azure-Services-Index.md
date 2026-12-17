# Azure Interview Notes – Services Index (Sr. Platform / DevOps / SRE)

> We cover one service at a time. Each service file has: technical definition → entities and sub-entities → product-company interview Q&A (including step-by-step Azure Portal clicks).

## Foundation and Identity
1. **Resource Hierarchy and ARM** – Tenant, Management Groups, Subscriptions, Resource Groups, Resources, Tags, Locks, Azure Policy, RBAC scopes
2. **Microsoft Entra ID (Azure AD) and Azure RBAC** – Users, Groups, App Registrations, Enterprise Apps, Service Principals, Managed Identities, Workload Identity Federation, Roles, Conditional Access, PIM

## Networking
3. **Virtual Network (VNet)** – VNet, Subnets, Route Tables (UDR), NSG, ASG, VNet Peering, Service Endpoints, Private Endpoint/Private Link, NAT Gateway
4. **Load Balancing Services** – Azure Load Balancer, Application Gateway (WAF), Front Door, Traffic Manager (Frontends, Listeners, Rules, Backend Pools, Health Probes)
5. **Azure DNS and Private DNS** – DNS Zones, Record Sets, Private DNS Zones, VNet Links, DNS Private Resolver
6. **Hybrid Connectivity** – VPN Gateway, ExpressRoute, Virtual WAN, Local Network Gateway
7. **Network Security** – Azure Firewall, Firewall Policy, DDoS Protection, WAF Policies, Bastion

## Compute
8. **Virtual Machines and VMSS** – VM, Sizes, Managed Disks, Images/Compute Gallery, Availability Sets/Zones, Scale Sets, Autoscale
9. **Azure Kubernetes Service (AKS)** – Control Plane, System/User Node Pools, Nodes, Pods, CNI/Overlay, Ingress, Workload Identity, Autoscaling, Upgrades
10. **Azure Container Registry (ACR)** – Registry, Repositories, Tasks, Geo-replication, Private Link, Tokens
11. **App Service** – App Service Plan, Web App, Deployment Slots, Scaling, VNet Integration
12. **Azure Container Apps** – Environment, Container App, Revisions, KEDA Scaling, Dapr, Jobs
13. **Azure Functions** – Function App, Triggers/Bindings, Hosting Plans (Consumption/Premium), Durable Functions

## Storage and Databases
14. **Storage Account** – Blob, Files, Queue, Table, Redundancy (LRS/ZRS/GRS), Access Tiers, Lifecycle, SAS, Private Endpoint
15. **Azure SQL Database / Managed Instance** – Server, Database, Elastic Pool, Geo-replication, Failover Groups, Backups/PITR
16. **Cosmos DB and Azure Cache for Redis** – Account, Database, Container, Partition Key, RU/s, Consistency Levels, Global Distribution; Redis tiers
17. **Azure Database for PostgreSQL/MySQL (Flexible Server)** – HA, Read Replicas, Backups, Private Access

## Messaging and Integration
18. **Service Bus, Event Hubs and Event Grid** – Queues, Topics, Subscriptions, DLQ, Partitions, Consumer Groups, Capture, System/Custom Topics
19. **API Management (APIM)** – Gateway, Products, APIs, Policies, Subscriptions, Named Values

## DevOps / CI-CD
20. **Azure DevOps** – Organization, Project, Repos, Pipelines (YAML), Agents/Pools, Service Connections, Environments, Approvals, Artifacts
21. **GitHub Actions on Azure** – Workflows, Runners, OIDC to Azure, Environments
22. **Infrastructure as Code** – Terraform on Azure (State in Storage, Modules), Bicep/ARM, Deployment Stacks

## Security
23. **Azure Key Vault** – Vaults, Secrets, Keys, Certificates, Access Policies vs RBAC, Soft Delete/Purge Protection, CSI Driver
24. **Defender for Cloud and Security Posture** – Secure Score, Defender Plans, Azure Policy/Initiatives, Sentinel overview

## Observability and SRE
25. **Azure Monitor** – Metrics, Alerts, Action Groups, Diagnostic Settings, Autoscale, Workbooks
26. **Log Analytics and Application Insights** – Workspace, Tables, KQL, Data Collection Rules, App Insights Telemetry, Distributed Tracing
27. **Container Insights and Managed Prometheus/Grafana** – Azure Monitor for AKS, Prometheus Rules, Grafana Dashboards
28. **SRE Practices on Azure** – SLI/SLO/SLA, Incident Management, DR (RTO/RPO, Site Recovery, Backup), Availability Zones, Chaos Studio, Cost Management

## Notes Files (created as we progress)
Files will be added in this folder as `NN-Service-Name.md`, following the numbering above.

[01](./01-Resource-Hierarchy-and-ARM.md) · [02](./02-Entra-ID-and-RBAC.md) · [03](./03-Virtual-Network.md) · [04](./04-Load-Balancing-Services.md) · [05](./05-Azure-DNS-and-Private-DNS.md) · [06](./06-Hybrid-Connectivity.md) · [07](./07-Network-Security.md) · [08](./08-Virtual-Machines-and-VMSS.md) · [09](./09-AKS.md) · [10](./10-ACR.md) · [11](./11-App-Service.md) · [12](./12-Container-Apps.md) · [13](./13-Azure-Functions.md) · [14](./14-Storage-Account.md) · [15](./15-Azure-SQL.md) · [16](./16-Cosmos-DB-and-Redis.md) · [17](./17-PostgreSQL-MySQL-Flexible-Server.md) · [18](./18-Service-Bus-Event-Hubs-Event-Grid.md) · [19](./19-API-Management.md) · [20](./20-Azure-DevOps.md) · [21](./21-GitHub-Actions-on-Azure.md) · [22](./22-Infrastructure-as-Code.md) · [23](./23-Key-Vault.md) · [24](./24-Defender-for-Cloud-and-Security-Posture.md) · [25](./25-Azure-Monitor.md) · [26](./26-Log-Analytics-and-Application-Insights.md) · [27](./27-Container-Insights-and-Managed-Prometheus-Grafana.md) · [28](./28-SRE-Practices-on-Azure.md)
