# Azure — service reference

[← Azure overview](Azure) · [90-day roadmap](Azure-90-Day-Roadmap) · [Practical labs](Azure-Practical-Labs)

## Hosting and data

| Service | Role | Learning priority |
| --- | --- | --- |
| App Service | Managed web application/API hosting from code or containers | Start here for the .NET API |
| Static Web Apps | Hosting and delivery for a web frontend | Start here for a separate React frontend |
| Azure SQL Database | Managed relational database based on the SQL Server engine | Use as the first application database |
| Cosmos DB | Distributed data service; behavior depends on the selected API and configuration | Explore document modeling and partitioning in a separate exercise |
| Azure Managed Redis | Managed in-memory caching | Add after measuring a useful caching case |
| Blob Storage | Object/file storage | Use for attachments |
| Queue Storage | Message queue for asynchronous work | Pair with a worker and retry/idempotency handling |
| Table Storage | Schemaless key/attribute storage | Reference topic; not required for the first app |
| Container Registry | Private registry for container images | Add when containerizing |
| Container Apps | Managed container application platform | First container deployment exercise |
| Azure Kubernetes Service (AKS) | Managed Kubernetes with cluster/workload configuration responsibilities | Optional deeper track |

Service choice depends on the workload and operating responsibilities, not a simple beginner-to-professional ladder. [Microsoft’s compute comparison](https://learn.microsoft.com/en-us/azure/aks/compare-container-options-with-aks).

## Identity, operations and networking

| Concept | What to remember |
| --- | --- |
| Microsoft Entra ID | Identity provider; formerly Azure Active Directory |
| Managed identity | An Azure-managed workload identity for supported authentication scenarios |
| Azure Role-Based Access Control (RBAC) | Principal + role + scope governs access to Azure resources |
| Application authorization | Your application’s rules for what a signed-in user may do |
| Key Vault | Managed storage/access for secrets, keys and certificates |
| Azure Monitor | Monitoring platform for Azure and application telemetry |
| Application Insights | Application observability capability within Azure Monitor |
| Virtual Network (VNet) | Azure virtual networking boundary |
| Network Security Group (NSG) | Traffic filtering rules applied to supported network interfaces/subnets |
| Load Balancer | Layer 4 traffic distribution; not an HTTP path router |
| Application Gateway | Regional application-layer routing, with WAF options |
| Front Door | Global HTTP/HTTPS entry point with routing, acceleration, caching and security options |
| Traffic Manager | DNS-based traffic routing; it does not proxy each HTTP request |

Connect monitoring practice to the [OpenTelemetry notes](OpenTelemetry). Check the supported Azure Monitor instrumentation path for the language and hosting environment. [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview).

## AWS-to-Azure orientation

These are starting comparisons, not drop-in replacements.

| Familiar AWS concept | Related Azure service or concept |
| --- | --- |
| Amazon VPC | Virtual Network |
| Amazon EC2 | Virtual Machines |
| Amazon S3 | Blob Storage |
| Amazon RDS for SQL Server | Azure SQL offerings; compare engine/features and operating model |
| Amazon DynamoDB | Cosmos DB as a broad distributed NoSQL comparison; data/query models differ |
| Amazon ElastiCache for Redis | Azure Managed Redis |
| Elastic Load Balancing | Load Balancer or Application Gateway, depending on protocol/layer |
| Amazon CloudFront | Front Door for a broad global edge-delivery comparison |
| Amazon Route 53 routing | Traffic Manager for DNS-based traffic routing scenarios |
| AWS IAM concepts | Microsoft Entra identities, managed identities and Azure RBAC; no single exact equivalent |
| Amazon ECR / EKS | Container Registry / AKS |
| Amazon CloudWatch and AWS X-Ray | Azure Monitor and Application Insights, with differing capabilities/integrations |

Use the [Azure for AWS professionals guide](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/) to compare a specific workload before assuming equivalence.

## Interview memory line

“I’d start with managed hosting and one suitable database, add identity and observability, automate repeatable deployment, and introduce caching, containers or multiple regions only when the requirements justify them.”
