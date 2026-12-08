# ADR-011 — Define the Automated Testing Strategy

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-011 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI requires reliable automated
verification across its frontend, backend,
database, authentication, search, and
AI-assisted recommendation capabilities.

The application contains business rules
that must remain correct independently
of external AI provider behavior.

The testing strategy must support incremental
development, reproducible verification,
controlled execution costs, and continuous
integration.

The detailed verification requirements
are defined in the SRS, SDD Section 17,
and the database test inventory in ERD.md.

## 2. Decision Drivers

- Business rule correctness.
- Requirements traceability.
- Database integrity.
- Authentication and authorization correctness.
- Frontend and backend contract consistency.
- Reproducible automated testing.
- Fast developer feedback.
- Controlled CI execution time.
- Deterministic AI behavior verification.
- External provider failure handling.
- Maintainable test infrastructure.
- Incremental MVP delivery.

## 3. Considered Alternatives

### Option A — Manual Testing Only

Verify application behavior primarily
through manual interaction.

Advantages:

- Minimal initial automation effort.
- Useful for exploratory testing.
- Direct evaluation of user experience.

Disadvantages:

- Poor regression detection.
- Limited reproducibility.
- Increasing verification effort.
- Insufficient automated release confidence.

### Option B — End-to-End Dominant Testing

Verify most application behavior through
complete browser-driven user journeys.

Advantages:

- High-level system behavior verification.
- Realistic user interaction scenarios.
- Cross-component integration coverage.

Disadvantages:

- Slower execution.
- More difficult failure isolation.
- Higher maintenance requirements.
- Increased dependency on environment stability.

### Option C — Layered Automated Testing

Combine unit, component, integration,
contract, and end-to-end tests with
specialized verification suites.

Advantages:

- Fast feedback for isolated business rules.
- Explicit verification of component boundaries.
- Improved failure isolation.
- Reproducible regression detection.
- Incremental verification capabilities.

Disadvantages:

- Requires multiple testing tools.
- Test responsibilities must be clearly defined.
- Integration environments require maintenance.

## 4. Decision

SmartShop AI shall adopt a layered automated
testing strategy based on the testing
pyramid principle.

Unit tests shall provide the primary
verification foundation.

Integration and end-to-end tests shall
verify critical system interactions.

Security testing, AI evaluation, and
performance testing shall complement
the general testing layers.

### 4.1 Testing Architecture

```mermaid
flowchart TD
    Unit["Unit and Component Tests"]
    Integration["Integration Tests"]
    Contract["API Contract Tests"]
    E2E["End-to-End Tests"]
    Security["Security Verification"]
    AI["AI Evaluation"]
    Performance["Performance Benchmarks"]
    CI["Continuous Integration"]
    Gate["Release Quality Gates"]

    Unit --> CI
    Integration --> CI
    Contract --> CI
    E2E --> CI
    Security --> CI
    AI --> Gate
    Performance --> Gate
    CI --> Gate
```

Not every verification suite shall be
required to execute on every commit.

The execution policy shall depend on
the applicable verification scope,
cost, and release requirements.

### 4.2 Testing Technology Selection

| Technology | Responsibility |
|---|---|
| pytest | Backend unit and integration testing |
| pytest-asyncio | Asynchronous Python testing |
| HTTPX | Backend HTTP and ASGI test clients |
| PostgreSQL | Database-specific integration testing |
| Vitest | Frontend unit testing |
| React Testing Library | React component behavior testing |
| Playwright | Browser-based end-to-end testing |
| GitHub Actions | Automated CI verification |
| Nx | Proposed workspace test orchestration |
| Locust or k6 | Performance testing candidates |
| Google ADK Evaluation | AI evaluation candidate |

Exact dependency versions shall be
selected during implementation.

### 4.3 Backend Unit Testing

Backend unit tests shall verify isolated
business logic and application behavior.

Representative verification areas include:

