# ADR-007 — Define the Product and Offer Data Model

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-007 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI requires a consistent product catalog
that supports multiple product configurations,
merchant offers, structured filtering, product
comparison, and AI-assisted recommendations.

Different product categories require different
technical attributes.

Commercial information may change independently
of canonical product specifications.

The database model must preserve product identity,
monetary accuracy, source provenance, and
referential integrity.

The detailed physical schema is defined in ERD.md.

## 2. Decision Drivers

- Consistent canonical product identity.
- Accurate product configuration comparison.
- Multiple merchant offers per configuration.
- Flexible category-specific attributes.
- Strong relational integrity.
- Precise monetary calculations.
- Explicit data provenance.
- Controlled product lifecycle management.
- Efficient structured filtering.
- Compatibility with semantic retrieval.
- Incremental schema evolution.
- Support for future business capabilities.

## 3. Considered Alternatives

### 3.1 Data Modeling Alternatives

| Alternative | Advantages | Disadvantages |
|---|---|---|
| Fully relational | Strong typing and explicit constraints | Frequent schema changes for category-specific attributes |
| Document-oriented | Flexible product representations | More complex cross-document integrity and relational comparison |
| Entity-Attribute-Value | Highly flexible attribute definitions | Complex queries, validation, joins, and indexing |
| Relational with JSONB | Relational integrity with flexible specifications | Requires explicit JSONB validation and indexing policies |

### 3.2 Identifier Alternatives

| Alternative | Advantages | Disadvantages |
|---|---|---|
| Sequential integer | Compact storage and good index locality | Identifier generation may require coordination |
| UUID v4 | Independent identifier generation and stable external references | Larger indexes and reduced insertion locality |
| External product identifier | Compatibility with external catalogs | May be missing, inconsistent, or incorrectly assigned |

External product identifiers shall not replace
stable internal application identifiers.

### 3.3 Commercial Modeling Alternatives

| Alternative | Advantages | Disadvantages |
|---|---|---|
| Price stored directly on product | Simple initial representation | Cannot represent multiple merchants or configurations accurately |
| Merchant-specific duplicated products | Independent merchant records | Duplicated catalog information and difficult product matching |
| Separate products, variants, and offers | Canonical identity and accurate commercial comparison | Requires explicit relationships and matching rules |

## 4. Decision

SmartShop AI shall adopt a normalized relational
data model with controlled JSONB attributes.

Canonical product identity, technical configuration,
merchant identity, commercial offers, and source
provenance shall remain separate responsibilities.

The approved ERD shall remain authoritative for
physical table definitions, column types, constraints,
and relationship cardinalities.

### 4.1 MVP Entity Inventory

| Entity | Responsibility |
|---|---|
| users | Local application identity |
| categories | Product classification and attribute definitions |
| brands | Canonical brand information |
| products | Canonical product identity |
| product_variants | Specific product configurations |
| product_identifiers | External and source-scoped identifiers |
| merchants | Merchant identity |
| offers | Current commercial offer observations |
| data_sources | Data provenance and usage approval |
| product_embeddings | Derived semantic retrieval data |

The initial scope shall retain the ten MVP
business entities defined in the ERD.

### 4.2 Product, Variant, and Offer Separation

A product shall represent a canonical
catalog identity.

A product variant shall represent a specific
technical or commercial configuration.

