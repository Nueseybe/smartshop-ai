# ADR-010 — Select the Initial Cloud Deployment Architecture

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-010 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI requires a production deployment
architecture supporting independent frontend
and backend applications, persistent relational
storage, external AI integration, authentication,
and automated verification.

The initial infrastructure must remain manageable
for a single developer while supporting secure
deployment and incremental scalability.

The deployment architecture shall avoid unnecessary
operational complexity during MVP development.

## 2. Decision Drivers

- Independent frontend and backend deployments.
- Reproducible containerized environments.
- Managed application infrastructure.
- Secure service-to-service communication.
- Managed PostgreSQL availability.
- Compatibility with pgvector.
- Secure credential management.
- Automated build and deployment workflows.
- Controlled infrastructure costs.
- Incremental scalability.
- Swiss market deployment considerations.
- Operational observability.
- Controlled database schema migrations.

## 3. Considered Alternatives

### Option A — Virtual Machine Deployment

Deploy the applications and supporting services
on manually managed cloud virtual machines.

Advantages:

- Full operating system control.
- Flexible service configuration.
- Potentially predictable resource allocation.

Disadvantages:

- Operating system maintenance.
- Manual deployment coordination.
- Additional scaling and recovery configuration.
- Increased operational responsibilities.

### Option B — Google Cloud Run

Deploy the frontend and backend as independently
managed containerized services.

Advantages:

- Managed container execution.
- Independent application scaling.
- Reduced infrastructure maintenance.
- Integration with Google Cloud services.
- Configurable request and resource limits.
- Revision-based application deployment.

Disadvantages:

- Platform-specific deployment constraints.
- Potential cold-start latency.
- Ephemeral local filesystem.
- Connection management requires careful planning.
- Long-running background work requires
  appropriate execution mechanisms.

### Option C — Google Kubernetes Engine

Deploy application containers through
managed Kubernetes infrastructure.

Advantages:

- Flexible workload orchestration.
- Advanced networking and deployment controls.
- Independent workload scaling.
- Support for complex service architectures.

Disadvantages:

- Increased initial configuration.
- Additional operational responsibilities.
- Kubernetes resource and policy management.
- Greater complexity than required by the MVP.

### Option D — Alternative Managed Platforms

Deploy using another managed cloud platform
or combination of frontend and backend
hosting providers.

Advantages:

- Potentially convenient application hosting.
- Alternative pricing and deployment models.
- Reduced dependency on a single provider ecosystem.

Disadvantages:

- Additional cross-provider integration.
- Potentially more complex network boundaries.
- Separate credential and monitoring systems.
- Requires a separate compatibility evaluation.

## 4. Decision

SmartShop AI shall use Google Cloud Platform
as its preferred initial production platform.

Google Cloud Run shall provide the initial
frontend and backend deployment architecture.

Cloud SQL for PostgreSQL shall provide the
preferred managed business database.

The initial architecture shall not require
a Kubernetes cluster.

Final infrastructure activation shall depend
on compatibility, security, privacy, and
cost validation.

### 4.1 Cloud Service Inventory

| Service | Responsibility |
|---|---|
| Cloud Run | Frontend and backend application execution |
| Cloud SQL for PostgreSQL | Authoritative business database |
| Artifact Registry | Versioned container image storage |
| Secret Manager | Protected application credentials |
| Cloud Run Jobs | Controlled migration and batch execution |
| Cloud IAM | Infrastructure access control |
| Workload Identity Federation | Short-lived CI/CD authentication |
| Cloud Logging | Centralized application logs |
| Cloud Monitoring | Operational metrics and alerts |
| Cloud Trace | Distributed request tracing |

External Gemini and Keycloak integration
shall retain the boundaries defined in
ADR-009 and ADR-006.

### 4.2 Deployment Architecture

