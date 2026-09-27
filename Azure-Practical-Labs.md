# Azure — practical lab cards

[← Azure overview](Azure) · [90-day roadmap](Azure-90-Day-Roadmap) · [Service reference](Azure-Service-Reference)

These are scoped exercises, not a request to create every service at once. Each lab should have a small, disposable resource group, a recorded cost estimate and a cleanup step. Budget alerts notify you; a budget alone does not impose a hard spending cap. [Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management).

## 1. Networking and failure

**Build:** a Virtual Network (VNet), two subnets and Network Security Groups (NSGs). Deploy a small Virtual Machine (VM), then a second test backend behind a Standard Load Balancer. Use a controlled administrative access path rather than broadly exposing Secure Shell (SSH) or Remote Desktop Protocol (RDP).

**Observe:** allowed and blocked traffic, backend health probes, and what happens to new requests when one backend stops. Two VMs do not automatically make the entire application highly available: placement and dependencies matter too.

**Done when:** you can explain the packet path and demonstrate failover without claiming that an in-flight request must survive.

**Cleanup:** remove the dedicated lab resources, including disks and public IP addresses you no longer need. Stopping a VM is not equivalent to deleting all chargeable resources.

## 2. Host the application

**Build:** React on Static Web Apps, a .NET API on App Service and one Azure SQL database. Node.js is a valid alternative if that better suits the exercise.

**Observe:** browser-to-API calls, database persistence and dependency telemetry. Configure Cross-Origin Resource Sharing (CORS) deliberately when frontend and API origins differ; CORS is not authorization.

**Done when:** a record can be created, read and updated from the deployed UI, and a failed request can be located in Application Insights.

**Cleanup:** preserve required data, then remove the disposable app, hosting plan and database resources when the exercise ends.

## 3. Files, background work and caching

**Build:** Blob Storage for attachments; Queue Storage plus a worker for a background task. Make the worker idempotent so retries do not duplicate the result. Add Azure Managed Redis for one expensive, repeatable read.

**Observe:** a queued item being retried, a cache miss/hit, expiry and explicit invalidation after an update.

**Done when:** you can explain the difference between storing a file, queuing a message and caching a derived value. Measure the benefit before expanding the cache.

**Optional:** use Cosmos DB for a separate document-model exercise. Explain the access pattern and partition key instead of adding a second database merely to use another service.

**Cleanup:** remove test blobs, messages and disposable data services after preserving anything needed.

## 4. Identity and permissions

**Build:** Microsoft Entra ID sign-in, a protected API operation and explicit application authorization. Use a managed identity to access a supported Azure service with narrowly scoped permissions. Store remaining secrets in Key Vault.

**Observe:** unauthenticated, authenticated-but-forbidden and permitted requests. Test Azure resource access separately from application access.

**Done when:** you can explain who is signing in, what the token is for, and which layer grants each permission. Azure Role-Based Access Control (RBAC) controls Azure resource access; it does not automatically implement your app’s business roles. [Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview).

**Cleanup:** remove lab-only role assignments, identities and app registrations when no longer needed.

## 5. Containers

**Build:** containerize the existing API, publish a versioned image to Azure Container Registry (ACR), and deploy it to Container Apps. Configure health checks, environment settings and appropriate scaling limits.

**Observe:** startup, logs, revision changes and scaling behavior under a controlled load.

**Done when:** you can deploy a new image and restore a known-good revision. Explore AKS separately when the learning objective is Kubernetes operations and control. [Container options](https://learn.microsoft.com/en-us/azure/aks/compare-container-options-with-aks).

**Cleanup:** remove unused revisions, images and lab hosting resources as appropriate.

## 6. Global routing and delivery

**Build:** Front Door Standard/Premium with two small test origins, health probes and an intentional routing policy. Add a Web Application Firewall (WAF) exercise only after understanding the basic traffic path and the chosen tier’s features.

**Observe:** healthy origin selection and failover. Default latency-based routing chooses according to network latency, not a guaranteed “European visitor → European origin” rule. Explicit geographic policy requires deliberate configuration and testing. [Front Door routing](https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods).

**Done when:** you can explain what happens to sessions and data if one region is lost. Routing to another origin does not replicate its database. A WAF and distributed denial-of-service protection address different threat patterns.

**Cleanup:** remove temporary origins and Front Door resources after saving the configuration and results.

## 7. Pipeline and diagnosis

**Build:** a GitHub Actions pipeline that tests, builds, deploys and checks the app. Use OIDC federation instead of a long-lived Azure login secret. Reproduce the flow in Azure DevOps Pipelines if relevant to the job.

**Observe:** a blocked deployment on test failure, the new release identifier in telemetry and a rollback. Add one actionable error/latency alert.

**Done when:** you can diagnose a failed deployment and distinguish it from a successful deployment of faulty application code.

**Cleanup:** disable unused schedules and remove lab-only identity federation and resources when retiring the exercise.

Related: [OpenTelemetry checkout investigation](OTel-Checkout-Walkthrough).
