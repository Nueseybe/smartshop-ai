# ADR-002 — Organize the Project as a Monorepo

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-002 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI contains multiple related application
components, including a Next.js frontend, a
FastAPI backend, database infrastructure,
architecture documentation, and automated
verification workflows.

Frontend and backend changes may require
coordinated updates to API contracts, data
representations, tests, and deployment configuration.

The project requires a repository organization
that supports consistent development workflows
without unnecessary cross-repository coordination.

## 2. Decision Drivers

- Single-developer project maintainability.
- Coordinated frontend and backend development.
- Consistent version-controlled API contracts.
- Unified architecture documentation.
- Reproducible development workflows.
- Support for TypeScript and Python.
- Automated task orchestration.
- Independent application builds and deployments.
- Controlled CI execution time.
- Incremental workspace extensibility.

## 3. Considered Alternatives

### Option A — Polyrepo

Maintain separate repositories for frontend,
backend, infrastructure, and documentation.

Advantages:

- Independent repository ownership.
- Independent release histories.
- Separate repository access policies.

Disadvantages:

- Increased cross-repository coordination.
- More complex API contract synchronization.
- Additional CI and configuration maintenance.
- Coordinated changes may require multiple pull requests.

### Option B — Plain Monorepo

Maintain one Git repository using native package
managers and manually configured project scripts.

Advantages:

- Simple repository organization.
- Low initial tooling complexity.
- Native TypeScript and Python workflows.
- Limited dependency on orchestration tooling.

Disadvantages:

- Task dependency management requires manual setup.
- Build and test coordination becomes more complex
  as the workspace grows.
- Caching and affected-project detection require
  additional implementation.

### Option C — Nx-Based Monorepo

Maintain one Git repository with Nx providing
workspace-level task orchestration.

Advantages:

- Unified project and task configuration.
- Project dependency visualization.
- Task dependency management.
- Support for local task caching.
- Support for affected-project execution.
- Custom targets for non-JavaScript applications.

Disadvantages:

- Additional workspace configuration.
- Additional tooling maintenance.
- Python integration requires explicit configuration.
- Cache correctness depends on accurate inputs
  and outputs.

### Option D — Turborepo-Based Monorepo

Maintain one repository with Turborepo providing
package-oriented task orchestration.

Advantages:

- Efficient JavaScript-oriented workspace workflows.
- Task dependency management.
- Build and task caching.

Disadvantages:

- Python integration requires custom task setup.
- Project relationships must be adapted to the
  package-oriented workspace model.
- Additional evaluation is required for the
  proposed multi-language architecture.

## 4. Decision

SmartShop AI shall use a monorepo containing
its frontend, backend, infrastructure, shared
contracts, and project documentation.

Nx is the preferred initial workspace
orchestration candidate.

Final Nx adoption shall depend on successful
workspace validation during SSAI-007.

The monorepo decision is independent of the
backend deployment architecture.

The Next.js frontend and FastAPI backend shall
remain independently buildable and deployable.

Each application shall retain its native
language-specific dependency management.

Nx shall coordinate tasks rather than replace
JavaScript or Python package managers.

### Proposed Workspace Structure

```text
smartshop-ai/
├── apps/
│   ├── web/
│   └── api/
├── libs/
├── infra/
├── docs/
│   ├── requirements/
│   ├── architecture/
│   │   └── adr/
│   └── sprints/
├── .github/
│   └── workflows/
├── nx.json
├── package.json
├── .gitignore
└── README.md
```

The libs directory is a reserved workspace
candidate and shall be introduced when shared
components or generated contracts are required.

Existing repository files shall be preserved.

The final directory layout shall remain aligned
with the approved System Design Document.

### Workspace Architecture

```mermaid
flowchart TD
    Repo["SmartShop AI Monorepo"]
    Nx["Nx Task Orchestration"]
    Web["apps/web - Next.js"]
    API["apps/api - FastAPI"]
    Libs["libs - Shared Contracts"]
    Infra["infra - Infrastructure"]
    Docs["docs - Architecture"]
    CI["GitHub Actions"]

    Repo --> Nx
    Repo --> Web
    Repo --> API
    Repo --> Libs
    Repo --> Infra
    Repo --> Docs

    Nx --> Web
    Nx --> API

    Web --> Libs

    CI --> Nx
```

### Language Boundaries

TypeScript and Python applications shall retain
separate dependency manifests and compatible
lockfile strategies.