- Product attribute validation.
- Monetary calculations.
- Configuration identity generation.
- Mandatory search constraints.
- Business ranking.
- Product lifecycle rules.
- Authorization policy decisions.
- Provider response validation.
- AI tool argument validation.

Unit tests shall avoid unnecessary external
network and database dependencies.

External dependencies may be replaced
with controlled test doubles.

### 4.4 Frontend Unit and Component Testing

Vitest and React Testing Library shall
provide frontend unit and component
verification.

Representative verification areas include:

- Product presentation.
- Filter controls.
- Comparison interactions.
- Form validation.
- Loading states.
- Error states.
- Missing information presentation.
- Demonstration data classification.
- Accessible user interactions.

Tests shall prefer observable component
behavior over private implementation details.

Server-side Next.js behavior shall receive
appropriate integration or end-to-end tests
where unit testing is insufficient.

### 4.5 Backend Integration Testing

Integration tests shall verify interactions
between application components.

Representative verification areas include:

- FastAPI routing.
- Request and response validation.
- Application service execution.
- Repository behavior.
- Database transactions.
- Authentication dependencies.
- Error handling.
- Search and ranking operations.

HTTPX may execute requests against
the ASGI application directly.

Application startup and shutdown shall
be explicitly managed when tests depend
on application lifespan resources.

### 4.6 Database Integration Testing

PostgreSQL-specific behavior shall be
verified using a real PostgreSQL test
environment.

SQLite shall not replace PostgreSQL
for tests requiring:

- PostgreSQL-specific data types.
- JSONB behavior.
- Foreign key semantics.
- Transaction isolation.
- Explicit locking.
- Full-text search.
- pgvector operations.
- Database role permissions.

Database tests shall use isolated
test data and controlled cleanup.

Concurrent transaction tests shall use
independent database connections and
appropriate transaction boundaries.

The documented ERD test inventory shall
provide the initial database verification
backlog.

Documented scenarios shall not be considered
implemented tests until executable verification
exists.

### 4.7 Migration Testing

Alembic migrations shall receive automated
verification where applicable.

Migration tests shall verify:

- Migration execution against clean databases.
- Upgrade behavior from supported schema states.
- Required extension availability.
- Constraint and index creation.
- Preservation of required existing data.
- Compatibility with the intended application release.

Downgrade behavior shall be tested where
the migration policy explicitly supports it.

Irreversible migrations shall require
documented recovery procedures.

### 4.8 API Contract Testing

Automated contract verification shall
compare implemented API behavior against
approved API representations.

Verification shall include:

- Request schemas.
- Response schemas.
- HTTP status codes.
- Nullable fields.
- Monetary serialization.
- Authentication requirements.
- Error response contracts.
- Supported filtering and pagination.

OpenAPI contract changes shall receive
compatibility review.

Generated frontend API types shall remain
synchronized with reviewed backend contracts.

### 4.9 End-to-End Testing

Playwright shall provide browser-driven
verification of critical user journeys.

Representative user journeys include:

- Public catalog browsing.
- Product search and filtering.
- Product details.
- Offer comparison.
- Authentication and logout.
- Protected account operations.
- Administrative product management.
- AI-assisted product discovery.

End-to-end tests shall use controlled
application environments.

Tests shall not depend on mutable
production data.

External provider behavior may be
controlled for deterministic CI execution.

Separate integration tests shall verify
actual provider compatibility.

### 4.10 Authentication and Security Testing

Security verification shall include:

- Missing and invalid authentication.
- Invalid token signatures.
- Incorrect issuer and audience.
- Expired tokens.
- Role-based authorization.
- Resource-level authorization.
- Disabled local accounts.
- CSRF protection.
- Session invalidation.
- Database privilege separation.
- Sensitive information exposure.
- Unauthorized AI tool execution.

Frontend access restrictions shall not
replace backend authorization testing.

Mocked authentication tests shall be
supplemented by real Keycloak integration
verification before identity release.

### 4.11 AI Evaluation Strategy

