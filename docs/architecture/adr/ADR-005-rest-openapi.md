# ADR-005 — Adopt REST and OpenAPI Contracts

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-005 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI requires a consistent communication
interface between its Next.js frontend, server-side
BFF, and FastAPI backend.

The API shall support product discovery, structured
filtering, offer comparison, user management,
administrative operations, and AI-assisted
recommendations.

The communication architecture must remain
maintainable, secure, testable, and compatible
with incremental application development.

## 2. Decision Drivers

- Clear frontend and backend boundaries.
- Standard HTTP communication.
- Explicit request and response contracts.
- Strong runtime data validation.
- TypeScript client compatibility.
- Automated API documentation.
- Predictable error handling.
- Backward-compatible API evolution.
- Authentication and authorization integration.
- Support for optional AI response streaming.
- Low initial operational complexity.

## 3. Considered Alternatives

### Option A — REST with OpenAPI

Resource-oriented HTTP APIs with machine-readable
OpenAPI contracts.

Advantages:

- Standard HTTP methods and status codes.
- Straightforward browser integration.
- Automatic API documentation.
- Client type generation.
- Established testing tools.
- Standard HTTP caching semantics.

Disadvantages:

- Some operations may require multiple requests.
- API contracts require explicit evolution policies.
- Complex operations may require dedicated endpoints.

### Option B — GraphQL

Schema-based API communication allowing clients
to request selected response fields.

Advantages:

- Flexible client-defined queries.
- Reduced unnecessary response fields.
- Strong schema definitions.

Disadvantages:

- Additional resolver architecture.
- Query complexity management.
- More involved authorization and caching policies.
- Additional infrastructure and testing requirements.

### Option C — gRPC

Contract-based remote procedure calls using
Protocol Buffers.

Advantages:

- Strongly typed service contracts.
- Efficient binary serialization.
- Native streaming capabilities.
- Suitable for internal service communication.

Disadvantages:

- Additional browser integration requirements.
- Increased tooling complexity for the initial MVP.
- Limited immediate benefit for the selected
  modular monolith architecture.

## 4. Decision

SmartShop AI shall adopt REST-based HTTP APIs
with OpenAPI contracts.

FastAPI shall generate the initial OpenAPI
specification from implemented route definitions,
request models, response models, and documented
security requirements.

JSON shall be the primary request and response
representation.

The detailed API contracts defined in the SDD
shall remain the initial design authority.

### 4.1 API Versioning

Business API endpoints shall use the version prefix:

    /api/v1

Health endpoints shall remain outside the business
API version namespace:

    /health/live
    /health/ready

Breaking changes shall require explicit versioning
or an approved compatibility migration.

Backward-compatible additions may remain within
the current API version.

### 4.2 HTTP Method Policy

| Method | Responsibility |
|---|---|
| GET | Retrieve resource representations |
| POST | Create resources or execute defined operations |
| PUT | Replace an entire resource representation |
| PATCH | Apply partial resource modifications |
| DELETE | Remove or deactivate resources according to the contract |

GET operations shall not intentionally modify
business state.

DELETE semantics shall follow the approved
resource lifecycle policy.

Product archival shall not automatically imply
physical database deletion.

### 4.3 Representative API Resources

| Method | Resource | Responsibility |
|---|---|---|
| GET | /api/v1/products | Product discovery |
| GET | /api/v1/products/{id} | Product details |
| GET | /health/live | Application liveness |
| GET | /health/ready | Application readiness |

Additional search, comparison, assistant, identity,
and administration endpoints shall follow the
approved API contracts in the SDD.

This ADR shall not introduce alternative endpoint
names that conflict with the existing design.

### 4.4 Request and Response Contracts

Pydantic models shall define backend request
validation and response serialization.

API schemas shall remain separate from
SQLAlchemy persistence models.

Public API responses shall expose only approved
fields.

The API representation shall preserve:

