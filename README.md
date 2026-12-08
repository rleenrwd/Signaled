# Signaled

Signaled is an incident investigation and reporting system designed for agencies and operational teams. The planned workflow takes an event from intake and triage through investigation, evidence collection, supervisor review, and resolution, with a record of who did what and when.

**Status: In development.** The event draft workflow, SQL Server persistence, and data model for local accounts, roles, and permissions are in place. Feature development is temporarily paused while I complete focused C#/.NET projects that support Signaled’s next phase.

## What’s implemented

- **Event drafts:** An application service creates and saves incomplete drafts with a generated event number, creator ID, and timestamp. The `Event` entity supports draft edits and requires a title, description, and occurrence time before submission.
- **SQL Server persistence:** EF Core mappings and migrations support event drafts and the access data model. The database enforces unique event numbers and external account identifiers. SQL Server `rowversion` protects events and user accounts against stale updates.
- **Local accounts and access models:** The domain and database support creating and disabling local accounts, assigning roles, associating roles with permissions, and recording direct permission grants. The application defines a contract for checking current-user access. Entra sign-in, catalog seeding, and permission enforcement are planned.
- **Automated tests:** xUnit tests cover domain rules, application behavior, and SQL Server persistence, including uniqueness, foreign keys, and concurrency. The last recorded local run had **64 passing tests**.

## Planned MVP

### Event intake and investigation

- **Event intake and triage:** Expose authenticated API operations for draft creation, editing, and submission. Support an investigator’s submitted-event queue, requests for follow-up, and Contributor responses that preserve the original submission. Record triage outcomes and rationale, including closing review without a case and escalating an event into a formal investigation.
- **Case management:** Create a case from an eligible triage decision, preserve its originating event, and link or unlink additional events with history. Support assignment and reassignment to active investigators, priority, due dates, workload views, and recorded status transitions.
- **Investigation work:** Record notes, findings, and supporting rationale with author and timestamp. Preserve revisions and corrections and show a chronological activity history.
- **Evidence:** Attach files to events, follow-up responses, and cases. Validate file types and sizes, store file bytes privately, and track metadata in SQL. Check access against the parent record before serving a download. Audit downloads, corrections, and logical removal, and surface failed uploads and missing files.
- **Supervisor review and resolution:** Require a complete investigation before review. Protect review-controlled content while a case is awaiting a decision. Support return for more work, closure with a documented resolution, and reopening with a reason and preserved history.

### Access, search, and administration

- **Authentication and authorization:** Integrate Microsoft Entra ID sign-in with active local accounts and secure server-managed sessions. Seed the five approved roles and the human and service capability catalog. Enforce action permissions and record-level access across individual reads, lists, files, search, counts, and summaries.
- **Administration:** Manage users, role assignments, permitted direct grants, and service identities. Apply account disablement and service revocation while preserving historical attribution. Allow administrators to edit approved runtime settings within deployment limits.
- **Audit:** Record significant business and security actions with the actor, timestamp, affected record, and correlation ID where applicable. Commit required audit records with the business change and preserve append-only history for authorized review.
- **Search and reporting:** Provide permission-scoped structured search with filtering, sorting, and bounded pagination. Add similar-incident search, workload and trend summaries, drill-down to supporting records, and basic export.
- **Web interface:** Implement the Overview dashboard, Events and Triage, event submission and follow-up, Cases and Investigation, Supervisor Review, Search, Audit, and administration for users, service identities, and configuration. The MVP targets desktop and laptop use.

### Azure architecture and deployment

| Service or component | Planned use |
| --- | --- |
| Microsoft Entra ID | Human sign-in, app-only identities for approved external sources, and managed identities for deployed workloads |
| Docker | Package the ASP.NET Core host and the separate .NET background worker |
| Azure Container Registry | Store versioned application and worker images |
| Azure Container Apps | Host and scale the application and background worker |
| Azure SQL Database | Store transactional records, access state, audit history, and durable work tracking |
| Azure Blob Storage | Store private evidence bytes and shared ASP.NET Core Data Protection keys |
| Azure Service Bus | Deliver asynchronous ingestion and indexing work and retain dead-lettered messages for investigation |
| Azure AI Search | Maintain a derived vector index for similar-incident search over approved text |
| Azure Key Vault | Store deployment secrets and protect shared Data Protection keys |
| Azure App Configuration | Centralize approved non-secret environment settings |
| OpenTelemetry, Application Insights, and Azure Monitor | Capture correlated logs, traces, metrics, dependency health, and alerts |
| KQL | Investigate failures, queue backlog, and processing outcomes across components |
| Bicep and GitHub Actions | Provision environments and automate builds, tests, image publishing, and deployment using federated credentials |

**Reliable background processing.** Approved sources receive an operation reference after Signaled durably accepts their request. SQL outbox records track work awaiting delivery. The worker validates and deduplicates work, records outcomes, and distinguishes transient failures from permanent failures. The workflow includes bounded retries, dead-letter inspection, correction, and authorized replay.

**Permission-aware similarity search.** The worker builds the search index from approved SQL records. The application checks each candidate against current SQL access rules before showing it. Structured search and investigation remain available during similarity-search outages.

**Release and recovery.** The deployment plan includes controlled migrations, liveness and readiness checks, graceful shutdown, smoke tests, reproducible performance checks, rollback, and SQL and Blob recovery drills.

## Backend structure

The backend uses **C#, .NET 10, ASP.NET Core, EF Core, SQL Server, and xUnit**. The API is the primary application in a modular monolith. The planned worker will use the same application and domain rules for asynchronous work.

| Project | Responsibility |
| --- | --- |
| `Signaled.Domain` | Entities, business rules, and state transitions |
| `Signaled.Application` | Use cases and interfaces for persistence, identity, and other dependencies |
| `Signaled.Infrastructure` | EF Core mappings, migrations, and SQL Server implementations |
| `Signaled.Api` | ASP.NET Core host and dependency registration |

The solution is at `backend/Signaled.slnx`. Application projects are under `backend/src/`, and tests are under `backend/tests/`. The current development branch is [`working`](https://github.com/rleenrwd/Signaled/tree/working).

## Build and test locally

Use the **.NET 10 SDK**. The SQL Server integration tests expect a local SQL Server Express instance at `localhost\SQLEXPRESS` and a Windows account that can create and drop test databases. The fixture creates a uniquely named test database, applies the migrations, and removes the database during cleanup.

From the repository root:

```bash
cd backend
dotnet build Signaled.slnx
dotnet test Signaled.slnx
```

To run just the Domain and Application tests without SQL Server, run these from `backend`:

```bash
dotnet test tests/Signaled.Domain.Tests/Signaled.Domain.Tests.csproj
dotnet test tests/Signaled.Application.Tests/Signaled.Application.Tests.csproj
```