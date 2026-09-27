# Azure — a practical 90-day roadmap

[← Azure overview](Azure) · [Lab instructions](Azure-Practical-Labs) · [Service reference](Azure-Service-Reference)

Use the schedule as a guide and move forward when the completion check passes. Twelve weeks cover 84 days; the final six days are for consolidation. Start with one region and one relational database.

## Days 1–21: foundations and the first deployment

**Learn:** tenants, subscriptions, resource groups, regions, App Service, Azure SQL Database and Static Web Apps.

**Build:** a React interface and .NET API for a learning tracker. Deploy them, connect the API to SQL, and add basic request/dependency telemetry. Set a budget alert before creating paid services.

**Verify:** create a topic in the browser, reload it from the database and locate the corresponding request in Application Insights. Explain frontend-to-API configuration, allowed origins and where connection settings are stored.

**Keep:** a small architecture diagram, deployment notes and a screenshot or sanitized trace.

**Start here:** [App Service documentation](https://learn.microsoft.com/en-us/azure/app-service/) · [Static Web Apps documentation](https://learn.microsoft.com/en-us/azure/static-web-apps/) · [Azure SQL documentation](https://learn.microsoft.com/en-us/azure/azure-sql/).

## Days 22–42: identity, storage and application behavior

**Learn:** Microsoft Entra ID, managed identities, Key Vault, Blob Storage and Queue Storage. Add caching or Cosmos DB as a focused experiment rather than replacing a working relational model by default.

**Build:** protect one API operation, use a managed identity for a supported Azure dependency, upload a note attachment and process a queued task. Compare one uncached read with a cached read and document invalidation behavior.

**Verify:** an unauthorized user is rejected; an authorized user succeeds; uploads remain available; a repeated queue message does not duplicate the business result. Show that a cache miss or unavailable cache has a defined fallback.

**Keep:** an access diagram and a short explanation of application permissions versus Azure resource permissions.

**References:** [Managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) · [Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) · [Storage](https://learn.microsoft.com/en-us/azure/storage/).

## Days 43–63: delivery and operations

**Learn:** continuous integration / continuous delivery (CI/CD), GitHub Actions, infrastructure as code and deployment verification. Use Bicep or Terraform to describe a small part of the environment. Learn Azure DevOps Pipelines next if the workplace uses it.

**Build:** test and build the application, deploy a versioned artifact, run a smoke check and practise rollback. Authenticate GitHub Actions to Azure with OpenID Connect (OIDC), scoped to the intended repository/environment and Azure resources. [Federated login guidance](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect).

**Verify:** a failing test blocks deployment; the deployed version is identifiable; the previous build can be restored; request telemetry remains available after deployment.

**Slots:** practise staging and swap if your App Service plan supports deployment slots. Standard, Premium and Isolated tiers support them; plan costs must be considered. A slot swap does not roll back database changes. [Staging slots](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots).

**Keep:** the pipeline, infrastructure definition, smoke-check results and a brief rollback runbook.

## Days 64–84: choose a deeper infrastructure track

Pick the track most relevant to your work, then explore the others later.

| Track | Exercise | Completion check |
| --- | --- | --- |
| Networking | Two subnets, restricted access, two VMs and a Standard Load Balancer | Stop one test backend and observe health-probe-driven routing |
| Containers | Docker image, Container Registry and Container Apps | Deploy a revision, verify it, and return traffic to the previous revision |
| Global delivery | Front Door Standard/Premium with two test origins | Demonstrate health-based failover and explain data consistency limits |
| Data modeling | Small Cosmos DB experiment | Explain partition-key choice and observe the cost of the chosen queries |

Azure Kubernetes Service (AKS) is an optional Kubernetes track, not a prerequisite for running production containers. Container Apps and App Service are also valid production choices. [Container platform comparison](https://learn.microsoft.com/en-us/azure/architecture/guide/choose-azure-container-service).

**Keep:** one failure demonstration, measured results and a service-choice explanation.

## Days 85–90: consolidate

Recreate one small environment from your saved definitions, deploy the app, diagnose a deliberately broken development request and practise a five-minute architecture explanation.

Review cost and remove disposable lab resources after preserving any required data. Summarize what you can now demonstrate and what still needs practice. Do not equate a working demo with proven production reliability.