```mermaid
flowchart TD
    User["User Browser"]
    Web["Cloud Run - Next.js and BFF"]
    API["Cloud Run - FastAPI"]
    SQL["Cloud SQL PostgreSQL"]
    IDP["Keycloak"]
    AI["Gemini Provider"]
    Secrets["Secret Manager"]
    Registry["Artifact Registry"]
    Jobs["Cloud Run Migration Job"]
    CI["GitHub Actions"]
    WIF["Workload Identity Federation"]
    Ops["Cloud Logging Monitoring and Trace"]

    User -->|HTTPS| Web
    User -->|OIDC redirects| IDP
    Web -->|OIDC communication| IDP
    Web -->|IAM and application authorization| API
    API -->|Encrypted database connection| SQL
    API -->|Approved provider requests| AI

    Web --> Secrets
    API --> Secrets
    Jobs --> Secrets
    Jobs --> SQL

    CI --> WIF
    WIF --> Registry
    WIF --> Web
    WIF --> API
    WIF --> Jobs

    Registry --> Web
    Registry --> API
    Registry --> Jobs

    Web --> Ops
    API --> Ops
    Jobs --> Ops
```

The diagram represents the proposed logical
deployment architecture.

Network topology, service identities,
provider access mechanisms, and identity
hosting shall receive implementation review.

### 4.3 Region Strategy

The preferred initial application region
shall be:

    europe-west6 — Zurich, Switzerland

Regional application and database placement
shall consider:

- Service availability.
- Database extension compatibility.
- User request latency.
- Infrastructure pricing.
- Backup location.
- Data processing requirements.
- External provider connectivity.

Deployment in a Swiss region shall not be
interpreted as automatic Swiss data residency
for every external service or data flow.

The locations of AI processing, identity
storage, telemetry, and backups shall be
reviewed separately.

### 4.4 Container Strategy

The frontend and backend shall use
independently buildable Docker images.

Each image shall contain only the
dependencies required for its workload.

Container configuration shall support:

- Reproducible builds.
- Explicit dependency versions.
- Controlled base images.
- Appropriate non-root execution.
- Environment-based configuration.
- Minimal unnecessary runtime dependencies.
- Graceful process termination.
- Applicable health verification.

Secrets shall not be embedded in container
images or build arguments.

Containers shall follow the Cloud Run
runtime contract, including the applicable
port and request handling requirements.

### 4.5 Frontend Deployment

The Next.js application shall run as a
separate Cloud Run service.

The frontend service shall support:

- Public catalog access.
- Server-side rendering.
- Backend-for-Frontend operations.
- Protected server-side session handling.
- Authorized backend API requests.

Browser requests shall use HTTPS.

The frontend shall not receive unrestricted
access to core business database tables.

Any approved BFF session persistence shall
retain a separate storage and access boundary.

Process-local session storage shall not be
treated as durable production persistence.

### 4.6 Backend Deployment

The FastAPI modular monolith shall run as
an independently deployed Cloud Run service.

The backend shall require approved
infrastructure-level invocation permissions.

Public application requests shall normally
pass through the Next.js BFF.

The backend shall independently enforce
application authentication, authorization,
validation, and business rules.

IAM-protected invocation shall not be
confused with private network ingress.

The final ingress and network connectivity
configuration shall be validated during
deployment implementation.

### 4.7 Service-to-Service Authentication

Infrastructure authentication and end-user
authentication shall remain separate.

The frontend workload shall use its approved
Google Cloud service identity to invoke
the backend Cloud Run service.

The backend service shall grant invocation
permissions only to approved callers.

Where applicable, requests shall carry:

    X-Serverless-Authorization: Bearer GOOGLE_ID_TOKEN

For authenticated business operations:

    Authorization: Bearer KEYCLOAK_ACCESS_TOKEN

The Google identity token shall authenticate
the calling infrastructure workload.

The Keycloak access token shall represent
the end-user authorization context.

FastAPI shall independently validate the
application access token.

The Google identity token shall not be
interpreted as an application user token.

### 4.8 Managed Database Strategy

Cloud SQL for PostgreSQL shall provide
the preferred production business database.

The database configuration shall support:

- Approved PostgreSQL and pgvector versions.
- Encrypted database connectivity.
- Restricted database roles.
- Controlled connection pools.
- Backup and recovery procedures.
- Appropriate storage configuration.
- Database monitoring.
- Controlled schema migration execution.

Public unrestricted database access
shall not be permitted.

The final connection mechanism shall
be evaluated using supported Cloud SQL
connectivity options.

Production authentication and networking
configuration remain implementation decisions.

### 4.9 Database Connection Management

Backend instances shall use bounded
database connection pools.

Connection capacity planning shall consider:

- Maximum application instance counts.
- Worker processes per instance.
- Pool size and overflow configuration.
- Concurrent application revisions.
- Migration job connections.
- Administrative connections.
- Other approved database workloads.

Cloud Run instance limits shall not be
treated as the sole database protection.

Database access shall retain independent
resource and timeout controls.

### 4.10 Keycloak Hosting Strategy

Keycloak shall remain the identity provider
defined in ADR-006.

The final Keycloak hosting topology
shall remain an open architecture decision.

Candidate environments may include:

- A separately managed virtual machine.
- An appropriate container hosting environment.
- Another reviewed identity hosting arrangement.

The selected environment shall support:

- Persistent identity storage.
- Secure HTTPS communication.
- Appropriate availability.
- Backup and recovery.
- Supported deployment behavior.
- Secure administrative access.
- Correct session and clustering behavior.

Keycloak shall not be placed on Cloud Run
without validating its runtime, persistence,
and operational requirements.

### 4.11 Environment Strategy

The project shall distinguish:

| Environment | Responsibility |
|---|---|
| Local | Developer implementation and debugging |
| CI/Test | Isolated automated verification |
| Production | Deployed application workloads |

A separate staging environment may be
introduced when deployment risk justifies it.

Environment isolation shall include
appropriate database access, service
identities, secrets, and configuration.

Production resources shall not be used
as unrestricted test environments.

### 4.12 Secret Management

Production credentials shall use approved
Secret Manager integration.

Protected credentials may include:

- Database authentication information.
- OIDC confidential client credentials.
- AI provider credentials where applicable.
- Session protection configuration.
- Other approved external service credentials.

Secret access shall follow least privilege.

Secrets shall not be committed to Git,
embedded in frontend bundles, or exposed
through unrestricted logs.

Production secret versions and rotation
behavior shall receive explicit review.

### 4.13 Infrastructure Identity Strategy

Separate identities shall be established
for relevant workloads.

Representative identities include:

| Identity | Responsibility |
|---|---|
| Web runtime | Invoke API and access approved web secrets |
| API runtime | Access approved database and provider resources |
| Migration job | Execute approved database migrations |
| CI/CD deployer | Publish images and manage approved deployments |

Infrastructure identities shall receive
only the permissions required for their
approved responsibilities.

Runtime identities shall not automatically
receive deployment administration privileges.

Cloud IAM roles and database roles shall
be treated as separate access control layers.

### 4.14 CI/CD Authentication

GitHub Actions shall use Workload Identity
Federation for approved Google Cloud
deployment authentication.

Long-lived service account keys shall
not be required for normal CI/CD execution.

Federation configuration shall restrict
trusted repository identities and applicable
branch or deployment environment claims.

Deployment workflows shall receive
minimal required permissions.

Production deployment shall require
an explicitly approved release policy.

The foundation CI pipeline shall not
automatically activate production resources.

### 4.15 Artifact Management

Artifact Registry shall store approved
frontend and backend container images.

Images shall be traceable to:

- Source repository.
- Git commit.
- Applicable build workflow.
- Build configuration.
- Release or revision identifier.

Production deployment shall reference
an immutable image digest or an
equivalently controlled immutable artifact.

Mutable latest tags shall not be the
sole source of deployment identity.

### 4.16 Database Migration Deployment

Alembic migrations shall execute through
a controlled migration process.

Cloud Run Jobs shall provide the preferred
initial migration execution mechanism.

The migration workload shall use a
restricted migration identity separate
from ordinary application runtime access.

