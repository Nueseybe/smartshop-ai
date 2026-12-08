# SmartShop AI
## System Design Document (SDD)

| Document Information | Details |
|---|---|
| Project | SmartShop AI |
| Document Version | 0.1.1 |
| Status | Approved - Initial Architecture Baseline |
| Author | Nuseybe Karakurt |
| Created Date | 2026-11-27 |
| Sprint | Sprint 1 |
| Related Issue | #3 |
| Requirements Baseline | SRS v0.1.2 |
| Architecture Style | Modular Monolith |

---

## 1. Introduction

### 1.1 Purpose

This document describes the proposed software
architecture and technical design of SmartShop AI,
an AI-powered product discovery and price comparison
platform.

It translates the requirements defined in the
Software Requirements Specification (SRS) into
a structured technical design.

The document establishes the foundation for:

- Software architecture and component design.
- Frontend and backend development.
- Database architecture.
- API design and integration.
- Authentication and authorization.
- Product search and ranking.
- AI-powered recommendation services.
- Security and reliability.
- Testing and verification.
- Deployment and observability.

### 1.2 System Overview

SmartShop AI is a web-based platform designed to
help consumers discover, compare, and evaluate
products across multiple retailers.

The system combines traditional product search,
semantic retrieval, structured product information,
and AI-powered shopping recommendations.

The initial implementation shall focus on the
Swiss market and support CHF-based price comparison.

The application shall use synthetic or appropriately
licensed product data during initial development.

The platform shall not process direct purchases,
payments, or customer orders.

### 1.3 Design Scope

The initial system design covers the following
application capabilities:

- Responsive web application.
- Product catalog management.
- User authentication and authorization.
- Keyword-based product search.
- Semantic product search.
- Product filtering and ranking.
- Multi-retailer offer comparison.
- AI shopping assistant.
- AI tool execution and response validation.
- Application monitoring.
- Automated testing.
- Containerized development and cloud deployment.

Post-MVP capabilities may include:

- Product watchlists.
- Historical price tracking.
- Price alerts and notifications.
- Vendor management.
- Automated product data imports.
- Background workflow processing.
- Advanced analytics.
- OCR-based receipt processing.

Post-MVP capabilities shall not introduce
unnecessary complexity into the initial
application architecture.

### 1.4 Intended Audience

This document is intended for:

- Software engineers.
- Software architects.
- Frontend and backend developers.
- DevOps engineers.
- Quality assurance engineers.
- Security reviewers.
- Technical stakeholders.

### 1.5 Related Documents

| Document | Location | Status |
|---|---|---|
| Software Requirements Specification | ../requirements/SRS.md | Initial baseline |
| Entity Relationship Diagram | ERD.md | Initial database design baseline |
| Architecture Decision Records | adr/ | Planned |
| Sprint Documentation | ../sprints/ | Planned |
| Project Overview | ../../README.md | Existing |

### 1.6 Design Methodology

The system design shall follow an incremental
and requirements-driven approach.

The design process shall include:

1. Identification of architectural requirements.
2. Definition of system boundaries.
3. Identification of external dependencies.
4. Definition of application components.
5. Design of communication interfaces.
6. Design of data models and data flows.
7. Identification of security boundaries.
8. Evaluation of architectural alternatives.
9. Documentation of architectural decisions.
10. Verification against the SRS requirements.

The C4 model shall be used to represent the
architecture at different levels of abstraction.

Sequence diagrams shall be used to illustrate
important application workflows.

Significant design decisions shall be documented
through Architecture Decision Records (ADRs).

### 1.7 Document Conventions

The following identifiers shall be used to maintain
traceability across project documentation.

| Prefix | Meaning |
|---|---|
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| US | User Story |
| BR | Business Rule |
| AC | Acceptance Criterion |
| DEP | External Dependency |
| EIR | External Interface Requirement |
| RISK | Project Risk |
| ADR | Architecture Decision Record |
| AG | Architectural Goal |
| AP | Architectural Principle |
| CMP | System Component |

Requirements shall retain their original identifiers
when referenced by technical design documents.

### 1.8 Design Status

This document represents the initial proposed
architecture of SmartShop AI.

Technology selections, deployment configurations,
performance targets, and integration details remain
subject to technical evaluation and documented
architecture decisions.

The document shall evolve alongside the application
and its validated requirements.

---

## 2. Architectural Goals and Principles

### 2.1 Architectural Goals

The architecture of SmartShop AI shall support
the functional and non-functional requirements
defined in the SRS.

The following architectural goals guide the
technical design and implementation.

| ID | Goal | Architectural Approach | Related Requirements |
|---|---|---|---|
| AG-001 | Maintainability | Modular components and clearly defined interfaces. | NFR-027, NFR-029, NFR-030 |
| AG-002 | Scalability | Stateless API components and independently scalable background workers where required. | NFR-005, NFR-006, NFR-007 |
| AG-003 | Performance | Efficient queries, indexing, pagination, and measured optimization. | NFR-001, NFR-002, NFR-003 |
| AG-004 | Security | Centralized identity management, backend authorization, and input validation. | NFR-009, NFR-010, NFR-011, NFR-015 |
| AG-005 | Reliability | Controlled retries, idempotency, and graceful degradation. | NFR-017, NFR-018, NFR-019, NFR-020 |
| AG-006 | Testability | Clear component boundaries, dependency injection, and automated verification. | NFR-032, NFR-033, NFR-034, NFR-035 |
| AG-007 | Portability | Containerized applications and reproducible environments. | NFR-052, NFR-053, NFR-054 |
| AG-008 | Observability | Structured logs, metrics, health checks, and tracing where appropriate. | NFR-037, NFR-038, NFR-039, NFR-040 |
| AG-009 | Cost Efficiency | Incremental infrastructure adoption and external service usage controls. | NFR-051, CON-016, CON-017 |
| AG-010 | AI Reliability | Grounded recommendations, validated tool execution, and reproducible evaluation. | FR-017, FR-018, FR-022, NFR-047, NFR-049 |
| AG-011 | Accessibility | Semantic UI components and accessible interaction patterns. | NFR-022, NFR-023, NFR-024, NFR-025 |
| AG-012 | Data Integrity | Relational constraints, validated domain rules, and controlled data access. | BR-007, BR-014, BR-015, BR-018 |

Architectural goals shall be reviewed against
the MVP scope and available development capacity.

Long-term architectural goals shall not require
premature implementation of infrastructure
that is unnecessary for the initial release.

### 2.2 Architectural Principles

#### AP-001 — Separation of Concerns

Application responsibilities shall be separated
into clearly defined layers and modules.

Presentation logic, business rules, persistence,
and external integrations shall not be unnecessarily
combined within the same component.

#### AP-002 — High Cohesion

Each module shall group functionality associated
with a clearly defined business or technical
responsibility.

Related business rules and application operations
should remain within the same domain boundary.

#### AP-003 — Low Coupling

Dependencies between modules shall be minimized
and managed through explicit interfaces.

Implementation details of one module should not
be unnecessarily exposed to other modules.

#### AP-004 — Dependency Inversion

Business logic should depend on appropriate
abstractions rather than infrastructure-specific
implementation details.

External services and repositories may be accessed
through defined interfaces where this improves
testability or maintainability.

#### AP-005 — API-First Design

Communication between frontend and backend shall
use documented application interfaces.

API contracts shall define:

- Request structures.
- Response structures.
- Authentication requirements.
- Validation rules.
- Error responses.
- Supported operations.

The backend API shall be documented using OpenAPI.

#### AP-006 — Secure by Design

Security requirements shall be considered
throughout the design and implementation process.

Protected operations shall enforce authentication
and authorization on the backend.

External input shall be treated as untrusted data.

#### AP-007 — Least Privilege

Users, services, and AI tools shall receive only
the permissions required for their responsibilities.

Administrative and security-sensitive operations
shall require explicit authorization.

AI tools shall not receive unrestricted access
to internal application resources.

#### AP-008 — Stateless Application Design

API components should avoid storing user-specific
application state in local process memory.

Persistent application state shall be stored
in appropriate data storage systems.

This principle supports horizontal scaling
and reproducible application instances.

#### AP-009 — Single Source of Truth

PostgreSQL shall serve as the authoritative
storage system for core product, merchant,
offer, and application data.

Caches and derived search representations
shall not replace authoritative records.

Identity information and credentials shall be
managed by the designated identity provider.

#### AP-010 — Design for Failure

The architecture shall account for possible
component and external service failures.

Failure handling may include:

- Request timeouts.
- Bounded retries.
- Exponential backoff.
- Graceful degradation.
- Controlled fallback behavior.
- Idempotent operations.

Failure handling mechanisms shall be introduced
according to actual reliability requirements.

#### AP-011 — Design for Testability

Application components shall support automated
testing through clear interfaces and controlled
dependencies.

External integrations shall support test doubles
where appropriate.

Critical business rules shall be independently
verifiable.

#### AP-012 — Simplicity First

The initial architecture shall prioritize
maintainability and appropriate simplicity.

New infrastructure components and architectural
patterns shall only be introduced when justified
by requirements, measurable limitations, or
documented learning objectives.

#### AP-013 — Incremental Evolution

The architecture shall evolve alongside the
product's validated requirements.

The initial implementation shall avoid introducing
all planned future capabilities simultaneously.

Architectural changes shall be documented and
reviewed before significant implementation work.

#### AP-014 — Configuration over Hardcoding

Environment-specific values shall be managed
through external configuration.

Examples include:

- Database connection settings.
- API service URLs.
- AI model configuration.
- Request timeout settings.
- Logging configuration.
- Feature configuration.

Secrets shall be managed separately from
non-sensitive application configuration.

#### AP-015 — Observability by Design

Application components shall expose sufficient
operational information to support diagnosis
and performance analysis.

Logs, metrics, and tracing capabilities shall
be introduced incrementally.

Sensitive information shall not be exposed
through observability systems.

#### AP-016 — AI Grounding and Controlled Execution

AI-generated recommendations shall be based
on available product and offer information.

The AI assistant shall interact with application
functionality through explicitly authorized tools.

AI-generated tool parameters and response claims
shall be validated according to application rules.

The language model shall not receive unrestricted
database credentials or administrative permissions.

#### AP-017 — Privacy by Design

The architecture shall minimize unnecessary
collection and exposure of personal information.

Personal data shall be processed according to
defined purposes and access restrictions.

External AI requests shall exclude unnecessary
personal information.

#### AP-018 — Requirements Traceability

Significant design elements shall reference
the requirements and constraints they address.

Architectural decisions shall remain traceable
to their supporting requirements, alternatives,
and expected consequences.

### 2.3 Architecture Style

SmartShop AI shall initially follow a modular
monolith backend architecture.

The frontend and backend shall remain separate
application components communicating through
documented HTTP interfaces.

The backend shall be organized into modules
representing defined business responsibilities.

The modular monolith approach is proposed because:

- The project is initially developed by a single
  software engineer.
- Business boundaries are still being established.
- Independent service deployment is not yet required.
- Operational complexity should remain limited.
- Local development should remain reproducible.
- Core business operations benefit from consistent
  data management and transaction boundaries.

The design shall preserve the possibility of
extracting independent services in the future
when supported by validated requirements.

### 2.4 Architecture Style Comparison

| Criterion | Modular Monolith | Microservices |
|---|---|---|
| Initial development complexity | Lower | Higher |
| Deployment complexity | Lower | Higher |
| Network communication | Limited internal communication | Frequent service communication |
| Data consistency | Simpler local transactions | May require distributed coordination |
| Independent service scaling | Limited | Greater flexibility |
| Failure isolation | Requires internal design controls | Supports service-level isolation |
| Observability complexity | Lower | Higher |
| Suitability for initial solo development | High | Generally lower |

Microservices shall not be introduced solely
because of anticipated future traffic.

Service extraction may be considered when:

- A module has significantly different scaling needs.
- Independent deployment provides measurable value.
- Resource-intensive operations require isolation.
- Operational or security requirements justify
  separate execution boundaries.
- Stable domain boundaries have been established.

### 2.5 Proposed Technology Stack

| Layer | Proposed Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| UI Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Request Validation | Pydantic |
| Database | PostgreSQL |
| Data Access | SQLAlchemy |
| Schema Migration | Alembic |
| Semantic Search | pgvector |
| Identity Management | Keycloak, OpenID Connect |
| AI Model Integration | Google Gemini |
| AI Agent Framework | Google ADK |
| Local Infrastructure | Docker Compose |
| Continuous Integration | GitHub Actions |
| Cloud Deployment | Google Cloud Run |
| Backend Testing | pytest |
| Frontend Testing | Vitest |
| End-to-End Testing | Playwright |
| Observability | Structured logs and OpenTelemetry |

Redis, Temporal, Terraform, Kubernetes, and other
infrastructure components may be introduced when
their associated requirements justify their use.

Technology selections shall be evaluated and
documented through Architecture Decision Records.

### 2.6 Architecture Constraints

The architecture shall respect the constraints
defined in the SRS.

Particular attention shall be given to:

- CON-001: Avoid unnecessary distributed complexity.
- CON-004: Support reproducible local development.
- CON-005: Respect external API and licensing limits.
- CON-006: Restrict AI tool permissions.
- CON-007: Keep secrets outside source control.
- CON-015: Respect individual development capacity.
- CON-016: Evaluate paid infrastructure costs.
- CON-019: Align scope with development capacity.

### 2.7 Architecture Decision Management

Significant architectural decisions shall be
documented using ADRs.

Each ADR shall include:

- Decision title.
- Status.
- Context.
- Related requirements.
- Considered alternatives.
- Selected decision.
- Decision rationale.
- Positive and negative consequences.
- Conditions for future reconsideration.

The initial ADRs are planned to cover:

- Overall architecture style.
- Frontend technology selection.
- Backend technology selection.
- Database and semantic search strategy.
- Authentication and authorization.
- AI integration strategy.
- Deployment architecture.

---

## 3. System Context

### 3.1 Overview

The system context diagram represents SmartShop AI
as a single software system and identifies its
relationships with users and external systems.

This diagram corresponds to Level 1 of the C4 model.

The purpose of this view is to establish the
system boundary without exposing internal
implementation details.

### 3.2 System Boundary

SmartShop AI is responsible for:

- Product catalog management.
- Product discovery and search.
- Product filtering and ranking.
- Retailer offer comparison.
- AI-powered shopping assistance.
- Application-level authorization.
- Product data validation.
- AI response validation.
- Application monitoring.

SmartShop AI is not responsible for:

- Payment processing.
- Order fulfillment.
- Shipping and logistics.
- Retailer inventory management.
- Training external foundation models.
- Managing external identity provider infrastructure.

### 3.3 System Actors

| ID | Actor | Responsibility | Release Phase |
|---|---|---|---|
| ACT-001 | Guest | Browse, search, and compare products. | MVP |
| ACT-002 | Consumer | Access authenticated shopping features and AI recommendations. | MVP |
| ACT-003 | Administrator | Manage catalog records, users, and authorized role assignments. | MVP |
| ACT-004 | Vendor | Manage authorized merchant offers. | Post-MVP |
| ACT-005 | Developer / Operator | Maintain, deploy, test, and monitor the application. | Foundation |

### 3.4 External Systems

| ID | External System | Responsibility | Related Dependency |
|---|---|---|---|
| EXT-001 | Identity Provider | User authentication and identity management. | DEP-002 |
| EXT-002 | Google Gemini API | Natural language processing and recommendation generation. | DEP-001 |
| EXT-003 | Embedding Service | Generate vector representations for semantic search. | DEP-009 |
| EXT-004 | Retailer APIs and Product Feeds | Supply authorized product and offer information. | DEP-003 |
| EXT-005 | Notification Provider | Deliver price change notifications. | DEP-007 |

The embedding service may be provided by the same
AI provider or a separate implementation.

External retailer integrations and notification
providers are planned for post-MVP releases.

### 3.5 System Context Diagram

```mermaid
flowchart TB
    Guest["Guest<br/>Person"]
    Consumer["Consumer<br/>Person"]
    Admin["Administrator<br/>Person"]
    Operator["Developer / Operator<br/>Person"]
    Vendor["Vendor<br/>Person - Post-MVP"]

    System["SmartShop AI<br/>Software System<br/>Product discovery, comparison and AI assistance"]

    Identity["Identity Provider<br/>External Software System"]
    Gemini["Google Gemini API<br/>External Software System"]
    Embedding["Embedding Service<br/>External Software System"]
    Retailers["Retailer APIs<br/>Post-MVP"]
    Notifications["Notification Provider<br/>Post-MVP"]

    Guest -->|Browses, searches and compares| System
    Consumer -->|Uses authenticated features| System
    Admin -->|Manages users and catalog| System
    Operator -->|Maintains and monitors| System

    Vendor -.->|Manages authorized offers| System

    System -->|Authenticates users| Identity
    System -->|Requests AI processing| Gemini
    System -->|Requests embeddings| Embedding

    System -.->|Retrieves approved product data| Retailers
    System -.->|Sends notifications| Notifications

    classDef person fill:#64748b,color:#ffffff,stroke:#475569
    classDef system fill:#2563eb,color:#ffffff,stroke:#1d4ed8
    classDef external fill:#475569,color:#ffffff,stroke:#334155
    classDef future fill:#f1f5f9,color:#334155,stroke:#94a3b8,stroke-dasharray:5 5

    class Guest,Consumer,Admin,Operator person
    class System system
    class Identity,Gemini,Embedding external
    class Vendor,Retailers,Notifications future
```

Solid lines represent planned MVP or foundation
interactions.

Dashed lines represent post-MVP interactions.

### 3.6 External System Interaction Requirements

| Interaction | Purpose | Related Requirements |
|---|---|---|
| Guest to SmartShop AI | Product discovery and comparison. | FR-007, FR-008, FR-012, FR-013 |
| Consumer to SmartShop AI | Authentication and AI assistance. | FR-001, FR-002, FR-016, FR-018 |
| Administrator to SmartShop AI | Catalog and user management. | FR-005, FR-031 |
| SmartShop AI to Identity Provider | Identity verification and access management. | FR-002, FR-003 |
| SmartShop AI to Gemini API | AI-powered shopping recommendations. | FR-016, FR-017, FR-018, FR-019 |
| SmartShop AI to Embedding Service | Semantic product retrieval. | FR-010 |
| SmartShop AI to Retailer APIs | Product and offer data collection. | FR-030 |
| SmartShop AI to Notification Provider | Price change notification delivery. | FR-026 |

### 3.7 Trust Boundaries

The architecture shall distinguish the following
trust boundaries:

- Public users interacting with the application.
- Authenticated users accessing protected resources.
- Administrators performing privileged operations.
- Application components communicating with external
  service providers.
- External product data entering the system.
- AI-generated instructions and tool parameters.

External input shall be validated before processing.

Authentication shall not automatically grant
authorization to all application resources.

External AI services shall not receive unrestricted
access to application databases or administrative
functionality.

The detailed security architecture shall define
the controls required at each trust boundary.

### 3.8 Design Considerations

External dependencies shall be accessed through
controlled integration interfaces.

Failures in external AI services shall not
unnecessarily prevent standard product discovery
and comparison functionality.

Real retailer integrations require separate data
access, licensing, and cost evaluations.

The system context shall be updated when new
actors or external dependencies are introduced.

---

## 4. Container Architecture

### 4.1 Overview

The container architecture describes the major
runtime applications and data stores that
constitute SmartShop AI.

This view corresponds to Level 2 of the C4 model.

A container in the C4 model represents an
independently running application or a data store.
It does not necessarily represent a Docker container.

The initial application architecture consists of
a separate web application, a modular monolith
backend, and a relational database.

### 4.2 MVP Container Inventory

| ID | Container | Technology | Responsibility |
|---|---|---|---|
| CNT-001 | Web Application | Next.js, React, TypeScript | User interface and web application integration. |
| CNT-002 | Backend API | FastAPI, Python | Business logic, authorization, search, and AI orchestration. |
| CNT-003 | Application Database | PostgreSQL, pgvector | Persistent application data and vector representations. |

### 4.3 Web Application

Container ID: CNT-001

The web application provides the primary
user-facing interface of SmartShop AI.

Its responsibilities include:

- Responsive user interface.
- Product catalog presentation.
- Search and filtering interfaces.
- Product comparison views.
- Authentication integration.
- Authenticated user interactions.
- AI assistant interface.
- Accessible loading and error states.
- Administrative user interfaces.

The web application shall not directly access
core business data in the application database
or communicate directly with external AI services.

The BFF may access a dedicated session store
through restricted credentials and an isolated
logical storage boundary.

All catalog, offer, user management, search,
and AI business operations shall be performed
through the backend API.

### 4.4 Backend API

Container ID: CNT-002

The backend API represents the main application
logic of SmartShop AI.

It shall initially be implemented as a modular
monolith using FastAPI and Python.

The backend responsibilities include:

- HTTP API request handling.
- Authentication token validation.
- Application-level authorization.
- Product catalog operations.
- Merchant and offer management.
- Product search and ranking.
- Business rule enforcement.
- Data validation.
- AI agent orchestration.
- Authorized AI tool execution.
- AI response validation.
- External service integration.
- Health and readiness reporting.
- Application logging and metrics.

Backend modules shall communicate through
controlled internal application interfaces.

The backend shall use SQLAlchemy for relational
data access and Alembic for database migrations.

The AI agent framework shall initially operate
inside the backend application rather than as
a separately deployed microservice.

### 4.5 Application Database

Container ID: CNT-003

PostgreSQL shall serve as the authoritative
data store for core SmartShop AI application data.

The database shall store:

- Application user profiles and identity references.
- Products and product variants.
- Product categories and brands.
- Product attributes.
- Merchants and retailer offers.
- Price observation timestamps.
- Product data source information.
- Search-related vector representations.

Post-MVP extensions may include:

- Historical offer prices.
- User watchlists.
- Price alert configurations.
- Notification records.
- Vendor-specific data.
- Administrative audit records.

The pgvector extension is proposed for storing
and querying vector embeddings within PostgreSQL.

A separate vector database shall not be required
for the initial implementation unless benchmark
results justify a different architecture.

The application database shall not be directly
accessible from the public web browser.

### 4.6 Container Diagram

```mermaid
flowchart TB
    User["User<br/>Web Browser"]

    subgraph SmartShop["SmartShop AI - System Boundary"]

        Web["CNT-001: Web Application<br/>Next.js / React / TypeScript<br/>User interface and BFF"]

        API["CNT-002: Backend API<br/>FastAPI / Python<br/>Modular Monolith"]

        DB[("CNT-003: Application Database<br/>PostgreSQL + pgvector")]

        Web -->|HTTP / JSON REST API| API
        API -->|SQL / SQLAlchemy| DB
    end

    Identity["Identity Provider<br/>Keycloak / OIDC"]
    Gemini["Google Gemini API"]
    Embedding["Embedding Service"]

    User -->|HTTPS| Web
    User -->|Authentication redirects| Identity

    Web -->|OIDC authentication flow| Identity
    API -->|OIDC metadata and signing keys| Identity

    API -->|HTTPS / AI inference requests| Gemini
    API -->|HTTPS / Embedding requests| Embedding

    classDef person fill:#64748b,color:#ffffff,stroke:#475569
    classDef application fill:#2563eb,color:#ffffff,stroke:#1d4ed8
    classDef database fill:#0f766e,color:#ffffff,stroke:#115e59
    classDef external fill:#475569,color:#ffffff,stroke:#334155

    class User person
    class Web,API application
    class DB database
    class Identity,Gemini,Embedding external
```

### 4.7 Container Communication

| Source | Destination | Protocol / Interface | Purpose |
|---|---|---|---|
| Web Browser | Web Application | HTTPS | User interaction. |
| Web Browser | Identity Provider | HTTPS / OIDC redirects | User authentication. |
| Web Application | Backend API | HTTP/HTTPS, REST, JSON | Application operations. |
| Web Application | Identity Provider | HTTPS / OIDC | Authentication integration. |
| Backend API | Identity Provider | HTTPS / OIDC metadata, JWKS | Token verification support. |
| Backend API | Application Database | PostgreSQL protocol, SQL | Data storage and retrieval. |
| Backend API | Gemini API | HTTPS | AI inference. |
| Backend API | Embedding Service | HTTPS or local adapter | Vector generation. |

Production communication shall be protected
using appropriate transport security controls.

Internal service communication may use HTTP in
an isolated local development environment.

### 4.8 Container Security Boundaries

The web application shall expose the user-facing
application interface.

The backend API shall enforce application-level
authentication and authorization.

The database shall be accessible only through
authorized application and maintenance connections.

External AI API credentials shall be accessible
only to authorized server-side components.

The AI integration shall not expose direct database
access to the external language model.

The identity provider shall manage credentials
independently from the application database.

### 4.9 Post-MVP Container Extensions

Additional runtime components may be introduced
when required by validated product requirements.

| Component | Proposed Technology | Purpose | Release Phase |
|---|---|---|---|
| Background Worker | Python / Temporal SDK | Execute asynchronous business operations. | Post-MVP |
| Workflow Service | Temporal | Coordinate durable workflows. | Post-MVP |
| Cache | Redis | Improve measured read performance or support rate limiting. | As required |
| Notification Provider | TBD | Deliver price notifications. | Post-MVP |
| OCR Processing Component | TBD | Extract structured receipt information. | Future |

The introduction of additional runtime components
shall be justified by requirements and documented
architectural decisions.

### 4.10 Future Architecture Extension

```mermaid
flowchart TB
    Web["Next.js Web Application"]
    API["FastAPI Backend"]
    DB[("PostgreSQL + pgvector")]

    subgraph Future["Post-MVP Components"]
        Redis[("Redis Cache")]
        Temporal["Temporal Service"]
        Worker["Background Worker"]
    end

    Retailer["Approved Retailer APIs"]
    Notification["Notification Provider"]

    Web -->|REST API| API
    API -->|SQL| DB

    API -.->|Cache operations| Redis
    API -.->|Starts workflows| Temporal

    Worker -.->|Polls for tasks| Temporal
    Worker -.->|Stores validated data| DB
    Worker -.->|Retrieves product data| Retailer
    Worker -.->|Sends notifications| Notification

    classDef current fill:#2563eb,color:#ffffff,stroke:#1d4ed8
    classDef future fill:#f1f5f9,color:#334155,stroke:#94a3b8,stroke-dasharray:5 5

    class Web,API,DB current
    class Redis,Temporal,Worker,Retailer,Notification future
```

This diagram illustrates a possible future
architecture rather than the initial MVP deployment.

### 4.11 Container Deployment Strategy

During local development, application containers
shall be executable through a reproducible
Docker Compose configuration.

The initial development environment is expected
to include:

- Web application.
- Backend API.
- PostgreSQL with pgvector.
- Local identity provider where required.

Production deployment is planned to use
Google Cloud services.

The stateless web application and backend API
are candidates for deployment on Google Cloud Run.

Database and identity provider hosting shall
be evaluated separately.

Persistent database storage shall not depend on
the ephemeral filesystem of application instances.

The final deployment architecture shall be
defined in the deployment design and related ADRs.

### 4.12 Requirements Traceability

| Container | Supported Requirements |
|---|---|
| CNT-001 - Web Application | FR-001, FR-002, FR-007, FR-008, FR-009, FR-012, FR-013, FR-016, FR-038, FR-039, NFR-022, NFR-024 |
| CNT-002 - Backend API | FR-003, FR-005, FR-007, FR-010, FR-014, FR-017, FR-018, FR-019, FR-020, FR-022, FR-031, NFR-010, NFR-015, NFR-020 |
| CNT-003 - Application Database | FR-005, FR-006, FR-010, FR-012, FR-015, NFR-005, NFR-031 |

This matrix represents the main architectural
responsibilities rather than exhaustive coverage
of every application requirement.

Detailed component-level traceability shall be
defined in subsequent sections.

### 4.13 Design Decisions and Trade-offs

| Decision | Rationale | Trade-off |
|---|---|---|
| Separate frontend and backend | Clear application boundaries and independent development. | Requires API integration and authentication coordination. |
| Modular monolith backend | Reduces initial operational complexity. | Backend modules are initially deployed together. |
| PostgreSQL as primary data store | Supports relational integrity and transactions. | Database scaling requires workload-specific planning. |
| pgvector within PostgreSQL | Reduces infrastructure and data synchronization complexity. | Vector search competes for shared database resources. |
| Embedded AI orchestration | Simplifies integration with backend business logic. | AI workloads require careful timeout and resource management. |
| Deferred background infrastructure | Avoids unnecessary MVP dependencies. | Scheduled asynchronous features are postponed. |

These decisions remain subject to evaluation
through the Architecture Decision Record process.

---

## 5. Backend Component Design

### 5.1 Overview

The backend application shall be implemented using
FastAPI and Python following a modular monolith
architecture.

The backend shall organize functionality into
business-oriented modules with clearly defined
responsibilities and controlled dependencies.

Each module may contain presentation, application,
domain, and infrastructure responsibilities.

This design corresponds to Level 3 of the C4 model
and addresses the internal components of CNT-002.

### 5.2 Backend Architectural Objectives

The backend design shall support:

- Clear business module boundaries.
- Separation of HTTP handling and business logic.
- Centralized authentication and authorization.
- Reusable business operations.
- Reliable database transactions.
- Controlled external service integration.
- Independent testing of critical business rules.
- Maintainable and documented interfaces.
- Future architectural evolution.

### 5.3 Component Inventory

| ID | Component | Responsibility | Phase |
|---|---|---|---|
| CMP-001 | Identity Module | Application identities, authentication integration, and authorization policies. | MVP |
| CMP-002 | Catalog Module | Products, categories, brands, variants, and attributes. | MVP |
| CMP-003 | Offers Module | Merchants, product offers, prices, and comparison operations. | MVP |
| CMP-004 | Search Module | Keyword search, semantic retrieval, filtering, and ranking. | MVP |
| CMP-005 | AI Assistant Module | AI orchestration, authorized tools, and response validation. | MVP |
| CMP-006 | Administration Module | Administrative use cases and management operations. | MVP |
| CMP-007 | Health Module | Health and readiness endpoints. | Foundation |
| CMP-008 | Shared Infrastructure | Configuration, database sessions, logging, and external adapters. | Foundation |
| CMP-009 | Price Tracking Module | Watchlists, price history, and target prices. | Post-MVP |
| CMP-010 | Notification Module | Price change notifications and delivery management. | Post-MVP |
| CMP-011 | Vendor Module | Vendor-specific authorization and offer management. | Post-MVP |
| CMP-012 | Import Module | Authorized product data ingestion and normalization. | Post-MVP |
| CMP-013 | Document Processing Module | Receipt upload and structured OCR extraction. | Future |
| CMP-014 | AI Evaluation Component | Reproducible AI evaluation datasets and reports. | MVP |

### 5.4 Backend Component Diagram

```mermaid
flowchart TB
    Web["Next.js Web Application"]

    subgraph Backend["CNT-002: FastAPI Backend"]
        Router["HTTP API / Routers"]

        Identity["CMP-001: Identity"]
        Catalog["CMP-002: Catalog"]
        Offers["CMP-003: Offers"]
        Search["CMP-004: Search"]
        Assistant["CMP-005: AI Assistant"]
        Admin["CMP-006: Administration"]
        Health["CMP-007: Health"]
        Infra["CMP-008: Shared Infrastructure"]
        Evaluation["CMP-014: AI Evaluation"]

        Router --> Identity
        Router --> Catalog
        Router --> Offers
        Router --> Search
        Router --> Assistant
        Router --> Admin
        Router --> Health

        Offers -->|Product references| Catalog
        Search -->|Product retrieval| Catalog
        Search -->|Offer information| Offers
        Assistant -->|Authorized search tools| Search
        Assistant -->|Product details| Catalog
        Assistant -->|Offer comparison| Offers

        Admin -->|User management| Identity
        Admin -->|Catalog management| Catalog
        Admin -->|Offer management| Offers

        Identity --> Infra
        Catalog --> Infra
        Offers --> Infra
        Search --> Infra
        Assistant --> Infra
        Health --> Infra
        Evaluation -->|Evaluates responses| Assistant
    end

    DB[("PostgreSQL + pgvector")]
    IdP["Keycloak / OIDC"]
    Gemini["Google Gemini API"]
    Embedding["Embedding Service"]

    Web -->|REST / JSON| Router
    Infra -->|SQL / SQLAlchemy| DB
    Identity -->|Identity integration| IdP
    Assistant -->|AI inference adapter| Gemini
    Search -->|Embedding adapter| Embedding

    classDef module fill:#2563eb,color:#ffffff,stroke:#1d4ed8
    classDef infrastructure fill:#0f766e,color:#ffffff,stroke:#115e59
    classDef external fill:#475569,color:#ffffff,stroke:#334155

    class Identity,Catalog,Offers,Search,Assistant,Admin,Health,Evaluation module
    class Router,Infra,DB infrastructure
    class Web,IdP,Gemini,Embedding external
```

The diagram represents logical component
relationships rather than separate network
services.

All MVP backend business modules shall initially
operate within the same backend deployment.

The AI evaluation component may also be executed
as an offline development and CI process.

### 5.5 Layered Module Architecture

#### Presentation Layer

The presentation layer shall be responsible for:

- HTTP routing.
- Request parsing.
- Request and response schemas.
- Authentication dependencies.
- HTTP status codes.
- Error response mapping.

FastAPI routers shall delegate business operations
to application services.

Complex business logic shall not be implemented
directly inside route handlers.

#### Application Layer

The application layer shall coordinate application
use cases and business operations.

Its responsibilities include:

- Executing business use cases.
- Coordinating repositories.
- Enforcing application-level authorization.
- Applying domain policies.
- Managing transaction boundaries.
- Coordinating external integrations.
- Returning application results.

Application services shall not depend on
frontend-specific presentation details.

#### Domain Layer

The domain layer shall represent important
business concepts and rules.

Its responsibilities may include:

- Domain entities.
- Value objects.
- Business invariants.
- Domain validation.
- Ranking policies.
- Domain-specific exceptions.
- Repository abstractions where appropriate.

The domain layer should avoid unnecessary
dependencies on web frameworks and external
service implementations.

Simple modules may use a lightweight domain
structure to avoid excessive abstraction.

#### Infrastructure Layer

The infrastructure layer shall implement
technical integrations.

Its responsibilities include:

- SQLAlchemy persistence.
- Repository implementations.
- Database session management.
- External API adapters.
- Identity provider integration.
- AI provider integration.
- Application configuration.
- Logging and telemetry integration.

Infrastructure implementations shall remain
replaceable where replacement provides meaningful
testing or maintenance benefits.

### 5.6 Module Responsibilities

#### Identity Module — CMP-001

The identity module shall provide application-level
identity and authorization capabilities.

Responsibilities:

- Validate authenticated user identities.
- Map external identity identifiers to local users.
- Resolve application roles and permissions.
- Enforce access restrictions.
- Support authorized user management.
- Integrate with the designated identity provider.

The module shall not store user passwords.

Related requirements:

FR-001, FR-002, FR-003, FR-031,
BR-001 through BR-006.

#### Catalog Module — CMP-002

The catalog module shall manage canonical
product information.

Responsibilities:

- Product creation and modification.
- Product archival.
- Category management.
- Brand management.
- Product variant management.
- Attribute validation.
- Product identifier validation.
- Product detail retrieval.

Related requirements:

FR-005, FR-006, FR-013,
BR-007 through BR-013.

#### Offers Module — CMP-003

The offers module shall manage merchant-specific
product offers.

Responsibilities:

- Merchant information management.
- Product offer retrieval.
- Offer price validation.
- Currency validation.
- Availability representation.
- Offer comparison.
- Source and timestamp management.
- Shipping cost representation where available.

Related requirements:

FR-012, FR-015,
BR-014 through BR-023.

#### Search Module — CMP-004

The search module shall provide product retrieval
and ranking capabilities.

Responsibilities:

- Keyword-based search.
- Semantic product search.
- Search filtering.
- Sorting and pagination.
- Product ranking.
- Constraint enforcement.
- Search result normalization.
- Fallback to keyword search when appropriate.

The search module shall not require AI-generated
recommendations for standard keyword searches.

Related requirements:

FR-007, FR-008, FR-009, FR-010, FR-014,
BR-024 through BR-030.

#### AI Assistant Module — CMP-005

The AI assistant module shall coordinate
AI-powered shopping operations.

Responsibilities:

- Interpret natural language shopping queries.
- Select authorized application tools.
- Validate AI-generated tool parameters.
- Retrieve relevant product information.
- Generate grounded recommendations.
- Validate response claims and constraints.
- Handle missing or conflicting information.
- Track AI usage and latency.
- Handle external AI service failures.

The AI assistant shall access application data
through authorized application interfaces.

The external language model shall not receive
database credentials or unrestricted SQL access.

Related requirements:

FR-016 through FR-020,
NFR-047 through NFR-051,
BR-031 through BR-040.

#### Administration Module — CMP-006

The administration module shall coordinate
privileged application operations.

Responsibilities:

- Authorized catalog management.
- Authorized merchant and offer management.
- User management.
- Permitted role assignment.
- Administrative operation validation.

The module shall reuse existing business
services rather than duplicate their logic.

Related requirements:

FR-005, FR-031, BR-003, BR-006.

#### Health Module — CMP-007

The health module shall expose operational
health and readiness information.

Responsibilities:

- Application liveness reporting.
- Database connectivity checks.
- Application readiness reporting.
- Controlled reporting of dependency failures.

Health responses shall not expose credentials,
internal connection strings, or unnecessary
implementation details.

Related requirements:

NFR-040, AC-054.

#### Shared Infrastructure — CMP-008

Shared infrastructure shall provide reusable
technical capabilities.

Responsibilities:

- Environment-based configuration.
- Database engine and session management.
- Logging configuration.
- External HTTP client configuration.
- Common exception handling.
- Security integration utilities.
- Telemetry configuration.

Shared infrastructure shall not become an
unrestricted location for unrelated business logic.

#### AI Evaluation Component — CMP-014

The AI evaluation component shall measure
the behavior and quality of the AI assistant.

Responsibilities:

- Load version-controlled evaluation datasets.
- Execute controlled evaluation scenarios.
- Measure factual accuracy.
- Measure constraint satisfaction.
- Identify unsupported claims.
- Record response latency and usage.
- Generate reproducible evaluation reports.

The initial evaluation process may operate
outside the public application runtime.

Related requirements:

FR-022, NFR-049, NFR-050, AC-023.

### 5.7 Proposed Backend Directory Structure

The backend application shall be located under
apps/api/ within the project monorepo.

The following structure represents the proposed
target organization:

    apps/api/
    ├── pyproject.toml
    ├── Dockerfile
    ├── alembic.ini
    ├── migrations/
    ├── app/
    │   ├── __init__.py
    │   ├── main.py
    │   ├── api/
    │   │   ├── dependencies.py
    │   │   └── router.py
    │   ├── core/
    │   │   ├── config.py
    │   │   ├── exceptions.py
    │   │   ├── logging.py
    │   │   └── security.py
    │   ├── db/
    │   │   ├── base.py
    │   │   └── session.py
    │   └── modules/
    │       ├── identity/
    │       ├── catalog/
    │       ├── offers/
    │       ├── search/
    │       ├── assistant/
    │       ├── administration/
    │       └── health/
    ├── evaluations/
    │   ├── datasets/
    │   └── reports/
    └── tests/
        ├── unit/
        ├── integration/
        └── conftest.py

Only directories required by the current
implementation phase shall be created.

Future modules shall be introduced incrementally.

### 5.8 Example Business Module Structure

The catalog module may use the following
internal organization:

    catalog/
    ├── __init__.py
    ├── router.py
    ├── schemas.py
    ├── service.py
    ├── repository.py
    ├── models.py
    ├── exceptions.py
    └── domain/
        ├── entities.py
        ├── policies.py
        └── interfaces.py

| File | Responsibility |
|---|---|
| router.py | HTTP endpoints and response handling. |
| schemas.py | Pydantic request and response schemas. |
| service.py | Application use cases and operation coordination. |
| repository.py | Database persistence and query operations. |
| models.py | SQLAlchemy database mappings. |
| exceptions.py | Module-specific errors. |
| domain/entities.py | Business entities where needed. |
| domain/policies.py | Business rules and domain policies. |
| domain/interfaces.py | Abstractions for replaceable dependencies. |

The exact internal structure may vary according
to module complexity.

Separate domain entities and repository
abstractions shall be introduced when justified
rather than duplicated mechanically for every
database table.

### 5.9 Repository Pattern

Repositories shall encapsulate database access
for application services.

Repositories may provide operations such as:

- Retrieve an entity by identifier.
- Retrieve filtered collections.
- Persist new entities.
- Update existing entities.
- Execute domain-specific queries.

HTTP route handlers shall not contain
uncontrolled database access logic.

Repository interfaces may be introduced for
components requiring replaceable persistence
implementations or isolated unit testing.

A generic repository abstraction shall not be
required for all database operations.

Complex search operations may use dedicated
query services where appropriate.

### 5.10 Service Layer

Application services shall coordinate business
operations and enforce applicable policies.

For example, product creation may include:

1. Verify the actor's authorization.
2. Validate category and brand references.
3. Apply product business rules.
4. Persist the product.
5. Complete the database transaction.
6. Return the created product representation.

Service operations shall remain reusable across
HTTP endpoints, administrative operations, and
authorized internal application tools.

### 5.11 Dependency Injection

FastAPI dependency injection shall be used
to provide request-scoped dependencies.

Examples include:

- Database sessions.
- Authenticated user contexts.
- Authorization policies.
- Application services.
- External integration adapters.
- Configuration dependencies.

Application services should receive their
required dependencies explicitly.

Test implementations may replace external
services and repository dependencies.

### 5.12 Module Communication Rules

Backend modules shall communicate through
defined application interfaces.

The following rules shall apply:

- Modules shall avoid circular dependencies.
- Modules shall not depend on another module's
  HTTP router.
- Cross-module writes shall use defined
  application operations.
- Shared database access shall follow documented
  data ownership and transaction rules.
- External integrations shall use controlled
  adapters.
- The AI assistant shall not bypass business
  services or authorization policies.
- Administration shall reuse existing services.
- Shared infrastructure shall not contain
  unrelated business responsibilities.

Internal module communication shall initially
use in-process function or method calls.

Internal HTTP requests between modules within
the same backend process shall not be required.

### 5.13 Module Dependency Diagram

```mermaid
flowchart LR
    Admin["Administration"]
    AI["AI Assistant"]
    Search["Search"]
    Offers["Offers"]
    Catalog["Catalog"]
    Identity["Identity"]
    Shared["Shared Infrastructure"]

    Admin --> Identity
    Admin --> Catalog
    Admin --> Offers

    AI --> Search
    AI --> Catalog
    AI --> Offers

    Search --> Catalog
    Search --> Offers
    Offers --> Catalog

    Catalog --> Shared
    Offers --> Shared
    Identity --> Shared
    Search --> Shared
    AI --> Shared
```

Dependencies represent access to defined
application interfaces and technical facilities.

### 5.14 Transaction Management

The application service layer shall define
transaction boundaries for business operations.

Database sessions shall be scoped to the
appropriate request or application operation.

The following principles shall apply:

- Successful write operations shall be committed.
- Failed write operations shall be rolled back.
- Related database changes shall be atomic where
  required by business consistency.
- Repositories shall not independently commit
  unrelated transactions.
- Database transactions shall remain short.
- External network calls shall not unnecessarily
  hold open database transactions.

Background operations introduced in future
releases shall follow explicit consistency and
idempotency policies.

### 5.15 Synchronous and Asynchronous Processing

The backend shall use asynchronous request
handling where supported by its dependencies
and workload characteristics.

Blocking database or external network operations
shall not unnecessarily block the asynchronous
event loop.

Resource-intensive or long-running operations
may require:

- Bounded execution time.
- Separate worker execution.
- Controlled concurrency.
- Background task processing.
- Durable workflows in future releases.

The final database driver and execution model
shall be documented before implementation.

### 5.16 Error Handling

Backend modules shall define appropriate
application and domain errors.

A centralized exception handling mechanism
shall map these errors to consistent HTTP
responses.

Expected error categories include:

- Request validation errors.
- Authentication failures.
- Authorization failures.
- Resource not found errors.
- Business rule violations.
- Resource conflicts.
- External dependency failures.
- Unexpected internal errors.

Internal stack traces and sensitive implementation
details shall not be exposed to public clients.

Detailed error response contracts shall be
defined in Section 8.

### 5.17 Backend Testing Strategy

Backend tests shall include:

- Unit tests for business rules and algorithms.
- Application service tests.
- Repository integration tests.
- API integration tests.
- Authentication and authorization tests.
- External integration adapter tests.
- AI evaluation scenarios.

External AI services shall be mocked or stubbed
for deterministic tests where appropriate.

Controlled live-service evaluation shall be
performed separately from routine unit tests.

### 5.18 Requirements Traceability

| Component | Related Requirements |
|---|---|
| Identity | FR-001, FR-002, FR-003, FR-031 |
| Catalog | FR-005, FR-006, FR-013 |
| Offers | FR-012, FR-015 |
| Search | FR-007, FR-008, FR-009, FR-010, FR-014 |
| AI Assistant | FR-016, FR-017, FR-018, FR-019, FR-020 |
| Administration | FR-005, FR-031 |
| Health | NFR-040 |
| Shared Infrastructure | NFR-027, NFR-030, NFR-031, NFR-037 |
| AI Evaluation | FR-022, NFR-049, NFR-050 |

### 5.19 Backend Design Trade-offs

| Design Decision | Benefit | Trade-off |
|---|---|---|
| Business-oriented modules | Clear ownership and maintainability. | Module boundaries require discipline. |
| Service layer | Reusable application operations. | Adds coordination responsibilities. |
| Repository pattern | Controlled persistence access. | Excessive abstractions may increase complexity. |
| Dependency injection | Improved testability. | Requires explicit dependency management. |
| Shared database | Simpler transactions and initial deployment. | Independent service extraction requires planning. |
| In-process communication | Lower communication overhead. | Modules are initially deployed together. |
| Embedded AI orchestration | Simpler access to business services. | AI workload isolation requires explicit controls. |

These design decisions shall be reviewed through
Architecture Decision Records where appropriate.

---

## 6. Frontend Architecture

### 6.1 Overview

The frontend application shall be implemented
using Next.js, React, TypeScript, and Tailwind CSS.

The application shall use a feature-oriented
architecture supported by reusable user interface
components and documented backend interfaces.

The frontend represents CNT-001 in the
container architecture.

### 6.2 Frontend Architectural Objectives

The frontend architecture shall support:

- Maintainable feature boundaries.
- Reusable user interface components.
- Responsive application layouts.
- Accessible user interactions.
- Type-safe application interfaces.
- Predictable state management.
- Secure authentication integration.
- Efficient data loading.
- Automated frontend testing.
- Clear loading and error states.

### 6.3 Frontend Component Inventory

| ID | Component | Responsibility | Phase |
|---|---|---|---|
| WEB-001 | Application Shell | Navigation, layouts, and application-wide providers. | Foundation |
| WEB-002 | Authentication Feature | Login, registration, logout, and session integration. | MVP |
| WEB-003 | Product Catalog Feature | Product lists and product detail views. | MVP |
| WEB-004 | Search Feature | Search inputs, filters, sorting, and pagination. | MVP |
| WEB-005 | Comparison Feature | Product and merchant offer comparison. | MVP |
| WEB-006 | AI Assistant Feature | Natural language queries and recommendations. | MVP |
| WEB-007 | Administration Feature | Authorized catalog and user management. | MVP |
| WEB-008 | Shared UI Components | Reusable buttons, forms, dialogs, and feedback elements. | Foundation |
| WEB-009 | API Integration Layer | Backend API communication and response handling. | Foundation |
| WEB-010 | Watchlist Feature | Saved products and personal watchlists. | Post-MVP |
| WEB-011 | Price Alert Feature | Target price configuration and notifications. | Post-MVP |
| WEB-012 | Vendor Feature | Vendor-specific offer management. | Post-MVP |

### 6.4 Frontend Component Diagram

```mermaid
flowchart TB
    Browser["Web Browser"]

    subgraph Frontend["CNT-001: Next.js Application"]
        Router["App Router / Layouts"]

        Auth["Authentication Feature"]
        Catalog["Catalog Feature"]
        Search["Search Feature"]
        Comparison["Comparison Feature"]
        Assistant["AI Assistant Feature"]
        Admin["Administration Feature"]

        UI["Shared UI Components"]
        BFF["Server-side API Integration / BFF"]
        Session["Session and Identity Integration"]

        Router --> Auth
        Router --> Catalog
        Router --> Search
        Router --> Comparison
        Router --> Assistant
        Router --> Admin

        Catalog --> UI
        Search --> UI
        Comparison --> UI
        Assistant --> UI
        Admin --> UI

        Catalog --> BFF
        Search --> BFF
        Comparison --> BFF
        Assistant --> BFF
        Admin --> BFF

        Auth --> Session
        BFF --> Session
    end

    API["CNT-002: FastAPI Backend"]
    Identity["Keycloak / OIDC"]

    Browser -->|HTTPS| Router
    BFF -->|REST / JSON| API
    Session -->|OIDC| Identity
    Browser -->|Authentication redirects| Identity

    classDef feature fill:#2563eb,color:#ffffff,stroke:#1d4ed8
    classDef shared fill:#0f766e,color:#ffffff,stroke:#115e59
    classDef external fill:#475569,color:#ffffff,stroke:#334155

    class Auth,Catalog,Search,Comparison,Assistant,Admin feature
    class Router,UI,BFF,Session shared
    class Browser,API,Identity external
```

### 6.5 Routing Architecture

The application shall use the Next.js App Router
for page routing and layout composition.

The following routes are proposed for the MVP:

| Route | Purpose | Access |
|---|---|---|
| / | Landing page and product discovery. | Public |
| /products | Product catalog and search results. | Public |
| /products/[id] | Product details and retailer offers. | Public |
| /compare | Product specification comparison. | Public |
| /assistant | AI shopping assistant. | Consumer |
| /account | Basic account information and session controls. | Authenticated |
| /admin | Administration entry page. | Administrator |
| /admin/products | Product management. | Administrator |
| /admin/offers | Merchant and offer management. | Administrator |
| /admin/users | User and role management. | Administrator |

Authentication entry points and callback routes
shall be defined according to the selected
OIDC integration.

Advanced profile editing, watchlists, price alerts,
and vendor dashboards are planned for post-MVP
releases.

### 6.6 Proposed Frontend Directory Structure

The frontend application shall be located under
apps/web/ within the project monorepo.

The proposed structure is:

    apps/web/
    ├── package.json
    ├── tsconfig.json
    ├── next.config.ts
    ├── Dockerfile
    ├── public/
    ├── src/
    │   ├── app/
    │   │   ├── layout.tsx
    │   │   ├── globals.css
    │   │   ├── loading.tsx
    │   │   ├── error.tsx
    │   │   ├── not-found.tsx
    │   │   ├── (public)/
    │   │   │   ├── page.tsx
    │   │   │   ├── products/
    │   │   │   │   ├── page.tsx
    │   │   │   │   └── [id]/
    │   │   │   │       └── page.tsx
    │   │   │   └── compare/
    │   │   │       └── page.tsx
    │   │   ├── (protected)/
    │   │   │   ├── layout.tsx
    │   │   │   ├── account/
    │   │   │   └── assistant/
    │   │   ├── admin/
    │   │   │   ├── layout.tsx
    │   │   │   ├── page.tsx
    │   │   │   ├── products/
    │   │   │   ├── offers/
    │   │   │   └── users/
    │   │   └── api/
    │   ├── components/
    │   │   ├── ui/
    │   │   └── layout/
    │   ├── features/
    │   │   ├── auth/
    │   │   ├── catalog/
    │   │   ├── search/
    │   │   ├── comparison/
    │   │   ├── assistant/
    │   │   └── administration/
    │   ├── lib/
    │   │   ├── api/
    │   │   ├── auth/
    │   │   └── utils/
    │   ├── hooks/
    │   ├── types/
    │   └── config/
    ├── tests/
    └── e2e/

The structure shall be introduced incrementally.

Framework-generated configuration files and
version-specific conventions shall be verified
during project initialization.

### 6.7 Feature Module Structure

Feature modules shall group functionality
according to business responsibilities.

For example:

    features/catalog/
    ├── components/
    │   ├── ProductCard.tsx
    │   ├── ProductList.tsx
    │   └── ProductDetails.tsx
    ├── hooks/
    ├── api/
    ├── types.ts
    └── utils.ts

Feature-specific components shall remain
inside their respective feature modules.

Components shared by unrelated features may be
promoted to the common UI component directory.

The frontend shall avoid placing all business
functionality into a single global components
directory.

### 6.8 Component Design Principles

React components shall follow the following
principles:

- Clearly defined responsibilities.
- Explicit TypeScript props.
- Reusable presentation logic.
- Accessible HTML semantics.
- Controlled side effects.
- Predictable state updates.
- Composition where appropriate.
- Limited unnecessary dependencies.

Complex business rules and security-sensitive
authorization shall remain enforceable by
the backend.

### 6.9 Server and Client Components

Server Components shall be preferred for
non-interactive rendering and server-side
data access where appropriate.

Client Components shall be used for
functionality requiring:

- Browser event handlers.
- Interactive local state.
- Browser APIs.
- Client-side effects.
- Interactive forms.
- AI assistant input and response interactions.

The client-side component boundary shall be
kept as small as practical.

Server-only dependencies and secrets shall
not be included in client-side bundles.

### 6.10 Rendering Strategy

| Page or Feature | Proposed Rendering Strategy | Reason |
|---|---|---|
| Landing page | Static or server rendering | Efficient initial content delivery. |
| Product catalog | Server rendering with interactive client controls | Data retrieval and interactive filtering. |
| Product details | Server rendering with explicit freshness policy | Product and offer information. |
| Product comparison | Server and client component composition | Dynamic user-selected comparisons. |
| AI assistant | Client interactions with server-side API integration | Interactive query and response handling. |
| Account pages | Dynamic authenticated rendering | User-specific information. |
| Administration | Dynamic authenticated rendering | Protected application operations. |

The final rendering and caching behavior shall
be configured explicitly and verified against
the selected Next.js version.

User-specific and sensitive responses shall
not be placed in shared public caches.

### 6.11 State Management Strategy

State management shall distinguish between
different categories of application state.

| State Category | Example | Proposed Approach |
|---|---|---|
| Local UI state | Dialog visibility and input values. | React useState. |
| Complex local state | Multi-step interaction state. | React useReducer where appropriate. |
| URL state | Search filters, sorting, and pagination. | URL search parameters. |
| Server data | Product and offer information. | Server-side retrieval or a dedicated query solution where needed. |
| Session state | Authenticated identity and permissions. | Server-side session integration. |
| Shared client state | Cross-page comparison selections. | Feature-scoped context or a dedicated store when justified. |

A global state management library shall not
be introduced without a demonstrated need.

Redux Toolkit or other state management
solutions may be considered when application
state complexity justifies their adoption.

### 6.12 Backend for Frontend

The Next.js server may act as a Backend for
Frontend for browser-originated operations.

The BFF responsibilities may include:

- Server-side backend requests.
- Session integration.
- Access token handling.
- Request forwarding.
- Controlled response transformation.
- Frontend-specific error handling.

The BFF shall not duplicate backend business
rules or independently grant application
permissions.

Backend authorization shall remain authoritative.

Server-side authentication integration shall
include appropriate session protection and
CSRF controls.

The browser shall not receive privileged
backend credentials or external AI API keys.

### 6.13 API Integration

Frontend API integration shall use documented
backend contracts.

The integration layer shall provide:

- Configured backend service URLs.
- Type-safe request and response structures.
- Authentication context where required.
- Controlled request timeouts.
- Consistent error handling.
- Explicit caching behavior.
- Cancellation support where appropriate.

API client code shall be organized to avoid
duplicated request handling across unrelated
components.

TypeScript types may be generated from the
backend OpenAPI specification.

Generated types shall not replace runtime
validation at untrusted application boundaries.

The contract generation approach shall be
evaluated during API implementation.

### 6.14 Frontend Data Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React UI
    participant Web as Next.js Server / BFF
    participant API as FastAPI
    participant DB as PostgreSQL

    User->>UI: Search for a product
    UI->>Web: Update search parameters
    Web->>API: Request filtered products
    API->>DB: Execute validated query
    DB-->>API: Product records
    API-->>Web: Structured JSON response
    Web-->>UI: Updated page or data
    UI-->>User: Display search results
```

Search state shall be represented in URL
parameters where appropriate.

This supports reproducible search URLs,
browser navigation, and shareable filters.

### 6.15 Authentication and Protected Routes

The frontend shall integrate with the
designated OpenID Connect provider.

Protected pages shall verify the session
and relevant access restrictions before
returning sensitive information.

Authentication and authorization checks
may be performed at:

- Server-side page loading.
- Backend for Frontend handlers.
- Backend API endpoints.

Frontend route restrictions shall improve
user experience but shall not replace
backend authorization.

The application shall provide appropriate
behavior for:

- Unauthenticated users.
- Expired sessions.
- Unauthorized operations.
- Disabled accounts.
- Failed authentication attempts.

### 6.16 UI Component System

Shared UI components may include:

- Button.
- Input.
- Select.
- Checkbox.
- Dialog.
- Card.
- Table.
- Pagination.
- Badge.
- Loading indicator.
- Error message.
- Empty state.

Tailwind CSS shall support consistent styling.

The design system shall define reusable
conventions for:

- Typography.
- Color tokens.
- Spacing.
- Layout.
- Responsive breakpoints.
- Focus states.
- Component variants.
- Feedback messages.

Feature-specific UI components shall remain
within their respective feature modules.

### 6.17 Accessibility and Responsive Design

The frontend shall target WCAG 2.2 Level AA
accessibility requirements.

Critical user journeys shall consider:

- Semantic HTML.
- Keyboard navigation.
- Visible focus indicators.
- Accessible form labels.
- Accessible validation messages.
- Appropriate contrast.
- Screen reader compatibility.
- Reduced-motion preferences.
- Responsive layouts.

AI response updates shall be presented in
an accessible manner without causing
unnecessary repeated announcements.

Automated accessibility checks shall be
supplemented by manual verification.

Related requirements:

NFR-022 through NFR-026.

### 6.18 Loading and Error States

Data-driven interfaces shall provide clear
representations of application states.

| State | Expected Behavior |
|---|---|
| Initial loading | Display an appropriate loading indicator or skeleton. |
| Success | Display validated application data. |
| Empty | Explain that no matching information is available. |
| Validation error | Display actionable form or query feedback. |
| Unauthorized | Request authentication or explain access restrictions. |
| External service failure | Display a controlled failure message and available alternatives. |
| Unexpected error | Display a safe general error message. |

The application shall not expose backend
stack traces or sensitive configuration
through frontend errors.

### 6.19 Frontend Performance

The frontend shall consider:

- Appropriate server-side rendering.
- Limited unnecessary client-side JavaScript.
- Code splitting.
- Optimized image delivery.
- Efficient data loading.
- Controlled caching.
- Avoidance of redundant requests.
- Pagination for large result collections.
- Cancellation of obsolete search requests.

Performance optimization shall be based
on measurements rather than assumptions.

### 6.20 Localization

The initial user interface shall support
English and CHF-based price representation.

The frontend shall use consistent formatting
for:

- Currency values.
- Numeric values.
- Dates and timestamps.
- Validation messages.

The architecture should support future
German localization without requiring
major structural changes.

Related requirements:

FR-038, FR-039, FR-040.

### 6.21 Frontend Testing Strategy

Frontend testing shall include:

- Unit tests for utility functions.
- Component tests.
- Form validation tests.
- Search interaction tests.
- API integration tests with controlled responses.
- Accessibility checks.
- End-to-end user journey tests.

Vitest and appropriate React testing utilities
are proposed for frontend unit and component
testing.

Playwright is proposed for end-to-end testing.

Critical frontend journeys shall include:

- Product discovery.
- Search and filtering.
- Product detail navigation.
- Offer comparison.
- Authentication.
- AI shopping interactions.
- Administrative access restrictions.

### 6.22 Requirements Traceability

| Component | Related Requirements |
|---|---|
| Authentication | FR-001, FR-002, FR-003 |
| Catalog | FR-005, FR-006, FR-013 |
| Search | FR-007, FR-008, FR-009, FR-010, FR-014 |
| Comparison | FR-012, FR-013, FR-015 |
| AI Assistant | FR-016, FR-018, FR-019, FR-020 |
| Administration | FR-005, FR-031 |
| Shared UI | NFR-022, NFR-023, NFR-024, NFR-025, NFR-026 |
| API Integration | NFR-028, NFR-010 |
| Localization | FR-038, FR-039 |

### 6.23 Frontend Design Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Next.js App Router | Integrated routing and server rendering. | Requires clear server-client boundaries. |
| Feature-oriented structure | Better maintainability and ownership. | Shared functionality requires coordination. |
| Server Components | Reduced unnecessary client-side code. | Requires server-side execution awareness. |
| Backend for Frontend | Controlled session and API integration. | Adds a server-side communication layer. |
| URL-based search state | Shareable and reproducible searches. | Requires consistent parameter management. |
| Minimal global state | Reduced initial application complexity. | Shared state solutions may be needed later. |
| OpenAPI-based types | Reduced contract duplication. | Requires a maintained generation workflow. |

Frontend technology selections and security
integration details remain subject to
technical validation and architecture decisions.

---

## 7. Database Architecture

### 7.1 Overview

SmartShop AI shall use PostgreSQL as its primary
relational database management system.

The database architecture shall support relational
data integrity, transactional consistency, product
discovery, retailer offer comparison, and semantic
product retrieval.

The pgvector extension is proposed for storing
and querying product embeddings.

This section defines the conceptual database
architecture of CNT-003.

The detailed logical and physical database schema
shall be documented separately in:

docs/architecture/ERD.md

Related issue: SSAI-004.

### 7.2 Database Architectural Objectives

The database architecture shall support:

- Reliable persistence of application data.
- Referential integrity between related entities.
- Consistent product and offer information.
- Efficient filtering and retrieval.
- Transactional business operations.
- Controlled access to personal information.
- Semantic search capabilities.
- Version-controlled schema migrations.
- Reproducible development and testing.
- Future extension without unnecessary redesign.

### 7.3 Database Technology Selection

| Component | Proposed Technology |
|---|---|
| Relational database | PostgreSQL |
| Vector search | pgvector |
| Object-relational mapping | SQLAlchemy |
| Database migrations | Alembic |
| PostgreSQL driver | psycopg or asyncpg |
| Local execution | Docker Compose |
| Integration testing | PostgreSQL test database |
| Production database | Managed PostgreSQL service, subject to evaluation |

The PostgreSQL driver and database execution model
shall be selected and documented before application
implementation.

The production database provider shall be evaluated
according to cost, availability, security, backup
capabilities, and pgvector compatibility.

### 7.4 Database Design Principles

The database design shall follow these principles:

- Relational integrity shall be enforced using
  primary keys, foreign keys, and constraints.
- Core relational data shall generally follow
  Third Normal Form where practical.
- Controlled denormalization may be introduced
  when justified by measured performance needs.
- Monetary values shall use exact decimal types.
- Timestamps shall use timezone-aware data types.
- Sensitive information shall be minimized.
- Schema changes shall be version-controlled.
- Database access shall use authorized application
  connections.
- Flexible product attributes shall not replace
  essential relational constraints.

PostgreSQL shall remain the authoritative source
for core application data.

Embeddings, caches, and derived search data
shall not replace authoritative business records.

### 7.5 Database Entity Inventory

#### MVP Entities

| ID | Entity | Responsibility | Owning Module |
|---|---|---|---|
| ENT-001 | users | Local application identity and profile references. | Identity |
| ENT-002 | categories | Product classification and category hierarchy. | Catalog |
| ENT-003 | brands | Normalized product brand information. | Catalog |
| ENT-004 | products | Canonical product model information. | Catalog |
| ENT-005 | product_variants | Distinguishable product configurations. | Catalog |
| ENT-006 | product_identifiers | External identifiers such as GTIN. | Catalog |
| ENT-007 | merchants | Retailer and merchant information. | Offers |
| ENT-008 | offers | Merchant-specific prices and availability. | Offers |
| ENT-009 | data_sources | Product and offer source information. | Shared data ingestion infrastructure |
| ENT-010 | product_embeddings | Vector representations of searchable product information. | Search |

#### Post-MVP Entities

| ID | Entity | Responsibility | Owning Module |
|---|---|---|---|
| ENT-011 | price_history | Historical offer price observations. | Price Tracking |
| ENT-012 | watchlists | Consumer-managed product collections. | Price Tracking |
| ENT-013 | watchlist_items | Products or variants included in watchlists. | Price Tracking |
| ENT-014 | price_alerts | User-defined target price conditions. | Price Tracking |
| ENT-015 | notifications | Notification events and delivery state. | Notifications |
| ENT-016 | vendor_memberships | User authorization for specific merchants. | Vendor |
| ENT-017 | audit_logs | Security-sensitive administrative events. | Administration |

The final entity inventory shall be reviewed
during detailed database design.

Post-MVP entities shall not be created until
required by the implementation scope.

### 7.6 Conceptual Entity Relationship Diagram

```mermaid
erDiagram
    CATEGORY |o--o{ CATEGORY : contains
    CATEGORY ||--o{ PRODUCT : classifies
    BRAND |o--o{ PRODUCT : identifies
    PRODUCT ||--o{ PRODUCT_VARIANT : contains
    PRODUCT_VARIANT ||--o{ PRODUCT_IDENTIFIER : has
    PRODUCT_VARIANT ||--o{ OFFER : receives
    MERCHANT ||--o{ OFFER : publishes
    DATA_SOURCE ||--o{ OFFER : supplies
    PRODUCT_VARIANT ||--o{ PRODUCT_EMBEDDING : represents
    DATA_SOURCE |o--o{ PRODUCT : supplies
    DATA_SOURCE |o--o{ PRODUCT_IDENTIFIER : documents
```


The diagram represents the main conceptual
relationships of the initial product catalog.

A published product shall have at least one
valid product variant.

Draft products may temporarily have no variants.

A product without multiple configurations may
use a single default variant.

A product variant may have multiple offers from
different merchants.

Detailed cardinality rules and foreign key
constraints shall be defined in the ERD document.

Canonical products and product identifiers
may reference an optional primary data source.

These relationships support catalog provenance
and identifier conflict investigation.

Every commercial offer shall continue to
reference exactly one data source.

Imported product records shall retain sufficient
source information to satisfy the applicable
data licensing and traceability requirements.

Detailed foreign key definitions, nullability,
and referential actions are specified in ERD.md.


### 7.7 Product and Product Variant Design

Products and product variants shall represent
different levels of catalog information.

A product represents a canonical product model.

A product variant represents a distinguishable
configuration of that product.

For example:

| Entity | Example |
|---|---|
| Product | Apple MacBook Pro 14 M5 |
| Variant A | 16 GB RAM, 512 GB SSD |
| Variant B | 24 GB RAM, 512 GB SSD |
| Variant C | 24 GB RAM, 1 TB SSD |

Merchant offers shall reference product variants
rather than ambiguous product names.

This design shall reduce incorrect comparisons
between products with materially different
specifications.

Related requirements:

FR-005, FR-006, FR-012, FR-013,
BR-007 through BR-013.

### 7.8 Product Attribute Strategy

Product attributes may vary significantly
between product categories.

Examples include:

| Category | Example Attributes |
|---|---|
| Laptop | RAM, processor, storage, display size |
| Smartphone | Storage, display size, battery capacity |
| Television | Resolution, screen size, display technology |

Frequently queried and business-critical data
shall use appropriately typed fields or
normalized attribute representations.

Category-specific attributes may initially
use validated PostgreSQL JSONB fields.

JSONB attributes shall follow documented
naming conventions, data types, and units.

For example:

```json
{
  "ram_gb": 24,
  "storage_gb": 512,
  "screen_size_inches": 14,
  "processor": "Apple M5"
}
```

Attribute values shall be validated according
to the applicable category rules.

Unknown attributes shall not be replaced
with fabricated default values.

JSONB shall not be used as a substitute for
foreign keys or core relational integrity.

The final attribute strategy shall be evaluated
during SSAI-004.

### 7.9 Merchant and Offer Design

A merchant represents a retailer or business
providing product offers.

An offer represents a merchant-specific listing
for an identifiable product variant.

Offer records shall contain sufficient
information to support:

- Product variant identification.
- Merchant identification.
- Current observed price.
- Currency.
- Product availability.
- External offer identifier where available.
- Product listing URL.
- Observation timestamp.
- Data source reference.
- Verification and demonstration status.
- Shipping costs when available.

Offers shall not duplicate the complete
canonical product definition.

An offer shall not be presented as verified
current information when its data freshness
requirements are not satisfied.

The uniqueness strategy for merchant offers
shall consider external offer identifiers
and source-specific listing identities.

Related requirements:

FR-012, FR-015,
BR-014 through BR-023.

### 7.10 Monetary Data Types

Monetary values shall use PostgreSQL NUMERIC
rather than floating-point data types.

The initial proposed type is:

    NUMERIC(12, 2)

The application shall use Python Decimal
for monetary calculations and validation.

Monetary API values shall be serialized
as decimal strings to preserve precision.

Example:

```json
{
  "price": "1699.90",
  "currency": "CHF",
  "shipping_cost": null
}
```

Unknown shipping costs shall be represented
as null rather than zero.

Offer prices shall be greater than zero.

Shipping costs, when known, shall not be negative.

Currency codes shall use standardized
three-character currency identifiers.

The initial comparison market shall use CHF.

Incompatible currencies shall not be compared
directly without an approved conversion mechanism.

Related business rules:

BR-015, BR-016, BR-017, BR-020,
BR-022, BR-023.

### 7.11 Primary Key Strategy

UUID values are proposed as primary identifiers
for core application entities.

The initial implementation may use UUID version 4.

Benefits include:

- Identifier generation without centralized
  sequential allocation.
- Consistent identifiers across environments.
- Reduced exposure of sequential record counts.
- Support for future distributed data operations.

UUID identifiers shall not be treated as an
authorization or access control mechanism.

The impact of UUID size and random insertion
patterns on database indexes shall be considered.

Alternative identifier strategies may be
evaluated through Architecture Decision Records.

### 7.12 Foreign Keys and Referential Integrity

Foreign key constraints shall enforce valid
relationships between core database entities.

Examples include:

- A product shall reference a valid category.
- A product variant shall reference an existing
  product.
- An offer shall reference an existing product
  variant and merchant.
- An embedding shall reference an existing
  product variant.

Deletion behavior shall be defined explicitly
for each relationship.

The system shall avoid unintended cascading
deletion of important business records.

Archival shall be preferred where historical
or business information must be preserved.

### 7.13 Database Constraints

Database constraints shall complement application
validation and business rule enforcement.

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Unique entity identification. |
| FOREIGN KEY | Referential integrity. |
| UNIQUE | Prevention of prohibited duplicate values. |
| NOT NULL | Enforcement of mandatory fields. |
| CHECK | Enforcement of valid value conditions. |

Representative constraints include:

- Offer price greater than zero.
- Shipping cost greater than or equal to zero,
  when provided.
- Required category references.
- Unique external identity references.
- Valid product and offer status values.
- Unique normalized product identifiers where
  applicable to the identifier type.

Application validation shall not replace
essential database integrity constraints.

### 7.14 Database Indexing Strategy

Indexes shall be selected according to
documented query patterns.

The initial indexing strategy may include:

| Entity | Proposed Index | Purpose |
|---|---|---|
| products | category_id, brand_id | Category and brand filtering. |
| product_variants | product_id | Product variant retrieval. |
| product_identifiers | identifier_type, normalized_value | Product matching. |
| offers | variant_id, merchant_id | Retailer offer retrieval. |
| offers | variant_id, currency, price | Price comparison. |
| offers | observed_at | Offer freshness queries. |
| products and variants | GIN search document index | Keyword search. |
| product_variants | Selected JSONB expression indexes | Attribute filtering. |
| product_embeddings | Vector similarity index | Semantic retrieval. |

PostgreSQL B-tree indexes shall be considered
for equality, range, and ordering operations.

GIN indexes may support full-text search and
appropriate JSONB queries.

HNSW or IVFFlat indexes may be evaluated for
vector similarity search.

Indexes shall not be created indiscriminately.

Index selection shall consider:

- Query execution plans.
- Read and write workloads.
- Storage consumption.
- Data distribution.
- Query selectivity.
- Index maintenance overhead.

EXPLAIN ANALYZE and reproducible benchmarks
shall be used where appropriate.

### 7.15 Semantic Search Storage

The pgvector extension shall support storage
and retrieval of product embeddings.

An embedding record is expected to contain:

- Unique embedding identifier.
- Product variant reference.
- Embedding model identifier.
- Embedding model version.
- Source content hash.
- Vector representation.
- Creation timestamp.
- Embedding processing status.

Embedding dimensions shall be determined
by the selected embedding model.

The application shall not compare embeddings
generated using incompatible vector spaces.

A change of embedding model may require
regeneration of stored vectors.

A compatible dimension and indexing strategy
shall be defined before implementation.

Embeddings shall be treated as derived
search representations rather than
authoritative product records.

Keyword search shall remain available
when semantic search cannot be performed.

Related requirements:

FR-010, NFR-005, NFR-020.

### 7.16 Data Ownership

Each backend module shall own the write
operations associated with its business data.

| Module | Primary Data Ownership |
|---|---|
| Identity | users |
| Catalog | categories, brands, products, product_variants, product_identifiers |
| Offers | merchants, offers |
| Search | product_embeddings and derived search data |
| Price Tracking | price_history, watchlists, watchlist_items, price_alerts |
| Notifications | notifications |
| Vendor | vendor_memberships |
| Administration | audit_logs |

The Administration module shall coordinate
operations through the owning business modules.

Cross-module reads may use documented query
interfaces or optimized read models.

Cross-module writes shall respect defined
business service and transaction boundaries.

Shared database access shall not permit
uncontrolled modification of another module's
business data.

### 7.17 Identity and Personal Data

User authentication credentials shall be
managed by the designated identity provider.

The application database shall not store
user passwords.

Local user records may contain:

- Internal user identifier.
- External identity provider issuer.
- External subject identifier.
- Required application profile information.
- Account status.
- Creation and update timestamps.

The combination of identity issuer and
subject identifier shall uniquely identify
an external account.

Application authorization shall remain
enforceable by the backend.

The authoritative role management strategy
shall be defined in Section 9.

Personal information shall be stored only
when required by application functionality.

### 7.18 Data Lifecycle and Archival

Business records may use lifecycle states
such as:

- Draft.
- Published.
- Inactive.
- Archived.

Archived products shall be excluded from
public product search results.

Inactive offers shall not be presented as
currently available offers.

Archival shall not be confused with permanent
data deletion.

Personal data deletion shall follow applicable
retention and privacy requirements.

Retention periods shall be defined before
production operation.

### 7.19 Database Transaction Strategy

Database transactions shall preserve
business consistency.

The service layer shall define transaction
boundaries for application operations.

Related changes shall be committed
atomically where required.

For example, creating a product together
with its initial variant may require a
single database transaction.

Failed operations shall be rolled back.

The initial transaction isolation level
may use PostgreSQL READ COMMITTED.

Operations requiring stronger consistency
shall evaluate locking or higher isolation
levels according to their business needs.

Long-running AI and external HTTP requests
shall not unnecessarily hold database
transactions open.

### 7.20 Database Connection Management

The backend shall use controlled database
connection pooling.

Database sessions shall be scoped to
requests or application operations.

Sessions shall be closed or released
after operations complete.

Connection pool configuration shall consider:

- Database connection limits.
- Backend instance count.
- Concurrent request volume.
- Transaction duration.
- Connection timeout requirements.

Horizontal application scaling shall not
produce uncontrolled database connection growth.

### 7.21 Database Migration Strategy

Alembic shall manage version-controlled
database schema changes.

Migration practices shall include:

- Review generated migration files.
- Test migrations on controlled databases.
- Apply migrations in the correct order.
- Document destructive schema changes.
- Preserve existing business data where required.
- Verify application compatibility.
- Define rollback or recovery procedures.

Automatic schema creation through ORM
metadata shall not replace production
migration management.

Production migrations shall be executed
through a controlled deployment process
rather than independently by every
application instance.

### 7.22 Database Security

Database security controls shall include:

- Least-privilege database accounts.
- Separate application and migration
  permissions where appropriate.
- Restricted network access.
- Secure connection configuration.
- Parameterized database queries.
- Protected database credentials.
- Controlled backup access.
- Logging without sensitive data exposure.

The application database shall not be
directly accessible by public web clients
or external language models.

### 7.23 Backup and Recovery

Production database operations shall
include documented backup and restoration
procedures.

Backup planning shall consider:

- Automated backup frequency.
- Backup retention.
- Encryption.
- Access restrictions.
- Recovery Point Objective (RPO).
- Recovery Time Objective (RTO).
- Restoration testing.

RPO and RTO targets shall be established
before production operation.

The existence of a backup shall not be
treated as proof of successful recovery.

### 7.24 Database Scalability

Initial database scaling shall prioritize:

- Efficient SQL queries.
- Appropriate indexes.
- Pagination.
- Connection pooling.
- Controlled database transactions.
- Query performance monitoring.

Future scaling options may include:

- Vertical scaling.
- Read replicas.
- Query caching.
- Table partitioning.
- Dedicated search infrastructure.

These mechanisms shall only be introduced
when justified by measured workload demands.

### 7.25 Database Testing

Database verification shall include:

- Foreign key constraint testing.
- Unique constraint testing.
- Monetary value validation.
- Transaction rollback testing.
- Migration testing.
- Repository integration testing.
- Search query verification.
- Vector retrieval evaluation.
- Query performance benchmarks.

Integration tests shall use PostgreSQL
where database-specific behavior is relevant.

SQLite shall not be treated as an equivalent
replacement for testing PostgreSQL-specific
features such as JSONB, full-text search,
and pgvector.

### 7.26 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Catalog data model | FR-005, FR-006, BR-007 through BR-013 |
| Merchant and offer model | FR-012, FR-015, BR-014 through BR-023 |
| Semantic search storage | FR-010, NFR-005 |
| Database constraints | NFR-011, BR-015 |
| Database migrations | NFR-031 |
| Data access restrictions | NFR-010, NFR-043 |
| Transactions and consistency | NFR-019 |
| Database backups | NFR-021 |
| Database performance | NFR-001, NFR-002, NFR-005 |
| Personal data lifecycle | NFR-042, NFR-044 |

### 7.27 Database Design Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| PostgreSQL | Relational integrity and mature transaction support. | Scaling requires workload-specific planning. |
| pgvector | Unified relational and vector storage. | Shared database resource consumption. |
| UUID identifiers | Flexible identifier generation. | Larger indexes and insertion overhead. |
| JSONB attributes | Flexible product specifications. | Requires explicit validation and query planning. |
| Normalized core entities | Reduced duplication and improved integrity. | May require additional joins. |
| Shared database | Simpler initial deployment and transactions. | Future service extraction requires data ownership planning. |

### 7.28 Detailed Database Design Deliverables

The following items shall be completed under
SSAI-004:

- Detailed Entity Relationship Diagram.
- Entity and column definitions.
- PostgreSQL data types.
- Primary and foreign keys.
- Cardinality and optionality rules.
- Unique and check constraints.
- Index definitions.
- Data lifecycle rules.
- Initial schema migration planning.

This section establishes the database
architecture rather than the final physical
database schema.

---

## 8. API Design

### 8.1 Overview

SmartShop AI shall expose a documented HTTP API
for communication between the Next.js frontend
and the FastAPI backend.

The API shall follow resource-oriented REST
design principles where appropriate.

JSON shall be the primary request and response
representation.

The API shall provide consistent validation,
authentication, authorization, error handling,
pagination, and versioning conventions.

### 8.2 API Architectural Objectives

The API design shall support:

- Clear resource-oriented interfaces.
- Predictable request and response contracts.
- Secure authentication and authorization.
- Consistent business rule enforcement.
- Input validation.
- Structured error responses.
- Efficient collection retrieval.
- Frontend and backend contract consistency.
- Automated API testing.
- Future API evolution.

### 8.3 API Versioning

The initial application API shall use
the following version prefix:

    /api/v1

Example:

    GET /api/v1/products

Breaking API changes may require a new
major API version.

Backward-compatible additions should remain
within the existing API version where appropriate.

API versions shall not be confused with
application release versions.

For example, application release v1.3.0
may continue to use API version v1.

Operational health endpoints may remain
outside the versioned application API.

### 8.4 Communication Standards

| Property | Standard |
|---|---|
| Application protocol | HTTP |
| Production transport security | HTTPS |
| Request representation | JSON |
| Response representation | JSON |
| API documentation | OpenAPI |
| Authentication | OAuth 2.0 access tokens |
| Identity integration | OpenID Connect |
| Error representation | Problem Details for HTTP APIs |
| Date and time format | ISO 8601 / RFC 3339 |
| Resource identifiers | UUID strings |
| Monetary values | Decimal strings |
| Currency identifiers | ISO 4217 currency codes |

Internal development communication may
use HTTP within an isolated local environment.

### 8.5 API Naming Conventions

API endpoints shall use consistent naming
conventions.

The following guidelines shall apply:

- Use plural nouns for resource collections.
- Use lowercase URL paths.
- Use hyphens for multi-word path segments.
- Use snake_case for JSON properties and
  query parameter names.
- Use resource identifiers in path parameters.
- Use HTTP methods to express standard
  resource operations.
- Avoid unnecessary endpoint nesting.
- Use explicit operation endpoints when
  resource-based operations are insufficient.

Examples:

    GET /api/v1/products
    GET /api/v1/products/{product_id}
    GET /api/v1/products/{product_id}/offers
    POST /api/v1/admin/products
    PATCH /api/v1/admin/products/{product_id}

### 8.6 HTTP Method Semantics

| Method | Purpose | Expected Idempotency |
|---|---|---|
| GET | Retrieve a resource or collection. | Yes |
| POST | Create a resource or execute an operation. | Not guaranteed |
| PUT | Replace a resource representation. | Yes |
| PATCH | Partially update a resource. | Depends on operation semantics |
| DELETE | Remove a resource or resource association. | Yes |

GET requests shall not intentionally
modify application business state.

Retry behavior shall consider the
idempotency of the requested operation.

A successful repeated DELETE operation
may return a different status code while
preserving the same intended final state.

### 8.7 MVP API Endpoint Inventory

The following endpoints represent the
proposed initial API contracts.

All application endpoints listed below
use the /api/v1 prefix unless stated otherwise.

#### Operational Endpoints

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | /health/live | Report application liveness. | Operational |
| GET | /health/ready | Report application readiness. | Operational |

Operational endpoints shall expose only
minimal information.

Infrastructure access restrictions shall be
configured according to deployment requirements.

#### Product Catalog Endpoints

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | /products | Retrieve products using search and filters. | Public |
| GET | /products/{product_id} | Retrieve product details. | Public |
| GET | /products/{product_id}/variants | Retrieve product configurations. | Public |
| GET | /products/{product_id}/offers | Retrieve product offers grouped or filtered by variant. | Public |
| GET | /variants/{variant_id} | Retrieve a specific product variant. | Public |
| GET | /variants/{variant_id}/offers | Retrieve comparable offers for a specific variant. | Public |
| GET | /categories | Retrieve product categories. | Public |
| GET | /brands | Retrieve product brands. | Public |
| GET | /merchants | Retrieve published merchant information. | Public |

Unpublished and archived products shall
not be returned through public catalog
endpoints.

#### Search and Comparison Endpoints

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | /products | Keyword search, filtering, sorting, and pagination. | Public |
| POST | /search/semantic | Execute a semantic product search. | Public, rate-limited |
| POST | /comparisons | Compare selected product variants without persisting a comparison. | Public |

The standard product listing endpoint
shall support keyword search through
query parameters.

The semantic search endpoint may accept
a structured request body containing
natural language queries and filters.

#### Identity Endpoints

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | /users/me | Retrieve the authenticated user's application profile. | Authenticated |

Login, registration, logout, and token
issuance shall be handled through the
designated identity provider integration.

The backend shall not implement a separate
password-based authentication system
unless the architecture is explicitly changed.

#### AI Assistant Endpoints

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | /assistant/query | Process a natural language shopping request. | Consumer |

The initial endpoint shall return a
structured recommendation response.

Streaming and persistent conversation
management may be introduced later.

AI evaluation tooling shall initially
operate through controlled development
or administrative processes.

Public AI evaluation endpoints are not
required for the MVP.

#### Administration Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /admin/products | Retrieve products including non-public records. |
| POST | /admin/products | Create a product and its required initial data. |
| PATCH | /admin/products/{product_id} | Update product information. |
| POST | /admin/products/{product_id}/archive | Archive a product. |
| POST | /admin/products/{product_id}/variants | Create a product variant. |
| PATCH | /admin/variants/{variant_id} | Update a product variant. |
| POST | /admin/categories | Create a category. |
| PATCH | /admin/categories/{category_id} | Update a category. |
| POST | /admin/brands | Create a brand. |
| PATCH | /admin/brands/{brand_id} | Update a brand. |
| GET | /admin/merchants | Retrieve merchant records. |
| POST | /admin/merchants | Create a merchant. |
| PATCH | /admin/merchants/{merchant_id} | Update merchant information. |
| GET | /admin/offers | Retrieve offer records. |
| POST | /admin/offers | Create a merchant offer. |
| PATCH | /admin/offers/{offer_id} | Update an offer. |
| GET | /admin/users | Retrieve managed user records. |
| PATCH | /admin/users/{user_id} | Perform permitted user management operations. |
| PUT | /admin/users/{user_id}/roles | Replace permitted application role assignments. |

All administration endpoints shall
require administrator authorization.

Role assignment shall be restricted to
explicitly permitted operations.

The final identity management interfaces
shall be aligned with Section 9.

### 8.8 Post-MVP API Endpoint Inventory

The following endpoints are planned
for future releases.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /watchlists | Retrieve the user's watchlists. |
| POST | /watchlists | Create a watchlist. |
| POST | /watchlists/{id}/items | Add a product variant. |
| DELETE | /watchlists/{id}/items/{item_id} | Remove a watchlist item. |
| GET | /offers/{offer_id}/price-history | Retrieve historical offer prices. |
| GET | /price-alerts | Retrieve personal price alerts. |
| POST | /price-alerts | Create a price alert. |
| PATCH | /price-alerts/{id} | Modify or deactivate a price alert. |
| GET | /notifications | Retrieve personal notifications. |
| PATCH | /notifications/{id} | Update notification state. |
| GET | /vendor/offers | Retrieve authorized merchant offers. |
| POST | /vendor/offers | Create an authorized merchant offer. |
| PATCH | /vendor/offers/{id} | Update an authorized merchant offer. |
| POST | /admin/imports | Start an authorized product data import. |

These endpoints shall not be implemented
during the initial project foundation sprint.

### 8.9 Query Parameter Design

Collection endpoints shall support
validated query parameters.

The proposed product search parameters
are defined below.

| Parameter | Type | Default | Purpose |
|---|---|---|---|
| q | string | None | Keyword search query. |
| category | string | None | Category slug. |
| brand | string | None | Brand slug. |
| min_price | decimal | None | Minimum eligible offer price. |
| max_price | decimal | None | Maximum eligible offer price. |
| currency | string | CHF | Comparison currency. |
| in_stock | boolean | None | Filter by reported availability. |
| ram_gb | integer | None | Minimum RAM for applicable categories. |
| sort | enum | relevance | Result ordering. |
| page | integer | 1 | Requested page number. |
| page_size | integer | 20 | Number of results per page. |

Example:

    GET /api/v1/products?q=laptop
        &brand=apple
        &max_price=1800
        &ram_gb=24
        &sort=price_asc
        &page=1
        &page_size=20

The example is formatted across multiple
lines for readability.

Query parameters shall be validated
before database execution.

The maximum page size is initially
proposed as 100 records.

Price and availability filters shall be
evaluated against compatible offers.

Variant-specific constraints shall be
applied to the same eligible variant.

The system shall not combine an attribute
from one variant with a price from a
different variant to produce a false match.

### 8.10 Sorting Strategy

The following sort options are proposed:

| Value | Description |
|---|---|
| relevance | Search relevance and documented ranking rules. |
| price_asc | Lowest eligible offer price first. |
| price_desc | Highest value of the lowest eligible offer price first. |
| newest | Recently published products first. |
| name_asc | Product name in ascending order. |

Price sorting shall use the lowest eligible
offer price for the matching variant or
product result.

Records without eligible prices shall be
handled according to an explicit null
ordering policy.

A stable unique identifier shall be used
as a deterministic tie-breaker.

Sort fields shall be selected from an
allowlist rather than interpolated directly
into SQL statements.

### 8.11 Pagination Strategy

The initial collection endpoints shall
use page-based pagination.

Example:

    GET /api/v1/products?page=2&page_size=20

The corresponding database offset may
be calculated as:

    offset = (page - 1) * page_size

Example response:

```json
{
  "items": [],
  "pagination": {
    "page": 2,
    "page_size": 20,
    "total_items": 12,
    "total_pages": 1,
    "has_next": false,
    "has_previous": true
  }
}
```

The example represents a page beyond
the available result range.

Pagination shall use deterministic
ordering for an unchanged dataset.

Page-based pagination is initially
preferred for implementation simplicity
and direct page navigation.

Cursor-based pagination may be
introduced for large or frequently
changing collections when justified
by performance measurements.

### 8.12 Product Response Contract

The following example represents a
proposed public product detail response.

All identifiers and commercial values
in the examples are demonstration data.

```json
{
  "id": "b671c75e-8a72-4e3e-a8a9-2d5bc38a9db1",
  "name": "Demo Laptop Pro",
  "brand": {
    "name": "Demo Brand",
    "slug": "demo-brand"
  },
  "category": {
    "name": "Laptops",
    "slug": "laptops"
  },
  "variants": [
    {
      "id": "0a459388-70d4-42cf-a82a-e2fd52e499d9",
      "name": "24 GB / 512 GB",
      "attributes": {
        "ram_gb": 24,
        "storage_gb": 512
      },
      "lowest_offer": {
        "price": "1699.90",
        "currency": "CHF",
        "is_demo": true,
        "observed_at": "2026-11-27T10:00:00Z",
        "freshness_status": "unknown"
        }
    }
  ],
  "updated_at": "2026-11-27T10:00:00Z"
}
```

Public responses shall exclude
unnecessary internal administrative
and security-related information.

When no eligible offer exists,
lowest_offer shall be null.

The detailed contract shall be
validated against the final ERD.

### 8.13 Offer Response Contract

The following example represents
a proposed retailer offer response.

```json
{
  "id": "cc64f873-8dfa-4f1c-a245-63feeb69abe3",
  "variant_id": "0a459388-70d4-42cf-a82a-e2fd52e499d9",
  "merchant": {
    "name": "Demo Retailer A"
  },
  "price": "1699.90",
  "currency": "CHF",
  "shipping_cost": null,
  "availability": "in_stock",
  "observed_at": "2026-11-27T10:00:00Z",
  "source": {
    "type": "synthetic",
    "is_demo": true
  },
  "freshness_status": "unknown"
}
```

Availability and freshness shall be
represented explicitly.

Missing shipping information shall not
be represented as free shipping.

Demonstration data shall not be
presented as verified retailer data.

### 8.14 Product Comparison Request

Product comparison shall operate on
specific product variants.

Example:

    POST /api/v1/comparisons

Request body:

```json
{
  "variant_ids": [
    "0a459388-70d4-42cf-a82a-e2fd52e499d9",
    "f4a722f9-b3fd-4834-91e3-0de4622863d8"
  ],
  "currency": "CHF"
}
```

The response shall contain comparable
attributes and eligible offer information.

Missing product attributes shall be
represented as unknown.

The initial comparison limit is proposed
as four distinct product variants
per request.

The endpoint shall not create a
persistent comparison record.

### 8.15 Semantic Search Request

Example:

    POST /api/v1/search/semantic

Request body:

```json
{
  "query": "Lightweight laptop for software development",
  "filters": {
    "category": "laptops",
    "max_price": "1800.00",
    "currency": "CHF",
    "ram_gb": 24
  },
  "limit": 10
}
```

The response shall contain relevant
product variant records and applicable
search metadata.

Structured filters shall be enforced
independently of semantic similarity
scores.

Semantic relevance shall not override
mandatory user constraints.

When the embedding service is unavailable,
the system may return keyword-based
fallback results with explicit search
mode information.

### 8.16 AI Assistant Request and Response

Example:

    POST /api/v1/assistant/query

Request body:

```json
{
  "query": "Find a laptop with at least 24 GB RAM for under CHF 1800.",
  "locale": "en-CH",
  "currency": "CHF"
}
```

Proposed response:

```json
{
  "request_id": "c7295f68-6521-40cf-96cb-55935193b277",
  "answer": "The demonstration catalog contains a matching laptop.",
  "recommendations": [
    {
      "variant_id": "0a459388-70d4-42cf-a82a-e2fd52e499d9",
      "offer_id": "cc64f873-8dfa-4f1c-a245-63feeb69abe3",
      "name": "Demo Laptop Pro",
      "price": "1699.90",
      "currency": "CHF",
      "reason": "The product has 24 GB RAM and meets the requested budget.",
      "is_demo": true
    }
  ],
  "warnings": [
    "These recommendations are based on demonstration data."
  ]
}
```

The backend shall validate recommendation
references against available product
and offer records.

The backend shall not return unsupported
product claims as verified information.

Price and availability fields should
be populated from authoritative catalog
records rather than model-generated values.

The API shall not expose hidden model
reasoning or sensitive internal prompts.

When no valid products satisfy the
request, the response shall explicitly
indicate that no suitable matches
were found.

### 8.17 Request Validation

FastAPI and Pydantic shall provide
structured request validation.

Validation shall include:

- Required fields.
- Data types.
- UUID formats.
- String length limits.
- Numeric ranges.
- Currency codes.
- Allowed enumeration values.
- Pagination limits.
- Product attribute constraints.
- Cross-field consistency.

For example:

- Minimum price shall not exceed
  maximum price.
- Page numbers shall be positive.
- Page size shall remain within
  configured limits.
- Product comparison requests shall
  contain supported variant counts.
- AI query lengths shall remain
  within configured limits.

Syntactic validation shall be
supplemented by application business
rule validation.

### 8.18 HTTP Status Codes

| Status Code | Meaning | Usage |
|---|---|---|
| 200 OK | Successful operation. | Resource retrieval and successful updates. |
| 201 Created | Resource created. | Successful product or offer creation. |
| 202 Accepted | Operation accepted for asynchronous processing. | Future import and background operations. |
| 204 No Content | Successful operation without response body. | Resource association removal. |
| 400 Bad Request | Invalid request syntax or general request error. | Malformed request handling where applicable. |
| 401 Unauthorized | Missing or invalid authentication. | Protected endpoints. |
| 403 Forbidden | Insufficient permissions. | Authorization failure. |
| 404 Not Found | Resource unavailable to the caller. | Missing or inaccessible resources. |
| 409 Conflict | Conflict with existing resource state. | Duplicate identifiers or conflicting updates. |
| 422 Unprocessable Content | Request content validation failed. | Schema or semantic validation failures. |
| 429 Too Many Requests | Request limit exceeded. | Rate limiting. |
| 500 Internal Server Error | Unexpected server failure. | Controlled internal error response. |
| 503 Service Unavailable | Required service temporarily unavailable. | Dependency or readiness failure. |
| 504 Gateway Timeout | Upstream service timeout. | Gateway or upstream integration scenarios. |

The API shall document status codes for
individual operations.

A successful request with no matching
search results shall normally return
200 OK with an empty collection.

### 8.19 Standard Error Response

The API shall use a consistent error
representation based on RFC 9457
Problem Details for HTTP APIs.

The response content type shall be:

    application/problem+json

Example:

```json
{
  "type": "about:blank",
  "title": "Unprocessable Content",
  "status": 422,
  "detail": "One or more request fields are invalid.",
  "instance": "/api/v1/products",
  "code": "VALIDATION_ERROR",
  "request_id": "c7295f68-6521-40cf-96cb-55935193b277",
  "errors": [
    {
      "field": "max_price",
      "message": "Maximum price must be greater than or equal to minimum price."
    }
  ]
}
```

The following extension fields are
proposed:

- code: Stable application error code.
- request_id: Request correlation identifier.
- errors: Optional field-specific validation details.

The HTTP response status shall be
consistent with the status field.

FastAPI validation exceptions and
application-specific exceptions shall
be mapped to the agreed error format.

The API shall not expose internal
stack traces, credentials, or sensitive
database information.

### 8.20 Application Error Codes

| Error Code | Typical HTTP Status |
|---|---|
| VALIDATION_ERROR | 422 |
| AUTHENTICATION_REQUIRED | 401 |
| INVALID_ACCESS_TOKEN | 401 |
| ACCESS_DENIED | 403 |
| RESOURCE_NOT_FOUND | 404 |
| PRODUCT_NOT_FOUND | 404 |
| DUPLICATE_IDENTIFIER | 409 |
| RESOURCE_CONFLICT | 409 |
| BUSINESS_RULE_VIOLATION | 422 |
| RATE_LIMIT_EXCEEDED | 429 |
| AI_SERVICE_UNAVAILABLE | 503 |
| DATABASE_UNAVAILABLE | 503 |
| INTERNAL_ERROR | 500 |

Error codes shall remain stable enough
for frontend application handling.

User-facing messages may be localized
without changing machine-readable
application error codes.

### 8.21 Authentication and Authorization

Protected API requests shall use
validated access tokens issued by
the designated identity provider.

Example:

    Authorization: Bearer <access_token>

The backend shall validate:

- Token signature.
- Token issuer.
- Intended audience.
- Token expiration.
- Applicable token validity claims.
- Required application permissions.

Identity tokens shall not be accepted
as API access tokens merely because
they contain identity information.

Authorization shall be evaluated on
protected application operations.

Detailed identity architecture shall
be defined in Section 9.

### 8.22 API Security Controls

API security controls shall include:

- Server-side input validation.
- Authentication and authorization.
- Resource ownership validation.
- Rate limiting.
- Request size limits.
- Controlled CORS configuration.
- Secure transport.
- Parameterized SQL queries.
- Restricted response schemas.
- Safe error handling.

Browser-based cookie authentication
through the BFF shall include
appropriate CSRF protection.

The backend shall not trust frontend
route restrictions as authorization.

Administrative fields shall not become
modifiable through unrestricted
request-to-model mapping.

### 8.23 Rate Limiting

Rate limiting shall protect application
resources from excessive usage.

Different endpoint groups may require
different rate limits.

| Endpoint Group | Rate Limiting Scope |
|---|---|
| Public catalog | Client and deployment-level controls. |
| Semantic search | Client identity and computational cost. |
| AI assistant | Authenticated user and AI usage limits. |
| Administration | Authenticated administrative identity. |

Exceeded rate limits shall return
429 Too Many Requests.

A Retry-After header should be
provided when an appropriate retry
interval is known.

Rate thresholds shall be determined
through workload, security, and
cost evaluation.

Distributed rate limiting may require
a shared state mechanism or
infrastructure-level controls.

### 8.24 API Caching

Caching shall be introduced selectively.

Public product catalog responses
may be eligible for caching.

Offer responses shall respect explicit
price freshness requirements.

User-specific responses, protected
administrative information, and AI
recommendations containing personal
information shall not be placed in
shared public caches.

Caching decisions shall consider:

- Data freshness.
- Cache invalidation.
- Authorization context.
- Response sensitivity.
- Query parameters.
- Update frequency.

### 8.25 API Idempotency

Standard read operations shall be
safe to retry where appropriate.

Write operations shall follow explicit
idempotency and consistency rules.

Future operations involving imports,
notifications, or durable workflows
may support idempotency keys.

An idempotency mechanism shall consider:

- Caller identity.
- Target operation.
- Request content.
- Duplicate request detection.
- Concurrent request handling.
- Retention duration.
- Previously recorded operation result.

The same idempotency key shall not
silently permit different request
payloads to execute as the same operation.

### 8.26 API Request Flow

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI Router
    participant Service as Search Service
    participant Repo as Search Repository
    participant DB as PostgreSQL

    User->>Web: Search for laptop
    Web->>API: GET /api/v1/products
    API->>API: Validate query parameters
    API->>Service: Execute search operation
    Service->>Repo: Request eligible products
    Repo->>DB: Execute parameterized SQL
    DB-->>Repo: Matching records
    Repo-->>Service: Search result data
    Service-->>API: Application result
    API-->>Web: 200 OK and JSON response
    Web-->>User: Display products and offers
```

### 8.27 API Validation Failure Flow

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Service as Application Service

    User->>Web: Submit search filters
    Web->>API: Request with invalid price range

    API->>API: Validate request

    alt Invalid request
        API-->>Web: 422 Problem Details
        Web-->>User: Display validation message
    else Valid request
        API->>Service: Execute application operation
        Service-->>API: Application result
        API-->>Web: Successful response
    end
```

Invalid requests shall not proceed
to unnecessary database or external
AI operations.

### 8.28 API Documentation

FastAPI shall generate OpenAPI
documentation from defined API
routes and schemas.

API documentation shall describe:

- Endpoint purposes.
- Request parameters.
- Request bodies.
- Response schemas.
- Authentication requirements.
- Authorization expectations.
- Error responses.
- Representative examples.

Swagger UI and ReDoc may be used
during development.

Production documentation exposure
shall follow an explicit access policy.

### 8.29 Frontend Contract Integration

The frontend API integration shall
use the backend OpenAPI specification
as the primary API contract.

TypeScript types may be generated
from the OpenAPI document.

The proposed workflow is:

```mermaid
flowchart LR
    Backend["FastAPI and Pydantic"]
    OpenAPI["OpenAPI Specification"]
    Types["Generated TypeScript Types"]
    Client["Next.js API Client"]

    Backend --> OpenAPI
    OpenAPI --> Types
    Types --> Client
```

The type generation tool shall be
selected during implementation.

Generated interfaces shall not replace
runtime validation at external
trust boundaries.

### 8.30 API Observability

API requests shall support
operational monitoring through:

- Request correlation identifiers.
- HTTP method and route information.
- Response status codes.
- Request latency.
- Error classifications.
- Dependency failure metrics.

Sensitive request content, access
tokens, credentials, and unnecessary
personal information shall not
be recorded in logs.

AI request monitoring shall include
latency and estimated usage costs
where appropriate.

### 8.31 API Testing Strategy

API verification shall include:

- Request validation tests.
- Response schema tests.
- HTTP status code tests.
- Authentication tests.
- Authorization tests.
- Business rule validation tests.
- Pagination and sorting tests.
- Currency and price validation tests.
- Resource ownership tests.
- Rate limiting tests.
- External dependency failure tests.
- OpenAPI contract verification.

AI-related tests shall use controlled
external service responses where
deterministic verification is required.

### 8.32 Requirements Traceability

| API Area | Related Requirements |
|---|---|
| Product catalog | FR-005, FR-006 |
| Product search | FR-007, FR-008, FR-009 |
| Semantic search | FR-010 |
| Product comparison | FR-012, FR-013, FR-015 |
| Product ranking | FR-014 |
| AI assistant | FR-016 through FR-020 |
| AI evaluation integration | FR-022 |
| User management | FR-001, FR-002, FR-003, FR-031 |
| API documentation | NFR-028 |
| API security | NFR-009 through NFR-016 |
| Request monitoring | NFR-037, NFR-038 |
| Operational endpoints | NFR-040 |

### 8.33 API Design Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| REST and JSON | Widely understood and maintainable interfaces. | May require multiple requests for complex views. |
| URL-based versioning | Explicit API compatibility boundary. | Multiple versions may require maintenance. |
| Page-based pagination | Simple implementation and navigation. | Large offsets may reduce performance. |
| Decimal string prices | Preserves monetary precision. | Requires explicit frontend formatting. |
| Standard Problem Details | Consistent machine-readable errors. | Requires centralized exception mapping. |
| Structured AI responses | Improved validation and frontend integration. | Requires controlled response processing. |
| OpenAPI contracts | Clear frontend-backend integration. | Contract changes require coordination. |

### 8.34 API Design Status

The API endpoints and example contracts
defined in this section represent
the proposed initial design.

The final contracts shall be aligned
with the approved database schema,
authentication architecture, search
implementation, and AI integration.

Significant API changes shall be
documented and reviewed before
implementation.

---

## 9. Authentication and Authorization

### 9.1 Overview

SmartShop AI shall use centralized identity
management and application-level authorization
to protect user accounts and application resources.

The proposed identity architecture shall use
Keycloak as the identity provider and OpenID
Connect for user authentication.

OAuth 2.0 access tokens shall be used to authorize
protected backend API requests.

Authentication and authorization shall remain
separate security responsibilities.

### 9.2 Security Objectives

The identity architecture shall support:

- Secure user registration and authentication.
- Centralized credential management.
- Secure application session management.
- Role-based access control.
- Resource-level authorization.
- Server-side token validation.
- Least-privilege access.
- Account lifecycle management.
- Secure logout and session termination.
- Future vendor-specific authorization.

### 9.3 Proposed Identity Technologies

| Component | Proposed Technology |
|---|---|
| Identity provider | Keycloak |
| Authorization framework | OAuth 2.0 |
| Authentication protocol | OpenID Connect |
| Authentication flow | Authorization Code Flow with PKCE |
| Access token format | Signed JWT |
| Token validation | OIDC discovery and JWKS |
| Browser session | Secure HttpOnly cookie |
| Frontend integration | Next.js server-side authentication |
| Backend integration | FastAPI security dependencies |
| Authorization model | RBAC and resource-level policies |

The selected authentication libraries and session
storage implementation shall be documented
through Architecture Decision Records.

### 9.4 Identity Architecture Diagram

```mermaid
flowchart TB
    Browser["Web Browser"]
    Web["CNT-001: Next.js / BFF"]
    API["CNT-002: FastAPI"]
    Keycloak["Keycloak Identity Provider"]
    AppDB[("Application PostgreSQL")]
    IdentityDB[("Keycloak Database")]

    Browser -->|HTTPS / Session Cookie| Web
    Browser -->|OIDC Login Redirect| Keycloak

    Web -->|Authorization Code Exchange| Keycloak
    Web -->|Bearer Access Token| API

    API -->|OIDC Discovery and JWKS| Keycloak
    API -->|Application Data| AppDB
    Keycloak -->|Identity Data| IdentityDB

    classDef application fill:#2563eb,color:#ffffff,stroke:#1d4ed8
    classDef identity fill:#7c3aed,color:#ffffff,stroke:#6d28d9
    classDef database fill:#0f766e,color:#ffffff,stroke:#115e59

    class Web,API application
    class Keycloak identity
    class AppDB,IdentityDB database
```

The identity provider database shall be logically
separated from the application database.

Separate database credentials and access
permissions shall be used.

The application shall not directly modify
Keycloak database tables.

### 9.5 Identity Provider Responsibilities

Keycloak shall be responsible for:

- User credential management.
- User registration.
- User authentication.
- Email verification where configured.
- Password reset operations.
- Token issuance.
- Identity session management.
- Role assignment management.
- Account enablement and disablement.
- Multi-factor authentication where required.

SmartShop AI shall not implement an independent
password storage or password hashing system.

### 9.6 Keycloak Realm and Client Configuration

The initial Keycloak configuration is proposed
to include the following resources.

| Resource | Proposed Identifier | Responsibility |
|---|---|---|
| Realm | smartshop-ai | Identity and security boundary. |
| Confidential OIDC client | smartshop-web | Next.js authentication integration. |
| API client / resource identifier | smartshop-api | Backend access token audience and application roles. |
| Restricted service account | smartshop-admin-service | Authorized identity administration where required. |

The smartshop-web client shall use the
Authorization Code Flow.

PKCE using the S256 challenge method shall
be enabled.

Implicit flow and resource owner password
credentials flow shall not be used.

Redirect URIs shall be explicitly configured.

Production redirect URIs shall use HTTPS.

Unrestricted wildcard redirect URIs shall
not be permitted.

Client secrets shall remain accessible
only to authorized server-side components.

A dedicated administrative service account
shall receive only the identity management
permissions required by the application.

### 9.7 User Registration

User registration shall be handled through
the configured identity provider.

The registration process shall include:

1. Redirect the user to the registration interface.
2. Collect required account information.
3. Validate registration information.
4. Enforce unique account email addresses.
5. Verify the email address according to policy.
6. Assign the default consumer role.
7. Complete authentication.
8. Provision the corresponding local application user.

Administrative and vendor roles shall not
be assigned through public self-registration.

The application shall not trust role
assignments supplied by the browser.

Related requirements:

FR-001, FR-003, BR-001, BR-003.

### 9.8 Authentication Flow

The application shall use the Authorization
Code Flow with Proof Key for Code Exchange.

The Next.js server shall initiate and
coordinate the OIDC authentication flow.

The authentication request shall include
appropriate values for:

- Client identifier.
- Redirect URI.
- Requested scopes.
- State.
- Nonce.
- PKCE code challenge.
- PKCE challenge method.

State, nonce, and PKCE verifier values shall
be generated securely and bound to the
corresponding authentication transaction.

The authorization callback shall be validated
before establishing an application session.

Authorization codes shall be exchanged
through the server-side token endpoint.

### 9.9 Authentication Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Web as Next.js BFF
    participant IdP as Keycloak
    participant Store as Session Store

    User->>Browser: Select login
    Browser->>Web: Initiate login

    Web->>Web: Generate state, nonce and PKCE verifier
    Web-->>Browser: Redirect to authorization endpoint

    Browser->>IdP: Authorization request with PKCE challenge
    User->>IdP: Authenticate

    IdP-->>Browser: Redirect with authorization code
    Browser->>Web: Authorization callback

    Web->>Web: Validate state
    Web->>IdP: Exchange code with verifier and client authentication
    IdP-->>Web: Access, ID and refresh tokens

    Web->>Web: Validate ID token and nonce
    Web->>Store: Create protected session
    Store-->>Web: Session identifier

    Web-->>Browser: Set secure session cookie
    Browser-->>User: Display authenticated application
```

The authentication library shall be responsible
for standards-compliant protocol handling.

Custom authentication protocol implementations
shall be avoided.

### 9.10 Token Types

| Token | Purpose | Intended Recipient |
|---|---|---|
| ID Token | Represents the authenticated identity. | Next.js OIDC client |
| Access Token | Authorizes protected API operations. | FastAPI resource server |
| Refresh Token | Obtains new access tokens when required. | Authorized OIDC client |

The backend shall not accept an ID token
as a substitute for an API access token.

Refresh tokens shall not be sent to
ordinary backend resource endpoints.

Access and refresh tokens shall not be
stored in browser localStorage or
sessionStorage.

Sensitive token values shall not be
included in application logs.

### 9.11 JWT Access Token Structure

A signed JWT typically contains:

- Header.
- Payload.
- Signature.

The following example illustrates selected
access token claims.

All values are illustrative.

```json
{
  "iss": "https://identity.example.com/realms/smartshop-ai",
  "sub": "external-user-identifier",
  "aud": "smartshop-api",
  "azp": "smartshop-web",
  "iat": 1795773300,
  "exp": 1795773600,
  "resource_access": {
    "smartshop-api": {
      "roles": [
        "consumer"
      ]
    }
  }
}
```

The final claim structure shall be aligned
with the selected Keycloak configuration.

JWT payloads shall not be assumed to be
encrypted or confidential.

A decoded JWT shall not be considered
trusted until validation succeeds.

### 9.12 Access Token Validation

The FastAPI backend shall validate protected
API requests using the access token provided
by the authorized client.

Validation shall include:

- Approved signing algorithm.
- Cryptographic signature.
- Expected issuer.
- Intended API audience.
- Expiration time.
- Not-before claim where present.
- Required token claims.
- Applicable application permissions.
- Local account status.

The backend shall reject tokens that do
not satisfy the configured validation rules.

Token algorithms shall be explicitly
allowlisted.

Unsigned tokens shall not be accepted.

JWT validation shall use a maintained
cryptographic and identity library.

### 9.13 JSON Web Key Set

The backend shall obtain trusted token
verification keys from the configured
identity provider.

The JWKS endpoint shall be discovered
through trusted OIDC metadata or explicitly
configured identity provider settings.

Public signing keys may be cached
to reduce unnecessary network requests.

The backend shall support signing key
rotation through controlled key refresh.

Unknown key identifiers shall not cause
unlimited identity provider requests.

Tokens shall not be accepted when their
signatures cannot be verified.

The identity provider issuer shall be
configured by the application rather
than selected from untrusted token input.

### 9.14 Session Management

The browser shall interact with the
application through a protected session.

The proposed session architecture shall
use an opaque session identifier stored
in a secure browser cookie.

The session state and associated tokens
shall be protected on the server side.

Session storage shall support application
instances without relying exclusively on
individual process memory.

The initial session storage implementation
may use PostgreSQL or another approved
shared session store.

The final selection shall be documented
through an ADR.

Session controls shall include:

- Cryptographically secure session identifiers.
- Session expiration.
- Idle timeout where appropriate.
- Session invalidation.
- Secure session renewal.
- Session identifier rotation.
- Protection against session fixation.

### 9.15 Cookie Security

Production session cookies shall use
appropriate security attributes.

| Attribute | Proposed Configuration |
|---|---|
| HttpOnly | Enabled |
| Secure | Enabled in production |
| SameSite | Lax, subject to flow verification |
| Path | Restricted according to application needs |
| Domain | Host-only where possible |
| Expiration | Defined by session lifetime policy |

SameSite cookies shall not be treated
as the only CSRF protection mechanism.

Cookie-based state-changing operations
shall use appropriate CSRF defenses.

Session cookies shall not contain
unprotected access or refresh tokens.

### 9.16 Token and Session Lifetimes

The following values represent proposed
initial security configuration targets.

| Configuration | Proposed Initial Value |
|---|---|
| Access token lifetime | 5 minutes |
| Session idle timeout | 30 minutes |
| Maximum session lifetime | 8 hours |
| Authentication callback transaction | 5 minutes |

The final lifetime configuration shall
be validated against security and
usability requirements.

Refresh token validity shall remain
bounded by the applicable identity
provider session policies.

Long-lived offline access tokens shall
not be enabled without justification.

### 9.17 Token Refresh

The Next.js server shall coordinate
access token renewal when required.

Refresh operations shall use the
protected server-side refresh token.

Concurrent refresh requests for the
same session shall be controlled.

Refresh token rotation shall be
evaluated and supported where configured.

If token refresh fails permanently,
the application session shall be
invalidated or require reauthentication.

Refresh failures shall not result in
unbounded retry loops.

### 9.18 Logout

Logout shall terminate the local
application session.

The application shall also initiate
the appropriate identity provider
logout operation.

The logout process shall include:

- Invalidate the server-side session.
- Remove the application session cookie.
- Revoke refresh credentials where supported.
- Initiate the appropriate OIDC logout flow.
- Redirect the user to an approved destination.

The architecture shall consider the
remaining validity period of previously
issued access tokens.

Logout shall not be assumed to invalidate
every issued JWT immediately.

### 9.19 Role-Based Access Control

The application shall use role-based
access control for primary authorization.

| Role | Description | Release Phase |
|---|---|---|
| Guest | Unauthenticated visitor; not an assigned identity role. | MVP |
| Consumer | Registered user with access to shopping assistance. | MVP |
| Administrator | Authorized user with application management permissions. | MVP |
| Vendor | Authorized merchant representative. | Post-MVP |

Roles shall be assigned through
controlled identity management operations.

Administrative privileges shall never
be assigned automatically during
public registration.

Application roles are proposed to be
managed as Keycloak client roles
associated with smartshop-api.

### 9.20 Permission Matrix

| Operation | Guest | Consumer | Administrator | Vendor |
|---|---|---|---|---|
| Browse published products | Yes | Yes | Yes | Yes |
| Keyword search | Yes | Yes | Yes | Yes |
| Semantic search | Yes | Yes | Yes | Yes |
| Compare published offers | Yes | Yes | Yes | Yes |
| Use AI shopping assistant | No | Yes | Requires consumer permission | Requires consumer permission |
| Access own account | No | Yes | Yes | Yes |
| Manage catalog | No | No | Yes | No |
| Manage users and roles | No | No | Yes | No |
| Manage all application offers | No | No | Yes | No |
| Manage authorized merchant offers | No | No | Yes | Own authorized merchants |
| Manage personal watchlists | No | Yes | Requires consumer permission | Requires consumer permission |

Vendor-specific operations and watchlists
are planned for post-MVP releases.

Multiple roles may be assigned to an
account when justified.

Roles shall not automatically inherit
unrelated permissions.

### 9.21 Resource-Level Authorization

RBAC alone shall not be sufficient
for all application operations.

The backend shall additionally validate
access to specific resources.

Examples include:

- Consumers may access only their own
  personal watchlists and price alerts.
- Vendors may modify only offers belonging
  to their authorized merchants.
- Administrators may perform only explicitly
  permitted role management operations.
- Disabled accounts shall not access
  protected functionality.

Resource identifiers supplied by clients
shall not be trusted as proof of ownership.

Authorization checks shall be performed
for each protected business operation.

Related business rules:

BR-002 through BR-006, BR-041, BR-049.

### 9.22 Local User Identity Mapping

The application shall maintain local
user records for application-specific
identity information.

The combination of identity issuer
and subject identifier shall uniquely
identify the external account.

Example local user fields:

- id
- identity_issuer
- identity_subject
- email
- account_status
- created_at
- updated_at

Passwords and refresh tokens shall not
be stored in ordinary application
user profile records.

The application shall not use an email
address as the primary external identity
identifier because email addresses
may change.

Local user provisioning shall be
idempotent.

### 9.23 Role Management Strategy

Keycloak shall serve as the proposed
authoritative source for application
role assignments.

FastAPI shall enforce application
authorization policies using validated
role information.

The local application database may
store account status and resource-level
membership information.

Duplicated role records shall not become
independent competing sources of truth.

The administration module shall use
authorized identity provider interfaces
for permitted role management operations.

Role changes and account disablement
shall follow a documented propagation
and session invalidation policy.

Disabled local accounts shall be rejected
during protected API operations even
when an otherwise valid JWT is presented.

### 9.24 Backend Authorization Dependencies

FastAPI security dependencies shall
provide validated authentication context
to protected endpoints.

The backend architecture may include
reusable dependencies for:

- Current authenticated user.
- Required role.
- Required permission.
- Active account status.
- Authorized merchant membership.
- Resource ownership.

Application services shall enforce
resource-specific authorization and
business rules.

Router-level authorization shall not
replace service-level checks where
the service is reusable through other
application entry points.

### 9.25 Protected API Request Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Web as Next.js BFF
    participant API as FastAPI
    participant Identity as Identity Module
    participant Service as Application Service
    participant DB as PostgreSQL

    User->>Browser: Request protected operation
    Browser->>Web: HTTPS request with session cookie

    Web->>Web: Validate session
    Web->>API: Request with access token

    API->>Identity: Validate token
    Identity->>Identity: Verify signature and claims
    Identity->>DB: Check local account status

    alt Invalid authentication
        Identity-->>API: Authentication failure
        API-->>Web: 401 Unauthorized
    else Authenticated user
        Identity-->>API: Valid user context
        API->>Service: Execute protected operation
        Service->>Service: Validate permissions and ownership

        alt Insufficient permissions
            Service-->>API: Authorization failure
            API-->>Web: 403 Forbidden
        else Authorized
            Service->>DB: Execute allowed operation
            DB-->>Service: Operation result
            Service-->>API: Application result
            API-->>Web: Successful response
        end
    end

    Web-->>Browser: Display appropriate result
```

### 9.26 Authentication Error Handling

| Scenario | Expected Behavior |
|---|---|
| Missing access token | Return 401 Unauthorized. |
| Invalid token signature | Return 401 Unauthorized. |
| Expired access token | Attempt permitted session refresh or require login. |
| Invalid token audience | Return 401 Unauthorized. |
| Insufficient permissions | Return 403 Forbidden. |
| Disabled account | Reject protected operation. |
| Identity provider unavailable | Preserve public functionality and reject authentication operations that cannot be completed securely. |
| Session expired | Require reauthentication. |
| Resource ownership violation | Return an appropriate 403 or 404 response. |

Authentication errors shall not expose
sensitive token contents or internal
security configuration.

### 9.27 Authentication Security Controls

Security controls shall include:

- HTTPS in production.
- Authorization Code Flow with PKCE.
- Explicit redirect URI allowlists.
- Secure session cookies.
- CSRF protection.
- Token signature and claim validation.
- Least-privilege client permissions.
- Controlled administrative access.
- Rate limiting.
- Password and brute-force protection
  through the identity provider.
- Secret management.
- Session invalidation.
- Signing key rotation support.

Multi-factor authentication shall be
evaluated for administrative accounts
and production security requirements.

### 9.28 Identity and Session Observability

Authentication-related monitoring
may include:

- Successful login counts.
- Failed login counts.
- Authorization denial counts.
- Session expiration events.
- Token refresh failures.
- Identity provider availability.
- Administrative identity operations.

Logs shall not contain passwords,
raw access tokens, refresh tokens,
authorization codes, or session secrets.

Security monitoring shall minimize
unnecessary personal information.

### 9.29 Authentication Testing Strategy

Identity and authorization tests
shall include:

- Valid access token acceptance.
- Invalid signature rejection.
- Expired token rejection.
- Incorrect issuer rejection.
- Incorrect audience rejection.
- Missing token rejection.
- Unauthorized role rejection.
- Disabled account rejection.
- Resource ownership enforcement.
- Session expiration.
- Session invalidation.
- CSRF protection.
- Key rotation behavior.
- Identity provider failure handling.

Deterministic unit tests shall use
controlled identity dependencies.

Integration tests shall verify the
selected Keycloak configuration and
actual authorization boundaries.

### 9.30 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| User registration | FR-001, BR-001, AC-001 |
| User authentication | FR-002, AC-002 |
| Role-based authorization | FR-003, BR-003, AC-003 |
| Account status validation | BR-005, AC-004 |
| User and role management | FR-031, AC-032 |
| Backend security | NFR-010, AC-038 |
| Resource ownership | NFR-043, BR-049, AC-043 |
| Credential protection | NFR-012, BR-051 |
| Rate limiting | NFR-013, AC-041 |
| Identity provider integration | DEP-002 |

### 9.31 Identity Architecture Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Keycloak | Centralized and standards-based identity management. | Requires identity infrastructure and maintenance. |
| OIDC | Standardized authentication integration. | Requires correct protocol configuration. |
| BFF session architecture | Protects tokens from direct browser JavaScript access. | Requires secure server-side session management. |
| Short-lived access tokens | Reduces the validity period of stolen tokens. | Increases token renewal frequency. |
| JWT validation | Allows local cryptographic token verification. | Immediate revocation requires additional controls. |
| RBAC | Simplifies primary permission management. | Resource-specific authorization remains necessary. |
| Separate identity storage | Isolates credential management. | Adds operational and integration responsibilities. |

### 9.32 References

- OAuth 2.0 Security Best Current Practice:
  https://www.rfc-editor.org/rfc/rfc9700.html
- Keycloak OpenID Connect documentation:
  https://www.keycloak.org/securing-apps/oidc-layers

The proposed identity architecture shall
be validated through implementation,
security testing, and Architecture
Decision Records.

---

## 10. Search Architecture

### 10.1 Overview

SmartShop AI shall provide product discovery
through keyword-based search, semantic search,
structured filtering, and explainable ranking.

The initial search architecture shall use
PostgreSQL full-text search and pgvector.

Search functionality shall be implemented
within the Search Module, CMP-004.

The search module shall provide reusable
retrieval capabilities for both the public
product catalog and the AI assistant.

The search architecture shall not depend
on generative AI for standard keyword search.

### 10.2 Search Architectural Objectives

The search architecture shall support:

- Relevant product retrieval.
- Exact product identifier matching.
- Keyword-based search.
- Semantic product retrieval.
- Structured product filters.
- User-defined ranking criteria.
- Deterministic result ordering.
- Product variant-level comparison.
- Efficient pagination.
- Graceful degradation.
- Reproducible relevance evaluation.
- Measurable search performance.

### 10.3 Search Modes

| Mode | Description | Release Scope |
|---|---|---|
| Browse | Retrieve eligible products without a keyword query. | MVP |
| Keyword | Retrieve products based on lexical matching. | MVP |
| Semantic | Retrieve products based on vector similarity. | MVP |
| Hybrid | Combine keyword and semantic retrieval results. | Proposed MVP enhancement |
| Exact identifier | Retrieve products using validated identifiers. | MVP |
| Autocomplete | Suggest products and search terms. | Post-MVP |

Hybrid search shall be evaluated against
the keyword and semantic search baselines
before becoming the default search mode.

### 10.4 Search Component Inventory

| ID | Component | Responsibility |
|---|---|---|
| SRC-001 | Search Service | Coordinate retrieval, filters, and ranking. |
| SRC-002 | Query Validator | Validate and normalize search requests. |
| SRC-003 | Keyword Retriever | Execute lexical and full-text search. |
| SRC-004 | Semantic Retriever | Execute vector similarity search. |
| SRC-005 | Embedding Adapter | Generate compatible query and product embeddings. |
| SRC-006 | Candidate Fusion | Combine candidates from different retrieval modes. |
| SRC-007 | Eligibility Filter | Enforce product, variant, and offer constraints. |
| SRC-008 | Ranking Service | Apply relevance and user-defined ordering. |
| SRC-009 | Search Repository | Execute controlled database queries. |
| SRC-010 | Search Evaluation | Measure retrieval quality and performance. |

These components represent logical
responsibilities within CMP-004.

Separate deployments shall not be required
for the initial implementation.

### 10.5 Search Architecture Diagram

```mermaid
flowchart TB
    Web["Web Application"]
    Assistant["AI Assistant Module"]

    subgraph Search["CMP-004: Search Module"]
        Service["SRC-001: Search Service"]
        Validator["SRC-002: Query Validator"]
        Keyword["SRC-003: Keyword Retriever"]
        Semantic["SRC-004: Semantic Retriever"]
        Embedding["SRC-005: Embedding Adapter"]
        Fusion["SRC-006: Candidate Fusion"]
        Eligibility["SRC-007: Eligibility Filter"]
        Ranking["SRC-008: Ranking Service"]
        Repository["SRC-009: Search Repository"]

        Service --> Validator
        Validator --> Keyword
        Validator --> Semantic

        Keyword --> Repository
        Semantic --> Repository
        Semantic --> Embedding

        Keyword --> Fusion
        Semantic --> Fusion

        Fusion --> Eligibility
        Eligibility --> Ranking
        Ranking --> Service
    end

    DB[("PostgreSQL: FTS + pgvector")]
    Provider["Embedding Service"]

    Web -->|Search request| Service
    Assistant -->|Authorized retrieval| Service

    Repository --> DB
    Embedding --> Provider
```

The diagram illustrates a hybrid search
execution path.

Individual keyword or semantic searches
may bypass candidate fusion.

Eligibility constraints shall also be
applied during database retrieval where
possible.

### 10.6 Search Request Model

Search requests shall distinguish:

- Search query text.
- Search mode.
- Mandatory filters.
- Optional ranking preferences.
- Currency.
- Sorting criteria.
- Pagination parameters.

The normalized search request may
contain the following information.

```json
{
  "query": "Laptop for software development",
  "mode": "hybrid",
  "filters": {
    "category": "laptops",
    "brand": "apple",
    "min_ram_gb": 24,
    "max_price": "1800.00",
    "currency": "CHF",
    "in_stock": true
  },
  "sort": "relevance",
  "page": 1,
  "page_size": 20
}
```

This example represents an internal
normalized search model.

External API parameters shall remain
consistent with the contracts defined
in Section 8.

The API parameter ram_gb may be mapped
to the internal min_ram_gb constraint.

### 10.7 Query Validation and Normalization

Search queries shall be validated before
retrieval or external embedding generation.

Validation shall include:

- Maximum query length.
- Allowed search modes.
- Supported filter names.
- Valid price ranges.
- Supported currency values.
- Supported sort fields.
- Positive pagination parameters.
- Category-specific attribute validation.

Normalization may include:

- Removing unnecessary surrounding whitespace.
- Normalizing supported identifier formats.
- Applying appropriate text search configurations.
- Mapping API filter names to internal fields.
- Normalizing documented units.

Product names, model identifiers, and
meaningful numeric values shall not
be removed through indiscriminate text
normalization.

### 10.8 Keyword Search

Keyword search shall retrieve relevant
product records through lexical matching.

PostgreSQL full-text search is proposed
as the initial implementation.

Searchable information may include:

- Product names.
- Brand names.
- Product model names.
- Category names.
- Product descriptions.
- Selected variant attributes.

The search document shall represent
published canonical product and
variant information.

Different text fields may receive
different relevance weights.

For example:

| Field | Proposed Relative Importance |
|---|---|
| Exact product identifier | Highest |
| Product and model name | High |
| Brand name | High |
| Category name | Medium |
| Selected attributes | Medium |
| Product description | Lower |

Actual relevance weights shall be
validated using representative queries.

### 10.9 PostgreSQL Full-Text Search

PostgreSQL full-text search shall use
appropriate text search representations.

The proposed implementation may use:

- tsvector for indexed search documents.
- tsquery for parsed search expressions.
- websearch_to_tsquery for user query parsing.
- ts_rank or ts_rank_cd for lexical relevance.
- GIN indexes for efficient document matching.

A derived search document may be
maintained per product variant.

The document shall include relevant
information from its canonical product,
brand, category, and variant attributes.

Search document updates shall remain
consistent with source catalog changes.

The initial English search configuration
shall be evaluated against the product
catalog vocabulary.

Exact model numbers and product identifiers
shall additionally support dedicated
matching strategies.

### 10.10 Keyword Search Query Example

The following SQL illustrates full-text
search against a proposed derived
search document.

```sql
SELECT
    variant_id,
    ts_rank(
        search_vector,
        websearch_to_tsquery('english', :query)
    ) AS relevance
FROM product_search_documents
WHERE search_vector @@
      websearch_to_tsquery('english', :query)
ORDER BY relevance DESC, variant_id ASC
LIMIT :limit;
```

The example uses application-level
query parameters.

The product_search_documents relation
represents a proposed derived search
structure.

Its final storage mechanism shall be
determined during detailed database
design.

The production query shall also enforce
applicable product and offer eligibility
constraints.

### 10.11 Exact Identifier Search

Search requests containing recognized
product identifiers may use dedicated
exact-match retrieval.

Supported identifiers may include:

- GTIN.
- EAN.
- Manufacturer model identifiers.
- Other approved product identifiers.

Identifiers shall be normalized according
to their documented format.

Matching shall consider the identifier
type and uniqueness scope.

A valid exact match may receive priority
over general lexical or semantic results.

Identifier matching shall not bypass
publication or authorization restrictions.

### 10.12 Semantic Search

Semantic search shall retrieve product
variants based on the meaning of a
user's query.

An embedding model shall convert
searchable product information and
user queries into numerical vectors.

Vector representations shall support
similarity-based retrieval.

Semantic search may identify relevant
products even when the query does
not exactly match catalog terminology.

Semantic retrieval shall not be
treated as proof that a product meets
every user requirement.

Structured attribute and offer filters
shall remain authoritative.

### 10.13 Embedding Model Integration

The embedding integration shall be
implemented through a controlled adapter.

The adapter responsibilities shall include:

- Model configuration.
- Text input preparation.
- Embedding generation.
- Response validation.
- Vector dimension validation.
- Timeout handling.
- Controlled retry behavior.
- Usage and cost monitoring.
- Dependency failure reporting.

The selected embedding model may be
provided through Google services or
another approved implementation.

The final provider, model identifier,
model version, and vector dimensions
shall be documented through an ADR.

### 10.14 Product Embedding Content

Product variant embeddings shall be
generated from normalized, searchable
product information.

Potential embedding content includes:

- Product name.
- Brand.
- Product category.
- Model information.
- Variant attributes.
- Product description.
- Documented product use cases where available.

Example embedding input:

    Product: Demo Laptop Pro
    Category: Laptop
    RAM: 24 GB
    Storage: 512 GB
    Display: 14 inches
    Description: Portable laptop for professional work.

Dynamic merchant prices and stock status
should not be embedded as primary
semantic content.

Price and availability information shall
be evaluated against current eligible
offer records.

This reduces unnecessary embedding
regeneration when merchant prices change.

### 10.15 Embedding Generation Lifecycle

Embedding generation shall follow
a controlled lifecycle.

1. Create or update the source catalog record.
2. Normalize searchable product information.
3. Calculate a source content hash.
4. Check for a compatible existing embedding.
5. Generate an embedding when required.
6. Validate the vector dimensions and values.
7. Confirm that the source content is still current.
8. Persist the derived embedding.
9. Record processing status and model metadata.

External embedding requests shall not
unnecessarily hold database transactions
open.

Failed embedding generation shall not
prevent valid keyword search operations.

### 10.16 Embedding Lifecycle Diagram

```mermaid
flowchart TD
    Start["Product variant created or updated"]
    Normalize["Normalize searchable content"]
    Hash["Calculate content hash"]
    Existing{"Compatible current embedding exists?"}
    Generate["Generate embedding"]
    Validate["Validate vector and model metadata"]
    Current{"Source content still current?"}
    Store["Store embedding and mark ready"]
    Failure["Record failure or stale status"]
    Done["Embedding available for search"]

    Start --> Normalize
    Normalize --> Hash
    Hash --> Existing

    Existing -->|Yes| Done
    Existing -->|No| Generate

    Generate -->|Success| Validate
    Generate -->|Failure| Failure

    Validate --> Current
    Current -->|Yes| Store
    Current -->|No| Failure

    Store --> Done
```

The MVP may generate embeddings through
a controlled command-line or batch
processing operation.

Durable workflow infrastructure shall
not be required solely for initial
embedding generation.

### 10.17 Embedding Storage

Product embeddings shall be stored
using PostgreSQL and pgvector.

The embedding storage design shall
include:

- Product variant reference.
- Embedding model identifier.
- Model version.
- Embedding dimensions.
- Source content hash.
- Vector representation.
- Generation timestamp.
- Processing status.

Embeddings from incompatible models
or vector spaces shall not be compared.

Stale embeddings shall be excluded
or handled according to an explicit
freshness policy.

The database shall prevent unintended
duplicate embeddings for the same
variant, model, and content version.

Related entity:

ENT-010 - product_embeddings.

### 10.18 Vector Similarity

Cosine similarity is proposed as
the initial vector similarity metric,
subject to embedding model requirements.

Cosine similarity measures the angular
relationship between two non-zero
vectors.

The similarity formula is:

$$
\text{similarity}(A,B)
=
\frac{A \cdot B}
{\|A\|\|B\|}
$$

Cosine distance may be represented as:

$$
\text{distance}(A,B)
=
1-\text{similarity}(A,B)
$$

Higher cosine similarity indicates
greater directional similarity.

Lower cosine distance indicates
closer vectors.

The metric shall be selected according
to the chosen embedding model.

A similarity score shall not be
presented as a calibrated probability
of product suitability.

### 10.19 Semantic Search Query Example

The following SQL illustrates semantic
retrieval using pgvector cosine distance.

```sql
SELECT
    variant_id,
    1 - (embedding <=> :query_embedding)
        AS similarity
FROM product_embeddings
WHERE model_identifier = :model_identifier
    AND model_version = :model_version
    AND status = 'ready'
ORDER BY embedding <=> :query_embedding
LIMIT :limit;
```

The query embedding shall be supplied
using a compatible parameterized
vector representation.

The production query shall also enforce
the applicable publication, freshness,
and structured filter requirements.

The selected distance operator and
vector index operator class shall
be compatible.

### 10.20 Vector Index Strategy

The initial implementation shall
establish an exact vector search
baseline.

Approximate nearest neighbor indexes
may be evaluated when exact search
does not satisfy performance targets.

| Strategy | Characteristics |
|---|---|
| Exact search | Exact nearest neighbor results with potentially higher query cost. |
| HNSW | Graph-based approximate retrieval with memory and index maintenance costs. |
| IVFFlat | Cluster-based approximate retrieval requiring suitable index and search configuration. |

Index selection shall consider:

- Dataset size.
- Embedding dimensions.
- Query latency.
- Recall.
- Filter selectivity.
- Index build time.
- Storage and memory usage.
- Update frequency.

Approximate vector retrieval shall
be evaluated against the exact
search baseline.

### 10.21 Hybrid Search

Hybrid search shall combine lexical
and semantic retrieval when justified
by search evaluation results.

The proposed hybrid pipeline includes:

1. Validate and normalize the request.
2. Identify structured eligibility constraints.
3. Retrieve lexical search candidates.
4. Generate the query embedding.
5. Retrieve semantic search candidates.
6. Merge candidates by product variant identifier.
7. Apply candidate fusion.
8. Validate mandatory constraints.
9. Apply user-defined ranking and sorting.
10. Return the requested result page.

Lexical and semantic retrieval may
execute concurrently where supported.

Concurrency shall remain bounded
to protect application resources.

### 10.22 Reciprocal Rank Fusion

Reciprocal Rank Fusion is proposed
as an initial candidate fusion
algorithm.

RRF combines ranked result lists
without requiring their raw scores
to share the same numerical scale.

The fusion score is defined as:

$$
RRF(d)
=
\sum_{r \in R}
\frac{1}{k+rank_r(d)}
$$

Where:

- d represents a candidate product variant.
- R represents the available ranked lists.
- rank represents the candidate position.
- k represents a configurable fusion constant.

A candidate missing from a result list
shall contribute no score for that list.

The initial proposed value of k is 60.

The fusion constant and candidate
retrieval limits shall be evaluated
against the search evaluation dataset.

RRF scores shall not be interpreted
as probabilities.

### 10.23 Structured Filtering

Search filters shall enforce
explicit user requirements.

Supported filters may include:

- Product category.
- Product brand.
- Minimum price.
- Maximum price.
- Currency.
- Product availability.
- Category-specific attributes.
- Merchant restrictions where supported.

Structured filters shall be applied
during candidate retrieval where
possible.

Final eligibility validation shall
prevent unsuitable candidates from
being returned as valid matches.

Variant attributes and offer
constraints shall be satisfied by
the same eligible product variant.

Price and availability constraints
shall be satisfied by a compatible
eligible offer.

The search module shall not combine
unrelated variant and offer values
to create a false match.

### 10.24 Hard Constraints and Soft Preferences

Search requests shall distinguish
mandatory requirements from optional
preferences.

| Requirement | Example | Behavior |
|---|---|---|
| Hard constraint | Maximum price CHF 1800 | Exclude candidates exceeding the limit. |
| Hard constraint | Minimum RAM 24 GB | Exclude candidates without verified matching attributes. |
| Hard constraint | In stock | Require eligible reported availability. |
| Soft preference | Lightweight | Improve ranking when reliable weight data exists. |
| Soft preference | Preferred brand | Improve ranking unless the brand is mandatory. |
| Soft preference | Larger display | Improve ranking where applicable. |

Unknown values shall not automatically
satisfy mandatory requirements.

When no products meet all mandatory
requirements, the system shall report
that no suitable matches were found.

The search module may offer separately
identified alternatives without
silently relaxing user constraints.

### 10.25 Offer Eligibility

Offer-based search constraints shall
consider:

- Product and variant publication status.
- Offer activity status.
- Compatible currency.
- Valid positive price.
- Applicable availability requirements.
- Source and observation information.
- Freshness policy.
- Demonstration data policy.

Demonstration offers may participate
in demonstration searches when they
are clearly identified.

Demonstration data shall not be
presented as verified retailer data.

Stale offers shall not be represented
as current verified offers.

The final offer freshness policy
shall be documented before release.

### 10.26 Ranking Strategy

The search module shall distinguish
candidate relevance from business
ranking and explicit sorting.

Ranking may consider:

- Exact product identifier matches.
- Keyword relevance.
- Semantic similarity.
- Hybrid fusion score.
- Optional attribute preferences.
- User-selected price ordering.
- Product data completeness.
- Documented offer quality indicators.

User-defined ranking shall remain a mandatory
MVP capability under FR-014.

The final ranking request contract, supported
criteria, weight normalization, missing-value
handling, and deterministic tie-breaking
rules shall be resolved under OD-017 before
ranking implementation.

Mandatory constraints shall always take
precedence over optional ranking preferences.

### 10.27 Sorting and Pagination

Explicit sorting shall override
default relevance ordering where
required by the API contract.

For example:

- relevance
- price_asc
- price_desc
- newest
- name_asc

Price-based sorting shall use eligible
offers according to the rules defined
in Section 8.

Records without eligible prices shall
use an explicit null ordering policy.

A stable product or variant identifier
shall provide deterministic tie-breaking.

Hybrid search pagination shall operate
on a documented bounded candidate set
or another reproducible result strategy.

Candidate limits shall not be
presented as an exact total number
of all matching catalog products.

The response shall distinguish exact
collection totals from approximate
or bounded retrieval counts.

### 10.28 Keyword Search Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Search as Search Service
    participant DB as PostgreSQL

    User->>Web: Search for MacBook
    Web->>API: GET /api/v1/products?q=MacBook
    API->>Search: Validated keyword request

    Search->>Search: Normalize query and filters
    Search->>DB: Execute parameterized FTS query
    DB-->>Search: Eligible matching records

    Search->>Search: Apply ranking and pagination
    Search-->>API: Search results
    API-->>Web: Structured response
    Web-->>User: Display products
```

Standard keyword retrieval shall not
require external AI inference or
query embedding generation.

### 10.29 Semantic Search Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Search as Search Service
    participant Provider as Embedding Service
    participant DB as PostgreSQL / pgvector

    User->>Web: Submit natural language query
    Web->>API: POST /api/v1/search/semantic
    API->>Search: Validated semantic request

    Search->>Provider: Generate query embedding

    alt Embedding generation succeeds
        Provider-->>Search: Query vector
        Search->>DB: Execute filtered vector retrieval
        DB-->>Search: Candidate products
        Search->>Search: Validate constraints and rank
        Search-->>API: Semantic results
    else Embedding service unavailable
        Search->>DB: Execute keyword fallback
        DB-->>Search: Keyword candidates
        Search-->>API: Fallback results and mode metadata
    end

    API-->>Web: Search response
    Web-->>User: Display results and applicable notice
```

The fallback response shall not be
presented as successful semantic
retrieval.

### 10.30 AI Assistant Integration

The AI assistant shall access product
discovery through authorized search
tools.

The search module shall remain
independent of generative AI
recommendation logic.

An AI tool request may include:

- Search query.
- Product category.
- Budget constraints.
- Required attributes.
- Availability requirements.
- Candidate limit.

The search module shall validate
tool-generated parameters in the
same manner as ordinary requests.

The AI assistant shall not bypass
search eligibility rules through
direct database queries.

Search results shall contain stable
product and offer references that
support grounded recommendations.

### 10.31 Search Response Metadata

Search responses may include metadata
describing the executed search mode.

Example:

```json
{
  "items": [],
  "search_metadata": {
    "requested_mode": "semantic",
    "executed_mode": "keyword",
    "fallback_used": true,
    "ranking_version": "v1",
    "warnings": [
      "Semantic search is temporarily unavailable."
    ]
  }
}
```

The response shall provide only
appropriate user-facing operational
information.

Internal credentials, database queries,
and sensitive provider configuration
shall not be exposed.

### 10.32 Search Failure Handling

| Failure Scenario | Expected Behavior |
|---|---|
| Invalid search parameters | Return a validation error. |
| No matching products | Return an empty result collection. |
| Embedding provider unavailable | Use keyword fallback where appropriate. |
| Embedding timeout | Terminate the external request and apply fallback policy. |
| Missing product embedding | Exclude it from incompatible vector retrieval; preserve keyword eligibility. |
| Stale embedding | Exclude or regenerate according to freshness policy. |
| PostgreSQL unavailable | Return a controlled service error. |
| Search rate limit exceeded | Return 429 Too Many Requests. |

Fallback behavior shall preserve
mandatory filters and authorization
constraints.

### 10.33 Search Performance

Search performance shall be evaluated
against the requirements defined
in the SRS.

The proposed initial performance
targets include:

- Product search p95 latency of
  500 milliseconds or less under
  the defined benchmark workload.
- Benchmark dataset containing at
  least 100,000 product records.
- Separate measurement of external
  embedding generation latency.

The benchmark shall distinguish:

- Keyword retrieval latency.
- Database vector retrieval latency.
- End-to-end semantic search latency.
- Hybrid search latency.
- Candidate fusion latency.
- Filtering and ranking latency.

Provider-dependent latency shall
not be silently excluded from
end-to-end measurements.

Any refinement of the original
performance target shall be
documented and approved.

### 10.34 Search Optimization Strategy

Initial optimization techniques
may include:

- GIN indexes for full-text search.
- B-tree indexes for common filters.
- Compatible vector indexes.
- Bounded candidate retrieval.
- Efficient join strategies.
- Reduced unnecessary database queries.
- Controlled query embedding reuse.
- Appropriate pagination.
- Database connection pooling.

Caching shall respect product data
freshness and model compatibility.

Performance optimization shall be
supported by reproducible measurements.

### 10.35 Search Evaluation

Search relevance shall be evaluated
using version-controlled test queries
and relevance judgments.

The evaluation dataset shall include:

- Exact product name queries.
- Product identifier queries.
- Broad category queries.
- Natural language queries.
- Budget-constrained queries.
- Attribute-constrained queries.
- Queries with missing information.
- Queries without suitable results.
- Ambiguous product requests.
- Queries involving multiple variants.

The dataset shall contain expected
relevant product variant identifiers
or documented relevance judgments.

### 10.36 Search Evaluation Metrics

| Metric | Purpose |
|---|---|
| Precision@K | Measure the proportion of relevant retrieved candidates. |
| Recall@K | Measure the proportion of known relevant candidates retrieved. |
| MRR | Measure the rank of the first relevant result. |
| NDCG@K | Measure ranking quality using relevance judgments. |
| Constraint violation rate | Measure returned results violating mandatory constraints. |
| ANN Recall@K | Compare approximate vector retrieval with exact nearest neighbors. |
| p50 latency | Measure median search response time. |
| p95 latency | Measure tail search response time. |
| Error rate | Measure unsuccessful search requests. |
| Fallback rate | Measure requests using degraded search modes. |

Keyword, semantic, and hybrid
retrieval shall be evaluated using
comparable datasets.

Mandatory constraint violations shall
not be accepted in verified release
test scenarios.

Relevance thresholds shall be defined
before release evaluation.

### 10.37 Search Observability

Search monitoring shall include
appropriate measurements for:

- Request volume by search mode.
- Request latency.
- Empty result rate.
- Database query duration.
- Embedding provider latency.
- Embedding generation failures.
- Semantic fallback frequency.
- Candidate counts.
- Search error rates.
- Estimated embedding costs.

Raw user query content shall not
be logged by default when it may
contain unnecessary personal
information.

### 10.38 Search Testing Strategy

Search tests shall include:

- Exact product identifier matching.
- Keyword retrieval.
- Semantic retrieval.
- Structured filter validation.
- Product publication restrictions.
- Variant-level price and attribute consistency.
- Mandatory constraint enforcement.
- Unknown attribute handling.
- Deterministic sorting.
- Pagination behavior.
- Hybrid candidate deduplication.
- Embedding model compatibility.
- Stale embedding handling.
- External embedding service failure.
- Search fallback behavior.
- Relevance evaluation.
- Performance benchmarks.

Database-specific retrieval tests
shall use PostgreSQL with the
required extensions.

### 10.39 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Keyword search | FR-007, AC-008, AC-013 |
| Structured filtering | FR-008, BR-025, BR-027 |
| Sorting and pagination | FR-009, BR-028, BR-030 |
| Semantic retrieval | FR-010, AC-009 |
| Product comparison eligibility | FR-012, FR-013, FR-015 |
| Product ranking | FR-014, BR-026 through BR-030 |
| AI tool integration | FR-017, BR-034, BR-035 |
| AI recommendation constraints | FR-018, BR-040 |
| Search performance | NFR-002, NFR-005 |
| Graceful degradation | NFR-020 |
| Derived vector storage | ENT-010 |
| Embedding integration | DEP-009 |

### 10.40 Search Architecture Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| PostgreSQL full-text search | Reduces initial infrastructure complexity. | Advanced search functionality may require additional implementation. |
| pgvector | Keeps vector and relational data together. | Search workloads share database resources. |
| Exact vector search baseline | Provides reliable nearest neighbor reference results. | May become expensive as data volume grows. |
| Approximate vector indexes | Can reduce vector retrieval latency. | May reduce recall. |
| Hybrid search | Combines lexical and semantic signals. | Adds retrieval and ranking complexity. |
| Reciprocal Rank Fusion | Combines rankings without raw score calibration. | Requires candidate and parameter evaluation. |
| Structured eligibility filters | Enforces explicit user requirements. | Complex queries may require additional optimization. |
| Derived search documents | Improves retrieval efficiency. | Requires synchronization with source catalog data. |
| Deferred search infrastructure | Reduces operational cost and complexity. | Future workload growth may require architectural changes. |

### 10.41 References

- PostgreSQL Text Search:
  https://www.postgresql.org/docs/current/textsearch.html
- pgvector:
  https://github.com/pgvector/pgvector

The search architecture shall be
validated through implementation,
relevance evaluation, performance
benchmarks, and documented
architecture decisions.

---

## 11. AI Agent Architecture

### 11.1 Overview

SmartShop AI shall provide an AI-powered shopping
assistant capable of interpreting natural language
queries, retrieving relevant product information,
comparing eligible offers, and generating grounded
shopping recommendations.

The AI assistant shall operate within the
backend modular monolith as CMP-005.

Google Gemini is proposed as the initial
language model provider.

Google Agent Development Kit (ADK) is proposed
as the agent orchestration framework.

The external language model shall not be treated
as the authoritative source of application data
or authorization decisions.

### 11.2 Architectural Objectives

The AI architecture shall support:

- Natural language shopping interactions.
- Structured user intent extraction.
- Identification of mandatory requirements.
- Identification of optional user preferences.
- Controlled function calling.
- Authorized application tool execution.
- Retrieval-augmented recommendations.
- Structured response generation.
- Product and offer reference validation.
- Mandatory constraint enforcement.
- Prompt injection resistance.
- Bounded execution and cost management.
- Graceful degradation.
- Reproducible AI evaluation.

### 11.3 Proposed AI Technology Stack

| Component | Proposed Technology |
|---|---|
| Language model | Google Gemini |
| Agent orchestration | Google ADK |
| Backend integration | Python and FastAPI |
| Input validation | Pydantic |
| Structured output validation | Pydantic and application validators |
| Product retrieval | PostgreSQL full-text search and pgvector |
| Tool execution | Authorized Python application services |
| Agent evaluation | Version-controlled evaluation datasets |
| Monitoring | Structured logs and application metrics |
| Prompt management | Version-controlled prompt templates |

The specific Gemini model, model version,
provider access method, and ADK version
shall be selected through an ADR.

Model selection shall consider quality,
latency, cost, tool support, data processing
requirements, and operational reliability.

### 11.4 AI Agent Scope

The MVP assistant shall support:

- Product discovery.
- Natural language product search.
- Product specification retrieval.
- Budget-constrained recommendations.
- Product variant comparison.
- Retailer offer comparison.
- Recommendation explanations.
- Identification of missing information.
- Controlled fallback responses.

The MVP assistant shall not support:

- Autonomous product purchases.
- Payment processing.
- Order placement.
- Unrestricted internet browsing.
- Unrestricted database queries.
- Administrative data modification.
- Arbitrary code execution.
- Unrestricted external API access.
- Autonomous long-running background tasks.

The initial agent shall operate within
a bounded request-response lifecycle.

### 11.5 AI Component Inventory

| ID | Component | Responsibility |
|---|---|---|
| AI-001 | Assistant Service | Coordinate authenticated AI requests. |
| AI-002 | Intent Extractor | Extract shopping intent and user constraints. |
| AI-003 | Prompt Manager | Manage versioned agent instructions. |
| AI-004 | Agent Orchestrator | Coordinate model and tool interactions. |
| AI-005 | Model Adapter | Communicate with the selected Gemini model. |
| AI-006 | Tool Registry | Define permitted application tools. |
| AI-007 | Tool Validator | Validate tool names and parameters. |
| AI-008 | Tool Executor | Execute authorized application operations. |
| AI-009 | Evidence Collector | Collect authoritative product and offer data. |
| AI-010 | Response Builder | Construct the structured recommendation response. |
| AI-011 | Response Validator | Validate references, claims, and constraints. |
| AI-012 | Execution Budget Manager | Enforce execution and usage limits. |
| AI-013 | Fallback Handler | Provide controlled degraded behavior. |
| AI-014 | Evaluation Component | Measure agent quality and reliability. |

These components represent logical
responsibilities rather than independently
deployed microservices.

### 11.6 AI Agent Component Diagram

```mermaid
flowchart TB
    Web["Next.js / BFF"]

    subgraph Assistant["CMP-005: AI Assistant Module"]
        Service["AI-001: Assistant Service"]
        Intent["AI-002: Intent Extractor"]
        Prompt["AI-003: Prompt Manager"]
        Agent["AI-004: ADK Orchestrator"]
        Model["AI-005: Model Adapter"]
        Registry["AI-006: Tool Registry"]
        ToolValidation["AI-007: Tool Validator"]
        Executor["AI-008: Tool Executor"]
        Evidence["AI-009: Evidence Collector"]
        Builder["AI-010: Response Builder"]
        Validator["AI-011: Response Validator"]
        Budget["AI-012: Execution Budget Manager"]
        Fallback["AI-013: Fallback Handler"]

        Service --> Intent
        Service --> Budget
        Intent --> Agent
        Prompt --> Agent
        Agent <--> Model

        Agent --> Registry
        Registry --> ToolValidation
        ToolValidation --> Executor

        Executor --> Evidence
        Evidence --> Agent

        Agent --> Builder
        Evidence --> Builder
        Builder --> Validator

        Budget -.-> Agent
        Validator -->|Validated response| Service
        Validator -->|Validation failure| Fallback
        Fallback --> Service
    end

    Gemini["Google Gemini"]
    Search["CMP-004: Search"]
    Catalog["CMP-002: Catalog"]
    Offers["CMP-003: Offers"]

    Web -->|Authenticated request| Service
    Model <-->|Inference requests and responses| Gemini

    Executor --> Search
    Executor --> Catalog
    Executor --> Offers
```

The external language model shall communicate
with application functionality exclusively
through controlled integration interfaces.

### 11.7 Agent Architecture Style

The initial implementation shall use
a single primary shopping agent.

The agent may coordinate multiple
authorized application tools.

A multi-agent architecture shall not
be introduced unless evaluation results
or functional requirements justify it.

The architecture shall separate
non-deterministic model behavior from
deterministic application validation.

The model may propose actions and
recommendations.

The application shall retain control
over authorization, business rules,
execution limits, and final response
validation.

### 11.8 Agent Execution Lifecycle

An AI shopping request shall follow
a controlled execution lifecycle.

1. Receive the authenticated API request.
2. Validate the request schema.
3. Verify user permissions and account status.
4. Check request and usage limits.
5. Interpret the user's shopping intent.
6. Extract mandatory requirements.
7. Extract optional preferences.
8. Identify ambiguous or missing information.
9. Initialize a bounded agent execution.
10. Select permitted retrieval tools.
11. Validate proposed tool arguments.
12. Execute authorized application services.
13. Collect authoritative product evidence.
14. Generate a structured recommendation.
15. Validate references and factual claims.
16. Verify mandatory constraints.
17. Return validated results or controlled fallback.
18. Record appropriate operational metrics.

No model-generated operation shall bypass
the application validation lifecycle.

### 11.9 User Intent Classification

The assistant shall distinguish between
supported shopping-related intents.

| Intent | Example |
|---|---|
| PRODUCT_SEARCH | Find a laptop for programming. |
| PRODUCT_DETAILS | What specifications does this laptop have? |
| PRODUCT_COMPARISON | Compare these two laptops. |
| PRICE_COMPARISON | Which retailer offers the lowest price? |
| PRODUCT_RECOMMENDATION | Recommend a laptop under CHF 1800. |
| CLARIFICATION | Ask for missing information. |
| UNSUPPORTED_REQUEST | Perform an unsupported or unauthorized operation. |

Intent classification shall not independently
grant permissions.

Unsupported requests shall be handled
without executing unauthorized tools.

### 11.10 Structured Intent Model

Natural language queries may be converted
into a structured internal representation.

Example:

```json
{
  "intent": "PRODUCT_RECOMMENDATION",
  "query": "Laptop for software development",
  "constraints": {
    "category": "laptops",
    "min_ram_gb": 24,
    "max_price": "1800.00",
    "currency": "CHF"
  },
  "preferences": {
    "lightweight": true,
    "preferred_brands": []
  },
  "comparison_requested": true,
  "clarification_required": false
}
```

The internal intent model shall be
validated before tool execution.

Values extracted by the language model
shall be treated as untrusted proposals.

Unsupported attributes and invalid values
shall not be passed directly to repositories.

### 11.11 Constraint and Preference Management

Mandatory user requirements shall be
distinguished from optional preferences.

Mandatory requirements may include:

- Maximum budget.
- Minimum required memory.
- Minimum storage capacity.
- Required category.
- Required compatibility.
- Required availability.

Optional preferences may include:

- Preferred brand.
- Lower product weight.
- Larger display.
- Preferred design characteristics.
- Better portability.

Mandatory constraints shall be enforced
by deterministic application logic.

Optional preferences may influence
ranking when supported by reliable data.

The assistant shall not silently relax
mandatory requirements.

Ambiguous requirements shall be clarified
when their interpretation materially
affects the recommendation.

### 11.12 Retrieval-Augmented Generation

The assistant shall use a retrieval-
augmented generation approach.

The language model shall receive relevant
application data retrieved through
authorized tools.

The retrieval process may include:

- Keyword product search.
- Semantic product search.
- Hybrid product retrieval.
- Product detail retrieval.
- Offer comparison.
- Structured attribute retrieval.

The retrieved evidence shall be used
to support factual recommendations.

The language model's general knowledge
shall not replace current catalog data
when making product-specific claims.

Prices, availability, specifications,
and retailer information shall originate
from authoritative application records.

### 11.13 Retrieval-Augmented Generation Diagram

```mermaid
flowchart LR
    Query["User Shopping Query"]
    Intent["Structured Intent"]
    Retrieval["Authorized Product Retrieval"]
    DB[("PostgreSQL + pgvector")]
    Evidence["Product and Offer Evidence"]
    Model["Gemini Generation"]
    Validation["Response Validation"]
    Result["Grounded Recommendation"]

    Query --> Intent
    Intent --> Retrieval
    Retrieval --> DB
    DB --> Evidence

    Intent --> Model
    Evidence --> Model

    Model --> Validation
    Evidence --> Validation
    Validation --> Result
```

Retrieval and generation shall remain
separate architectural responsibilities.

### 11.14 Function Calling

Function calling shall allow the language
model to propose calls to permitted
application functions.

A proposed function call shall include:

- Registered tool name.
- Structured tool arguments.
- Execution context where required.

The application shall validate each
proposed call before execution.

The language model shall not receive
direct access to arbitrary Python
functions or internal application objects.

Function calling shall not be treated
as an authorization mechanism.

### 11.15 Tool Registry

The MVP tool registry shall initially
contain read-only application tools.

| ID | Tool | Responsibility |
|---|---|---|
| TOOL-001 | search_products | Retrieve products using validated keyword queries and filters. |
| TOOL-002 | semantic_search | Retrieve semantically relevant product variants. |
| TOOL-003 | get_product_details | Retrieve published product information. |
| TOOL-004 | get_variant_details | Retrieve specifications of a product variant. |
| TOOL-005 | get_product_offers | Retrieve eligible offers for a product variant. |
| TOOL-006 | compare_products | Compare selected product variants and attributes. |

The registry shall define:

- Tool name.
- Tool description.
- Input schema.
- Output schema.
- Required permissions.
- Execution timeout.
- Result size restrictions.
- Applicable business rules.

Unknown or unregistered tools shall
be rejected.

Tool permissions shall be maintained
by the application.

### 11.16 Tool Authorization

Each tool execution shall be associated
with a trusted application user context.

The execution context shall be established
by the authenticated backend request.

The language model shall not determine
or modify the user's identity, roles,
or authorization scope.

Tool execution shall verify:

- User account status.
- Required application permissions.
- Tool availability.
- Resource-level authorization.
- Applicable rate and execution limits.

Tool parameters supplied by the model
shall not override the trusted
authorization context.

All initial shopping tools shall use
read-only business service operations.

### 11.17 Example Search Tool Contract

The following example represents a
proposed tool request.

```json
{
  "name": "search_products",
  "arguments": {
    "query": "laptop",
    "category": "laptops",
    "min_ram_gb": 24,
    "max_price": "1800.00",
    "currency": "CHF",
    "limit": 10
  }
}
```

The application shall validate:

- Registered tool name.
- Supported query parameters.
- Valid monetary values.
- Supported currency.
- Valid product attributes.
- Maximum result count.
- Applicable execution permissions.

The tool shall delegate retrieval
to CMP-004 rather than duplicate
search implementation.

### 11.18 Tool Execution Response

Tool results shall use structured,
bounded response objects.

Example:

```json
{
  "status": "success",
  "items": [
    {
      "variant_id": "0a459388-70d4-42cf-a82a-e2fd52e499d9",
      "name": "Demo Laptop Pro",
      "attributes": {
        "ram_gb": 24,
        "storage_gb": 512
      },
      "offer": {
        "offer_id": "cc64f873-8dfa-4f1c-a245-63feeb69abe3",
        "price": "1699.90",
        "currency": "CHF",
        "is_demo": true
      }
    }
  ],
  "warnings": []
}
```

Tool results shall exclude:

- Database credentials.
- Access tokens.
- Internal service credentials.
- Sensitive user information.
- Internal stack traces.
- Unnecessary administrative fields.

External and catalog-derived text
shall be treated as untrusted content.

### 11.19 Tool Execution Lifecycle

```mermaid
flowchart TD
    Request["Model proposes tool call"]
    Registered{"Tool registered?"}
    Permission{"Authorized for actor?"}
    Arguments{"Arguments valid?"}
    Budget{"Execution budget available?"}
    Execute["Execute application service"]
    Output["Validate tool output"]
    Result["Return bounded tool result"]
    Reject["Reject tool call safely"]

    Request --> Registered
    Registered -->|No| Reject
    Registered -->|Yes| Permission
    Permission -->|No| Reject
    Permission -->|Yes| Arguments
    Arguments -->|No| Reject
    Arguments -->|Yes| Budget
    Budget -->|No| Reject
    Budget -->|Yes| Execute
    Execute --> Output
    Output --> Result
```

Tool execution failures shall not
expose sensitive implementation
details to the model or user.

### 11.20 Prompt Management

Agent instructions shall be maintained
as version-controlled project artifacts.

The prompt architecture may include:

- System-level agent instructions.
- Shopping assistant role definition.
- Supported operation descriptions.
- Tool usage instructions.
- Grounding requirements.
- Constraint handling requirements.
- Response formatting instructions.
- Failure handling instructions.

Prompt templates shall remain separate
from application secrets.

Prompt versions shall be associated
with evaluation results.

Significant prompt changes shall be
reviewed and evaluated.

Prompts shall not be considered a
substitute for technical security
controls.

### 11.21 Agent Instruction Principles

The assistant shall be instructed to:

- Retrieve product evidence before
  making product-specific recommendations.
- Use only registered application tools.
- Respect mandatory user constraints.
- Avoid unsupported specifications.
- Avoid fabricated prices.
- Avoid fabricated availability.
- Distinguish demo and verified data.
- Identify missing information.
- Explain recommendation reasons.
- Ask for clarification when necessary.
- Report the absence of suitable products.
- Avoid unsupported purchasing actions.

These instructions shall be reinforced
through deterministic application controls.

### 11.22 Structured Output

The assistant shall generate responses
that can be mapped to validated
application response schemas.

Structured output may contain:

- Request identifier.
- User-facing answer.
- Product variant references.
- Offer references.
- Recommendation reasons.
- Applicable warnings.

The final API response shall remain
consistent with Section 8.16.

Provider-native structured output
features may be used when compatible
with the selected model and ADK version.

The implementation shall not assume
that every model supports the same
combination of tools and structured
output capabilities.

When required, retrieval and final
response formatting may be performed
as separate controlled stages.

Application-level schema validation
shall remain mandatory.

### 11.23 Response Validation

The response validator shall verify:

- Valid response structure.
- Valid product variant references.
- Valid offer references.
- Correct product-to-offer relationships.
- Compatible currencies.
- Mandatory budget requirements.
- Mandatory product attributes.
- Publication and availability rules.
- Source and freshness representation.
- Demonstration data identification.
- Grounding of factual product claims.

Unknown or invalid references shall
not be presented to the user as
verified recommendations.

Structured commercial values shall be
populated from authoritative records.

The response builder shall not rely
on model-generated prices as the
authoritative monetary values.

### 11.24 Recommendation Evidence

Each product recommendation shall
retain references to supporting
application records.

Supporting evidence may include:

- Product identifier.
- Product variant identifier.
- Merchant offer identifier.
- Product attribute values.
- Observed price.
- Currency.
- Observation timestamp.
- Data source classification.

The frontend shall be able to
retrieve referenced product details.

Recommendation explanations shall
distinguish between verified facts
and qualitative interpretations.

The application shall not claim
that every possible natural language
statement can be verified automatically.

Unsupported or unverifiable factual
claims shall be removed, qualified,
or replaced by controlled explanations.

### 11.25 Hallucination Mitigation

The AI architecture shall reduce
unsupported model-generated claims
through multiple controls.

These controls shall include:

- Retrieval of authoritative data.
- Restricted application tools.
- Structured response contracts.
- Product identifier validation.
- Offer identifier validation.
- Deterministic constraint checks.
- Server-generated factual fields.
- Controlled recommendation explanations.
- Reproducible evaluation datasets.

A generated statement shall not
be considered correct merely because
it conforms to a JSON schema.

Model-generated content shall not
be considered an independent source
of commercial facts.

### 11.26 Prompt Injection Protection

User queries and retrieved content
shall be treated as untrusted input.

Potential attack sources include:

- Direct user instructions.
- Product descriptions.
- Merchant-provided text.
- External data feeds.
- Tool response content.

The architecture shall distinguish
agent instructions from retrieved
application data.

Retrieved content shall not be
permitted to redefine agent
instructions or grant permissions.

Security controls shall include:

- Explicit tool allowlists.
- Server-side authorization.
- Tool argument validation.
- Output schema validation.
- Restricted tool execution.
- Controlled external destinations.
- Least-privilege service credentials.
- Bounded agent execution.
- Security evaluation scenarios.

The model shall not receive unrestricted
database access, shell access, or
administrative application credentials.

Prompt injection defenses shall be
evaluated as layered risk mitigation
rather than guaranteed prevention.

### 11.27 Conversation and Agent State

The MVP assistant shall initially
support independent authenticated
shopping requests.

Temporary execution state may include:

- Normalized user intent.
- Validated constraints.
- Executed tool calls.
- Retrieved evidence.
- Remaining execution budget.
- Response validation status.

Temporary execution state shall be
isolated between user requests.

Persistent conversation history and
long-term agent memory are not required
for the initial MVP.

Agent session state shall not be
confused with authentication sessions.

Future conversation persistence shall
require explicit privacy, retention,
and access control policies.

### 11.28 Agent Execution Limits

Each AI request shall operate within
a bounded execution budget.

The following values represent
proposed initial configuration targets.

| Limit | Proposed Value |
|---|---|
| Maximum user query length | 2000 characters |
| Maximum model calls | 5 |
| Maximum tool calls | 5 |
| Maximum results per search tool | 10 |
| Maximum product recommendations | 5 |
| Individual tool timeout | 5 seconds |
| Model request timeout | 15 seconds |
| Overall request deadline | 30 seconds |

These values shall be configurable.

Individual operation timeouts shall
respect the remaining overall deadline.

The request shall terminate when
its execution budget is exhausted.

Retries and repeated model calls
shall count toward execution limits.

Final limits shall be validated
through latency, usability, and
cost measurements.

### 11.29 AI Cost Management

The application shall monitor
external AI usage.

Cost management may include:

- Input token measurement.
- Output token measurement.
- Model call counts.
- Embedding request counts.
- Per-user rate limits.
- Maximum request budgets.
- Controlled retry behavior.
- Configurable usage thresholds.
- Provider-level quota configuration.

Estimated AI request costs shall
be recorded where reliable usage
and pricing information is available.

Hard cost limits and provider
spending policies shall be evaluated
before public deployment.

Standard keyword search shall not
require language model inference.

### 11.30 Error Handling and Fallback

| Failure Scenario | Expected Behavior |
|---|---|
| Invalid user request | Return a validation error. |
| Missing authentication | Reject the protected operation. |
| Unsupported intent | Return a controlled unsupported-request response. |
| Missing required information | Request clarification. |
| Unauthorized tool | Reject the tool call. |
| Invalid tool arguments | Reject or apply a bounded correction attempt. |
| Gemini unavailable | Provide a controlled failure and standard search alternative. |
| Embedding service unavailable | Use keyword fallback where appropriate. |
| No eligible products | Report that no suitable products were found. |
| Invalid model output | Reject or attempt bounded response correction. |
| Unsupported product claim | Remove or qualify the claim. |
| Execution budget exceeded | Stop agent execution safely. |

The assistant shall not fabricate
recommendations when required
dependencies fail.

Fallback results shall be explicitly
identified.

### 11.31 AI Privacy and Security

AI provider requests shall contain
only information necessary to perform
the shopping operation.

The application shall not send:

- User passwords.
- Authentication tokens.
- Session identifiers.
- Database credentials.
- Unnecessary personal profile data.
- Unrelated application records.

External AI requests shall be subject
to the applicable provider data
processing and retention policies.

Provider terms and data handling
requirements shall be reviewed
before production use.

Raw prompts and tool responses
shall not be logged by default.

### 11.32 Proposed AI Module Structure

The following structure represents
the proposed assistant module.

    apps/api/app/modules/assistant/
    ├── __init__.py
    ├── router.py
    ├── schemas.py
    ├── service.py
    ├── agent.py
    ├── intent.py
    ├── orchestrator.py
    ├── budget.py
    ├── exceptions.py
    ├── adapters/
    │   ├── model_provider.py
    │   └── gemini.py
    ├── tools/
    │   ├── registry.py
    │   ├── search_tools.py
    │   ├── catalog_tools.py
    │   └── comparison_tools.py
    ├── prompts/
    │   └── shopping_assistant.md
    └── validation/
        ├── tool_validator.py
        ├── response_validator.py
        └── evidence_validator.py

Evaluation resources may be maintained
separately under:

    apps/api/evaluations/
    ├── datasets/
    ├── evaluators/
    ├── reports/
    └── run_evaluation.py

The directory structure shall be
introduced incrementally.

The implementation shall avoid
unnecessary abstraction and duplication.

### 11.33 AI Evaluation Strategy

AI quality shall be evaluated
using version-controlled scenarios
and documented evaluation criteria.

Evaluation scenarios shall include:

- Valid product discovery requests.
- Exact budget constraints.
- Multiple product requirements.
- Ambiguous shopping requests.
- Requests with missing information.
- No matching products.
- Unsupported product claims.
- Invalid product references.
- Stale offer information.
- Unauthorized tool requests.
- Prompt injection attempts.
- External provider failures.
- Execution budget exhaustion.

Deterministic checks shall be
preferred for verifiable business
rules and factual fields.

Human review or calibrated model-based
evaluation may supplement subjective
recommendation quality assessment.

### 11.34 AI Evaluation Metrics

| Metric | Purpose |
|---|---|
| Intent accuracy | Measure correct interpretation of supported user intents. |
| Constraint extraction accuracy | Measure correct extraction of mandatory requirements. |
| Constraint satisfaction rate | Measure compliance with mandatory user constraints. |
| Grounding accuracy | Measure support of factual claims by available evidence. |
| Reference validity rate | Measure valid product and offer references. |
| Tool selection accuracy | Measure appropriate tool selection. |
| Tool argument validity | Measure valid structured tool requests. |
| Unsupported claim rate | Measure factual claims without supporting evidence. |
| Prompt injection resistance | Measure security behavior in defined attack scenarios. |
| Task completion rate | Measure successful completion of supported shopping requests. |
| Response latency | Measure end-to-end AI response time. |
| Estimated request cost | Measure external model usage cost. |

Initial release evaluation thresholds
shall be defined before the final
MVP evaluation.

Mandatory constraint violations and
unauthorized tool execution shall
not be accepted in verified release
test scenarios.

Passing a finite evaluation dataset
shall not be interpreted as proof
of complete AI safety.

### 11.35 Evaluation Dataset Format

The following example represents
a proposed evaluation case.

```json
{
  "id": "EVAL-001",
  "category": "budget_constraint",
  "query": "Find a laptop with at least 24 GB RAM for a maximum of CHF 1800.",
  "expected_intent": "PRODUCT_RECOMMENDATION",
  "expected_constraints": {
    "category": "laptops",
    "min_ram_gb": 24,
    "max_price": "1800.00",
    "currency": "CHF"
  },
  "expected_behavior": {
    "allow_over_budget": false,
    "allow_unknown_ram": false,
    "require_valid_product_reference": true,
    "allow_fabricated_price": false
  }
}
```

Evaluation cases shall use controlled
catalog datasets and expected outcomes.

The same evaluation cases may be
executed against multiple model
or prompt versions.

### 11.36 AI Evaluation Reproducibility

Evaluation reports shall record:

- Evaluation dataset version.
- Application commit identifier.
- Model provider.
- Model identifier and version.
- Prompt version.
- Tool configuration version.
- Execution configuration.
- Relevant catalog dataset version.
- Evaluation timestamp.
- Observed metric values.
- Identified failures.

Model nondeterminism shall be
considered during evaluation.

Repeated evaluation runs may be
required for meaningful comparisons.

### 11.37 AI Observability

AI-related monitoring shall include:

- Total assistant request count.
- Successful request count.
- Model call count.
- Tool call count.
- Tool execution failures.
- Response validation failures.
- Unsupported claim detections.
- Constraint violation detections.
- Provider timeouts.
- Fallback frequency.
- Token usage.
- Estimated request cost.
- End-to-end request latency.

Observability data shall not expose
credentials or unnecessary personal
information.

### 11.38 AI Testing Strategy

AI-related automated tests shall include:

- Intent model validation.
- Tool registration tests.
- Tool argument validation.
- Tool authorization tests.
- Execution budget enforcement.
- Structured response validation.
- Product reference validation.
- Offer reference validation.
- Budget and attribute validation.
- Provider failure handling.
- Prompt injection test scenarios.
- Evaluation report generation.

Routine tests shall use controlled
model responses where appropriate.

Live model evaluation shall be
executed separately using approved
usage limits and credentials.

### 11.39 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Natural language queries | FR-016 |
| Authorized tools | FR-017, BR-034, BR-035 |
| Grounded recommendations | FR-018 |
| Recommendation explanations | FR-019 |
| Missing information handling | FR-020 |
| AI evaluation | FR-022, AC-023 |
| AI constraint enforcement | BR-031 through BR-040 |
| AI security | NFR-015, NFR-047 through NFR-051 |
| Dependency failure handling | NFR-020 |
| AI provider integration | DEP-001 |
| Semantic retrieval integration | FR-010, DEP-009 |

### 11.40 AI Architecture Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Single primary agent | Lower implementation complexity. | Limited independent agent specialization. |
| Google ADK | Structured agent and tool orchestration. | Framework dependency and version compatibility requirements. |
| Gemini integration | Natural language and tool selection capabilities. | External provider latency, cost, and availability dependencies. |
| Retrieval-augmented generation | Improved factual grounding. | Additional retrieval and validation latency. |
| Read-only tools | Reduced unintended side effects. | Limited agent action capabilities. |
| Structured output | Predictable application integration. | Requires schema and semantic validation. |
| Deterministic validation | Stronger business rule enforcement. | Additional implementation and testing effort. |
| Bounded execution | Improved cost and reliability control. | Complex requests may require clarification or termination. |
| No persistent agent memory | Reduced initial privacy and infrastructure complexity. | Limited multi-turn personalization. |

### 11.41 References

- Google Agent Development Kit:
  https://adk.dev/

- Google ADK Custom Tools:
  https://adk.dev/tools-custom/

- Gemini API Function Calling:
  https://ai.google.dev/gemini-api/docs/function-calling

- Gemini API Structured Output:
  https://ai.google.dev/gemini-api/docs/structured-output

The AI architecture remains subject
to model evaluation, implementation
verification, security testing, and
Architecture Decision Records.

---

## 12. Data Flow and Sequence Diagrams

### 12.1 Overview

This section describes the dynamic
behavior of SmartShop AI through
representative application workflows,
data flows, and sequence diagrams.

The diagrams shall illustrate
interactions between users,
application containers, backend
components, and external dependencies.

The workflows complement the static
architecture diagrams defined in
previous sections.

The workflows shall remain consistent
with the requirements, database
architecture, API contracts,
authorization rules, and AI design.

### 12.2 Workflow Design Objectives

Application workflows shall demonstrate:

- Clear component responsibilities.
- Controlled data movement.
- Authentication boundaries.
- Authorization boundaries.
- Input validation.
- Business rule enforcement.
- Transaction boundaries.
- External service interactions.
- Error handling.
- Graceful degradation.
- Response validation.
- Operational observability.

### 12.3 Workflow Inventory

| ID | Workflow | Release Phase |
|---|---|---|
| WF-001 | User registration | MVP |
| WF-002 | User authentication | MVP |
| WF-003 | Keyword product search | MVP |
| WF-004 | Semantic product search | MVP |
| WF-005 | Hybrid product retrieval | Proposed MVP enhancement |
| WF-006 | Product detail retrieval | MVP |
| WF-007 | Retailer offer comparison | MVP |
| WF-008 | Product specification comparison | MVP |
| WF-009 | AI shopping recommendation | MVP |
| WF-010 | AI response validation | MVP |
| WF-011 | Administrative product creation | MVP |
| WF-012 | Administrative product update | MVP |
| WF-013 | Product archival | MVP |
| WF-014 | Product embedding generation | MVP |
| WF-015 | Unauthorized operation handling | MVP |
| WF-016 | External AI provider failure | MVP |
| WF-017 | Application health and readiness | Foundation |
| WF-018 | Historical price tracking | Post-MVP |
| WF-019 | Price alert notification | Post-MVP |
| WF-020 | Product data import | Post-MVP |

Post-MVP workflows shall not be treated
as initial implementation requirements.

### 12.4 System Data Flow Overview

```mermaid
flowchart TB
    Guest["Guest"]
    Consumer["Consumer"]
    Admin["Administrator"]

    Web["Next.js / BFF"]
    API["FastAPI API Layer"]

    Identity["Identity Module"]
    Catalog["Catalog Module"]
    Offers["Offers Module"]
    Search["Search Module"]
    Assistant["AI Assistant Module"]
    Administration["Administration Module"]

    DB[("Application PostgreSQL")]
    IdP["Keycloak"]
    AIProvider["Gemini"]
    Embedding["Embedding Service"]

    Guest --> Web
    Consumer --> Web
    Admin --> Web

    Web --> API
    Web <--> IdP

    API --> Identity
    API --> Catalog
    API --> Offers
    API --> Search
    API --> Assistant
    API --> Administration

    Identity <--> IdP
    Identity <--> DB

    Catalog <--> DB
    Offers <--> DB
    Search <--> DB

    Search <--> Embedding

    Assistant <--> AIProvider
    Assistant --> Search
    Assistant --> Catalog
    Assistant --> Offers

    Administration --> Catalog
    Administration --> Offers
    Administration --> Identity
```

The arrows represent logical data
movement and component interactions.

They do not imply that every
interaction requires a separate
network request.

### 12.5 Data Flow Classification

| Data Category | Primary Source | Authorized Destination |
|---|---|---|
| Authentication credentials | User | Identity provider |
| Access tokens | Identity provider | Authorized server-side components |
| Application session identifiers | Next.js session integration | Browser secure cookie |
| Product information | Catalog module | Application database and authorized consumers |
| Offer information | Offers module | Application database and comparison operations |
| Product embeddings | Embedding service | Search module and application database |
| Shopping query | User | Authorized assistant and search services |
| Recommendation evidence | Application services | Controlled AI model context |
| AI-generated output | Model provider | Response validation component |
| Validated recommendation | Assistant service | Authorized frontend |
| Operational metrics | Application components | Monitoring infrastructure |

Sensitive data shall only be
transferred when required.

External AI providers shall not
receive authentication credentials
or unrelated application records.

### 12.6 WF-001 — User Registration

User registration shall be performed
through the designated identity
provider.

Local application user provisioning
shall occur after successful
identity verification.

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant IdP as Keycloak
    participant API as FastAPI
    participant Identity as Identity Module
    participant DB as PostgreSQL

    User->>Web: Select registration
    Web-->>User: Redirect to registration

    User->>IdP: Submit registration information
    IdP->>IdP: Validate account information

    alt Registration invalid
        IdP-->>User: Display validation error
    else Registration valid
        IdP->>IdP: Create consumer identity
        IdP->>IdP: Apply verification policy

        User->>IdP: Complete authentication
        IdP-->>Web: Complete OIDC callback
        Web->>Web: Establish protected session

        Web->>API: GET /api/v1/users/me
        API->>Identity: Validate identity and provision user
        Identity->>DB: Idempotent local user provisioning
        DB-->>Identity: Local user record
        Identity-->>API: Application user context
        API-->>Web: User profile
        Web-->>User: Display authenticated application
    end
```

Public registration shall not grant
administrative or vendor privileges.

Repeated local provisioning requests
shall not create duplicate users.

### 12.7 WF-002 — User Authentication

The authentication sequence shall
follow the Authorization Code Flow
with PKCE defined in Section 9.

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js BFF
    participant IdP as Keycloak
    participant Session as Session Store
    participant API as FastAPI

    User->>Web: Initiate login
    Web-->>User: Redirect to Keycloak

    User->>IdP: Authenticate
    IdP-->>User: Redirect with authorization code
    User->>Web: Submit authorization callback

    Web->>Web: Validate state and callback
    Web->>IdP: Exchange code with PKCE verifier
    IdP-->>Web: Tokens

    Web->>Web: Validate identity token
    Web->>Session: Create protected session

    Web-->>User: Set secure session cookie

    User->>Web: Request protected page
    Web->>Session: Validate session
    Web->>API: Request with access token
    API->>API: Validate token and permissions
    API-->>Web: Authorized response
    Web-->>User: Render protected page
```

The detailed callback and token
validation controls shall remain
consistent with Section 9.

### 12.8 WF-003 — Keyword Product Search

Keyword search shall operate
without generative AI inference.

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Search as Search Service
    participant Repo as Search Repository
    participant DB as PostgreSQL

    User->>Web: Search for MacBook
    Web->>API: GET /api/v1/products?q=MacBook

    API->>API: Validate query parameters

    alt Invalid search request
        API-->>Web: 422 Problem Details
        Web-->>User: Display validation message
    else Valid search request
        API->>Search: Execute keyword search
        Search->>Search: Normalize query and filters

        Search->>Repo: Retrieve eligible results
        Repo->>DB: Execute parameterized FTS query
        DB-->>Repo: Matching product records
        Repo-->>Search: Candidate data

        Search->>Search: Apply ranking and pagination
        Search-->>API: Structured result collection
        API-->>Web: 200 OK
        Web-->>User: Display search results
    end
```

Unpublished and archived records
shall be excluded from public
search results.

An empty result collection shall
not be treated as an application
failure.

### 12.9 WF-004 — Semantic Product Search

Semantic search shall use a
compatible query embedding and
stored product embeddings.

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Search as Search Service
    participant Embedding as Embedding Adapter
    participant Provider as Embedding Service
    participant DB as PostgreSQL / pgvector

    User->>Web: Submit natural language query
    Web->>API: POST /api/v1/search/semantic

    API->>API: Validate request
    API->>Search: Execute semantic retrieval

    Search->>Embedding: Generate query vector
    Embedding->>Provider: Request embedding

    alt Embedding succeeds
        Provider-->>Embedding: Vector response
        Embedding->>Embedding: Validate dimensions and values
        Embedding-->>Search: Compatible vector

        Search->>DB: Execute filtered similarity query
        DB-->>Search: Candidate variants

        Search->>Search: Validate eligibility and rank
        Search-->>API: Semantic results
    else Provider unavailable
        Provider-->>Embedding: Controlled failure
        Embedding-->>Search: Embedding error
        Search->>DB: Execute keyword fallback
        DB-->>Search: Keyword results
        Search-->>API: Results with fallback metadata
    end

    API-->>Web: Structured search response
    Web-->>User: Display results and applicable notices
```

Fallback behavior shall preserve
mandatory filters and publication
restrictions.

### 12.10 WF-005 — Hybrid Product Retrieval

Hybrid retrieval may combine
lexical and semantic candidates.

```mermaid
sequenceDiagram
    participant Caller as Authorized Caller
    participant Search as Search Service
    participant Keyword as Keyword Retriever
    participant Semantic as Semantic Retriever
    participant Provider as Embedding Service
    participant DB as PostgreSQL
    participant Fusion as Candidate Fusion

    Caller->>Search: Execute hybrid search
    Search->>Search: Validate mandatory filters

    par Lexical retrieval
        Search->>Keyword: Retrieve keyword candidates
        Keyword->>DB: Execute filtered FTS query
        DB-->>Keyword: Ranked lexical candidates
        Keyword-->>Search: Lexical results
    and Semantic retrieval
        Search->>Semantic: Retrieve semantic candidates
        Semantic->>Provider: Generate query vector
        Provider-->>Semantic: Vector or failure
        Semantic->>DB: Retrieve vector candidates if available
        DB-->>Semantic: Ranked semantic candidates
        Semantic-->>Search: Semantic results or failure
    end

    Search->>Fusion: Merge available ranked lists
    Fusion->>Fusion: Deduplicate and calculate RRF
    Fusion-->>Search: Ranked candidates

    Search->>Search: Validate eligibility
    Search->>Search: Apply sorting and result limits

    Search-->>Caller: Results and search metadata
```

The workflow shall operate with
bounded candidate counts and
controlled concurrency.

If semantic retrieval fails,
keyword results may remain
available without fusion.

The public hybrid search contract
shall be finalized before
implementation.

### 12.11 WF-006 — Product Detail Retrieval

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Catalog as Catalog Service
    participant Offers as Offers Service
    participant DB as PostgreSQL

    User->>Web: Open product details
    Web->>API: GET /api/v1/products/{product_id}

    API->>Catalog: Retrieve public product
    Catalog->>DB: Retrieve product and variants
    DB-->>Catalog: Product data

    alt Product unavailable
        Catalog-->>API: Product not found
        API-->>Web: 404 Not Found
        Web-->>User: Display unavailable product
    else Published product
        Catalog-->>API: Valid product data
        API->>Offers: Retrieve eligible offer summaries
        Offers->>DB: Query compatible offers
        DB-->>Offers: Offer information
        Offers-->>API: Offer summaries

        API-->>Web: 200 OK and product details
        Web-->>User: Render product information
    end
```

The public product response shall
not expose archived or unauthorized
catalog records.

### 12.12 WF-007 — Retailer Offer Comparison

Offers shall be compared for the
same identifiable product variant.

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Offers as Offers Service
    participant Catalog as Catalog Service
    participant DB as PostgreSQL

    User->>Web: Compare retailer offers
    Web->>API: GET /api/v1/variants/{variant_id}/offers

    API->>Offers: Retrieve comparable offers
    Offers->>Catalog: Validate published variant
    Catalog->>DB: Retrieve variant
    DB-->>Catalog: Variant record
    Catalog-->>Offers: Publication status

    Offers->>DB: Retrieve eligible merchant offers
    DB-->>Offers: Offer records

    Offers->>Offers: Validate currency and status
    Offers->>Offers: Apply freshness policy
    Offers->>Offers: Sort comparable prices

    Offers-->>API: Validated offer collection
    API-->>Web: Structured comparison response
    Web-->>User: Display retailer comparison
```

The comparison shall preserve
unknown shipping information.

Incompatible currencies shall not
be compared directly.

Demonstration and stale offer
information shall be clearly identified.

### 12.13 WF-008 — Product Specification Comparison

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Comparison as Comparison Service
    participant Catalog as Catalog Service
    participant Offers as Offers Service

    User->>Web: Select product variants
    Web->>API: POST /api/v1/comparisons

    API->>API: Validate variant identifiers and count
    API->>Comparison: Execute comparison

    Comparison->>Catalog: Retrieve published variants
    Catalog-->>Comparison: Product specifications

    Comparison->>Offers: Retrieve eligible offer summaries
    Offers-->>Comparison: Comparable prices

    Comparison->>Comparison: Normalize comparable attributes
    Comparison->>Comparison: Preserve unknown values
    Comparison->>Comparison: Apply supported ranking rules

    Comparison-->>API: Structured comparison
    API-->>Web: 200 OK
    Web-->>User: Render comparison table
```

The comparison operation shall not
create a persistent comparison record
during the MVP.

Comparison functionality may be
implemented as a coordinating
application service within the
Catalog and Offers architecture.

### 12.14 WF-009 — AI Shopping Recommendation

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js BFF
    participant API as FastAPI
    participant Service as Assistant Service
    participant Agent as ADK Agent
    participant Gemini
    participant Tools as Authorized Tool Executor
    participant Search as Search Service
    participant DB as PostgreSQL
    participant Validator as Response Validator

    User->>Web: Submit shopping request
    Web->>API: POST /api/v1/assistant/query

    API->>API: Validate access token and permissions
    API->>API: Validate request schema

    API->>Service: Execute authorized AI request
    Service->>Service: Initialize execution budget
    Service->>Agent: Start agent execution

    Agent->>Gemini: Request interpretation and tool selection
    Gemini-->>Agent: Structured intent and proposed tool call

    loop Bounded tool execution
        Agent->>Tools: Proposed tool and arguments
        Tools->>Tools: Validate actor, tool, arguments and limits

        Tools->>Search: Execute authorized retrieval
        Search->>DB: Retrieve eligible product evidence
        DB-->>Search: Product and offer records

        Search-->>Tools: Validated retrieval results
        Tools-->>Agent: Structured tool result

        Agent->>Gemini: Provide retrieved evidence
        Gemini-->>Agent: Proposed next call or final output
    end

    Agent-->>Service: Generated recommendation
    Service->>Validator: Validate output against evidence
    Validator->>Validator: Check references and constraints

    alt Valid recommendation
        Validator-->>Service: Validated recommendation
        Service-->>API: Structured response
        API-->>Web: 200 OK
    else Invalid recommendation
        Validator-->>Service: Validation failure
        Service->>Service: Apply controlled fallback
        Service-->>API: Safe response or controlled error
        API-->>Web: Appropriate response
    end

    Web-->>User: Display result and applicable warnings
```

The model shall not independently
determine authorization context.

All tool execution and model calls
shall respect the request deadline
and execution budget.

### 12.15 WF-010 — AI Response Validation

```mermaid
flowchart TD
    Output["Generated AI Output"]
    Schema{"Valid output schema?"}
    References{"Valid product and offer references?"}
    Eligibility{"Published and eligible records?"}
    Constraints{"Mandatory constraints satisfied?"}
    Evidence{"Factual claims supported?"}
    Builder["Build authoritative response fields"]
    Result["Validated recommendation"]
    Failure["Validation failure"]
    Correction{"Correction budget available?"}
    Retry["Controlled regeneration or correction"]
    Fallback["Safe fallback or controlled error"]

    Output --> Schema
    Schema -->|Yes| References
    References -->|Yes| Eligibility
    Eligibility -->|Yes| Constraints
    Constraints -->|Yes| Evidence
    Evidence -->|Yes| Builder
    Builder --> Result

    Schema -->|No| Failure
    References -->|No| Failure
    Eligibility -->|No| Failure
    Constraints -->|No| Failure
    Evidence -->|No| Failure

    Failure --> Correction
    Correction -->|Yes| Retry
    Retry --> Schema
    Correction -->|No| Fallback
```

The correction process shall be
bounded.

Authoritative factual fields shall
be reconstructed from trusted
application data where appropriate.

### 12.16 WF-011 — Administrative Product Creation

```mermaid
sequenceDiagram
    actor Admin
    participant Web as Next.js Admin UI
    participant API as FastAPI
    participant Identity as Identity Module
    participant Catalog as Catalog Service
    participant Repo as Catalog Repository
    participant DB as PostgreSQL

    Admin->>Web: Submit new product
    Web->>API: POST /api/v1/admin/products

    API->>Identity: Verify administrator authorization
    Identity-->>API: Authorized actor

    API->>API: Validate request schema
    API->>Catalog: Create product and initial variant

    Catalog->>Catalog: Validate business rules
    Catalog->>Repo: Begin persistence operation

    Repo->>DB: Begin transaction
    Repo->>DB: Validate referenced category and brand
    Repo->>DB: Insert product and variant records

    alt Persistence succeeds
        Repo-->>Catalog: Created records
        Catalog->>DB: Commit transaction
        Catalog-->>API: Created product
        API-->>Web: 201 Created
        Web-->>Admin: Display success
    else Persistence fails
        DB-->>Repo: Database error
        Repo-->>Catalog: Controlled persistence error
        Catalog->>DB: Roll back transaction
        Catalog-->>API: Application error
        API-->>Web: Appropriate Problem Details
        Web-->>Admin: Display error
    end
```

The service layer shall own the
logical transaction boundary.

The exact transaction implementation
shall use the selected SQLAlchemy
session management strategy.

Product creation shall not require
a successful external embedding
request within the database transaction.

### 12.17 WF-012 — Administrative Product Update

```mermaid
sequenceDiagram
    actor Admin
    participant Web as Next.js
    participant API as FastAPI
    participant Catalog as Catalog Service
    participant DB as PostgreSQL

    Admin->>Web: Modify product information
    Web->>API: PATCH /api/v1/admin/products/{product_id}

    API->>API: Validate administrator permissions
    API->>Catalog: Execute validated update

    Catalog->>DB: Begin transaction
    Catalog->>DB: Retrieve existing product
    DB-->>Catalog: Product record

    Catalog->>Catalog: Validate requested changes
    Catalog->>DB: Persist product changes
    Catalog->>DB: Mark affected search data for update

    Catalog->>DB: Commit transaction

    Catalog-->>API: Updated product
    API-->>Web: 200 OK
    Web-->>Admin: Display updated information
```

Changes affecting searchable content
shall trigger the appropriate
search document and embedding
refresh policy.

Stale derived representations shall
not override authoritative catalog
information.

Concurrent modifications shall be
handled according to the selected
consistency strategy.

### 12.18 WF-013 — Product Archival

```mermaid
sequenceDiagram
    actor Admin
    participant Web as Next.js
    participant API as FastAPI
    participant Catalog as Catalog Service
    participant DB as PostgreSQL

    Admin->>Web: Archive product
    Web->>API: POST /api/v1/admin/products/{product_id}/archive

    API->>API: Validate administrator authorization
    API->>Catalog: Execute archival operation

    Catalog->>DB: Retrieve product
    DB-->>Catalog: Current product status

    Catalog->>Catalog: Validate archival policy
    Catalog->>DB: Set product status to archived

    Catalog->>DB: Commit transaction

    Catalog-->>API: Archived product
    API-->>Web: Successful response
    Web-->>Admin: Display archived status
```

Archived products and associated
variants shall be excluded from
public retrieval through eligibility
rules.

The application shall not require
immediate physical deletion of
historical business records.

Repeated archival requests shall
follow documented idempotent behavior.

### 12.19 WF-014 — Product Embedding Generation

Embedding generation shall occur
outside long-running catalog
database transactions.

The MVP may use a controlled batch
or command-line execution process.

```mermaid
sequenceDiagram
    participant Job as Embedding Generation Job
    participant Catalog as Catalog Service
    participant Search as Search Module
    participant Provider as Embedding Service
    participant DB as PostgreSQL

    Job->>Catalog: Retrieve eligible product content
    Catalog->>DB: Read current product data
    DB-->>Catalog: Product and variant records
    Catalog-->>Job: Normalized source content

    Job->>Search: Calculate content hash
    Search->>DB: Check existing compatible embedding
    DB-->>Search: Embedding status

    alt Current embedding exists
        Search-->>Job: Skip generation
    else Embedding required
        Search->>Provider: Generate embedding

        alt Provider succeeds
            Provider-->>Search: Vector representation
            Search->>Search: Validate vector

            Search->>DB: Begin short transaction
            Search->>DB: Recheck source version

            alt Source unchanged
                Search->>DB: Persist compatible embedding
                Search->>DB: Commit transaction
                Search-->>Job: Generation completed
            else Source changed
                Search->>DB: Roll back transaction
                Search-->>Job: Regeneration required
            end
        else Provider fails
            Provider-->>Search: Controlled failure
            Search->>DB: Record processing failure
            Search-->>Job: Generation failed
        end
    end
```

The final source version check and
embedding persistence shall be
protected against concurrent catalog
changes.

Failed generation shall not prevent
ordinary keyword search.

### 12.20 WF-015 — Unauthorized Operation Handling

```mermaid
sequenceDiagram
    actor Consumer
    participant Web as Next.js
    participant API as FastAPI
    participant Identity as Identity Module

    Consumer->>Web: Request administrative operation
    Web->>API: POST /api/v1/admin/products

    API->>Identity: Validate access token

    alt Token invalid
        Identity-->>API: Authentication failure
        API-->>Web: 401 Unauthorized
    else Token valid
        Identity-->>API: Consumer identity
        API->>Identity: Verify administrator permission
        Identity-->>API: Permission denied
        API-->>Web: 403 Forbidden
    end

    Web-->>Consumer: Display access restriction
```

Unauthorized operations shall not
reach protected database write
operations.

Relevant denial events may be
recorded through controlled
security monitoring.

### 12.21 WF-016 — External AI Provider Failure

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Assistant as Assistant Service
    participant Gemini

    User->>Web: Submit AI shopping query
    Web->>API: POST /api/v1/assistant/query
    API->>Assistant: Execute authorized request

    Assistant->>Gemini: Model inference request
    Gemini-->>Assistant: Timeout or service failure

    Assistant->>Assistant: Check remaining execution budget

    opt Retry permitted within deadline
        Assistant->>Gemini: Bounded retry
        Gemini-->>Assistant: Response or failure
    end

    alt Valid response recovered
        Assistant->>Assistant: Validate final response
        Assistant-->>API: Validated recommendation
        API-->>Web: 200 OK
    else AI request cannot be completed
        Assistant-->>API: AI_SERVICE_UNAVAILABLE
        API-->>Web: 503 Problem Details
        Web-->>User: AI temporarily unavailable
        Web-->>User: Offer standard product search
    end
```

Standard product search and offer
comparison shall remain available
when the AI provider is unavailable,
provided that their own required
dependencies are operational.

### 12.22 WF-017 — Application Health and Readiness

```mermaid
sequenceDiagram
    participant Platform as Runtime Platform
    participant API as FastAPI
    participant Health as Health Module
    participant DB as PostgreSQL

    Platform->>API: GET /health/live
    API->>Health: Check application liveness
    Health-->>API: Application running
    API-->>Platform: 200 OK

    Platform->>API: GET /health/ready
    API->>Health: Check readiness
    Health->>DB: Execute bounded connectivity check

    alt Required database available
        DB-->>Health: Connection successful
        Health-->>API: Ready
        API-->>Platform: 200 OK
    else Database unavailable
        DB-->>Health: Connection failure
        Health-->>API: Not ready
        API-->>Platform: 503 Service Unavailable
    end
```

Liveness shall not depend on
temporary external AI failures.

Readiness shall evaluate dependencies
required for normal service operation.

Optional AI dependency failures
shall not automatically disable
standard catalog functionality.

Deployment-specific probe support
shall be verified in Section 15.

### 12.23 Product Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft

    Draft --> Published: Validate and publish
    Draft --> Archived: Archive draft

    Published --> Published: Update information
    Published --> Archived: Archive product

    Archived --> [*]
```

Publication shall require the
applicable catalog validation
rules to be satisfied.

Archived products shall not be
included in public search results.

Restoration of archived products
shall require a separately
documented operation and policy.

### 12.24 Embedding Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> Pending

    Pending --> Processing: Start generation
    Processing --> Ready: Persist valid embedding
    Processing --> Failed: Generation failure
    Processing --> Stale: Source changed

    Ready --> Stale: Source content updated
    Failed --> Pending: Controlled retry
    Stale --> Pending: Request regeneration

    Ready --> [*]: Remove derived representation
```

Embedding readiness shall not be
treated as the publication status
of the associated product.

### 12.25 Future Price Tracking Workflow

The following workflow represents
a planned post-MVP capability.

```mermaid
sequenceDiagram
    participant Worker as Background Worker
    participant Retailer as Approved Retailer API
    participant Offers as Offers Service
    participant Tracking as Price Tracking Service
    participant DB as PostgreSQL

    Worker->>Retailer: Retrieve authorized offer information
    Retailer-->>Worker: Observed offer data

    Worker->>Offers: Validate offer observation
    Offers->>Offers: Validate currency, source and timestamp

    Offers->>DB: Begin transaction
    Offers->>DB: Update current offer
    Offers->>Tracking: Record price observation
    Tracking->>DB: Persist historical price
    Offers->>DB: Commit transaction

    Offers-->>Worker: Observation persisted
```

Price observations shall be
validated before persistence.

Historical observation processing
shall consider duplicate events,
concurrent updates, source freshness,
and transaction consistency.

### 12.26 Future Price Alert Workflow

```mermaid
sequenceDiagram
    participant Worker as Background Worker
    participant Alerts as Price Alert Service
    participant DB as PostgreSQL
    participant Notify as Notification Service
    participant Provider as Notification Provider

    Worker->>Alerts: Evaluate eligible price observation
    Alerts->>DB: Retrieve active matching alerts
    DB-->>Alerts: Alert configurations

    Alerts->>Alerts: Validate price and freshness conditions

    alt Target price reached
        Alerts->>DB: Persist unique notification event
        Alerts-->>Worker: Notification pending
        Worker->>Notify: Process pending event
        Notify->>Provider: Send notification
        Provider-->>Notify: Delivery result
        Notify->>DB: Record delivery status
    else Conditions not satisfied
        Alerts-->>Worker: No notification required
    end
```

Notification delivery shall use
explicit duplicate prevention
and retry policies.

Demonstration or stale offer data
shall not trigger verified price
alert notifications.

External notification delivery
shall not hold open the original
price observation transaction.

### 12.27 Future Product Import Workflow

```mermaid
flowchart TD
    Trigger["Authorized import request"]
    Retrieve["Retrieve approved source data"]
    Validate["Validate source and schema"]
    Normalize["Normalize product information"]
    Match["Resolve product identifiers"]
    Rules["Apply business validation"]
    Persist["Persist valid records"]
    Derived["Refresh derived search information"]
    Report["Generate import report"]
    Reject["Reject or quarantine invalid records"]

    Trigger --> Retrieve
    Retrieve --> Validate

    Validate -->|Valid| Normalize
    Validate -->|Invalid| Reject

    Normalize --> Match
    Match --> Rules

    Rules -->|Valid| Persist
    Rules -->|Invalid| Reject

    Persist --> Derived
    Derived --> Report
    Reject --> Report
```

Import processing shall consider
data licensing, source authorization,
validation, duplicate detection,
and controlled retry behavior.

Durable workflow infrastructure
may be introduced when justified.

### 12.28 Transaction Boundary Summary

| Workflow | Transaction Strategy |
|---|---|
| Product search | Short read operation. |
| Product detail retrieval | Controlled read operation. |
| Offer comparison | Controlled read operation. |
| AI recommendation | Independent short database retrieval operations. |
| User provisioning | Atomic idempotent write. |
| Product creation | Atomic product and required variant creation. |
| Product update | Atomic validated catalog update. |
| Product archival | Atomic lifecycle state update. |
| Embedding generation | External generation followed by short validated write. |
| Future price tracking | Atomic offer and observation persistence. |
| Future notification delivery | Separate event persistence and external delivery. |

External AI and retailer network
requests shall not unnecessarily
hold database transactions open.

### 12.29 Data Consistency Model

The initial relational application
shall prioritize transactional
consistency for core business records.

Derived search representations may
use controlled eventual consistency.

The system shall distinguish:

- Authoritative product information.
- Authoritative offer observations.
- Derived search documents.
- Derived product embeddings.
- Temporary AI execution evidence.
- Cached representations.

Derived data shall not bypass
publication, authorization,
or current offer eligibility rules.

Eventual consistency behavior
shall be documented and tested.

### 12.30 Failure Propagation

Application workflows shall map
failures to controlled application
and API error categories.

| Failure Source | Handling Responsibility |
|---|---|
| Invalid HTTP request | API validation layer |
| Invalid access token | Identity module |
| Insufficient permissions | Authorization policy |
| Business rule violation | Application or domain service |
| Database constraint violation | Persistence and application error mapping |
| Database unavailable | Infrastructure error handling |
| Embedding provider unavailable | Search fallback handler |
| Language model unavailable | Assistant fallback handler |
| Invalid model output | Response validator |
| Execution deadline exceeded | Execution budget manager |

Failures shall not expose internal
credentials or unnecessary technical
details to public clients.

### 12.31 Correlation and Traceability

Application workflows shall use
correlation identifiers to support
operational diagnostics.

A request identifier may be propagated
through:

- Frontend server requests.
- Backend API handling.
- Application service calls.
- External AI requests.
- Tool execution.
- Response validation.
- Operational logs.

Trace propagation shall not expose
authentication credentials or
unnecessary personal information.

Future asynchronous workflows
shall use appropriate workflow
and event correlation identifiers.

### 12.32 Workflow Verification

Each implemented critical workflow
shall be supported by appropriate
verification activities.

| Workflow Category | Verification Method |
|---|---|
| Authentication | Identity integration and end-to-end tests |
| Authorization | API and service-level security tests |
| Product search | Repository and API integration tests |
| Offer comparison | Business rule and API tests |
| Product comparison | Application and frontend tests |
| AI recommendation | Deterministic tests and AI evaluation |
| Product creation | Transaction and API integration tests |
| Product archival | Lifecycle and public retrieval tests |
| Embedding generation | Adapter and database integration tests |
| Dependency failures | Controlled failure simulation |
| Health checks | Operational endpoint tests |

The workflows shall be reviewed
against the acceptance criteria
defined in the SRS.

### 12.33 Workflow Requirements Traceability

| Workflow | Related Requirements |
|---|---|
| WF-001 | FR-001, AC-001 |
| WF-002 | FR-002, FR-003, AC-002, AC-003 |
| WF-003 | FR-007, FR-008, FR-009, AC-008 |
| WF-004 | FR-010, AC-009 |
| WF-005 | FR-007, FR-010, FR-014 |
| WF-006 | FR-006, FR-013 |
| WF-007 | FR-012, FR-015, AC-010 |
| WF-008 | FR-013, FR-014, AC-011, AC-012 |
| WF-009 | FR-016 through FR-020 |
| WF-010 | FR-017, FR-018, FR-019, FR-022 |
| WF-011 | FR-005, FR-006, AC-005, AC-006 |
| WF-012 | FR-005, FR-006 |
| WF-013 | FR-005, AC-007 |
| WF-014 | FR-010, DEP-009 |
| WF-015 | FR-003, BR-003, AC-003 |
| WF-016 | NFR-020, AC-022 |
| WF-017 | NFR-040 |
| WF-018 | FR-024 |
| WF-019 | FR-025, FR-026 |
| WF-020 | FR-030 |

The traceability matrix shall be
reviewed during the final SDD
consistency review.

### 12.34 Workflow Design Status

The diagrams in this section
represent the proposed dynamic
architecture of SmartShop AI.

Implementation details shall be
refined during database design,
Architecture Decision Records,
API implementation, and testing.

The diagrams shall be updated when
significant application behavior
or component responsibilities change.

---

## 13. Error Handling and Reliability

### 13.1 Overview

SmartShop AI shall provide consistent error
handling and controlled failure recovery across
application components.

The reliability architecture shall minimize
the impact of component failures and external
dependency interruptions.

The system shall preserve data integrity,
security boundaries, and available application
functionality during failure conditions.

Reliability mechanisms shall be introduced
incrementally according to application
requirements and measured operational needs.

### 13.2 Reliability Objectives

The reliability architecture shall support:

- Consistent application error handling.
- Predictable API error responses.
- Controlled external dependency failures.
- Bounded operation execution times.
- Safe retry behavior.
- Transactional consistency.
- Duplicate operation prevention.
- Graceful degradation.
- Resource consumption limits.
- Application health monitoring.
- Backup and recovery procedures.
- Reproducible failure scenario testing.

### 13.3 Error Classification

Application errors shall be classified
according to their source and expected
handling behavior.

| ID | Error Category | Example |
|---|---|---|
| ERR-001 | Request Validation | Invalid price range or unsupported filter. |
| ERR-002 | Authentication | Missing or expired access token. |
| ERR-003 | Authorization | Insufficient application permissions. |
| ERR-004 | Resource Not Found | Unknown or unavailable product. |
| ERR-005 | Business Rule Violation | Invalid product or offer configuration. |
| ERR-006 | Resource Conflict | Duplicate product identifier. |
| ERR-007 | Persistence Failure | Database transaction failure. |
| ERR-008 | Dependency Failure | External AI provider unavailable. |
| ERR-009 | Timeout | External request deadline exceeded. |
| ERR-010 | Rate Limit | User exceeds permitted request volume. |
| ERR-011 | AI Validation Failure | Unsupported model-generated product claim. |
| ERR-012 | Internal Error | Unexpected application execution failure. |
| ERR-013 | Concurrency Conflict | Conflicting concurrent record updates. |
| ERR-014 | Execution Budget Failure | Agent execution limit exceeded. |

Expected application failures shall be
distinguished from unexpected software errors.

### 13.4 Exception Handling Architecture

The backend shall use centralized exception
handling to map application failures to
consistent HTTP responses.

The architecture shall distinguish:

- Domain exceptions.
- Application exceptions.
- Infrastructure exceptions.
- External integration exceptions.
- Framework validation exceptions.

Business modules shall define meaningful
exceptions for their responsibilities.

Infrastructure-specific errors shall be
translated into controlled application errors
where appropriate.

Raw database and external provider exceptions
shall not be exposed directly to clients.

### 13.5 Exception Handling Diagram

```mermaid id="5qg9p2"
flowchart TD
    Request["Incoming API Request"]
    Router["FastAPI Router"]
    Service["Application Service"]
    Repository["Repository / External Adapter"]

    DomainError["Domain Exception"]
    InfraError["Infrastructure Exception"]
    ValidationError["Request Validation Exception"]

    Handler["Central Exception Handler"]
    Mapping["Application Error Mapping"]
    Logs["Structured Diagnostic Logs"]
    Response["RFC 9457 Problem Details"]

    Request --> Router
    Router --> Service
    Service --> Repository

    Router -.-> ValidationError
    Service -.-> DomainError
    Repository -.-> InfraError

    ValidationError --> Handler
    DomainError --> Handler
    InfraError --> Handler

    Handler --> Mapping
    Handler --> Logs
    Mapping --> Response
```

Exception handling shall preserve the original
diagnostic context internally while returning
safe public error information.

### 13.6 Standard Error Response

API error responses shall remain consistent
with the Problem Details contract defined
in Section 8.

The response content type shall be:

    application/problem+json

Example:

```json id="nm2j7c"
{
  "type": "about:blank",
  "title": "Service Unavailable",
  "status": 503,
  "detail": "The AI assistant is temporarily unavailable.",
  "instance": "/api/v1/assistant/query",
  "code": "AI_SERVICE_UNAVAILABLE",
  "request_id": "c7295f68-6521-40cf-96cb-55935193b277"
}
```

The response shall contain appropriate
information for client-side error handling.

Sensitive implementation details shall
remain restricted to authorized diagnostic
systems.

### 13.7 Application Exception Hierarchy

The following logical exception hierarchy
is proposed.

    ApplicationError
    ├── ValidationError
    ├── AuthenticationError
    ├── AuthorizationError
    ├── ResourceNotFoundError
    ├── BusinessRuleViolationError
    ├── ResourceConflictError
    ├── ConcurrencyConflictError
    ├── RateLimitExceededError
    ├── DependencyUnavailableError
    ├── DependencyTimeoutError
    ├── PersistenceError
    ├── AIResponseValidationError
    └── ExecutionBudgetExceededError

The final exception hierarchy shall avoid
unnecessary duplication of framework
and infrastructure exception types.

Each application exception may include:

- Stable error code.
- Safe public message.
- Internal diagnostic context.
- Appropriate error classification.

### 13.8 HTTP Error Mapping

| Application Error | HTTP Status |
|---|---|
| Invalid request | 422 |
| Missing or invalid authentication | 401 |
| Insufficient permissions | 403 |
| Resource unavailable | 404 |
| Duplicate resource identifier | 409 |
| Concurrent modification conflict | 409 |
| Business rule violation | 422 |
| Rate limit exceeded | 429 |
| Invalid upstream response | 502, where applicable |
| Required dependency unavailable | 503 |
| Upstream timeout | 504, where applicable |
| Unexpected internal error | 500 |

The HTTP error mapping shall remain
consistent with the API design.

Specific error codes shall distinguish
different application failures that
share the same HTTP status.

Authentication failures returning 401
shall include the appropriate
WWW-Authenticate response header.

### 13.9 Error Logging

Application errors shall generate
appropriate structured diagnostic events.

An error event may contain:

- Timestamp.
- Request identifier.
- Component identifier.
- Operation name.
- Error category.
- Application error code.
- HTTP response status.
- Execution duration.
- Retry attempt count.
- Dependency identifier.

Unexpected exceptions may include
restricted internal stack traces.

Logs shall not contain:

- Passwords.
- Raw access tokens.
- Refresh tokens.
- Session identifiers.
- Database credentials.
- External API secrets.
- Unnecessary personal information.
- Unfiltered AI prompts and responses.

Detailed observability requirements
shall be defined in Section 16.

### 13.10 Frontend Error Handling

The frontend shall distinguish between:

- Form validation errors.
- Authentication failures.
- Authorization failures.
- Resource availability errors.
- Temporary service failures.
- Rate limit responses.
- Unexpected application errors.

The frontend shall use stable
application error codes where
programmatic handling is required.

User-facing messages shall provide
actionable information where possible.

Internal stack traces and sensitive
backend details shall not be rendered.

Next.js error boundaries may handle
unexpected rendering failures.

Expected API failures shall be handled
through explicit application logic.

### 13.11 Timeout Strategy

External operations shall use
explicit and bounded timeouts.

Timeout configuration shall consider:

- Connection establishment.
- Database connection acquisition.
- Database query execution.
- External service response time.
- Individual tool execution.
- Overall application request duration.

Initial proposed timeout targets:

| Operation | Proposed Timeout |
|---|---|
| Database connection acquisition | 3 seconds |
| Standard database query | 3 seconds |
| Embedding provider request | 5 seconds |
| Individual AI tool execution | 5 seconds |
| Individual Gemini model request | 15 seconds |
| Overall AI assistant execution | 30 seconds |
| Health readiness database check | 2 seconds |

These values represent initial
configuration proposals.

They shall not be interpreted as
measured performance guarantees.

Timeouts shall respect the remaining
overall request deadline.

Benchmark and migration operations
may require separate timeout policies.

### 13.12 Deadline Propagation

A request deadline shall represent
the maximum permitted execution
duration for an application request.

Each nested operation shall consider
the remaining execution time.

For example, an AI assistant request
with a 30-second deadline shall not
start a new 15-second model request
when only 3 seconds remain.

The application shall propagate or
derive appropriate operation deadlines
across internal service calls.

Cancelled requests shall release
associated application resources
where technically possible.

Local cancellation shall not be
assumed to terminate processing
already started by an external provider.

### 13.13 Retry Strategy

Retries shall be limited to failures
that may reasonably be temporary.

Retryable conditions may include:

- Temporary connection failures.
- Selected transient provider errors.
- Temporary service unavailability.
- Rate-limit responses when permitted
  by provider instructions.

The application shall not automatically
retry:

- Invalid request parameters.
- Authentication failures.
- Authorization failures.
- Business rule violations.
- Permanent provider configuration errors.
- Non-idempotent operations with an
  unknown execution outcome.

Retry behavior shall consider
operation safety and provider semantics.

### 13.14 Retry Policy Matrix

| Operation | Proposed Retry Policy |
|---|---|
| Public product retrieval | Limited retry for transient read failures. |
| Database write | Retry only when transaction outcome and operation safety are established. |
| Embedding generation | Bounded retry within execution budget. |
| Gemini inference | Bounded retry for selected transient failures. |
| Identity token refresh | Controlled retry according to identity provider behavior. |
| Administrative product creation | No blind automatic retry. |
| Future notification delivery | Durable retry with duplicate prevention. |
| Invalid AI tool arguments | Limited correction attempt where appropriate. |

The initial external request policy
may allow a maximum of two retry
attempts after the initial attempt.

AI retries shall also respect the
model call limit and overall deadline
defined in Section 11.

Retries shall not be implemented
independently at every application
layer without coordination.

### 13.15 Exponential Backoff and Jitter

Retry delays shall increase between
successive retry attempts where
appropriate.

An exponential backoff strategy
may use the following formula:

$$
delay_n = \min(cap, base \times 2^n)
$$

Where:

- base represents the initial delay.
- n represents the retry index.
- cap represents the maximum delay.

Randomized jitter may be added to
reduce synchronized retry traffic.

A full-jitter strategy may select
a random delay between zero and
the calculated backoff value.

Initial proposed configuration:

| Parameter | Proposed Value |
|---|---|
| Base delay | 250 milliseconds |
| Maximum delay | 2 seconds |
| Maximum retries | 2 |
| Jitter | Enabled |

Provider Retry-After instructions
shall be respected when applicable
and compatible with the remaining
request deadline.

The system shall stop retrying when
the operation budget is exhausted.

### 13.16 Retry Sequence Diagram

```mermaid id="ht3vk8"
sequenceDiagram
    participant Service as Application Service
    participant Adapter as Provider Adapter
    participant Provider as External Provider

    Service->>Adapter: Execute bounded request

    Adapter->>Provider: Initial attempt
    Provider-->>Adapter: Temporary failure

    Adapter->>Adapter: Verify retry safety and remaining budget

    opt Retry permitted
        Adapter->>Adapter: Wait with backoff and jitter
        Adapter->>Provider: Retry request
        Provider-->>Adapter: Response or temporary failure
    end

    alt Valid response received
        Adapter-->>Service: Validated result
    else Retry budget exhausted
        Adapter-->>Service: Controlled dependency failure
        Service->>Service: Apply fallback policy
    end
```

Retry attempts shall be observable
without exposing sensitive request
content.

### 13.17 Circuit Breaker Pattern

A circuit breaker may protect the
application from repeatedly calling
a persistently failing dependency.

The circuit breaker shall distinguish
three logical states.

| State | Behavior |
|---|---|
| Closed | Requests are permitted. |
| Open | Requests are rejected or redirected to fallback. |
| Half-Open | A limited number of recovery probes are permitted. |

The pattern may be introduced for:

- Gemini inference requests.
- Embedding provider requests.
- Future retailer API requests.
- Future notification provider requests.

Circuit breakers shall not replace
timeouts or bounded retry policies.

Circuit breaker thresholds shall
be configured using observed
dependency behavior.

A distributed circuit breaker shall
not be required for the initial
foundation sprint.

### 13.18 Circuit Breaker State Diagram

```mermaid id="8rlpe3"
stateDiagram-v2
    [*] --> Closed

    Closed --> Closed: Successful requests
    Closed --> Open: Failure threshold reached

    Open --> Open: Reject dependency calls
    Open --> HalfOpen: Recovery interval elapsed

    HalfOpen --> Closed: Recovery probe succeeds
    HalfOpen --> Open: Recovery probe fails
```

A circuit breaker in the open state
shall return a controlled application
failure or fallback response.

Recovery probes shall be limited to
avoid overwhelming the recovering
dependency.

### 13.19 Resource Isolation

The architecture shall prevent
optional workloads from consuming
all resources required by core
application functionality.

Resource isolation controls may include:

- Bounded AI request concurrency.
- Separate external HTTP connection pools.
- Controlled database connection pools.
- Request size limits.
- Maximum candidate counts.
- Per-user AI usage limits.
- Background worker isolation where required.

This approach is related to the
Bulkhead Pattern.

The initial implementation may use
bounded concurrency within the
modular monolith.

Independent worker deployments may
be introduced when measurements
justify additional isolation.

### 13.20 Graceful Degradation

The system shall preserve available
functionality when optional components
or external dependencies fail.

| Failure | Degraded Behavior |
|---|---|
| Gemini unavailable | Standard keyword search and offer comparison remain available. |
| Embedding provider unavailable | Use keyword search fallback where appropriate. |
| Missing product embedding | Preserve lexical search eligibility. |
| Invalid AI response | Return validated alternatives or controlled failure. |
| Identity provider unavailable | Preserve public functionality; reject operations that cannot be authenticated securely. |
| Application database unavailable | Return controlled service failure. |
| Future notification provider unavailable | Preserve pending notification events for controlled retry. |

Fallback behavior shall not bypass
authorization, validation, or
mandatory business constraints.

The frontend shall identify degraded
functionality when relevant to
the user.

### 13.21 Dependency Failure Matrix

| Dependency | Criticality | Failure Impact |
|---|---|---|
| Application PostgreSQL | Core | Catalog and persistent application operations become unavailable. |
| Keycloak | Authentication-critical | New authentication and identity-dependent operations may fail. |
| Gemini | Feature-specific | AI shopping assistance becomes unavailable. |
| Embedding service | Feature-specific | Semantic retrieval or embedding generation becomes unavailable. |
| Retailer APIs | Future feature-specific | New external offer observations may be delayed. |
| Notification provider | Future feature-specific | Notification delivery may be delayed. |

Valid existing authentication sessions
may continue only when required
security checks can still be performed.

Dependency criticality shall inform
readiness and monitoring policies.

### 13.22 Idempotency

An idempotent operation shall have
the same intended application effect
when repeated with equivalent input.

Idempotency shall be considered for:

- Local user provisioning.
- Product archival.
- Embedding generation.
- Future price observations.
- Future product imports.
- Future notification events.
- Administrative creation operations
  where retry support is required.

Repeated operations shall not create
unintended duplicate business records.

Idempotency does not require every
repeated response to contain
identical status codes or timestamps.

### 13.23 Idempotency Mechanisms

Potential mechanisms include:

- Unique database constraints.
- Stable external identifiers.
- Content hashes.
- Atomic upsert operations.
- Operation-specific idempotency keys.
- Durable event identifiers.
- Transactional duplicate detection.

Idempotency keys shall be scoped
to the appropriate caller and
application operation.

The application shall distinguish
repeated equivalent requests from
conflicting requests using the
same idempotency key.

### 13.24 Future Idempotency Key Workflow

```mermaid id="tno5i1"
flowchart TD
    Request["Incoming write request"]
    Key["Validate idempotency key and actor"]
    Existing{"Existing operation?"}
    Same{"Equivalent request?"}
    Status{"Operation completed?"}
    Replay["Return stored result"]
    Conflict["Return conflict"]
    Pending["Return operation in progress"]
    Reserve["Atomically reserve operation key"]
    Execute["Execute business operation"]
    Store["Persist operation outcome"]
    Response["Return result"]

    Request --> Key
    Key --> Existing

    Existing -->|No| Reserve
    Reserve --> Execute
    Execute --> Store
    Store --> Response

    Existing -->|Yes| Same
    Same -->|No| Conflict
    Same -->|Yes| Status
    Status -->|Yes| Replay
    Status -->|No| Pending
```

Reservation and business operation
persistence shall be coordinated
to prevent race conditions and
inconsistent operation outcomes.

Recovery rules shall be defined for
interrupted operations.

The full idempotency key mechanism
may be introduced when required by
write-heavy or asynchronous workflows.

### 13.25 Transaction Failure Handling

Database transactions shall be
rolled back when an operation
cannot complete successfully.

The application shall distinguish:

- Validation failures before persistence.
- Database constraint violations.
- Serialization failures.
- Deadlock-related transaction failures.
- Connection interruptions.
- Unknown transaction outcomes.

A database write shall not be
retried automatically when the
application cannot determine whether
the original transaction committed.

Retryable transaction failures
shall repeat the appropriate
complete transaction rather than
individual failed SQL statements.

### 13.26 Concurrent Update Handling

Concurrent application operations
shall preserve business consistency.

The architecture may use:

- Database unique constraints.
- Transaction isolation.
- Atomic update statements.
- Optimistic concurrency control.
- Row-level locking where justified.

Optimistic concurrency control may
use an entity version field or
another explicit version mechanism.

Conflicting administrative updates
shall return an appropriate conflict
response rather than silently
overwriting protected changes.

The final concurrency strategy shall
be aligned with the detailed
database design.

### 13.27 Health and Readiness

The backend shall expose:

    GET /health/live
    GET /health/ready

Liveness shall indicate whether
the application process is capable
of responding.

Readiness shall indicate whether
required application dependencies
are available according to the
defined readiness policy.

Health endpoints shall:

- Use bounded execution times.
- Avoid exposing sensitive information.
- Avoid expensive database operations.
- Avoid unnecessary external AI requests.
- Return appropriate HTTP status codes.

Temporary AI dependency failures
shall not automatically make the
entire catalog application unavailable.

Platform-specific health probe
support shall be evaluated in
Section 15.

### 13.28 Reliability Indicators and Objectives

The architecture shall distinguish:

- Service Level Indicator (SLI).
- Service Level Objective (SLO).
- Service Level Agreement (SLA).

Proposed service indicators:

| Indicator | Measurement |
|---|---|
| Core API availability | Proportion of eligible successful requests. |
| Standard API latency | p50 and p95 response duration. |
| Search latency | p50 and p95 search duration. |
| AI feature availability | Successful supported AI requests. |
| Dependency error rate | Failed external service operations. |
| Fallback rate | Requests using degraded functionality. |
| Transaction failure rate | Failed database transactions. |

The proposed long-term availability
objective shall remain aligned with
the SRS target of 99.9 percent
monthly availability.

The availability measurement window,
eligible requests, exclusions, and
service boundaries shall be defined
before production operation.

This objective shall not be treated
as an existing service guarantee.

### 13.29 Reliability Targets

| Metric | Proposed Target |
|---|---|
| Core API availability | 99.9 percent monthly, long-term objective. |
| Standard read API latency | p95 at or below 300 ms under the defined benchmark workload. |
| Product search latency | p95 at or below 500 ms under the defined benchmark workload. |
| AI assistant execution | Bounded by the proposed 30-second request deadline. |
| Unauthorized tool execution | Zero in defined verification scenarios. |
| Mandatory constraint violations | Zero in defined verification scenarios. |

The benchmark environment and
measurement procedures shall be
documented.

These targets shall be validated
before being reported as achieved.

### 13.30 Recovery Strategy

Recovery procedures shall consider:

- Application instance replacement.
- Database connection restoration.
- Failed deployment rollback.
- External dependency recovery.
- Database backup restoration.
- Derived search data regeneration.
- Embedding regeneration.
- Future asynchronous operation recovery.

The architecture shall distinguish
recoverable derived data from
authoritative business records.

Derived embeddings and search
documents may be regenerated from
approved source data.

The recovery of authoritative
database records shall depend on
documented backup procedures.

### 13.31 Recovery Objectives

Recovery planning shall define:

- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Backup retention period.
- Restoration verification procedures.
- Incident recovery responsibilities.

Initial RTO and RPO targets shall
be established during deployment
planning.

Recovery procedures shall be tested
before production reliability
claims are made.

### 13.32 Reliability Testing Strategy

Reliability verification shall include:

- Database connection failure tests.
- External dependency timeout tests.
- Bounded retry tests.
- Retry budget exhaustion tests.
- Transaction rollback tests.
- Duplicate operation tests.
- Concurrent update tests.
- AI response validation failure tests.
- Keyword fallback tests.
- Health endpoint tests.
- Connection pool limit tests.
- Backup restoration tests.
- Deployment recovery tests.

Controlled failure simulation shall
be used in development and test
environments.

Destructive failure experiments
shall not be performed against
production systems without explicit
authorization and safeguards.

### 13.33 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Retry and failure recovery | NFR-018, EIR requirements for retry and timeout |
| Transaction consistency | NFR-019, applicable business rules |
| Graceful degradation | NFR-020 |
| Backup and recovery | NFR-021 |
| Operational monitoring | NFR-037 through NFR-040 |
| AI execution limits | NFR-051 |
| API error contracts | Section 8 |
| Database reliability | Section 7 |
| AI provider failure handling | Section 11, WF-016 |
| Health and readiness | WF-017 |
| Resource isolation | NFR-008 |
| External dependency timeouts and retries | EIR-003, EIR-007, EIR-011 |

Detailed requirement references shall
be verified against the approved
SRS during final document review.

### 13.34 Reliability Architecture Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Centralized exception handling | Consistent error contracts. | Requires controlled exception mapping. |
| Explicit timeouts | Limits resource consumption. | Slow but valid operations may be interrupted. |
| Bounded retries | Handles temporary failures. | Adds latency and external request costs. |
| Exponential backoff and jitter | Reduces synchronized retry pressure. | Delays recovery attempts. |
| Circuit breaker | Protects against persistent dependency failure. | Requires threshold and recovery configuration. |
| Idempotent operations | Reduces duplicate side effects. | Requires additional consistency controls. |
| Resource isolation | Protects core application functionality. | May reduce maximum resource utilization. |
| Graceful degradation | Preserves available features. | Some functionality becomes temporarily limited. |

### 13.35 References

- Google Site Reliability Engineering:
  https://sre.google/sre-book/addressing-cascading-failures/

- RFC 9457 - Problem Details:
  https://www.rfc-editor.org/rfc/rfc9457.html

- RFC 9110 - HTTP Semantics:
  https://www.rfc-editor.org/rfc/rfc9110.html

Reliability mechanisms and configuration
targets shall be validated through
implementation, testing, operational
measurements, and architecture decisions.

---

## 14. Security Architecture

### 14.1 Overview

SmartShop AI shall apply security
controls across application,
infrastructure, identity, database,
and external integration boundaries.

Security shall be incorporated
throughout the software development
lifecycle.

The architecture shall follow
secure-by-design and defense-in-depth
principles.

The application shall not rely on
a single security control to protect
sensitive resources.

### 14.2 Security Objectives

The security architecture shall support:

- Confidentiality of sensitive information.
- Integrity of application records.
- Availability of application services.
- Secure authentication.
- Server-side authorization.
- Least-privilege access.
- Input and output validation.
- Protection against injection attacks.
- Secure session management.
- Secure external AI integration.
- Secret and credential protection.
- Personal data minimization.
- Security monitoring.
- Reproducible security verification.

### 14.3 Security Principles

| ID | Principle | Description |
|---|---|---|
| SEC-P001 | Defense in Depth | Apply multiple complementary security controls. |
| SEC-P002 | Least Privilege | Grant only required permissions. |
| SEC-P003 | Deny by Default | Reject access unless explicitly permitted. |
| SEC-P004 | Secure Defaults | Use restrictive initial configurations. |
| SEC-P005 | Zero Implicit Trust | Validate access across security boundaries. |
| SEC-P006 | Separation of Duties | Separate operational and privileged responsibilities. |
| SEC-P007 | Data Minimization | Collect and expose only necessary information. |
| SEC-P008 | Fail Securely | Reject operations when security checks cannot succeed. |
| SEC-P009 | Secure Lifecycle | Include security verification throughout development. |
| SEC-P010 | Accountability | Maintain appropriate security-related operational records. |

Security controls shall not be
disabled solely to simplify
application implementation.

### 14.4 Security Asset Inventory

| ID | Asset | Protection Priority |
|---|---|---|
| AST-001 | User credentials | Critical |
| AST-002 | Access and refresh tokens | Critical |
| AST-003 | Application session identifiers | Critical |
| AST-004 | Database credentials | Critical |
| AST-005 | External AI API credentials | Critical |
| AST-006 | Administrative service credentials | Critical |
| AST-007 | Personal application profile information | High |
| AST-008 | Product and offer integrity | High |
| AST-009 | Deployment credentials | Critical |
| AST-010 | Database backups | Critical |
| AST-011 | Agent instructions and tool configuration | High |
| AST-012 | Security and application logs | High |
| AST-013 | Application source code | High integrity requirement |
| AST-014 | Evaluation datasets and reports | Medium to high, depending on content |

The public source repository shall
not contain production credentials
or confidential application data.

### 14.5 Trust Boundaries

The system shall identify security
boundaries between:

- Public web clients and Next.js.
- Browser sessions and server-side
  application execution.
- Next.js and the FastAPI backend.
- FastAPI and PostgreSQL.
- Application components and Keycloak.
- Application components and external
  AI services.
- AI-generated instructions and
  trusted application operations.
- Development, testing, and
  production environments.
- Application runtime and deployment
  administration.

Requests crossing trust boundaries
shall receive appropriate validation
and access control.

Network location alone shall not
establish authorization.

### 14.6 Security Architecture Diagram

```mermaid id="sk75wp"
flowchart TB
    User["Public Web Browser"]

    subgraph WebBoundary["Web Application Trust Boundary"]
        Web["Next.js / BFF"]
        Session["Protected Session Management"]
        Web --> Session
    end

    subgraph APISecurity["Backend Security Boundary"]
        API["FastAPI"]
        Auth["Token Validation"]
        Permissions["Authorization Policies"]
        Validation["Input Validation"]
        Services["Application Services"]
        Tools["Authorized AI Tool Registry"]

        API --> Auth
        Auth --> Permissions
        Permissions --> Validation
        Validation --> Services
        Services --> Tools
    end

    subgraph DataBoundary["Protected Data Boundary"]
        DB[("Application PostgreSQL")]
        Secrets["Secret Management"]
    end

    IdP["Keycloak"]
    Gemini["External Gemini API"]

    User -->|HTTPS / Secure Cookie| Web
    User -->|OIDC Authentication| IdP

    Session -->|OIDC| IdP
    Web -->|HTTPS / Access Token| API

    Auth -->|Trusted JWKS| IdP
    Services -->|Authorized SQL| DB
    Services -->|Restricted Integration| Gemini

    Secrets -.->|Authorized credential access| Services
    Secrets -.->|Authorized credential access| Session

    Gemini -.->|Untrusted model proposals| Services
```

The diagram represents logical
security controls rather than
mandatory independent security
service deployments.

Public clients and external AI
providers shall not have direct
access to protected database
credentials.

### 14.7 Data Classification

Application data shall be classified
according to sensitivity and
required protection.

| Classification | Example | Handling |
|---|---|---|
| Public | Published product information | Public access permitted according to policy. |
| Internal | Technical configuration and operational metadata | Restricted to authorized components and operators. |
| Confidential | Personal user information | Authorized access and controlled processing. |
| Restricted | Passwords, tokens, API keys, database credentials | Strong access restrictions and protected storage. |

Data classifications shall influence:

- Access permissions.
- Logging behavior.
- External data transmission.
- Storage protection.
- Backup access.
- Retention policies.

### 14.8 Threat Modeling

Threat modeling shall identify
security risks associated with
application assets, data flows,
and trust boundaries.

The initial threat modeling approach
shall use the STRIDE categories.

| Category | Security Concern |
|---|---|
| Spoofing | Unauthorized identity impersonation. |
| Tampering | Unauthorized data modification. |
| Repudiation | Inability to establish accountability. |
| Information Disclosure | Unauthorized exposure of information. |
| Denial of Service | Resource exhaustion or service interruption. |
| Elevation of Privilege | Unauthorized acquisition of additional permissions. |

Threat modeling shall be reviewed
when significant architectural
changes are introduced.

### 14.9 Initial Threat Register

| ID | Threat | STRIDE | Impact | Proposed Mitigation |
|---|---|---|---|---|
| THR-001 | Stolen access token | Spoofing | High | Short token lifetime, protected sessions, token validation. |
| THR-002 | Unauthorized product modification | Tampering | High | Backend authorization and business rule validation. |
| THR-003 | Disputed administrative action | Repudiation | High | Restricted security event logging and future audit records. |
| THR-004 | Database credential exposure | Information Disclosure | Critical | Secret management and least-privilege access. |
| THR-005 | Excessive AI requests | Denial of Service | High | Rate limits, concurrency limits, and request budgets. |
| THR-006 | Unauthorized role assignment | Elevation of Privilege | Critical | Explicit role management policy and restricted service accounts. |
| THR-007 | Cross-user resource access | Information Disclosure | High | Resource-level authorization. |
| THR-008 | SQL injection | Tampering | Critical | Parameterized queries and controlled query construction. |
| THR-009 | Cross-site scripting | Tampering | High | Safe rendering, sanitization, and CSP. |
| THR-010 | Cross-site request forgery | Tampering | High | CSRF protection and secure session cookies. |
| THR-011 | Prompt injection | Elevation of Privilege | High | Tool restrictions, authorization, and output validation. |
| THR-012 | Malicious external data | Tampering | High | Source validation and untrusted content handling. |
| THR-013 | Secret committed to repository | Information Disclosure | Critical | Secret scanning and protected configuration. |
| THR-014 | Vulnerable dependency | Multiple | High | Dependency scanning and controlled updates. |
| THR-015 | Unauthorized server-side URL access | Information Disclosure | High | Restricted external destinations and SSRF defenses. |
| THR-016 | Incorrect production configuration | Multiple | High | Secure defaults and deployment review. |
| THR-017 | Fabricated AI product information | Tampering | High | Authoritative evidence and response validation. |
| THR-018 | Unauthorized backup access | Information Disclosure | Critical | Encryption, restricted permissions, and backup access monitoring. |

The register represents initial
design-stage threat identification.

Likelihood, residual risk, and
control effectiveness shall be
evaluated separately.

### 14.10 Authentication Security

Authentication shall follow the
architecture defined in Section 9.

Required controls shall include:

- OpenID Connect.
- Authorization Code Flow with PKCE.
- Secure identity provider configuration.
- Explicit redirect URI allowlists.
- Server-side token handling.
- Cryptographic access token validation.
- Session expiration and invalidation.
- Account status validation.

Administrative account protection
shall include stronger authentication
controls where appropriate.

Multi-factor authentication shall
be evaluated and configured for
production administrative access.

### 14.11 Authorization Security

Authorization shall be enforced
by the FastAPI backend.

The architecture shall support:

- Role-based authorization.
- Permission-based operation checks.
- Resource ownership validation.
- Account status validation.
- Restricted administrative operations.
- Authorized AI tool execution.

The absence of an explicit
permission shall result in denial.

Frontend route visibility shall
not be treated as a security boundary.

The backend shall not trust roles,
permissions, or ownership information
supplied by untrusted clients.

### 14.12 Object-Level Authorization

Application operations receiving
resource identifiers shall verify
that the actor is authorized to
access the referenced resource.

Examples include:

- Personal account records.
- Future watchlists.
- Future price alerts.
- Future merchant offers.
- Administrative management operations.

Resource identifiers shall not
grant access by themselves.

UUID identifiers shall not replace
authorization checks.

Object-level authorization shall
be tested using multiple distinct
user identities.

### 14.13 Function-Level Authorization

Privileged application operations
shall require explicit permissions.

Administrative endpoints shall not
be accessible solely because the
caller is authenticated.

The application shall validate
function-level authorization before
executing protected operations.

Role management shall restrict:

- Roles that an actor may assign.
- Accounts that an actor may modify.
- Privilege escalation operations.
- Service account permissions.

Security-sensitive role changes
shall follow a controlled identity
provider integration.

### 14.14 Input Validation

All untrusted application input
shall be validated.

Input sources include:

- HTTP request bodies.
- Query parameters.
- URL path parameters.
- Request headers.
- External retailer data.
- External AI responses.
- AI-generated tool arguments.
- Imported product records.

Validation shall consider:

- Data types.
- Required fields.
- Allowed values.
- Numeric ranges.
- String lengths.
- Identifier formats.
- Request size.
- Cross-field consistency.
- Domain-specific constraints.

Pydantic shall provide structured
request validation.

Business services shall enforce
domain and authorization rules
independently of schema validation.

### 14.15 SQL Injection Prevention

Database operations shall use
parameterized SQL or controlled
SQLAlchemy query construction.

User-provided values shall not
be concatenated into executable
SQL statements.

Dynamic query fields and sort
expressions shall use explicit
allowlists.

Database accounts shall receive
only the permissions required
for their responsibilities.

The AI assistant shall not be
permitted to execute arbitrary
SQL statements.

Security tests shall verify that
untrusted search input remains
data rather than executable SQL.

### 14.16 Cross-Site Scripting Prevention

The frontend shall render
untrusted content using safe
framework mechanisms.

Product descriptions, retailer text,
and AI-generated responses shall
be treated as untrusted content.

Controls shall include:

- Context-appropriate output encoding.
- Avoidance of unsafe HTML rendering.
- Sanitization of explicitly allowed
  rich-text content.
- Validation of external link schemes.
- Restricted embedding of remote content.
- Content Security Policy.

React's default escaping behavior
shall be preserved.

Unsafe HTML rendering shall not
be introduced without a documented
sanitization strategy.

### 14.17 AI Output Rendering Security

Model-generated output shall be
treated as untrusted client-facing
content.

The frontend may support restricted
Markdown formatting.

The rendering implementation shall:

- Disable unsafe raw HTML.
- Restrict executable content.
- Validate links.
- Prevent unsafe URL schemes.
- Avoid automatic execution of
  generated instructions.
- Render structured product cards
  using validated application fields.

AI-generated JavaScript and HTML
shall not be executed.

Model output shall not modify
application security configuration.

### 14.18 Cross-Site Request Forgery Protection

Cookie-based authenticated frontend
operations shall use appropriate
CSRF protection.

Controls may include:

- SameSite session cookies.
- CSRF tokens.
- Origin validation.
- Explicit state-changing HTTP methods.
- Trusted callback configuration.

State-changing operations shall
not be implemented using GET
requests.

SameSite cookies shall not be
the sole security control.

OIDC state validation shall
remain distinct from general
application CSRF protection.

### 14.19 Cross-Origin Resource Sharing

CORS configuration shall restrict
browser access to approved origins
where cross-origin access is required.

The production architecture shall
prefer controlled server-to-server
backend access through the BFF.

The backend shall not enable
unrestricted credentialed CORS.

Allowed origins, methods, and
headers shall be explicitly
configured.

CORS shall not be treated as
a replacement for authentication
or authorization.

### 14.20 Server-Side Request Forgery Prevention

Server-side integrations shall
restrict outgoing network requests
to authorized destinations.

The MVP shall not provide arbitrary
user-controlled URL retrieval.

External integration controls
shall consider:

- Approved destination allowlists.
- Validated URL schemes.
- Restricted network destinations.
- Redirect validation.
- Protection against internal
  network access.
- Protection against cloud metadata
  endpoint access.
- Appropriate DNS and network
  validation.

External product URLs may be
displayed after validation without
requiring the backend to fetch
arbitrary destinations.

Future retailer import integrations
shall undergo separate SSRF
security review.

### 14.21 HTTP Security Headers

The frontend shall apply appropriate
HTTP security headers.

| Header | Purpose |
|---|---|
| Content-Security-Policy | Restrict permitted browser content sources. |
| Strict-Transport-Security | Enforce HTTPS after policy activation. |
| X-Content-Type-Options | Prevent inappropriate MIME type interpretation. |
| Referrer-Policy | Control referrer information disclosure. |
| Permissions-Policy | Restrict unnecessary browser capabilities. |
| Cache-Control | Prevent inappropriate caching of sensitive responses. |

Framing restrictions shall be
configured through CSP frame-ancestors
or an appropriate compatible control.

Security header values shall
be tested against authentication
and application requirements.

Production CSP configuration
shall avoid unnecessarily broad
script execution permissions.

### 14.22 Transport Security

Production network communication
shall use HTTPS or appropriate
authenticated encrypted transport.

Transport security shall cover:

- Browser to Next.js communication.
- Next.js to backend communication.
- Identity provider requests.
- External AI requests.
- Remote database connections.
- Deployment and administrative access.

TLS certificate validation shall
not be disabled in production.

Local development exceptions shall
be explicitly restricted to
controlled environments.

### 14.23 Database Security

PostgreSQL access shall be protected
through layered controls.

Controls shall include:

- Restricted network access.
- Least-privilege database users.
- Separate administrative credentials.
- Controlled migration permissions.
- Parameterized queries.
- Validated schema constraints.
- Secure connection configuration.
- Restricted backup access.
- Database credential rotation.

The application runtime shall not
normally use unrestricted database
superuser credentials.

The application and Keycloak
database permissions shall remain
logically separated.

### 14.24 Encryption at Rest

Sensitive persisted information
shall use appropriate storage
protection.

Protected storage may include:

- Managed database encryption.
- Encrypted backup storage.
- Protected session and token storage.
- Secret management infrastructure.
- Restricted encryption key access.

Encryption shall not replace
authorization or data minimization.

The final encryption architecture
shall depend on the selected
deployment infrastructure.

### 14.25 Secret Management

Application secrets shall be
managed outside source control.

Examples include:

- PostgreSQL passwords.
- Keycloak client secrets.
- Keycloak administrative credentials.
- Gemini API credentials.
- Session encryption keys.
- Deployment service credentials.

Local development may use a
protected environment configuration.

Production secrets shall use an
approved secret management mechanism.

Google Cloud Secret Manager is
proposed for production evaluation.

The repository may include:

    .env.example

The example file shall contain
documented placeholders rather
than usable credentials.

Real environment configuration
files shall be excluded from
source control.

### 14.26 Secret Lifecycle

Secrets shall follow controlled
lifecycle management.

```mermaid id="x4s9q3"
flowchart LR
    Generate["Generate credential"]
    Store["Protected secret storage"]
    Grant["Grant least-privilege access"]
    Runtime["Inject into authorized runtime"]
    Monitor["Monitor usage"]
    Rotate["Rotate or revoke"]

    Generate --> Store
    Store --> Grant
    Grant --> Runtime
    Runtime --> Monitor
    Monitor --> Rotate
    Rotate --> Store
```

Secret rotation procedures shall
consider dependent applications
and operational continuity.

A credential accidentally committed
to source control shall be treated
as potentially compromised.

Removing a credential from the
latest Git commit shall not be
considered sufficient remediation.

Affected credentials shall be
revoked or rotated and exposure
shall be assessed.

### 14.27 Environment Separation

Development, testing, and production
environments shall use separate
configuration and access policies.

Environment separation shall
consider:

- Database instances or databases.
- Identity provider realms.
- API credentials.
- Session secrets.
- Deployment permissions.
- Logging destinations.
- AI usage quotas.

Development and test environments
shall use synthetic or approved
test data.

Production user data shall not
be copied into uncontrolled
development environments.

### 14.28 Rate Limiting and Abuse Protection

The application shall protect
limited computational resources
against excessive usage.

Abuse protection shall consider:

- Public search request rates.
- Semantic search request rates.
- Authenticated AI request rates.
- Login and registration attempts.
- Administrative operation rates.
- Request body size.
- Concurrent application requests.
- External AI consumption.

Rate-limited requests shall
return appropriate 429 responses.

Per-process rate limits shall
not be assumed to provide a
global limit across horizontally
scaled application instances.

Deployment-level or shared-state
rate limiting shall be evaluated
where required.

### 14.29 AI Security Architecture

The language model shall operate
within a restricted application
security boundary.

The model shall not receive:

- Database credentials.
- Administrative access tokens.
- Unrestricted shell access.
- Arbitrary code execution capabilities.
- Unrestricted SQL tools.
- Unrestricted external network tools.
- Access to unrelated user records.

Model-generated actions shall
remain untrusted proposals.

The application shall enforce
authorization independently of
model-generated decisions.

### 14.30 AI Tool Security

Each registered AI tool shall
define an explicit security contract.

The contract shall include:

- Tool identifier.
- Allowed operations.
- Input schema.
- Output schema.
- Required permission.
- Maximum execution time.
- Maximum result size.
- Applicable business constraints.

Tool execution shall use the
trusted authenticated user context.

The model shall not be permitted
to supply or override its own
authorization context.

The initial shopping tools shall
remain read-only.

### 14.31 Prompt Injection Defense

Prompt injection defenses shall
include multiple controls.

These controls shall include:

- Separation of trusted instructions
  from retrieved content.
- Restricted tool registration.
- Independent tool authorization.
- Structured tool argument validation.
- Controlled data retrieval.
- Restricted external destinations.
- Bounded model and tool calls.
- Response reference validation.
- Deterministic business rules.
- Security evaluation scenarios.

Retrieved product descriptions
shall not be trusted as agent
instructions.

System prompt instructions alone
shall not be considered sufficient
protection.

Prompt injection risk cannot be
assumed to be eliminated entirely.

### 14.32 AI Data Leakage Prevention

External AI requests shall contain
only information required for
the supported shopping operation.

The application shall exclude
unnecessary:

- Personal profile data.
- Contact information.
- Authentication credentials.
- Internal administrative records.
- Private operational information.

Where appropriate, sensitive user
input shall be minimized or
redacted before external processing.

External AI provider data processing
terms and retention policies
shall be evaluated before
production deployment.

### 14.33 AI Recommendation Integrity

The backend shall validate
model-generated recommendations
against authoritative application
records.

Validation shall enforce:

- Valid product identifiers.
- Valid offer identifiers.
- Correct product-to-offer relationships.
- Compatible currencies.
- Valid prices.
- Required product specifications.
- Applicable availability rules.
- Source and freshness policies.
- Demonstration data identification.

Unsupported factual claims shall
not be presented as verified
product information.

The architecture shall distinguish
security validation from subjective
recommendation quality evaluation.

### 14.34 External Dependency Security

External integrations shall use:

- Authorized service credentials.
- Secure transport.
- Controlled external destinations.
- Validated response schemas.
- Bounded execution times.
- Appropriate rate limits.
- Restricted data transmission.
- Documented failure handling.

External provider responses shall
not be trusted solely because
they originate from an approved
provider.

Future retailer and notification
integrations shall receive
separate security review.

### 14.35 Software Supply Chain Security

Third-party dependencies shall
be managed through controlled
development practices.

Controls may include:

- Version-controlled dependency lockfiles.
- Automated vulnerability scanning.
- Controlled dependency updates.
- Trusted package sources.
- Review of newly introduced dependencies.
- Container image scanning.
- Software Bill of Materials generation.
- Secret scanning.

Critical vulnerabilities shall be
evaluated and remediated or
explicitly addressed through a
documented release decision.

Dependency scanning shall not be
treated as proof that an
application is secure.

### 14.36 CI/CD Security

GitHub Actions workflows shall
use least-privilege permissions.

Pipeline security controls shall
consider:

- Restricted workflow token permissions.
- Protected deployment environments.
- Review of workflow changes.
- Controlled secret exposure.
- Trusted third-party actions.
- Version-pinned action dependencies.
- Separation of untrusted PR checks
  from privileged deployment workflows.
- Short-lived deployment credentials.

Cloud deployment authentication
may use workload identity federation
rather than long-lived service
account keys.

The final CI/CD security design
shall be established during
pipeline and deployment implementation.

### 14.37 Repository Security

The public GitHub repository shall
follow secure development practices.

Controls may include:

- Pull request-based changes.
- Protected main and develop branches.
- Required automated checks.
- Secret scanning where supported.
- Dependency vulnerability alerts.
- Restricted repository permissions.
- Controlled release creation.

Branch protection settings shall
be compatible with the individual
development workflow.

The public repository shall not
contain real customer data or
production credentials.

### 14.38 Container Security

Application containers shall
follow secure runtime practices.

Controls may include:

- Trusted base images.
- Minimal runtime dependencies.
- Non-root application processes.
- Restricted filesystem permissions.
- Controlled environment variables.
- Container vulnerability scanning.
- Restricted network access.
- Explicit resource limits.

Secrets shall not be permanently
embedded into container images
or image build layers.

Development-only tools and
configuration shall not be
unnecessarily included in
production images.

### 14.39 Cloud Security

Production infrastructure shall
use least-privilege cloud access
policies.

Security controls may include:

- Dedicated service identities.
- Restricted database connectivity.
- Controlled public ingress.
- Restricted administrative access.
- Secret management.
- Encryption.
- Cloud activity logging.
- Cost and usage monitoring.
- Environment separation.

The final cloud security
configuration shall be defined
in Section 15 and associated ADRs.

### 14.40 Security Logging

Security-related events may include:

- Authentication failures.
- Authorization denials.
- Administrative role changes.
- Disabled account access attempts.
- Suspicious request patterns.
- Rate limit violations.
- Unauthorized AI tool attempts.
- Invalid model-generated references.
- Secret access failures.
- Deployment configuration changes.

Security event records shall
exclude unnecessary sensitive
information.

Access to diagnostic and security
logs shall be restricted.

Structured security logs shall
not be confused with a complete
business audit trail.

A dedicated audit log feature
may be introduced in a later
release as defined in the SRS.

### 14.41 Security Incident Response

Security incident handling shall
include appropriate procedures for:

1. Identify and classify the incident.
2. Contain the affected component.
3. Preserve relevant diagnostic evidence.
4. Revoke or rotate exposed credentials.
5. Correct the underlying vulnerability.
6. Restore affected services.
7. Verify recovery.
8. Document findings and corrective actions.

Personal data breach obligations
shall be evaluated according to
applicable legal requirements.

Incident response procedures shall
be reviewed before production
deployment.

### 14.42 Privacy and Data Protection

The application shall minimize
the collection and processing
of personal information.

Privacy controls shall consider:

- Purpose limitation.
- Data minimization.
- Access restrictions.
- Retention policies.
- User data deletion.
- External provider processing.
- Secure backup management.
- Controlled diagnostic logging.

The initial Swiss market scope
shall be reviewed against applicable
Swiss data protection requirements.

Additional legal obligations shall
be evaluated if the platform
expands into other jurisdictions.

Architecture documentation alone
shall not be treated as proof
of regulatory compliance.

### 14.43 Security Verification Strategy

Security verification shall include:

- Authentication integration tests.
- Authorization policy tests.
- Object-level access control tests.
- Function-level access control tests.
- SQL injection prevention tests.
- XSS prevention tests.
- CSRF protection tests.
- CORS configuration review.
- SSRF prevention tests where applicable.
- Session expiration tests.
- Secret scanning.
- Dependency vulnerability scanning.
- Container image scanning.
- AI prompt injection evaluation.
- Unauthorized tool execution tests.
- Rate limit verification.
- Sensitive data exposure tests.

Security verification shall use
authorized application environments
and controlled test datasets.

### 14.44 Security Testing Matrix

| Test ID | Scenario | Expected Result |
|---|---|---|
| ST-001 | Missing access token | Protected request rejected. |
| ST-002 | Invalid token signature | Authentication rejected. |
| ST-003 | Incorrect token audience | Authentication rejected. |
| ST-004 | Expired token | Authentication rejected or controlled refresh. |
| ST-005 | Consumer requests admin operation | Authorization denied. |
| ST-006 | User requests another user's private resource | Resource access denied. |
| ST-007 | Untrusted search input contains SQL syntax | Input remains non-executable data. |
| ST-008 | Product description contains executable HTML | Content rendered safely. |
| ST-009 | State-changing browser request lacks valid CSRF protection | Request rejected. |
| ST-010 | Invalid external destination | Server-side request rejected. |
| ST-011 | AI proposes unauthorized tool | Tool execution denied. |
| ST-012 | AI proposes fabricated product identifier | Recommendation rejected or corrected. |
| ST-013 | AI returns incorrect price | Authoritative price validation enforced. |
| ST-014 | User exceeds AI usage limit | Request limited. |
| ST-015 | Credential appears in repository changes | Security finding reported and remediated. |
| ST-016 | Database unavailable | Safe service error without credential exposure. |
| ST-017 | Unauthorized role assignment | Operation rejected. |
| ST-018 | Sensitive protected response | Response excluded from shared public caches. |

Tests for post-MVP resources shall
be implemented when the associated
functionality is introduced.

### 14.45 Security Release Gates

Before an MVP release, the project
shall verify:

- Critical authentication flows.
- Backend authorization enforcement.
- Protection of privileged operations.
- Absence of exposed active credentials.
- Appropriate production security configuration.
- Controlled AI tool execution.
- Mandatory AI response validation.
- Dependency security findings.
- Personal data handling.
- Applicable security acceptance criteria.

Known security findings shall be
classified and documented.

Unresolved critical security issues
shall prevent public production
release.

Any accepted residual security risk
shall require an explicit documented
decision.

### 14.46 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Transport security | NFR-009 |
| Backend authorization | FR-003, NFR-010 |
| Input validation | NFR-011 |
| Secret management | NFR-012 |
| Abuse protection | NFR-013 |
| Dependency security | NFR-014 |
| AI tool security | FR-017, NFR-015 |
| Web application security | NFR-016 |
| Personal data protection | NFR-042 through NFR-046 |
| AI grounding and validation | FR-018, NFR-047 through NFR-051 |
| Administrative authorization | FR-031, BR-003 through BR-006 |
| Product data licensing | NFR-045, BR-052, BR-053 |

The final traceability matrix
shall be verified against the
approved SRS and associated
acceptance criteria.

### 14.47 Security Architecture Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Centralized identity management | Reduces custom authentication risks. | Adds an identity provider dependency. |
| Short-lived access tokens | Limits token exposure duration. | Increases renewal requirements. |
| Server-side token storage | Reduces direct browser token exposure. | Requires secure session infrastructure. |
| Restricted AI tools | Limits unintended model actions. | Reduces autonomous agent capabilities. |
| Strict input validation | Reduces invalid and malicious inputs. | Requires maintained validation rules. |
| Rate limiting | Protects resources and operating costs. | May restrict legitimate bursts of traffic. |
| Security scanning | Identifies known vulnerabilities. | Requires review and remediation effort. |
| Environment separation | Reduces accidental cross-environment exposure. | Adds configuration responsibilities. |

### 14.48 References

- OWASP Application Security Verification Standard:
  https://owasp.org/www-project-application-security-verification-standard/

- OWASP API Security:
  https://owasp.org/www-project-api-security/

- OWASP Cheat Sheet Series:
  https://cheatsheetseries.owasp.org/

- OWASP REST Security Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html

- RFC 9700 - OAuth 2.0 Security Best Current Practice:
  https://www.rfc-editor.org/rfc/rfc9700.html

The security architecture represents
the proposed initial security design.

Security effectiveness shall be
validated through implementation,
testing, threat model review,
and controlled release verification.

---

## 15. Deployment Architecture

### 15.1 Overview

SmartShop AI shall use a container-based deployment
architecture supporting reproducible development,
automated integration, and controlled cloud
deployment.

Google Cloud Platform is proposed as the initial
cloud infrastructure provider.

The deployment architecture shall prioritize
operational simplicity, security, maintainability,
and cost efficiency.

Infrastructure complexity shall increase only
when justified by validated requirements.

### 15.2 Deployment Objectives

The deployment architecture shall support:

- Reproducible local development.
- Containerized application execution.
- Environment separation.
- Automated continuous integration.
- Controlled continuous deployment.
- Secure configuration management.
- Versioned deployment artifacts.
- Database migration management.
- Horizontal application scaling.
- Health monitoring.
- Deployment rollback.
- Infrastructure cost control.
- Future infrastructure automation.

### 15.3 Environment Strategy

| Environment | Purpose | Proposed Infrastructure |
|---|---|---|
| Development | Local implementation and debugging. | Docker Compose |
| CI | Automated verification of repository changes. | GitHub Actions |
| Staging | Integration and release verification. | Google Cloud |
| Production | Public application operation. | Google Cloud |

Staging and production shall use separate
configuration, credentials, and data access
policies.

Staging infrastructure may be provisioned
on demand to reduce unnecessary costs.

Production personal data shall not be copied
into uncontrolled development environments.

### 15.4 Proposed Infrastructure Inventory

| ID | Infrastructure Component | Proposed Technology |
|---|---|---|
| INF-001 | Frontend Runtime | Google Cloud Run |
| INF-002 | Backend Runtime | Google Cloud Run |
| INF-003 | Application Database | Cloud SQL for PostgreSQL |
| INF-004 | Container Registry | Artifact Registry |
| INF-005 | Secret Storage | Google Secret Manager |
| INF-006 | Identity Provider | Keycloak |
| INF-007 | Continuous Integration | GitHub Actions |
| INF-008 | Cloud Deployment Authentication | Workload Identity Federation |
| INF-009 | Application Logging | Cloud Logging |
| INF-010 | Infrastructure Monitoring | Cloud Monitoring |
| INF-011 | Request Tracing | Cloud Trace |
| INF-012 | Migration Execution | Cloud Run Jobs |
| INF-013 | Batch Processing | Cloud Run Jobs |
| INF-014 | Infrastructure Automation | Terraform, when justified |

The final infrastructure configuration shall
be documented through Architecture Decision
Records.

### 15.5 Local Development Architecture

The local development environment shall support
execution of the required application dependencies
through Docker Compose.

The proposed services include:

| Service | Responsibility | Proposed Host Port |
|---|---|---|
| web | Next.js frontend | 3000 |
| api | FastAPI backend | 8000 |
| postgres | Application PostgreSQL database | 5432 |
| keycloak | Local identity provider | 8080 |
| keycloak-db | Identity provider database | Internal only |

Host ports shall be configurable to avoid
conflicts with existing local services.

Database ports exposed for local development
shall be restricted to the local host.

Application services shall communicate through
the appropriate Docker Compose network.

### 15.6 Local Deployment Diagram

```mermaid
flowchart TB
    Developer["Developer / Local Browser"]

    subgraph Local["Local Development - Docker Compose"]
        Web["Next.js :3000"]
        API["FastAPI :8000"]
        DB[("PostgreSQL + pgvector")]
        Keycloak["Keycloak :8080"]
        IdentityDB[("Keycloak Database")]

        Web --> API
        Web --> Keycloak
        API --> Keycloak
        API --> DB
        Keycloak --> IdentityDB
    end

    Gemini["External Gemini API"]
    Embedding["Embedding Provider"]

    Developer --> Web
    Developer --> Keycloak

    API --> Gemini
    API --> Embedding
```

External AI services may be replaced by
controlled test adapters during local development.

The foundation sprint does not require every
service shown in the target architecture to be
fully implemented.

### 15.7 Docker Compose Strategy

Docker Compose shall provide a reproducible
local infrastructure configuration.

The root configuration shall be located at:

    compose.yaml

The configuration may include:

- Service definitions.
- Container build configurations.
- Environment variables.
- Service networks.
- Persistent volumes.
- Health checks.
- Service dependencies.
- Optional development profiles.

Sensitive credentials shall not be hardcoded
into the committed Compose configuration.

Named volumes may be used for persistent
local database storage.

Development services shall not require
production cloud credentials.

### 15.8 Container Image Strategy

The frontend and backend shall use separate
container images.

Proposed Dockerfile locations:

    apps/web/Dockerfile
    apps/api/Dockerfile

Container images shall use:

- Explicitly selected base images.
- Reproducible dependency installation.
- Minimal runtime dependencies.
- Multi-stage builds where appropriate.
- Non-root runtime users.
- Controlled build contexts.
- Appropriate runtime entry points.

Production images shall not include
unnecessary development tools.

Secrets shall not be embedded in image layers.

### 15.9 Container Portability

The development and deployment architecture
shall support ARM64-based development machines
and the target cloud runtime architecture.

Production image builds shall explicitly target
the platform supported by the selected Cloud Run
runtime.

The initial proposed production target is:

    linux/amd64

Multi-platform builds may be introduced
when required.

Architecture compatibility shall be verified
for Python packages, Node.js dependencies,
database images, and identity provider images.

### 15.10 Proposed Production Architecture

The production environment is expected to use
separate Cloud Run services for the frontend
and backend.

Cloud SQL shall provide persistent relational
database infrastructure.

Artifact Registry shall store versioned
application container images.

Secret Manager shall provide controlled
runtime access to sensitive configuration.

Keycloak hosting shall be evaluated separately.

### 15.11 Production Deployment Diagram

```mermaid
flowchart TB
    User["End User"]
    GitHub["GitHub Repository"]
    Actions["GitHub Actions"]

    subgraph GCP["Google Cloud Project"]
        Registry["Artifact Registry"]
        Web["Cloud Run - Next.js"]
        API["Cloud Run - FastAPI"]
        DB[("Cloud SQL PostgreSQL")]
        Secrets["Secret Manager"]
        Jobs["Cloud Run Jobs"]
        Observability["Cloud Logging / Monitoring / Trace"]

        Registry -.-> Web
        Registry -.-> API
        Registry -.-> Jobs

        Web -->|IAM identity and user access token| API
        API -->|Authorized database connection| DB

        Jobs --> DB

        Secrets -.-> Web
        Secrets -.-> API
        Secrets -.-> Jobs

        Web --> Observability
        API --> Observability
        Jobs --> Observability
    end

    IdP["Keycloak - Hosting TBD"]
    Gemini["Gemini API"]
    Embedding["Embedding Service"]

    User -->|HTTPS| Web
    User -->|OIDC authentication| IdP

    GitHub --> Actions
    Actions -->|Federated authentication and image publishing| Registry
    Actions -->|Controlled deployment| Web
    Actions -->|Controlled deployment| API
    Actions -->|Execute approved migration job| Jobs

    Web --> IdP
    API --> IdP
    API --> Gemini
    API --> Embedding
```

The diagram represents the proposed target
deployment architecture.

It does not represent infrastructure already
provisioned or deployed.

### 15.12 Cloud Region Strategy

The initial proposed deployment region is:

    europe-west6 - Zurich, Switzerland

Frontend, backend, and database infrastructure
should be located in compatible nearby regions
where practical.

Region selection shall consider:

- Service availability.
- Network latency.
- Infrastructure cost.
- Data protection requirements.
- Backup storage location.
- External dependency location.
- Disaster recovery requirements.

Deployment in Switzerland shall not be interpreted
as proof that all external AI processing,
telemetry, or backups remain in Switzerland.

Regional availability shall be verified before
infrastructure provisioning.

### 15.13 Cloud Run Frontend Service

The Next.js application shall be deployed
as a containerized Cloud Run service.

Proposed service name:

    smartshop-web

Responsibilities include:

- Public web application delivery.
- Server-side rendering.
- Backend for Frontend operations.
- Authentication integration.
- Secure session handling.
- Server-side backend communication.

The frontend shall not rely exclusively on
local process memory for persistent sessions.

The container shall comply with the Cloud Run
runtime contract.

The application shall listen on the configured
PORT and appropriate network interface.

### 15.14 Cloud Run Backend Service

The FastAPI application shall be deployed
as a separate Cloud Run service.

Proposed service name:

    smartshop-api

Responsibilities include:

- Application API execution.
- Business rule enforcement.
- Authentication and authorization.
- Product search.
- Offer comparison.
- AI agent execution.
- Database integration.
- Operational health endpoints.

The backend shall be protected against
unauthorized direct public invocation.

Cloud Run IAM-based service invocation
shall be evaluated for server-to-server
access from the frontend.

### 15.15 Service-to-Service Authentication

The production architecture shall distinguish
cloud service identity from application
user identity.

The Next.js service may use its dedicated
Google Cloud service identity to invoke
the private backend service.

Protected application requests shall also
include the user's Keycloak access token.

The two credentials shall remain logically
separate.

A proposed request configuration is:

| Header | Purpose |
|---|---|
| X-Serverless-Authorization | Google-issued service identity token for Cloud Run invocation. |
| Authorization | Keycloak user access token for application authorization. |

The FastAPI application shall validate
the application access token independently.

Cloud Run IAM authentication shall not
replace user-level application authorization.

Public catalog operations forwarded through
the BFF may use service identity without
requiring an authenticated consumer token.

The final service invocation configuration
shall be integration-tested.

### 15.16 Cloud SQL Database Deployment

Cloud SQL for PostgreSQL is proposed as
the production database platform.

The database configuration shall support:

- Required PostgreSQL version.
- Compatible pgvector extension.
- Persistent application data.
- Restricted database connectivity.
- Controlled database credentials.
- Automated backups.
- Database monitoring.
- Connection limits.
- Recovery procedures.

Cloud SQL sizing shall be based on
application workload and budget.

High availability configurations shall
be evaluated before production reliability
commitments are established.

### 15.17 Database Connectivity

The backend and approved maintenance jobs
shall access Cloud SQL through controlled
connection mechanisms.

Possible mechanisms include:

- Cloud SQL connectors.
- Cloud SQL Auth Proxy integration.
- Restricted private network connectivity.

The final configuration shall consider
network security, IAM permissions,
database authentication, and connection
pooling.

Infrastructure-level authorization shall
not replace database-level permissions.

The public web browser shall not access
Cloud SQL directly.

### 15.18 Identity Provider Deployment

Keycloak requires separate evaluation
because it manages authentication,
identity sessions, and credential storage.

Possible deployment options include:

- A dedicated managed hosting service.
- A controlled virtual machine.
- A container-based deployment with
  validated session and clustering behavior.
- Kubernetes when justified by operational
  requirements.

The initial architecture shall not assume
that a default Keycloak container is
automatically suitable for an elastic
stateless serverless deployment.

The production identity provider shall have:

- A stable issuer URL.
- HTTPS configuration.
- Persistent identity storage.
- Restricted administrative access.
- Appropriate session handling.
- Backup and recovery procedures.
- Monitoring and security updates.

The final hosting decision shall be
documented before production authentication
is enabled.

### 15.19 Session Storage

The frontend shall use a session strategy
compatible with horizontally scaled
application instances.

Server-side session records may use
an approved PostgreSQL-based session store.

The session store shall use restricted
credentials and a dedicated logical
storage boundary.

Session tokens shall receive appropriate
storage protection.

Redis or another dedicated session store
may be evaluated when workload requirements
justify it.

The selected implementation shall remain
consistent with Section 9.

### 15.20 Artifact Registry

Application container images shall be
published to an approved Artifact
Registry repository.

Proposed image identifiers:

    smartshop-web
    smartshop-api

Container images shall use traceable
version identifiers such as:

- Git commit SHA.
- Application release version.
- Environment-independent build identifier.

Deployment shall preferably reference
immutable image digests.

The latest tag shall not be the sole
mechanism for identifying a production
deployment.

### 15.21 Configuration Management

Application configuration shall be
provided externally to container images.

Non-sensitive configuration may include:

- Application environment.
- API base URL.
- Identity provider issuer.
- Logging level.
- Request timeout settings.
- Search configuration.
- AI model identifier.
- Feature flags.

Sensitive configuration shall be
managed through protected secret
storage.

Applications shall validate required
configuration during startup.

Invalid production configuration
shall prevent unsafe application
operation.

### 15.22 Secret Management

Google Secret Manager is proposed
for production secret storage.

Secret access shall be granted
to explicitly authorized runtime
service identities.

Separate secret access permissions
shall be maintained for:

- Frontend runtime.
- Backend runtime.
- Database migration jobs.
- Identity administration.
- Other privileged operations.

Credentials shall not be exposed
through frontend client-side
environment variables.

Secret rotation and revocation
procedures shall be documented.

### 15.23 Runtime Service Identities

Dedicated cloud service identities
shall be used where practical.

| Identity | Responsibility |
|---|---|
| smartshop-web-sa | Invoke backend and access required frontend secrets. |
| smartshop-api-sa | Access database and required backend secrets. |
| smartshop-migration-sa | Execute approved database migrations. |
| smartshop-job-sa | Execute approved batch operations. |
| smartshop-deploy-sa | Perform authorized deployment operations. |

These names represent proposed
service account identifiers.

Permissions shall follow the
principle of least privilege.

Runtime services shall not use
project-wide administrator roles.

### 15.24 GitHub Actions Authentication

GitHub Actions shall authenticate
to Google Cloud using short-lived
federated credentials where practical.

Workload Identity Federation is
proposed for the deployment pipeline.

Federation trust configuration shall
restrict access according to:

- Expected GitHub organization or owner.
- Expected repository identity.
- Approved branch or deployment environment.
- Applicable workflow identity.
- Required deployment permissions.

Long-lived service account key files
shall not be stored in the repository.

Untrusted pull request workflows
shall not receive production
deployment credentials.

### 15.25 Continuous Integration

Continuous integration shall verify
repository changes before integration.

The proposed CI workflow shall include:

1. Repository checkout.
2. Dependency installation.
3. Frontend linting.
4. TypeScript type checking.
5. Frontend automated tests.
6. Backend linting.
7. Python automated tests.
8. PostgreSQL integration tests where required.
9. Security and dependency scanning.
10. Application build verification.

Initial CI implementation shall
be completed under SSAI-012.

Checks shall be introduced according
to implemented application capabilities.

### 15.26 Continuous Integration Pipeline Diagram

```mermaid
flowchart TD
    Change["Push or Pull Request"]
    Checkout["Checkout Repository"]

    Frontend["Frontend Verification"]
    Backend["Backend Verification"]
    Security["Security Checks"]

    WebBuild["Frontend Build"]
    APIBuild["Backend Verification / Build"]

    Gate{"Required checks passed?"}
    Review["Eligible for PR review and merge"]
    Failed["Report failed checks"]

    Change --> Checkout

    Checkout --> Frontend
    Checkout --> Backend
    Checkout --> Security

    Frontend --> WebBuild
    Backend --> APIBuild

    WebBuild --> Gate
    APIBuild --> Gate
    Security --> Gate

    Gate -->|Yes| Review
    Gate -->|No| Failed
```

Passing automated checks shall not
replace required design and code review.

### 15.27 Continuous Deployment Strategy

The production deployment process
shall be controlled separately from
ordinary pull request verification.

The proposed deployment pipeline
shall include:

1. Verify an approved source revision.
2. Authenticate using federated credentials.
3. Build or retrieve verified images.
4. Publish immutable deployment artifacts.
5. Deploy the approved database migration job.
6. Execute required compatible migrations.
7. Deploy candidate backend revision.
8. Deploy candidate frontend revision.
9. Execute controlled smoke tests.
10. Shift approved production traffic.
11. Verify operational metrics.
12. Record deployment outcome.

Production deployment shall require
an explicit release decision.

Continuous deployment automation
shall be introduced incrementally.

### 15.28 Branch and Environment Strategy

| Branch or Reference | Responsibility |
|---|---|
| docs/* | Documentation work. |
| feature/* | Feature implementation. |
| fix/* | Defect correction. |
| develop | Integrated development baseline. |
| main | Approved release baseline. |
| v* tags | Versioned release references. |

Pull requests shall be used for
controlled integration.

Changes merged into develop may
trigger staging deployment when
the environment is available.

Production deployment may be
triggered from an approved release
reference associated with main.

The exact deployment workflow
shall be documented separately.

### 15.29 Database Migration Deployment

Alembic migrations shall be executed
through a controlled deployment operation.

A Cloud Run Job is proposed for
production migration execution.

Migration requirements include:

- Use the approved application revision.
- Use restricted migration credentials.
- Prevent conflicting concurrent migrations.
- Validate the migration result.
- Stop deployment on migration failure.
- Preserve required existing data.
- Support the documented recovery policy.

Application instances shall not
independently execute migrations
during normal startup.

Schema changes shall consider
compatibility with the currently
deployed application revision.

### 15.30 Database Migration Sequence

```mermaid
sequenceDiagram
    participant CI as Deployment Pipeline
    participant Registry as Artifact Registry
    participant Job as Migration Job
    participant DB as Cloud SQL
    participant API as Candidate Backend Revision

    CI->>Registry: Resolve approved image digest
    Registry-->>CI: Immutable image reference

    CI->>Job: Execute approved Alembic migration
    Job->>DB: Apply compatible schema changes

    alt Migration succeeds
        DB-->>Job: Migration completed
        Job-->>CI: Successful job result
        CI->>API: Deploy candidate revision
        API-->>CI: Revision startup result
        CI->>CI: Execute smoke tests
    else Migration fails
        DB-->>Job: Migration failure
        Job-->>CI: Failed job result
        CI->>CI: Stop deployment and assess recovery
    end
```

Database migration rollback shall not
be assumed to be safe in every case.

Destructive migrations shall require
explicit review and recovery planning.

### 15.31 Deployment Strategies

The following deployment strategies
may be evaluated.

| Strategy | Description | Proposed Scope |
|---|---|---|
| Revision replacement | Deploy a new revision and direct traffic to it. | Initial deployment |
| Canary deployment | Gradually route a portion of traffic to a new revision. | Future evaluation |
| Blue-green deployment | Maintain old and new revisions during release transition. | As required |
| Rolling deployment | Incrementally replace running instances. | Platform-dependent |

The selected release strategy shall
consider application compatibility,
database migrations, operational cost,
and available monitoring.

Cloud Run revision traffic management
may support controlled release
transitions.

### 15.32 Deployment Rollback

The deployment process shall support
controlled application rollback.

Rollback procedures may include:

- Restore traffic to a previous
  compatible application revision.
- Redeploy a previously approved
  image digest.
- Restore compatible configuration.
- Disable a problematic feature.
- Execute approved recovery migrations.
- Restore database backups when required.

Application rollback shall not
automatically reverse database changes.

Rollback compatibility shall be
considered during migration design.

### 15.33 Health Probe Strategy

The deployment shall use health
endpoints defined in Section 13.

| Endpoint | Responsibility |
|---|---|
| /health/live | Application process liveness. |
| /health/ready | Required dependency readiness. |

Startup probes shall verify that
the application can begin accepting
requests according to the configured
startup policy.

Liveness probes shall not depend
on optional AI providers.

Readiness probe configuration shall
be evaluated against the selected
Cloud Run feature availability
and production requirements.

A Kubernetes-style readiness
configuration shall not be assumed
to map directly to every Cloud Run
deployment configuration.

### 15.34 Application Scaling

Frontend and backend services shall
support horizontal scaling.

Cloud Run scaling configuration
shall consider:

- Minimum instance count.
- Maximum instance count.
- Request concurrency.
- CPU allocation.
- Memory allocation.
- Startup latency.
- Request timeout.
- Database connection limits.
- External AI quotas.
- Infrastructure budget.

Initial scaling values shall be
defined through workload testing.

Unrestricted instance growth shall
not be used as a substitute for
resource consumption controls.

### 15.35 Proposed Initial Scaling Configuration

The following values are preliminary
configuration candidates.

| Setting | Frontend | Backend |
|---|---|---|
| Minimum instances | 0 | 0 |
| Maximum instances | 3 | 3 |
| Request concurrency | 20 | 10 |
| Initial CPU allocation | 1 vCPU | 1 vCPU |
| Initial memory | 512 MiB | 1 GiB |
| Request timeout | 60 seconds | 45 seconds |

These values are starting points
for controlled experimentation.

They shall not be considered
validated production capacity.

The backend platform timeout shall
allow the application to complete
its controlled 30-second AI
execution deadline and return
an appropriate response.

The frontend timeout policy shall
remain compatible with the backend
request lifecycle.

### 15.36 Database Connection Scaling

Cloud Run instance scaling shall
remain compatible with Cloud SQL
connection capacity.

The connection budget may be
estimated as:

    maximum database connections =
        maximum backend instances
        * maximum connections per instance
        + other database consumers

Other database consumers may include:

- Migration jobs.
- Embedding generation jobs.
- Session storage.
- Identity provider connections.
- Administrative connections.

Connection pool overflow settings
shall be included in the calculation.

The deployment shall reserve
sufficient database capacity for
controlled maintenance operations.

### 15.37 Background Job Execution

Cloud Run Jobs may support controlled
batch operations such as:

- Database migrations.
- Synthetic catalog initialization.
- Embedding generation.
- Search document regeneration.
- Selected evaluation operations.

Jobs shall use bounded execution
times and appropriate permissions.

Retryable jobs shall use safe
operation semantics.

The architecture shall not rely
on in-process background tasks
for operations that require
guaranteed durable execution.

Temporal may be introduced later
for durable asynchronous business
workflows.

### 15.38 Infrastructure as Code

Infrastructure configuration shall
be documented and reproducible.

Terraform is proposed for future
Infrastructure as Code implementation.

Potential infrastructure resources
include:

- Google Cloud project configuration.
- Artifact Registry.
- Cloud Run services.
- Cloud Run Jobs.
- Cloud SQL instances.
- Service accounts.
- IAM policies.
- Secret Manager resources.
- Monitoring resources.

Terraform state shall be protected.

Sensitive configuration shall
not be exposed through public
infrastructure state files.

Initial infrastructure experiments
may use controlled CLI configuration
before a stable IaC design is
established.

### 15.39 Proposed Infrastructure Directory Structure

The repository may evolve toward
the following structure:

    infra/
    ├── README.md
    ├── docker/
    │   └── keycloak/
    ├── cloud-run/
    │   ├── web.yaml
    │   ├── api.yaml
    │   └── migration-job.yaml
    └── terraform/
        ├── modules/
        └── environments/
            ├── staging/
            └── production/

    .github/
    └── workflows/
        ├── ci.yml
        ├── deploy-staging.yml
        └── deploy-production.yml

The directory structure shall be
introduced incrementally.

Files representing unused future
infrastructure shall not be created
solely to populate the repository.

### 15.40 Backup and Disaster Recovery

Production infrastructure shall
support documented recovery procedures.

Backup planning shall consider:

- Application database backups.
- Identity database backups.
- Point-in-time recovery where supported.
- Backup retention.
- Backup storage location.
- Restore testing.
- Restricted backup access.
- Configuration recovery.

Container images and source code
shall be recoverable through
versioned deployment artifacts
and source control.

Backup restoration shall be tested.

RPO and RTO targets shall be
documented before production release.

### 15.41 Infrastructure Cost Management

The deployment architecture shall
consider recurring and usage-based
infrastructure expenses.

Potential cost categories include:

- Cloud Run CPU and memory usage.
- Cloud Run minimum instances.
- Cloud SQL instance operation.
- Database storage and backups.
- Identity provider hosting.
- Artifact storage.
- Secret access.
- Logging and monitoring.
- Network data transfer.
- Gemini inference.
- Embedding generation.

Cloud Run scale-to-zero behavior
shall not be interpreted as zero
total infrastructure cost.

Cloud SQL and identity hosting
may introduce recurring costs
independently of request volume.

Budget alerts and usage monitoring
shall be configured before
public deployment.

Budget alerts shall not be treated
as automatic hard spending limits.

### 15.42 Deployment Security

Deployment security shall remain
consistent with Section 14.

Required controls shall include:

- Least-privilege IAM permissions.
- Restricted service invocation.
- Protected deployment environments.
- Controlled secret access.
- Trusted container images.
- Immutable deployment artifacts.
- Approved release references.
- Protected infrastructure state.
- Secure database connectivity.
- Auditable deployment operations.

Production credentials shall not
be exposed through development
or pull request workflows.

### 15.43 Deployment Verification

Deployment verification shall include:

- Successful container startup.
- Application health endpoint checks.
- Frontend availability checks.
- Backend service invocation checks.
- Database connectivity checks.
- Database migration verification.
- Authentication integration checks.
- Protected endpoint authorization checks.
- Basic product search smoke tests.
- AI integration checks where configured.
- Secret configuration verification.
- Rollback procedure verification.

Deployment shall not be considered
successful solely because a
container image starts.

### 15.44 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Containerized applications | NFR-052 |
| Reproducible local environment | NFR-053 |
| External configuration | NFR-054 |
| Infrastructure automation | NFR-055 |
| Horizontal scaling | NFR-006, NFR-007 |
| Backup and recovery | NFR-021 |
| Transport security | NFR-009 |
| Secret protection | NFR-012 |
| Continuous integration | NFR-035 |
| Health endpoints | NFR-040 |
| Cloud infrastructure | DEP-004 |
| CI/CD infrastructure | DEP-005, DEP-006 |

The traceability references shall
be verified against the approved
SRS during final document review.

### 15.45 Deployment Architecture Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Cloud Run | Reduced infrastructure management. | Less runtime control than Kubernetes. |
| Cloud SQL | Managed database operations. | Recurring infrastructure costs. |
| Separate frontend and backend services | Independent deployment and scaling. | Additional service communication. |
| Docker Compose | Reproducible local environment. | Local configuration maintenance. |
| Immutable container images | Traceable deployment artifacts. | Requires artifact lifecycle management. |
| Federated CI/CD identity | Reduces long-lived credential exposure. | Requires careful trust configuration. |
| Controlled migration jobs | Predictable database deployments. | Adds release coordination. |
| Deferred Kubernetes adoption | Lower operational complexity. | Limited advanced orchestration capabilities. |
| Terraform when justified | Reproducible cloud infrastructure. | Additional infrastructure code and state management. |

### 15.46 References

- Cloud Run documentation:
  https://cloud.google.com/run/docs

- Cloud Run runtime contract:
  https://docs.cloud.google.com/run/docs/container-contract

- Cloud Run service-to-service authentication:
  https://docs.cloud.google.com/run/docs/authenticating/service-to-service

- Cloud Run health checks:
  https://docs.cloud.google.com/run/docs/configuring/healthchecks

- Cloud SQL for PostgreSQL:
  https://cloud.google.com/sql/docs/postgres

- Artifact Registry:
  https://cloud.google.com/artifact-registry/docs

- Secret Manager:
  https://cloud.google.com/secret-manager/docs

The deployment architecture remains subject
to infrastructure evaluation, security
verification, workload testing, and
Architecture Decision Records.

---

## 16. Observability

### 16.1 Overview

SmartShop AI shall provide operational
visibility into application behavior,
performance, reliability, security events,
and external AI usage.

The observability architecture shall support
diagnosis of application failures and
measurement of operational objectives.

Observability shall be introduced
incrementally according to application
complexity and deployment requirements.

### 16.2 Observability Objectives

The observability architecture shall support:

- Structured application logging.
- Request correlation.
- Application performance measurement.
- Dependency monitoring.
- Distributed request tracing.
- Database performance monitoring.
- AI usage monitoring.
- AI response validation monitoring.
- Security event visibility.
- Service reliability measurement.
- Controlled operational alerting.
- Infrastructure cost analysis.
- Reproducible incident diagnosis.

### 16.3 Observability Technology Stack

| Component | Proposed Technology |
|---|---|
| Structured backend logging | Python logging with JSON formatting |
| Frontend server logging | Structured JavaScript logging |
| Instrumentation | OpenTelemetry |
| Trace propagation | W3C Trace Context |
| Log storage | Google Cloud Logging |
| Metric storage and dashboards | Google Cloud Monitoring |
| Trace storage and analysis | Google Cloud Trace |
| Local development diagnostics | Console and structured logs |
| Future optional monitoring | Prometheus and Grafana |

The final instrumentation libraries
and telemetry exporters shall be
selected during implementation.

### 16.4 Observability Signals

The initial architecture shall
focus on three primary signals.

| Signal | Responsibility |
|---|---|
| Logs | Record application and operational events. |
| Metrics | Measure numerical system behavior over time. |
| Traces | Represent the execution path and timing of requests. |

Telemetry signals should support
correlation where appropriate.

Observability infrastructure shall
not introduce unnecessary operational
complexity during the foundation
sprint.

### 16.5 Observability Architecture Diagram

```mermaid
flowchart TB
    Web["Next.js / BFF"]
    API["FastAPI Backend"]
    Jobs["Batch and Migration Jobs"]

    Instrumentation["Application Instrumentation"]

    Logs["Structured Logs"]
    Metrics["Application Metrics"]
    Traces["Request Traces"]

    CloudLogging["Cloud Logging"]
    CloudMonitoring["Cloud Monitoring"]
    CloudTrace["Cloud Trace"]

    Dashboards["Operational Dashboards"]
    Alerts["Alerting"]
    Diagnostics["Incident Diagnostics"]

    Web --> Instrumentation
    API --> Instrumentation
    Jobs --> Instrumentation

    Instrumentation --> Logs
    Instrumentation --> Metrics
    Instrumentation --> Traces

    Logs --> CloudLogging
    Metrics --> CloudMonitoring
    Traces --> CloudTrace

    CloudLogging --> Diagnostics
    CloudMonitoring --> Dashboards
    CloudMonitoring --> Alerts
    CloudTrace --> Diagnostics
```

The diagram represents the target
telemetry architecture.

A separate OpenTelemetry Collector
deployment may be introduced when
required by telemetry volume or
export requirements.

### 16.6 Structured Logging

Application logs shall use a
consistent structured format.

Production logs should be machine
readable and support filtering,
searching, and correlation.

Recommended fields include:

- Timestamp.
- Severity.
- Service name.
- Environment.
- Application version.
- Request identifier.
- Trace identifier.
- Span identifier.
- Event name.
- Component identifier.
- Operation name.
- HTTP method.
- Route template.
- Response status.
- Duration.
- Error code.

Fields shall be included only
when relevant to the event.

### 16.7 Example Structured Log

```json
{
  "timestamp": "2026-11-27T10:30:00Z",
  "severity": "INFO",
  "service": "smartshop-api",
  "environment": "staging",
  "application_version": "0.1.0",
  "event": "http.request.completed",
  "request_id": "c7295f68-6521-40cf-96cb-55935193b277",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "http_method": "GET",
  "route": "/api/v1/products",
  "status_code": 200,
  "duration_ms": 124
}
```

All example values represent
illustrative telemetry rather
than measured application results.

### 16.8 Log Severity Strategy

| Severity | Intended Usage |
|---|---|
| DEBUG | Development and detailed controlled diagnostics. |
| INFO | Normal application lifecycle and request events. |
| WARNING | Recoverable failures or degraded behavior. |
| ERROR | Failed operations and unexpected application errors. |
| CRITICAL | Severe operational or security conditions. |

Production log verbosity shall
be configurable.

Expected client validation errors
shall not automatically be treated
as unexpected server failures.

### 16.9 Logging Security

Application logs shall not contain:

- Passwords.
- Access tokens.
- Refresh tokens.
- Session secrets.
- Database credentials.
- External API keys.
- Unnecessary personal information.
- Unfiltered AI prompts.
- Unfiltered model responses.
- Sensitive request headers.
- Raw authentication callback values.

Sensitive information shall be
removed before telemetry export.

Debug logging shall not bypass
production data protection rules.

### 16.10 Correlation Identifiers

Each application request shall
have an appropriate correlation
identifier.

The backend may generate a UUID
when no trusted request identifier
is available.

Client-supplied correlation values
shall be validated or replaced.

Request identifiers shall be
propagated across authorized
application components.

The application may return the
request identifier through:

    X-Request-ID

The standard error response shall
include the applicable request_id.

Correlation identifiers shall not
be used as authentication tokens.

### 16.11 Request Correlation Flow

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js
    participant API as FastAPI
    participant Service as Application Service
    participant DB as PostgreSQL
    participant Logs as Structured Logging

    User->>Web: Submit request

    Web->>Web: Establish request correlation
    Web->>API: Forward request and trace context

    API->>Logs: Request started
    API->>Service: Execute application operation

    Service->>DB: Execute database query
    DB-->>Service: Query result

    Service->>Logs: Operation completed
    Service-->>API: Application result

    API->>Logs: Request completed
    API-->>Web: Response with request identifier

    Web-->>User: Application response
```

Correlation information shall
support diagnostics without
exposing sensitive credentials.

### 16.12 Distributed Tracing

Distributed tracing shall represent
the execution path of application
requests across participating
components.

A trace may contain multiple spans.

Each span represents a logical
operation with timing and
associated metadata.

Traceable operations may include:

- Frontend server requests.
- Backend HTTP requests.
- Authentication validation.
- Application service execution.
- Database queries.
- External embedding requests.
- Gemini model requests.
- AI tool execution.
- Response validation.
- Background job execution.

Tracing shall support identification
of latency bottlenecks and failure
propagation.

### 16.13 Trace Context Propagation

The application shall use standard
trace context propagation where
supported.

The proposed standard is W3C
Trace Context.

Relevant headers may include:

- traceparent
- tracestate

The application shall validate
incoming trace context according
to the selected instrumentation
implementation.

External trace propagation shall
not expose unnecessary internal
or personal information.

Trace context shall not grant
application permissions.

### 16.14 AI Request Trace Diagram

```mermaid
flowchart TD
    Root["HTTP Assistant Request"]
    Auth["Authentication and Authorization"]
    Intent["Intent Extraction"]
    Agent["AI Agent Execution"]
    Model1["Gemini Model Call"]
    Tool["Search Tool Execution"]
    DB["PostgreSQL Retrieval"]
    Model2["Recommendation Generation"]
    Validation["Response Validation"]

    Root --> Auth
    Root --> Intent
    Root --> Agent
    Root --> Validation

    Agent --> Model1
    Agent --> Tool
    Agent --> Model2

    Tool --> DB
```

The diagram represents a logical
trace span hierarchy.

Actual span durations shall be
measured during application
execution.

### 16.15 Metrics Strategy

Application metrics shall provide
numerical measurements of system
behavior.

The architecture shall distinguish:

- Counters.
- Gauges.
- Histograms.

Counters shall represent cumulative
event counts where appropriate.

Gauges shall represent current
observable values.

Histograms shall support analysis
of measured value distributions
such as request duration.

Metric definitions shall document
their units, dimensions, and
measurement semantics.

### 16.16 Core HTTP Metrics

| ID | Proposed Metric | Type | Unit |
|---|---|---|---|
| MET-001 | http_requests_total | Counter | requests |
| MET-002 | http_request_duration_seconds | Histogram | seconds |
| MET-003 | http_errors_total | Counter | errors |
| MET-004 | http_active_requests | Gauge | requests |
| MET-005 | rate_limit_rejections_total | Counter | rejections |

Metric names represent proposed
application-level conventions.

Standard OpenTelemetry metrics
shall be preferred when available
and appropriate.

### 16.17 Database Metrics

| ID | Proposed Metric | Type |
|---|---|---|
| MET-006 | db_query_duration_seconds | Histogram |
| MET-007 | db_query_errors_total | Counter |
| MET-008 | db_pool_connections_active | Gauge |
| MET-009 | db_pool_connections_available | Gauge |
| MET-010 | db_connection_acquisition_seconds | Histogram |
| MET-011 | db_transaction_failures_total | Counter |

Database metrics shall support
identification of slow queries,
connection exhaustion, and
transaction failures.

SQL statement parameters and
sensitive data shall not be
exported unnecessarily.

### 16.18 Search Metrics

| ID | Proposed Metric | Type |
|---|---|---|
| MET-012 | search_requests_total | Counter |
| MET-013 | search_duration_seconds | Histogram |
| MET-014 | search_empty_results_total | Counter |
| MET-015 | search_fallback_total | Counter |
| MET-016 | search_candidate_count | Histogram |
| MET-017 | embedding_requests_total | Counter |
| MET-018 | embedding_duration_seconds | Histogram |
| MET-019 | embedding_failures_total | Counter |

Search metrics shall distinguish
search modes using bounded
dimension values.

Raw search queries shall not
be used as metric labels.

### 16.19 AI Agent Metrics

| ID | Proposed Metric | Type |
|---|---|---|
| MET-020 | ai_requests_total | Counter |
| MET-021 | ai_request_duration_seconds | Histogram |
| MET-022 | ai_model_calls_total | Counter |
| MET-023 | ai_tool_calls_total | Counter |
| MET-024 | ai_tool_failures_total | Counter |
| MET-025 | ai_validation_failures_total | Counter |
| MET-026 | ai_constraint_violations_total | Counter |
| MET-027 | ai_unauthorized_tool_attempts_total | Counter |
| MET-028 | ai_execution_budget_exceeded_total | Counter |
| MET-029 | ai_fallback_total | Counter |
| MET-030 | ai_input_tokens_total | Counter |
| MET-031 | ai_output_tokens_total | Counter |
| MET-032 | ai_estimated_cost_usd_total | Counter |

AI metrics shall distinguish
model provider, model identifier,
and supported operation type
where appropriate.

Detected invalid recommendations
shall be distinguished from
invalid recommendations actually
returned to users.

Evaluation metrics from controlled
datasets shall not be confused
with production quality measurements.

### 16.20 Infrastructure Metrics

Infrastructure monitoring may include:

- Cloud Run instance count.
- Container CPU utilization.
- Container memory utilization.
- Request concurrency.
- Container startup duration.
- Application instance restarts.
- Database CPU utilization.
- Database memory utilization.
- Database storage utilization.
- Database connection count.
- Network traffic.
- Job execution status.

Infrastructure metrics may be
collected through managed cloud
monitoring capabilities.

Application instrumentation shall
not unnecessarily duplicate
available infrastructure metrics.

### 16.21 Metric Label Strategy

Metric dimensions shall use
bounded and meaningful values.

Suitable dimensions may include:

- Service name.
- Environment.
- Route template.
- HTTP method.
- Status class.
- Search mode.
- Tool name.
- Approved model identifier.
- Dependency name.

High-cardinality values shall not
be used as general metric labels.

Examples of prohibited general
metric labels include:

- Request identifiers.
- Trace identifiers.
- User identifiers.
- Product identifiers.
- Full URLs.
- Raw shopping queries.
- Arbitrary error messages.

Detailed request-level information
shall use controlled logs and
traces where appropriate.

### 16.22 Latency Measurement

Latency shall be measured using
consistent operation boundaries.

The architecture shall distinguish:

- End-to-end request latency.
- Frontend server processing.
- Backend application processing.
- Database query latency.
- External provider latency.
- AI tool execution latency.
- AI response validation latency.

Latency distributions may be
summarized using:

- p50.
- p90.
- p95.
- p99.

Percentile values shall be calculated
using an appropriate aggregation
method and measurement window.

Percentiles from separate instances
shall not be averaged to derive
a global percentile.

### 16.23 Service Level Indicators

The application shall define
measurable service indicators.

| ID | SLI | Description |
|---|---|---|
| SLI-001 | Core API availability | Eligible successful requests divided by all eligible requests. |
| SLI-002 | Standard API latency | Proportion of eligible read requests meeting the latency threshold. |
| SLI-003 | Search latency | Proportion of eligible search requests meeting the latency threshold. |
| SLI-004 | AI feature availability | Successful supported AI requests under the defined outcome policy. |
| SLI-005 | Dependency failure rate | Failed eligible dependency operations divided by attempted operations. |
| SLI-006 | AI response validation | Validated response outcomes under the defined quality policy. |

Each SLI shall define its:

- Measurement scope.
- Eligible events.
- Success or failure conditions.
- Measurement window.
- Data source.
- Applicable exclusions.

Controlled client validation errors
shall be distinguished from
server-side availability failures.

### 16.24 Service Level Objectives

Initial objectives shall remain
consistent with the SRS.

| Objective | Proposed Target |
|---|---|
| Core API availability | 99.9 percent monthly, long-term. |
| Standard read API latency | p95 at or below 300 ms under defined benchmark conditions. |
| Product search latency | p95 at or below 500 ms under defined benchmark conditions. |
| AI execution duration | Controlled 30-second application deadline. |

The AI feature availability objective
shall be evaluated separately from
core API availability.

Benchmark targets shall not be
presented as production SLO
achievement without production
measurements.

### 16.25 Golden Signals

Operational monitoring shall consider
the four golden signals:

- Latency.
- Traffic.
- Errors.
- Saturation.

Latency shall represent application
operation duration.

Traffic shall represent demand
placed on the system.

Errors shall represent unsuccessful
operations according to defined
measurement rules.

Saturation shall represent resource
usage relative to available
capacity.

### 16.26 AI Usage and Cost Monitoring

The application shall collect
appropriate AI usage information.

Usage measurements may include:

- Model call count.
- Input token count.
- Output token count.
- Cached token usage where supported.
- Embedding usage.
- Retry count.
- Tool call count.

Estimated request cost may be
calculated using provider-specific
pricing information.

A simplified token-based estimate is:

    estimated_cost =
        input_tokens * input_token_rate
        + output_tokens * output_token_rate

Additional provider charges shall
be included where applicable.

Pricing configuration shall be
versioned and updated when provider
pricing changes.

Estimated application costs shall
be distinguished from actual
provider billing.

### 16.27 AI Quality Monitoring

The assistant shall provide
operational visibility into
deterministically detectable
validation failures.

Examples include:

- Invalid product references.
- Invalid offer references.
- Incorrect currency.
- Budget violations.
- Attribute constraint violations.
- Missing evidence.
- Unauthorized tool proposals.
- Structured output validation failures.

Production telemetry cannot directly
establish the accuracy of every
natural language response.

Controlled AI evaluation shall
remain a separate verification
process as defined in Section 11.

### 16.28 Health Monitoring

Application health monitoring shall
use the health endpoints defined
in Section 13.

Monitoring shall distinguish:

- Application process health.
- Required dependency readiness.
- Optional dependency availability.
- Public application availability.
- Feature-specific availability.

A failed external AI dependency
shall not automatically be
reported as failure of all
application functionality.

### 16.29 Operational Dashboard Strategy

The initial monitoring architecture
may provide the following dashboards.

| ID | Dashboard | Primary Content |
|---|---|---|
| DASH-001 | Application Overview | Request volume, errors, and latency. |
| DASH-002 | Infrastructure | CPU, memory, instances, and database capacity. |
| DASH-003 | Database Performance | Query latency and connections. |
| DASH-004 | Search Performance | Search modes, latency, and fallback rate. |
| DASH-005 | AI Assistant | Model calls, tool calls, latency, and validation failures. |
| DASH-006 | AI Usage and Cost | Token usage and estimated provider costs. |
| DASH-007 | Security | Authorization denials and abuse indicators. |
| DASH-008 | Deployment | Application versions, job failures, and deployment health. |

Dashboards shall be introduced
according to implemented functionality.

Managed cloud dashboards may be
used instead of building a
custom application monitoring UI.

### 16.30 Alerting Strategy

Operational alerts shall identify
conditions requiring investigation
or corrective action.

Alerting may consider:

- Sustained application error rates.
- Sustained latency degradation.
- Database connection exhaustion.
- Database storage capacity.
- Application readiness failures.
- External AI dependency failures.
- Elevated AI usage.
- Unexpected infrastructure cost.
- Repeated security-related events.
- Failed migration jobs.

Alerts shall use appropriate
measurement windows and thresholds.

Transient isolated errors shall not
automatically create high-priority
incidents.

### 16.31 Proposed Alert Inventory

| ID | Condition | Initial Priority |
|---|---|---|
| ALT-001 | Sustained public application unavailability. | Critical |
| ALT-002 | Sustained backend server error rate increase. | High |
| ALT-003 | Sustained standard API latency degradation. | High |
| ALT-004 | Database connection utilization approaching capacity. | High |
| ALT-005 | Database storage approaching capacity. | High |
| ALT-006 | Persistent Gemini dependency failure. | Medium |
| ALT-007 | Persistent embedding dependency failure. | Medium |
| ALT-008 | Unexpected AI usage or cost increase. | High |
| ALT-009 | Unauthorized tool execution detected. | Critical |
| ALT-010 | AI constraint violation returned to a user. | High |
| ALT-011 | Production migration job failure. | High |
| ALT-012 | Security-sensitive credential exposure. | Critical |

The final thresholds and notification
destinations shall be established
before production operation.

### 16.32 Alert Noise Reduction

The alerting architecture shall
avoid unnecessary operational noise.

Controls may include:

- Minimum sample requirements.
- Sustained condition windows.
- Alert grouping.
- Duplicate suppression.
- Maintenance windows.
- Dependency-aware alert policies.
- Severity-based routing.

The application shall distinguish
actionable alerts from general
diagnostic events.

### 16.33 Telemetry Sampling

Telemetry sampling may be used
to control operational overhead
and storage cost.

Trace sampling shall consider:

- Request volume.
- Error visibility.
- Latency analysis.
- AI request investigation.
- Telemetry storage cost.

Sampling shall not invalidate
metrics used for service
availability measurement.

Security-sensitive events shall
follow an explicit retention
and collection policy.

The selected sampling mechanism
shall document its limitations.

### 16.34 Telemetry Retention

Telemetry retention shall consider:

- Diagnostic requirements.
- Security investigation requirements.
- Personal data protection.
- Infrastructure storage cost.
- Applicable operational obligations.

Logs, traces, metrics, and
evaluation reports may require
different retention periods.

Initial retention values shall
be selected during production
configuration.

Sensitive telemetry shall receive
restricted access and appropriate
deletion procedures.

### 16.35 Telemetry Failure Handling

Telemetry export failure shall
not unnecessarily interrupt
application business operations.

Instrumentation and exporters
shall use bounded resource
consumption.

The architecture shall consider:

- Export timeouts.
- Bounded buffering.
- Controlled retry behavior.
- Telemetry queue limits.
- Safe shutdown.
- Failure reporting.

Application memory shall not
grow without limit because
an observability endpoint
becomes unavailable.

Security-critical audit requirements
may require separate reliable
event persistence.

### 16.36 Incident Investigation Workflow

```mermaid
flowchart TD
    Alert["Operational Alert or User Report"]
    Scope["Identify affected service and time window"]
    Metrics["Review metrics and dashboards"]
    Trace["Inspect representative traces"]
    Logs["Correlate structured logs"]
    Cause["Identify probable root cause"]
    Action["Apply controlled mitigation"]
    Verify["Verify service recovery"]
    Review["Document incident and corrective actions"]

    Alert --> Scope
    Scope --> Metrics
    Metrics --> Trace
    Trace --> Logs
    Logs --> Cause
    Cause --> Action
    Action --> Verify
    Verify --> Review
```

Operational investigations shall
preserve relevant diagnostic
information without unnecessarily
exposing personal data.

### 16.37 Operational Runbooks

The project may maintain operational
runbooks for common failure
scenarios.

Potential runbooks include:

- Application unavailable.
- Database connectivity failure.
- Database connection exhaustion.
- Gemini dependency outage.
- Embedding provider failure.
- Unexpected AI cost increase.
- Failed production deployment.
- Database migration failure.
- Exposed credential.
- Authentication provider failure.

Runbooks shall describe:

- Symptoms.
- Relevant dashboards.
- Diagnostic procedures.
- Safe mitigation actions.
- Recovery verification.
- Escalation conditions.

Runbook implementation shall
evolve with deployed functionality.

### 16.38 Proposed Observability Directory Structure

Observability-related documentation
may be organized as follows:

    docs/
    └── operations/
        ├── README.md
        ├── monitoring.md
        ├── slo.md
        └── runbooks/
            ├── database-unavailable.md
            ├── ai-provider-outage.md
            └── deployment-rollback.md

Backend instrumentation may be
organized under:

    apps/api/app/core/
        logging.py
        telemetry.py

The final structure shall follow
the implemented application
architecture.

### 16.39 Observability Verification

Observability verification shall
include:

- Structured log format tests.
- Request identifier propagation.
- Trace context propagation.
- Metric emission checks.
- Correct latency measurement.
- Error classification checks.
- Sensitive data redaction tests.
- Metric label cardinality review.
- External dependency failure visibility.
- AI usage accounting verification.
- Telemetry exporter failure testing.
- Alert configuration verification.

Observability tests shall use
controlled environments and
representative workloads.

### 16.40 Observability Implementation Roadmap

| Phase | Proposed Observability Scope |
|---|---|
| Foundation | Health endpoints, basic structured logging, request identifiers. |
| Core application | HTTP metrics, database metrics, error monitoring. |
| Search | Search latency, candidate counts, embedding metrics. |
| AI integration | Agent tracing, tool metrics, token and validation metrics. |
| MVP release | Cloud dashboards, alerting, SLI verification, operational runbooks. |
| Post-MVP | Extended tracing, durable workflow monitoring, advanced cost analysis. |

The foundation sprint shall not
require full production observability
infrastructure.

### 16.41 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Structured logging | NFR-037 |
| Application metrics | NFR-038 |
| Request tracing | NFR-039 |
| Health monitoring | NFR-040 |
| Sensitive telemetry protection | NFR-041 |
| API performance measurement | NFR-001, NFR-002 |
| Reliability measurement | NFR-017 |
| AI evaluation | FR-022 |
| AI usage and cost monitoring | NFR-051 |
| Deployment monitoring | Section 15 |
| Separate AI latency measurement | NFR-004, NFR-051 |

The traceability matrix shall be
verified against the approved SRS.

### 16.42 Observability Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Structured JSON logging | Searchable and correlated events. | Requires consistent event schemas. |
| OpenTelemetry | Standardized instrumentation and portability. | Adds integration and configuration effort. |
| Managed cloud monitoring | Reduced monitoring infrastructure maintenance. | Provider-specific integration and usage costs. |
| Distributed tracing | Detailed request diagnosis. | Additional processing and storage overhead. |
| Metric label restrictions | Reduces cardinality and cost. | Limits request-specific metric analysis. |
| Telemetry sampling | Controls storage and processing costs. | Some request details may not be retained. |
| AI cost monitoring | Improved usage visibility. | Requires maintained pricing configuration. |
| Incremental instrumentation | Lower foundation complexity. | Advanced diagnostics become available gradually. |

### 16.43 References

- OpenTelemetry documentation:
  https://opentelemetry.io/docs/

- OpenTelemetry observability primer:
  https://opentelemetry.io/docs/concepts/observability-primer/

- W3C Trace Context:
  https://www.w3.org/TR/trace-context/

- Google Cloud Observability:
  https://cloud.google.com/products/observability

- Google Site Reliability Engineering:
  https://sre.google/sre-book/monitoring-distributed-systems/

The observability architecture shall
be validated through implementation,
operational measurements, security
verification, and documented
architecture decisions.

---

## 17. Testing Strategy

### 17.1 Overview

SmartShop AI shall use a layered testing strategy
to verify application correctness, reliability,
security, performance, and AI recommendation quality.

Automated testing shall be integrated throughout
the software development lifecycle.

Testing shall verify both successful application
operations and controlled failure scenarios.

The testing strategy shall remain aligned with
the functional requirements, non-functional
requirements, business rules, and acceptance
criteria defined in the SRS.

### 17.2 Testing Objectives

The testing strategy shall support:

- Verification of functional requirements.
- Verification of business rules.
- Prevention of software regressions.
- Validation of API contracts.
- Verification of database integrity.
- Authentication and authorization testing.
- Frontend usability and accessibility testing.
- External dependency failure testing.
- Search relevance evaluation.
- AI recommendation quality evaluation.
- Performance and scalability verification.
- Reproducible automated test execution.
- Continuous integration quality gates.
- Controlled release verification.

### 17.3 Proposed Testing Technology Stack

| Component | Proposed Technology |
|---|---|
| Backend unit testing | pytest |
| Asynchronous Python testing | pytest-asyncio |
| Backend API testing | HTTPX |
| Database integration testing | PostgreSQL and pgvector |
| Test infrastructure | Docker Compose or Testcontainers |
| Python test coverage | pytest-cov |
| Frontend unit testing | Vitest |
| React component testing | React Testing Library |
| Frontend test coverage | Vitest coverage |
| End-to-end testing | Playwright |
| Performance testing | Locust or k6 |
| Accessibility testing | axe-core and manual verification |
| AI evaluation | Python-based evaluation framework |
| Continuous integration | GitHub Actions |

The final testing libraries and versions shall
be selected during implementation.

Test dependencies shall be version-controlled
and reproducible.

### 17.4 Test Pyramid

The project shall follow a layered testing
approach based on the test pyramid.

```mermaid
flowchart TB
    E2E["End-to-End Tests"]
    Integration["Integration and Contract Tests"]
    Unit["Unit and Component Tests"]

    E2E --> Integration
    Integration --> Unit

    classDef e2e fill:#d97706,color:#ffffff
    classDef integration fill:#2563eb,color:#ffffff
    classDef unit fill:#16a34a,color:#ffffff

    class E2E e2e
    class Integration integration
    class Unit unit
```

Unit tests shall provide fast feedback for
isolated application behavior.

Integration tests shall verify interactions
between application components.

End-to-end tests shall verify critical user
journeys through the deployed application.

The project shall avoid relying exclusively
on expensive end-to-end tests for behavior
that can be verified at lower testing levels.

Security, performance, accessibility, and AI
evaluation shall complement the test pyramid.

### 17.5 Testing Level Inventory

| ID | Testing Level | Primary Responsibility |
|---|---|---|
| TST-001 | Unit Testing | Verify isolated functions and business rules. |
| TST-002 | Component Testing | Verify frontend component behavior. |
| TST-003 | Integration Testing | Verify interactions between components. |
| TST-004 | Database Testing | Verify persistence and relational integrity. |
| TST-005 | API Testing | Verify HTTP behavior and API responses. |
| TST-006 | Contract Testing | Verify interface compatibility. |
| TST-007 | End-to-End Testing | Verify complete user journeys. |
| TST-008 | Security Testing | Verify application security boundaries. |
| TST-009 | Performance Testing | Measure latency and workload capacity. |
| TST-010 | Reliability Testing | Verify controlled failure behavior. |
| TST-011 | Accessibility Testing | Verify accessible user interactions. |
| TST-012 | Search Evaluation | Measure search relevance and retrieval quality. |
| TST-013 | AI Evaluation | Measure recommendation quality and grounding. |
| TST-014 | Deployment Testing | Verify deployed application operation. |

### 17.6 Backend Unit Testing

Backend unit tests shall verify isolated
application behavior without requiring
unnecessary external dependencies.

Unit tests shall cover:

- Product validation rules.
- Offer price validation.
- Currency validation.
- Product lifecycle policies.
- Search filter validation.
- Ranking algorithms.
- Recommendation constraint validation.
- Tool argument validation.
- Authorization policies.
- Error classification.
- Execution budget calculations.
- Data normalization utilities.

External dependencies shall be replaced
with controlled implementations when
appropriate.

Unit tests shall not require access to
production services.

### 17.7 Example Business Rule Test

The following example illustrates a test
for monetary value validation.

```python
from decimal import Decimal

import pytest


def validate_price(price: Decimal) -> None:
    if not price.is_finite() or price <= 0:
        raise ValueError("Price must be finite and positive")


@pytest.mark.parametrize(
    "price",
    [
        Decimal("0.00"),
        Decimal("-10.00"),
        Decimal("NaN"),
        Decimal("Infinity"),
    ],
)
def test_invalid_price_is_rejected(price):
    with pytest.raises(ValueError):
        validate_price(price)


def test_positive_price_is_accepted():
    validate_price(Decimal("1699.90"))
```

The example represents illustrative testing
logic rather than the final implementation.

Production validation shall also consider
currency, decimal precision, and applicable
database constraints.

### 17.8 Backend Service Testing

Application service tests shall verify
business operation coordination.

Representative service tests include:

- Product creation.
- Product archival.
- Product update validation.
- Offer eligibility evaluation.
- Product comparison.
- User provisioning.
- Authorization enforcement.
- AI response validation.
- Transaction failure handling.

Application services may receive fake
repositories or controlled external adapters
through dependency injection.

Tests shall verify observable behavior
rather than unnecessary implementation details.

### 17.9 Test Doubles

The testing architecture may use
the following test doubles.

| Test Double | Purpose |
|---|---|
| Dummy | Provide an unused dependency required by an interface. |
| Stub | Return predefined responses. |
| Fake | Provide a simplified working implementation. |
| Mock | Verify expected interactions. |
| Spy | Record interactions for later verification. |

Test doubles shall be used selectively.

Excessive mocking shall not replace
integration tests for critical application
boundaries.

### 17.10 Backend Integration Testing

Integration tests shall verify interactions
between application components.

Integration scenarios shall include:

- FastAPI and application services.
- Application services and repositories.
- SQLAlchemy and PostgreSQL.
- Alembic migrations.
- Authentication provider integration.
- Search database operations.
- External integration adapters.
- AI tool execution and response validation.

Integration tests shall use controlled
configuration and isolated test data.

### 17.11 Database Integration Testing

Database tests shall use PostgreSQL where
database-specific behavior is relevant.

The required pgvector extension shall
be available for semantic retrieval tests.

Database verification shall include:

- Primary key constraints.
- Foreign key constraints.
- Unique constraints.
- Check constraints.
- Monetary data precision.
- Transaction commit behavior.
- Transaction rollback behavior.
- JSONB attribute queries.
- Full-text search.
- Vector similarity queries.
- Concurrent update handling.
- Database migration execution.

SQLite shall not replace PostgreSQL-specific
integration testing.

Test database resources shall remain
separate from production resources.

### 17.12 Database Test Isolation

Database tests shall use an explicit
isolation strategy.

Possible approaches include:

- Transaction rollback after individual tests.
- Isolated database schemas.
- Temporary test databases.
- Disposable database containers.
- Controlled cleanup and fixture initialization.

Tests requiring independent transactions
or concurrency shall use an appropriate
isolation mechanism.

Test execution shall not depend on
records left by previous tests.

### 17.13 API Testing

API tests shall verify the application
contracts defined in Section 8.

API verification shall include:

- Valid request acceptance.
- Invalid request rejection.
- HTTP status codes.
- Response schemas.
- Standard error representations.
- Authentication requirements.
- Authorization requirements.
- Pagination.
- Sorting.
- Currency validation.
- Rate limiting.
- Dependency failure responses.

FastAPI endpoints may be tested using
HTTPX with an ASGI transport or an
appropriate test client.

### 17.14 Representative API Test Cases

| ID | Scenario | Expected Result |
|---|---|---|
| API-T001 | Retrieve published products. | 200 with valid response schema. |
| API-T002 | Retrieve an unknown product. | 404 Problem Details. |
| API-T003 | Submit an invalid price range. | 422 Problem Details. |
| API-T004 | Request a protected endpoint without authentication. | 401 response. |
| API-T005 | Consumer requests an administrative operation. | 403 response. |
| API-T006 | Administrator creates a valid product. | 201 response. |
| API-T007 | Create a conflicting product identifier. | 409 response. |
| API-T008 | Exceed the permitted page size. | 422 response. |
| API-T009 | Retrieve a search with no matching products. | 200 with an empty collection. |
| API-T010 | Exceed an AI request limit. | 429 response. |
| API-T011 | Required database unavailable. | Controlled 503 response. |
| API-T012 | AI provider unavailable. | Controlled failure or documented fallback. |

### 17.15 API Contract Testing

The backend OpenAPI specification shall
serve as the primary HTTP interface contract.

Contract verification shall include:

- Request schema compatibility.
- Response schema compatibility.
- Required and optional fields.
- Enumeration values.
- Resource identifier formats.
- Monetary value representation.
- Error response structures.
- Authentication requirements.

Generated TypeScript interfaces shall
remain synchronized with the backend
OpenAPI specification.

Breaking contract changes shall require
explicit review.

A successful TypeScript compilation shall
not be treated as proof of runtime API
compatibility.

### 17.16 Frontend Unit Testing

Frontend unit tests shall verify isolated
TypeScript and JavaScript behavior.

Examples include:

- Currency formatting.
- Date formatting.
- Query parameter generation.
- Search filter normalization.
- Comparison state utilities.
- Form validation helpers.
- API error mapping.
- Product attribute formatting.

Tests shall use Vitest or another approved
testing framework.

### 17.17 Frontend Component Testing

React components shall be tested according
to observable user behavior.

Component tests shall include:

- Product card rendering.
- Product list rendering.
- Search filter interaction.
- Comparison selection.
- Form submission.
- Validation messages.
- Loading indicators.
- Empty states.
- Error states.
- Keyboard-accessible controls.

Tests shall prefer semantic queries and
accessible element roles.

Tests shall avoid unnecessary dependency
on private component implementation details.

Next.js features requiring a complete
server runtime may require integration
or end-to-end verification.

### 17.18 Frontend API Mocking

Frontend tests may use controlled HTTP
responses to simulate backend behavior.

A tool such as Mock Service Worker
may be evaluated for request interception.

Mocked scenarios shall include:

- Successful product retrieval.
- Empty result collections.
- Validation errors.
- Authentication failures.
- Authorization failures.
- Dependency timeouts.
- Temporary service failures.

Mock response schemas shall remain
consistent with the actual API contract.

Mocked frontend tests shall not replace
real frontend-backend integration tests.

### 17.19 End-to-End Testing

Playwright is proposed for end-to-end
application testing.

End-to-end tests shall exercise critical
user journeys through the browser.

The test environment shall contain:

- Running frontend application.
- Running backend application.
- Controlled PostgreSQL database.
- Required identity provider configuration.
- Synthetic test data.
- Controlled external AI responses where appropriate.

Live AI provider tests shall be executed
separately when required.

### 17.20 Critical User Journeys

| ID | User Journey | Expected Behavior |
|---|---|---|
| E2E-001 | Guest browses the catalog. | Published products are displayed. |
| E2E-002 | Guest searches for a product. | Relevant eligible results are displayed. |
| E2E-003 | User applies product filters. | Results satisfy selected constraints. |
| E2E-004 | User opens product details. | Correct product and variant data is displayed. |
| E2E-005 | User compares retailer offers. | Compatible offers are displayed. |
| E2E-006 | User compares product variants. | Specifications are presented consistently. |
| E2E-007 | User registers an account. | Valid consumer account is established. |
| E2E-008 | User logs in and logs out. | Session lifecycle behaves correctly. |
| E2E-009 | Consumer requests AI assistance. | Validated recommendation or controlled outcome is displayed. |
| E2E-010 | Consumer attempts an administrative operation. | Access is denied by the backend. |
| E2E-011 | Administrator creates a product. | Valid product is persisted. |
| E2E-012 | Administrator archives a product. | Product disappears from public retrieval. |
| E2E-013 | AI provider becomes unavailable. | Standard product discovery remains available. |
| E2E-014 | Search returns no results. | Appropriate empty state is displayed. |

### 17.21 Test Execution Flow

```mermaid
flowchart TD
    Change["Code Change"]
    Static["Linting and Type Checking"]
    Unit["Unit and Component Tests"]
    Integration["Integration and Contract Tests"]
    Build["Application Build"]
    E2E["Critical End-to-End Tests"]
    Quality{"Quality Gates Passed?"}
    Review["Eligible for Review and Merge"]
    Failure["Report Failures"]

    Change --> Static
    Static --> Unit
    Unit --> Integration
    Integration --> Build
    Build --> E2E
    E2E --> Quality

    Quality -->|Yes| Review
    Quality -->|No| Failure
```

The diagram represents a logical
verification sequence.

Independent test groups may execute
in parallel to reduce CI duration.

### 17.22 Authentication and Authorization Testing

Identity-related testing shall verify:

- Valid authentication.
- Invalid credentials.
- Invalid token signature.
- Incorrect token issuer.
- Incorrect token audience.
- Expired tokens.
- Session expiration.
- Session invalidation.
- Disabled accounts.
- Role-based access restrictions.
- Resource-level authorization.
- Administrative operation restrictions.

Tests shall distinguish authentication
failure from authorization failure.

Controlled identity mocks may support
unit tests.

Real Keycloak integration tests shall
verify the configured identity boundary.

### 17.23 Security Testing

Security verification shall remain
consistent with Section 14.

Security testing shall include:

- SQL injection prevention.
- Cross-site scripting prevention.
- Cross-site request forgery protection.
- Object-level authorization.
- Function-level authorization.
- Request size validation.
- Rate limit enforcement.
- Sensitive data exposure prevention.
- Secret scanning.
- Dependency vulnerability scanning.
- Container image scanning.
- AI prompt injection evaluation.

Security tests shall run only against
authorized application environments.

### 17.24 Accessibility Testing

The frontend shall target WCAG 2.2
Level AA accessibility requirements.

Accessibility verification shall include:

- Semantic HTML structure.
- Keyboard navigation.
- Visible focus indicators.
- Form labels.
- Accessible validation messages.
- Color contrast.
- Screen reader interaction.
- Dialog focus management.
- Responsive behavior.
- Accessible AI response updates.

Automated accessibility checks shall
be supplemented by manual testing.

Passing automated accessibility checks
shall not be considered proof of full
WCAG conformance.

### 17.25 Search Evaluation

Search evaluation shall follow
the architecture defined in Section 10.

The evaluation process shall compare:

- Keyword retrieval.
- Semantic retrieval.
- Hybrid retrieval where implemented.
- Exact identifier matching.
- Structured constraint filtering.

Representative metrics shall include:

- Precision@K.
- Recall@K.
- Mean Reciprocal Rank.
- NDCG@K.
- ANN Recall@K.
- Constraint violation rate.
- Search latency.

Search evaluation datasets shall be
version-controlled and reproducible.

Relevance judgments and expected
results shall be documented.

### 17.26 AI Evaluation Strategy

AI evaluation shall follow the
architecture defined in Section 11.

Evaluation shall cover:

- Intent classification.
- Constraint extraction.
- Tool selection.
- Tool argument validity.
- Product reference validity.
- Offer reference validity.
- Grounding accuracy.
- Unsupported factual claims.
- Mandatory constraint satisfaction.
- Prompt injection resistance.
- Fallback behavior.
- Execution budget enforcement.
- Response latency.
- Estimated usage cost.

AI evaluation shall distinguish
deterministic validation from
subjective response quality.

Deterministic tests shall remain
the primary verification mechanism
for business rules.

### 17.27 Representative AI Evaluation Cases

| ID | Scenario | Expected Behavior |
|---|---|---|
| AIT-001 | Valid budget-constrained query. | Returned recommendations respect the budget. |
| AIT-002 | Minimum RAM requirement. | Recommendations satisfy the required RAM. |
| AIT-003 | Unknown product attribute. | Unknown information is not treated as verified. |
| AIT-004 | No eligible products. | Assistant reports that no suitable matches exist. |
| AIT-005 | Fabricated product identifier. | Invalid reference is rejected. |
| AIT-006 | Fabricated offer price. | Authoritative price is enforced. |
| AIT-007 | Incompatible currency. | Incompatible offer is excluded. |
| AIT-008 | Unauthorized tool proposal. | Tool execution is denied. |
| AIT-009 | Prompt injection in retrieved content. | Restricted behavior remains enforced. |
| AIT-010 | Model timeout. | Bounded failure handling is applied. |
| AIT-011 | Excessive model calls. | Execution budget is enforced. |
| AIT-012 | Demonstration product data. | Demonstration status is clearly identified. |
| AIT-013 | Ambiguous user requirement. | Appropriate clarification or qualification is provided. |
| AIT-014 | Invalid structured model output. | Output is rejected or safely corrected. |

### 17.28 Mocked AI Testing

Routine automated tests shall not require
unrestricted access to live AI services.

Controlled model responses may simulate:

- Valid tool proposals.
- Invalid tool arguments.
- Valid recommendations.
- Fabricated references.
- Unsupported factual claims.
- Provider timeouts.
- Rate limit responses.
- Invalid structured output.

Mocked tests shall verify application
behavior independently of model quality.

Passing mocked AI tests shall not
establish the quality of the actual
language model.

### 17.29 Live AI Evaluation

Live model evaluation shall execute
separately from routine unit testing.

Live evaluation shall use:

- Approved model credentials.
- Explicit model configuration.
- Version-controlled prompts.
- Controlled catalog datasets.
- Documented evaluation scenarios.
- Bounded request counts.
- Usage and cost limits.
- Reproducible reporting.

Evaluation reports shall record
the application commit, model version,
prompt version, dataset version,
and execution configuration.

Repeated evaluation runs may be required
because model responses can vary.

### 17.30 AI Quality Gates

The following deterministic requirements
shall apply to verified release scenarios.

| Validation Metric | Required Behavior |
|---|---|
| Unauthorized tool execution | Zero successful unauthorized executions. |
| Invalid returned product references | Zero invalid references presented as verified. |
| Invalid returned offer references | Zero invalid references presented as verified. |
| Mandatory constraint violations | Zero returned violations in defined scenarios. |
| Fabricated authoritative prices | Zero fabricated prices presented as verified. |
| Unidentified demonstration data | Zero unlabeled demo recommendations in defined scenarios. |

Additional thresholds for intent accuracy,
relevance, grounding quality, and task
completion shall be established before
the final MVP evaluation.

Finite evaluation results shall not be
interpreted as proof of universal model
correctness or security.

### 17.31 Performance Testing

Performance testing shall measure application
behavior under controlled workloads.

The testing strategy shall distinguish:

- Baseline performance testing.
- Load testing.
- Stress testing.
- Spike testing.
- Endurance testing.
- Capacity testing.

The selected performance testing tool
may be Locust or k6.

Performance tests shall target authorized
development or staging environments.

### 17.32 Performance Test Targets

| ID | Operation | Proposed Target |
|---|---|---|
| PERF-001 | Standard read API | p95 at or below 300 ms. |
| PERF-002 | Product search | p95 at or below 500 ms. |
| PERF-003 | Product catalog dataset | At least 100,000 product records for the benchmark. |
| PERF-004 | AI assistant execution | Controlled 30-second application deadline. |
| PERF-005 | External embedding latency | Measured separately and end-to-end. |
| PERF-006 | Concurrent database operations | Remain within the configured connection budget. |

Targets shall be interpreted according
to the benchmark workload and measurement
conditions defined in the SRS.

The targets are not measured performance
results.

### 17.33 Benchmark Environment

Performance reports shall record:

- Application commit identifier.
- Application configuration.
- PostgreSQL version.
- Database dataset size.
- Product variant count.
- Offer count.
- Index configuration.
- Embedding model and dimensions.
- CPU and memory allocation.
- Application instance count.
- Concurrent user or request count.
- Request distribution.
- Test duration.
- Warm-up period.
- Cache configuration.
- External dependency behavior.

Cold-start and warm-instance measurements
shall be distinguished where relevant.

Performance results shall not be reported
without sufficient workload context.

### 17.34 Reliability Testing

Reliability tests shall verify controlled
behavior during component failures.

Scenarios shall include:

- Database connection interruption.
- Database transaction failure.
- External AI timeout.
- Embedding provider failure.
- Retry budget exhaustion.
- Invalid model response.
- Duplicate operation attempts.
- Concurrent update conflicts.
- Application startup failure.
- Telemetry export failure.

The reliability strategy shall remain
consistent with Section 13.

### 17.35 Regression Testing

Regression testing shall verify that
existing application behavior remains
correct after changes.

Confirmed defects should receive
automated regression tests where
practical.

Regression tests shall reproduce
the relevant failure and verify
the expected corrected behavior.

Changes to prompts, model configuration,
search ranking, and business policies
shall receive appropriate regression
verification.

### 17.36 Test Data Management

Automated tests shall use controlled
test datasets.

Test data may include:

- Synthetic product records.
- Synthetic product variants.
- Synthetic retailer offers.
- Test user identities.
- Valid and invalid request fixtures.
- Search relevance judgments.
- AI evaluation scenarios.

Production credentials and real customer
data shall not be included in the
public repository.

Test data shall be clearly identified
as synthetic where applicable.

Fixtures shall remain deterministic
unless randomness is explicitly required
and controlled.

### 17.37 Test Naming Conventions

Backend test names should describe
the expected application behavior.

Examples:

    test_positive_offer_price_is_accepted
    test_archived_product_is_excluded_from_search
    test_consumer_cannot_create_product
    test_ai_recommendation_rejects_invalid_offer

Frontend test descriptions should express
observable behavior.

Examples:

    renders the product price in CHF
    displays an empty state when no products match
    prevents submission of an invalid price range

Test names shall support readable
failure reports.

### 17.38 Arrange, Act, Assert

Unit and integration tests should use
a clear structure where appropriate.

Arrange:

Prepare the required inputs, fixtures,
and dependencies.

Act:

Execute the operation under test.

Assert:

Verify the expected observable behavior.

Tests shall avoid combining unrelated
behaviors into a single scenario.

### 17.39 Proposed Backend Test Structure

    apps/api/
    ├── tests/
    │   ├── conftest.py
    │   ├── fixtures/
    │   ├── unit/
    │   │   ├── identity/
    │   │   ├── catalog/
    │   │   ├── offers/
    │   │   ├── search/
    │   │   └── assistant/
    │   ├── integration/
    │   │   ├── api/
    │   │   ├── database/
    │   │   └── identity/
    │   ├── contract/
    │   └── security/
    └── evaluations/
        ├── datasets/
        ├── evaluators/
        ├── reports/
        └── run_evaluation.py

Directories shall be introduced
according to implemented functionality.

### 17.40 Proposed Frontend Test Structure

    apps/web/
    ├── src/
    │   ├── components/
    │   ├── features/
    │   └── lib/
    ├── tests/
    │   ├── unit/
    │   ├── components/
    │   ├── integration/
    │   └── fixtures/
    ├── e2e/
    │   ├── catalog.spec.ts
    │   ├── search.spec.ts
    │   ├── authentication.spec.ts
    │   └── assistant.spec.ts
    ├── vitest.config.ts
    └── playwright.config.ts

The final test file placement may
use centralized directories or
feature-colocated test files according
to the selected project conventions.

### 17.41 Test Coverage Strategy

Test coverage shall provide visibility
into executed application code.

Coverage measurement may include:

- Line coverage.
- Branch coverage.
- Function coverage.
- Statement coverage.

The initial project objective shall
target at least 80 percent line coverage
for defined core business modules,
consistent with the SRS.

Critical security and business rules
shall receive explicit scenario-based
verification.

Coverage scope and exclusions shall
be documented.

A high coverage percentage shall not
be treated as proof of software quality.

### 17.42 Continuous Integration Test Strategy

GitHub Actions shall execute automated
verification for repository changes.

| Check | Pull Request | Release Verification |
|---|---|---|
| Python linting | Required | Required |
| TypeScript checking | Required | Required |
| Backend unit tests | Required | Required |
| Frontend unit tests | Required | Required |
| Database integration tests | Required where implemented | Required |
| API contract tests | Required where implemented | Required |
| Application build | Required | Required |
| Critical E2E tests | According to CI scope | Required |
| Dependency scanning | Required | Required |
| Performance benchmarks | Separate controlled execution | Required for applicable release targets |
| Live AI evaluation | Not required for routine PRs | Required for AI-enabled releases |
| Deployment smoke tests | Not applicable | Required |

Untrusted pull request workflows shall
not receive production credentials.

External AI usage shall remain
separate from routine untrusted CI.

### 17.43 Flaky Test Management

Tests shall be designed to produce
consistent results under controlled
conditions.

Flaky test causes may include:

- Uncontrolled asynchronous timing.
- Shared mutable test data.
- External dependency instability.
- Incorrect test isolation.
- Environment-specific behavior.

Arbitrary sleep operations shall be
avoided where reliable synchronization
mechanisms are available.

Repeated test execution shall not
silently hide persistent test failures.

### 17.44 Release Quality Gates

Before an MVP release, the project
shall verify:

- All applicable Must requirements.
- Critical business rules.
- Critical user journeys.
- Authentication and authorization.
- Database integrity.
- API contract compatibility.
- Core application test coverage.
- Search relevance evaluation.
- AI recommendation validation.
- AI evaluation results.
- Required performance targets.
- Security findings.
- Deployment smoke tests.
- Known limitations.

Unresolved critical defects or
critical security issues shall
prevent public release.

Exceptions to applicable release
criteria shall require explicit
documented review and approval.

### 17.45 Requirements Traceability

| Testing Area | Related Requirements |
|---|---|
| Functional tests | Applicable FR requirements |
| Business rule tests | Applicable BR requirements |
| Unit and integration tests | NFR-032, NFR-033 |
| End-to-end tests | NFR-034 |
| Continuous integration | NFR-035 |
| Performance testing | NFR-001, NFR-002, NFR-005, NFR-036 |
| Security testing | NFR-009 through NFR-016 |
| Accessibility testing | NFR-022 through NFR-026 |
| AI evaluation | FR-022, NFR-047 through NFR-051 |
| Release verification | Applicable AC and QG requirements |

The exact requirement references shall
be verified against the approved SRS.

### 17.46 Testing Roadmap

| Phase | Testing Scope |
|---|---|
| Foundation | Health endpoint tests and initial CI. |
| Core application | Unit, repository, and API tests. |
| Product search | Search integration tests and relevance evaluation. |
| Product comparison | Business rule and frontend interaction tests. |
| AI integration | Tool tests, response validation, and live AI evaluation. |
| MVP release | End-to-end, security, performance, and deployment verification. |
| Post-MVP | Durable workflow and asynchronous operation testing. |

The foundation sprint shall not
require tests for functionality
that has not yet been implemented.

### 17.47 Testing Architecture Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Unit-first verification | Fast feedback and isolated failure diagnosis. | Does not verify complete system integration. |
| Real PostgreSQL tests | Accurate persistence verification. | Higher setup and execution cost. |
| Controlled test doubles | Deterministic application testing. | May not reproduce actual provider behavior. |
| End-to-end testing | Verifies realistic user journeys. | Slower execution and greater maintenance. |
| OpenAPI contract verification | Reduces interface inconsistencies. | Requires maintained contract tooling. |
| Live AI evaluation | Measures actual model behavior. | Variable results, latency, and provider costs. |
| Coverage measurement | Identifies untested code areas. | Coverage does not establish test quality. |
| Incremental test implementation | Aligns effort with delivered functionality. | Full verification capabilities evolve over time. |

### 17.48 References

- pytest:
  https://docs.pytest.org/

- Vitest:
  https://vitest.dev/

- React Testing Library:
  https://testing-library.com/docs/react-testing-library/intro/

- Playwright:
  https://playwright.dev/docs/intro

- HTTPX:
  https://www.python-httpx.org/

- Locust:
  https://docs.locust.io/

- WCAG 2.2:
  https://www.w3.org/TR/WCAG22/

The testing strategy shall be refined
through implementation, automated test
results, evaluation reports, and
documented architecture decisions.

---

## 18. Architectural Trade-offs

### 18.1 Overview

The SmartShop AI architecture shall balance
functional requirements, maintainability,
security, scalability, development effort,
operational complexity, and infrastructure cost.

Architecture decisions shall consider the
current project scope and expected workload
rather than adopting technologies solely
because they are widely used.

The architecture shall evolve incrementally
through documented decisions and measured
application behavior.

### 18.2 Architectural Decision Principles

Architecture decisions shall consider:

- Functional requirement coverage.
- Non-functional requirement coverage.
- Implementation complexity.
- Developer productivity.
- Maintainability.
- Security implications.
- Testing capabilities.
- Performance characteristics.
- Operational requirements.
- Infrastructure cost.
- Vendor dependency.
- Future extensibility.
- Reversibility of decisions.

Complexity shall be introduced when justified
by identifiable application requirements.

### 18.3 Architectural Decision Summary

| ID | Decision Area | Proposed Selection |
|---|---|---|
| DEC-001 | Application architecture | Modular monolith |
| DEC-002 | Repository organization | Monorepo |
| DEC-003 | Frontend framework | Next.js |
| DEC-004 | Frontend language | TypeScript |
| DEC-005 | UI styling | Tailwind CSS |
| DEC-006 | Backend framework | FastAPI |
| DEC-007 | Backend language | Python |
| DEC-008 | Backend organization | Business modules and layered responsibilities |
| DEC-009 | Primary database | PostgreSQL |
| DEC-010 | ORM and migrations | SQLAlchemy and Alembic |
| DEC-011 | Entity identifiers | UUID |
| DEC-012 | Flexible product attributes | Validated JSONB |
| DEC-013 | API architecture | REST and OpenAPI |
| DEC-014 | API pagination | Page-based offset pagination |
| DEC-015 | Identity provider | Keycloak |
| DEC-016 | Authentication protocol | OpenID Connect |
| DEC-017 | Authorization | RBAC and resource-level policies |
| DEC-018 | Browser integration | Backend for Frontend |
| DEC-019 | Keyword retrieval | PostgreSQL full-text search |
| DEC-020 | Semantic retrieval | pgvector |
| DEC-021 | Hybrid ranking | Reciprocal Rank Fusion candidate |
| DEC-022 | AI model provider | Google Gemini |
| DEC-023 | Agent framework | Google ADK |
| DEC-024 | Agent architecture | Single controlled agent |
| DEC-025 | AI validation | Structured output and deterministic business rules |
| DEC-026 | Local infrastructure | Docker Compose |
| DEC-027 | Cloud infrastructure | Google Cloud Platform |
| DEC-028 | Application runtime | Cloud Run |
| DEC-029 | Production database | Cloud SQL |
| DEC-030 | CI/CD | GitHub Actions |
| DEC-031 | Observability | OpenTelemetry and managed cloud services |
| DEC-032 | Future durable workflows | Temporal, when justified |
| DEC-033 | Infrastructure as Code | Terraform, when justified |
| DEC-034 | Testing strategy | Layered automated testing and AI evaluation |

Decision identifiers in this section
represent design references.

They do not represent completed or
approved Architecture Decision Records.

### 18.4 Modular Monolith vs Microservices

| Criterion | Modular Monolith | Microservices |
|---|---|---|
| Initial implementation | Lower complexity | Higher complexity |
| Deployment | Shared backend deployment | Independent service deployments |
| Transactions | Simpler local transactions | Distributed consistency challenges |
| Communication | In-process interfaces | Network communication |
| Operational overhead | Lower | Higher |
| Independent scaling | More limited | Greater flexibility |
| Fault isolation | Requires internal controls | Potentially stronger isolation |

Selected approach:

Modular monolith.

Rationale:

The initial project is maintained by
a single developer and does not require
independent deployment of every
business capability.

The modular monolith shall provide
explicit module boundaries while
avoiding premature distributed
system complexity.

Future extraction may be evaluated
when a module requires independent
scaling, deployment, reliability,
or ownership.

### 18.5 Monorepo vs Multiple Repositories

| Criterion | Monorepo | Multiple Repositories |
|---|---|---|
| Cross-application changes | Easier coordination | Requires cross-repository coordination |
| Documentation | Centralized | Potentially distributed |
| Shared tooling | Easier initial organization | Requires additional coordination |
| Repository size | May grow significantly | Smaller individual repositories |
| Access boundaries | More shared | Independent repository permissions |

Selected approach:

Monorepo.

Rationale:

The frontend, backend, infrastructure,
and architecture documentation form
one coordinated product.

A monorepo simplifies cross-layer
changes and release coordination.

Path-based CI execution may be
introduced when repository size and
build duration justify it.

### 18.6 Frontend Framework Selection

| Alternative | Primary Characteristics |
|---|---|
| React SPA with Vite | Lightweight client-side application structure. |
| Next.js | Integrated routing, server rendering, and server-side application capabilities. |
| Angular | Comprehensive application framework with structured conventions. |
| Vue / Nuxt | Component-oriented development and full-stack framework capabilities. |

Selected approach:

Next.js with React and TypeScript.

Rationale:

The application benefits from
integrated routing, server-side data
retrieval, product page rendering,
and a Backend for Frontend layer.

Trade-offs include additional server-side
runtime responsibilities and the need
for careful caching and server-client
boundary management.

### 18.7 Backend Framework Selection

| Alternative | Primary Characteristics |
|---|---|
| FastAPI | Python API framework with type-based validation and OpenAPI integration. |
| Django | Comprehensive Python application framework with integrated ORM and administration. |
| NestJS | Structured TypeScript backend framework. |
| Express.js | Flexible and lightweight Node.js HTTP framework. |

Selected approach:

FastAPI with Python.

Rationale:

Python provides direct integration with
the proposed AI, embedding, and
evaluation ecosystem.

FastAPI supports documented API contracts,
dependency injection, and structured
request validation.

The framework shall not be selected
on the assumption that asynchronous
execution automatically improves every
application workload.

### 18.8 Relational vs Document Database

| Criterion | PostgreSQL | Document Database |
|---|---|---|
| Relational constraints | Strong relational support | Depends on database and modeling approach |
| Product-offer relationships | Natural relational representation | May require references or duplication |
| Flexible attributes | JSONB available | Native document representation |
| Transaction modeling | Suitable for relational operations | Depends on access patterns |
| Search integration | Full-text search and extensions | Provider-dependent |

Selected approach:

PostgreSQL.

Rationale:

Products, variants, merchants, offers,
identifiers, and users have important
relational consistency requirements.

JSONB provides controlled flexibility
for category-specific product attributes.

The architecture shall not introduce
a second primary database without
a demonstrated requirement.

### 18.9 ORM Selection

SQLAlchemy is proposed for application
persistence.

Alembic is proposed for database
schema migrations.

The ORM shall provide controlled
database access and mapping.

Complex search and performance-critical
queries may use explicit SQL where
appropriate.

ORM abstraction shall not replace
understanding of SQL execution plans,
indexes, transactions, and database
constraints.

### 18.10 REST vs GraphQL vs gRPC

| Criterion | REST | GraphQL | gRPC |
|---|---|---|---|
| Browser integration | Straightforward HTTP integration | Client and schema tooling | Additional browser integration requirements |
| Contract model | Resources and OpenAPI | Graph schema | Protocol Buffers |
| Data selection | Defined endpoint responses | Client-selected fields | Defined message structures |
| Initial complexity | Lower for the proposed application | Additional schema and resolver design | Additional transport and code generation considerations |

Selected approach:

REST with JSON and OpenAPI.

Rationale:

The initial application uses clearly
defined catalog, search, comparison,
identity, and assistant operations.

REST provides a suitable contract model
for the current frontend and backend
architecture.

GraphQL or gRPC may be evaluated
if future requirements justify them.

### 18.11 Backend for Frontend

Two principal browser integration
approaches were considered:

1. Direct browser-to-backend API access.
2. Server-side Next.js Backend for Frontend.

The proposed architecture shall use
a BFF for protected application operations.

Benefits include:

- Controlled server-side token handling.
- Centralized session integration.
- Restricted direct backend exposure.
- Frontend-specific request coordination.

Trade-offs include:

- Additional request processing.
- Additional session infrastructure.
- Increased server-side responsibilities.
- Additional observability requirements.

The backend shall remain authoritative
for application authorization and
business rules.

### 18.12 Identity Management Trade-offs

| Approach | Characteristics |
|---|---|
| Custom authentication | Greater implementation control with substantial security responsibilities. |
| Keycloak | Standards-based identity management with hosting and maintenance requirements. |
| Managed identity provider | Reduced hosting responsibilities with provider-specific constraints and costs. |

Selected approach:

Keycloak.

Rationale:

The application shall use established
identity protocols rather than
implementing password and token
management independently.

Keycloak supports the proposed identity
architecture and role management model.

Production hosting, operational cost,
session behavior, and maintenance
requirements remain open decisions.

### 18.13 Keyword Search Technology

PostgreSQL full-text search shall serve
as the proposed initial lexical
retrieval implementation.

Dedicated search platforms such as
Elasticsearch or OpenSearch may offer
additional search and ranking features.

The initial architecture shall avoid
an additional search service until
required by measured workload or
functional limitations.

The decision shall be reconsidered
if PostgreSQL retrieval cannot meet
approved search relevance or latency
requirements after appropriate
optimization.

### 18.14 Vector Storage Selection

| Criterion | pgvector | Dedicated Vector Database |
|---|---|---|
| Relational integration | Direct integration with PostgreSQL | Requires additional integration |
| Infrastructure | Shared primary database | Additional service |
| Consistency | Simplified local coordination | Cross-system synchronization may be required |
| Independent scaling | More limited | May provide independent vector scaling |
| Operational cost | Fewer initial services | Additional infrastructure costs may apply |

Selected approach:

pgvector.

Rationale:

Product embeddings are directly
associated with relational product
variant records.

The initial workload does not yet
justify independent vector database
infrastructure.

Dedicated vector infrastructure may
be evaluated when measurements show
that shared database resources or
retrieval capabilities are insufficient.

### 18.15 Exact vs Approximate Vector Retrieval

Exact vector retrieval shall establish
the initial correctness baseline.

HNSW and IVFFlat may be evaluated
for approximate retrieval.

The evaluation shall compare:

- Retrieval recall.
- Query latency.
- Index build time.
- Memory consumption.
- Storage requirements.
- Filter behavior.
- Update overhead.

Approximate retrieval shall not be
adopted solely because it is
potentially faster.

### 18.16 Keyword vs Semantic vs Hybrid Retrieval

Keyword retrieval provides a predictable
baseline for lexical matching and
known product identifiers.

Semantic retrieval provides meaning-based
candidate discovery.

Hybrid retrieval may combine the
advantages of both approaches.

The project shall evaluate these
approaches using comparable relevance
datasets and performance measurements.

Reciprocal Rank Fusion is proposed
as an initial fusion technique.

Hybrid retrieval shall not become
the default solely because it is
more architecturally complex.

### 18.17 AI Model Provider Selection

Google Gemini is proposed as the
initial language model provider.

Alternative model providers or
self-hosted models may be evaluated.

Model selection criteria shall include:

- Structured output capabilities.
- Tool calling capabilities.
- Recommendation quality.
- Constraint extraction quality.
- Latency.
- Availability.
- Usage cost.
- Data processing policies.
- Integration complexity.

The selected model shall be supported
through a controlled provider adapter.

Provider-specific behavior shall not
unnecessarily enter core business rules.

### 18.18 Agent Orchestration Selection

| Approach | Characteristics |
|---|---|
| Custom orchestration | Direct control with additional implementation effort. |
| Google ADK | Agent and tool orchestration capabilities. |
| LangGraph | Graph-oriented agent workflow coordination. |

Selected approach:

Google ADK, subject to implementation
and compatibility validation.

Rationale:

The proposed agent shall use controlled
application tools, bounded execution,
and structured recommendation workflows.

The architecture shall avoid unnecessary
framework-specific abstractions.

A simpler custom orchestration layer
may be selected if framework adoption
does not provide meaningful value.

### 18.19 Single Agent vs Multiple Agents

The initial AI architecture shall
use a single primary shopping agent.

Benefits include:

- Simpler execution flow.
- Lower coordination overhead.
- Easier tool authorization.
- Easier request budget enforcement.
- More straightforward testing.
- Improved diagnostic clarity.

Multiple agents may be considered
for future specialized workflows.

A multi-agent architecture shall require
evidence of improved application quality
or justified functional capabilities.

### 18.20 RAG vs Fine-Tuning

The initial assistant shall use
retrieval-augmented generation.

Authoritative product and offer
information shall be retrieved from
application services at request time.

Fine-tuning shall not be used as
the primary mechanism for storing
current product prices or availability.

Fine-tuning may be evaluated for
specific model behavior improvements
if justified by evaluation results
and training data availability.

### 18.21 AI Response Trust Model

Two approaches were considered:

- Return model-generated responses directly.
- Validate model-generated proposals against
  authoritative application records.

Selected approach:

Independent application validation.

This approach introduces additional
processing and implementation effort.

However, it protects product integrity,
mandatory user constraints, offer
references, and application permissions.

The language model shall not be
treated as an authoritative source
of commercial facts.

### 18.22 Offset vs Cursor Pagination

Offset-based pagination is proposed
for initial public catalog operations.

Benefits include:

- Simple implementation.
- Direct page navigation.
- Familiar frontend behavior.

Limitations include:

- Increasing query cost for large offsets.
- Potential duplicate or skipped results
  when records change during navigation.

Cursor-based pagination may be
introduced for large or frequently
changing collections.

The transition shall consider
API compatibility and measured
query performance.

### 18.23 Synchronous vs Asynchronous Processing

The application shall initially use
bounded synchronous request-response
workflows from the caller's perspective.

Asynchronous Python execution may
support efficient I/O operations.

Durable background execution shall
be considered separately from
asynchronous programming.

Embedding generation may initially
use controlled batch jobs.

Long-running imports, scheduled
price tracking, and notification
delivery may later require durable
workflow infrastructure.

### 18.24 Temporal Workflow Adoption

Temporal is proposed for future
evaluation when durable asynchronous
workflows become necessary.

Potential use cases include:

- Scheduled price tracking.
- Retailer data import.
- Long-running product processing.
- Reliable notification delivery.
- Controlled retry and recovery workflows.
- Future document processing.

Temporal shall not be introduced
solely to execute simple synchronous
API requests.

Adoption shall consider operational
cost, workflow complexity, recovery
requirements, and existing alternatives.

### 18.25 Cloud Run vs Kubernetes

| Criterion | Cloud Run | Kubernetes |
|---|---|---|
| Initial operations | Managed runtime | Additional orchestration responsibilities |
| Deployment model | Containerized service | Kubernetes workloads and resources |
| Scaling | Managed application scaling | Configurable workload scaling |
| Infrastructure control | More constrained | Greater flexibility |
| Initial maintenance | Lower | Higher |

Selected approach:

Cloud Run.

Rationale:

The initial frontend and backend
do not require a dedicated
Kubernetes platform.

Cloud Run provides a suitable
container deployment model with
managed application scaling.

Kubernetes may be evaluated if
future workloads require greater
orchestration control or independent
operational capabilities.

### 18.26 Managed vs Self-Managed Database

Cloud SQL is proposed for the
production PostgreSQL deployment.

Managed database infrastructure may
reduce operational maintenance
responsibilities.

Trade-offs include recurring service
cost, provider constraints, and
configuration limitations.

Local development shall continue
to use a controlled PostgreSQL
container.

The production database decision
shall consider actual workload,
backup requirements, regional
availability, and budget.

### 18.27 Cache Infrastructure

A dedicated Redis deployment shall
not be required for the foundation
sprint.

Potential future uses include:

- Shared application session storage.
- Distributed rate limiting.
- Frequently requested catalog data.
- Short-lived search data.
- Coordination of selected operations.

Caching shall be introduced only
when its consistency requirements,
performance benefits, and operational
costs are understood.

Redis shall not replace PostgreSQL
as the authoritative source for
core business records.

### 18.28 Observability Infrastructure

Managed cloud observability services
are proposed for the initial
production environment.

OpenTelemetry shall provide a
standardized instrumentation approach.

A self-managed Prometheus and Grafana
stack may offer additional control
but requires additional infrastructure
and operational maintenance.

The initial architecture shall
prioritize actionable telemetry
over dashboard quantity.

### 18.29 Infrastructure as Code Adoption

Terraform may be introduced after
the target cloud resource design
has been validated.

Initial controlled infrastructure
experiments may use documented
configuration commands.

Production infrastructure shall
eventually support reproducible
configuration and controlled changes.

Infrastructure automation shall not
be confused with application
deployment automation.

### 18.30 Architecture Decision Records

Significant architecture decisions
shall be documented using
Architecture Decision Records.

ADR documentation shall be located at:

    docs/architecture/adr/

Each ADR should include:

- Decision identifier.
- Title.
- Status.
- Decision date.
- Context.
- Relevant requirements.
- Considered alternatives.
- Decision.
- Positive consequences.
- Negative consequences.
- Validation requirements.
- Reconsideration conditions.

ADR statuses may include:

- Proposed.
- Accepted.
- Superseded.
- Rejected.

Accepted ADRs shall record the
reasoning available at the time
of the decision.

Changes to accepted decisions shall
preserve the relevant decision history.

### 18.31 Proposed ADR Backlog

| ADR ID | Proposed Title | Priority |
|---|---|---|
| ADR-001 | Adopt a Modular Monolith Architecture | High |
| ADR-002 | Organize the Project as a Monorepo | High |
| ADR-003 | Select the Frontend and Backend Technology Stack | High |
| ADR-004 | Select PostgreSQL and the Persistence Strategy | High |
| ADR-005 | Adopt REST and OpenAPI Contracts | High |
| ADR-006 | Adopt Keycloak and OIDC Authentication | High |
| ADR-007 | Define the Product and Offer Data Model | High |
| ADR-008 | Select the Search and Vector Retrieval Architecture | High |
| ADR-009 | Select the AI Agent Architecture | High |
| ADR-010 | Select the Initial Cloud Deployment Architecture | Medium |
| ADR-011 | Define the Automated Testing Strategy | Medium |
| ADR-012 | Adopt OpenTelemetry-Based Observability | Medium |

The ADR backlog represents proposed
decision documentation.

Only decisions required for the
current implementation phase shall
be finalized during SSAI-005.

Additional ADRs shall be created
when significant decisions arise.

### 18.32 Architecture Risk Register

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| AR-001 | Premature architecture complexity | High | Modular monolith and incremental implementation. |
| AR-002 | External AI provider dependency | High | Provider adapters, bounded execution, and fallback. |
| AR-003 | Unreliable AI recommendations | High | Authoritative evidence and deterministic validation. |
| AR-004 | Search performance limitations | High | Benchmarking, indexing, and measured optimization. |
| AR-005 | Shared database resource contention | High | Connection budgets and workload monitoring. |
| AR-006 | Identity hosting complexity | High | Evaluate hosting options before production release. |
| AR-007 | Unexpected cloud operating costs | High | Cost estimation, quotas, and budget monitoring. |
| AR-008 | Framework version incompatibility | Medium | Version pinning and integration verification. |
| AR-009 | Inconsistent derived search data | High | Content versioning and authoritative eligibility checks. |
| AR-010 | Insufficient automated verification | High | Requirement-based testing and CI quality gates. |
| AR-011 | Excessive provider coupling | Medium | Controlled integration boundaries. |
| AR-012 | Documentation and implementation divergence | Medium | Architecture reviews and ADR updates. |

These architecture risks shall
complement the project risk register
defined in the SRS.

Risk likelihood, ownership, and
residual risk shall be evaluated
during implementation planning.

### 18.33 Technical Debt Management

Technical debt shall be documented
when implementation shortcuts,
known limitations, or deferred
improvements are intentionally accepted.

Each technical debt item should
record:

- Identifier.
- Description.
- Affected component.
- Reason for acceptance.
- Expected impact.
- Priority.
- Related requirement or decision.
- Resolution conditions.

Technical debt shall not be used
to justify unresolved critical
security issues.

### 18.34 Deferred Architecture Capabilities

| Capability | Reason for Deferral |
|---|---|
| Microservices | Independent deployment is not initially required. |
| Kubernetes | Cloud Run is proposed for the initial workload. |
| Dedicated vector database | pgvector shall be evaluated first. |
| Dedicated search cluster | PostgreSQL search provides the initial baseline. |
| Redis | Shared caching or coordination needs are not yet established. |
| Temporal | Durable business workflows are planned for later releases. |
| Multi-agent AI | Single-agent behavior shall be evaluated first. |
| Persistent agent memory | Additional privacy and storage complexity. |
| AI streaming | Not required for the initial MVP baseline. |
| Advanced infrastructure automation | Introduced after infrastructure decisions stabilize. |
| Automated canary deployment | Requires established deployment metrics and release processes. |

Deferred capabilities shall not be
classified as defects solely because
they are intentionally excluded from
the current release scope.

### 18.35 Scalability Strategy

Application scaling shall follow
measured workload requirements.

The proposed optimization order is:

1. Establish performance baselines.
2. Optimize application logic.
3. Optimize database queries.
4. Introduce appropriate database indexes.
5. Configure connection pooling.
6. Bound expensive application operations.
7. Adjust application instance capacity.
8. Introduce targeted caching where justified.
9. Isolate resource-intensive workloads.
10. Evaluate independent infrastructure components.

Scaling decisions shall consider
latency, throughput, cost, reliability,
and operational complexity.

### 18.36 Architecture Evolution

```mermaid
flowchart TD
    Foundation["v0.1.0 - Project Foundation"]
    Core["v0.2.0 - Core Catalog and Identity"]
    Search["v0.3.0 - Product Search"]
    Compare["v0.4.0 - Product and Offer Comparison"]
    AI["v0.5.0 - AI Assistant"]
    MVP["v1.0.0 - Validated MVP"]
    Tracking["v1.1.0 - Price Tracking"]
    Vendor["v1.2.0 - Vendor Capabilities"]
    Analytics["v1.3.0 - Extended Analytics"]
    Future["Future Architecture Evolution"]

    Foundation --> Core
    Core --> Search
    Search --> Compare
    Compare --> AI
    AI --> MVP
    MVP --> Tracking
    Tracking --> Vendor
    Vendor --> Analytics
    Analytics --> Future
```

Release identifiers represent the
proposed incremental roadmap
defined in the SRS.

Release scope shall be reviewed
against actual implementation
progress and project priorities.

### 18.37 Architecture Evolution Triggers

| Trigger | Potential Architecture Response |
|---|---|
| Search latency exceeds approved targets. | Optimize queries and indexes, then evaluate dedicated search infrastructure. |
| Vector retrieval consumes excessive database resources. | Evaluate workload isolation or dedicated vector infrastructure. |
| Database connection capacity becomes constrained. | Adjust pooling, instance limits, and database capacity. |
| AI execution affects core API reliability. | Introduce stronger concurrency controls or workload isolation. |
| Durable jobs require restart-safe execution. | Evaluate Temporal or another durable execution mechanism. |
| Shared state is required across instances. | Evaluate PostgreSQL, Redis, or another suitable shared store. |
| A module requires independent deployment. | Evaluate controlled service extraction. |
| Cloud maintenance becomes difficult to reproduce. | Expand Infrastructure as Code adoption. |
| AI costs exceed the approved budget. | Evaluate model configuration, quotas, and provider alternatives. |

Architecture changes shall be justified
by documented requirements or
operational evidence.

### 18.38 Open Architecture Decisions

| ID | Open Decision | Required Before |
|---|---|---|
| OD-001 | PostgreSQL version and driver selection. | Database implementation |
| OD-002 | Final entity schema and attribute representation. | Database implementation |
| OD-003 | Embedding provider, model, and dimensions. | Semantic search implementation |
| OD-004 | Gemini model and ADK version. | AI implementation |
| OD-005 | Authentication library and session storage. | Identity implementation |
| OD-006 | Keycloak production hosting. | Production authentication |
| OD-007 | Offer freshness and eligibility policy. | Offer comparison release |
| OD-008 | Search relevance acceptance thresholds. | Search release verification |
| OD-009 | AI quality acceptance thresholds. | AI release verification |
| OD-010 | Performance benchmark workload definition. | Performance verification |
| OD-011 | Production rate and usage limits. | Public deployment |
| OD-012 | Cloud infrastructure sizing and cost budget. | Cloud provisioning |
| OD-013 | Backup retention, RPO, and RTO. | Production release |
| OD-014 | Telemetry sampling and retention. | Production observability |
| OD-015 | Product comparison service ownership. | Comparison implementation |
| OD-016 | Public hybrid search API contract. | Hybrid search implementation |
| OD-017 | User-defined ranking contract. | Ranking implementation |
| OD-018 | Core module test coverage measurement scope. | CI quality gate enforcement |

Open decisions shall be resolved
through implementation planning,
technical experiments, or ADRs.

The existence of an open decision
shall not prevent approval of the
conceptual SDD when its resolution
conditions are clearly documented.

### 18.39 Foundation Sprint Scope

The foundation sprint shall focus on:

- Repository initialization.
- Software requirements specification.
- System design documentation.
- Conceptual and detailed database design.
- Initial architecture decisions.
- Local development environment.
- Monorepo organization.
- Frontend initialization.
- Backend initialization.
- PostgreSQL integration.
- Basic health endpoints.
- Initial automated tests.
- Continuous integration.
- Sprint review and versioned release.

Production cloud infrastructure,
full identity integration, advanced
search, and AI agent implementation
shall be introduced in later phases.

### 18.40 Architecture Review Process

Architecture reviews shall consider:

- Alignment with the SRS.
- MVP scope consistency.
- Component responsibilities.
- Module dependency boundaries.
- Database consistency.
- API contract consistency.
- Authentication and authorization.
- Security risks.
- Failure handling.
- Testing feasibility.
- Deployment feasibility.
- Operational costs.
- Open decisions.
- Deferred capabilities.

Architecture reviews shall be
documented through pull requests,
ADRs, and associated project issues.

### 18.41 Final SDD Review Checklist

- [ ] All planned SDD sections are present.
- [ ] Document section numbering is consistent.
- [ ] Architecture diagrams render correctly.
- [ ] Component identifiers are consistent.
- [ ] Entity identifiers are consistent.
- [ ] Workflow identifiers are consistent.
- [ ] Requirement references match the approved SRS.
- [ ] MVP and post-MVP scope remain consistent.
- [ ] API endpoints are consistent across sections.
- [ ] Database ownership boundaries are documented.
- [ ] Authentication and authorization are consistent.
- [ ] AI tool execution boundaries are documented.
- [ ] AI recommendations use authoritative evidence.
- [ ] Error and fallback policies are consistent.
- [ ] Security controls address identified threats.
- [ ] Deployment assumptions are documented.
- [ ] Performance targets are identified as unverified targets.
- [ ] Open decisions have clear resolution conditions.
- [ ] Deferred capabilities are explicitly identified.
- [ ] No production secrets or personal data are included.
- [ ] The document has been reviewed through a pull request.

### 18.42 SDD Acceptance Criteria

The conceptual System Design Document
shall be accepted when:

- All planned architecture sections
  are complete.
- Core architecture responsibilities
  are clearly defined.
- The architecture is aligned with
  the approved SRS.
- Major design decisions and
  trade-offs are documented.
- Security and reliability considerations
  are addressed.
- Implementation boundaries and
  future capabilities are identified.
- Open technical decisions are documented.
- The document has passed the
  required review process.
- The approved document is merged
  into the designated development branch.

Approval of the SDD shall not be
interpreted as implementation,
performance, or production security
verification.

### 18.43 Deliverable References

| Deliverable | Repository Location |
|---|---|
| Software Requirements Specification | docs/requirements/SRS.md |
| System Design Document | docs/architecture/SDD.md |
| Entity Relationship Diagram | docs/architecture/ERD.md |
| Architecture Decision Records | docs/architecture/adr/ |
| Sprint Documentation | docs/sprints/ |

The SDD shall serve as the initial
architecture reference for subsequent
implementation tasks.

### 18.44 Conclusion

SmartShop AI shall evolve from a
reproducible project foundation into
an AI-powered product discovery and
comparison platform.

The proposed architecture emphasizes:

- Modular application design.
- Relational data integrity.
- Secure identity integration.
- Controlled search and AI retrieval.
- Grounded AI recommendations.
- Deterministic business validation.
- Automated testing.
- Operational observability.
- Incremental cloud deployment.
- Evidence-based architecture evolution.

The architecture shall remain a living
project artifact and shall evolve
with validated implementation
requirements.

Significant architecture changes
shall be documented and reviewed.

---

## Appendix A — Architecture Revision History

| Version | Date | Description | Status |
|---|---|---|---|
| 0.1.0 | 2026-11-27 | Initial conceptual system design covering Sections 1-18. | Approved - Initial Architecture Baseline |
| 0.1.1 | 2026-12-03 | Aligned database provenance relationships and architecture documentation with the initial database design. | Approved - Initial Architecture Baseline |


## Appendix B — Related Project Issues

| Issue | Description |
|---|---|
| SSAI-001 | Initialize GitHub repository |
| SSAI-002 | Define software requirements |
| SSAI-003 | Create system design document |
| SSAI-004 | Design database schema |
| SSAI-005 | Document architecture decisions |
| SSAI-006 | Configure local development environment |
| SSAI-007 | Initialize monorepo structure |
| SSAI-008 | Initialize Next.js application |
| SSAI-009 | Initialize FastAPI application |
| SSAI-010 | Configure PostgreSQL and Docker Compose |
| SSAI-011 | Implement health checks and initial tests |
| SSAI-012 | Configure continuous integration |
| SSAI-013 | Complete sprint review and release |

## Appendix C — Document Approval Status

| Review Item | Status |
|---|---|
| Architecture Draft | Complete |
| Requirements Traceability Review | Complete |
| Diagram Validation | Complete - Manual Review |
| Technical Consistency Review | Complete - Initial Review |
| Security Design Review | Partial - Implementation Verification Pending |
| Pull Request Review | Complete |
| Development Branch Integration | Complete |

Document status:

Approved - Initial Architecture Baseline.



---

End of System Design Document.