AI verification shall distinguish
deterministic application behavior from
non-deterministic model behavior.

Deterministic verification shall include:

- Tool registration and allowlists.
- Argument validation.
- Authentication and authorization.
- Mandatory constraint enforcement.
- Evidence validation.
- Missing information handling.
- Execution limits.
- Provider failure handling.

Model-based evaluation shall include:

- Intent extraction accuracy.
- Appropriate tool selection.
- Recommendation relevance.
- Groundedness.
- Explanation quality.
- Prompt injection resistance.

Routine CI shall use controlled provider
responses where appropriate.

Live provider evaluations shall execute
through separately controlled workflows
with explicit credentials and usage limits.

An LLM-based evaluator shall not replace
deterministic security and integrity checks.

### 4.12 Performance Testing

Performance testing shall use representative
datasets and documented environment settings.

Verification shall include:

- API response latency.
- Search response latency.
- Database query execution.
- Concurrent request behavior.
- Connection pool consumption.
- Vector retrieval recall.
- AI provider latency.
- Resource utilization.

Locust and k6 shall remain performance
testing candidates.

The selected tool shall be finalized
before representative load testing.

The initial design targets include:

- Ordinary read operations: p95 latency
  within the approved 300 ms target.
- Search operations: p95 latency
  within the approved 500 ms target.

These targets shall be evaluated using
the benchmark conditions defined in the SDD.

External AI processing latency shall be
measured separately.

No performance target shall be reported
as achieved without measured evidence.

### 4.13 Test Coverage Policy

Core business logic shall target a minimum
80 percent line coverage according to
the approved SDD testing strategy.

Coverage shall support test completeness
assessment rather than replace meaningful
behavior verification.

Critical security and integrity scenarios
shall receive explicit verification
regardless of aggregate coverage.

The coverage scope, exclusions, and
enforcement configuration shall be
documented during implementation.

### 4.14 Continuous Integration

GitHub Actions shall provide automated
verification for proposed changes.

The initial CI workflow may include:

1. Repository checkout.
2. Dependency installation.
3. Frontend static analysis.
4. Backend static analysis.
5. Type checking.
6. Unit and component tests.
7. Applicable integration tests.
8. Build verification.
9. Test result reporting.

Later feature stages shall introduce
applicable contract, security, and
end-to-end verification.

Required checks shall expand incrementally
with the implemented application scope.

Unimplemented features shall not be
reported as successfully tested.

### 4.15 Test Isolation and Data Strategy

Tests shall use controlled fixtures
and synthetic data.

The testing environment shall remain
isolated from production resources.

Tests shall not require:

- Production user accounts.
- Production database credentials.
- Unrestricted AI provider credentials.
- Mutable external retailer data.
- Uncontrolled shared application state.

Randomized tests shall preserve
reproduction information when applicable.

Time-dependent tests shall use controlled
clock behavior where appropriate.

### 4.16 Test Organization

The proposed backend organization is:

```text
apps/api/tests/
├── unit/
├── integration/
├── contract/
├── security/
└── conftest.py
```

The proposed frontend organization is:

```text
apps/web/
├── src/
│   └── ...
├── tests/
│   ├── unit/
│   └── integration/
└── e2e/
```

AI evaluation and performance test
locations shall follow the approved
workspace and SDD conventions.

Exact test directory organization shall
be finalized during implementation.

### 4.17 Release Quality Gates

Applicable release gates shall include:

- Successful application builds.
- Successful required automated tests.
- Verified critical authorization behavior.
- Verified mandatory business constraints.
- Reviewed database migrations.
- Applicable API contract compatibility.
- Required AI evaluation results.
- Applicable performance verification.
- Documented unresolved limitations.

Critical security and business integrity
failures shall block the applicable release.

Exceptions shall follow the approved
SRS and SDD release policies.

A passing aggregate test rate shall not
override critical verification failures.

## 5. Consequences

### Positive Consequences