- Stable UUID identifiers.
- Explicit nullable fields.
- Decimal monetary values serialized as strings.
- CHF currency representation.
- ISO 8601 timestamps with timezone information.
- Commercial observation timestamps.
- Demonstration data classification.
- Source and freshness information where applicable.

Missing information shall not be silently
replaced with invented or misleading values.

### 4.5 HTTP Status Codes

| Status | Intended Meaning |
|---|---|
| 200 | Successful operation |
| 201 | Resource successfully created |
| 204 | Successful operation without response body |
| 400 | Invalid request or operation |
| 401 | Missing or invalid authentication |
| 403 | Authenticated but unauthorized operation |
| 404 | Resource unavailable or not found |
| 409 | Business or resource state conflict |
| 422 | Request validation failure |
| 429 | Request rate limit exceeded |
| 500 | Unexpected internal failure |
| 503 | Required service temporarily unavailable |

Exact status codes shall follow the operation-specific
contracts defined in the SDD.

Authentication-related 401 responses shall include
the applicable authentication challenge.

### 4.6 Error Handling

The API shall provide a consistent error contract.

The error representation shall support:

- Stable machine-readable error identifiers.
- Safe human-readable messages.
- Structured validation information.
- Request correlation identifiers where applicable.

The final error schema shall follow the approved
SDD API contract.

Errors shall not expose:

- Internal stack traces.
- Database credentials.
- Raw authentication tokens.
- Unrestricted SQL statements.
- Sensitive provider configuration.
- Unauthorized personal information.

### 4.7 Filtering, Sorting, and Pagination

Collection endpoints shall support the applicable
approved filtering and sorting contracts.

The backend shall validate:

- Supported filter fields.
- Filter operators.
- Sortable attributes.
- Sort directions.
- Pagination parameters.
- Maximum response sizes.

Pagination shall use deterministic ordering
with an appropriate stable tie-breaking strategy.

Mandatory search constraints shall remain
effective during retrieval and ranking.

The API shall not accept unrestricted SQL
expressions from clients.

### 4.8 Frontend and Backend Communication

The Next.js BFF shall coordinate authorized
backend API requests.

The browser shall not receive database credentials
or external AI provider credentials.

Backend responses shall be validated and
serialized through controlled contracts.

```mermaid
flowchart TD
    Browser["Browser"]
    Web["Next.js UI"]
    BFF["Next.js BFF"]
    API["FastAPI REST API"]
    Validation["Pydantic Validation"]
    Service["Application Services"]
    Repo["Module Repositories"]
    DB["PostgreSQL"]

    Browser --> Web
    Web --> BFF
    BFF --> API
    API --> Validation
    Validation --> Service
    Service --> Repo
    Repo --> DB
```

Authentication and authorization boundaries
shall follow ADR-006.

### 4.9 OpenAPI Contract Management

The implemented FastAPI OpenAPI specification
shall describe:

- API operations.
- Request parameters.
- Request schemas.
- Response schemas.
- Supported status codes.
- Authentication requirements.
- Documented error representations.

OpenAPI generation shall not replace contract
review or integration testing.

Custom responses and streaming operations
shall receive explicit documentation where
automatic generation is insufficient.

The project shall use reviewed OpenAPI
representations for frontend contract
verification or TypeScript type generation.

The exact generation tool shall be selected
during implementation.

Generated TypeScript types shall not be
considered a substitute for runtime validation.

### 4.10 API Contract Evolution

Backward-compatible changes may include:

- New optional response fields.
- New independent endpoints.
- New optional request parameters.

Potentially breaking changes include:

- Removing existing fields.
- Changing established field types.
- Changing nullable fields to mandatory fields.
- Removing supported operations.
- Changing established authorization semantics.
- Changing existing error contract behavior.

Contract changes shall receive compatibility
review and automated verification.

### 4.11 Streaming Strategy

The initial AI assistant shall support the
approved non-streaming response contract.

Server-Sent Events or compatible HTTP streaming
may be introduced according to FR-021.

Streaming shall preserve:

- Authentication and authorization.
- Controlled request timeouts.
- Resource limits.
- Cancellation handling.
- Grounded recommendation requirements.
- Documented error behavior.