The frontend shall consume backend capabilities
through documented API contracts.

Python application internals shall not be
imported directly into the frontend.

Shared API types may be generated from
approved OpenAPI specifications.

Generated contracts shall have an explicit
ownership and synchronization policy.

## 5. Consequences

### Positive Consequences

- Coordinated changes through a single pull request.
- Centralized architecture documentation.
- Consistent development workflows.
- Easier API contract synchronization.
- Unified CI configuration.
- Potential reduction in repeated task execution.
- Independent application deployment remains possible.

### Negative Consequences

- Repository size may increase over time.
- Workspace configuration requires maintenance.
- Multi-language orchestration requires explicit setup.
- Incorrect task dependencies may produce incomplete
  verification.
- Incorrect cache configuration may produce stale
  task results.

### Mitigations

- Maintain clear application boundaries.
- Define explicit project dependencies.
- Preserve native dependency management.
- Pin relevant tooling versions.
- Verify task inputs and outputs.
- Disable caching for non-deterministic operations.
- Run full verification when dependency detection
  cannot be trusted.
- Keep infrastructure credentials outside Git.

## 6. Implementation Plan

1. Validate Nx compatibility with the required
   TypeScript and Python workspace workflows.
2. Initialize Nx within the existing repository
   if the compatibility criteria are satisfied.
3. Preserve the existing Git history and documentation.
4. Define the frontend workspace project.
5. Define the backend workspace project.
6. Configure native package management.
7. Configure application-specific development tasks.
8. Configure linting, type checking, and testing tasks.
9. Verify project dependency relationships.
10. Configure GitHub Actions integration.
11. Validate independent application builds.

If Nx validation is unsuccessful, the project
shall retain the approved monorepo architecture
using the plain monorepo fallback.

The validation outcome shall be documented
before workspace tooling adoption is finalized.


The initial target inventory may include:

| Project | Candidate Targets |
|---|---|
| web | dev, build, lint, test, typecheck |
| api | dev, lint, test, typecheck |
| infrastructure | Explicit environment-specific commands |

Python targets may execute native Python tooling
through Nx custom command configuration.

The exact target commands shall be finalized
during frontend and backend implementation.

### Task Caching Policy

Only deterministic and appropriately configured
tasks shall be eligible for caching.

Potential cacheable tasks include:

- Static analysis.
- Type checking.
- Deterministic builds.
- Isolated unit tests.

Tasks performing external side effects shall
not be cached by default.

Examples include:

- Database migrations.
- Production deployments.
- Database seeding.
- Development servers.
- Live AI provider integration tests.
- External service modifications.

Remote task caching is not required for
the initial workspace implementation.

## 7. Validation Criteria

- Existing documentation and Git history remain intact.
- Frontend and backend are recognized as workspace projects.
- JavaScript and Python dependencies remain independently managed.
- Project-level development tasks execute successfully.
- Frontend and backend can be tested independently.
- Deterministic tasks have correct cache configuration.
- Non-deterministic tasks are not cached incorrectly.
- API contract changes trigger applicable verification.
- CI can execute the required project tasks.
- Frontend and backend remain independently deployable.

The affected-project optimization shall not be
enabled as the sole CI verification mechanism
until dependency detection has been validated.

## 8. Reconsideration Triggers

The workspace decision shall be reviewed if:

- Nx cannot support the required Python workflows.
- Workspace maintenance becomes disproportionate.
- Cache configuration cannot be verified reliably.
- Independent repository access policies become necessary.
- Repository scale creates measurable workflow problems.
- Alternative tooling provides substantially simpler
  verified development workflows.

Failure of Nx validation shall not automatically
invalidate the monorepo architecture.

A plain monorepo remains the initial fallback.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
- [System Design Document](../SDD.md)
  - Sections 4, 5, 6, 15, 17, and 18.
- [Database Design Document](../ERD.md)
  - Section 16.
- [ADR-001 — Modular Monolith](ADR-001-modular-monolith.md)
- SSAI-006 — Development Environment.
- SSAI-007 — Monorepo Initialization.
- SSAI-008 — Next.js Setup.
- SSAI-009 — FastAPI Setup.
- SSAI-012 — CI Pipeline.
- Nx documentation:
  https://nx.dev/docs
- Nx multi-language support:
  https://nx.dev/docs/features/multi-language-support
- Nx task configuration:
  https://nx.dev/docs/getting-started/tutorials/configuring-tasks
