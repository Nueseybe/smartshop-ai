# ADR-003 — Select the Frontend and Backend Technology Stack

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-003 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI is an AI-assisted product discovery
and comparison platform requiring a maintainable
frontend, a reliable backend, structured data
validation, and external AI integration.

The initial MVP shall support responsive product
discovery, commercial offer comparison, user
authentication, administrative operations, and
AI-assisted recommendations.

The technology stack shall support incremental
development, automated testing, and independent
frontend and backend deployments.

## 2. Decision Drivers

- Existing React, TypeScript, Python, and FastAPI experience.
- Developer productivity.
- Strong typing and structured validation.
- Search engine accessibility for public catalog pages.
- Responsive and accessible user interfaces.
- Secure server-side authentication boundaries.
- AI and embedding provider integration.
- REST and OpenAPI compatibility.
- Automated testing capabilities.
- Containerized deployment.
- Long-term maintainability.

## 3. Considered Alternatives

### Frontend Alternatives

| Alternative | Advantages | Disadvantages |
|---|---|---|
| Next.js with React | Integrated routing, server rendering, server-side functionality | Additional rendering and caching complexity |
| React with Vite | Lightweight client application and flexible configuration | Additional infrastructure for SSR and BFF |
| Angular | Comprehensive framework and established conventions | Higher initial learning and configuration effort |
| Nuxt with Vue | Integrated routing and server rendering | Requires adoption of a different frontend ecosystem |

### Backend Alternatives

| Alternative | Advantages | Disadvantages |
|---|---|---|
| FastAPI | Python typing, Pydantic validation, OpenAPI, async support | Requires explicit architecture and persistence decisions |
| Django with DRF | Integrated ORM, administration, and application conventions | Additional adaptation to the proposed persistence and service architecture |
| NestJS | Structured TypeScript architecture and dependency injection | Python-based AI integration may require additional boundaries |
| Express.js | Flexible and lightweight | More manual validation, documentation, and architecture configuration |

## 4. Decision

SmartShop AI shall adopt the following application
technology stack.

### Frontend

| Technology | Responsibility |
|---|---|
| Next.js | Application framework and server-side BFF |
| React | Component-based user interfaces |
| TypeScript | Static type checking |
| Tailwind CSS | Responsive user interface styling |
| Vitest | Frontend unit testing |
| React Testing Library | Component behavior testing |
| Playwright | End-to-end testing |

### Backend

| Technology | Responsibility |
|---|---|
| Python | Backend programming language |
| FastAPI | REST API framework |
| Pydantic | Request, response, and configuration validation |
| Uvicorn | ASGI application server |
| SQLAlchemy | Database persistence |
| Alembic | Database schema migrations |
| pytest | Backend automated testing |
| HTTPX | HTTP integration and test clients |

### Supporting Technologies

| Technology | Responsibility |
|---|---|
| PostgreSQL | Authoritative relational database |
| pgvector | Semantic vector retrieval |
| Keycloak | Identity and access management |
| Google Gemini | AI model capabilities |
| Google ADK | Proposed agent orchestration |
| Docker | Containerized development and deployment |
| GitHub Actions | Continuous integration |
| Google Cloud | Proposed production infrastructure |

Detailed persistence, authentication, search,
AI, deployment, and testing decisions shall be
documented in their corresponding ADRs.

### Frontend Architecture

The frontend shall use the Next.js App Router.

Server Components shall be preferred where
interactive browser state is not required.

Client Components shall support interactive
operations, including product filters,
comparison controls, and conversational
assistant interfaces.

The BFF shall coordinate authorized backend
requests and server-side session handling.

The frontend shall not directly access core
business database tables or external AI services.

A dedicated session storage boundary may be
introduced according to the authentication ADR.

Private and user-specific responses shall not
be exposed through shared public caches.

### Backend Architecture

FastAPI shall provide the modular monolith
backend defined in ADR-001.

The application shall separate:

- API request and response schemas.
- Application services.
- Business validation.
- Database repositories.
- ORM persistence models.
- External provider adapters.

Pydantic validation shall complement rather
than replace business rules and database
integrity constraints.

Asynchronous operations shall use compatible
non-blocking libraries.

Blocking or CPU-intensive work shall not
execute directly on the application event loop.

### Technology Boundaries

