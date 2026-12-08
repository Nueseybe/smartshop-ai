# ADR-004 — Select PostgreSQL and the Persistence Strategy

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-004 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI requires persistent storage for
local user identities, canonical products,
product configurations, merchant offers,
data provenance, and derived search embeddings.

The database must support relational integrity,
structured filtering, precise monetary values,
semantic retrieval, and transactional consistency.

The initial architecture shall remain manageable
for a single developer while supporting
incremental growth.

The detailed database model is defined in ERD.md.

## 2. Decision Drivers

- Relational data integrity.
- ACID transaction support.
- Foreign key and uniqueness constraints.
- Precise decimal monetary representation.
- Flexible category-specific attributes.
- Full-text search capabilities.
- Vector similarity retrieval.
- Python and FastAPI compatibility.
- Version-controlled schema evolution.
- Secure database role separation.
- Managed Google Cloud deployment.
- Controlled operational complexity.

## 3. Considered Alternatives

### Database Alternatives

| Alternative | Advantages | Disadvantages |
|---|---|---|
| PostgreSQL | Relational integrity, JSONB, full-text search, pgvector, mature transactions | Requires database and index management |
| MySQL | Mature relational ecosystem and managed deployment options | Does not support the selected pgvector extension |
| MongoDB | Flexible document-oriented modeling | Relational integrity and cross-entity rules require a different design |
| SQLite | Simple local setup and low infrastructure overhead | Does not reproduce the required PostgreSQL-specific production behavior |

### Persistence Alternatives

| Alternative | Advantages | Disadvantages |
|---|---|---|
| Raw SQL | Direct control of database operations | Manual mapping and increased repetitive persistence code |
| SQLAlchemy ORM and Core | Flexible ORM, SQL construction, transactions, async support | Requires explicit session and query management |
| Django ORM | Integrated model and persistence conventions | Closely associated with a different backend framework |
| SQLModel | Convenient integration of typed models | Additional abstraction requiring compatibility evaluation |

### Migration Alternatives

| Alternative | Advantages | Disadvantages |
|---|---|---|
| Manual SQL scripts | Direct database control | Requires additional revision and execution coordination |
| ORM create_all | Simple initial table creation | Does not provide controlled incremental schema evolution |
| Alembic | Version-controlled revisions and SQLAlchemy integration | Generated migrations require manual review |

## 4. Decision

SmartShop AI shall use PostgreSQL as its
authoritative business database.

The initial backend shall use one shared
application database with explicit module
ownership boundaries.

SQLAlchemy shall provide the primary database
persistence infrastructure.

Alembic shall manage application schema
evolution.

The initial persistence stack shall consist of:

| Component | Selection |
|---|---|
| Database | PostgreSQL |
| Persistence framework | SQLAlchemy 2.x style API |
| Database access | Asynchronous SQLAlchemy |
| ORM | SQLAlchemy ORM |
| Advanced queries | SQLAlchemy Core and bound SQL |
| Migration management | Alembic |
| Default transaction isolation | READ COMMITTED |
| Vector extension | pgvector |
| Local database environment | Docker |
| Production database | Cloud SQL for PostgreSQL, proposed |
| Database driver | Compatible async driver, pending selection |

### Authoritative Data Boundary

PostgreSQL shall remain authoritative for
persisted business records.

External AI providers shall not determine
authoritative product specifications,
commercial prices, or user permissions.

Derived search representations shall remain
traceable to their authoritative source data.

The MVP shall not require a separate
document database or dedicated vector database.

### Persistence Architecture

```mermaid
flowchart TD
    API["FastAPI Endpoints"]
    Service["Application Services"]
    UOW["Transaction Boundary / Unit of Work"]
    Repo["Module Repositories"]
    ORM["SQLAlchemy ORM and Core"]
    Driver["Asynchronous PostgreSQL Driver"]
    DB["PostgreSQL and pgvector"]
    Migration["Alembic Migration Job"]

    API --> Service
    Service --> UOW
    UOW --> Repo
    Repo --> ORM
    ORM --> Driver
    Driver --> DB

    Migration --> DB
```

### Repository Strategy

Repositories shall encapsulate database
queries and persistence operations.

Repositories shall remain aligned with
business module ownership.

Application services shall coordinate
complete business operations.

Repositories shall not independently commit
operations that belong to a larger
business transaction.

A generic repository abstraction shall not
be introduced solely to duplicate SQLAlchemy
functionality.

### Transaction Strategy

Application services shall own transaction
boundaries.

The initial isolation level shall be
READ COMMITTED.

Critical cross-row business invariants shall
use appropriate constraints, conditional
updates, and explicit locking.

Product lifecycle operations shall follow
the aggregate locking strategy defined
in ERD Section 14.

An independent AsyncSession shall be used
for each independent concurrent transaction.

Database sessions shall not be shared
across uncontrolled concurrent tasks.

External provider calls shall occur outside
long-running database transactions.

Retryable transaction failures shall use
bounded full-transaction retries where the
operation is safe to repeat.

### Database Modeling Strategy

The persistence design shall follow the
approved ERD baseline.

The initial scope consists of:

- Ten MVP business entities.
- Stable UUID identifiers.
- Explicit primary and foreign keys.
- Controlled uniqueness constraints.
- Precise NUMERIC monetary values.
- TIMESTAMPTZ temporal values.
- Validated JSONB category attributes.
- Derived pgvector embeddings.