Application instances shall not automatically
execute schema migrations during startup.

Migration execution shall be serialized
through an approved coordination mechanism.

Deployment workflows shall verify migration
completion before activating changes that
depend on the new schema.

Destructive changes shall require
explicit compatibility and recovery planning.

### 4.17 Scaling Strategy

Cloud Run frontend and backend services
shall scale independently.

Initial instance counts, CPU allocations,
memory allocations, and concurrency values
shall remain provisional.

The approved configuration shall consider:

- Representative application workloads.
- Cold-start behavior.
- Database connection limits.
- AI provider latency.
- Request concurrency.
- Resource isolation.
- Operational costs.

The initial deployment shall prefer
bounded resource consumption.

Higher capacity shall be introduced
using measured evidence rather than
unrestricted scaling.

### 4.18 Timeout and Health Strategy

The deployment architecture shall preserve
the approved application deadline hierarchy.

External provider operations shall not
consume the entire upstream request budget.

Health endpoints shall include:

    /health/live
    /health/ready

Liveness verification shall identify
application process health.

Readiness verification shall represent
applicable dependency readiness.

Cloud Run startup and liveness configuration
shall be mapped to supported platform
capabilities during implementation.

An application readiness endpoint shall
not automatically be assumed to control
platform traffic routing.

### 4.19 Release and Rollback Strategy

Application deployments shall use
controlled Cloud Run revisions.

The release process shall support:

- Verified container artifacts.
- Deployment verification.
- Health and smoke testing.
- Controlled traffic activation.
- Revision identification.
- Application rollback procedures.

Database changes shall remain compatible
with the intended deployment transition.

Application revision rollback shall not
be interpreted as automatic database
schema rollback.

Database recovery shall follow separately
approved migration and restoration procedures.

### 4.20 Infrastructure Configuration Strategy

Production infrastructure configuration
shall be version-controlled where appropriate.

The selected management approach may
include reviewed deployment scripts
or Infrastructure as Code.

Terraform is an eligible candidate but
is not mandatory for the foundation sprint.

The final configuration approach shall
be selected before reproducible
production provisioning is required.

### 4.21 Observability Strategy

Application services and migration jobs
shall provide controlled operational
observability.

Relevant signals include:

- Request latency.
- Request failure rates.
- Instance counts.
- CPU and memory utilization.
- Database connection usage.
- Database query latency.
- AI provider latency and failures.
- Migration execution status.
- Deployment revision information.

OpenTelemetry-based instrumentation
shall follow ADR-012.

Sensitive application data shall be
excluded from unrestricted telemetry.

### 4.22 Cost Management

The project shall establish an approved
monthly infrastructure budget before
production activation.

Cost planning shall consider:

- Cloud Run execution.
- Minimum instance configuration.
- Cloud SQL instance and storage.
- Database backups.
- Container image storage.
- Network traffic.
- Logging and monitoring.
- External AI provider usage.
- Keycloak hosting.

Budget alerts shall be configured
where appropriate.

Billing alerts shall not be interpreted
as guaranteed spending limits.

Application-level usage controls and
resource limits shall complement
infrastructure cost monitoring.

## 5. Consequences

### Positive Consequences

- Reduced initial infrastructure maintenance.
- Independent frontend and backend scaling.
- Managed application execution.
- Managed relational database infrastructure.
- Secure workload identity integration.
- Reproducible container deployment.
- Controlled migration execution.
- Compatibility with incremental growth.

### Negative Consequences

- Dependency on Google Cloud services.
- Potential cold-start latency.
- Cloud SQL introduces ongoing resource costs.
- Database connection capacity requires planning.
- Cloud service configuration requires maintenance.
- Keycloak hosting requires separate evaluation.
- Regional and provider capabilities may differ.

### Mitigations

- Preserve portable Docker images.
- Maintain explicit provider adapters.
- Configure bounded application scaling.
- Establish database connection budgets.
- Use least-privilege workload identities.
- Protect credentials through Secret Manager.
- Implement deployment verification.
- Establish backup and recovery procedures.
- Monitor resource consumption and costs.