- Earlier regression detection.
- Faster developer feedback.
- Improved business rule confidence.
- Explicit system boundary verification.
- Reproducible database testing.
- Controlled AI evaluation.
- Improved release confidence.
- Incremental test infrastructure growth.

### Negative Consequences

- Additional development effort.
- Test fixtures require maintenance.
- Integration environments consume resources.
- Browser-based tests may be slower.
- Non-deterministic AI behavior requires
  specialized evaluation.
- Test dependencies require maintenance.

### Mitigations

- Maintain clear test responsibilities.
- Prefer deterministic unit tests.
- Isolate integration environments.
- Use controlled synthetic data.
- Separate live provider evaluations.
- Review flaky tests.
- Automate repeatable verification.
- Expand CI gates with implementation scope.

## 6. Implementation Plan

1. Configure pytest for the backend.
2. Configure Vitest for the frontend.
3. Establish initial health endpoint tests.
4. Configure frontend component testing.
5. Establish isolated database test infrastructure.
6. Implement GitHub Actions verification.
7. Add feature-specific unit tests.
8. Add database integration tests.
9. Add authentication and authorization tests.
10. Establish API contract verification.
11. Implement critical Playwright journeys.
12. Introduce AI evaluation datasets.
13. Introduce representative performance tests.
14. Enforce applicable release quality gates.

The foundation sprint shall establish
the initial test infrastructure without
prematurely implementing every future test.

## 7. Validation Criteria

- Backend unit tests execute successfully.
- Frontend unit tests execute successfully.
- Health endpoint behavior is verified.
- Test failures produce nonzero exit status.
- Required CI checks detect regressions.
- Test environments remain isolated.
- Database tests use appropriate PostgreSQL behavior.
- Critical business rules have explicit tests.
- Unauthorized operations are rejected.
- API contract regressions are detectable.
- AI tests distinguish mocked and live execution.
- Critical security failures block release.
- Coverage reports identify the measured scope.
- Performance reports contain reproducible
  environment information.

## 8. Reconsideration Triggers

The testing strategy shall be reviewed if:

- Test execution time becomes disproportionate.
- Flaky tests reduce verification reliability.
- Required system behaviors remain unverified.
- AI evaluation cannot measure required quality.
- Tooling no longer supports selected frameworks.
- New architecture boundaries require different
  verification approaches.

Major testing strategy changes shall
require reviewed architecture decisions.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - FR-022.
  - NFR-001 through NFR-004.
  - NFR-032 through NFR-036.
  - NFR-049 through NFR-051.
- [System Design Document](../SDD.md)
  - Sections 13, 14, 16, and 17.
- [Database Design Document](../ERD.md)
  - Sections 14, 15, 16, and 18.
- [ADR-002 — Monorepo](ADR-002-monorepo.md)
- [ADR-003 — Technology Stack](ADR-003-technology-stack.md)
- [ADR-004 — Persistence Strategy](ADR-004-persistence-strategy.md)
- [ADR-005 — REST and OpenAPI](ADR-005-rest-openapi.md)
- [ADR-006 — Keycloak and OIDC](ADR-006-keycloak-oidc.md)
- [ADR-008 — Search and Vector Retrieval](ADR-008-search-vector-retrieval.md)
- [ADR-009 — AI Agent Architecture](ADR-009-ai-agent-architecture.md)
- SSAI-011 — Health Check and Tests.
- SSAI-012 — CI Pipeline.

### External References

- pytest:
  https://docs.pytest.org/

- pytest-asyncio:
  https://pytest-asyncio.readthedocs.io/

- FastAPI Testing:
  https://fastapi.tiangolo.com/tutorial/testing/

- HTTPX:
  https://www.python-httpx.org/

- Vitest:
  https://vitest.dev/

- React Testing Library:
  https://testing-library.com/docs/react-testing-library/intro/

- Playwright:
  https://playwright.dev/docs/intro

- Locust:
  https://docs.locust.io/

- k6:
  https://grafana.com/docs/k6/latest/