Detailed entity identity, normalization,
data provenance, and lifecycle decisions
shall be documented in ADR-007.

Search-specific index and vector decisions
shall be documented in ADR-008.

### Migration Strategy

Alembic revisions shall be version-controlled.

Generated migrations shall receive manual
review before execution.

Production application startup shall not
automatically create or modify database
tables.

Schema migrations shall execute through a
controlled migration identity.

Applied shared migration revisions shall
normally remain immutable.

Compatible schema evolution shall use
expand-and-contract techniques where
appropriate.

Destructive migrations shall require
explicit recovery planning.

### Database Security

Runtime and migration database privileges
shall remain separate.

The application runtime role shall not
own business tables or receive unrestricted
schema modification privileges.

Database connections shall use appropriate
authenticated and encrypted transport in
production.

Credentials shall be managed through
environment-specific secure configuration.

The BFF and external AI providers shall
not receive unrestricted core business
database access.

### Database Version Policy

The PostgreSQL major version, pgvector
extension version, database driver, and
SQLAlchemy version shall be selected as a
compatible infrastructure configuration.

The selected versions shall be verified
against local Docker and proposed Cloud SQL
environments.

The architecture decision does not establish
a specific database or driver version.

## 5. Consequences

### Positive Consequences

- Strong relational integrity.
- Local ACID transactions.
- Consistent product and offer relationships.
- Unified relational and vector storage.
- Flexible but controlled product attributes.
- Reduced initial infrastructure complexity.
- Explicit database migration history.
- Compatibility with Python backend tooling.

### Negative Consequences

- Shared database resources may become a bottleneck.
- Advanced PostgreSQL features reduce database portability.
- SQLAlchemy sessions require disciplined management.
- Vector and relational indexes consume resources.
- Schema migrations require operational coordination.
- Database-specific integration tests require PostgreSQL.

### Mitigations

- Maintain explicit module data ownership.
- Use bounded connection pools.
- Keep transactions short.
- Inspect representative query execution plans.
- Introduce indexes based on measured workloads.
- Enforce separate database privileges.
- Review every schema migration.
- Use isolated PostgreSQL integration environments.
- Evaluate infrastructure separation only when justified.

## 6. Implementation Plan

1. Provision the local PostgreSQL Docker environment.
2. Select compatible PostgreSQL and pgvector versions.
3. Select an asynchronous PostgreSQL driver.
4. Configure SQLAlchemy engine and session factories.
5. Establish database configuration and secret boundaries.
6. Initialize Alembic migration infrastructure.
7. Implement database readiness verification.
8. Establish PostgreSQL integration test infrastructure.
9. Introduce feature-specific ORM models and migrations.
10. Validate constraints and transactional behavior.
11. Establish production migration execution procedures.

The foundation sprint shall not prematurely
implement every catalog or future business table.

## 7. Validation Criteria

- PostgreSQL starts in the local environment.
- Required extensions are available.
- The backend establishes authorized database connections.
- Database readiness checks verify connectivity.
- SQLAlchemy sessions are correctly managed.
- Transactions commit or roll back atomically.
- Constraints reject invalid records.
- Concurrent operations preserve critical invariants.
- Alembic migrations execute against clean databases.
- Runtime identities cannot perform unauthorized DDL.
- Database credentials are not exposed to clients.
- PostgreSQL integration tests execute successfully.

Performance and vector-specific validation
shall follow the corresponding search
architecture and implementation tasks.

## 8. Reconsideration Triggers

The persistence architecture shall be reviewed if:

- Measured database workloads exceed the shared architecture.
- Required search latency cannot be achieved.
- Vector processing creates unacceptable resource contention.
- Independent data ownership requires separate databases.
- Database infrastructure cannot satisfy availability requirements.
- Persistence maintenance becomes disproportionate.
- Regulatory or operational requirements require stronger isolation.

A dedicated vector database, read replica,
separate business database, or alternative
persistence architecture shall require a
reviewed architecture decision.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - FR-005 through FR-010.
  - FR-012 through FR-015.
  - FR-039.
  - NFR-009, NFR-018, and NFR-031.
- [System Design Document](../SDD.md)
  - Sections 4, 5, 7, 13, 14, and 15.
- [Database Design Document](../ERD.md)
  - Sections 6, 8, 9, 12, 13, 14, 15, and 16.
- [ADR-001 — Modular Monolith](ADR-001-modular-monolith.md)
- [ADR-003 — Technology Stack](ADR-003-technology-stack.md)
- DB-ADR-C01 — PostgreSQL architecture.
- DB-ADR-C08 — Transaction management.
- DB-ADR-C09 — Database security.
- DB-ADR-C10 — Migration management.
- SSAI-009 — FastAPI Setup.
- SSAI-010 — PostgreSQL and Docker.
- SSAI-011 — Health Check and Tests.
- SSAI-012 — CI Pipeline.

### External References

- PostgreSQL:
  https://www.postgresql.org/docs/

- SQLAlchemy:
  https://docs.sqlalchemy.org/en/20/

- SQLAlchemy Asynchronous I/O:
  https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html

- Alembic:
  https://alembic.sqlalchemy.org/

- pgvector:
  https://github.com/pgvector/pgvector

- Cloud SQL for PostgreSQL:
  https://cloud.google.com/sql/docs/postgres
