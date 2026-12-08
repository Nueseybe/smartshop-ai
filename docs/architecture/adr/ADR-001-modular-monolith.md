# ADR-001 — Adopt a Modular Monolith Architecture

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-001 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI is an AI-assisted product discovery
and comparison platform targeting the Swiss market.

The initial MVP requires product management,
commercial offer comparison, semantic search,
identity management, and AI-assisted recommendations.

The architecture must support these capabilities
while remaining manageable for a single developer.

The project requires clear business boundaries,
transactional consistency, maintainability,
and incremental scalability without premature
distributed system complexity.

## 2. Decision Drivers

- Limited initial development resources.
- Rapid and incremental MVP delivery.
- Clear business module responsibilities.
- Strong transactional consistency.
- Maintainable and testable application code.
- Controlled infrastructure and operational costs.
- Independent frontend and backend deployment.
- Future architectural extensibility.
- Avoidance of premature distributed complexity.

## 3. Considered Alternatives

### Option A — Traditional Monolith

A single backend application organized primarily
around technical layers.

Advantages:

- Simple initial implementation.
- Straightforward deployment.
- Direct local communication.
- Low infrastructure overhead.

Disadvantages:

- Business boundaries may become unclear.
- Increased risk of cross-domain coupling.
- More difficult feature isolation as complexity grows.

### Option B — Modular Monolith

A single deployable backend application organized
into explicit business modules.

Advantages:

- Clear domain ownership.
- Local transactional consistency.
- Lower operational complexity than microservices.
- Independent module testing.
- Controlled future service extraction.

Disadvantages:

- Backend modules share deployment boundaries.
- Independent module scaling is limited.
- Module boundaries require active enforcement.

### Option C — Microservices

Independently deployable services with explicit
network-based communication and data ownership.

Advantages:

- Independent service deployment.
- Independent scaling.
- Potentially stronger operational isolation.

Disadvantages:

- Increased infrastructure complexity.
- Distributed transaction challenges.
- Network failure handling.
- More complex observability and testing.
- Higher initial operational overhead.

## 4. Decision

SmartShop AI shall adopt a modular monolith
architecture for the initial backend.

FastAPI shall provide the backend application
runtime.

The frontend and backend shall remain separate
deployable applications.

The backend shall contain the following modules:

| Module | Responsibility |
|---|---|
| Identity | Local user identity and access coordination |
| Catalog | Canonical product and category management |
| Offers | Merchant and commercial offer management |
| Search | Keyword, structured, and semantic retrieval |
| Assistant | AI orchestration and authorized tools |
| Administration | Protected administrative operations |
| Health | Application and dependency health checks |

The business modules shall communicate through
explicit application service interfaces.

A module shall not directly modify another
module's owned business records through
uncontrolled repository access.

Cross-module business operations may participate
in a shared PostgreSQL transaction when required.

The architecture shall not require independent
databases for every backend module during the MVP.

### Architecture Overview

```mermaid
flowchart TD
    User["User"]
    Web["Next.js Frontend and BFF"]
    Auth["Keycloak"]
    API["FastAPI Modular Monolith"]
    AI["Gemini API"]
    DB["PostgreSQL and pgvector"]

    subgraph Backend["Business Modules"]
        Identity["Identity"]
        Catalog["Catalog"]
        Offers["Offers"]
        Search["Search"]
        Assistant["Assistant"]
        Admin["Administration"]
        Health["Health"]
    end

    User --> Web
    Web --> Auth
    Web --> API
    API --> Backend

    Assistant --> Search
    Search --> Catalog
    Search --> Offers

    Identity --> DB
    Catalog --> DB
    Offers --> DB
    Search --> DB

    Assistant --> AI
    Search --> AI
```

### Deferred Infrastructure

Temporal and Redis shall not be mandatory
infrastructure components for the initial MVP.

They may be introduced when approved business
requirements or measured workloads justify
additional operational complexity.

## 5. Consequences

### Positive Consequences

- Reduced initial deployment complexity.
- Clearer business domain organization.
- Local ACID transaction support.
- Simplified integration testing.
- Lower initial operational overhead.
- Incremental feature development.
- Potential future service extraction.

### Negative Consequences

- Backend modules share the same runtime boundary.
- Resource-intensive workloads may affect other modules.
- Independent module deployment is not available.
- Poorly enforced boundaries may create internal coupling.
- A shared database requires disciplined data ownership.

### Mitigations

- Define explicit module interfaces.
- Maintain clear entity ownership.
- Prevent circular module dependencies.
- Use bounded database transactions.
- Apply request and resource limits.
- Establish module-level observability.
- Review cross-module dependencies.
- Evaluate service extraction using measured evidence.

## 6. Implementation Plan

1. Establish the FastAPI application foundation.
2. Create the approved backend module structure.
3. Define common database and configuration infrastructure.
4. Implement business logic within responsible modules.
5. Expose operations through application service interfaces.
6. Establish unit and integration testing.
7. Configure module-level logging and monitoring.
8. Introduce additional infrastructure only when justified.

The initial backend structure shall follow:

```text
apps/api/app/
├── api/
├── core/
├── db/
└── modules/
    ├── identity/
    ├── catalog/
    ├── offers/
    ├── search/
    ├── assistant/
    ├── administration/
    └── health/
```

## 7. Validation Criteria

- Backend modules have explicit responsibilities.
- Business entity ownership matches the ERD.
- Cross-module operations use approved interfaces.
- No uncontrolled circular dependencies exist.
- Shared transactions preserve business invariants.
- The backend can be deployed as one application.
- Modules support isolated unit testing.
- Cross-module integration tests verify interactions.
- Resource-intensive operations have appropriate limits.

## 8. Reconsideration Triggers

The modular monolith decision shall be reviewed if:

- A module requires significantly different scaling.
- Resource isolation cannot be achieved adequately.
- Independent release cycles become necessary.
- Measured workloads exceed the shared deployment model.
- Operational requirements justify service separation.
- A stable business boundary can be extracted safely.

Service extraction shall require a new ADR
or an explicitly superseding decision.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
- [System Design Document](../SDD.md)
  - Sections 3, 4, 5, 13, 15, and 18.
- [Database Design Document](../ERD.md)
  - Sections 4, 14, 15, and 17.
- DB-DEC-002 — Shared modular-monolith database.
- DB-DEC-035 — Application service transaction ownership.
- DB-DEC-043 — Temporal candidate.
- DB-DEC-044 — Redis candidate.
- SSAI-007 — Monorepo Initialization.
- SSAI-009 — FastAPI Setup.
- SSAI-010 — PostgreSQL and Docker.
- DB-ADR-C12 — Deferred workflow and caching infrastructure.