```mermaid
flowchart TD
    Browser["Browser"]
    Web["Next.js and React"]
    BFF["Server-side BFF"]
    API["FastAPI REST API"]
    Services["Application Services"]
    Persistence["SQLAlchemy"]
    DB["PostgreSQL and pgvector"]
    AI["Gemini Provider Adapter"]
    Identity["Keycloak"]

    Browser --> Web
    Web --> BFF
    BFF --> API
    BFF --> Identity

    API --> Services
    Services --> Persistence
    Persistence --> DB
    Services --> AI
```

The frontend and backend shall communicate
through version-controlled API contracts.

Language-specific implementation details
shall remain inside their responsible
application boundaries.

### Dependency Version Policy

Exact framework, runtime, and library versions
shall be selected during implementation.

The selected versions shall:

- Be mutually compatible.
- Receive appropriate security support.
- Be recorded in dependency manifests.
- Use reproducible lockfile or equivalent strategies.
- Be verified through automated tests.

The project shall not depend on uncontrolled
latest-version installations.

## 5. Consequences

### Positive Consequences

- Reuse of existing development experience.
- Clear frontend and backend responsibilities.
- Strong compile-time frontend type checking.
- Structured runtime backend validation.
- Integrated API documentation.
- Direct compatibility with Python AI tooling.
- Independent frontend and backend deployment.
- Established automated testing ecosystems.

### Negative Consequences

- Two programming language ecosystems must be maintained.
- Next.js rendering and caching require careful configuration.
- Frontend and backend API contracts may diverge.
- Asynchronous backend code introduces concurrency concerns.
- Dependency upgrades require coordinated verification.

### Mitigations

- Generate or validate frontend types from OpenAPI contracts.
- Define explicit rendering and caching policies.
- Maintain reproducible dependency configurations.
- Validate application boundaries.
- Apply bounded asynchronous operations.
- Establish automated unit and integration testing.
- Review security-sensitive dependencies regularly.

## 6. Implementation Plan

1. Establish the monorepo workspace.
2. Initialize Next.js with TypeScript and Tailwind CSS.
3. Establish the frontend application structure.
4. Initialize the FastAPI backend.
5. Configure Pydantic-based application settings.
6. Establish API and service boundaries.
7. Configure persistence infrastructure.
8. Implement initial health endpoints.
9. Configure automated test tooling.
10. Verify independent application builds.

Exact commands and package versions shall be
defined during the corresponding implementation
tasks.

## 7. Validation Criteria

- Frontend builds successfully.
- TypeScript type checking succeeds.
- Responsive components are supported.
- FastAPI starts successfully.
- Request validation rejects invalid inputs.
- OpenAPI documentation is generated.
- Frontend and backend communicate through approved APIs.
- Database credentials remain server-side.
- External AI credentials remain backend-only.
- Unit and integration tests execute successfully.
- Both applications are independently containerizable.

## 8. Reconsideration Triggers

The technology stack shall be reviewed if:

- Required framework capabilities become unavailable.
- Security support becomes insufficient.
- Measured performance cannot satisfy requirements.
- Dependency maintenance becomes disproportionate.
- AI integration requirements materially change.
- Framework limitations prevent required functionality.

Technology replacement shall require a reviewed
architecture decision and migration plan.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - FR-007 through FR-010.
  - FR-016 through FR-022.
  - FR-038 and FR-039.
- [System Design Document](../SDD.md)
  - Sections 5, 6, 8, 11, 15, and 17.
- [Database Design Document](../ERD.md)
  - Sections 14, 15, and 16.
- [ADR-001 — Modular Monolith](ADR-001-modular-monolith.md)
- [ADR-002 — Monorepo](ADR-002-monorepo.md)
- SSAI-008 — Next.js Setup.
- SSAI-009 — FastAPI Setup.
- SSAI-011 — Health Check and Tests.
- SSAI-012 — CI Pipeline.

### External References

- Next.js: https://nextjs.org/docs
- React: https://react.dev/
- TypeScript: https://www.typescriptlang.org/docs/
- Tailwind CSS: https://tailwindcss.com/docs
- FastAPI: https://fastapi.tiangolo.com/
- Pydantic: https://docs.pydantic.dev/
- SQLAlchemy: https://docs.sqlalchemy.org/