## 6. Implementation Plan

1. Establish reproducible local Docker workflows.
2. Implement independent application builds.
3. Configure automated CI verification.
4. Evaluate production service compatibility.
5. Establish an approved infrastructure budget.
6. Provision the approved Google Cloud environment.
7. Configure workload identities and permissions.
8. Configure Artifact Registry.
9. Configure Secret Manager.
10. Provision the approved Cloud SQL environment.
11. Configure controlled migration execution.
12. Deploy the backend Cloud Run service.
13. Deploy the frontend Cloud Run service.
14. Verify secure service-to-service communication.
15. Integrate the approved Keycloak environment.
16. Configure observability and cost monitoring.
17. Verify deployment and recovery procedures.

Production deployment shall occur during
the applicable approved release milestone.

The foundation sprint shall not require
activation of paid production infrastructure.

## 7. Validation Criteria

- Both applications build independently.
- Container images contain no embedded secrets.
- Cloud Run services satisfy runtime requirements.
- Unauthorized backend invocation is rejected.
- Application authentication remains independent
  of infrastructure authentication.
- Database connections use approved secure transport.
- Runtime and migration database roles remain separate.
- Required database extensions are available.
- CI/CD authentication uses approved short-lived identities.
- Production artifacts are traceable to Git commits.
- Migration execution completes through controlled jobs.
- Application revisions support controlled release transitions.
- Database connection usage remains within approved limits.
- Operational failures are observable.
- Backup and restoration procedures are verified.
- Infrastructure costs remain subject to approved controls.

## 8. Reconsideration Triggers

The deployment architecture shall be reviewed if:

- Cloud Run cannot satisfy required workload behavior.
- Resource isolation becomes insufficient.
- Sustained workloads require different cost optimization.
- Independent services require advanced orchestration.
- Required networking capabilities become unavailable.
- Data residency requirements cannot be satisfied.
- Keycloak operational requirements demand different hosting.
- Managed database limitations affect required functionality.

GKE, additional infrastructure services,
or an alternative cloud provider shall
require reviewed architecture decisions.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - NFR-005 through NFR-009.
  - NFR-012, NFR-021, and NFR-052 through NFR-055.
- [System Design Document](../SDD.md)
  - Sections 13, 14, 15, 16, 17, and 18.
- [Database Design Document](../ERD.md)
  - Sections 14, 15, and 16.
- [ADR-001 — Modular Monolith](ADR-001-modular-monolith.md)
- [ADR-002 — Monorepo](ADR-002-monorepo.md)
- [ADR-004 — Persistence Strategy](ADR-004-persistence-strategy.md)
- [ADR-006 — Keycloak and OIDC](ADR-006-keycloak-oidc.md)
- [ADR-009 — AI Agent Architecture](ADR-009-ai-agent-architecture.md)
- DB-OD-021 — Database connection pool sizing.
- DB-OD-023 — BFF session storage.
- DB-OD-024 — Keycloak hosting and storage.
- DB-OD-025 — Cloud SQL authentication.
- DB-OD-028 — Backup and recovery objectives.
- DB-OD-030 — Migration execution coordination.
- SSAI-006 — Development Environment.
- SSAI-010 — PostgreSQL and Docker.
- SSAI-011 — Health Check and Tests.
- SSAI-012 — CI Pipeline.

### External References

- Cloud Run:
  https://cloud.google.com/run/docs

- Cloud Run Locations:
  https://cloud.google.com/run/docs/locations

- Cloud SQL for PostgreSQL:
  https://cloud.google.com/sql/docs/postgres

- Artifact Registry:
  https://cloud.google.com/artifact-registry/docs

- Secret Manager:
  https://cloud.google.com/secret-manager/docs

- Workload Identity Federation:
  https://cloud.google.com/iam/docs/workload-identity-federation

- Cloud Run Jobs:
  https://cloud.google.com/run/docs/create-jobs
