# Azure — learn by building

[← Upskill home](Home) · [90-day roadmap](Azure-90-Day-Roadmap) · [Practical labs](Azure-Practical-Labs) · [Service reference](Azure-Service-Reference)

**Goal:** build, deploy and operate a small React + .NET application while learning the Azure services behind it. Use one application throughout so each exercise adds a capability you can explain and demonstrate.

## The project

Build a simple learning tracker: create topics, record progress and attach notes or files.

```mermaid
flowchart LR
    U[Browser] --> R[React on Static Web Apps]
    R --> A[.NET API on App Service]
    A --> D[Azure SQL Database]
    A --> B[Blob Storage]
    A --> M[Application Insights]
    G[GitHub Actions] --> A
```

Start with the frontend, API and relational database. Add identity, telemetry and delivery automation early. Introduce queues, caching, containers or a second database only when the exercise has a clear purpose.

## Learning priorities

| Priority | Learn | Evidence you understand it |
| --- | --- | --- |
| 1. Foundations | Subscriptions, resource groups, regions, cost tracking | Explain where a resource lives, who can manage it and how it is billed |
| 2. A working app | App Service, Static Web Apps, Azure SQL | Create and read a record through the deployed interface |
| 3. Secure operation | Microsoft Entra ID, managed identities, Key Vault, monitoring | Reject unauthorized access and diagnose a failed request |
| 4. Repeatable delivery | GitHub Actions, infrastructure as code, rollback | Redeploy a tested build and restore a known-good version |
| 5. Targeted extensions | Blob/Queue Storage, Managed Redis, Cosmos DB | Explain the problem each addition solves |
| 6. Deeper infrastructure | Virtual networks, load balancing, containers, regional failover | Demonstrate a controlled failure and explain recovery limits |

## Changes from the original notes

- **Azure Active Directory is now Microsoft Entra ID.** Use the current name while recognizing the older terminology at work. [Naming reference](https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/new-name).
- **For new cache exercises, use Azure Managed Redis.** Azure Cache for Redis is retiring; consult the current migration guidance for existing installations. [Retirement guidance](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq).
- **AWS concepts transfer, but services are not interchangeable one-to-one.** Compare responsibility, networking, permissions and pricing as well as names. [Azure for AWS professionals](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/).
- **A roadmap is a practice plan, not a guarantee of production readiness.** Demonstrable exercises and clear trade-off explanations matter more than finishing a list of services.

## How to use this section

Follow the [90-day roadmap](Azure-90-Day-Roadmap), choose exercises from [Practical labs](Azure-Practical-Labs), and use the [Service reference](Azure-Service-Reference) when a name or architectural choice is unfamiliar.

For every lab, keep a short record: **what I built → how I verified it → what failed → what I learned → how I cleaned it up**. Use synthetic data in public learning notes.

Related learning: [OpenTelemetry](OpenTelemetry) · [Elastic interview preparation](Elastic-Interview-Prep).

Based on the original Apple Notes, edited and expanded. Microsoft references checked on 27 September 2026. This is learning documentation; no Azure resources have been provisioned.