Streaming shall not bypass backend validation
or authoritative evidence retrieval.

The exact streaming transport and event
contract remain implementation decisions.

### 4.12 Idempotency and Retry Safety

Automatic retries shall be limited to
operations that can safely be repeated.

Non-idempotent operations shall not be
retried blindly after uncertain outcomes.

Dedicated idempotency mechanisms may be
introduced for applicable write operations.

Request retry behavior shall follow the
transaction and reliability strategies
defined in the SDD and ERD.

### 4.13 API Caching Policy

Public catalog responses may use controlled
HTTP caching where appropriate.

Authenticated or personalized responses
shall not be exposed through shared public
caches.

Commercial price and availability caching
shall respect freshness requirements.

Caching shall not bypass authorization or
source eligibility checks.

## 5. Consequences

### Positive Consequences

- Predictable HTTP communication.
- Explicit frontend and backend contracts.
- Automatic API documentation.
- Straightforward integration testing.
- Compatibility with generated frontend types.
- Reduced initial communication complexity.
- Support for future streaming capabilities.

### Negative Consequences

- Some client workflows may require multiple requests.
- Contract changes require compatibility review.
- Generated client types require synchronization.
- Complex operations need carefully designed endpoints.
- REST alone does not enforce correct authorization.

### Mitigations

- Use explicit response models.
- Centralize error handling.
- Validate filtering and pagination parameters.
- Establish contract consistency checks.
- Review breaking API changes.
- Apply bounded request and response sizes.
- Verify authorization at the backend.

## 6. Implementation Plan

1. Initialize the FastAPI application.
2. Establish the versioned API router.
3. Implement unversioned health endpoints.
4. Define shared API schema conventions.
5. Establish the approved error contract.
6. Configure authentication dependencies.
7. Implement feature-specific API operations.
8. Generate and review OpenAPI documentation.
9. Evaluate TypeScript contract generation.
10. Establish API contract and integration tests.

## 7. Validation Criteria

- Implemented endpoints match the approved API design.
- Business endpoints use the /api/v1 prefix.
- Health endpoints remain unversioned.
- Invalid request data is rejected.
- Responses conform to documented schemas.
- HTTP status codes match operation outcomes.
- Protected operations enforce authorization.
- Sensitive internal information is excluded.
- Pagination and sorting are deterministic.
- Monetary values preserve decimal precision.
- OpenAPI contracts remain synchronized with implementation.
- Frontend contract verification detects incompatible changes.

## 8. Reconsideration Triggers

The API architecture shall be reviewed if:

- Client requirements demand substantially different
  query flexibility.
- Measured request overhead becomes unacceptable.
- Independent internal services require specialized RPC.
- Streaming requirements exceed the selected HTTP approach.
- API contract maintenance becomes disproportionate.

GraphQL or gRPC adoption shall require a
separate reviewed architecture decision.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - FR-007 through FR-015.
  - FR-016 through FR-022.
  - NFR-028.
- [System Design Document](../SDD.md)
  - Sections 6, 8, 9, 10, 11, 12, and 17.
- [Database Design Document](../ERD.md)
  - Sections 6, 9, 11, 12, and 14.
- [ADR-001 — Modular Monolith](ADR-001-modular-monolith.md)
- [ADR-003 — Technology Stack](ADR-003-technology-stack.md)
- [ADR-004 — Persistence Strategy](ADR-004-persistence-strategy.md)
- [ADR-006 — Keycloak and OIDC](ADR-006-keycloak-oidc.md)
- SSAI-008 — Next.js Setup.
- SSAI-009 — FastAPI Setup.
- SSAI-011 — Health Check and Tests.
- SSAI-012 — CI Pipeline.

### External References

- OpenAPI Specification:
  https://spec.openapis.org/

- FastAPI Documentation:
  https://fastapi.tiangolo.com/

- HTTP Semantics — RFC 9110:
  https://www.rfc-editor.org/rfc/rfc9110.html