An offer shall represent a merchant's
commercial listing for a specific variant.

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : classifies
    BRANDS |o--o{ PRODUCTS : identifies
    PRODUCTS ||--o{ PRODUCT_VARIANTS : contains
    PRODUCT_VARIANTS ||--o{ PRODUCT_IDENTIFIERS : has
    PRODUCT_VARIANTS ||--o{ OFFERS : receives
    MERCHANTS ||--o{ OFFERS : publishes
    DATA_SOURCES ||--o{ OFFERS : supplies
    DATA_SOURCES |o--o{ PRODUCTS : supplies
    DATA_SOURCES |o--o{ PRODUCT_IDENTIFIERS : documents
```

This diagram focuses on catalog and commercial
relationships rather than the complete database.

A draft product may contain zero variants.

A published product shall contain at least one
eligible variant according to the approved
publication rules.

Offers for different configurations shall not
be treated as directly interchangeable
commercial observations.

### 4.3 Internal Identity Strategy

Application entities shall use UUID identifiers.

Application-generated UUID v4 values shall provide
the initial identifier generation strategy.

Internal identifiers shall remain independent
of external product identifiers, merchant listing
identifiers, and mutable display names.

UUIDs shall not be treated as authorization
or access control mechanisms.

### 4.4 External Product Identifiers

External identifiers may include:

- Canonical GTIN values.
- Manufacturer-related identifiers.
- Source-scoped product identifiers.

Identifier types and namespaces shall follow
the approved ERD identity contract.

External identifiers shall receive appropriate
format validation and canonicalization.

Conflicting identifiers shall require controlled
resolution rather than automatic record merging.

Synthetic identifiers shall not be represented
as genuine commercial product identifiers.

### 4.5 Database Normalization

Core relational entities shall target Third
Normal Form.

Brand, category, merchant, and source information
shall not be unnecessarily duplicated across
product and offer records.

Intentional derived values shall have explicit
ownership and consistency policies.

The normalization strategy shall be interpreted
according to the functional dependencies
documented in the ERD.

Complete formal normalization compliance shall
not be claimed without supporting analysis.

### 4.6 JSONB Attribute Strategy

Category-specific product attributes shall
use controlled JSONB storage.

Category metadata shall define the applicable:

- Attribute names.
- Supported value types.
- Canonical units.
- Required attributes.
- Validation constraints.
- Filterable attributes.
- Comparable attributes.
- Configuration identity attributes.
- Attribute schema versions.

The Catalog Module shall validate variant
attributes against the applicable category
definition.

JSONB shall not replace relational storage
for authoritative identifiers, monetary values,
foreign keys, or lifecycle state.

Representative laptop attributes:

```json
{
  "ram_gb": 24,
  "storage_gb": 1000
}
```

The example is illustrative and does not
replace the approved category schema.

### 4.7 Missing Information

Unknown product attributes shall follow
the approved missing-value policy.

Missing attribute values shall not be replaced
with invented specifications.

An omitted JSON key shall represent unknown
or unavailable information where applicable.

The system shall distinguish unknown values
from valid zero, false, or empty values.

Required attributes shall be enforced according
to product lifecycle and publication rules.

### 4.8 Configuration Identity

Product variant identity shall use the
approved canonical configuration strategy.

Identity-relevant attributes shall be
normalized into a deterministic representation.

SHA-256 shall provide the proposed configuration
fingerprint mechanism.

The implementation shall define:

- Stable attribute ordering.
- Canonical numeric representation.
- Unicode normalization.
- Unit normalization.
- Identity attribute selection.
- Schema version compatibility.
- Conflict and collision handling.

A matching fingerprint shall not replace
required business identity verification.

Exact canonicalization rules shall be resolved
before the configuration identity mechanism
is implemented.

### 4.9 Monetary Representation

Commercial monetary values shall use
NUMERIC(12,2) in PostgreSQL.

Python shall use Decimal for monetary
representations and calculations.

Public API monetary values shall be serialized
as decimal strings.

The initial public comparison scope shall
use CHF.

Shipping cost shall distinguish:

- Zero: known free shipping.
- NULL: unknown shipping cost.
- Positive amount: known shipping charge.

A total commercial cost shall not be
presented as known when required cost
components are missing.

Input validation shall reject unsupported
or invalid monetary representations.

### 4.10 Data Provenance

Commercial offers shall reference an
approved data source according to the
applicable eligibility policy.

Canonical products and external identifiers
may reference an optional primary data source.

Externally sourced products shall retain
sufficient traceable provenance before
publication.

Products without a primary source reference
shall follow an explicitly approved manual
entry policy.

Source metadata shall preserve the applicable
classification, approval, and usage-rights
information.

Missing provenance shall not be interpreted
as automatic approval.

### 4.11 Synthetic Data Strategy

The initial demonstration catalog shall
prioritize original synthetic data.

Synthetic commercial offers shall be
explicitly classified as demonstration data.

Demonstration information shall not be
represented as verified retailer observations.

Demo merchant URLs shall not be presented
as actionable retailer purchase links.

External datasets shall require documented
approval and usage rights before integration.

The seed strategy shall follow ERD Section 16.

### 4.12 Referential Integrity and Lifecycle

Foreign key constraints shall preserve
approved entity relationships.

The default deletion strategy shall prefer
restrictive behavior for authoritative
business records.

Controlled cascading deletion may be used
for dependent derived records where defined
in the approved ERD.

Product archival shall not automatically
cause physical deletion.

The application shall preserve the conditional
publication and eligibility rules defined
in the ERD.

### 4.13 Temporal and Commercial Consistency

Commercial offers shall preserve observation
timestamps and applicable verification metadata.

Older observations shall not incorrectly
overwrite newer accepted observations.

Offer freshness shall be evaluated using
the approved dynamic eligibility policy.

Historical price tracking shall remain a
future extension rather than an additional
mandatory MVP table.

## 5. Consequences

### Positive Consequences

- Consistent canonical catalog identity.
- Accurate configuration-specific comparison.
- Reduced unnecessary data duplication.
- Flexible category-specific specifications.
- Strong relational and commercial integrity.
- Explicit source traceability.
- Precise monetary representation.
- Compatibility with structured and semantic search.

### Negative Consequences

- Product matching requires controlled business logic.
- JSONB validation requires application-level policies.
- Random UUIDs increase index storage requirements.
- Additional joins are required for commercial comparison.
- Category schema evolution requires compatibility review.
- External identifier conflicts require resolution procedures.

### Mitigations

- Maintain explicit entity ownership.
- Validate category attributes before persistence.
- Define deterministic identity canonicalization.
- Use approved uniqueness and integrity constraints.
- Measure and optimize representative queries.
- Preserve source provenance.
- Test missing-value and monetary behavior.
- Apply controlled Alembic schema migrations.

## 6. Implementation Plan

1. Implement the approved entity definitions.
2. Introduce reviewed SQLAlchemy models.
3. Create feature-specific Alembic migrations.
4. Establish category attribute validators.
5. Implement external identifier normalization.
6. Implement configuration identity generation.
7. Implement product and variant lifecycle operations.
8. Implement merchant offer persistence.
9. Implement data source eligibility checks.
10. Introduce reproducible synthetic datasets.
11. Verify relational and commercial integrity.

Implementation shall follow the approved
feature roadmap.

The foundation sprint shall not require all
business tables to be implemented prematurely.

## 7. Validation Criteria

- Products and variants retain distinct identities.
- Offers reference the correct product configuration.
- Duplicate business identities are controlled.
- Invalid category attributes are rejected.
- Unknown attributes remain unknown.
- Monetary values retain decimal precision.
- Unknown shipping costs are not treated as free shipping.
- Invalid foreign key references are rejected.
- Published products satisfy publication requirements.
- Unapproved external data cannot bypass eligibility rules.
- Synthetic offers remain visibly classified.
- Older observations cannot overwrite newer accepted data.
- Database integration tests verify approved constraints.

## 8. Reconsideration Triggers

The data model shall be reviewed if:

- New categories require unsupported attribute structures.
- JSONB filtering cannot satisfy measured requirements.
- Product identity conflicts become operationally significant.
- External data introduces new provenance requirements.
- Business requirements demand additional currency support.
- Shared relational storage cannot satisfy measured workloads.
- Future capabilities require different ownership boundaries.

Significant changes shall require architecture
review and compatible database migrations.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - FR-005 through FR-015.
  - FR-020 and FR-039.
  - NFR-045.
  - BR-052 and BR-053.
- [System Design Document](../SDD.md)
  - Sections 5, 7, 8, and 10.
- [Database Design Document](../ERD.md)
  - Sections 6 through 12.
  - Sections 14 through 17.
- [ADR-004 — Persistence Strategy](ADR-004-persistence-strategy.md)
- [ADR-005 — REST and OpenAPI](ADR-005-rest-openapi.md)
- DB-ADR-C02 — Internal identity and UUID generation.
- DB-ADR-C03 — Referential integrity.
- DB-ADR-C04 — Relational and JSONB modeling.
- DB-ADR-C11 — Synthetic data and provenance.
- DB-OD-006 through DB-OD-012.

### External References

- PostgreSQL Data Types:
  https://www.postgresql.org/docs/current/datatype.html

- PostgreSQL JSON Types:
  https://www.postgresql.org/docs/current/datatype-json.html

- PostgreSQL Constraints:
  https://www.postgresql.org/docs/current/ddl-constraints.html

- UUID Specification — RFC 9562:
  https://www.rfc-editor.org/rfc/rfc9562.html
