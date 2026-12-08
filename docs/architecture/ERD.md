# SmartShop AI

## Database Design Document and Entity Relationship Diagram (ERD)

| Field | Value |
|---|---|
| Project | SmartShop AI |
| Document Type | Database Design Document |
| Document Version | 0.1.1 |
| Status | Reviewed - Pending Pull Request |
| Author | Nuseybe Karakurt |
| Created Date | 2026-11-29 |
| Sprint | Sprint 1 - Project Foundation |
| Related Issue | SSAI-004 (#4), SSAI-005 (#5) |
| Requirements Baseline | SRS v0.1.2 |
| Architecture Baseline | SDD v0.1.1 |
| Database System | PostgreSQL |
| Vector Extension | pgvector |

---

## 1. Introduction and Database Design Objectives

### 1.1 Purpose

This document defines the conceptual, logical,
and physical database design of SmartShop AI.

The database design shall translate the software
requirements and system architecture into a
structured relational data model.

The document shall provide the technical
foundation for:

- PostgreSQL schema implementation.
- SQLAlchemy model implementation.
- Alembic database migrations.
- Repository implementation.
- Database integrity verification.
- Product search and filtering.
- Retailer offer comparison.
- Semantic product retrieval.
- Grounded AI recommendations.

The database design shall remain consistent
with the approved Software Requirements
Specification and System Design Document.

### 1.2 Database Overview

SmartShop AI shall use PostgreSQL as the
primary relational database management system.

The database shall provide authoritative
storage for core application records,
including:

- Local application users.
- Product categories.
- Product brands.
- Canonical product information.
- Product variants.
- External product identifiers.
- Merchants.
- Retailer offers.
- Product and offer data sources.

The pgvector extension shall support
the storage and retrieval of product
embeddings for semantic search.

Derived search representations shall
not replace authoritative business data.

### 1.3 Database Design Scope

The database design shall distinguish
between MVP requirements and future
application capabilities.

#### 1.3.1 MVP Scope

The initial database schema shall support:

- Local user provisioning.
- External identity references.
- User account status.
- Product category hierarchies.
- Normalized brand information.
- Canonical product records.
- Distinguishable product variants.
- Category-specific product attributes.
- Product identifiers.
- Merchant information.
- Retailer offer information.
- Price and currency representation.
- Offer availability.
- Price observation timestamps.
- Product and offer source tracking.
- Demonstration data identification.
- Product publication and archival.
- Keyword-based product retrieval.
- Semantic product retrieval.
- AI recommendation evidence.

#### 1.3.2 Post-MVP Scope

Future database capabilities may include:

- Historical price observations.
- Consumer watchlists.
- Watchlist items.
- Target price alerts.
- Notification events.
- Merchant-specific vendor memberships.
- Administrative audit records.

These capabilities shall remain at the
conceptual design level until required
by the implementation roadmap.

#### 1.3.3 Out of Scope

The initial database design shall not
include:

- Shopping carts.
- Customer orders.
- Payment transactions.
- Payment card information.
- Shipment tracking.
- Inventory reservation.
- Persistent AI conversation history.
- AI model training datasets.
- Application-managed user passwords.
- Purchase receipt processing.

Future scope changes shall follow the
project's documented change management
process.

### 1.4 Database Design Objectives

| ID | Objective | Description |
|---|---|---|
| DBO-001 | Data Integrity | Preserve valid and consistent application records. |
| DBO-002 | Referential Integrity | Enforce valid relationships between database entities. |
| DBO-003 | Normalization | Reduce unnecessary duplication of authoritative data. |
| DBO-004 | Transactional Consistency | Preserve atomic business operations. |
| DBO-005 | Data Retrieval | Support efficient product and offer queries. |
| DBO-006 | Search Performance | Support keyword, filtered, and semantic retrieval. |
| DBO-007 | Monetary Accuracy | Represent monetary values using exact decimal types. |
| DBO-008 | Data Provenance | Preserve product and offer source information. |
| DBO-009 | Data Security | Restrict access to protected application records. |
| DBO-010 | Data Minimization | Store only required personal information. |
| DBO-011 | Schema Evolution | Support version-controlled database migrations. |
| DBO-012 | Maintainability | Provide consistent and understandable schema definitions. |
| DBO-013 | Scalability | Support measured database workload growth. |
| DBO-014 | AI Grounding | Provide authoritative evidence for AI recommendations. |
| DBO-015 | Recoverability | Support backup, restoration, and derived data regeneration. |

The achievement of performance and
scalability objectives shall be verified
through controlled measurements.

### 1.5 Database Technology Stack

| Component | Proposed Technology |
|---|---|
| Primary database | PostgreSQL |
| Vector storage | pgvector |
| Object-relational mapping | SQLAlchemy |
| Database migrations | Alembic |
| Flexible product attributes | PostgreSQL JSONB |
| Keyword retrieval | PostgreSQL full-text search |
| Entity identifiers | UUID |
| Monetary representation | NUMERIC |
| Timestamp representation | TIMESTAMP WITH TIME ZONE |
| Database driver | psycopg or asyncpg |
| Local infrastructure | Docker Compose |
| Integration testing | PostgreSQL test database |
| Production database | Cloud SQL for PostgreSQL, proposed |

Exact software versions and driver
configuration shall be established
through implementation planning and
Architecture Decision Records.

### 1.6 Database Design Methodology

The database shall be designed through
three complementary modeling levels.

#### Conceptual Data Model

The conceptual model shall identify
business entities, responsibilities,
and high-level relationships.

It shall remain independent of detailed
PostgreSQL implementation decisions.

#### Logical Data Model

The logical model shall define:

- Entity attributes.
- Primary keys.
- Foreign keys.
- Relationship cardinalities.
- Optional and mandatory relationships.
- Business constraints.
- Normalization requirements.

#### Physical Data Model

The physical model shall define:

- PostgreSQL table names.
- PostgreSQL column names.
- Data types.
- Default values.
- Nullability.
- Primary key constraints.
- Foreign key constraints.
- Unique constraints.
- Check constraints.
- Indexes.
- Required database extensions.

The physical model shall provide
the foundation for subsequent
database implementation.

### 1.7 Database Design Principles

| ID | Principle | Description |
|---|---|---|
| DBP-001 | Single Source of Truth | PostgreSQL shall store authoritative application records. |
| DBP-002 | Relational Integrity | Relationships shall be protected by appropriate database constraints. |
| DBP-003 | Normalization | Core relational entities shall generally follow Third Normal Form. |
| DBP-004 | Controlled Denormalization | Denormalization shall require a documented justification. |
| DBP-005 | Explicit Ownership | Each business entity shall have a defined owning module. |
| DBP-006 | Exact Monetary Values | Monetary calculations shall not rely on binary floating-point representation. |
| DBP-007 | Timezone-Aware Timestamps | Relevant event timestamps shall use timezone-aware data types. |
| DBP-008 | Explicit Unknown Values | Missing information shall not be represented as fabricated data. |
| DBP-009 | Least Privilege | Database access shall use restricted permissions. |
| DBP-010 | Versioned Schema Changes | Database schema changes shall be managed through migrations. |
| DBP-011 | Secure Data Access | Database operations shall use controlled and parameterized queries. |
| DBP-012 | Derived Data Separation | Embeddings and search representations shall remain distinguishable from authoritative records. |
| DBP-013 | Measured Optimization | Indexes and performance optimizations shall be evaluated against representative workloads. |
| DBP-014 | Incremental Evolution | Future database capabilities shall be introduced when required. |

### 1.8 Database Ownership Boundaries

The database shall support the modular
monolith architecture defined in the SDD.

Business modules shall retain logical
ownership of their data.

The initial ownership boundaries include:

- Identity.
- Catalog.
- Offers.
- Search.
- Shared data ingestion infrastructure.

The use of a shared PostgreSQL database
shall not remove application module
ownership boundaries.

Cross-module operations shall use
documented application interfaces
or approved read-only query mechanisms.

A separate database instance for each
business module shall not be required
for the initial application.

### 1.9 Identity Provider Boundary

Keycloak shall remain responsible for
external identity management and
authentication credentials.

The application database shall store
only the local identity information
required for business functionality.

The application database shall not
duplicate user passwords or implement
an independent password authentication
system.

Application user records shall be
associated with stable external
identity references.

The detailed identity key strategy
shall be defined in the logical and
physical data models.

### 1.10 Authoritative and Derived Data

The database design shall distinguish
authoritative records from derived
representations.

| Data Category | Classification |
|---|---|
| Product information | Authoritative application data |
| Product variants | Authoritative application data |
| Merchant information | Authoritative application data |
| Offer observations | Authoritative application records of observed offer data |
| Product identifiers | Authoritative application references |
| Data source metadata | Authoritative provenance records |
| Full-text search representations | Derived data |
| Product embeddings | Derived data |
| Temporary AI execution evidence | Request-scoped data |

Derived data shall remain reproducible
from approved source records where
practical.

AI-generated content shall not
automatically become authoritative
product or offer information.

### 1.11 Market and Data Constraints

The initial database design shall
support the Swiss market.

The MVP shall support CHF as the
initial comparison currency.

Prices from incompatible currencies
shall not be compared directly.

Initial product datasets shall be
synthetic or appropriately licensed.

Demonstration offers shall remain
distinguishable from verified retailer
offers.

Unknown shipping costs, availability,
and product attributes shall not be
represented as confirmed values.

### 1.12 Related Documents

| Document | Repository Location |
|---|---|
| Software Requirements Specification | ../requirements/SRS.md |
| System Design Document | SDD.md |
| Architecture Decision Records | adr/ |
| Sprint Documentation | ../sprints/ |
| Project README | ../../README.md |

This document shall be reviewed when
related requirements or architecture
decisions change.

### 1.13 Document Conventions

| Prefix | Meaning |
|---|---|
| DBO | Database Design Objective |
| DBP | Database Design Principle |
| ENT | Database Entity |
| REL | Entity Relationship |
| COL | Database Column |
| CON | Database Constraint |
| IDX | Database Index |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| BR | Business Rule |
| AC | Acceptance Criterion |
| ADR | Architecture Decision Record |

Entity identifiers shall remain
consistent with the SDD unless
an explicitly documented design
change is approved.

### 1.14 Document Status

This document represents the initial
database design under SSAI-004.

The schema shall remain subject to:

- Detailed entity analysis.
- Relationship validation.
- Requirements traceability review.
- Architecture decision review.
- Database implementation.
- Migration verification.
- Integration testing.
- Performance evaluation.

Document approval shall not be
interpreted as proof that the
database has been implemented
or verified.

---

## 2. Entity Inventory

### 2.1 Overview

The entity inventory identifies the
persistent business entities required
by SmartShop AI.

Each entity shall have:

- A stable entity identifier.
- A descriptive entity name.
- A defined business responsibility.
- An owning application module.
- An implementation phase.
- Documented relationships.
- Applicable integrity requirements.

The initial entity inventory shall
remain consistent with Section 7.5
of the System Design Document.

### 2.2 Entity Classification

Database entities may be classified
according to their responsibilities.

| Classification | Description |
|---|---|
| Identity Entity | Represents local application identity information. |
| Reference Entity | Provides controlled classification or reference information. |
| Core Business Entity | Represents authoritative domain records. |
| Association Entity | Connects related business entities or external references. |
| Provenance Entity | Represents the source of application information. |
| Derived Entity | Stores reproducible derived information. |
| Historical Entity | Stores observations over time. |
| Event Entity | Represents business or operational events. |

Entity classifications shall guide
database modeling and ownership decisions.

### 2.3 MVP Entity Inventory

| ID | Table Name | Classification | Owning Module |
|---|---|---|---|
| ENT-001 | users | Identity Entity | Identity |
| ENT-002 | categories | Reference Entity | Catalog |
| ENT-003 | brands | Reference Entity | Catalog |
| ENT-004 | products | Core Business Entity | Catalog |
| ENT-005 | product_variants | Core Business Entity | Catalog |
| ENT-006 | product_identifiers | Association Entity | Catalog |
| ENT-007 | merchants | Core Business Entity | Offers |
| ENT-008 | offers | Core Business Entity | Offers |
| ENT-009 | data_sources | Provenance Entity | Shared data ingestion infrastructure |
| ENT-010 | product_embeddings | Derived Entity | Search |

The initial MVP contains ten
conceptual database entities.

Additional technical storage structures
may be introduced through explicitly
documented architecture decisions.

### 2.4 ENT-001 - Users

Table name:

    users

Owning module:

    Identity

Classification:

    Identity Entity

Purpose:

Store local application identity
information associated with users
authenticated through Keycloak.

Primary responsibilities:

- Maintain a stable application user identifier.
- Associate users with external identities.
- Support local account provisioning.
- Maintain required application profile information.
- Support account status checks.
- Provide references for future user-owned records.

Candidate attributes:

- Internal user identifier.
- External identity issuer.
- External identity subject.
- Email address.
- Display name.
- Account status.
- Creation timestamp.
- Update timestamp.

Design considerations:

- Authentication credentials shall remain
  under the identity provider's responsibility.
- Local user provisioning shall be idempotent.
- External identity references shall be unique
  within their defined identity scope.
- Email uniqueness shall follow the applicable
  account management requirements.
- Application roles shall not be independently
  duplicated without a documented synchronization
  strategy.
- Personal information shall be minimized.

Relevant requirements:

    FR-001, FR-002, FR-003, FR-031
    BR-001, BR-002, BR-003, BR-005, BR-006

### 2.5 ENT-002 - Categories

Table name:

    categories

Owning module:

    Catalog

Classification:

    Reference Entity

Purpose:

Provide structured product classification
and support hierarchical product organization.

Primary responsibilities:

- Define product categories.
- Support parent-child category relationships.
- Provide classification for product discovery.
- Support category-specific attribute validation.

Candidate attributes:

- Category identifier.
- Parent category identifier.
- Category name.
- URL slug.
- Description.
- Active status.
- Attribute definition configuration, if required.
- Creation timestamp.
- Update timestamp.

Design considerations:

- Root categories may have no parent category.
- Category hierarchy shall not contain cycles.
- Products shall reference valid categories.
- Category lifecycle changes shall preserve
  existing product integrity.
- Category-specific attributes shall follow
  documented validation rules.

Relevant requirements:

    FR-006, FR-007, FR-008
    BR-008, BR-025

### 2.6 ENT-003 - Brands

Table name:

    brands

Owning module:

    Catalog

Classification:

    Reference Entity

Purpose:

Maintain normalized brand information
associated with catalog products.

Primary responsibilities:

- Provide reusable brand records.
- Reduce duplicate brand representations.
- Support brand-based product filtering.
- Support consistent product display.

Candidate attributes:

- Brand identifier.
- Brand name.
- Normalized brand name.
- URL slug.
- Official website, if available.
- Creation timestamp.
- Update timestamp.

Design considerations:

- Brand information may be absent when unknown.
- Unknown brands shall not require
  fabricated brand records.
- Brand uniqueness and normalization rules
  shall be defined explicitly.
- Brand records shall remain independent
  of individual product variants.

Relevant requirements:

    FR-006, FR-008
    BR-009, BR-013

### 2.7 ENT-004 - Products

Table name:

    products

Owning module:

    Catalog

Classification:

    Core Business Entity

Purpose:

Represent canonical product models
independently of their configurations
and merchant-specific offers.

Primary responsibilities:

- Maintain canonical product identity.
- Associate products with categories.
- Associate products with known brands.
- Store shared product information.
- Manage product lifecycle status.
- Support catalog discovery.

Candidate attributes:

- Product identifier.
- Category identifier.
- Brand identifier.
- Product name.
- URL slug.
- Model name or model number.
- Description.
- Publication status.
- Source reference, according to provenance policy.
- Creation timestamp.
- Update timestamp.
- Archival timestamp.

Design considerations:

- Each product shall have a unique
  internal identifier.
- Every product shall reference
  a valid category.
- Brand association may be optional
  when brand information is unavailable.
- Product information shared across
  variants shall not be unnecessarily
  duplicated.
- Draft products may temporarily
  contain no variants.
- Published products shall contain
  at least one eligible variant.
- Archived products shall not appear
  in public search results.

Relevant requirements:

    FR-005, FR-006, FR-007, FR-013
    BR-007, BR-008, BR-009, BR-011, BR-013

### 2.8 ENT-005 - Product Variants

Table name:

    product_variants

Owning module:

    Catalog

Classification:

    Core Business Entity

Purpose:

Represent distinguishable configurations
of canonical products.

Primary responsibilities:

- Associate configurations with products.
- Store variant-specific specifications.
- Support precise product comparison.
- Support structured product filtering.
- Provide references for merchant offers.
- Provide source content for semantic retrieval.

Candidate attributes:

- Variant identifier.
- Product identifier.
- Variant name.
- Manufacturer model reference, if available.
- Variant-specific attributes.
- Lifecycle or eligibility status.
- Creation timestamp.
- Update timestamp.

Design considerations:

- Each variant shall reference one product.
- Materially different configurations
  shall remain distinguishable.
- Flexible attributes may use validated
  PostgreSQL JSONB.
- Missing specifications shall remain unknown.
- Variant comparison shall use compatible
  attribute types and units.
- Merchant offers shall reference the
  appropriate product variant.

Relevant requirements:

    FR-006, FR-008, FR-010, FR-012, FR-013, FR-014
    BR-010, BR-014, BR-025, BR-029

### 2.9 ENT-006 - Product Identifiers

Table name:

    product_identifiers

Owning module:

    Catalog

Classification:

    Association Entity

Purpose:

Maintain external product identifiers
associated with identifiable product
variants.

Primary responsibilities:

- Store validated external identifiers.
- Support exact identifier search.
- Support product deduplication.
- Support future product data matching.

Candidate attributes:

- Identifier record ID.
- Product variant identifier.
- Identifier type.
- Identifier value.
- Source reference, where required.
- Creation timestamp.
- Update timestamp.

Supported identifier types may include:

- GTIN.
- Manufacturer part number.
- Other explicitly approved identifier types.

Design considerations:

- Identifier values shall follow
  type-specific validation rules.
- Identifier uniqueness shall follow
  the applicable identifier namespace.
- Identifiers with leading zeros
  shall preserve their original meaning.
- Manufacturer part numbers shall not
  automatically be assumed globally unique.
- Duplicate and conflicting identifiers
  shall be handled according to a
  documented matching policy.

Relevant requirements:

    FR-006, FR-007
    BR-012, BR-013

### 2.10 ENT-007 - Merchants

Table name:

    merchants

Owning module:

    Offers

Classification:

    Core Business Entity

Purpose:

Represent retailers and merchants
whose offers are available for
product comparison.

Primary responsibilities:

- Maintain merchant identity.
- Store merchant display information.
- Provide references for merchant offers.
- Support merchant eligibility checks.
- Support future merchant-specific
  vendor authorization.

Candidate attributes:

- Merchant identifier.
- Merchant name.
- URL slug.
- Website URL.
- Country code.
- Active status.
- Creation timestamp.
- Update timestamp.

Design considerations:

- Merchant records shall remain separate
  from user identity records.
- A merchant may provide multiple offers.
- Merchant website URLs shall be validated.
- Inactive merchants shall not be treated
  as currently eligible retailers without
  an explicit business policy.
- Merchant ownership relationships shall
  be introduced with vendor memberships
  in a future release.

Relevant requirements:

    FR-012, FR-015
    BR-014, BR-018

### 2.11 ENT-008 - Offers

Table name:

    offers

Owning module:

    Offers

Classification:

    Core Business Entity

Purpose:

Represent merchant-specific commercial
information for identifiable product
variants.

Primary responsibilities:

- Associate offers with product variants.
- Associate offers with merchants.
- Store observed product prices.
- Store currency information.
- Store availability information.
- Store shipping costs when available.
- Preserve data source references.
- Preserve price observation timestamps.
- Distinguish demonstration and verified data.

Candidate attributes:

- Offer identifier.
- Product variant identifier.
- Merchant identifier.
- Data source identifier.
- External offer reference, if available.
- Offer URL.
- Price.
- Currency.
- Shipping cost.
- Availability status.
- Active status.
- Demonstration data indicator.
- Price observation timestamp.
- Creation timestamp.
- Update timestamp.

Design considerations:

- Every offer shall reference an existing
  product variant and merchant.
- Offer prices shall be positive and finite.
- Monetary values shall use exact decimal types.
- Currency compatibility shall be enforced
  during comparison.
- Unknown shipping costs shall not be
  represented as zero.
- Source and observation information shall
  remain available.
- Demonstration offers shall be distinguishable
  from verified offers.
- Inactive and stale offers shall follow
  documented eligibility and display policies.
- Offer uniqueness shall be defined according
  to merchant listing identity.

Relevant requirements:

    FR-012, FR-015, FR-039
    BR-014, BR-015, BR-016, BR-017, BR-018
    BR-019, BR-020, BR-021, BR-022, BR-023

### 2.12 ENT-009 - Data Sources

Table name:

    data_sources

Owning module:

    Shared data ingestion infrastructure

Classification:

    Provenance Entity

Purpose:

Maintain information about the sources
from which product and offer records
are obtained.

Primary responsibilities:

- Identify approved data sources.
- Distinguish synthetic and external data.
- Record data source information.
- Support provenance verification.
- Support data licensing review.
- Provide references for imported or
  manually maintained records.

Candidate attributes:

- Data source identifier.
- Source name.
- Source type.
- Source URL, if applicable.
- Licensing information or reference.
- Approval status.
- Active status.
- Creation timestamp.
- Update timestamp.

Candidate source types:

- Synthetic dataset.
- Manual administration.
- Approved external dataset.
- Authorized retailer API.
- Authorized product feed.

External retailer integrations shall
remain outside the initial MVP unless
explicitly approved.

Design considerations:

- Data sources shall be identifiable.
- Source approval shall be distinguishable
  from source availability.
- Licensing information shall be documented.
- Source records shall not contain
  external API credentials.
- Detailed product and offer provenance
  cardinalities shall be defined in
  the logical data model.

Relevant requirements:

    FR-015, FR-018
    BR-018, BR-021, BR-052, BR-053

### 2.13 ENT-010 - Product Embeddings

Table name:

    product_embeddings

Owning module:

    Search

Classification:

    Derived Entity

Purpose:

Store vector representations of
searchable product variant information.

Primary responsibilities:

- Associate embeddings with product variants.
- Support semantic similarity search.
- Track embedding model information.
- Track source content versions.
- Identify outdated embeddings.
- Support controlled embedding regeneration.

Candidate attributes:

- Embedding identifier.
- Product variant identifier.
- Embedding vector.
- Embedding model identifier.
- Embedding configuration version.
- Source content hash.
- Processing status.
- Generation timestamp.
- Creation timestamp.
- Update timestamp.

Design considerations:

- Embeddings shall remain derived data.
- The embedding vector type shall use
  the PostgreSQL pgvector extension.
- Vector dimensions shall be compatible
  with the selected embedding model.
- Query and product embeddings shall
  use compatible model configurations.
- Source content changes shall trigger
  the documented refresh policy.
- Embedding failures shall not prevent
  ordinary keyword retrieval.
- Archived and unpublished product
  eligibility shall be checked using
  authoritative catalog information.
- Embedding version and uniqueness
  policies shall be defined in the
  detailed vector storage design.

Relevant requirements:

    FR-010, FR-016, FR-018
    BR-024, BR-031
    DEP-009

### 2.14 Post-MVP Entity Inventory

| ID | Table Name | Classification | Owning Module |
|---|---|---|---|
| ENT-011 | price_history | Historical Entity | Price Tracking |
| ENT-012 | watchlists | Core Business Entity | Price Tracking |
| ENT-013 | watchlist_items | Association Entity | Price Tracking |
| ENT-014 | price_alerts | Core Business Entity | Price Tracking |
| ENT-015 | notifications | Event Entity | Notifications |
| ENT-016 | vendor_memberships | Association Entity | Vendor |
| ENT-017 | audit_logs | Event Entity | Administration |

These entities represent planned
future database capabilities.

Their physical schema definitions
shall be completed before the
corresponding feature implementation.

### 2.15 ENT-011 - Price History

Table name:

    price_history

Purpose:

Maintain historical offer price
observations over time.

Conceptual responsibilities:

- Reference the applicable offer.
- Preserve observed price and currency.
- Preserve observation timestamps.
- Support historical price analysis.
- Support controlled price tracking.

Historical price records shall not
be unnecessarily overwritten by
new observations.

### 2.16 ENT-012 - Watchlists

Table name:

    watchlists

Purpose:

Represent consumer-managed collections
of products or product variants.

Conceptual responsibilities:

- Associate collections with users.
- Maintain collection information.
- Support resource ownership validation.
- Provide references for watchlist items.

### 2.17 ENT-013 - Watchlist Items

Table name:

    watchlist_items

Purpose:

Associate watchlists with selected
products or product variants.

Conceptual responsibilities:

- Connect watchlists and catalog records.
- Prevent unintended duplicate entries.
- Preserve item creation information.
- Support future price tracking features.

The final watched-resource model shall
be defined before implementation.

### 2.18 ENT-014 - Price Alerts

Table name:

    price_alerts

Purpose:

Represent consumer-defined target
price conditions.

Conceptual responsibilities:

- Associate alerts with authorized users.
- Reference watched product resources.
- Store positive target prices.
- Maintain target currency.
- Maintain alert activation status.
- Support controlled alert evaluation.

### 2.19 ENT-015 - Notifications

Table name:

    notifications

Purpose:

Represent generated notification
events and delivery state.

Conceptual responsibilities:

- Associate notifications with recipients.
- Reference triggering business events.
- Maintain delivery status.
- Support controlled retry behavior.
- Prevent unintended duplicate notifications.

### 2.20 ENT-016 - Vendor Memberships

Table name:

    vendor_memberships

Purpose:

Represent authorization relationships
between application users and merchants.

Conceptual responsibilities:

- Associate users with merchants.
- Maintain merchant-specific permissions.
- Maintain membership status.
- Support resource-level vendor authorization.

Identity provider roles alone shall not
establish merchant-specific ownership.

### 2.21 ENT-017 - Audit Logs

Table name:

    audit_logs

Purpose:

Maintain controlled records of
security-sensitive administrative actions.

Conceptual responsibilities:

- Identify the relevant actor.
- Identify the performed operation.
- Identify the affected resource.
- Preserve the event timestamp.
- Support authorized investigation.

Audit records shall exclude passwords,
authentication tokens, API secrets,
and unnecessary sensitive information.

Audit retention and integrity policies
shall be defined before implementation.

### 2.22 Entity Ownership Summary

| Module | MVP Entity Count | Post-MVP Entity Count |
|---|---:|---:|
| Identity | 1 | 0 |
| Catalog | 5 | 0 |
| Offers | 2 | 0 |
| Shared data ingestion infrastructure | 1 | 0 |
| Search | 1 | 0 |
| Price Tracking | 0 | 4 |
| Notifications | 0 | 1 |
| Vendor | 0 | 1 |
| Administration | 0 | 1 |
| Total | 10 | 7 |

Ownership represents logical application
responsibility.

It does not require independent
database deployment for each module.

### 2.23 Entity Naming Conventions

Database table names shall use:

- English names.
- Lowercase characters.
- Snake case.
- Consistent plural naming.

Examples:

    users
    products
    product_variants
    product_identifiers
    product_embeddings

Column names shall use consistent
snake_case naming.

Foreign key columns shall use
descriptive resource references.

Examples:

    product_id
    variant_id
    merchant_id
    category_id
    data_source_id

Final naming conventions for
constraints and indexes shall
be defined in the physical
database design.

### 2.24 Technical Storage Boundaries

The business entity inventory shall
not include every technical storage
structure required by the application.

Potential technical storage structures
may include:

- Alembic migration metadata.
- Database indexes.
- Full-text search representations.
- Dedicated session storage.
- Future durable operation metadata.

Such structures shall be introduced
only when required and shall follow
documented ownership and security
boundaries.

Keycloak shall maintain its own
protected identity storage.

The Keycloak internal database schema
shall not be modeled as SmartShop AI
business entities.

### 2.25 Initial Entity Scope

The initial MVP database design
shall focus on ENT-001 through ENT-010.

ENT-011 through ENT-017 shall remain
conceptual future capabilities.

The entity inventory does not require
all MVP tables to be implemented
during the foundation sprint.

Table implementation shall follow
the approved release roadmap.

### 2.26 Entity Inventory Review Status

Entity identifiers, table names,
and owning modules are aligned
with the initial SDD inventory.

Candidate attributes in this section
represent preliminary design inputs.

Final columns, data types, nullability,
constraints, indexes, and relationship
cardinalities shall be established
in subsequent sections.

---

## 3. Conceptual Data Model

### 3.1 Overview

The conceptual data model defines the
primary business entities and their
relationships within SmartShop AI.

The model shall describe business concepts
independently of database-specific column
types, indexes, and implementation details.

The conceptual model shall remain aligned
with the entity inventory defined in
Section 2 and the database architecture
defined in the SDD.

### 3.2 Conceptual Modeling Objectives

The conceptual model shall support:

- Clear business entity boundaries.
- Explicit entity relationships.
- Consistent relationship cardinalities.
- Mandatory and optional associations.
- Product classification.
- Product variant identification.
- Multi-merchant offer comparison.
- Data provenance.
- Semantic product retrieval.
- Future application extensibility.

### 3.3 Business Domains

The conceptual model shall organize
entities into the following business
domains.

| Domain | Entities |
|---|---|
| Identity | Users |
| Catalog | Categories, Brands, Products, Product Variants, Product Identifiers |
| Offers | Merchants, Offers |
| Data Provenance | Data Sources |
| Semantic Search | Product Embeddings |
| Price Tracking | Price History, Watchlists, Watchlist Items, Price Alerts |
| Notifications | Notifications |
| Vendor Management | Vendor Memberships |
| Administration | Audit Logs |

Identity, Catalog, Offers, Data Provenance,
and Semantic Search represent the initial
MVP business data domains.

Other domains shall be introduced
according to the post-MVP roadmap.

### 3.4 Relationship Cardinality

Relationship cardinality defines the
minimum and maximum number of associated
entity instances.

| Cardinality | Meaning |
|---|---|
| 1..1 | Exactly one |
| 0..1 | Zero or one |
| 0..N | Zero or many |
| 1..N | One or many |

The model shall distinguish between
database-level relationship cardinality
and lifecycle-dependent business rules.

### 3.5 Crow's Foot Notation

The Entity Relationship Diagrams shall
use Crow's Foot notation.

| Symbol | Meaning |
|---|---|
| `||` | Exactly one |
| `o|` | Zero or one, when positioned at the right endpoint |
| `|o` | Zero or one, when positioned at the left endpoint |
| `o{` | Zero or many, when positioned at the right endpoint |
| `}o` | Zero or many, when positioned at the left endpoint |
| `|{` | One or many, when positioned at the right endpoint |
| `}|` | One or many, when positioned at the left endpoint |

Mermaid ER diagrams shall be used
to represent entity relationships.

### 3.6 MVP Conceptual Relationship Inventory

| ID | Parent Entity | Related Entity | Parent per Related | Related per Parent |
|---|---|---|---|---|
| REL-001 | Category | Child Category | 0..1 | 0..N |
| REL-002 | Category | Product | 1..1 | 0..N |
| REL-003 | Brand | Product | 0..1 | 0..N |
| REL-004 | Product | Product Variant | 1..1 | 0..N |
| REL-005 | Product Variant | Product Identifier | 1..1 | 0..N |
| REL-006 | Product Variant | Offer | 1..1 | 0..N |
| REL-007 | Merchant | Offer | 1..1 | 0..N |
| REL-008 | Data Source | Offer | 1..1 | 0..N |
| REL-009 | Product Variant | Product Embedding | 1..1 | 0..N |
| REL-010 | Data Source | Product | 0..1 | 0..N |
| REL-011 | Data Source | Product Identifier | 0..1 | 0..N |
| REL-012 | External Identity | User | 1..1 | 0..1 |

REL-012 represents a cross-system
identity relationship rather than
a physical database foreign key.

REL-010 and REL-011 represent proposed
extensions to the original conceptual
relationship model in the SDD.

These relationships shall support
initial data provenance requirements.

### 3.7 MVP Conceptual Entity Relationship Diagram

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
    PRODUCT_VARIANT ||--o{ PRODUCT_EMBEDDING : has
    DATA_SOURCE |o--o{ PRODUCT : supplies
    DATA_SOURCE |o--o{ PRODUCT_IDENTIFIER : documents
```

The diagram represents the initial
catalog, offer, provenance, and
semantic search relationships.

Users are modeled separately because
the initial MVP does not require
a direct ownership relationship
between consumer accounts and
catalog records.

Administrative authorization is an
application responsibility and does
not require every catalog entity
to reference a user record.

### 3.8 Identity Conceptual Model

The application shall maintain
local user records associated with
external Keycloak identities.

```mermaid
flowchart LR
    IdP["Keycloak Identity"]
    User["Local Application User"]
    API["Application Authorization"]

    IdP -->|Issuer and Subject| User
    User --> API
    IdP -->|Validated Access Token| API
```

Each local application user shall
reference exactly one external
identity under the initial identity
architecture.

An external identity may exist
before local application provisioning.

The external identity reference
shall be unique within its defined
issuer and subject namespace.

Authentication credentials shall remain
under the identity provider's control.

No direct foreign key shall be
created between the application
database and Keycloak's internal
database schema.

### 3.9 Category Hierarchy

Categories may form hierarchical
parent-child relationships.

Each category may have:

- Zero or one parent category.
- Zero or many child categories.

A category without a parent
represents a root category.

Example:

```mermaid
flowchart TD
    Electronics["Electronics"]
    Computers["Computers"]
    Mobile["Mobile Devices"]
    Laptops["Laptops"]
    Desktops["Desktops"]
    Phones["Smartphones"]
    Tablets["Tablets"]

    Electronics --> Computers
    Electronics --> Mobile
    Computers --> Laptops
    Computers --> Desktops
    Mobile --> Phones
    Mobile --> Tablets
```

Category hierarchies shall not
contain self-references or cycles.

The maximum supported hierarchy
depth may be defined according
to product catalog requirements.

### 3.10 Category and Product Relationship

Each product shall belong to
exactly one valid category in
the initial data model.

A category may classify zero
or many products.

A category may exist before
products are assigned to it.

Multiple-category product assignment
shall remain outside the initial
data model unless required by
an approved scope change.

Related business rules:

    BR-008, BR-025

### 3.11 Brand and Product Relationship

Each product may reference
zero or one brand.

A brand may be associated with
zero or many products.

Brand association shall be
optional when reliable brand
information is unavailable.

Unknown brand information shall
not require the creation of
a fabricated brand record.

Related business rules:

    BR-009, BR-013

### 3.12 Product and Product Variant Relationship

Each product variant shall
belong to exactly one product.

A product may contain zero
or many product variants.

The relationship shall support
incremental product creation.

Lifecycle rules:

| Product Status | Variant Requirement |
|---|---|
| Draft | Zero or many variants permitted. |
| Published | At least one eligible variant required. |
| Archived | Existing variants may be retained. |

A product without multiple
configurations may use a single
default variant.

The application shall prevent
publication of products without
an eligible variant.

The application shall also prevent
removal or deactivation of the last
eligible variant of a published
product unless the product is
unpublished or archived in the
same controlled operation.

The lifecycle requirement shall
not be represented solely by
foreign key cardinality.

Related business rules:

    BR-007, BR-010, BR-011, BR-024

### 3.13 Product Variant and Identifier Relationship

Each product identifier record
shall reference exactly one
product variant.

A product variant may have
zero or many external identifiers.

Product identifiers may include:

- Global Trade Item Number (GTIN).
- Manufacturer Part Number (MPN).
- Other approved identifier types.

Identifier availability shall not
be assumed for every product.

External identifiers shall follow
their applicable validation and
uniqueness rules.

Related business rules:

    BR-012, BR-013

### 3.14 Product Variant and Offer Relationship

Each offer shall reference
exactly one product variant.

A product variant may have
zero or many offers.

A variant without an active
offer may remain discoverable
in the product catalog.

The application shall distinguish
product existence from commercial
offer availability.

The AI assistant shall not infer
current stock or price information
from the existence of a product
variant alone.

Related business rules:

    BR-014, BR-019, BR-031, BR-033

### 3.15 Merchant and Offer Relationship

Each offer shall reference
exactly one merchant.

A merchant may publish zero
or many offers.

Merchant records shall remain
independent of consumer accounts.

A merchant shall not be treated
as the owner of the canonical
product definition solely because
it provides an offer.

Related requirements:

    FR-012, FR-015

### 3.16 Product Variant and Merchant Association

Product variants and merchants
have a conceptual many-to-many
relationship.

The offers entity shall represent
this commercial association.

```mermaid
erDiagram
    PRODUCT_VARIANT ||--o{ OFFER : receives
    MERCHANT ||--o{ OFFER : publishes
```

The offers entity shall contain
additional commercial information
including:

- Price.
- Currency.
- Availability.
- Shipping cost.
- Merchant listing reference.
- Observation timestamp.
- Source reference.
- Demonstration and verification information.

The combination of product variant
and merchant shall not automatically
be considered unique.

A merchant may maintain multiple
legitimate listings for the same
product variant.

Listing uniqueness shall follow
the documented offer identity policy.

### 3.17 Data Source and Offer Relationship

Every offer shall reference
exactly one data source.

A data source may supply zero
or many offer records.

The relationship shall preserve
the origin of commercial information.

Data source information shall
support:

- Provenance tracking.
- Synthetic data identification.
- External data approval.
- Licensing review.
- Offer verification policies.

A data source reference alone
shall not establish that a price
is current or verified.

Related business rules:

    BR-018, BR-021, BR-052, BR-053

### 3.18 Data Source and Product Relationship

A canonical product may reference
zero or one primary data source
in the initial model.

A data source may be associated
with zero or many product records.

The primary source relationship
shall represent initial product
provenance.

It shall not be interpreted as
complete field-level provenance
for every product attribute.

Products created through manual
administration should reference
an approved manual source where
practical.

Future multi-source provenance
may require a separate association
entity.

The optional primary data source relationship
shall not permit imported or externally sourced
products to bypass provenance requirements.

Before publication, the Catalog Module shall
verify that externally sourced product data
has an approved and traceable origin.

Products without a primary data source reference
shall be permitted only under an explicitly
approved manual data entry policy.

Missing provenance shall not be interpreted
as automatic source approval.


### 3.19 Data Source and Product Identifier Relationship

A product identifier may reference
zero or one data source.

A data source may document zero
or many product identifiers.

The source reference shall support
identifier matching and conflict
investigation.

The final physical model shall
define when a source reference
is mandatory for imported identifiers.

### 3.20 Product Variant and Embedding Relationship

Each embedding record shall
reference exactly one product variant.

A product variant may have
zero or many embedding records.

Multiple records may represent:

- Different embedding models.
- Different model versions.
- Different embedding configurations.
- Different source content versions.

The application shall select only
compatible and eligible embeddings
for semantic retrieval.

Embeddings shall not become an
independent source of product truth.

The absence of a valid embedding
shall not prevent ordinary
keyword-based product discovery.

Related requirements:

    FR-010, FR-018, DEP-009

### 3.21 Conceptual Product Example

The following example illustrates
a canonical product with multiple
configurations.

| Entity | Example |
|---|---|
| Category | Laptops |
| Brand | Demo Brand |
| Product | Demo Laptop Pro |
| Variant A | 16 GB RAM, 512 GB SSD |
| Variant B | 24 GB RAM, 1 TB SSD |
| Merchant A | Demo Retailer A |
| Merchant B | Demo Retailer B |
| Offer A | Variant B, Merchant A, CHF 1,799.00 |
| Offer B | Variant B, Merchant B, CHF 1,849.00 |
| Data Source | Approved Synthetic Catalog |

All example data is synthetic.

Product configurations and commercial
offers shall remain separate
business concepts.

### 3.22 Conceptual Product Relationship Example

```mermaid
flowchart TD
    Category["Category: Laptops"]
    Brand["Brand: Demo Brand"]
    Product["Product: Demo Laptop Pro"]

    VariantA["Variant A: 16 GB / 512 GB"]
    VariantB["Variant B: 24 GB / 1 TB"]

    OfferA["Offer A: CHF 1,799"]
    OfferB["Offer B: CHF 1,849"]

    MerchantA["Demo Retailer A"]
    MerchantB["Demo Retailer B"]
    Source["Synthetic Data Source"]
    Embedding["Variant B Embedding"]

    Category --> Product
    Brand --> Product

    Product --> VariantA
    Product --> VariantB

    VariantB --> OfferA
    VariantB --> OfferB

    MerchantA --> OfferA
    MerchantB --> OfferB

    Source --> OfferA
    Source --> OfferB

    VariantB --> Embedding
```

The example illustrates how
equivalent product configurations
can be compared across merchants
without duplicating product data.

### 3.23 Optional and Mandatory Relationships

The initial data model shall
distinguish optional associations
from mandatory associations.

| Relationship | Association Requirement |
|---|---|
| Category to parent category | Optional |
| Product to category | Mandatory |
| Product to brand | Optional |
| Product to primary data source | Optional |
| Variant to product | Mandatory |
| Identifier to variant | Mandatory |
| Identifier to data source | Optional |
| Offer to variant | Mandatory |
| Offer to merchant | Mandatory |
| Offer to data source | Mandatory |
| Embedding to variant | Mandatory |

Optional relationships shall not
require fabricated placeholder
records.

Mandatory relationships shall be
protected through appropriate
database constraints.

### 3.24 Conceptual Lifecycle Boundaries

The model shall distinguish
the lifecycle of related entities.

Product lifecycle:

    Draft -> Published -> Archived

The application may also support
controlled transitions from
Published to Draft.

Offer lifecycle:

    Active -> Inactive

Offer availability shall be treated
as a separate commercial property.

An active offer may temporarily
be unavailable or out of stock.

Embedding lifecycle:

    Pending -> Ready
    Pending -> Failed
    Ready -> Stale

Embedding eligibility shall depend
on compatible model configuration,
current source content, and
authoritative catalog status.

Final lifecycle transitions and
valid status values shall be
defined in the detailed schema
and constraint design.

### 3.25 Post-MVP Relationship Inventory

| ID | Parent Entity | Related Entity | Proposed Cardinality |
|---|---|---|---|
| REL-013 | Offer | Price History | 1 to 0..N |
| REL-014 | User | Watchlist | 1 to 0..N |
| REL-015 | Watchlist | Watchlist Item | 1 to 0..N |
| REL-016 | Product Variant | Watchlist Item | 1 to 0..N |
| REL-017 | User | Price Alert | 1 to 0..N |
| REL-018 | Product Variant | Price Alert | 1 to 0..N |
| REL-019 | Price Alert | Notification | 0..1 to 0..N |
| REL-020 | User | Notification | 1 to 0..N |
| REL-021 | User | Vendor Membership | 1 to 0..N |
| REL-022 | Merchant | Vendor Membership | 1 to 0..N |
| REL-023 | User | Audit Log | 0..1 to 0..N |

Post-MVP relationships are preliminary.

The watched resource granularity,
notification event structure,
and audit actor retention policy
shall be finalized before the
associated features are implemented.

### 3.26 Post-MVP Conceptual Diagram

```mermaid
erDiagram
    OFFER ||--o{ PRICE_HISTORY : records

    USER ||--o{ WATCHLIST : owns
    WATCHLIST ||--o{ WATCHLIST_ITEM : contains
    PRODUCT_VARIANT ||--o{ WATCHLIST_ITEM : identifies

    USER ||--o{ PRICE_ALERT : creates
    PRODUCT_VARIANT ||--o{ PRICE_ALERT : monitors

    PRICE_ALERT |o--o{ NOTIFICATION : triggers
    USER ||--o{ NOTIFICATION : receives

    USER ||--o{ VENDOR_MEMBERSHIP : has
    MERCHANT ||--o{ VENDOR_MEMBERSHIP : grants

    USER |o--o{ AUDIT_LOG : performs
```

The initial conceptual proposal
uses variant-level watchlist items
and price alerts to preserve
configuration-specific price
tracking.

This choice remains subject
to future requirements review.

The proposed notification relationship
represents price alert notifications.

Additional notification event types
may require an expanded design.

Audit events may have no local user
reference when generated by a system
operation or when permitted by the
future retention policy.

Post-MVP tables shall not be
implemented during SSAI-004.

### 3.27 Relationship Integrity Principles

The conceptual data model shall
preserve the following principles:

- Every variant belongs to one product.
- Every offer belongs to one variant.
- Every offer belongs to one merchant.
- Every offer has an identifiable source.
- Every embedding belongs to one variant.
- Category hierarchies shall remain acyclic.
- Published products require eligible variants.
- Optional information shall remain optional.
- Derived data shall not replace source records.
- Application permissions shall be enforced
  independently of relationship existence.

### 3.28 Conceptual Model Traceability

| Design Area | Related Requirements |
|---|---|
| Local identity model | FR-001, FR-002, FR-003, FR-031 |
| Product classification | FR-006, BR-008, BR-009 |
| Product and variant separation | FR-013, BR-010 |
| Product lifecycle | FR-005, BR-011, BR-024 |
| External product identifiers | BR-012, BR-013 |
| Multi-merchant comparison | FR-012, FR-015, BR-014 |
| Commercial data integrity | BR-015 through BR-023 |
| Semantic retrieval | FR-010, DEP-009 |
| Grounded AI recommendations | FR-018, FR-019, FR-020 |
| Data provenance | BR-018, BR-021, BR-052, BR-053 |
| Future price tracking | FR-023 through FR-027 |
| Future vendor capabilities | FR-028, FR-029, FR-030 |

### 3.29 Conceptual Design Review

The conceptual model defines the
initial entity relationships and
business boundaries.

The detailed logical model shall
translate these relationships into
attributes, primary keys, foreign
keys, and candidate keys.

The physical model shall establish
the PostgreSQL-specific implementation.

The conceptual model remains subject
to requirements review and
architecture decision approval.

---

## 4. Logical Data Model

### 4.1 Overview

The logical data model defines
the attributes, identifiers,
relationships, and integrity
requirements of the SmartShop AI
database entities.

The logical model shall remain
independent of exact PostgreSQL
column types and index implementation.

The model shall provide the
foundation for the physical
database schema.

### 4.2 Logical Modeling Principles

The logical data model shall follow
these principles:

- Every core entity shall have
  a stable internal identifier.
- Relationships shall use explicit
  references.
- Mandatory attributes shall be
  distinguishable from optional
  attributes.
- Candidate keys shall reflect
  documented business uniqueness.
- External identifiers shall not
  replace stable application
  identifiers without justification.
- Repeated business information
  shall be normalized where practical.
- Derived information shall remain
  distinguishable from authoritative
  information.
- Missing information shall remain
  explicitly unknown.
- Entity ownership shall remain
  consistent with application
  module boundaries.

### 4.3 Attribute Notation

The following conventions shall
be used throughout the logical
entity definitions.

| Notation | Meaning |
|---|---|
| PK | Primary key |
| FK | Foreign key |
| AK | Alternate candidate key |
| UQ | Unique constraint candidate |
| Required | Attribute must contain a valid value |
| Optional | Attribute may be absent |
| Conditional | Attribute requirement depends on business state |
| Derived | Value is generated or calculated from other information |

The final physical model shall
translate these logical requirements
into concrete database definitions.

A unique constraint candidate
shall not be interpreted as an
approved global uniqueness policy
until its business scope is defined.

### 4.4 Primary Key Strategy

Core MVP entities shall use
surrogate primary identifiers.

UUID is the proposed physical
representation of these identifiers.

The initial UUID generation
strategy may use UUID version 4.

Primary identifiers shall:

- Be unique.
- Remain stable throughout the
  entity lifecycle.
- Not depend on editable names.
- Not depend on external commercial
  identifiers.
- Support reliable foreign key
  references.

UUID identifiers shall not be
treated as an authorization
mechanism.

### 4.5 Natural and Alternate Keys

Natural business identifiers
may be represented through
additional unique constraints.

Potential alternate keys include:

- External identity issuer and subject.
- Normalized brand names.
- Category URL slugs.
- Product URL slugs.
- Merchant URL slugs.
- Validated identifier namespaces.
- Merchant listing identifiers.
- Embedding configuration identities.

Business key changes shall not
require changes to the entity's
primary identifier.

Nullable attributes shall not
automatically be classified as
complete candidate keys.

### 4.6 ENT-001 - Users Logical Model

Owning module:

    Identity

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Stable application user identifier. |
| external_issuer | AK-1 | Required | Trusted identity issuer. |
| external_subject | AK-1 | Required | Subject identifier from the identity provider. |
| email | UQ candidate | Required | Registered account email. |
| display_name | - | Optional | User display name. |
| status | - | Required | Local account status. |
| created_at | - | Required | Record creation timestamp. |
| updated_at | - | Required | Last record update timestamp. |

Proposed alternate key:

    (external_issuer, external_subject)

The external issuer and subject
combination shall identify one
local application user.

Email uniqueness shall remain
consistent with BR-001 and the
identity provider configuration.

Email normalization and
synchronization policies shall
be documented before implementation.

Passwords, password hashes, and
unrestricted identity tokens shall
not be stored in the users table.

The identity provider shall remain
authoritative for authentication
credentials and identity-managed roles.

Local account status may impose
additional application access
restrictions.

Local status shall not override
a failed identity validation.

### 4.7 ENT-002 - Categories Logical Model

Owning module:

    Catalog

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Category identifier. |
| parent_id | FK | Optional | Parent category reference. |
| name | - | Required | Category display name. |
| slug | AK | Required | Unique category URL identifier. |
| description | - | Optional | Category description. |
| is_active | - | Required | Category active status. |
| attribute_schema | - | Optional | Category-specific attribute definitions. |
| created_at | - | Required | Creation timestamp. |
| updated_at | - | Required | Last update timestamp. |

Foreign key:

    parent_id -> categories.id

Proposed alternate key:

    slug

The parent reference shall be
optional for root categories.

Category hierarchy validation shall
prevent self-reference and cycles.

The attribute_schema representation
shall be finalized in Section 11.

A category slug shall be stable
or receive a documented update
and redirect policy.

The proposed initial model uses
globally unique category slugs.

### 4.8 ENT-003 - Brands Logical Model

Owning module:

    Catalog

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Brand identifier. |
| name | - | Required | Brand display name. |
| normalized_name | UQ candidate | Required | Normalized brand matching value. |
| slug | AK | Required | Brand URL identifier. |
| website_url | - | Optional | Official brand website. |
| created_at | - | Required | Creation timestamp. |
| updated_at | - | Required | Last update timestamp. |

Proposed alternate key:

    slug

Proposed uniqueness candidate:

    normalized_name

Brand name normalization shall
use documented matching rules.

Brand name similarity alone shall
not automatically establish that
two business entities are identical.

Conflicting brand identities shall
be handled through controlled
catalog administration.

### 4.9 ENT-004 - Products Logical Model

Owning module:

    Catalog

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Canonical product identifier. |
| category_id | FK | Required | Product category reference. |
| brand_id | FK | Optional | Product brand reference. |
| data_source_id | FK | Optional | Primary provenance reference. |
| name | - | Required | Canonical product name. |
| slug | AK | Required | Product URL identifier. |
| model_name | - | Optional | Manufacturer model information. |
| description | - | Optional | Shared product description. |
| status | - | Required | Product publication status. |
| created_at | - | Required | Creation timestamp. |
| updated_at | - | Required | Last update timestamp. |
| archived_at | - | Conditional | Product archival timestamp. |

Foreign keys:

    category_id -> categories.id
    brand_id -> brands.id
    data_source_id -> data_sources.id

Proposed alternate key:

    slug

Product names shall not be
assumed to be globally unique.

Product deduplication shall consider
validated identifiers, brand,
model information, and documented
matching rules.

A published product shall contain
at least one eligible product
variant.

Archived products shall be excluded
from public retrieval.

The archived_at attribute shall
remain consistent with the defined
product lifecycle policy.

### 4.10 ENT-005 - Product Variants Logical Model

Owning module:

    Catalog

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Variant identifier. |
| product_id | FK | Required | Parent product reference. |
| name | - | Required | Variant display name. |
| model_reference | - | Optional | Manufacturer configuration reference. |
| attributes | - | Required | Validated variant specifications. |
| configuration_key | UQ candidate | Conditional | Normalized configuration identity. |
| is_active | - | Required | Variant eligibility status. |
| created_at | - | Required | Creation timestamp. |
| updated_at | - | Required | Last update timestamp. |

Foreign key:

    product_id -> products.id

Proposed composite uniqueness
candidate:

    (product_id, configuration_key)

The configuration key may identify
a normalized combination of
configuration-defining attributes.

The key shall not be generated
from every arbitrary descriptive
attribute without a documented
identity policy.

A change to a material configuration
attribute may represent a different
product variant rather than an
ordinary attribute update.

Configuration identity, hashing,
and collision handling shall be
evaluated in the attribute design.

Unknown attributes shall remain
explicitly unknown.

Variant attributes shall use
consistent category-specific
names, types, and measurement units.

### 4.11 ENT-006 - Product Identifiers Logical Model

Owning module:

    Catalog

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Identifier record ID. |
| variant_id | FK | Required | Product variant reference. |
| data_source_id | FK | Optional | Identifier provenance reference. |
| identifier_type | - | Required | Approved identifier type. |
| identifier_value | - | Required | Original identifier representation. |
| normalized_value | - | Required | Validated matching representation. |
| identifier_namespace | - | Required | Identifier uniqueness scope. |
| created_at | - | Required | Creation timestamp. |
| updated_at | - | Required | Last update timestamp. |

Foreign keys:

    variant_id -> product_variants.id
    data_source_id -> data_sources.id

Proposed scoped uniqueness key:

    (
        identifier_type,
        identifier_namespace,
        normalized_value
    )

The identifier namespace shall
be derived from validated
business context.

Examples:

- Global namespace for GTIN.
- Manufacturer or brand namespace
  for an appropriately scoped MPN.
- Source-specific namespace for
  approved source-local identifiers.

GTIN values shall preserve leading
zeros and follow applicable
validation rules.

MPN uniqueness shall not be
assumed outside its validated
manufacturer namespace.

The final unique constraint
strategy shall account for
identifier type and namespace
semantics.

Identifiers with unresolved
uniqueness scope shall not be
accepted as globally authoritative
matching keys.

### 4.12 ENT-007 - Merchants Logical Model

Owning module:

    Offers

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Merchant identifier. |
| name | - | Required | Merchant display name. |
| slug | AK | Required | Merchant URL identifier. |
| website_url | - | Optional | Merchant website. |
| country_code | - | Required | Merchant country reference. |
| is_active | - | Required | Merchant active status. |
| created_at | - | Required | Creation timestamp. |
| updated_at | - | Required | Last update timestamp. |

Proposed alternate key:

    slug

Merchant names and website domains
shall not automatically be
treated as globally unique
business identifiers.

Merchant identity normalization
shall be documented before
external retailer integration.

The initial market configuration
shall support Switzerland.

### 4.13 ENT-008 - Offers Logical Model

Owning module:

    Offers

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Offer identifier. |
| variant_id | FK | Required | Product variant reference. |
| merchant_id | FK | Required | Merchant reference. |
| data_source_id | FK | Required | Offer data source reference. |
| external_offer_id | UQ candidate | Optional | Source-provided listing identifier. |
| offer_url | - | Required | Merchant listing URL or approved demo reference. |
| price | - | Required | Observed product price. |
| currency | - | Required | Price currency. |
| shipping_cost | - | Optional | Known shipping amount. |
| availability_status | - | Required | Observed availability state. |
| verification_status | - | Required | Offer verification state. |
| is_demo | - | Required | Demonstration data indicator. |
| is_active | - | Required | Offer lifecycle status. |
| observed_at | - | Required | Price observation timestamp. |
| verified_at | - | Conditional | Applicable verification timestamp. |
| created_at | - | Required | Creation timestamp. |
| updated_at | - | Required | Last update timestamp. |

Foreign keys:

    variant_id -> product_variants.id
    merchant_id -> merchants.id
    data_source_id -> data_sources.id

Proposed listing uniqueness
candidate when an external
identifier is available:

    (
        merchant_id,
        data_source_id,
        external_offer_id
    )

The combination of merchant_id
and variant_id shall not be
globally unique.

Multiple valid listings may exist
for the same merchant and
product variant.

Listings without external offer
identifiers shall follow a
documented URL or source-specific
matching policy.

The price attribute shall contain
a valid positive monetary amount.

Shipping costs shall be optional.

A null shipping_cost shall
represent unknown information.

A zero shipping_cost shall
represent a known zero cost.

Shipping cost shall use the
same currency as the offer
under the initial model.

The is_demo indicator shall
remain consistent with source
provenance.

Demonstration offers shall not
be presented as verified current
retailer observations.

The verification timestamp and
verification status shall remain
consistent.

Offer freshness shall be evaluated
using observed_at and the
applicable freshness policy.

Freshness may be calculated
dynamically rather than persisted
as an independently editable field.

### 4.14 ENT-009 - Data Sources Logical Model

Owning module:

    Shared data ingestion infrastructure

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Source identifier. |
| name | - | Required | Source display name. |
| source_key | AK | Required | Stable source reference. |
| source_type | - | Required | Source classification. |
| source_url | - | Optional | External source location. |
| license_reference | - | Conditional | License or usage authorization reference. |
| approval_status | - | Required | Source approval state. |
| is_active | - | Required | Source operational status. |
| created_at | - | Required | Creation timestamp. |
| updated_at | - | Required | Last update timestamp. |

Proposed alternate key:

    source_key

The source key shall provide
a stable reference independent
of editable source display names.

External source records shall
contain sufficient licensing
or authorization information
before production use.

Source approval and source
availability shall remain
separate properties.

A source shall not contain
API credentials or secrets.

### 4.15 ENT-010 - Product Embeddings Logical Model

Owning module:

    Search

| Attribute | Key Role | Requirement | Description |
|---|---|---|---|
| id | PK | Required | Embedding record identifier. |
| variant_id | FK | Required | Product variant reference. |
| embedding | - | Conditional | Generated vector representation. |
| model_id | - | Required | Embedding model identifier. |
| model_version | - | Required | Embedding model version. |
| configuration_version | - | Required | Embedding configuration version. |
| content_hash | - | Required | Source content fingerprint. |
| status | - | Required | Embedding processing status. |
| generated_at | - | Conditional | Successful generation timestamp. |
| created_at | - | Required | Creation timestamp. |
| updated_at | - | Required | Last update timestamp. |

Foreign key:

    variant_id -> product_variants.id

Proposed composite alternate key:

    (
        variant_id,
        model_id,
        model_version,
        configuration_version,
        content_hash
    )

The composite key shall support
idempotent generation for the
same variant, source content,
and embedding configuration.

Pending or failed embedding
records may have no vector.

Ready embedding records shall
contain a valid vector and
successful generation timestamp.

The retrieval process shall
exclude incompatible, incomplete,
or stale embedding records.

An embedding configuration
shall identify the applicable
vector dimensions, source
representation, and model
settings.

The vector dimension and
model migration strategy shall
be finalized in Section 13.

### 4.16 Primary Key Inventory

| Entity | Primary Key | Proposed Identifier Strategy |
|---|---|---|
| users | id | UUID |
| categories | id | UUID |
| brands | id | UUID |
| products | id | UUID |
| product_variants | id | UUID |
| product_identifiers | id | UUID |
| merchants | id | UUID |
| offers | id | UUID |
| data_sources | id | UUID |
| product_embeddings | id | UUID |

All initial MVP entities shall
use stable surrogate primary
identifiers.

### 4.17 Foreign Key Inventory

| ID | Child Entity | Foreign Key | Referenced Entity | Required |
|---|---|---|---|---|
| FK-001 | categories | parent_id | categories.id | No |
| FK-002 | products | category_id | categories.id | Yes |
| FK-003 | products | brand_id | brands.id | No |
| FK-004 | products | data_source_id | data_sources.id | No |
| FK-005 | product_variants | product_id | products.id | Yes |
| FK-006 | product_identifiers | variant_id | product_variants.id | Yes |
| FK-007 | product_identifiers | data_source_id | data_sources.id | No |
| FK-008 | offers | variant_id | product_variants.id | Yes |
| FK-009 | offers | merchant_id | merchants.id | Yes |
| FK-010 | offers | data_source_id | data_sources.id | Yes |
| FK-011 | product_embeddings | variant_id | product_variants.id | Yes |

The MVP logical model contains
eleven internal foreign key
relationships.

External Keycloak identity
references shall not be
represented as database foreign
keys.

### 4.18 Candidate and Alternate Key Inventory

| ID | Entity | Proposed Business Key | Status |
|---|---|---|---|
| UK-001 | users | external_issuer, external_subject | Required |
| UK-002 | users | normalized email identity | Policy required |
| UK-003 | categories | slug | Proposed |
| UK-004 | brands | slug | Proposed |
| UK-005 | brands | normalized_name | Matching policy required |
| UK-006 | products | slug | Proposed |
| UK-007 | product_variants | product_id, configuration_key | Identity policy required |
| UK-008 | product_identifiers | identifier_type, identifier_namespace, normalized_value | Namespace policy required |
| UK-009 | merchants | slug | Proposed |
| UK-010 | offers | merchant_id, data_source_id, external_offer_id | Conditional uniqueness |
| UK-011 | data_sources | source_key | Proposed |
| UK-012 | product_embeddings | variant_id, model_id, model_version, configuration_version, content_hash | Proposed |

The inventory includes both
complete candidate keys and
conditional uniqueness candidates.

The final schema shall distinguish
unconditional unique constraints
from conditional or partial
unique indexes.

### 4.19 Composite Key Strategy

Composite keys shall represent
business uniqueness when a
single attribute is insufficient.

For example, external identity
subjects may only be unique
within their identity issuer.

    external_issuer + external_subject

Similarly, a product embedding
shall be identified by the
applicable variant, model,
configuration, and content version.

Composite business keys shall
complement surrogate primary keys.

Composite business uniqueness
shall not require every related
entity to use a composite
foreign key.

### 4.20 Logical Entity Relationship Diagram

```mermaid
erDiagram
    USERS {
        identifier id PK
        text external_issuer
        text external_subject
        text email
        text display_name
        status status
    }

    CATEGORIES {
        identifier id PK
        identifier parent_id FK
        text name
        text slug
        boolean is_active
        object attribute_schema
    }

    BRANDS {
        identifier id PK
        text name
        text normalized_name
        text slug
        text website_url
    }

    PRODUCTS {
        identifier id PK
        identifier category_id FK
        identifier brand_id FK
        identifier data_source_id FK
        text name
        text slug
        text model_name
        status status
    }

    PRODUCT_VARIANTS {
        identifier id PK
        identifier product_id FK
        text name
        text model_reference
        object attributes
        text configuration_key
        boolean is_active
    }

    PRODUCT_IDENTIFIERS {
        identifier id PK
        identifier variant_id FK
        identifier data_source_id FK
        text identifier_type
        text identifier_value
        text normalized_value
        text identifier_namespace
    }

    MERCHANTS {
        identifier id PK
        text name
        text slug
        text website_url
        text country_code
        boolean is_active
    }

    OFFERS {
        identifier id PK
        identifier variant_id FK
        identifier merchant_id FK
        identifier data_source_id FK
        text external_offer_id
        text offer_url
        decimal price
        text currency
        decimal shipping_cost
        status availability_status
        status verification_status
        boolean is_demo
        boolean is_active
        datetime observed_at
        datetime verified_at
    }

    DATA_SOURCES {
        identifier id PK
        text name
        text source_key
        text source_type
        text license_reference
        status approval_status
        boolean is_active
    }

    PRODUCT_EMBEDDINGS {
        identifier id PK
        identifier variant_id FK
        vector embedding
        text model_id
        text model_version
        text configuration_version
        text content_hash
        status status
        datetime generated_at
    }

    CATEGORIES |o--o{ CATEGORIES : contains
    CATEGORIES ||--o{ PRODUCTS : classifies
    BRANDS |o--o{ PRODUCTS : identifies

    DATA_SOURCES |o--o{ PRODUCTS : supplies

    PRODUCTS ||--o{ PRODUCT_VARIANTS : contains

    PRODUCT_VARIANTS ||--o{ PRODUCT_IDENTIFIERS : has
    DATA_SOURCES |o--o{ PRODUCT_IDENTIFIERS : documents

    PRODUCT_VARIANTS ||--o{ OFFERS : receives
    MERCHANTS ||--o{ OFFERS : publishes
    DATA_SOURCES ||--o{ OFFERS : supplies

    PRODUCT_VARIANTS ||--o{ PRODUCT_EMBEDDINGS : has
```

The diagram uses logical attribute
types rather than final PostgreSQL
column definitions.

Common timestamps and selected
descriptive attributes are omitted
from the diagram for readability.

The entity attribute tables
remain the more complete logical
attribute reference.

### 4.21 Logical Attribute Categories

| Category | Examples |
|---|---|
| Identity | id, external_subject |
| Reference | product_id, category_id, merchant_id |
| Descriptive | name, description, display_name |
| Commercial | price, currency, shipping_cost |
| Lifecycle | status, is_active, archived_at |
| Provenance | data_source_id, source_type, license_reference |
| Verification | verification_status, verified_at |
| Temporal | created_at, updated_at, observed_at |
| Derived | embedding, content_hash, configuration_key |

Attribute categories shall support
consistent naming and validation.

### 4.22 Mandatory and Optional Attributes

Mandatory attributes shall contain
valid business information.

Optional attributes shall represent
information that may legitimately
be unavailable.

Examples:

| Attribute | Reason for Optionality |
|---|---|
| categories.parent_id | Root categories have no parent. |
| products.brand_id | Brand information may be unknown. |
| products.description | Descriptive information may be unavailable. |
| offers.shipping_cost | Shipping cost may be unknown. |
| offers.external_offer_id | External listing identifiers may be unavailable. |
| product_identifiers.data_source_id | Some identifiers may be manually recorded. |

Optional values shall not be
replaced by arbitrary empty
strings, zero values, or
fabricated reference records.

### 4.23 Derived Attribute Strategy

The logical model shall identify
attributes that may be derived
from other information.

| Derived Information | Source |
|---|---|
| Lowest eligible offer price | Eligible offer records |
| Offer freshness status | Observation timestamp and freshness policy |
| Product search representation | Product and variant information |
| Product embedding | Approved source content and embedding model |
| Product ranking score | User criteria and eligible product data |
| Total offer cost | Price and known shipping cost |

Derived information shall not
be independently editable unless
an approved design explicitly
requires materialization.

A total offer cost shall remain
unknown when a required shipping
cost is unknown.

Cached or materialized values
shall have defined refresh and
consistency policies.

### 4.24 Logical Lifecycle Attributes

The logical model shall use
explicit lifecycle attributes.

| Entity | Lifecycle Attribute |
|---|---|
| users | status |
| categories | is_active |
| products | status |
| product_variants | is_active |
| merchants | is_active |
| offers | is_active |
| data_sources | approval_status, is_active |
| product_embeddings | status |

Offer availability shall remain
separate from offer lifecycle.

Offer verification shall remain
separate from availability.

The physical model shall define
valid values and allowed
transitions.

### 4.25 Relationship Integrity

Mandatory relationships shall
prevent orphaned business records.

Examples include:

- Product without a valid category.
- Variant without an existing product.
- Identifier without an existing variant.
- Offer without an existing merchant.
- Offer without an existing source.
- Embedding without an existing variant.

Foreign key constraints shall
enforce the existence of referenced
records.

Cross-entity lifecycle rules shall
also be enforced by application
services and appropriate
transactional controls.

### 4.26 Deletion and Archival Strategy

The logical model shall distinguish
physical deletion from business
archival.

Products shall generally use
controlled archival when referenced
by important business data.

Merchants and sources may use
deactivation rather than
unrestricted deletion.

Derived embeddings may be removed
when no longer required, subject
to the approved regeneration
strategy.

User deletion shall follow the
applicable privacy and retention
requirements.

Foreign key deletion actions
shall be defined in Section 8.

Unrestricted cascading deletion
shall not be used as a general
business record deletion strategy.

### 4.27 Logical Normalization Strategy

The logical model shall separate
business information according
to its ownership and functional
dependencies.

Examples include:

- Brand information belongs to brands.
- Category information belongs to categories.
- Shared model information belongs to products.
- Configuration specifications belong to variants.
- Merchant information belongs to merchants.
- Commercial prices belong to offers.
- Data origin belongs to data_sources.
- Vector representations belong to product_embeddings.

Business facts shall not be
unnecessarily duplicated across
related entities.

Flexible attribute storage shall
remain subject to documented
validation and consistency rules.

Detailed normalization analysis
shall be provided in Section 10.

### 4.28 Logical Query Support

The logical model shall support
the following application
query patterns.

| ID | Query Pattern | Principal Entities |
|---|---|---|
| LQ-001 | Retrieve products by category | categories, products |
| LQ-002 | Retrieve products by brand | brands, products |
| LQ-003 | Retrieve product variants | products, product_variants |
| LQ-004 | Find a product by GTIN or MPN | product_identifiers, product_variants |
| LQ-005 | Compare offers for one variant | product_variants, offers, merchants |
| LQ-006 | Filter variants by specifications | product_variants |
| LQ-007 | Retrieve offer provenance | offers, data_sources |
| LQ-008 | Retrieve compatible embeddings | product_embeddings, product_variants |
| LQ-009 | Resolve local application identity | users |
| LQ-010 | Retrieve eligible AI recommendation evidence | products, product_variants, offers, merchants, data_sources |

These query patterns shall guide
the subsequent physical schema
and indexing strategy.

### 4.29 Logical Data Model Open Decisions

The following register preserves open decisions
identified during logical data modeling.

The LOG-OD identifiers represent preliminary
logical design decisions.

The consolidated DB-OD register in Section 18.26
shall remain authoritative for implementation
decision tracking.

| ID | Decision | Required Before |
|---|---|---|
| LOG-OD-001 | Email normalization and identity synchronization | Identity implementation |
| LOG-OD-002 | Brand normalization and collision resolution | Catalog implementation |
| LOG-OD-003 | Category-specific attribute schema | Catalog implementation |
| LOG-OD-004 | Variant configuration identity | Catalog implementation |
| LOG-OD-005 | Identifier namespace and uniqueness policy | Identifier implementation |
| LOG-OD-006 | Offer identity when external identifiers are unavailable | Offer implementation |
| LOG-OD-007 | Offer verification and freshness policy | Product comparison release |
| LOG-OD-008 | Multi-source and field-level provenance requirements | External data integration |
| LOG-OD-009 | Embedding model and vector dimensions | Semantic search implementation |
| LOG-OD-010 | Embedding version retention | Semantic search implementation |
| LOG-OD-011 | Foreign key deletion actions | Physical schema implementation |
| LOG-OD-012 | User data deletion and retention | Identity and production privacy review |

Preliminary decisions shall be reconciled with
the applicable final design decisions and the
consolidated open decision register.

Historical logical design identifiers shall
not be interpreted as additional DB-OD entries.

Any unresolved decision without a corresponding
consolidated entry shall receive explicit review
before implementation.


### 4.30 Logical Model Review

The initial logical model defines:

- Ten MVP business entities.
- Ten surrogate primary keys.
- Eleven internal foreign keys.
- Twelve proposed business
  uniqueness rules.
- Explicit optional and
  mandatory attributes.
- Initial lifecycle boundaries.
- Initial query patterns.
- Documented open decisions.

The final PostgreSQL column types,
nullability constraints, default
values, uniqueness enforcement,
and indexes shall be defined
in subsequent sections.

The logical model shall remain
subject to requirements and
architecture consistency review.

---

## 5. Entity Relationship Diagram (ERD)

### 5.1 Overview

This section consolidates the conceptual
and logical database models into a
unified Entity Relationship Diagram.

The ERD shall serve as the primary
reference for database entity
relationships and referential integrity.

The diagram shall remain consistent
with the entity inventory and logical
attribute definitions established in
Sections 2, 3, and 4.

### 5.2 ERD Objectives

The Entity Relationship Diagram shall:

- Represent all MVP business entities.
- Identify primary and foreign keys.
- Represent relationship cardinalities.
- Distinguish mandatory and optional relationships.
- Document entity dependencies.
- Support database implementation planning.
- Support migration dependency analysis.
- Support relational integrity verification.
- Provide a foundation for future schema evolution.

### 5.3 ERD Notation

The ERD shall use Crow's Foot notation.

| Notation | Meaning |
|---|---|
| PK | Primary key |
| FK | Foreign key |
| UK | Unique key |
| 1..1 | Exactly one |
| 0..1 | Zero or one |
| 0..N | Zero or many |
| 1..N | One or many |

Composite uniqueness constraints
shall be documented separately
where individual UK annotations
could be misleading.

Relationship diagrams shall not
replace the complete column and
constraint definitions.

### 5.4 MVP Entity Relationship Diagram

```mermaid
erDiagram
    USERS {
        uuid id PK
        text external_issuer
        text external_subject
        varchar email
        varchar display_name
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    CATEGORIES {
        uuid id PK
        uuid parent_id FK
        varchar name
        varchar slug UK
        text description
        boolean is_active
        jsonb attribute_schema
        timestamptz created_at
        timestamptz updated_at
    }

    BRANDS {
        uuid id PK
        varchar name
        varchar normalized_name
        varchar slug UK
        text website_url
        timestamptz created_at
        timestamptz updated_at
    }

    PRODUCTS {
        uuid id PK
        uuid category_id FK
        uuid brand_id FK
        uuid data_source_id FK
        varchar name
        varchar slug UK
        varchar model_name
        text description
        varchar status
        timestamptz created_at
        timestamptz updated_at
        timestamptz archived_at
    }

    PRODUCT_VARIANTS {
        uuid id PK
        uuid product_id FK
        varchar name
        varchar model_reference
        jsonb attributes
        varchar configuration_key
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    PRODUCT_IDENTIFIERS {
        uuid id PK
        uuid variant_id FK
        uuid data_source_id FK
        varchar identifier_type
        text identifier_value
        text normalized_value
        text identifier_namespace
        timestamptz created_at
        timestamptz updated_at
    }

    MERCHANTS {
        uuid id PK
        varchar name
        varchar slug UK
        text website_url
        varchar country_code
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    OFFERS {
        uuid id PK
        uuid variant_id FK
        uuid merchant_id FK
        uuid data_source_id FK
        text external_offer_id
        text offer_url
        numeric price
        varchar currency
        numeric shipping_cost
        varchar availability_status
        varchar verification_status
        boolean is_demo
        boolean is_active
        timestamptz observed_at
        timestamptz verified_at
        timestamptz created_at
        timestamptz updated_at
    }

    DATA_SOURCES {
        uuid id PK
        varchar name
        varchar source_key UK
        varchar source_type
        text source_url
        text license_reference
        varchar approval_status
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    PRODUCT_EMBEDDINGS {
        uuid id PK
        uuid variant_id FK
        vector embedding
        varchar model_id
        varchar model_version
        varchar configuration_version
        varchar content_hash
        varchar status
        timestamptz generated_at
        timestamptz created_at
        timestamptz updated_at
    }

    CATEGORIES |o..o{ CATEGORIES : contains
    CATEGORIES ||..o{ PRODUCTS : classifies
    BRANDS |o..o{ PRODUCTS : identifies
    DATA_SOURCES |o..o{ PRODUCTS : supplies

    PRODUCTS ||..o{ PRODUCT_VARIANTS : contains

    PRODUCT_VARIANTS ||..o{ PRODUCT_IDENTIFIERS : has
    DATA_SOURCES |o..o{ PRODUCT_IDENTIFIERS : documents

    PRODUCT_VARIANTS ||..o{ OFFERS : receives
    MERCHANTS ||..o{ OFFERS : publishes
    DATA_SOURCES ||..o{ OFFERS : supplies

    PRODUCT_VARIANTS ||..o{ PRODUCT_EMBEDDINGS : has
```

The diagram contains ten MVP
business entities.

The users entity remains independent
of catalog and offer entities
within the initial MVP scope.

External identity relationships
shall not be represented as
physical database foreign keys.

The displayed data types represent
proposed PostgreSQL type families.

Exact lengths, defaults, nullability,
and constraint definitions shall
be established in Sections 6-9.

### 5.5 Relationship Matrix

| Relationship | Parent Table | Child Table | Foreign Key | Nullable |
|---|---|---|---|---|
| REL-001 | categories | categories | parent_id | Yes |
| REL-002 | categories | products | category_id | No |
| REL-003 | brands | products | brand_id | Yes |
| REL-004 | products | product_variants | product_id | No |
| REL-005 | product_variants | product_identifiers | variant_id | No |
| REL-006 | product_variants | offers | variant_id | No |
| REL-007 | merchants | offers | merchant_id | No |
| REL-008 | data_sources | offers | data_source_id | No |
| REL-009 | product_variants | product_embeddings | variant_id | No |
| REL-010 | data_sources | products | data_source_id | Yes |
| REL-011 | data_sources | product_identifiers | data_source_id | Yes |

REL-012 represents the external
identity relationship between
Keycloak and local application users.

It is excluded from the internal
foreign key inventory.

### 5.6 Mandatory Relationship Summary

| Child Entity | Required Parent Entity |
|---|---|
| products | categories |
| product_variants | products |
| product_identifiers | product_variants |
| offers | product_variants |
| offers | merchants |
| offers | data_sources |
| product_embeddings | product_variants |

Mandatory references shall use
foreign key constraints combined
with NOT NULL constraints.

A foreign key constraint alone
does not prohibit null values.

### 5.7 Optional Relationship Summary

| Child Entity | Optional Reference | Reason |
|---|---|---|
| categories | parent_id | Root categories have no parent. |
| products | brand_id | Brand information may be unavailable. |
| products | data_source_id | Primary provenance may be unavailable or not assigned yet. |
| product_identifiers | data_source_id | Manually recorded identifiers may lack an explicit source reference. |

Optional references shall use
nullable foreign key columns.

Null references shall not require
fabricated parent records.

Optional provenance relationships
shall remain subject to applicable
data approval and publication
requirements.

### 5.8 Identifying and Non-Identifying Relationships

An identifying relationship uses
the parent identifier as part
of the child entity's primary key.

A non-identifying relationship
allows the child entity to have
an independent primary key.

SmartShop AI shall initially use
independent UUID primary keys
for all ten MVP entities.

Foreign keys shall not form part
of the primary identifiers of
these entities.

Consequently, the internal
MVP relationships are modeled
as non-identifying relationships.

A non-identifying relationship
may still be mandatory.

The use of an independent primary
key does not remove referential
integrity requirements.

### 5.9 Association Entity Design

The offers entity represents
the association between product
variants and merchants.

```mermaid
erDiagram
    PRODUCT_VARIANTS ||..o{ OFFERS : receives
    MERCHANTS ||..o{ OFFERS : publishes
```

The association contains its
own business attributes:

- Price.
- Currency.
- Shipping cost.
- Availability.
- Verification status.
- Observation timestamp.
- Source reference.
- Listing identifier.

The offers entity shall use
an independent primary key.

A simple two-column junction
table would not provide sufficient
commercial information.

Multiple legitimate merchant
listings may reference the same
product variant.

### 5.10 Recursive Relationship Design

The categories entity shall
support a self-referencing
foreign key.

```mermaid
erDiagram
    CATEGORIES {
        uuid id PK
        uuid parent_id FK
        varchar name
        varchar slug
    }

    CATEGORIES |o..o{ CATEGORIES : contains
```

A category may have zero or
one parent category.

A category may contain zero
or many child categories.

The model shall prevent:

- Direct self-reference.
- Indirect hierarchy cycles.
- Invalid parent references.

Cycle prevention shall require
additional hierarchy validation
beyond the foreign key itself.

### 5.11 External Identity Relationship

```mermaid
flowchart LR
    Keycloak["Keycloak"]
    Identity["Issuer + Subject"]
    Users["Application users table"]

    Keycloak --> Identity
    Identity --> Users
```

The application shall identify
an external identity using the
combination of trusted issuer
and subject identifiers.

The combination shall be unique
within the application database.

No cross-database foreign key
shall be created between Keycloak
and SmartShop AI.

Authentication and identity
synchronization shall follow
the SDD identity architecture.

### 5.12 Entity Dependency Graph

```mermaid
flowchart TD
    Users["users"]
    Categories["categories"]
    Brands["brands"]
    Merchants["merchants"]
    Sources["data_sources"]

    Products["products"]
    Variants["product_variants"]
    Identifiers["product_identifiers"]
    Offers["offers"]
    Embeddings["product_embeddings"]

    Categories --> Products
    Brands --> Products
    Sources --> Products

    Products --> Variants

    Variants --> Identifiers
    Variants --> Offers
    Variants --> Embeddings

    Merchants --> Offers
    Sources --> Offers
    Sources --> Identifiers
```

The arrows represent parent-to-child
schema dependencies.

The users entity is independent
within the initial relational model.

The category self-reference is
omitted from the dependency graph
because it may be established
within the category table definition.

### 5.13 Table Creation Order

The proposed schema creation
order shall respect foreign
key dependencies.

| Order | Table | Dependency Level |
|---|---|---|
| 1 | users | 0 |
| 2 | categories | 0 |
| 3 | brands | 0 |
| 4 | merchants | 0 |
| 5 | data_sources | 0 |
| 6 | products | 1 |
| 7 | product_variants | 2 |
| 8 | product_identifiers | 3 |
| 9 | offers | 3 |
| 10 | product_embeddings | 3 |

Tables within the same dependency
level may be created in a
different order where appropriate.

Required PostgreSQL extensions
shall be installed before tables
that depend on extension-specific
data types.

The actual migration sequence
shall follow the application
release roadmap.

### 5.14 Schema Removal Order

Complete schema removal in a
disposable environment shall
follow the reverse dependency
order.

Proposed order:

1. product_embeddings
2. offers
3. product_identifiers
4. product_variants
5. products
6. data_sources
7. merchants
8. brands
9. categories
10. users

Production schema changes shall
use reviewed migrations.

A destructive schema removal
shall not be treated as a
general production rollback
strategy.

### 5.15 Entity Ownership Diagram

```mermaid
flowchart TB
    subgraph Identity["Identity Module"]
        Users["users"]
    end

    subgraph Catalog["Catalog Module"]
        Categories["categories"]
        Brands["brands"]
        Products["products"]
        Variants["product_variants"]
        Identifiers["product_identifiers"]

        Categories --> Products
        Brands --> Products
        Products --> Variants
        Variants --> Identifiers
    end

    subgraph OffersModule["Offers Module"]
        Merchants["merchants"]
        Offers["offers"]

        Merchants --> Offers
    end

    subgraph Search["Search Module"]
        Embeddings["product_embeddings"]
    end

    subgraph Provenance["Shared Data Ingestion"]
        Sources["data_sources"]
    end

    Sources --> Products
    Sources --> Identifiers
    Sources --> Offers

    Variants --> Offers
    Variants --> Embeddings
```

Database relationships shall not
grant application modules
unrestricted write access to
records owned by other modules.

Cross-module business operations
shall follow the service boundaries
defined in the SDD.

### 5.16 Database Relationship and Business Rule Separation

Some application rules cannot
be expressed using a foreign
key alone.

| Business Rule | Database FK Sufficient? | Additional Control |
|---|---|---|
| Variant must reference a product. | Yes, with NOT NULL. | Basic validation. |
| Published product must have an eligible variant. | No | Transactional lifecycle validation. |
| Category hierarchy must be acyclic. | No | Hierarchy validation. |
| Offer must reference a merchant. | Yes, with NOT NULL. | Merchant eligibility validation. |
| Offer must come from an approved source. | No | Source approval validation. |
| Embedding must use a compatible model. | No | Search configuration validation. |
| User must have permission to modify a record. | No | Application authorization. |

Database constraints and
application-level validation
shall complement one another.

### 5.17 Product Publication Integrity

```mermaid
flowchart TD
    Start["Publish Product"]
    Product{"Valid product?"}
    Category{"Eligible category?"}
    Variant{"At least one eligible variant?"}
    Validate{"Other publication rules satisfied?"}
    Publish["Set status to published"]
    Reject["Reject publication"]

    Start --> Product

    Product -->|Yes| Category
    Product -->|No| Reject

    Category -->|Yes| Variant
    Category -->|No| Reject

    Variant -->|Yes| Validate
    Variant -->|No| Reject

    Validate -->|Yes| Publish
    Validate -->|No| Reject
```

Publication validation and related
state changes shall execute within
a controlled database transaction.

Concurrent changes shall not
allow a published product to
lose its last eligible variant.

The transaction and locking
strategy shall be defined in
Section 14.

### 5.18 Post-MVP Extended ERD

```mermaid
erDiagram
    OFFERS ||..o{ PRICE_HISTORY : records

    USERS ||..o{ WATCHLISTS : owns
    WATCHLISTS ||..o{ WATCHLIST_ITEMS : contains
    PRODUCT_VARIANTS ||..o{ WATCHLIST_ITEMS : identifies

    USERS ||..o{ PRICE_ALERTS : creates
    PRODUCT_VARIANTS ||..o{ PRICE_ALERTS : monitors

    PRICE_ALERTS |o..o{ NOTIFICATIONS : triggers
    USERS ||..o{ NOTIFICATIONS : receives

    USERS ||..o{ VENDOR_MEMBERSHIPS : has
    MERCHANTS ||..o{ VENDOR_MEMBERSHIPS : grants

    USERS |o..o{ AUDIT_LOGS : performs
```

The extended ERD represents
conceptual future capabilities.

Physical columns, foreign key
constraints, and retention rules
for post-MVP entities shall
be finalized before the relevant
implementation phases.

Variant-level watchlists and
price alerts remain proposed
future design choices.

### 5.19 ERD Validation Checklist

- [ ] All ten MVP entities are present.
- [ ] All eleven internal foreign keys are documented.
- [ ] All optional references are identifiable.
- [ ] All mandatory references are identifiable.
- [ ] Primary key definitions are consistent.
- [ ] Composite uniqueness rules are documented separately.
- [ ] Product and variant relationships are consistent.
- [ ] Offer and merchant relationships are consistent.
- [ ] Provenance relationships are documented.
- [ ] External identity boundaries are preserved.
- [ ] Derived embedding data is distinguishable.
- [ ] Post-MVP entities are separated from MVP implementation.
- [ ] Mermaid diagrams render correctly.
- [ ] Entity names match the logical model.

### 5.20 ERD Summary

The initial ERD defines:

- Ten MVP business entities.
- Seven conceptual post-MVP entities.
- Ten surrogate primary keys.
- Eleven internal foreign key relationships.
- Seven mandatory internal references.
- Four optional internal references.
- One external identity relationship.
- One recursive category relationship.

The physical data model shall
translate this ERD into concrete
PostgreSQL schema definitions.

---

## 6. Physical Data Model and PostgreSQL Data Types

### 6.1 Overview

The physical data model translates
the logical database model into
PostgreSQL-specific table and
column definitions.

The model shall define:

- Database table names.
- Column names.
- PostgreSQL data types.
- Column lengths and precision.
- Nullability.
- Default values.
- Primary identifiers.
- Preliminary uniqueness policies.
- Lifecycle values.
- Required database extensions.

Detailed key constraints, business
constraints, indexes, and migration
implementation shall be addressed
in subsequent sections.

### 6.2 Database Platform

PostgreSQL shall serve as the
primary application database.

The initial physical schema
shall use PostgreSQL-native
features where appropriate.

Required capabilities include:

- UUID data types.
- Relational constraints.
- Transactions.
- JSONB storage.
- Exact decimal arithmetic.
- Timezone-aware timestamps.
- Full-text search.
- pgvector integration.

The final PostgreSQL major version
shall be selected according to
local infrastructure compatibility,
driver compatibility, extension
support, and production availability.

### 6.3 Database Naming Conventions

Database identifiers shall use
English lowercase snake_case names.

Table naming examples:

    users
    product_variants
    product_identifiers
    product_embeddings

Column naming examples:

    category_id
    merchant_id
    created_at
    availability_status

Constraint naming examples:

    pk_products
    fk_products_category_id
    uq_products_slug
    ck_offers_price_positive

Index naming examples:

    ix_products_category_id
    ix_offers_variant_currency_price

Database identifiers shall remain
within PostgreSQL identifier
length restrictions.

Naming conventions shall be
configured consistently in
SQLAlchemy and Alembic.

### 6.4 PostgreSQL Data Type Strategy

| Data Type | Intended Usage |
|---|---|
| UUID | Primary and foreign key identifiers. |
| VARCHAR(n) | Bounded descriptive and classification values. |
| TEXT | Long descriptions, URLs, and external references. |
| NUMERIC(12,2) | Monetary amounts. |
| BOOLEAN | Binary lifecycle and classification flags. |
| TIMESTAMPTZ | Application event timestamps. |
| JSONB | Structured flexible attributes. |
| VECTOR(n) | Fixed-dimension semantic embeddings. |
| TSVECTOR | Derived lexical search representation, if materialized. |
| INTEGER | Integer counters and numeric attributes where required. |
| BIGINT | High-volume counters where justified. |

Data types shall be selected
according to business semantics
rather than arbitrary storage
preferences.

### 6.5 Primary Identifier Representation

The initial schema shall use
PostgreSQL UUID columns for
all ten MVP primary keys.

The proposed identifier generation
mechanism is UUID version 4.

The application may generate UUIDs
using Python's uuid module.

Database-side UUID generation may
also be evaluated during the
implementation phase.

The initial physical schema
shall not require simultaneous
application-side and database-side
generation policies.

Foreign key columns shall use
the same identifier data type
as their referenced primary keys.

### 6.6 String Data Type Strategy

VARCHAR shall be used when a
documented application length
boundary is appropriate.

TEXT shall be used for information
whose length may vary significantly.

Initial proposed length boundaries:

| Attribute Category | Proposed Type |
|---|---|
| Display name | VARCHAR(255) |
| Email address | VARCHAR(254) |
| URL slug | VARCHAR(255) |
| Status value | VARCHAR(32) |
| Country code | VARCHAR(2) |
| Currency code | VARCHAR(3) |
| Configuration identifier | VARCHAR(128) |
| Model identifier | VARCHAR(255) |
| Description | TEXT |
| External URL | TEXT |
| External identity issuer | TEXT |
| External identity subject | TEXT |

Length boundaries represent
initial application design
constraints.

They shall be validated against
supported external interfaces
and representative datasets.

TEXT columns shall still receive
appropriate application-level
input size limits.

VARCHAR shall not be selected
solely on the assumption that
it is faster than TEXT.

### 6.7 Monetary Data Representation

Monetary values shall use:

    NUMERIC(12, 2)

The precision represents twelve
total decimal digits.

The scale represents two digits
after the decimal point.

The maximum positive representable
value is:

    9999999999.99

The initial supported price
representation shall use two
decimal places.

Python business logic shall
use Decimal rather than float
for monetary operations.

API responses shall represent
monetary values as decimal
strings where required by
the API contract.

Example:

```json
{
  "price": "1799.90",
  "currency": "CHF",
  "shipping_cost": "9.90"
}
```

The application shall reject
non-finite monetary values.

The application shall validate
decimal precision before database
persistence.

Automatic database rounding
shall not silently replace
the application's monetary
validation policy.

The use of a numeric data type
shall not replace business
constraints for positive prices
and non-negative shipping costs.

### 6.8 Currency and Country Representation

Currency codes shall use:

    VARCHAR(3)

Country codes shall use:

    VARCHAR(2)

The initial currency representation
shall follow ISO 4217 code
conventions.

Country codes shall follow
ISO 3166-1 alpha-2 conventions.

Initial examples:

    CHF
    CH

Code length alone shall not
establish semantic validity.

Codes shall be validated against
the applicable approved code set.

The initial comparison scope
shall support CHF.

Currency conversion shall remain
outside the initial MVP.

The schema may retain approved
non-CHF observations only when
the application prevents
incompatible comparisons.

### 6.9 Timestamp Strategy

Application timestamps shall use:

    TIMESTAMPTZ

TIMESTAMPTZ represents PostgreSQL
TIMESTAMP WITH TIME ZONE.

Application timestamps shall
represent absolute points in time.

The application shall use
timezone-aware datetime values.

UTC shall be the default
application serialization and
database session timezone.

User-facing timestamps may be
displayed according to the
applicable user timezone.

Example:

    2026-12-03T15:00:00Z

The application shall not assume
that TIMESTAMPTZ preserves the
original input timezone name.

The original source timezone
shall be stored separately only
if a business requirement
justifies it.

### 6.10 Common Timestamp Columns

The following timestamp columns
shall be used consistently.

| Column | Type | Purpose |
|---|---|---|
| created_at | TIMESTAMPTZ | Initial record creation time. |
| updated_at | TIMESTAMPTZ | Last persisted modification time. |
| archived_at | TIMESTAMPTZ | Product archival time. |
| observed_at | TIMESTAMPTZ | Commercial observation time. |
| verified_at | TIMESTAMPTZ | Applicable verification time. |
| generated_at | TIMESTAMPTZ | Successful embedding generation time. |

The proposed default for
created_at and updated_at is:

    CURRENT_TIMESTAMP

The updated_at value shall
also be maintained explicitly
during record modification.

A default timestamp expression
does not automatically update
a column during subsequent
UPDATE operations.

The final update mechanism
may use controlled application
persistence logic or a
documented database trigger.

### 6.11 Boolean Data Type Strategy

BOOLEAN shall represent states
with exactly two supported
values.

Examples:

- is_active
- is_demo

Boolean columns shall not
represent complex lifecycle
states with multiple meanings.

Offer availability shall not
use a simple boolean because
availability may be unknown.

Boolean columns shall normally
be non-null when the business
state must be explicitly known.

Demonstration status shall
be assigned explicitly rather
than inferred from a missing
value.

### 6.12 Status Representation Strategy

The initial schema shall use
bounded VARCHAR columns with
CHECK constraints for controlled
status values.

Alternative implementations
include PostgreSQL native ENUM
types and dedicated lookup tables.

VARCHAR with CHECK constraints
is proposed to support explicit
validation while retaining
controlled schema evolution.

Status values shall:

- Use lowercase snake_case.
- Be documented.
- Be validated by the application.
- Be protected by database constraints.
- Remain consistent with API enumerations.

Final status values shall be
reviewed in Section 9.

### 6.13 JSONB Representation Strategy

JSONB shall support controlled
flexible product specifications
and category attribute definitions.

The initial JSONB columns are:

    categories.attribute_schema
    product_variants.attributes

JSONB values shall represent
structured objects.

Example:

```json
{
  "ram_gb": 24,
  "storage_gb": 1024,
  "screen_size_inches": 14,
  "processor": "Demo Processor"
}
```

JSONB shall not replace:

- Primary keys.
- Foreign keys.
- Merchant references.
- Currency columns.
- Monetary columns.
- Essential lifecycle columns.

The application shall validate
attribute names, types, units,
and allowed values according
to category-specific rules.

A JSONB data type alone does
not enforce the complete
business attribute schema.

The detailed attribute validation
strategy shall be defined in
Section 11.

### 6.14 Vector Data Type Strategy

The pgvector extension shall
provide the physical vector type.

The proposed embedding type is:

    VECTOR(n)

The value n represents the
dimension of the selected
embedding configuration.

The initial implementation
shall use one approved
fixed-dimension vector space.

The final dimension shall
be selected according to the
embedding model and retrieval
requirements.

The following example illustrates
a three-dimensional vector:

    [0.12, -0.45, 0.83]

The example does not represent
the actual production embedding
dimension.

Vector comparisons shall only
use compatible model and
configuration versions.

Changes to vector dimensions
may require schema migration
or a separate vector storage
structure.

The detailed vector strategy
shall be defined in Section 13.

### 6.15 Physical Schema Notation

The following notation shall
be used in physical table
definitions.

| Notation | Meaning |
|---|---|
| No | Column is NOT NULL. |
| Yes | Column permits NULL. |
| None | No explicit database default. |
| PK | Primary key. |
| FK | Foreign key. |
| UQ | Proposed unique constraint. |
| Conditional | Additional business or database validation applies. |

A nullable column without an
explicit default may receive
NULL when omitted from an INSERT.

Application-generated UUIDs
shall be supplied explicitly
during record creation.

### 6.16 ENT-001 - Users Physical Model

Table:

    users

Owning module:

    Identity

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| external_issuer | TEXT | No | None | Composite UQ |
| external_subject | TEXT | No | None | Composite UQ |
| email | VARCHAR(254) | No | None | Policy pending |
| display_name | VARCHAR(255) | Yes | None | - |
| status | VARCHAR(32) | No | active | - |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |

Proposed primary key:

    id

Required composite uniqueness:

    (external_issuer, external_subject)

The local active status default
shall apply only after successful
trusted identity provisioning.

It shall not bypass identity
validation or authorization.

Email uniqueness shall be
implemented according to the
approved normalization and
synchronization policy.

Authentication credentials shall
not be stored in this table.

### 6.17 ENT-002 - Categories Physical Model

Table:

    categories

Owning module:

    Catalog

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| parent_id | UUID | Yes | None | FK |
| name | VARCHAR(255) | No | None | - |
| slug | VARCHAR(255) | No | None | UQ |
| description | TEXT | Yes | None | - |
| is_active | BOOLEAN | No | true | - |
| attribute_schema | JSONB | Yes | None | - |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |

Foreign key:

    parent_id -> categories.id

Proposed unique constraint:

    slug

The schema shall prevent direct
self-reference.

Indirect cycle prevention shall
be enforced through controlled
hierarchy operations.

The attribute_schema column
shall contain a JSON object
when provided.

### 6.18 ENT-003 - Brands Physical Model

Table:

    brands

Owning module:

    Catalog

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| name | VARCHAR(255) | No | None | - |
| normalized_name | VARCHAR(255) | No | None | UQ candidate |
| slug | VARCHAR(255) | No | None | UQ |
| website_url | TEXT | Yes | None | - |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |

Proposed unique constraint:

    slug

The normalized brand name
uniqueness policy shall be
finalized after collision
handling rules are established.

The website_url column shall
receive application-level URL
validation.

### 6.19 ENT-004 - Products Physical Model

Table:

    products

Owning module:

    Catalog

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| category_id | UUID | No | None | FK |
| brand_id | UUID | Yes | None | FK |
| data_source_id | UUID | Yes | None | FK |
| name | VARCHAR(255) | No | None | - |
| slug | VARCHAR(255) | No | None | UQ |
| model_name | VARCHAR(255) | Yes | None | - |
| description | TEXT | Yes | None | - |
| status | VARCHAR(32) | No | draft | - |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| archived_at | TIMESTAMPTZ | Yes | None | Conditional |

Foreign keys:

    category_id -> categories.id
    brand_id -> brands.id
    data_source_id -> data_sources.id

Proposed unique constraint:

    slug

New products shall initially
use draft status unless created
through an explicitly validated
publication operation.

The archived_at column shall
be consistent with the product
archival policy.

Product names shall not be
globally unique.

### 6.20 ENT-005 - Product Variants Physical Model

Table:

    product_variants

Owning module:

    Catalog

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| product_id | UUID | No | None | FK |
| name | VARCHAR(255) | No | None | - |
| model_reference | VARCHAR(255) | Yes | None | - |
| attributes | JSONB | No | Empty object | - |
| configuration_key | VARCHAR(128) | Yes | None | UQ candidate |
| is_active | BOOLEAN | No | true | - |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |

Foreign key:

    product_id -> products.id

Proposed conditional uniqueness:

    (product_id, configuration_key)

The uniqueness rule shall apply
to validated configuration
identities.

The attributes column shall
contain a JSON object.

The proposed database default is:

    '{}'::jsonb

An empty attributes object
shall not automatically qualify
a variant for publication.

Required category attributes
shall be validated separately.

### 6.21 ENT-006 - Product Identifiers Physical Model

Table:

    product_identifiers

Owning module:

    Catalog

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| variant_id | UUID | No | None | FK |
| data_source_id | UUID | Yes | None | FK |
| identifier_type | VARCHAR(32) | No | None | Composite UQ candidate |
| identifier_value | TEXT | No | None | - |
| normalized_value | TEXT | No | None | Composite UQ candidate |
| identifier_namespace | TEXT | No | None | Composite UQ candidate |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |

Foreign keys:

    variant_id -> product_variants.id
    data_source_id -> data_sources.id

Proposed scoped uniqueness:

    (
        identifier_type,
        identifier_namespace,
        normalized_value
    )

Identifier values shall not
use integer types because
leading zeros may be significant.

Input lengths shall be bounded
by the applicable identifier
type validation policy.

Identifier namespace rules
shall be finalized before
the corresponding unique
constraint is implemented.

### 6.22 ENT-007 - Merchants Physical Model

Table:

    merchants

Owning module:

    Offers

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| name | VARCHAR(255) | No | None | - |
| slug | VARCHAR(255) | No | None | UQ |
| website_url | TEXT | Yes | None | - |
| country_code | VARCHAR(2) | No | None | - |
| is_active | BOOLEAN | No | true | - |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |

Proposed unique constraint:

    slug

Country information shall be
provided explicitly.

The database shall not infer
the merchant's country from
its website domain.

Merchant activation shall
remain separate from offer
availability and verification.

### 6.23 ENT-008 - Offers Physical Model

Table:

    offers

Owning module:

    Offers

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| variant_id | UUID | No | None | FK |
| merchant_id | UUID | No | None | FK |
| data_source_id | UUID | No | None | FK |
| external_offer_id | TEXT | Yes | None | UQ candidate |
| offer_url | TEXT | No | None | - |
| price | NUMERIC(12,2) | No | None | - |
| currency | VARCHAR(3) | No | None | - |
| shipping_cost | NUMERIC(12,2) | Yes | None | - |
| availability_status | VARCHAR(32) | No | unknown | - |
| verification_status | VARCHAR(32) | No | unverified | - |
| is_demo | BOOLEAN | No | None | - |
| is_active | BOOLEAN | No | true | - |
| observed_at | TIMESTAMPTZ | No | None | - |
| verified_at | TIMESTAMPTZ | Yes | None | Conditional |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |

Foreign keys:

    variant_id -> product_variants.id
    merchant_id -> merchants.id
    data_source_id -> data_sources.id

Proposed conditional uniqueness:

    (
        merchant_id,
        data_source_id,
        external_offer_id
    )

The external identifier uniqueness
rule shall apply when a valid
external_offer_id is available.

Listings without external
identifiers shall receive a
separate matching strategy.

The price column shall contain
a finite positive amount.

Shipping costs shall be finite
and non-negative when known.

Unknown shipping costs shall
remain NULL.

The observed_at column shall
be supplied explicitly.

Record creation time shall not
automatically be treated as
commercial observation time.

The is_demo value shall also
be supplied explicitly.

New offers shall not be
automatically classified as
verified observations.

Offer freshness shall be
calculated according to the
approved observation policy.

### 6.24 ENT-009 - Data Sources Physical Model

Table:

    data_sources

Owning module:

    Shared data ingestion infrastructure

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| name | VARCHAR(255) | No | None | - |
| source_key | VARCHAR(128) | No | None | UQ |
| source_type | VARCHAR(32) | No | None | - |
| source_url | TEXT | Yes | None | - |
| license_reference | TEXT | Yes | None | Conditional |
| approval_status | VARCHAR(32) | No | pending | - |
| is_active | BOOLEAN | No | false | - |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |

Proposed unique constraint:

    source_key

New data sources shall not
automatically become approved
or operationally active.

External data sources shall
require appropriate licensing
or authorization information.

A source may be operationally
inactive while historical
references remain valid.

API credentials shall not
be stored in source records.

### 6.25 ENT-010 - Product Embeddings Physical Model

Table:

    product_embeddings

Owning module:

    Search

| Column | PostgreSQL Type | Nullable | Default | Key |
|---|---|---|---|---|
| id | UUID | No | None | PK |
| variant_id | UUID | No | None | FK |
| embedding | VECTOR(n) | Yes | None | Conditional |
| model_id | VARCHAR(255) | No | None | Composite UQ |
| model_version | VARCHAR(128) | No | None | Composite UQ |
| configuration_version | VARCHAR(128) | No | None | Composite UQ |
| content_hash | VARCHAR(64) | No | None | Composite UQ |
| status | VARCHAR(32) | No | pending | - |
| generated_at | TIMESTAMPTZ | Yes | None | Conditional |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - |

Foreign key:

    variant_id -> product_variants.id

Proposed composite uniqueness:

    (
        variant_id,
        model_id,
        model_version,
        configuration_version,
        content_hash
    )

The initial content fingerprint
algorithm is proposed to be
SHA-256 with a hexadecimal
representation.

The content_hash column shall
identify the normalized embedding
source content.

The normalization procedure
shall be deterministic and
versioned.

Ready embeddings shall contain
a valid vector and generation
timestamp.

Pending and failed records
may contain no vector.

The embedding dimension n
shall remain unresolved until
Section 13 and embedding model
selection are completed.

### 6.26 Physical Column Inventory

| Entity | Column Count |
|---|---:|
| users | 8 |
| categories | 9 |
| brands | 7 |
| products | 12 |
| product_variants | 9 |
| product_identifiers | 9 |
| merchants | 8 |
| offers | 17 |
| data_sources | 10 |
| product_embeddings | 11 |
| Total | 100 |

The inventory represents the
proposed business table schema.

Indexes, generated search
representations, migration
metadata, and future technical
storage structures are excluded
from the column count.

### 6.27 Proposed Lifecycle Values

The following status values
represent initial candidates.

| Entity or Field | Proposed Values |
|---|---|
| users.status | active, disabled |
| products.status | draft, published, archived |
| offers.availability_status | in_stock, out_of_stock, preorder, unknown |
| offers.verification_status | unverified, verified, rejected |
| data_sources.approval_status | pending, approved, rejected |
| product_embeddings.status | pending, ready, failed, stale |

Status constraints shall be
finalized in Section 9.

A verified offer status shall
not by itself establish that
the offer is sufficiently fresh.

Demo classification shall remain
independent of verification
status and shall prevent offers
from being presented as verified
current retailer data.

### 6.28 Proposed Source Types

| Value | Description |
|---|---|
| synthetic | Synthetic demonstration dataset. |
| manual | Controlled administrative data entry. |
| external_dataset | Approved external dataset. |
| retailer_api | Authorized retailer API integration. |
| product_feed | Authorized external product feed. |

The presence of a source type
in the database model shall
not imply that the associated
integration has been implemented.

External retailer integrations
remain post-MVP capabilities
unless explicitly approved.

### 6.29 Proposed Identifier Types

| Value | Description |
|---|---|
| gtin | Global Trade Item Number. |
| mpn | Manufacturer Part Number. |
| source_local | Approved source-specific identifier. |

GTIN normalization shall support
a documented canonical representation
and preserve leading zeros.

MPN normalization shall respect
manufacturer-specific identifier
semantics.

Source-local identifiers shall
be scoped to an approved source.

Identifier validation rules
shall be finalized in Section 9.

### 6.30 Default Value Strategy

Default values shall be introduced
only when they represent an
appropriate initial business state.

| Field | Proposed Default | Reason |
|---|---|---|
| products.status | draft | Prevent unintended publication. |
| offers.availability_status | unknown | Avoid fabricated stock information. |
| offers.verification_status | unverified | Require explicit verification. |
| data_sources.approval_status | pending | Require source approval. |
| data_sources.is_active | false | Prevent premature source usage. |
| product_embeddings.status | pending | Represent unprocessed embeddings. |
| created_at | CURRENT_TIMESTAMP | Record creation time. |
| updated_at | CURRENT_TIMESTAMP | Initial modification time. |

The following information
shall not receive fabricated
business defaults:

- Offer price.
- Offer currency.
- Observation timestamp.
- Demonstration status.
- Unknown shipping costs.
- Unknown product specifications.
- External identity references.

An active status shall not
automatically imply public
eligibility.

### 6.31 Nullability Strategy

Nullability shall represent
documented business optionality.

Representative nullable columns:

    categories.parent_id
    products.brand_id
    products.data_source_id
    offers.shipping_cost
    offers.external_offer_id
    offers.verified_at
    product_embeddings.embedding
    product_embeddings.generated_at

Conditional values may become
mandatory under specific
business states.

For example, an embedding
with ready status shall
contain a vector.

NOT NULL constraints shall
be combined with additional
value constraints where
necessary.

### 6.32 Physical Constraint Preview

The following constraints
illustrate the proposed
database integrity strategy.

Positive finite price:

```sql
CHECK (
    price > 0
    AND price < 'Infinity'::numeric
)
```

Optional non-negative shipping:

```sql
CHECK (
    shipping_cost IS NULL
    OR (
        shipping_cost >= 0
        AND shipping_cost < 'Infinity'::numeric
    )
)
```

JSON object requirement:

```sql
CHECK (
    jsonb_typeof(attributes) = 'object'
)
```

Category self-reference prevention:

```sql
CHECK (
    parent_id IS NULL
    OR parent_id <> id
)
```

These examples are preliminary.

The final constraint inventory
and SQL expressions shall be
defined in Section 9.

Cross-table business rules
shall not be implemented
using unsupported cross-row
CHECK constraint assumptions.

### 6.33 Representative Physical DDL

The following example illustrates
a possible PostgreSQL offers
table definition.

```sql
CREATE TABLE offers (
    id UUID NOT NULL,
    variant_id UUID NOT NULL,
    merchant_id UUID NOT NULL,
    data_source_id UUID NOT NULL,

    external_offer_id TEXT,
    offer_url TEXT NOT NULL,

    price NUMERIC(12, 2) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    shipping_cost NUMERIC(12, 2),

    availability_status VARCHAR(32)
        NOT NULL DEFAULT 'unknown',

    verification_status VARCHAR(32)
        NOT NULL DEFAULT 'unverified',

    is_demo BOOLEAN NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,

    observed_at TIMESTAMPTZ NOT NULL,
    verified_at TIMESTAMPTZ,

    created_at TIMESTAMPTZ
        NOT NULL DEFAULT CURRENT_TIMESTAMP,

    updated_at TIMESTAMPTZ
        NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT pk_offers
        PRIMARY KEY (id),

    CONSTRAINT fk_offers_variant_id
        FOREIGN KEY (variant_id)
        REFERENCES product_variants(id),

    CONSTRAINT fk_offers_merchant_id
        FOREIGN KEY (merchant_id)
        REFERENCES merchants(id),

    CONSTRAINT fk_offers_data_source_id
        FOREIGN KEY (data_source_id)
        REFERENCES data_sources(id),

    CONSTRAINT ck_offers_price_positive
        CHECK (
            price > 0
            AND price < 'Infinity'::numeric
        ),

    CONSTRAINT ck_offers_shipping_cost
        CHECK (
            shipping_cost IS NULL
            OR (
                shipping_cost >= 0
                AND shipping_cost < 'Infinity'::numeric
            )
        ),

    CONSTRAINT ck_offers_currency_format
        CHECK (
            currency ~ '^[A-Z]{3}$'
        ),

    CONSTRAINT ck_offers_availability
        CHECK (
            availability_status IN (
                'in_stock',
                'out_of_stock',
                'preorder',
                'unknown'
            )
        ),

    CONSTRAINT ck_offers_verification
        CHECK (
            verification_status IN (
                'unverified',
                'verified',
                'rejected'
            )
        )
);
```

The example assumes the
referenced parent tables
already exist.

The example is illustrative
and is not the complete
approved production DDL.

Offer listing uniqueness,
currency eligibility, source
approval, verification timestamps,
demo consistency, deletion
actions, and additional business
rules require further design.

### 6.34 PostgreSQL Extension Strategy

The semantic search schema
shall require the vector
extension.

Representative initialization:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

The extension shall be
available in the selected
PostgreSQL environment.

Extension installation shall
use an authorized database
identity.

The application runtime shall
not receive unnecessary
extension administration
permissions.

Extension versions shall be
controlled and verified.

The product_embeddings table
shall not be created before
the vector type is available
and the embedding dimension
is established.

### 6.35 SQLAlchemy Type Mapping

| PostgreSQL Type | Proposed SQLAlchemy Type |
|---|---|
| UUID | UUID(as_uuid=True) |
| VARCHAR(n) | String(n) |
| TEXT | Text |
| BOOLEAN | Boolean |
| NUMERIC(12,2) | Numeric(12, 2, asdecimal=True) |
| TIMESTAMPTZ | DateTime(timezone=True) |
| JSONB | PostgreSQL JSONB |
| VECTOR(n) | pgvector SQLAlchemy VECTOR(n) |
| TSVECTOR | PostgreSQL TSVECTOR |

The final model implementation
shall follow the selected
SQLAlchemy version and
database driver.

ORM column definitions shall
remain consistent with
database-level constraints.

SQLAlchemy model metadata
shall not replace reviewed
Alembic migrations.

### 6.36 Representative SQLAlchemy Mapping

The following example illustrates
a physical type mapping.

```python
from datetime import datetime
from decimal import Decimal
from uuid import UUID

from sqlalchemy import (
    Boolean,
    DateTime,
    Numeric,
    String,
    text,
)
from sqlalchemy.dialects.postgresql import UUID as PG_UUID
from sqlalchemy.orm import Mapped, mapped_column

from app.core.database import Base


class Offer(Base):
    __tablename__ = "offers"

    id: Mapped[UUID] = mapped_column(
        PG_UUID(as_uuid=True),
        primary_key=True,
    )

    price: Mapped[Decimal] = mapped_column(
        Numeric(12, 2, asdecimal=True),
        nullable=False,
    )

    currency: Mapped[str] = mapped_column(
        String(3),
        nullable=False,
    )

    shipping_cost: Mapped[Decimal | None] = mapped_column(
        Numeric(12, 2, asdecimal=True),
        nullable=True,
    )

    is_demo: Mapped[bool] = mapped_column(
        Boolean,
        nullable=False,
    )

    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        nullable=False,
        server_default=text("CURRENT_TIMESTAMP"),
    )
```

The example is intentionally
incomplete.

Foreign keys, relationships,
additional columns, constraints,
and persistence behavior shall
be implemented separately.

The actual project import paths
shall follow the backend
implementation structure.

### 6.37 Database Schema Namespace

The initial application tables
may use the PostgreSQL public
schema.

Logical module ownership
shall remain documented
independently of the physical
schema namespace.

The application shall not
assume that every database
role may create objects
within the public schema.

Database role permissions
and schema creation permissions
shall be restricted.

Separate schemas may be
evaluated when they provide
meaningful security or
organizational benefits.

### 6.38 Physical Storage Boundaries

The initial physical schema
shall contain the ten MVP
business entities.

The following capabilities
may require additional
technical storage:

- Alembic migration metadata.
- Derived full-text search documents.
- Server-side session storage.
- Future idempotency records.
- Future workflow coordination.

Technical storage additions
shall require documented
ownership and implementation
justification.

Post-MVP business tables
shall not be created solely
to reserve future schema names.

### 6.39 Physical Model Open Decisions

| ID | Open Decision | Resolution Stage |
|---|---|---|
| PHY-OD-001 | PostgreSQL major version | Local database setup and ADR |
| PHY-OD-002 | psycopg or asyncpg driver | Architecture decision |
| PHY-OD-003 | UUID generation location | Section 8 |
| PHY-OD-004 | Email normalization and uniqueness | Section 9 and identity implementation |
| PHY-OD-005 | Brand uniqueness policy | Section 9 |
| PHY-OD-006 | Identifier namespace constraints | Section 9 |
| PHY-OD-007 | Offer listing uniqueness | Section 9 |
| PHY-OD-008 | JSONB attribute schema | Section 11 |
| PHY-OD-009 | Embedding model and vector dimension | Section 13 |
| PHY-OD-010 | updated_at maintenance strategy | Section 14 |
| PHY-OD-011 | Database role and schema permissions | Section 15 |
| PHY-OD-012 | Migration and seed data strategy | Section 16 |

Open physical schema decisions
shall be resolved before
implementation of the affected
database capability.

### 6.40 Physical Model Validation Checklist

- [ ] All MVP tables have physical column definitions.
- [ ] All primary keys use compatible identifier types.
- [ ] Foreign key types match referenced identifiers.
- [ ] Required columns are non-null.
- [ ] Optional columns have documented semantics.
- [ ] Monetary values use exact decimal representation.
- [ ] Timestamp columns use TIMESTAMPTZ.
- [ ] Unknown shipping costs remain nullable.
- [ ] Product attributes use controlled JSONB.
- [ ] Status columns have documented candidate values.
- [ ] Demonstration status is explicitly represented.
- [ ] Data source approval uses restrictive defaults.
- [ ] Embedding dimensions remain explicitly unresolved.
- [ ] Derived data is distinguishable from authoritative data.
- [ ] No authentication credentials are stored in business tables.
- [ ] Physical definitions remain consistent with Section 4.

### 6.41 References

- PostgreSQL Data Types:
  https://www.postgresql.org/docs/current/datatype.html

- PostgreSQL Numeric Types:
  https://www.postgresql.org/docs/current/datatype-numeric.html

- PostgreSQL Date and Time Types:
  https://www.postgresql.org/docs/current/datatype-datetime.html

- PostgreSQL JSON Types:
  https://www.postgresql.org/docs/current/datatype-json.html

- PostgreSQL Constraints:
  https://www.postgresql.org/docs/current/ddl-constraints.html

- pgvector:
  https://github.com/pgvector/pgvector

### 6.42 Physical Model Summary

The proposed physical model
defines ten MVP business
tables and their initial
PostgreSQL column structures.

The model shall provide
the foundation for the
data dictionary, constraint
inventory, indexing strategy,
and database migrations.

The physical design remains
subject to architecture
review and implementation
verification.

The schema shall not be
considered implemented until
the corresponding migrations
and integration tests have
been executed successfully.

---

## 7. Data Dictionary

### 7.1 Overview

The data dictionary defines the business
meaning, expected values, validation rules,
and data classification of the database
attributes used by SmartShop AI.

The data dictionary shall complement
the physical data model defined in
Section 6.

It shall serve as a reference for:

- SQLAlchemy model implementation.
- Pydantic schema implementation.
- Repository development.
- API contract validation.
- Database constraint implementation.
- Test data generation.
- Security and privacy reviews.
- Data quality verification.
- AI recommendation validation.

### 7.2 Data Dictionary Conventions

Each attribute definition shall document:

- Column name.
- Business meaning.
- Representative example.
- Validation requirements.
- Data classification.

Data types, nullability, and database
defaults shall remain consistent with
Section 6.

Example values are illustrative and
shall not be interpreted as production
records.

### 7.3 Data Classification

| Code | Classification | Description |
|---|---|---|
| PUB | Public | Information eligible for approved public presentation. |
| INT | Internal | Application and operational information intended for controlled internal use. |
| CONF | Confidential | Information requiring restricted access. |
| PII | Personal Information | Information associated with an identifiable person. |

Public classification does not automatically
authorize publication of every record.

Publication status, source approval,
licensing, and access control policies
shall remain applicable.

Personal information shall be protected
according to the applicable privacy
and retention requirements.

### 7.4 Common Attribute Definitions

All ten MVP tables contain created_at
and updated_at attributes.

| Column | Description | Example | Validation | Class |
|---|---|---|---|---|
| created_at | Time at which the record was initially created. | 2026-12-03T15:00:00Z | Required, timezone-aware, finite timestamp. | INT |
| updated_at | Time of the most recent persisted record modification. | 2026-12-03T15:10:00Z | Required, timezone-aware, not earlier than created_at. | INT |

The creation timestamp shall normally
remain unchanged throughout the record
lifecycle.

The update timestamp shall be maintained
during controlled persistence operations.

Neither timestamp shall automatically
represent the time at which external
commercial information was observed.

The classification of timestamps
associated with personal records shall
also reflect their personal data context.

### 7.5 Common Identifier Definition

All ten MVP entities shall use an
internal UUID primary identifier.

| Property | Definition |
|---|---|
| Column | id |
| Data type | UUID |
| Nullable | No |
| Generation strategy | Application-generated UUID v4, proposed |
| Uniqueness | Unique within the respective table |
| Mutability | Immutable after creation |
| Classification | Depends on entity context |

Example:

    550e8400-e29b-41d4-a716-446655440000

An identifier shall not contain
embedded business information.

An identifier shall not replace
authentication or authorization.

User identifiers shall be treated
as personal information when they
can be associated with a person.

### 7.6 ENT-001 - Users Data Dictionary

Table:

    users

Owner:

    Identity Module

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Internal application user identifier. | UUID | Valid, unique, immutable UUID. | PII |
| external_issuer | Trusted identity provider issuer. | https://identity.example.com/realms/smartshop | Must match the configured trusted issuer. | CONF |
| external_subject | Stable external identity reference. | demo-user-001 | Non-empty, case-sensitive identity value. | PII |
| email | Registered account email address. | demo@example.com | Valid email, maximum 254 characters, approved uniqueness policy. | PII |
| display_name | Optional user-facing profile name. | Demo User | Maximum 255 characters, safe text handling. | PII |
| status | Local account lifecycle state. | active | Approved account status. | CONF |

Common attributes:

    created_at
    updated_at

Business rules:

- The external issuer and subject
  combination shall be unique.
- Identity references shall originate
  from successfully validated tokens.
- External subjects shall not be
  arbitrarily normalized or modified.
- Email synchronization shall follow
  the identity management policy.
- Disabled users shall not receive
  protected application access.
- Local user records shall not store
  passwords or authentication tokens.

Related requirements:

    FR-001, FR-002, FR-003, FR-031
    BR-001, BR-002, BR-003, BR-005, BR-006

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


### 7.7 ENT-002 - Categories Data Dictionary

Table:

    categories

Owner:

    Catalog Module

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Internal category identifier. | UUID | Unique and immutable. | INT |
| parent_id | Optional parent category. | UUID or NULL | Existing category, no self-reference or hierarchy cycle. | INT |
| name | Category display name. | Laptops | Non-empty, maximum 255 characters. | PUB |
| slug | Category URL identifier. | laptops | Unique, approved slug format. | PUB |
| description | Optional category description. | Portable computers | Valid bounded text. | PUB |
| is_active | Category operational status. | true | Boolean value. | INT |
| attribute_schema | Category-specific attribute definitions. | JSON object | Valid approved attribute schema. | INT |

Common attributes:

    created_at
    updated_at

Business rules:

- Root categories may have no parent.
- Category hierarchy operations shall
  prevent direct and indirect cycles.
- Category deactivation shall follow
  catalog eligibility policies.
- Attribute definitions shall use
  documented names, types, and units.

Related requirements:

    FR-006, FR-007, FR-008
    BR-008, BR-025

### 7.8 ENT-003 - Brands Data Dictionary

Table:

    brands

Owner:

    Catalog Module

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Internal brand identifier. | UUID | Unique and immutable. | INT |
| name | Approved brand display name. | Demo Brand | Non-empty, maximum 255 characters. | PUB |
| normalized_name | Normalized value used for brand matching. | demo brand | Generated according to documented normalization rules. | INT |
| slug | Brand URL identifier. | demo-brand | Unique, approved slug format. | PUB |
| website_url | Optional official brand website. | https://brand.example.com | Valid approved HTTP or HTTPS URL. | PUB |

Common attributes:

    created_at
    updated_at

Business rules:

- Brand normalization shall be
  deterministic.
- Brand name similarity shall not
  automatically establish identity.
- Unknown brand information shall
  not require a fabricated brand.
- Conflicting brand records shall
  be resolved through controlled
  catalog administration.

Related requirements:

    FR-006, FR-008
    BR-009, BR-013

### 7.9 ENT-004 - Products Data Dictionary

Table:

    products

Owner:

    Catalog Module

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Canonical product identifier. | UUID | Unique and immutable. | PUB |
| category_id | Product category reference. | UUID | Existing category, required. | INT |
| brand_id | Optional product brand reference. | UUID or NULL | Existing brand when provided. | INT |
| data_source_id | Optional primary provenance reference. | UUID or NULL | Existing source when provided. | INT |
| name | Canonical product display name. | Demo Laptop Pro | Non-empty, maximum 255 characters. | PUB |
| slug | Product URL identifier. | demo-laptop-pro | Unique, approved slug format. | PUB |
| model_name | Manufacturer model information. | LP-2026 | Maximum 255 characters. | PUB |
| description | Shared product description. | Portable development laptop | Valid bounded text from approved sources. | PUB |
| status | Product publication state. | draft | Approved lifecycle state. | INT |
| archived_at | Time of product archival. | NULL | Required for archived status under the lifecycle policy. | INT |

Common attributes:

    created_at
    updated_at

Business rules:

- New products shall default to draft.
- Published products shall contain
  at least one eligible variant.
- Archived products shall be excluded
  from public retrieval.
- Product publication shall consider
  category eligibility and provenance.
- Product descriptions shall not
  introduce unsupported commercial
  or technical claims.

Related requirements:

    FR-005, FR-006, FR-007, FR-013
    BR-007, BR-008, BR-009, BR-011, BR-013

### 7.10 ENT-005 - Product Variants Data Dictionary

Table:

    product_variants

Owner:

    Catalog Module

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Product configuration identifier. | UUID | Unique and immutable. | PUB |
| product_id | Parent product reference. | UUID | Existing product, required. | INT |
| name | Variant display name. | 24 GB RAM / 1 TB SSD | Non-empty, maximum 255 characters. | PUB |
| model_reference | Manufacturer configuration reference. | LP-24-1024 | Maximum 255 characters. | PUB |
| attributes | Category-specific product specifications. | JSON object | Valid attribute names, types, values, and units. | PUB |
| configuration_key | Derived configuration identity. | Canonical configuration fingerprint | Deterministic, validated, maximum 128 characters. | INT |
| is_active | Variant lifecycle eligibility flag. | true | Boolean value. | INT |

Common attributes:

    created_at
    updated_at

Example attribute representation:

```json
{
  "ram_gb": 24,
  "storage_gb": 1024,
  "screen_size_inches": 14,
  "processor": "Demo Processor"
}
```

Business rules:

- Each variant shall belong to
  exactly one product.
- Materially different configurations
  shall remain distinguishable.
- Unknown attributes shall not be
  replaced with fabricated values.
- Configuration identity shall use
  a documented normalization policy.
- A published product shall not lose
  its last eligible variant through
  an uncontrolled update or deletion.

Related requirements:

    FR-006, FR-008, FR-010
    FR-012, FR-013, FR-014

### 7.11 ENT-006 - Product Identifiers Data Dictionary

Table:

    product_identifiers

Owner:

    Catalog Module

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Identifier record ID. | UUID | Unique and immutable. | INT |
| variant_id | Identified product variant. | UUID | Existing variant, required. | INT |
| data_source_id | Optional identifier provenance. | UUID or NULL | Existing source when provided. | INT |
| identifier_type | Identifier classification. | gtin | Approved identifier type. | INT |
| identifier_value | Original identifier representation. | 4006381333931 | Type-specific validation. | PUB |
| normalized_value | Canonical identifier matching value. | 04006381333931 | Deterministic normalization. | INT |
| identifier_namespace | Scope in which the identifier is interpreted. | global | Valid namespace for the identifier type. | INT |

Common attributes:

    created_at
    updated_at

Candidate identifier types:

- gtin
- mpn
- source_local

Business rules:

- GTIN values shall preserve
  meaningful leading zeros.
- GTIN validation shall include
  supported length and check digit
  verification.
- GTIN normalization shall use
  a documented canonical format.
- MPN values shall respect their
  manufacturer-specific namespace.
- Identifier conflicts shall not
  silently merge unrelated products.

The displayed GTIN illustrates
identifier formatting and is not
asserted to identify a demo product.

Related requirements:

    FR-006, FR-007
    BR-012, BR-013

### 7.12 ENT-007 - Merchants Data Dictionary

Table:

    merchants

Owner:

    Offers Module

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Internal merchant identifier. | UUID | Unique and immutable. | PUB |
| name | Merchant display name. | Demo Merchant A | Non-empty, maximum 255 characters. | PUB |
| slug | Merchant URL identifier. | demo-merchant-a | Unique, approved slug format. | PUB |
| website_url | Optional merchant website. | https://merchant.example.com | Valid approved HTTP or HTTPS URL. | PUB |
| country_code | Merchant country code. | CH | Valid approved country code. | PUB |
| is_active | Merchant operational eligibility. | true | Boolean value. | INT |

Common attributes:

    created_at
    updated_at

Business rules:

- Merchant identity shall remain
  separate from consumer identity.
- Merchant country shall not be
  inferred solely from domain names.
- Inactive merchants shall not
  contribute eligible current
  comparison offers.
- Merchant deactivation shall not
  automatically delete offer records.

Related requirements:

    FR-012, FR-015
    BR-014, BR-018

### 7.13 ENT-008 - Offers Data Dictionary

Table:

    offers

Owner:

    Offers Module

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Internal offer identifier. | UUID | Unique and immutable. | PUB |
| variant_id | Offered product configuration. | UUID | Existing variant, required. | INT |
| merchant_id | Merchant providing the offer. | UUID | Existing merchant, required. | INT |
| data_source_id | Source of commercial information. | UUID | Existing source, required. | INT |
| external_offer_id | Source-provided listing identifier. | DEMO-OFFER-001 | Valid source-scoped identifier. | INT |
| offer_url | Listing URL or approved demo reference. | https://merchant.example.com/demo-laptop | Valid approved reference. | PUB |
| price | Observed product price. | 1799.90 | Finite, positive, approved decimal precision. | PUB |
| currency | Currency of monetary amounts. | CHF | Valid approved currency code. | PUB |
| shipping_cost | Known shipping amount. | 9.90 or NULL | Finite and non-negative when provided. | PUB |
| availability_status | Observed commercial availability. | in_stock | Approved availability value. | PUB |
| verification_status | Verification state of the observation. | unverified | Approved verification state. | INT |
| is_demo | Demonstration data classification. | true | Explicit boolean, consistent with provenance. | PUB |
| is_active | Offer lifecycle state. | true | Boolean value. | INT |
| observed_at | Time at which offer information was observed. | 2026-12-03T14:00:00Z | Valid timezone-aware observation timestamp. | PUB |
| verified_at | Time at which applicable verification occurred. | NULL | Consistent with verification policy. | INT |

Common attributes:

    created_at
    updated_at

Business rules:

- Prices shall be positive and finite.
- Shipping costs shall be non-negative
  and finite when available.
- Shipping costs shall use the same
  currency as the offer.
- Unknown shipping shall remain NULL.
- Incompatible currencies shall not
  be directly compared.
- Demonstration offers shall be
  clearly distinguishable.
- Observation timestamps shall remain
  independent of persistence timestamps.
- Verification status and verification
  timestamps shall remain consistent.
- Offer freshness shall be evaluated
  using the approved freshness policy.

Related requirements:

    FR-012, FR-015, FR-039
    BR-014 through BR-023

### 7.14 ENT-009 - Data Sources Data Dictionary

Table:

    data_sources

Owner:

    Shared Data Ingestion Infrastructure

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Internal source identifier. | UUID | Unique and immutable. | INT |
| name | Source display name. | Synthetic Catalog v1 | Non-empty, maximum 255 characters. | INT |
| source_key | Stable source identity key. | synthetic_catalog_v1 | Unique, non-empty, maximum 128 characters. | INT |
| source_type | Source classification. | synthetic | Approved source type. | INT |
| source_url | Optional source location. | https://data.example.com/catalog | Approved source URL, no embedded credentials. | CONF |
| license_reference | License or authorization evidence. | Internal synthetic dataset policy | Required when applicable to source approval. | CONF |
| approval_status | Source governance state. | pending | Approved governance status. | INT |
| is_active | Source operational status. | false | Boolean value. | INT |

Common attributes:

    created_at
    updated_at

Business rules:

- New sources shall default to
  pending and inactive.
- Approval shall require appropriate
  review of data origin and usage rights.
- Source activation shall not replace
  approval.
- Source deactivation shall preserve
  existing provenance references.
- API keys and passwords shall not
  be stored in source metadata.
- Public provenance information shall
  use an explicitly approved response
  representation.

Related requirements:

    FR-015, FR-018
    BR-018, BR-021, BR-052, BR-053

### 7.15 ENT-010 - Product Embeddings Data Dictionary

Table:

    product_embeddings

Owner:

    Search Module

| Column | Business Meaning | Example | Validation | Class |
|---|---|---|---|---|
| id | Internal embedding record identifier. | UUID | Unique and immutable. | INT |
| variant_id | Embedded product variant. | UUID | Existing variant, required. | INT |
| embedding | Generated semantic vector. | [0.12, -0.45, 0.83] | Compatible dimensions and finite vector components. | INT |
| model_id | Embedding model identifier. | demo-embedding-model | Approved model identifier. | INT |
| model_version | Effective model version. | v1 | Non-empty version identifier. | INT |
| configuration_version | Embedding configuration version. | config-v1 | Approved configuration reference. | INT |
| content_hash | Fingerprint of canonical source content. | 64-character SHA-256 hex digest | Valid deterministic hash representation. | INT |
| status | Embedding lifecycle state. | ready | Approved processing status. | INT |
| generated_at | Successful embedding generation time. | 2026-12-03T14:30:00Z | Required for ready embeddings. | INT |

Common attributes:

    created_at
    updated_at

Business rules:

- Embeddings shall remain derived data.
- Only compatible vector spaces shall
  participate in similarity retrieval.
- Ready records shall contain a valid
  vector and generation timestamp.
- Pending or failed records may have
  no vector.
- Source content changes shall follow
  the documented refresh policy.
- Semantic search results shall be
  validated against authoritative
  catalog eligibility.
- Embedding content shall not contain
  unnecessary personal information.

The three-dimensional vector above
is illustrative only.

The actual vector dimension shall
be established in Section 13.

Related requirements:

    FR-010, FR-016, FR-018
    DEP-009

### 7.16 Missing Information Semantics

The application shall distinguish
missing information from known values.

| Attribute | Missing Value | Known Value |
|---|---|---|
| shipping_cost | NULL | Zero or positive amount. |
| brand_id | NULL | Valid brand reference. |
| parent_id | NULL | Valid parent category reference. |
| verified_at | NULL | Applicable verification timestamp. |
| embedding | NULL | Generated compatible vector. |
| attributes.ram_gb | Missing key or approved null representation. | Valid numeric RAM capacity. |

Unknown information shall not be
silently converted into zero,
false, empty strings, or fabricated
business references.

The JSONB missing-value policy
shall be finalized in Section 11.

### 7.17 Derived Data Dictionary

The following values may be calculated
from authoritative business records.

| Derived Value | Source Attributes | Persistence Strategy |
|---|---|---|
| Lowest eligible offer | Eligible offers, prices, currencies, merchant status | Calculated initially |
| Total cost | price, shipping_cost | Calculated when shipping is known |
| Offer freshness | observed_at and freshness policy | Calculated dynamically |
| Product search document | Product and variant attributes | Derived representation |
| Ranking score | User preferences and eligible product data | Request-scoped calculation |
| Embedding | Canonical source content and model configuration | Stored derived record |
| Configuration key | Configuration-defining attributes | Derived identity value |

Derived values shall not be
independently modified without
an approved consistency policy.

### 7.18 Data Validation Responsibilities

| Validation Layer | Responsibility |
|---|---|
| Frontend | Immediate user feedback and input assistance. |
| Pydantic schemas | Request structure and input validation. |
| Application services | Business rules and cross-entity validation. |
| PostgreSQL constraints | Persistent data integrity. |
| External adapters | Validation of external input and provider responses. |
| AI response validator | Verification against authoritative application evidence. |

Frontend validation shall not replace
backend validation.

Application validation shall not replace
appropriate database constraints.

### 7.19 Data Exposure Policy

Database entities shall not be exposed
directly as unrestricted API responses.

Application response schemas shall
define explicitly permitted fields.

Public catalog responses shall expose
only approved product and offer data.

Identity records, internal source
metadata, administrative information,
and embeddings shall receive restricted
access.

The AI model shall receive only the
information necessary to perform the
authorized application operation.

### 7.20 Data Quality Dimensions

| Dimension | Description |
|---|---|
| Accuracy | Stored information represents the approved observed facts. |
| Completeness | Required attributes are available. |
| Consistency | Related records and representations do not conflict. |
| Validity | Values comply with applicable schemas and rules. |
| Uniqueness | Duplicate identities are controlled. |
| Timeliness | Information remains suitable for its intended use. |
| Provenance | Information can be associated with its applicable source. |

Data quality verification shall be
introduced through controlled ingestion,
business validation, integration tests,
and operational monitoring.

### 7.21 Data Dictionary Change Management

Changes to attribute definitions
shall consider:

- Requirements compatibility.
- Database migration requirements.
- API contract compatibility.
- Existing data transformation.
- Data classification changes.
- Validation behavior.
- Search and embedding regeneration.
- Test coverage.
- Backward compatibility.

Significant changes shall be documented
through the applicable architecture
and change management process.

### 7.22 Data Dictionary Coverage

| Entity | Entity-Specific Columns | Common Timestamp Columns | Total |
|---|---:|---:|---:|
| users | 6 | 2 | 8 |
| categories | 7 | 2 | 9 |
| brands | 5 | 2 | 7 |
| products | 10 | 2 | 12 |
| product_variants | 7 | 2 | 9 |
| product_identifiers | 7 | 2 | 9 |
| merchants | 6 | 2 | 8 |
| offers | 15 | 2 | 17 |
| data_sources | 8 | 2 | 10 |
| product_embeddings | 9 | 2 | 11 |
| Total | 80 | 20 | 100 |

The data dictionary covers the
100 proposed MVP business columns
defined in Section 6.

Future technical storage structures
and post-MVP entities shall receive
separate data dictionary definitions
when implemented.

### 7.23 Data Dictionary Review Checklist

- [ ] All MVP entity attributes are documented.
- [ ] Attribute names match Section 6.
- [ ] Data types remain consistent.
- [ ] Examples are clearly illustrative.
- [ ] Required and optional semantics are documented.
- [ ] Personal information is identified.
- [ ] Commercial data semantics are documented.
- [ ] Unknown values remain distinguishable.
- [ ] Data source responsibilities are documented.
- [ ] Derived data is distinguishable from authoritative data.
- [ ] Validation responsibilities are documented.
- [ ] Requirements references have been reviewed.

---

## 8. Primary Keys and Foreign Keys

### 8.1 Overview

Primary keys and foreign keys shall
provide the foundation for entity
identity and referential integrity
within SmartShop AI.

The initial schema shall use stable
surrogate identifiers and explicitly
defined relational references.

Key definitions shall remain consistent
with the conceptual, logical, and
physical data models.

### 8.2 Key Design Objectives

The key architecture shall support:

- Unique entity identification.
- Stable internal references.
- Referential integrity.
- Prevention of orphaned records.
- Explicit optional relationships.
- Controlled deletion behavior.
- Consistent migration definitions.
- Reliable application persistence.
- Future schema evolution.

### 8.3 Primary Key Strategy

All ten MVP business entities shall
use a single UUID primary key.

The primary key column shall be
named:

    id

Primary keys shall be:

- Non-null.
- Unique.
- Immutable after creation.
- Independent of editable business
  attributes.
- Independent of external provider
  identifiers.

The application shall not use email
addresses, product names, URLs,
or external commercial identifiers
as its primary relational keys.

### 8.4 UUID Generation Strategy

The proposed initial implementation
shall generate UUID version 4
identifiers within the application.

Python example:

```python
from uuid import uuid4

entity_id = uuid4()
```

Application-side generation supports
identifier availability before the
record is persisted.

SQLAlchemy may use a callable
default for UUID generation.

Example:

```python
id: Mapped[UUID] = mapped_column(
    PG_UUID(as_uuid=True),
    primary_key=True,
    default=uuid4,
)
```

The callable shall be passed
without executing it during
model declaration.

Incorrect:

    default=uuid4()

Correct:

    default=uuid4

The initial application shall not
require a database UUID default
when application-side generation
is used.

Direct SQL inserts and seed operations
shall provide valid UUID values
explicitly.

### 8.5 Application-Side vs Database-Side UUID Generation

| Approach | Advantages | Trade-offs |
|---|---|---|
| Application-side | Identifiers may be available before persistence and across application components. | All direct insert paths must provide identifiers. |
| Database-side | Centralized generation for database clients and direct SQL inserts. | Generated identifiers may require database interaction before they become available. |

Selected initial approach:

    Application-side UUID v4 generation.

The decision shall be reconsidered
if database-managed generation
provides a meaningful implementation
or operational advantage.

UUID v4 may introduce greater
B-tree insertion and storage
overhead than sequential identifiers.

The actual impact shall be measured
before changing the identifier
strategy.

### 8.6 Primary Key Inventory

| Entity | Primary Key Constraint | Column |
|---|---|---|
| users | pk_users | id |
| categories | pk_categories | id |
| brands | pk_brands | id |
| products | pk_products | id |
| product_variants | pk_product_variants | id |
| product_identifiers | pk_product_identifiers | id |
| merchants | pk_merchants | id |
| offers | pk_offers | id |
| data_sources | pk_data_sources | id |
| product_embeddings | pk_product_embeddings | id |

Each primary key shall be
implemented through the applicable
database migration.

PostgreSQL shall provide the
associated unique primary key
index.

Additional equivalent indexes
shall not be created unnecessarily.

### 8.7 Foreign Key Strategy

Foreign keys shall preserve valid
relationships between related
application records.

Each foreign key shall define:

- Referencing table.
- Referencing column.
- Referenced table.
- Referenced column.
- Nullability.
- Deletion behavior.
- Update behavior.
- Constraint name.

The initial internal foreign keys
shall reference UUID primary keys.

Foreign key columns shall use
the same PostgreSQL data type
as the referenced primary keys.

### 8.8 Mandatory and Optional References

Mandatory references shall combine
a foreign key with NOT NULL.

Optional references shall permit
NULL where the business model
allows a missing association.

A foreign key verifies the
existence of the referenced
record when a reference is provided.

It does not automatically verify:

- Parent lifecycle state.
- Parent publication status.
- Source approval.
- User authorization.
- Commercial eligibility.
- Cross-entity business conditions.

Such rules shall require additional
application and transactional validation.

### 8.9 Referential Action Strategy

| Action | Description |
|---|---|
| RESTRICT | Reject the parent deletion or key update when dependent references prevent it. |
| CASCADE | Propagate the applicable parent operation to dependent records. |
| SET NULL | Remove the child reference by assigning NULL. |
| NO ACTION | Reject referential integrity violations, with deferred checking possible when configured. |
| SET DEFAULT | Assign the defined default while preserving applicable constraints. |

SmartShop AI shall select referential
actions according to business data
ownership and retention requirements.

The initial model shall prioritize
protection of authoritative data.

### 8.10 Foreign Key Constraint Inventory

| ID | Constraint Name | Child Reference | Parent Reference | Nullable | ON DELETE | ON UPDATE |
|---|---|---|---|---|---|---|
| FK-001 | fk_categories_parent_id | categories.parent_id | categories.id | Yes | RESTRICT | RESTRICT |
| FK-002 | fk_products_category_id | products.category_id | categories.id | No | RESTRICT | RESTRICT |
| FK-003 | fk_products_brand_id | products.brand_id | brands.id | Yes | RESTRICT | RESTRICT |
| FK-004 | fk_products_data_source_id | products.data_source_id | data_sources.id | Yes | RESTRICT | RESTRICT |
| FK-005 | fk_product_variants_product_id | product_variants.product_id | products.id | No | RESTRICT | RESTRICT |
| FK-006 | fk_product_identifiers_variant_id | product_identifiers.variant_id | product_variants.id | No | RESTRICT | RESTRICT |
| FK-007 | fk_product_identifiers_data_source_id | product_identifiers.data_source_id | data_sources.id | Yes | RESTRICT | RESTRICT |
| FK-008 | fk_offers_variant_id | offers.variant_id | product_variants.id | No | RESTRICT | RESTRICT |
| FK-009 | fk_offers_merchant_id | offers.merchant_id | merchants.id | No | RESTRICT | RESTRICT |
| FK-010 | fk_offers_data_source_id | offers.data_source_id | data_sources.id | No | RESTRICT | RESTRICT |
| FK-011 | fk_product_embeddings_variant_id | product_embeddings.variant_id | product_variants.id | No | CASCADE | RESTRICT |

The proposed MVP schema contains:

- Eleven internal foreign keys.
- Seven mandatory references.
- Four optional references.
- Ten restrictive deletion relationships.
- One cascading deletion relationship.
- Eleven restrictive key update policies.

No internal MVP foreign key shall
automatically use SET NULL or
SET DEFAULT.

### 8.11 FK-001 - Category Parent Relationship

Constraint:

    fk_categories_parent_id

Relationship:

    categories.parent_id -> categories.id

Deletion policy:

    ON DELETE RESTRICT

A category with existing child
categories shall not be deleted
through an uncontrolled operation.

Child categories shall be explicitly
reassigned, converted into root
categories, or removed according
to an approved business operation.

The relationship shall also
prevent invalid parent references.

Direct self-reference and indirect
cycles require additional validation.

### 8.12 FK-002 - Product Category Relationship

Constraint:

    fk_products_category_id

Relationship:

    products.category_id -> categories.id

Deletion policy:

    ON DELETE RESTRICT

A referenced category shall not
be physically deleted while
products depend on it.

Product reassignment shall require
validation of compatibility with
the target category, including
variant attribute requirements.

Category deactivation shall follow
public catalog eligibility policies.

### 8.13 FK-003 - Product Brand Relationship

Constraint:

    fk_products_brand_id

Relationship:

    products.brand_id -> brands.id

Deletion policy:

    ON DELETE RESTRICT

The brand relationship is optional
but shall remain valid whenever
a reference is provided.

A referenced brand shall not
be automatically removed from
product records.

Brand correction or consolidation
shall use a controlled catalog
operation.

An explicit reassignment or removal
of the brand reference may occur
before an authorized physical
brand deletion.

### 8.14 FK-004 - Product Data Source Relationship

Constraint:

    fk_products_data_source_id

Relationship:

    products.data_source_id -> data_sources.id

Deletion policy:

    ON DELETE RESTRICT

The relationship represents
optional primary product provenance.

Existing provenance references
shall not be silently removed.

Source deactivation or rejection
shall remain separate from
physical deletion.

Affected product publication
eligibility shall be reviewed
when source approval changes.

### 8.15 FK-005 - Product Variant Relationship

Constraint:

    fk_product_variants_product_id

Relationship:

    product_variants.product_id -> products.id

Deletion policy:

    ON DELETE RESTRICT

A product with existing variants
shall not be physically deleted
through an uncontrolled operation.

Product archival shall be the
preferred catalog lifecycle action.

Archival shall preserve existing
variant records and applicable
commercial references.

### 8.16 FK-006 - Product Identifier Relationship

Constraint:

    fk_product_identifiers_variant_id

Relationship:

    product_identifiers.variant_id -> product_variants.id

Deletion policy:

    ON DELETE RESTRICT

External identifiers represent
important product matching information.

Variant deletion shall not
automatically remove identifier
records.

Identifier correction, reassignment,
or deletion shall require an
authorized catalog operation.

### 8.17 FK-007 - Identifier Data Source Relationship

Constraint:

    fk_product_identifiers_data_source_id

Relationship:

    product_identifiers.data_source_id -> data_sources.id

Deletion policy:

    ON DELETE RESTRICT

Identifier provenance shall be
preserved when available.

A referenced data source shall not
be physically deleted until the
applicable identifier references
have been handled through an
approved operation.

### 8.18 FK-008 - Offer Variant Relationship

Constraint:

    fk_offers_variant_id

Relationship:

    offers.variant_id -> product_variants.id

Deletion policy:

    ON DELETE RESTRICT

A variant referenced by offers
shall not be physically deleted.

Variant deactivation or product
archival shall remove affected
records from eligible public
comparison results.

Existing offer observations may
remain available for authorized
operations.

Future price history requirements
shall be considered before
destructive commercial data
operations are introduced.

### 8.19 FK-009 - Offer Merchant Relationship

Constraint:

    fk_offers_merchant_id

Relationship:

    offers.merchant_id -> merchants.id

Deletion policy:

    ON DELETE RESTRICT

A merchant shall not be physically
deleted while dependent offers
remain.

Merchant deactivation shall be
the preferred operational action
when commercial participation ends.

Merchant deactivation shall not
automatically delete product
or offer data.

### 8.20 FK-010 - Offer Data Source Relationship

Constraint:

    fk_offers_data_source_id

Relationship:

    offers.data_source_id -> data_sources.id

Deletion policy:

    ON DELETE RESTRICT

Every offer shall retain a valid
data source reference.

The reference shall preserve
commercial provenance.

Source deactivation or approval
changes shall affect offer eligibility
according to the applicable policy.

Existing source references shall
remain intact unless a reviewed
data correction operation requires
otherwise.

### 8.21 FK-011 - Product Embedding Relationship

Constraint:

    fk_product_embeddings_variant_id

Relationship:

    product_embeddings.variant_id -> product_variants.id

Deletion policy:

    ON DELETE CASCADE

Product embeddings are reproducible
derived data.

When an authorized physical
variant deletion succeeds,
associated embedding records
shall be removed automatically.

The cascading relationship shall
not authorize variant deletion
by itself.

Variant deletion may still be
prevented by dependent offers,
identifiers, or business rules.

Product archival or variant
deactivation shall not automatically
trigger a database delete cascade.

Search eligibility shall be
evaluated independently.

### 8.22 Referential Action Diagram

```mermaid
flowchart TD
    Category["categories"]
    Brand["brands"]
    Source["data_sources"]
    Product["products"]
    Variant["product_variants"]
    Identifier["product_identifiers"]
    Merchant["merchants"]
    Offer["offers"]
    Embedding["product_embeddings"]

    Category -->|RESTRICT| Product
    Brand -->|RESTRICT| Product
    Source -->|RESTRICT| Product

    Product -->|RESTRICT| Variant

    Variant -->|RESTRICT| Identifier
    Source -->|RESTRICT| Identifier

    Variant -->|RESTRICT| Offer
    Merchant -->|RESTRICT| Offer
    Source -->|RESTRICT| Offer

    Variant -->|CASCADE| Embedding
```

The arrows represent parent-to-child
relationships and the corresponding
ON DELETE behavior.

The self-referencing category
relationship also uses RESTRICT
and is omitted from the diagram
for readability.

### 8.23 Optional Foreign Keys and Deletion Behavior

A nullable foreign key does not
automatically require ON DELETE
SET NULL.

The initial model shall preserve
optional associations whenever
they contain meaningful business
or provenance information.

For example:

    products.brand_id

The attribute permits NULL when
brand information is legitimately
unknown.

However, deleting an existing brand
shall not automatically erase
the brand association.

Explicit business correction and
physical parent deletion shall
remain separate operations.

### 8.24 Primary Key Update Policy

Primary keys shall be treated
as immutable identifiers.

All internal foreign keys shall
use:

    ON UPDATE RESTRICT

The application shall not expose
ordinary business operations for
changing primary key values.

Changes to names, descriptions,
external identifiers, or other
business attributes shall not
require primary key modification.

ON UPDATE RESTRICT protects
referenced keys from prohibited
updates but does not by itself
guarantee immutability of every
unreferenced primary key.

Application permissions and
persistence policies shall enforce
the complete immutability rule.

### 8.25 Physical Deletion vs Logical Lifecycle

The system shall distinguish
physical deletion from logical
lifecycle transitions.

| Entity | Preferred Lifecycle Action |
|---|---|
| users | Disable access or perform approved privacy deletion. |
| categories | Deactivate category. |
| brands | Controlled correction or consolidation. |
| products | Archive product. |
| product_variants | Deactivate variant. |
| product_identifiers | Controlled correction or deletion. |
| merchants | Deactivate merchant. |
| offers | Deactivate offer. |
| data_sources | Deactivate or reject source. |
| product_embeddings | Mark stale, regenerate, or delete derived records. |

Logical lifecycle transitions
shall preserve the applicable
business and retention requirements.

Physical deletion shall require
explicit authorization.

### 8.26 Product Archival Strategy

Product archival shall normally
update the product lifecycle
attributes.

Representative operation:

```sql
UPDATE products
SET
    status = 'archived',
    archived_at = CURRENT_TIMESTAMP,
    updated_at = CURRENT_TIMESTAMP
WHERE id = :product_id;
```

The statement illustrates an
application-parameterized operation.

The actual service shall validate
authorization and lifecycle state
before executing the update.

Product archival shall not
automatically remove variants,
offers, identifiers, or embeddings.

Public search and comparison
queries shall exclude archived
products and their dependent
commercial results.

### 8.27 Controlled Physical Variant Deletion

```mermaid
flowchart TD
    Start["Request physical variant deletion"]
    Auth{"Authorized deletion?"}
    Lock["Acquire required transactional locks"]
    Publish{"Would violate publication rules?"}
    References{"Dependent offers or identifiers?"}
    Delete["Delete variant"]
    Cascade["Database removes embeddings"]
    Commit["Commit transaction"]
    Reject["Reject and roll back"]

    Start --> Auth
    Auth -->|No| Reject
    Auth -->|Yes| Lock

    Lock --> Publish
    Publish -->|Yes| Reject
    Publish -->|No| References

    References -->|Yes| Reject
    References -->|No| Delete

    Delete --> Cascade
    Cascade --> Commit
```

The application shall verify
business lifecycle requirements.

Database foreign key constraints
shall provide the final
referential integrity protection.

Concurrent operations shall follow
the locking and transaction
strategy defined in Section 14.

### 8.28 Category Hierarchy Integrity

The category parent reference
shall enforce the existence
of the parent category.

Direct self-reference may be
prevented through a CHECK
constraint.

Representative expression:

```sql
CHECK (
    parent_id IS NULL
    OR parent_id <> id
)
```

Indirect cycles require validation
across multiple category records.

Example of an invalid cycle:

    Category A -> Category B
    Category B -> Category C
    Category C -> Category A

The application shall use controlled
hierarchy operations and an
appropriate concurrency strategy
to prevent such cycles.

A recursive query may support
hierarchy validation.

Concurrent hierarchy modifications
shall not be allowed to bypass
cycle prevention.

### 8.29 External Identity Key

The users entity shall not contain
a foreign key referencing Keycloak's
internal database.

The external identity relationship
shall be represented using:

    external_issuer
    external_subject

The pair shall be protected through
a composite unique constraint.

Representative definition:

```sql
CONSTRAINT uq_users_external_identity
    UNIQUE (
        external_issuer,
        external_subject
    )
```

Identity validation shall occur
through the approved authentication
architecture.

The composite key shall support
idempotent local account provisioning.

Email addresses shall not replace
stable external identity references.

### 8.30 Alternate and Business Keys

Surrogate primary keys shall be
complemented by business uniqueness
constraints where required.

| Key ID | Entity | Proposed Business Key |
|---|---|---|
| UK-001 | users | external_issuer, external_subject |
| UK-002 | users | Normalized email identity |
| UK-003 | categories | slug |
| UK-004 | brands | slug |
| UK-005 | brands | normalized_name |
| UK-006 | products | slug |
| UK-007 | product_variants | product_id, configuration_key |
| UK-008 | product_identifiers | identifier_type, identifier_namespace, normalized_value |
| UK-009 | merchants | slug |
| UK-010 | offers | merchant_id, data_source_id, external_offer_id |
| UK-011 | data_sources | source_key |
| UK-012 | product_embeddings | variant_id, model_id, model_version, configuration_version, content_hash |

Conditional uniqueness rules
shall be distinguished from
unconditional candidate keys.

Email normalization, brand matching,
identifier namespaces, offer listing
identity, and configuration identity
shall be finalized in the relevant
constraint and attribute sections.

### 8.31 Representative PostgreSQL Foreign Key Definition

```sql
ALTER TABLE offers
ADD CONSTRAINT fk_offers_variant_id
FOREIGN KEY (variant_id)
REFERENCES product_variants(id)
ON DELETE RESTRICT
ON UPDATE RESTRICT;
```

The referenced parent table
shall exist before the foreign
key is established.

The example assumes the foreign
key constraint has not already
been created.

The definition represents the
approved proposed relationship
behavior and not an executed
migration.

### 8.32 Representative Derived Data Foreign Key

```sql
ALTER TABLE product_embeddings
ADD CONSTRAINT fk_product_embeddings_variant_id
FOREIGN KEY (variant_id)
REFERENCES product_variants(id)
ON DELETE CASCADE
ON UPDATE RESTRICT;
```

The database shall remove
dependent embedding records
when a permitted parent
variant deletion succeeds.

If another constraint prevents
variant deletion, the cascading
operation shall not leave a
partially completed deletion.

### 8.33 Representative SQLAlchemy Key Mapping

```python
from uuid import UUID, uuid4

from sqlalchemy import ForeignKey
from sqlalchemy.dialects.postgresql import UUID as PG_UUID
from sqlalchemy.orm import Mapped, mapped_column

from app.core.database import Base


class ProductVariant(Base):
    __tablename__ = "product_variants"

    id: Mapped[UUID] = mapped_column(
        PG_UUID(as_uuid=True),
        primary_key=True,
        default=uuid4,
    )

    product_id: Mapped[UUID] = mapped_column(
        PG_UUID(as_uuid=True),
        ForeignKey(
            "products.id",
            name="fk_product_variants_product_id",
            ondelete="RESTRICT",
            onupdate="RESTRICT",
        ),
        nullable=False,
    )
```

The example is intentionally
incomplete.

The actual model shall contain
all required attributes defined
in Section 6.

The final import paths and ORM
configuration shall follow the
backend implementation structure.

### 8.34 SQLAlchemy and Database Cascade Alignment

SQLAlchemy relationship behavior
shall remain consistent with
database referential actions.

ORM cascade options shall not
silently bypass database-level
business protection policies.

The ORM configuration shall
distinguish:

- Object persistence behavior.
- Relationship loading.
- ORM-managed deletion.
- Database-managed deletion.
- Orphan removal behavior.

The use of delete-orphan cascades
shall require explicit review.

Database-managed deletion of
derived embeddings may use
an appropriate passive_deletes
configuration.

The implementation shall verify
behavior for both loaded and
unloaded ORM relationships.

### 8.35 Foreign Key Indexing

Foreign key constraints shall
not be assumed to create indexes
on referencing columns automatically.

The initial index design shall
evaluate referencing columns
used for:

- Parent-child joins.
- Referential integrity checks.
- Parent deletion operations.
- Product filtering.
- Offer retrieval.
- Embedding retrieval.
- Provenance investigation.

Existing composite indexes may
satisfy multiple access patterns.

Redundant indexes shall not
be introduced without justification.

Detailed indexing decisions shall
be documented in Section 12.

### 8.36 Constraint Timing

The initial foreign keys shall
use immediate, non-deferrable
constraint enforcement.

Normal insert operations shall
respect parent-child dependency
ordering.

Deferred foreign key constraints
may be considered for specialized
migration requirements where
justified.

Constraint deferral shall not
be used to permit invalid
committed application data.

### 8.37 Database Error Handling

The backend shall handle database
integrity violations through
controlled error classification.

| PostgreSQL SQLSTATE | Condition |
|---|---|
| 23502 | Not-null violation |
| 23503 | Foreign key violation |
| 23505 | Unique violation |
| 23514 | Check violation |

Database errors shall not be
returned directly to public clients.

The application shall translate
expected integrity violations
into documented API errors.

Depending on the operation:

- Invalid user references may
  produce validation errors.
- Conflicting deletion operations
  may produce conflict responses.
- Duplicate business identifiers
  may produce conflict responses.
- Unexpected database failures
  shall produce controlled
  server-side errors.

Failed transactions shall be
rolled back before their sessions
are reused.

### 8.38 Key Integrity Test Inventory

| ID | Test Scenario | Expected Result |
|---|---|---|
| KEY-T001 | Insert duplicate primary key. | Rejected. |
| KEY-T002 | Insert null primary key. | Rejected. |
| KEY-T003 | Create variant with existing product. | Accepted when other rules pass. |
| KEY-T004 | Create variant with missing product. | Rejected. |
| KEY-T005 | Create product without required category. | Rejected. |
| KEY-T006 | Create product with unknown brand represented by NULL. | Accepted when other rules pass. |
| KEY-T007 | Delete category containing products. | Rejected. |
| KEY-T008 | Delete category containing child categories. | Rejected. |
| KEY-T009 | Delete brand referenced by products. | Rejected. |
| KEY-T010 | Delete product containing variants. | Rejected. |
| KEY-T011 | Delete variant referenced by identifiers. | Rejected. |
| KEY-T012 | Delete variant referenced by offers. | Rejected. |
| KEY-T013 | Delete eligible variant containing only derived embeddings. | Variant and dependent embeddings removed. |
| KEY-T014 | Delete merchant referenced by offers. | Rejected. |
| KEY-T015 | Delete source referenced by products. | Rejected. |
| KEY-T016 | Delete source referenced by identifiers. | Rejected. |
| KEY-T017 | Delete source referenced by offers. | Rejected. |
| KEY-T018 | Modify a referenced primary key. | Rejected. |
| KEY-T019 | Insert duplicate external identity pair. | Rejected. |
| KEY-T020 | Create direct category self-reference. | Rejected. |
| KEY-T021 | Create indirect category hierarchy cycle. | Rejected by hierarchy validation. |
| KEY-T022 | Remove the last eligible variant of a published product. | Rejected by transactional lifecycle validation. |
| KEY-T023 | Archive a published product. | Product archived and dependent records preserved. |
| KEY-T024 | Delete variant while a restrictive dependent reference exists alongside embeddings. | Entire deletion rejected; embeddings preserved. |

Database-specific integrity
tests shall execute against
PostgreSQL.

Application lifecycle tests
shall verify rules beyond
foreign key enforcement.

### 8.39 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Local identity uniqueness | FR-001, FR-002, BR-001 |
| Product category references | FR-006, BR-008 |
| Product brand references | FR-006, BR-009 |
| Product variant references | BR-010 |
| Product lifecycle protection | FR-005, BR-011 |
| External identifier integrity | BR-012, BR-013 |
| Offer relationship integrity | FR-012, BR-014 |
| Commercial provenance | FR-015, BR-018, BR-021 |
| Public retrieval eligibility | BR-024 |
| Derived embedding integrity | FR-010, DEP-009 |
| Grounded recommendations | FR-018, FR-020 |

The exact requirement references
shall be verified against the
approved SRS during final
database design review.

### 8.40 Key Design Decisions

| Decision | Proposed Selection |
|---|---|
| Primary key type | UUID |
| UUID version | UUID v4 |
| Identifier generation | Application-side |
| Primary key mutability | Immutable |
| Foreign key target | Internal UUID primary key |
| Default deletion strategy | RESTRICT |
| Embedding deletion strategy | CASCADE |
| Optional references | Nullable, with explicit deletion policy |
| Key update behavior | RESTRICT |
| Constraint timing | Immediate and non-deferrable |
| External identity | Composite unique issuer and subject |
| Physical business deletion | Restricted and explicitly authorized |

The proposed key design shall
be implemented through reviewed
SQLAlchemy models and Alembic
migrations.

### 8.41 Key Design Review Checklist

- [ ] All ten primary keys are documented.
- [ ] All eleven internal foreign keys are documented.
- [ ] Foreign key names are consistent.
- [ ] Referenced columns use compatible types.
- [ ] Mandatory foreign keys are non-null.
- [ ] Optional references permit NULL.
- [ ] Deletion behavior is explicitly defined.
- [ ] Update behavior is explicitly defined.
- [ ] Derived data cascade is controlled.
- [ ] Business record deletion is restricted.
- [ ] Product archival preserves dependent records.
- [ ] Category hierarchy validation is documented.
- [ ] External identity uniqueness is documented.
- [ ] ORM and database cascade behavior is aligned.
- [ ] Foreign key indexing requirements are identified.
- [ ] Key integrity test scenarios are documented.

### 8.42 References

- PostgreSQL Constraints:
  https://www.postgresql.org/docs/current/ddl-constraints.html

- PostgreSQL UUID Type:
  https://www.postgresql.org/docs/current/datatype-uuid.html

- PostgreSQL CREATE TABLE:
  https://www.postgresql.org/docs/current/sql-createtable.html

- PostgreSQL Error Codes:
  https://www.postgresql.org/docs/current/errcodes-appendix.html

- SQLAlchemy Documentation:
  https://docs.sqlalchemy.org/

- Alembic Documentation:
  https://alembic.sqlalchemy.org/

### 8.43 Key Architecture Summary

The initial key architecture defines
ten stable primary identifiers
and eleven internal foreign key
relationships.

Authoritative business data shall
receive restrictive deletion
protection.

Derived embedding records may
use controlled cascading deletion.

Business lifecycle validation,
authorization, and transaction
management shall complement
database-level referential integrity.

The key architecture remains
subject to final design review,
migration implementation, and
PostgreSQL integration testing.

---

## 9. Constraints and Business Rules

### 9.1 Overview

This section defines the database constraints
and business integrity rules required by
SmartShop AI.

The constraint architecture shall preserve
valid application records and prevent
inconsistent database states.

Database constraints shall complement
application-level validation, authorization,
and transactional business operations.

The design shall remain aligned with the
Software Requirements Specification and
System Design Document.

### 9.2 Constraint Design Objectives

The constraint architecture shall support:

- Entity identity integrity.
- Referential integrity.
- Mandatory attribute enforcement.
- Business uniqueness.
- Monetary accuracy.
- Valid lifecycle states.
- Product identifier validation.
- Data provenance protection.
- Controlled publication.
- Commercial offer integrity.
- Embedding consistency.
- Concurrent operation safety.
- Prevention of invalid persistent data.

### 9.3 Constraint Classification

| Constraint Type | Responsibility |
|---|---|
| PRIMARY KEY | Unique entity identification. |
| FOREIGN KEY | Referential integrity. |
| NOT NULL | Mandatory attribute enforcement. |
| UNIQUE | Unconditional business uniqueness. |
| CHECK | Row-level value and state validation. |
| Partial Unique Index | Conditional uniqueness. |
| Application Validation | Domain-specific business validation. |
| Transactional Validation | Cross-row and cross-entity consistency. |
| Authorization Policy | Controlled access to business operations. |

The application shall not assume that
every business rule can be represented
as a database constraint.

### 9.4 Constraint Naming Conventions

Database constraint names shall follow
consistent naming conventions.

| Constraint Type | Naming Pattern |
|---|---|
| Primary Key | pk_table |
| Foreign Key | fk_table_column |
| Unique Constraint | uq_table_business_key |
| Check Constraint | ck_table_rule |
| Standard Index | ix_table_columns |
| Unique Index | ux_table_business_key |

Examples:

    pk_offers
    fk_offers_variant_id
    uq_products_slug
    ck_offers_price_positive
    ux_offers_external_listing

Database constraint documentation may
use the DBC identifier prefix.

The DBC prefix distinguishes database
constraints from the CON identifiers
defined in the SRS.

### 9.5 Constraint Enforcement Principles

The database shall enforce rules that
can be represented reliably through
persistent data constraints.

Application services shall enforce:

- Authorization.
- Cross-entity lifecycle policies.
- Dynamic eligibility requirements.
- Source approval requirements.
- External identifier semantics.
- Product attribute compatibility.
- AI recommendation validation.

Cross-entity operations shall use
appropriate transaction boundaries.

Database constraints shall remain
the final protection against applicable
persistent integrity violations.

### 9.6 NOT NULL Constraint Strategy

NOT NULL constraints shall follow
the physical column definitions
established in Section 6.

Mandatory attributes shall not be
permitted to contain SQL NULL.

Examples:

    products.name
    products.category_id
    product_variants.product_id
    offers.price
    offers.currency
    offers.observed_at
    offers.is_demo

Optional attributes shall remain
nullable where their absence has
a legitimate business meaning.

Examples:

    categories.parent_id
    products.brand_id
    offers.shipping_cost
    offers.external_offer_id
    product_embeddings.embedding

NOT NULL shall not be interpreted
as complete business validation.

A non-null string may still be empty
or otherwise invalid.

### 9.7 Non-Empty String Validation

Required descriptive and identifier
strings shall contain meaningful
non-empty values.

Representative database constraint:

```sql
CONSTRAINT ck_products_name_nonempty
CHECK (btrim(name) <> '')
```

The constraint provides basic
database-level protection.

Application validation shall also
handle Unicode whitespace,
normalization, input size, and
domain-specific text requirements.

Required identifier values shall
not be silently modified when
their original representation is
semantically significant.

### 9.8 UNIQUE Constraint Strategy

Unique constraints shall enforce
documented business uniqueness.

The initial schema shall distinguish:

- Single-column uniqueness.
- Composite uniqueness.
- Conditional uniqueness.
- Normalized business identity.

Primary keys shall remain independent
of business uniqueness constraints.

Unique constraints shall not be
introduced without a defined
uniqueness scope.

### 9.9 Unique Constraint Inventory

| ID | Entity | Business Key | Proposed Enforcement |
|---|---|---|---|
| UK-001 | users | external_issuer, external_subject | Composite UNIQUE |
| UK-002 | users | Canonical email identity | UNIQUE after normalization policy |
| UK-003 | categories | slug | UNIQUE |
| UK-004 | brands | slug | UNIQUE |
| UK-005 | brands | normalized_name | Matching policy required |
| UK-006 | products | slug | UNIQUE |
| UK-007 | product_variants | product_id, configuration_key | Partial unique index |
| UK-008 | product_identifiers | identifier_type, identifier_namespace, normalized_value | Composite UNIQUE |
| UK-009 | merchants | slug | UNIQUE |
| UK-010 | offers | merchant_id, data_source_id, external_offer_id | Partial unique index |
| UK-011 | data_sources | source_key | UNIQUE |
| UK-012 | product_embeddings | variant_id, model_id, model_version, configuration_version, content_hash | Composite UNIQUE |

The inventory preserves the business
key identifiers established in
Sections 4 and 8.

Policies marked as unresolved shall
be finalized before implementation
of the affected feature.

### 9.10 Single-Column Unique Constraints

The following attributes shall use
single-column unique constraints.

| Constraint Name | Table | Column |
|---|---|---|
| uq_categories_slug | categories | slug |
| uq_brands_slug | brands | slug |
| uq_products_slug | products | slug |
| uq_merchants_slug | merchants | slug |
| uq_data_sources_source_key | data_sources | source_key |

Representative definition:

```sql
ALTER TABLE products
ADD CONSTRAINT uq_products_slug
UNIQUE (slug);
```

Archived or inactive records shall
continue to reserve their unique
slug values under the initial policy.

Slug reuse shall require an explicit
future decision.

### 9.11 Composite Unique Constraints

Composite constraints shall enforce
uniqueness across multiple columns.

Representative external identity
constraint:

```sql
CONSTRAINT uq_users_external_identity
UNIQUE (
    external_issuer,
    external_subject
)
```

Representative product identifier
constraint:

```sql
CONSTRAINT uq_product_identifiers_namespace
UNIQUE (
    identifier_type,
    identifier_namespace,
    normalized_value
)
```

Representative embedding identity
constraint:

```sql
CONSTRAINT uq_product_embeddings_identity
UNIQUE (
    variant_id,
    model_id,
    model_version,
    configuration_version,
    content_hash
)
```

Individual columns within a composite
constraint shall not automatically
be considered globally unique.

### 9.12 Conditional Uniqueness

Nullable business identifiers may
require conditional uniqueness.

The initial schema shall use
partial unique indexes where
the uniqueness condition applies
only to a subset of records.

The application shall not replace
unknown identifiers with empty
strings merely to satisfy
uniqueness requirements.

### 9.13 Variant Configuration Uniqueness

The configuration_key attribute
shall represent a validated
configuration identity.

Proposed index:

```sql
CREATE UNIQUE INDEX
    ux_product_variants_configuration
ON product_variants (
    product_id,
    configuration_key
)
WHERE configuration_key IS NOT NULL;
```

The index shall prevent duplicate
known configurations within the
same canonical product.

Variants without a validated
configuration key may exist
during controlled draft preparation.

The application shall not treat
the absence of a configuration key
as evidence that two variants
represent different configurations.

The configuration identity policy
shall be finalized in Section 11.

### 9.14 Offer Listing Uniqueness

External offer identifiers shall
be interpreted within their
documented merchant and source scope.

Proposed index:

```sql
CREATE UNIQUE INDEX
    ux_offers_external_listing
ON offers (
    merchant_id,
    data_source_id,
    external_offer_id
)
WHERE external_offer_id IS NOT NULL;
```

The index shall prevent duplicate
known listing identities within
the defined source scope.

Multiple listings for the same
merchant and product variant
may remain valid.

Offers without an external listing
identifier shall require a separate
matching policy.

The proposed fallback may use
a validated source-specific listing
reference or canonical URL.

URL equivalence and cross-source
duplicate handling remain open
implementation decisions.

### 9.15 Email Uniqueness Policy

The user email identity shall remain
consistent with BR-001 and the
configured identity provider.

The proposed initial approach is:

- Use the validated identity provider
  email value.
- Apply an explicitly documented
  canonical comparison policy.
- Maintain database-level uniqueness.
- Handle identity synchronization
  conflicts through controlled errors.
- Never merge different users solely
  because their email values match.

Email case handling shall remain
consistent with the identity
provider configuration.

Provider-specific transformations,
such as removing dots or plus
addressing, shall not be applied
without a documented requirement.

The final constraint expression
shall be selected before identity
implementation.

### 9.16 Brand Normalization Policy

The normalized_name attribute
shall support controlled brand
matching and duplicate detection.

Normalization may consider:

- Leading and trailing whitespace.
- Consistent Unicode normalization.
- Documented case handling.
- Controlled whitespace normalization.

Normalization shall not automatically
remove meaningful brand distinctions.

The proposed design shall initially
use normalized_name for matching.

A global unique constraint shall
only be introduced after the
brand identity and collision
resolution policy has been approved.

### 9.17 Slug Validation

Slugs shall support stable URL
identification.

The proposed initial format uses:

- Lowercase ASCII letters.
- Decimal digits.
- Single hyphen separators.
- No leading or trailing hyphen.
- Maximum 255 characters.

Representative constraint:

```sql
CHECK (
    slug ~ '^[a-z0-9]+(-[a-z0-9]+)*$'
)
```

The format shall apply consistently
to categories, brands, products,
and merchants.

Slug generation and collision
resolution shall be controlled
by the application.

Human-readable display names shall
remain separate from slugs.

### 9.18 Lifecycle Status Constraints

| Entity or Column | Allowed Values |
|---|---|
| users.status | active, disabled |
| products.status | draft, published, archived |
| offers.availability_status | in_stock, out_of_stock, preorder, unknown |
| offers.verification_status | unverified, verified, rejected |
| data_sources.approval_status | pending, approved, rejected |
| product_embeddings.status | pending, ready, failed, stale |

Representative product status
constraint:

```sql
CONSTRAINT ck_products_status
CHECK (
    status IN (
        'draft',
        'published',
        'archived'
    )
)
```

Database status constraints shall
restrict the permitted values.

Allowed transitions between states
shall be enforced separately by
application services.

### 9.19 Product Lifecycle Constraints

The product lifecycle shall
distinguish draft, published,
and archived records.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Published: Valid publication
    Published --> Draft: Unpublish
    Draft --> Archived: Archive
    Published --> Archived: Archive
```

The initial lifecycle shall not
provide unrestricted restoration
of archived products.

Restoration may be introduced
through an explicitly reviewed
future policy.

Archived products shall contain
an archival timestamp.

Proposed constraint:

```sql
CONSTRAINT ck_products_archival_state
CHECK (
    (
        status = 'archived'
        AND archived_at IS NOT NULL
    )
    OR
    (
        status <> 'archived'
        AND archived_at IS NULL
    )
)
```

Publication shall additionally
require eligible category,
variant, attribute, and
provenance information.

### 9.20 Product Publication Business Rules

A product may be published only
when the applicable publication
requirements are satisfied.

The publication service shall verify:

- The product exists.
- The caller is authorized.
- The product is in an eligible state.
- The assigned category is eligible.
- At least one eligible variant exists.
- Required variant attributes are valid.
- Applicable data provenance is approved.
- No conflicting integrity condition exists.

Product publication shall execute
within a controlled transaction.

The system shall prevent a
published product from losing its
last eligible variant.

The rule cannot be expressed
reliably through an ordinary
row-level CHECK constraint alone.

### 9.21 Category Hierarchy Constraints

Each category may reference
zero or one parent category.

Direct self-reference shall be
prohibited.

```sql
CONSTRAINT ck_categories_parent_not_self
CHECK (
    parent_id IS NULL
    OR parent_id <> id
)
```

Indirect cycles shall also
be prohibited.

The application shall validate
the category ancestor chain
before hierarchy changes.

Concurrent hierarchy updates
shall use a consistent
transactional strategy.

The detailed locking policy
shall be defined in Section 14.

### 9.22 JSONB Structural Constraints

The product variant attributes
column shall contain a JSON object.

```sql
CONSTRAINT ck_product_variants_attributes_object
CHECK (
    jsonb_typeof(attributes) = 'object'
)
```

The category attribute_schema
column may contain SQL NULL
or a JSON object.

```sql
CONSTRAINT ck_categories_attribute_schema_object
CHECK (
    attribute_schema IS NULL
    OR jsonb_typeof(attribute_schema) = 'object'
)
```

These constraints shall protect
the expected JSON structure.

Category-specific attribute
semantics shall be enforced
through application validation.

A JSON array, scalar value,
or JSON null shall not satisfy
the proposed object requirement.

### 9.23 Product Identifier Type Constraints

The initial identifier types are:

- gtin
- mpn
- source_local

Representative constraint:

```sql
CONSTRAINT ck_product_identifiers_type
CHECK (
    identifier_type IN (
        'gtin',
        'mpn',
        'source_local'
    )
)
```

Identifier-specific validation
shall occur before persistence.

The identifier namespace shall
remain consistent with its
identifier type.

### 9.24 GTIN Validation Policy

GTIN identifiers shall support
the approved standard lengths:

- GTIN-8.
- GTIN-12.
- GTIN-13.
- GTIN-14.

The application shall verify:

- Numeric character representation.
- Supported identifier length.
- Valid check digit.
- Canonical representation.
- Appropriate uniqueness namespace.

The proposed canonical comparison
representation is a 14-digit
GTIN value padded with leading
zeros where applicable.

The original identifier representation
shall remain available separately.

Examples:

    Original:   4006381333931
    Normalized: 04006381333931

GTIN identifiers shall use the
global identifier namespace.

A valid checksum shall not by
itself prove that a GTIN has
been legitimately assigned to
a particular product.

Conflicting product associations
shall require controlled review.

### 9.25 Manufacturer Identifier Policy

Manufacturer Part Numbers shall
be interpreted within a validated
manufacturer namespace.

The application shall not assume
global MPN uniqueness.

Manufacturer identity resolution
shall occur before authoritative
MPN matching.

Source-local identifiers shall
use a stable approved source
namespace.

The final namespace encoding
shall be documented before
identifier implementation.

### 9.26 Monetary Constraints

Offer prices shall be finite
and strictly positive.

```sql
CONSTRAINT ck_offers_price_positive
CHECK (
    price > 0
    AND price < 'Infinity'::numeric
)
```

Shipping costs shall be finite
and non-negative when known.

```sql
CONSTRAINT ck_offers_shipping_cost
CHECK (
    shipping_cost IS NULL
    OR (
        shipping_cost >= 0
        AND shipping_cost < 'Infinity'::numeric
    )
)
```

The constraints shall reject
invalid monetary states,
including NaN values.

The application shall validate
decimal scale before persistence
to prevent unintended rounding.

### 9.27 Currency Constraints

Currency values shall use
uppercase three-character codes.

```sql
CONSTRAINT ck_offers_currency_format
CHECK (
    currency ~ '^[A-Z]{3}$'
)
```

Format validation shall not
establish that a currency
code is semantically valid.

The application shall validate
codes against its approved
currency set.

The initial public comparison
scope shall support CHF.

Approved non-CHF observations
may be retained only under
a documented storage policy.

Incompatible currencies shall
not participate in direct
price comparisons.

### 9.28 Country Code Constraints

Merchant country codes shall
follow uppercase two-character
code conventions.

```sql
CONSTRAINT ck_merchants_country_format
CHECK (
    country_code ~ '^[A-Z]{2}$'
)
```

Application validation shall
verify semantic membership
in the approved country set.

The initial market scope
shall support Switzerland.

### 9.29 Offer Availability Constraints

The availability_status attribute
shall use the defined states:

```sql
CONSTRAINT ck_offers_availability
CHECK (
    availability_status IN (
        'in_stock',
        'out_of_stock',
        'preorder',
        'unknown'
    )
)
```

Availability shall remain distinct
from offer lifecycle and
verification status.

An active offer may be
temporarily unavailable.

Unknown availability shall not
be represented as in_stock.

### 9.30 Offer Verification Constraints

The verification_status attribute
shall contain an approved value.

```sql
CONSTRAINT ck_offers_verification
CHECK (
    verification_status IN (
        'unverified',
        'verified',
        'rejected'
    )
)
```

The proposed initial verification
policy shall require verified_at
for verified observations.

```sql
CONSTRAINT ck_offers_verified_at
CHECK (
    verification_status <> 'verified'
    OR verified_at IS NOT NULL
)
```

Verification shall apply to the
specific observed commercial data.

Changes to relevant offer facts
shall invalidate or refresh the
applicable verification state.

A verification timestamp alone
shall not establish current
availability or price freshness.

### 9.31 Demonstration Data Protection

The is_demo attribute shall
explicitly identify demonstration
offers.

The proposed initial policy shall
prevent demo offers from receiving
verified retailer status.

```sql
CONSTRAINT ck_offers_demo_verification
CHECK (
    NOT is_demo
    OR verification_status <> 'verified'
)
```

Synthetic dataset validation may
occur internally without changing
a demo offer into a verified
commercial retailer observation.

Cross-table consistency between
offer classification and data
source type shall be enforced
through application services.

Public API responses shall
preserve demonstration labeling.

### 9.32 Offer Freshness Rules

Offer freshness shall be derived
from observed_at and the
applicable freshness policy.

Freshness shall not be inferred
solely from updated_at.

The approved policy shall
distinguish:

- Fresh observations.
- Stale observations.
- Unknown freshness.

The final freshness thresholds
remain open until offer
comparison implementation.

Time-dependent freshness shall
not be implemented using a
static CHECK constraint that
depends on the current time.

Eligibility shall be evaluated
when commercial information
is retrieved or used.

### 9.33 Offer Eligibility Business Rules

An offer shall be considered
for public comparison only when
the applicable eligibility
conditions are satisfied.

The application shall evaluate:

- Product publication state.
- Variant eligibility.
- Offer active state.
- Merchant active state.
- Source approval and applicable usage rights.
- Currency compatibility.
- Verification state.
- Demonstration data policy.
- Offer freshness.
- Availability requirements.

Demonstration and verified offers
shall remain distinguishable.

Unknown shipping costs shall
not be treated as zero.

An offer may be stored without
being eligible for public
comparison.

### 9.34 Data Source Type Constraints

The initial source types are:

```sql
CONSTRAINT ck_data_sources_type
CHECK (
    source_type IN (
        'synthetic',
        'manual',
        'external_dataset',
        'retailer_api',
        'product_feed'
    )
)
```

The presence of a supported
source type shall not grant
permission to use the source.

Source approval and usage rights
shall be validated separately.

### 9.35 Data Source Approval Constraints

```sql
CONSTRAINT ck_data_sources_approval
CHECK (
    approval_status IN (
        'pending',
        'approved',
        'rejected'
    )
)
```

The proposed initial policy shall
prevent activation of unapproved
sources.

```sql
CONSTRAINT ck_data_sources_active_approved
CHECK (
    NOT is_active
    OR approval_status = 'approved'
)
```

Approval does not require
a source to remain active.

External data usage shall require
appropriate licensing or
authorization information.

Source rejection or deactivation
shall preserve existing
provenance references.

The application shall re-evaluate
affected public data eligibility.

### 9.36 Embedding Status Constraints

```sql
CONSTRAINT ck_product_embeddings_status
CHECK (
    status IN (
        'pending',
        'ready',
        'failed',
        'stale'
    )
)
```

Ready embeddings shall contain
a valid vector and a successful
generation timestamp.

```sql
CONSTRAINT ck_product_embeddings_ready
CHECK (
    status <> 'ready'
    OR (
        embedding IS NOT NULL
        AND generated_at IS NOT NULL
    )
)
```

Pending or failed records may
contain no vector.

Stale records may retain previous
vectors for controlled operational
purposes but shall not participate
in current semantic retrieval.

### 9.37 Embedding Content Hash Constraints

The proposed SHA-256 content
fingerprint shall use a lowercase
64-character hexadecimal
representation.

```sql
CONSTRAINT ck_product_embeddings_content_hash
CHECK (
    content_hash ~ '^[0-9a-f]{64}$'
)
```

The hash shall be generated
from a deterministic and versioned
source content representation.

The hash shall not replace
the actual authoritative
product information.

### 9.38 Embedding Compatibility Rules

Semantic retrieval shall use
compatible embeddings.

The Search Module shall verify:

- Embedding model identifier.
- Model version.
- Configuration version.
- Vector dimensions.
- Source content version.
- Embedding lifecycle state.
- Authoritative product eligibility.

A non-null embedding vector
shall not automatically be
eligible for semantic retrieval.

Cosine-based retrieval shall
exclude invalid zero-norm
vectors where applicable.

The detailed vector validation
policy shall be finalized in
Section 13.

### 9.39 Common Timestamp Constraints

All MVP business tables shall
maintain consistent persistence
timestamps.

Representative constraint:

```sql
CHECK (
    isfinite(created_at)
    AND isfinite(updated_at)
    AND updated_at >= created_at
)
```

The constraint shall be applied
with table-specific names.

Additional optional timestamps
shall contain finite values
when provided.

Product archival, offer
observation, verification, and
embedding generation timestamps
shall follow their documented
business semantics.

Time-sensitive validation shall
occur through application logic
where appropriate.

### 9.40 Database Check Constraint Inventory

The following inventory defines
the initial named rule groups.

| ID | Table | Constraint or Rule |
|---|---|---|
| DBC-001 | users | ck_users_status |
| DBC-002 | users | Required identity strings are non-empty |
| DBC-003 | categories | ck_categories_name_nonempty |
| DBC-004 | categories | ck_categories_slug_format |
| DBC-005 | categories | ck_categories_parent_not_self |
| DBC-006 | categories | ck_categories_attribute_schema_object |
| DBC-007 | brands | ck_brands_name_nonempty |
| DBC-008 | brands | ck_brands_slug_format |
| DBC-009 | brands | ck_brands_normalized_name_nonempty |
| DBC-010 | products | ck_products_name_nonempty |
| DBC-011 | products | ck_products_slug_format |
| DBC-012 | products | ck_products_status |
| DBC-013 | products | ck_products_archival_state |
| DBC-014 | product_variants | ck_product_variants_name_nonempty |
| DBC-015 | product_variants | ck_product_variants_attributes_object |
| DBC-016 | product_variants | Configuration key is non-empty when present |
| DBC-017 | product_identifiers | ck_product_identifiers_type |
| DBC-018 | product_identifiers | Required identifier strings are non-empty |
| DBC-019 | merchants | ck_merchants_name_nonempty |
| DBC-020 | merchants | ck_merchants_slug_format |
| DBC-021 | merchants | ck_merchants_country_format |
| DBC-022 | offers | ck_offers_price_positive |
| DBC-023 | offers | ck_offers_shipping_cost |
| DBC-024 | offers | ck_offers_currency_format |
| DBC-025 | offers | ck_offers_availability |
| DBC-026 | offers | ck_offers_verification |
| DBC-027 | offers | ck_offers_verified_at |
| DBC-028 | offers | ck_offers_demo_verification |
| DBC-029 | offers | Listing references are non-empty when present |
| DBC-030 | data_sources | ck_data_sources_type |
| DBC-031 | data_sources | ck_data_sources_approval |
| DBC-032 | data_sources | ck_data_sources_active_approved |
| DBC-033 | data_sources | Required source strings are non-empty |
| DBC-034 | product_embeddings | ck_product_embeddings_status |
| DBC-035 | product_embeddings | ck_product_embeddings_ready |
| DBC-036 | product_embeddings | ck_product_embeddings_content_hash |
| DBC-037 | product_embeddings | Required model identity strings are non-empty |
| DBC-038 | All MVP tables | Persistence timestamp integrity |
| DBC-039 | Applicable tables | Optional event timestamps are finite |

These entries represent constraint
design groups.

A rule group may produce multiple
physical database constraints.

Primary keys, foreign keys, unique
constraints, and NOT NULL definitions
are documented separately.

### 9.41 Cross-Entity Business Rule Inventory

| ID | Rule | Enforcement |
|---|---|---|
| DBR-001 | Published products require eligible variants. | Transactional service validation |
| DBR-002 | Category hierarchies must remain acyclic. | Hierarchy validation and locking |
| DBR-003 | Product attributes must match category definitions. | Application validation |
| DBR-004 | Materially different configurations must remain distinguishable. | Configuration identity policy |
| DBR-005 | Identifier conflicts must not merge unrelated products. | Matching and review policy |
| DBR-006 | Public offers require eligible products and variants. | Query and service validation |
| DBR-007 | Public offers require eligible merchants. | Query and service validation |
| DBR-008 | Commercial data requires applicable source approval. | Provenance policy |
| DBR-009 | Demonstration classification must match source provenance. | Transactional service validation |
| DBR-010 | Incompatible currencies must not be compared directly. | Comparison service |
| DBR-011 | Unknown shipping costs must remain distinguishable. | Persistence and response validation |
| DBR-012 | Freshness must be evaluated using observation timestamps. | Dynamic eligibility policy |
| DBR-013 | Offer changes must preserve verification consistency. | Offer lifecycle service |
| DBR-014 | Embeddings must match the active vector configuration. | Search service |
| DBR-015 | Stale embeddings must not be treated as current. | Retrieval eligibility validation |
| DBR-016 | Disabled users must not receive protected access. | Identity and authorization service |
| DBR-017 | Administrative writes require authorization. | Application authorization |
| DBR-018 | AI recommendations must reference authoritative eligible records. | AI response validation |
| DBR-019 | Primary identifiers must remain immutable. | Persistence and authorization policy |
| DBR-020 | Physical deletion must respect lifecycle and retention rules. | Application service and database constraints |

Database business rule identifiers
shall remain distinct from the
original SRS business rule identifiers.

### 9.42 Transactional Business Rule Enforcement

Cross-entity validation shall
execute within controlled
transaction boundaries.

Representative publication flow:

```mermaid
flowchart TD
    Request["Publication request"]
    Authorize["Validate authorization"]
    Lock["Lock relevant product state"]
    Validate{"Publication rules satisfied?"}
    Update["Update publication status"]
    Commit["Commit transaction"]
    Reject["Reject and roll back"]

    Request --> Authorize
    Authorize --> Lock
    Lock --> Validate

    Validate -->|Yes| Update
    Update --> Commit

    Validate -->|No| Reject
```

Every operation that can modify
the protected invariant shall
follow the same concurrency
protocol.

A validation query alone shall
not be considered sufficient
protection against concurrent
state changes.

### 9.43 Database and Application Enforcement Matrix

| Rule | Database | Application |
|---|---|---|
| Unique internal identifiers | PRIMARY KEY | UUID generation |
| Valid parent references | FOREIGN KEY | Context validation |
| Required attributes | NOT NULL | Request validation |
| Positive prices | CHECK | Decimal validation |
| Valid status values | CHECK | Lifecycle transitions |
| Unique external identities | UNIQUE | Trusted identity provisioning |
| Unique known listings | Partial unique index | Matching policy |
| Category hierarchy cycles | Direct self-reference check | Recursive validation |
| Product publication | Supporting constraints | Transactional service rules |
| Offer freshness | Timestamp storage | Dynamic evaluation |
| User authorization | Restricted database access | RBAC and resource policies |
| AI recommendation grounding | Authoritative records | Deterministic response validation |

The enforcement layers shall
complement one another.

### 9.44 Constraint Violation Handling

Expected database integrity
violations shall be translated
into controlled application
errors.

Representative PostgreSQL
error classifications:

| SQLSTATE | Meaning |
|---|---|
| 23502 | Not-null violation |
| 23503 | Foreign key violation |
| 23505 | Unique violation |
| 23514 | Check violation |

Error responses shall not expose
raw database statements, internal
connection information, or
unnecessary sensitive values.

Failed transactions shall be
rolled back.

Expected duplicate and lifecycle
conflicts shall follow the
API error strategy defined
in the SDD.

### 9.45 Constraint Test Inventory

| ID | Test Scenario | Expected Result |
|---|---|---|
| DBC-T001 | Insert product with null name. | Rejected. |
| DBC-T002 | Insert product with empty name. | Rejected. |
| DBC-T003 | Insert duplicate product slug. | Rejected. |
| DBC-T004 | Insert malformed slug. | Rejected. |
| DBC-T005 | Insert duplicate external identity pair. | Rejected. |
| DBC-T006 | Insert invalid user status. | Rejected. |
| DBC-T007 | Insert direct category self-reference. | Rejected. |
| DBC-T008 | Create an indirect category cycle. | Rejected by transactional validation. |
| DBC-T009 | Insert invalid product status. | Rejected. |
| DBC-T010 | Archive product without archival timestamp. | Rejected. |
| DBC-T011 | Publish product without eligible variants. | Rejected by service validation. |
| DBC-T012 | Remove last eligible variant of a published product. | Rejected by transactional validation. |
| DBC-T013 | Insert JSON array as variant attributes. | Rejected. |
| DBC-T014 | Insert invalid category-specific attribute. | Rejected by application validation. |
| DBC-T015 | Insert duplicate known configuration identity. | Rejected. |
| DBC-T016 | Insert GTIN with invalid check digit. | Rejected by identifier validation. |
| DBC-T017 | Insert duplicate normalized identifier in the same namespace. | Rejected. |
| DBC-T018 | Insert zero offer price. | Rejected. |
| DBC-T019 | Insert negative offer price. | Rejected. |
| DBC-T020 | Insert NaN offer price. | Rejected. |
| DBC-T021 | Insert price with unsupported decimal scale through the API. | Rejected by application validation. |
| DBC-T022 | Insert unknown shipping cost as NULL. | Accepted when other rules pass. |
| DBC-T023 | Insert known free shipping as zero. | Accepted when other rules pass. |
| DBC-T024 | Insert negative shipping cost. | Rejected. |
| DBC-T025 | Insert invalid currency format. | Rejected. |
| DBC-T026 | Compare incompatible currencies. | Comparison excluded or rejected. |
| DBC-T027 | Insert invalid availability status. | Rejected. |
| DBC-T028 | Insert verified offer without verification timestamp. | Rejected. |
| DBC-T029 | Mark demo offer as verified retailer data. | Rejected. |
| DBC-T030 | Insert duplicate external offer identity. | Rejected. |
| DBC-T031 | Activate an unapproved source. | Rejected. |
| DBC-T032 | Retrieve offer from an ineligible source. | Excluded from eligible results. |
| DBC-T033 | Insert ready embedding without vector. | Rejected. |
| DBC-T034 | Insert ready embedding without generation timestamp. | Rejected. |
| DBC-T035 | Insert malformed embedding content hash. | Rejected. |
| DBC-T036 | Insert duplicate embedding identity. | Rejected. |
| DBC-T037 | Retrieve stale embedding as current. | Excluded. |
| DBC-T038 | Insert updated_at earlier than created_at. | Rejected. |
| DBC-T039 | Submit fabricated AI offer price. | Rejected or corrected by response validation. |
| DBC-T040 | Perform concurrent updates that would violate publication rules. | Invariant remains preserved. |

Database-specific tests shall
execute against PostgreSQL.

Application and concurrency tests
shall verify rules that extend
beyond row-level constraints.

### 9.46 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Account uniqueness | FR-001, BR-001 |
| Authorization and disabled accounts | FR-003, FR-031, BR-002, BR-003 |
| Product catalog validation | FR-005, FR-006 |
| Product identifiers | BR-012, BR-013 |
| Product publication | BR-011, BR-024 |
| Product comparison | FR-012, FR-013, FR-014 |
| Offer integrity | BR-014 through BR-023 |
| Currency handling | FR-039 |
| Semantic retrieval | FR-010, DEP-009 |
| Grounded AI recommendations | FR-017 through FR-020 |
| Data licensing and provenance | BR-052, BR-053 |

Exact requirement references shall
be verified against the approved
SRS during the final ERD review.

### 9.47 Remaining Constraint Decisions

| Decision | Resolution Stage |
|---|---|
| Exact email normalization expression | Identity design and implementation |
| Global brand name uniqueness | Catalog implementation |
| Configuration identity generation | Section 11 |
| Identifier namespace encoding | Identifier implementation |
| Offer fallback listing identity | Offer implementation |
| Offer freshness thresholds | Comparison implementation |
| Category hierarchy locking | Section 14 |
| Embedding dimensions and vector validation | Section 13 |
| Timestamp update mechanism | Section 14 |

Open decisions shall be resolved
before implementation of the
affected business capability.

### 9.48 Constraint Review Checklist

- [ ] Mandatory and optional attributes are consistent.
- [ ] Primary and foreign keys match Section 8.
- [ ] Business uniqueness policies are documented.
- [ ] Partial unique index requirements are documented.
- [ ] Monetary values reject invalid states.
- [ ] Lifecycle states are constrained.
- [ ] Product publication rules are documented.
- [ ] Category cycle prevention is documented.
- [ ] JSONB structural integrity is protected.
- [ ] Identifier validation rules are documented.
- [ ] Offer verification rules are documented.
- [ ] Demonstration data protection is documented.
- [ ] Source approval rules are documented.
- [ ] Embedding consistency rules are documented.
- [ ] Transactional rules are identified.
- [ ] Constraint test scenarios are defined.
- [ ] Open implementation decisions are documented.

### 9.49 References

- PostgreSQL Constraints:
  https://www.postgresql.org/docs/current/ddl-constraints.html

- PostgreSQL Partial Indexes:
  https://www.postgresql.org/docs/current/indexes-partial.html

- PostgreSQL Numeric Types:
  https://www.postgresql.org/docs/current/datatype-numeric.html

- PostgreSQL Error Codes:
  https://www.postgresql.org/docs/current/errcodes-appendix.html

### 9.50 Constraint Architecture Summary

The constraint architecture combines
database-level integrity protection
with application-level business
validation and transaction management.

Persistent database constraints
shall prevent invalid local record
states and inconsistent relationships.

Application services shall preserve
cross-entity business invariants.

The proposed design remains subject
to migration implementation,
integration testing, and final
requirements verification.

---

## 10. Database Normalization

### 10.1 Overview

Database normalization shall organize
application information according to
its business meaning and functional
dependencies.

The normalization strategy shall reduce
unnecessary data redundancy and
prevent avoidable data modification
anomalies.

SmartShop AI shall target Third
Normal Form for its core relational
business entities.

Controlled exceptions shall be
documented where derived or flexible
data representations provide
justified application benefits.

### 10.2 Normalization Objectives

The normalization strategy shall support:

- Consistent business information.
- Reduced unnecessary duplication.
- Reliable data modification.
- Explicit entity responsibilities.
- Prevention of insertion anomalies.
- Prevention of update anomalies.
- Prevention of deletion anomalies.
- Clear functional dependencies.
- Maintainable relationships.
- Controlled schema evolution.

Normalization shall not be treated
as a replacement for business
validation or performance analysis.

### 10.3 Functional Dependency

A functional dependency exists when
the value of one attribute or
attribute group determines the
value of another attribute.

Notation:

    X -> Y

X represents the determinant.

Y represents the dependent
attribute or attribute group.

Representative dependencies in
SmartShop AI include:

    brand_id -> brand_name
    category_id -> category_name
    product_id -> product_name
    variant_id -> product_id
    merchant_id -> merchant_name
    offer_id -> price, currency

Functional dependencies shall
reflect business semantics
rather than accidental patterns
in sample data.

### 10.4 Candidate Keys and Prime Attributes

A candidate key is a minimal
set of attributes that uniquely
identifies a relation tuple.

A prime attribute is an attribute
that belongs to at least one
candidate key.

A non-prime attribute does not
belong to any candidate key.

Normalization analysis shall
consider all candidate keys,
not only the selected primary key.

Conditional uniqueness rules
shall not automatically be
treated as candidate keys for
the complete relation.

### 10.5 Initial Unnormalized Example

Consider an unnormalized product
comparison structure.

| Product | Brand | Variant | Offers |
|---|---|---|---|
| Demo Laptop Pro | Demo Brand | 24 GB RAM | Merchant A: CHF 1799; Merchant B: CHF 1849 |
| Demo Laptop Air | Demo Brand | 16 GB RAM | Merchant A: CHF 1299; Merchant C: CHF 1349 |

The structure contains repeating
commercial offer groups.

Problems include:

- Difficult individual offer retrieval.
- Complex price updates.
- Unnecessary brand duplication.
- Limited referential integrity.
- Unclear merchant identity.
- Difficult source tracking.

The unnormalized structure shall
not serve as the authoritative
application schema.

### 10.6 First Normal Form

First Normal Form requires
relations to represent attribute
values according to their
defined domains without
uncontrolled repeating groups.

Product offers shall be
represented as individual
relational records.

A simplified first-normal-form
example is:

| Variant ID | Merchant ID | Product Name | Brand Name | Price |
|---|---|---|---|---:|
| V1 | M1 | Demo Laptop Pro | Demo Brand | 1799.00 |
| V1 | M2 | Demo Laptop Pro | Demo Brand | 1849.00 |
| V2 | M1 | Demo Laptop Air | Demo Brand | 1299.00 |
| V2 | M3 | Demo Laptop Air | Demo Brand | 1349.00 |

For this simplified example,
assume one listing per merchant
and variant.

The candidate key is:

    (variant_id, merchant_id)

The actual SmartShop AI schema
allows multiple merchant listings
and uses a different offer
identity strategy.

### 10.7 First Normal Form Review

SmartShop AI shall apply the
following modeling rules:

- Offers shall use individual rows.
- Product identifiers shall use individual rows.
- Merchants shall use independent records.
- Category relationships shall use foreign keys.
- Product configurations shall use variant records.
- Embedding versions shall use individual records.

Comma-separated lists shall not
replace relational associations.

JSONB attributes and vector values
shall receive separate analysis
because they intentionally use
structured database-supported
value domains.

### 10.8 Second Normal Form

A relation is in Second Normal
Form when it is in First Normal
Form and every non-prime
attribute is fully functionally
dependent on every candidate key.

Partial dependencies shall be
removed where a non-prime
attribute depends on only part
of a composite candidate key.

In the simplified comparison
relation:

    (variant_id, merchant_id)
        -> price

However:

    variant_id -> product_name
    variant_id -> brand_name

Product information does not
depend on the complete
comparison key.

The product and offer facts
shall therefore be separated.

### 10.9 Second Normal Form Example

Product variant relation:

| Variant ID | Product Name | Brand ID | Brand Name |
|---|---|---|---|
| V1 | Demo Laptop Pro | B1 | Demo Brand |
| V2 | Demo Laptop Air | B1 | Demo Brand |

Offer relation:

| Variant ID | Merchant ID | Price |
|---|---|---:|
| V1 | M1 | 1799.00 |
| V1 | M2 | 1849.00 |
| V2 | M1 | 1299.00 |
| V2 | M3 | 1349.00 |

The offer relation no longer
duplicates the associated
product descriptions.

Brand information remains
duplicated in the intermediate
product variant relation.

Further decomposition shall
address the remaining
transitive dependencies.

### 10.10 Third Normal Form

A relation is in Third Normal
Form when, for every non-trivial
functional dependency X -> A,
at least one of the following
conditions is satisfied:

- X is a superkey.
- A is a prime attribute.

Third Normal Form prevents
inappropriate dependencies
between non-key business
attributes.

The simplified explanation
is that non-key facts should
depend on the applicable key,
rather than another unrelated
non-key determinant.

### 10.11 Transitive Dependency Example

Consider the following dependency:

    product_id -> brand_id
    brand_id -> brand_name

This implies:

    product_id -> brand_name

Storing brand_name directly
in every product record
would duplicate information
owned by the brand entity.

The normalized model shall
store:

    brands.id
    brands.name

and:

    products.brand_id

The product record shall
reference the brand record.

Brand display information
shall be retrieved through
the applicable relationship.

### 10.12 Third Normal Form Example

The resulting relational structure
separates business facts according
to their respective entities.

Brands:

| ID | Name |
|---|---|
| B1 | Demo Brand |

Products:

| ID | Name | Brand ID |
|---|---|---|
| P1 | Demo Laptop Pro | B1 |
| P2 | Demo Laptop Air | B1 |

Product variants:

| ID | Product ID | Configuration |
|---|---|---|
| V1 | P1 | 24 GB RAM |
| V2 | P2 | 16 GB RAM |

Merchants:

| ID | Name |
|---|---|
| M1 | Demo Merchant A |
| M2 | Demo Merchant B |
| M3 | Demo Merchant C |

Offers:

| ID | Variant ID | Merchant ID | Price |
|---|---|---|---:|
| O1 | V1 | M1 | 1799.00 |
| O2 | V1 | M2 | 1849.00 |
| O3 | V2 | M1 | 1299.00 |
| O4 | V2 | M3 | 1349.00 |

The example omits several actual
schema attributes for readability.

The full schema shall follow
Section 6.

### 10.13 Normalization Transformation

```mermaid
flowchart TD
    UNF["Unnormalized product data"]
    NF1["1NF - Individual offer records"]
    NF2["2NF - Separate product and offer facts"]
    NF3["3NF - Separate brand, product, variant, merchant, and offer entities"]
    Design["SmartShop AI relational design"]

    UNF --> NF1
    NF1 --> NF2
    NF2 --> NF3
    NF3 --> Design
```

The transformation represents
a conceptual normalization example.

It does not represent an executed
database migration sequence.

### 10.14 Insertion Anomaly

An insertion anomaly occurs when
a business fact cannot be added
independently because an
unrelated fact is required
by the existing data structure.

Example:

A merchant cannot be registered
without simultaneously creating
a product offer.

The normalized design shall
allow merchant records to
exist independently of offers.

Similarly, categories and brands
may exist before related
products are created.

### 10.15 Update Anomaly

An update anomaly occurs when
one business fact is duplicated
across multiple records and
must be modified consistently
in several locations.

Example:

A brand name is stored in
hundreds of offer records.

Changing the brand name
requires updating every
duplicated value.

The normalized model shall
store the brand name in
the brands entity.

Related product and offer
information shall reference
the authoritative brand record
through their relationships.

### 10.16 Deletion Anomaly

A deletion anomaly occurs when
removing one business fact
unintentionally removes
another independent fact.

Example:

Deleting the last offer from
a merchant also removes the
only stored merchant information.

The normalized model shall
maintain independent merchant
records.

Deleting or deactivating an
offer shall not automatically
delete the merchant identity.

The deletion strategy defined
in Section 8 shall preserve
appropriate business records.

### 10.17 Functional Dependency Inventory

| ID | Entity | Principal Functional Dependency |
|---|---|---|
| FD-001 | users | id determines local user attributes |
| FD-002 | categories | id determines category attributes |
| FD-003 | brands | id determines brand attributes |
| FD-004 | products | id determines canonical product attributes |
| FD-005 | product_variants | id determines variant attributes |
| FD-006 | product_identifiers | id determines identifier attributes |
| FD-007 | merchants | id determines merchant attributes |
| FD-008 | offers | id determines offer attributes |
| FD-009 | data_sources | id determines source attributes |
| FD-010 | product_embeddings | id determines embedding record attributes |

This inventory represents principal
identifier-based dependencies.

It shall not be interpreted as
a complete proof that each
relation satisfies Third Normal
Form or BCNF.

Additional business dependencies
shall be reviewed separately.

### 10.18 Alternate Key Dependencies

Confirmed alternate business
keys may also determine
entity attributes.

Examples include:

    external_issuer, external_subject
        -> local user attributes

    categories.slug
        -> category attributes

    products.slug
        -> canonical product attributes

    data_sources.source_key
        -> data source attributes

    variant_id, model_id, model_version,
    configuration_version, content_hash
        -> embedding record attributes

Conditional uniqueness candidates
shall receive additional analysis.

Nullable business keys may not
uniquely identify every record
within a relation.

### 10.19 ENT-001 - Users Normalization Review

The users entity shall store
local application identity
information.

Authentication credentials shall
remain outside the application
database.

The internal user identity
shall be independent of
editable email information.

The external identity pair
shall provide an alternate
business key.

Identity provider account data
shall not be copied without
a defined application need.

Any locally synchronized identity
attributes shall follow a
documented consistency policy.

The proposed design supports
the Third Normal Form target.

### 10.20 ENT-002 - Categories Normalization Review

Category information shall remain
within the categories entity.

Parent-child relationships shall
use self-referencing foreign keys.

Parent category names shall
not be independently duplicated
in every child record.

Hierarchical paths may be
derived through recursive
queries or a future controlled
materialized representation.

The category attribute_schema
column represents an intentional
structured configuration value.

Its consistency rules shall
be documented in Section 11.

### 10.21 ENT-003 - Brands Normalization Review

Brand display information shall
remain centralized in brands.

Products shall store brand_id
rather than duplicating brand
names and website information.

The normalized_name attribute
is an intentional derived
matching representation.

Its relationship to the original
name shall remain controlled.

The field shall not be independently
edited without applying the
approved normalization policy.

Derived normalization attributes
shall receive explicit review
when assessing formal normal forms.

### 10.22 ENT-004 - Products Normalization Review

The products entity shall store
canonical product-level information.

Brand details shall remain in brands.

Category details shall remain in categories.

Source details shall remain in data_sources.

Configuration-specific attributes
shall remain in product_variants.

Merchant prices shall remain
in offers.

The products entity shall not
store independently editable
copies of its lowest offer
price or merchant information.

### 10.23 ENT-005 - Product Variants Normalization Review

The product_variants entity
shall store distinguishable
product configurations.

Shared canonical product
information shall remain
in the parent products entity.

Merchant-specific offer
information shall remain
outside the variant entity.

Flexible JSONB attributes
represent an intentional
modeling trade-off.

The configuration_key attribute
is a controlled derived
identity representation.

The normalization implications
of both attributes shall
remain documented.

### 10.24 ENT-006 - Product Identifiers Normalization Review

Product identifiers shall remain
in a separate relation.

Each identifier record shall
reference one product variant.

The design shall avoid storing
multiple identifiers as
comma-separated strings.

Identifier values shall not
require repeated nullable
GTIN or MPN columns in
the product table.

The normalized_value attribute
represents a controlled derived
matching value.

Identifier type and namespace
shall establish the appropriate
business uniqueness scope.

### 10.25 ENT-007 - Merchants Normalization Review

Merchant details shall remain
within the merchants entity.

Offer records shall reference
merchants through merchant_id.

Merchant name, website, and
country information shall not
be copied into every offer
record without justification.

Merchant records shall remain
independent of consumer accounts.

Future vendor authorization
shall use a dedicated
association entity.

### 10.26 ENT-008 - Offers Normalization Review

The offers entity shall store
commercial listing information.

The entity shall reference:

- One product variant.
- One merchant.
- One data source.

Merchant details shall not
be duplicated within the
offer record.

Canonical product details
shall remain accessible through
the variant relationship.

The offer price shall remain
an authoritative application
record of the observed
commercial information.

Shipping cost, availability,
verification, and observation
timestamps shall represent
listing-specific facts.

The is_demo attribute may
introduce controlled redundancy
with source classification.

Its semantics shall be explicit.

If source classification fully
determines demonstration status
under the final source policy,
the design shall either derive
is_demo or maintain it through
a documented consistency rule.

### 10.27 ENT-009 - Data Sources Normalization Review

Data origin and source governance
information shall remain within
data_sources.

Products, identifiers, and offers
shall reference applicable
source records.

Licensing details shall not
be duplicated across every
commercial observation.

A primary source reference
does not represent complete
field-level provenance.

Future multi-source provenance
may require additional
association entities.

### 10.28 ENT-010 - Product Embeddings Normalization Review

Embeddings shall remain separate
from authoritative product
variant records.

An embedding record shall
reference one variant and
its applicable model and
content configuration.

Multiple embedding configurations
or content versions shall
use separate records.

Derived vectors shall not
replace product descriptions
or specifications.

The embedding relation shall
remain subject to derived
data consistency and
regeneration policies.

### 10.29 Normalization Assessment Matrix

| Entity | Relational Design Assessment | Additional Consideration |
|---|---|---|
| users | Supports 3NF target | Identity synchronization and email policy |
| categories | Supports 3NF target | Structured attribute schema |
| brands | Supports 3NF target | Derived normalized_name |
| products | Supports 3NF target | Primary provenance relationship |
| product_variants | Controlled flexible design | JSONB and derived configuration key |
| product_identifiers | Supports normalized relational design | Derived normalized value and namespace |
| merchants | Supports 3NF target | Merchant identity policy |
| offers | Supports normalized relational design | Demonstration classification consistency |
| data_sources | Supports 3NF target | Source identity and licensing semantics |
| product_embeddings | Separate derived relation | Model and content compatibility |

The assessment is conceptual.

Formal normal form verification
shall require complete candidate
key and functional dependency
analysis.

### 10.30 Boyce-Codd Normal Form

Boyce-Codd Normal Form requires
the determinant of every
non-trivial functional dependency
to be a superkey.

BCNF is stricter than Third
Normal Form.

The application may evaluate
BCNF where overlapping candidate
keys or additional functional
dependencies introduce
avoidable redundancy.

The initial project shall not
claim complete BCNF compliance
without formal analysis.

### 10.31 Lossless Decomposition

Normalization shall preserve
the ability to reconstruct
the intended business
information through relational
operations.

A decomposition should be
lossless with respect to the
applicable source relation
and functional dependencies.

For example, separating
brand information from products
shall preserve the relationship
through brand_id.

Foreign keys and appropriate
join semantics shall support
consistent reconstruction.

Optional relationships shall
use suitable outer joins
where required to avoid
discarding valid records.

### 10.32 Dependency Preservation

Normalization should preserve
important business constraints
where practical.

A decomposition shall not
remove the ability to enforce
required business integrity.

Some dependencies may require
validation across multiple
relations.

Such rules shall receive
explicit application or
transactional enforcement.

Normalization shall balance:

- Lossless decomposition.
- Dependency preservation.
- Constraint enforcement.
- Maintainability.
- Query requirements.

### 10.33 JSONB and Normalization Trade-offs

The product catalog contains
heterogeneous product categories.

Different categories require
different attribute sets.

Examples include:

- Laptop RAM capacity.
- Smartphone battery capacity.
- Television refresh rate.
- Robot vacuum suction capacity.

Creating a relational column
for every possible specification
would produce a large and
sparse table structure.

The initial design shall
use validated JSONB attributes
for category-dependent
specifications.

JSONB shall not be used to
hide important relational
entities or foreign key
relationships.

### 10.34 JSONB Attribute Boundaries

The JSONB strategy shall
retain the following information
as explicit relational columns:

- Entity identifiers.
- Foreign keys.
- Publication status.
- Merchant identity.
- Offer price.
- Currency.
- Source identity.
- Observation timestamps.

JSONB may contain:

- Category-specific technical specifications.
- Structured attribute configuration.
- Approved flexible descriptive properties.

Repeated relational associations
shall not be represented as
uncontrolled JSON arrays.

The attribute schema and
validation strategy shall be
defined in Section 11.

### 10.35 Derived Data and Controlled Redundancy

Selected derived information
may be stored to support
matching or retrieval.

| Derived Attribute | Source | Justification |
|---|---|---|
| brands.normalized_name | Brand name and normalization policy | Brand matching |
| product_variants.configuration_key | Configuration-defining attributes | Variant identity |
| product_identifiers.normalized_value | Original identifier and type | Exact matching |
| product_embeddings.embedding | Canonical source content and model | Semantic retrieval |
| product_embeddings.content_hash | Canonical embedding content | Refresh and identity control |
| Future search representation | Product and variant information | Keyword retrieval performance |

Derived data may be regenerated
where practical.

Derived attributes shall not
be independently treated as
authoritative business facts.

Their consistency mechanisms
shall be documented.

### 10.36 Denormalization Strategy

Denormalization may be introduced
when measured performance
requirements justify it.

Potential examples include:

- Materialized search representations.
- Cached lowest eligible offer prices.
- Derived category hierarchy paths.
- Precomputed ranking features.

Denormalization shall require:

- A documented performance need.
- An identified authoritative source.
- A refresh mechanism.
- A consistency policy.
- Failure handling.
- Verification tests.
- Defined ownership.

The initial schema shall not
introduce unnecessary copies
of authoritative business
information.

### 10.37 Normalized Query Example

The following illustrative query
reconstructs product comparison
information from normalized
relations.

```sql
SELECT
    p.id AS product_id,
    p.name AS product_name,
    b.name AS brand_name,
    v.id AS variant_id,
    v.attributes,
    m.name AS merchant_name,
    o.price,
    o.currency,
    o.shipping_cost,
    o.is_demo,
    o.observed_at
FROM offers AS o
JOIN product_variants AS v
    ON v.id = o.variant_id
JOIN products AS p
    ON p.id = v.product_id
JOIN merchants AS m
    ON m.id = o.merchant_id
JOIN categories AS c
    ON c.id = p.category_id
JOIN data_sources AS ds
    ON ds.id = o.data_source_id
LEFT JOIN brands AS b
    ON b.id = p.brand_id
WHERE v.id = :variant_id
  AND p.status = 'published'
  AND c.is_active = TRUE
  AND v.is_active = TRUE
  AND m.is_active = TRUE
  AND o.is_active = TRUE
  AND ds.is_active = TRUE
  AND ds.approval_status = 'approved'
  AND o.currency = 'CHF'
ORDER BY o.price ASC, o.id ASC;
```

The query demonstrates relational
reconstruction and basic
eligibility filtering.

The parameter shall be bound
through an appropriate database
driver or SQLAlchemy.

The query does not implement
the complete production freshness,
verification, licensing, demo
separation, or provenance policy.

The final comparison service
shall apply all relevant
business requirements.

### 10.38 Normalization and Performance

Normalization may increase the
number of relational joins
required by application queries.

This does not automatically
indicate poor database
performance.

The application shall evaluate:

- Representative query patterns.
- Appropriate database indexes.
- Query execution plans.
- Join cardinalities.
- Database statistics.
- Pagination strategies.
- Actual latency measurements.

The project shall optimize
measured performance problems
rather than prematurely
denormalizing the schema.

### 10.39 Normalization Testing Strategy

| ID | Test Scenario | Expected Result |
|---|---|---|
| NORM-T001 | Create merchant without offers. | Merchant created independently. |
| NORM-T002 | Create category without products. | Category created independently. |
| NORM-T003 | Create brand without products. | Brand created independently. |
| NORM-T004 | Create draft product without variants. | Accepted under lifecycle policy. |
| NORM-T005 | Update brand display name. | Related queries return updated brand information. |
| NORM-T006 | Update merchant name. | Related offer queries return updated merchant information. |
| NORM-T007 | Create multiple offers for one variant. | Product specifications remain centralized. |
| NORM-T008 | Deactivate the last merchant offer. | Merchant record remains available. |
| NORM-T009 | Archive product. | Dependent records remain protected. |
| NORM-T010 | Modify configuration-defining attributes. | Configuration identity policy is enforced. |
| NORM-T011 | Change identifier representation. | Normalized value remains consistent. |
| NORM-T012 | Change embedding source content. | Refresh or stale classification policy is applied. |
| NORM-T013 | Retrieve product with unknown brand. | Product remains retrievable under applicable rules. |
| NORM-T014 | Change a commercial offer price. | Canonical product attributes remain unchanged. |
| NORM-T015 | Retrieve normalized product comparison data. | Correct related records are reconstructed. |

These tests verify observable
properties of the proposed
relational design.

They do not replace formal
functional dependency analysis.

### 10.40 Requirements Traceability

| Normalization Area | Related Requirements |
|---|---|
| Local user identity | FR-001, FR-002, BR-001 |
| Catalog classification | FR-006, BR-008, BR-009 |
| Product configuration separation | FR-013, BR-010 |
| Product identifiers | BR-012, BR-013 |
| Merchant offer separation | FR-012, FR-015, BR-014 |
| Commercial data consistency | BR-015 through BR-023 |
| Source and licensing information | BR-018, BR-052, BR-053 |
| Embedding separation | FR-010, DEP-009 |
| Authoritative AI evidence | FR-018, FR-020 |

Requirement references shall
be verified during the final
database design review.

### 10.41 Normalization Design Decisions

| Decision Area | Proposed Selection |
|---|---|
| Core relational design | Third Normal Form target |
| Product and variant information | Separate entities |
| Brand information | Centralized brands entity |
| Category information | Centralized hierarchical categories entity |
| Merchant information | Separate merchants entity |
| Commercial prices | Separate offers entity |
| Product identifiers | Separate identifier records |
| Data provenance | Centralized source metadata |
| Flexible specifications | Controlled JSONB |
| Semantic representations | Separate derived embedding entity |
| Derived matching values | Documented consistency policy |
| Denormalization | Introduced only when justified by measurements |
| BCNF | Evaluated where additional dependencies require it |

### 10.42 Normalization Review Checklist

- [ ] Business entities have clear responsibilities.
- [ ] Principal functional dependencies are documented.
- [ ] Candidate keys have been considered.
- [ ] Repeating commercial offer groups are eliminated.
- [ ] Product and variant facts are separated.
- [ ] Brand information is centralized.
- [ ] Merchant information is centralized.
- [ ] Commercial listing facts remain in offers.
- [ ] Source metadata remains independently maintained.
- [ ] Product identifiers use individual records.
- [ ] Derived values have documented ownership.
- [ ] JSONB modeling exceptions are documented.
- [ ] Potential redundant attributes have been reviewed.
- [ ] Optional relationships preserve valid records.
- [ ] Denormalization requires measured justification.
- [ ] Formal normal form claims are appropriately qualified.

### 10.43 Normalization Summary

The SmartShop AI database design
shall prioritize normalized
relational business records.

Core business entities shall
retain clear ownership and
avoid unnecessary duplication.

JSONB attributes and derived
search representations shall
provide controlled flexibility
without replacing authoritative
relational information.

The design shall target Third
Normal Form while documenting
intentional trade-offs and
remaining functional dependency
analysis.

Normalization decisions shall
be reviewed during schema
implementation, integration
testing, and performance
evaluation.

---

## 11. Product Attributes and JSONB Strategy

### 11.1 Overview

SmartShop AI shall support heterogeneous
product categories with different
technical specifications.

The database design shall provide
flexible attribute storage without
introducing uncontrolled data structures
or unnecessary relational columns.

PostgreSQL JSONB shall support
category-specific attribute definitions
and product variant specifications.

The strategy shall preserve:

- Relational integrity.
- Structured attribute validation.
- Consistent measurement units.
- Product configuration identity.
- Attribute-based filtering.
- Product specification comparison.
- User-defined ranking.
- Grounded AI recommendations.

### 11.2 Attribute Design Objectives

| ID | Objective |
|---|---|
| ATTR-OBJ-001 | Support heterogeneous product categories. |
| ATTR-OBJ-002 | Avoid unnecessary sparse relational columns. |
| ATTR-OBJ-003 | Preserve consistent attribute names and types. |
| ATTR-OBJ-004 | Normalize supported measurement units. |
| ATTR-OBJ-005 | Support category-specific validation. |
| ATTR-OBJ-006 | Support structured product filtering. |
| ATTR-OBJ-007 | Support compatible specification comparison. |
| ATTR-OBJ-008 | Support deterministic variant identification. |
| ATTR-OBJ-009 | Preserve unknown information semantics. |
| ATTR-OBJ-010 | Support controlled attribute schema evolution. |
| ATTR-OBJ-011 | Provide reliable evidence for AI tools. |
| ATTR-OBJ-012 | Support measured query optimization. |

### 11.3 Attribute Storage Alternatives

| Approach | Advantages | Trade-offs |
|---|---|---|
| Fixed relational columns | Strong typing and straightforward queries. | Large sparse schemas for heterogeneous categories. |
| Category-specific tables | Strong category-specific relational modeling. | Increased schema and migration complexity. |
| Entity-Attribute-Value | Highly flexible attribute definitions. | Complex joins, typing, and validation. |
| JSONB | Flexible structured storage with PostgreSQL query support. | Requires explicit attribute validation and indexing strategy. |
| Hybrid relational and JSONB | Preserves core relational facts while supporting flexible specifications. | Requires documented storage boundaries. |

Selected initial approach:

    Hybrid relational and JSONB modeling.

The selection shall remain subject
to Architecture Decision Record review.

### 11.4 Relational and JSONB Storage Boundaries

Core business information shall
remain in explicit relational columns.

Examples include:

- Entity identifiers.
- Foreign keys.
- Product publication status.
- Merchant identity.
- Commercial prices.
- Currency.
- Availability status.
- Source references.
- Observation timestamps.

JSONB shall support:

- Category attribute definitions.
- Category-specific technical specifications.
- Approved flexible descriptive values.

JSONB shall not replace mandatory
relational associations.

### 11.5 JSONB Column Inventory

| Entity | Column | Nullable | Responsibility |
|---|---|---|---|
| categories | attribute_schema | Yes | Category-specific attribute definitions. |
| product_variants | attributes | No | Validated product configuration specifications. |

The existing physical schema
defined in Section 6 shall remain
unchanged.

The strategy does not introduce
additional MVP business tables.

### 11.6 Attribute Architecture

```mermaid
flowchart TD
    Category["Category Attribute Schema"]
    Validator["Catalog Attribute Validator"]
    Variant["Validated Variant Attributes"]
    Search["Structured Search"]
    Compare["Specification Comparison"]
    Ranking["User-defined Ranking"]
    AI["Authorized AI Tools"]

    Category --> Validator
    Validator --> Variant

    Variant --> Search
    Variant --> Compare
    Variant --> Ranking
    Variant --> AI
```

The Catalog Module shall own
attribute definitions and validation.

Other application modules shall
consume validated attribute information
through documented application
interfaces or approved read models.

### 11.7 Category Attribute Schema

The categories.attribute_schema
column shall define the supported
attributes of a product category.

The initial representation shall use
a versioned application-specific
JSON object.

The schema shall describe:

- Attribute identifiers.
- Display labels.
- Supported data types.
- Measurement units.
- Required attributes.
- Allowed values.
- Numeric boundaries.
- Filtering capabilities.
- Comparison capabilities.
- Configuration identity participation.

The representation is an application
metadata contract.

It shall not be described as a
complete implementation of the
formal JSON Schema specification.

### 11.8 Attribute Schema Metadata

| Property | Type | Description |
|---|---|---|
| schema_version | Integer | Version of the category attribute definition. |
| fields | Object | Collection of supported attribute definitions. |
| type | String | Supported attribute value type. |
| label | String | Human-readable attribute label. |
| unit | String or null | Canonical measurement unit. |
| required | Boolean | Required for publication eligibility. |
| filterable | Boolean | Supported as a structured filter. |
| comparable | Boolean | Supported in specification comparisons. |
| identity | Boolean | Participates in variant configuration identity. |
| minimum | Number, optional | Minimum permitted numeric value. |
| maximum | Number, optional | Maximum permitted numeric value. |
| allowed_values | Array, optional | Approved enumerated values. |

Attribute metadata shall itself
receive structural and semantic
validation.

Unsupported metadata properties
shall not silently change
application behavior.

### 11.9 Representative Laptop Attribute Schema

The following example represents
an illustrative laptop category
configuration.

```json
{
  "schema_version": 1,
  "fields": {
    "ram_gb": {
      "type": "integer",
      "label": "RAM",
      "unit": "GB",
      "required": true,
      "filterable": true,
      "comparable": true,
      "identity": true,
      "minimum": 1
    },
    "storage_gb": {
      "type": "integer",
      "label": "Storage Capacity",
      "unit": "GB",
      "required": true,
      "filterable": true,
      "comparable": true,
      "identity": true,
      "minimum": 1
    },
    "processor": {
      "type": "string",
      "label": "Processor",
      "unit": null,
      "required": true,
      "filterable": true,
      "comparable": true,
      "identity": true
    },
    "screen_size_inches": {
      "type": "decimal",
      "label": "Screen Size",
      "unit": "inch",
      "required": false,
      "filterable": true,
      "comparable": true,
      "identity": false,
      "minimum": 1
    }
  }
}
```

The example defines candidate
attribute metadata.

The production attribute inventory
shall be reviewed against representative
product configurations.

### 11.10 Smartphone Attribute Schema Example

```json
{
  "schema_version": 1,
  "fields": {
    "storage_gb": {
      "type": "integer",
      "label": "Storage Capacity",
      "unit": "GB",
      "required": true,
      "filterable": true,
      "comparable": true,
      "identity": true,
      "minimum": 1
    },
    "battery_mah": {
      "type": "integer",
      "label": "Battery Capacity",
      "unit": "mAh",
      "required": false,
      "filterable": true,
      "comparable": true,
      "identity": false,
      "minimum": 1
    },
    "supports_5g": {
      "type": "boolean",
      "label": "5G Support",
      "unit": null,
      "required": false,
      "filterable": true,
      "comparable": true,
      "identity": false
    }
  }
}
```

Attribute identity participation
shall reflect actual configuration
differences within the canonical
product model.

The examples shall not be treated
as complete product specifications.

### 11.11 Supported Attribute Types

| Type | Stored Representation | Example |
|---|---|---|
| string | JSON string | Demo Processor |
| integer | JSON number with integral value | 24 |
| decimal | JSON number | 14.2 |
| boolean | JSON boolean | true |
| enum | JSON string from an allowed set | OLED |

The initial MVP shall prioritize
scalar attribute values.

Complex nested structures and
multi-valued attributes shall
require explicit schema extensions.

Arbitrary executable expressions
shall not be permitted within
attribute metadata.

### 11.12 Attribute Naming Conventions

Attribute names shall use:

- English terminology.
- Lowercase snake_case.
- Stable semantic identifiers.
- Explicit units where appropriate.
- Consistent meaning across categories.

Examples:

    ram_gb
    storage_gb
    battery_mah
    screen_size_inches
    refresh_rate_hz
    suction_pa
    supports_5g
    mop_supported

Attribute display labels shall
remain independent of stored
attribute identifiers.

Renaming a stored attribute key
shall require a controlled
compatibility and migration policy.

The same attribute key shall not
represent incompatible measurement
units or different business meanings
across categories.

### 11.13 Product Variant Attribute Examples

Laptop:

```json
{
  "ram_gb": 24,
  "storage_gb": 1024,
  "processor": "Demo M5",
  "screen_size_inches": 14
}
```

Smartphone:

```json
{
  "storage_gb": 256,
  "battery_mah": 5000,
  "supports_5g": true
}
```

Television:

```json
{
  "resolution": "4K",
  "screen_size_inches": 55,
  "refresh_rate_hz": 120,
  "panel_type": "OLED"
}
```

Robot vacuum:

```json
{
  "suction_pa": 10000,
  "mop_supported": true,
  "self_emptying": true,
  "self_cleaning": true
}
```

All example specifications are
illustrative.

Each example shall require a
compatible approved category schema
before persistence as validated
application data.

### 11.14 Required and Optional Attributes

Required attributes shall be
defined by the applicable
category schema.

Draft variants may temporarily
contain incomplete specifications.

Published products shall contain
at least one eligible variant.

A variant shall not qualify as
eligible for public retrieval when
its publication-required attributes
are missing or invalid.

Provided attributes shall be
validated even when a draft
record is incomplete.

Optional attributes may remain
absent when reliable information
is unavailable.

### 11.15 Unknown Attribute Semantics

The initial strategy shall represent
unknown optional specifications
through omitted JSON object keys.

Example:

```json
{
  "ram_gb": 24,
  "processor": "Demo Processor"
}
```

In this example, an absent storage
attribute represents missing
information.

The following values shall not
be treated as equivalent:

- Missing key.
- JSON null.
- Zero.
- False.
- Empty string.

The canonical stored representation
shall omit unknown attribute keys.

Explicit null values received from
external systems may be converted
to omitted keys through controlled
normalization.

Zero and false shall remain valid
known values where permitted by
the attribute definition.

### 11.16 Measurement Unit Strategy

Attributes shall use canonical
measurement units.

| Attribute | Canonical Unit |
|---|---|
| ram_gb | GB |
| storage_gb | GB |
| battery_mah | mAh |
| screen_size_inches | inch |
| refresh_rate_hz | Hz |
| suction_pa | Pa |
| weight_kg | kg |
| power_w | W |
| battery_life_hours | hour |

Source units shall be interpreted
according to their documented
meaning before conversion.

Decimal and binary storage units
shall not be treated as equivalent.

For example:

    1 TB = 1000 GB
    1 TiB = 1024 GiB

The application shall not assume
a source's intended unit convention
from a display label alone.

Ambiguous source specifications
shall require clarification or
remain unknown.

### 11.17 Attribute Value Normalization

Attribute normalization shall
convert supported source values
into the approved canonical
representation.

Example transformations:

| Source Value | Canonical Result | Condition |
|---|---|---|
| 24 GB | 24 | Source unit is confirmed as GB. |
| 1 TB | 1000 | Decimal storage convention is confirmed. |
| 10000 Pa | 10000 | Pressure unit is confirmed as Pa. |
| 10 kPa | 10000 | Supported unit conversion. |
| Yes | true | Approved boolean source mapping. |
| Unknown | Missing key | Source explicitly indicates missing information. |

The application shall reject
ambiguous or unsupported
conversions.

Original source information shall
remain traceable where required
by the provenance policy.

### 11.18 Attribute Validation Pipeline

```mermaid
flowchart TD
    Input["Incoming product attributes"]
    Category["Resolve applicable category"]
    Schema["Load approved attribute schema"]
    Keys["Validate attribute keys"]
    Normalize["Normalize approved values and units"]
    Types["Validate canonical data types"]
    Bounds["Validate ranges and allowed values"]
    Required["Evaluate required fields for lifecycle"]
    Identity["Evaluate configuration identity"]
    Save["Persist validated attributes"]
    Reject["Reject invalid data"]

    Input --> Category
    Category --> Schema
    Schema --> Keys

    Keys -->|Valid| Normalize
    Keys -->|Invalid| Reject

    Normalize --> Types
    Types -->|Valid| Bounds
    Types -->|Invalid| Reject

    Bounds -->|Valid| Required
    Bounds -->|Invalid| Reject

    Required -->|Valid for operation| Identity
    Required -->|Invalid| Reject

    Identity --> Save
```

External source adapters shall
perform controlled input mapping.

The Catalog Module shall remain
responsible for canonical attribute
validation.

### 11.19 Validation Responsibility Matrix

| Validation Layer | Responsibility |
|---|---|
| PostgreSQL | JSON object structure and required column constraints. |
| Pydantic | Request structure and supported metadata types. |
| Catalog service | Category-specific attribute validation. |
| Source adapter | External value and unit normalization. |
| Search service | Supported filter operators and typed filter values. |
| Comparison service | Compatible units and specification semantics. |
| AI tool layer | Approved attribute names and grounded values. |

Frontend validation may provide
immediate user feedback.

The backend shall remain
authoritative for business
validation.

### 11.20 Attribute Schema Validation

The category attribute schema
shall be validated before activation
or modification.

Validation shall include:

- Supported schema version.
- Unique attribute keys after parsing.
- Approved attribute types.
- Valid boolean metadata flags.
- Compatible unit definitions.
- Valid numeric boundaries.
- Compatible enumerated values.
- Consistent identity participation.
- Reasonable input size limits.

For numeric attributes:

    minimum <= maximum

An enum attribute shall define
a non-empty approved value set.

An identity attribute shall require
a deterministic canonical
representation.

Duplicate JSON keys shall be
rejected at ingestion where
the source format permits
reliable detection.

### 11.21 Representative Pydantic Metadata Model

The following example illustrates
the proposed metadata contract.

```python
from decimal import Decimal
from typing import Literal

from pydantic import BaseModel, ConfigDict


AttributeType = Literal[
    "string",
    "integer",
    "decimal",
    "boolean",
    "enum",
]


class AttributeDefinition(BaseModel):
    model_config = ConfigDict(extra="forbid")

    type: AttributeType
    label: str
    unit: str | None = None

    required: bool
    filterable: bool
    comparable: bool
    identity: bool

    minimum: Decimal | None = None
    maximum: Decimal | None = None
    allowed_values: list[str] | None = None


class CategoryAttributeSchema(BaseModel):
    model_config = ConfigDict(extra="forbid")

    schema_version: int
    fields: dict[str, AttributeDefinition]
```

The example validates the basic
metadata structure.

Additional validators shall enforce
strict typing, metadata compatibility,
valid ranges, non-empty labels,
supported versions, and application
resource limits.

The example is not a complete
production implementation.

### 11.22 Runtime Attribute Validation

Product attribute validation shall
use the category-specific metadata
rather than only static request
schemas.

Representative validation logic:

```python
def validate_attribute_value(definition, value):
    if definition.type == "integer":
        if type(value) is not int:
            raise ValueError("Expected integer")

    elif definition.type == "boolean":
        if type(value) is not bool:
            raise ValueError("Expected boolean")

    elif definition.type == "string":
        if not isinstance(value, str):
            raise ValueError("Expected string")

    elif definition.type == "enum":
        if value not in (definition.allowed_values or []):
            raise ValueError("Unsupported value")
```

The example is intentionally
incomplete.

Production validation shall also
handle decimal values, finite
numeric values, range constraints,
string limits, canonicalization,
and missing-value semantics.

Boolean values shall not be
accepted as integer specifications
merely because Python bool is
a subclass of int.

### 11.23 Unknown Attribute Policy

The initial canonical attribute
validator shall reject unsupported
attribute keys.

An external adapter may explicitly
map an external field to an
approved canonical attribute.

Unmapped information shall not
be silently interpreted as an
authoritative product specification.

Unknown attributes shall not
automatically become:

- Public filter options.
- Ranking criteria.
- Configuration identity fields.
- AI recommendation evidence.

Category schema extensions shall
follow controlled administration.

### 11.24 Category Attribute Inheritance

The initial MVP shall not require
automatic attribute inheritance
across category hierarchies.

Each product category shall use
its own applicable approved
attribute definition.

Parent categories may exist
without attribute schemas.

A category with no attribute schema
may support browsing or navigation.

Creation of publicly eligible
product variants shall require
a valid applicable schema.

Future inheritance may be introduced
through a documented resolution
and conflict-handling strategy.

### 11.25 Attribute Schema Versioning

The category attribute schema
shall contain a schema_version
value.

Schema versions shall increase
when relevant attribute
definitions change.

Potential changes include:

- Adding an optional attribute.
- Adding a required attribute.
- Changing an attribute type.
- Changing an allowed value set.
- Changing a canonical unit.
- Changing identity participation.

The initial model shall validate
variants against the currently
applicable category schema.

It does not store an independent
schema version on each variant.

Historical per-variant schema
tracking may require a future
schema extension.

### 11.26 Schema Evolution Compatibility

| Change | Initial Classification |
|---|---|
| Add optional attribute | Generally backward compatible. |
| Change display label | Generally backward compatible. |
| Add required attribute | Potentially breaking. |
| Rename stored attribute key | Breaking. |
| Change attribute data type | Breaking. |
| Change measurement unit | Breaking. |
| Remove an allowed value | Potentially breaking. |
| Change identity participation | Potentially breaking. |

Breaking changes shall require:

- Impact assessment.
- Existing data review.
- Controlled attribute migration.
- Configuration identity review.
- Search index review.
- Embedding regeneration assessment.
- Integration tests.

Existing publicly eligible variants
shall not silently become invalid
through uncontrolled schema changes.

### 11.27 Attribute Schema Update Workflow

```mermaid
flowchart TD
    Request["Proposed schema change"]
    Validate["Validate new schema"]
    Impact["Evaluate affected variants"]
    Compatible{"Compatible change?"}
    Direct["Apply controlled update"]
    Migration["Prepare data migration and revalidation"]
    Review["Review affected publication and identity rules"]
    Apply["Apply coordinated changes"]
    Refresh["Refresh affected search representations"]

    Request --> Validate
    Validate --> Impact
    Impact --> Compatible

    Compatible -->|Yes| Direct
    Compatible -->|No| Migration

    Migration --> Review
    Review --> Apply

    Direct --> Refresh
    Apply --> Refresh
```

The workflow represents a
design-level process.

It does not require a dedicated
workflow orchestration service
during the MVP.

### 11.28 Configuration Identity Strategy

The configuration_key column shall
represent the canonical identity
of a product variant within its
parent product.

Configuration-defining attributes
shall be explicitly identified
through approved metadata.

Examples may include:

- RAM configuration.
- Storage configuration.
- Processor configuration.
- Color.
- Manufacturer configuration reference.

The applicable identity fields
shall depend on the category
and canonical product semantics.

Not every descriptive attribute
shall participate in configuration
identity.

### 11.29 Configuration Identity Requirements

The configuration identity strategy
shall be:

- Deterministic.
- Independent of JSON key order.
- Independent of display labels.
- Based on canonical values.
- Explicitly versioned.
- Reproducible.
- Protected by conditional uniqueness.
- Subject to collision and conflict handling.

Incomplete identity information
shall produce no validated
configuration key.

A hash shall not independently
prove that two variants represent
the same real-world configuration.

Conflicts shall receive controlled
catalog review.

### 11.30 Configuration Key Generation

The proposed initial strategy uses
a deterministic canonical payload
and SHA-256 fingerprint.

Representative identity payload:

```json
{
  "identity_policy_version": 1,
  "attributes": {
    "processor": "Demo M5",
    "ram_gb": 24,
    "storage_gb": 1024
  }
}
```

The payload shall use stable
attribute ordering and canonical
value representations.

The identity policy version shall
change only when the applicable
identity semantics change.

A display label change shall not
automatically change configuration
identity.

### 11.31 Representative Configuration Key Implementation

```python
import hashlib
import json


def create_configuration_key(
    identity_attributes: dict,
    identity_policy_version: int,
) -> str:
    payload = {
        "identity_policy_version":
            identity_policy_version,
        "attributes":
            identity_attributes,
    }

    canonical = json.dumps(
        payload,
        sort_keys=True,
        separators=(",", ":"),
        ensure_ascii=False,
        allow_nan=False,
    )

    digest = hashlib.sha256(
        canonical.encode("utf-8")
    ).hexdigest()

    return f"v{identity_policy_version}:{digest}"
```

The input shall already contain
validated canonical identity values.

Production canonicalization shall
define consistent representations
for decimal values, Unicode text,
and equivalent source values.

The example does not independently
validate configuration completeness.

The resulting key shall fit within
the VARCHAR(128) column boundary.

### 11.32 Configuration Key Uniqueness

The proposed conditional unique
index defined in Section 9 shall
protect known configuration
identities.

```sql
CREATE UNIQUE INDEX
    ux_product_variants_configuration
ON product_variants (
    product_id,
    configuration_key
)
WHERE configuration_key IS NOT NULL;
```

Different products may contain
similar configuration fingerprints.

The uniqueness rule shall apply
within each canonical product.

The application shall compare
canonical identity information
when resolving a detected
configuration conflict.

Identity policy changes shall
require coordinated re-keying
and duplicate detection.

Mixed policy versions shall not
silently permit duplicate current
configurations.

### 11.33 Variant Configuration Modification

A modification to a non-identity
attribute may update an existing
variant when appropriate.

A modification to an identity
attribute may represent a different
product configuration.

Examples:

| Change | Proposed Handling |
|---|---|
| Correct a descriptive label | Update existing variant. |
| Correct an erroneous specification | Controlled correction. |
| RAM changes from 16 GB to 24 GB | Evaluate as a distinct configuration. |
| Storage changes from 512 GB to 1 TB | Evaluate as a distinct configuration. |
| Add missing non-identity information | Update existing variant. |

Existing offers shall not be
silently transferred to a
materially different product
configuration.

Corrections shall preserve
commercial and identifier integrity.

### 11.34 PostgreSQL JSONB Query Operators

| Operator | Responsibility |
|---|---|
| -> | Extract a JSON value. |
| ->> | Extract a value as text. |
| @> | Test JSON containment. |
| ? | Test top-level key existence. |
| ?& | Test existence of all specified keys. |
| ?| | Test existence of any specified key. |
| @? | Evaluate a JSONPath existence condition. |
| @@ | Evaluate a JSONPath predicate. |

The Search Module shall use
approved operators according to
the relevant attribute types.

User-provided query expressions
shall not be executed directly.

### 11.35 Exact Attribute Filtering

The following query retrieves
variants containing an exact
RAM specification.

```sql
SELECT id, product_id, attributes
FROM product_variants
WHERE attributes @> '{"ram_gb": 24}'::jsonb;
```

The query illustrates JSONB
containment.

The production query shall
also apply product publication,
category, variant eligibility,
and applicable provenance rules.

### 11.36 Numeric Range Filtering

Numeric range filtering shall
preserve numeric comparison
semantics.

Representative expression:

```sql
SELECT id, product_id, attributes
FROM product_variants
WHERE
    CASE
        WHEN jsonb_typeof(
            attributes -> 'ram_gb'
        ) = 'number'
        THEN (attributes ->> 'ram_gb')::numeric
        ELSE NULL
    END >= 16;
```

The guarded expression prevents
invalid textual values from
being cast as numeric data.

Unknown or incompatible attribute
values shall not satisfy the
minimum RAM requirement.

Numeric values shall not be
compared lexicographically.

### 11.37 Boolean Attribute Filtering

```sql
SELECT id, product_id
FROM product_variants
WHERE attributes @> '{"mop_supported": true}'::jsonb;
```

An absent attribute shall not
be interpreted as false.

A false value shall represent
an explicitly known negative
capability.

The filter shall require
category compatibility.

### 11.38 Attribute Existence Queries

```sql
SELECT id, product_id
FROM product_variants
WHERE attributes ? 'battery_mah';
```

The query illustrates top-level
attribute existence.

Attribute existence alone shall
not establish publication validity.

The stored value shall also
satisfy its applicable metadata
definition.

### 11.39 Supported Filter Operators

| Attribute Type | Proposed Operators |
|---|---|
| string | eq, in |
| integer | eq, in, gt, gte, lt, lte, between |
| decimal | eq, gt, gte, lt, lte, between |
| boolean | eq |
| enum | eq, in |

Only attributes marked filterable
shall be exposed as public
structured filters.

Unsupported operators shall
produce controlled validation
errors.

Range filters shall require
compatible numeric values.

### 11.40 Representative Filter Contract

The following example represents
a proposed structured filter
request.

```json
{
  "category": "laptops",
  "attribute_filters": [
    {
      "attribute": "ram_gb",
      "operator": "gte",
      "value": 16
    },
    {
      "attribute": "storage_gb",
      "operator": "gte",
      "value": 512
    }
  ]
}
```

The final API contract shall
remain aligned with the SDD
search architecture.

Attribute keys and operators
shall be resolved through
approved definitions.

Filter values shall be passed
through parameterized queries.

### 11.41 Dynamic Filter Security

The Search Module shall not
construct unrestricted SQL
expressions from user input.

The implementation shall use:

- Approved attribute names.
- Approved operator mappings.
- Typed filter validation.
- Bound SQL parameters.
- Controlled query complexity.
- Bounded filter counts.
- Bounded result sizes.

Attribute metadata and AI tool
arguments shall not be treated
as executable SQL.

### 11.42 Product Specification Comparison

Comparison shall use compatible
attribute definitions.

The service shall verify:

- Matching attribute semantics.
- Compatible data types.
- Compatible measurement units.
- Comparable metadata flags.
- Explicit missing information.

Unknown specifications shall
remain distinguishable from
known low or zero values.

Incompatible attributes shall
not receive misleading direct
numeric comparisons.

### 11.43 User-Defined Ranking

The attribute architecture shall
support the user-defined ranking
capability required by FR-014.

Mandatory attribute requirements
shall be applied before optional
ranking preferences.

Ranking criteria shall use
approved attribute definitions
and compatible value domains.

Missing-value behavior, weighting,
normalization, and tie-breaking
shall follow the ranking contract.

Attribute comparison metadata
shall not automatically establish
a complete ranking algorithm.

### 11.44 AI Tool Integration

Authorized AI tools may consume
validated product specifications
and supported filter definitions.

Example user request:

    Find laptops with at least 24 GB RAM
    and an offer below CHF 2000.

The AI tool layer shall translate
the request into approved
structured parameters.

The backend shall perform
authoritative validation and
database retrieval.

The language model shall not:

- Generate unrestricted SQL.
- Invent unavailable specifications.
- Override category validation.
- Treat unknown attributes as facts.
- Bypass mandatory user constraints.

### 11.45 JSONB and Embedding Consistency

Validated product specifications
may contribute to semantic
embedding source content.

Embedding source representation
shall use deterministic attribute
ordering and canonical values.

A relevant specification change
shall trigger the approved
embedding refresh policy.

Embedding similarity shall not
replace structured numeric,
boolean, or categorical
validation.

### 11.46 JSONB Resource Limits

The implementation shall define
resource limits for:

- Attribute object size.
- Attribute count per category.
- Attribute value length.
- Schema metadata size.
- JSON nesting depth.
- Filter count per request.
- Supported enumeration size.

The exact limits shall be selected
using representative catalog data
and application resource
measurements.

Large unrestricted JSON documents
shall not be accepted.

### 11.47 SQLAlchemy JSONB Mapping

Representative column mapping:

```python
from typing import Any

from sqlalchemy import text
from sqlalchemy.dialects.postgresql import JSONB
from sqlalchemy.orm import Mapped, mapped_column


attributes: Mapped[dict[str, Any]] = mapped_column(
    JSONB,
    nullable=False,
    default=dict,
    server_default=text("'{}'::jsonb"),
)
```

The callable dict default shall
avoid sharing a mutable object
between model instances.

The persistence implementation
shall explicitly handle JSONB
change tracking.

The initial approach may replace
the complete validated dictionary
during updates.

ORM mutable extensions may be
introduced where justified.

Nested in-place modifications
shall not be assumed to receive
automatic change tracking.

### 11.48 Attribute Test Inventory

| ID | Test Scenario | Expected Result |
|---|---|---|
| ATTR-T001 | Store valid laptop attributes. | Accepted. |
| ATTR-T002 | Store unsupported attribute key. | Rejected. |
| ATTR-T003 | Store string value in integer attribute. | Rejected. |
| ATTR-T004 | Store boolean as integer attribute. | Rejected. |
| ATTR-T005 | Store value below minimum. | Rejected. |
| ATTR-T006 | Store value above maximum. | Rejected. |
| ATTR-T007 | Store unsupported enum value. | Rejected. |
| ATTR-T008 | Create incomplete draft variant. | Accepted when provided values are valid. |
| ATTR-T009 | Publish variant missing required attributes. | Variant is not eligible. |
| ATTR-T010 | Omit unknown optional attribute. | Missing information preserved. |
| ATTR-T011 | Store known false boolean. | False remains distinguishable from unknown. |
| ATTR-T012 | Convert confirmed kPa to Pa. | Canonical value produced. |
| ATTR-T013 | Convert ambiguous storage unit. | Rejected or requires clarification. |
| ATTR-T014 | Generate configuration keys with different JSON key ordering. | Equivalent canonical inputs produce the same key. |
| ATTR-T015 | Change material configuration identity. | Identity policy is enforced. |
| ATTR-T016 | Insert duplicate known configuration. | Rejected. |
| ATTR-T017 | Apply incompatible category schema change. | Coordinated migration is required. |
| ATTR-T018 | Filter numeric RAM range. | Correct known numeric values returned. |
| ATTR-T019 | Filter unknown attribute value. | Mandatory condition is not satisfied. |
| ATTR-T020 | Compare incompatible measurement units. | Misleading comparison is prevented. |
| ATTR-T021 | Submit unsupported filter operator. | Rejected. |
| ATTR-T022 | Submit malicious filter expression. | Rejected without unrestricted SQL execution. |
| ATTR-T023 | Exceed JSONB resource limits. | Rejected. |
| ATTR-T024 | Modify embedding-relevant attributes. | Refresh policy applied. |
| ATTR-T025 | AI attempts to invent missing RAM specification. | Unsupported claim rejected. |

Database-specific query tests shall
execute against PostgreSQL.

Application tests shall verify
metadata validation, normalization,
filtering, and identity behavior.

### 11.49 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Category-specific attribute management | FR-006 |
| Structured product filtering | FR-008 |
| Product configuration comparison | FR-013 |
| User-defined ranking | FR-014 |
| Semantic product retrieval | FR-010 |
| Authorized AI tool execution | FR-017 |
| Grounded AI recommendations | FR-018, FR-019, FR-020 |
| Product identifiers and configurations | BR-010, BR-012, BR-013 |
| Product retrieval eligibility | BR-024 |
| Product filtering | BR-025 |
| Unknown specification handling | BR-029 |

Exact references shall be verified
against the approved SRS during
the final ERD review.

### 11.50 Attribute Design Decisions

| Design Area | Proposed Selection |
|---|---|
| Storage architecture | Hybrid relational and JSONB |
| Category metadata | Versioned application-specific schema |
| Variant specifications | Validated JSONB object |
| Unknown attributes | Omitted keys |
| Unsupported attributes | Rejected |
| Measurement units | Canonical units |
| Attribute inheritance | Deferred |
| Configuration identity | Canonical identity attributes |
| Configuration fingerprint | SHA-256 |
| Identity policy | Explicit versioning |
| Filter operators | Type-specific allowlist |
| Query security | Parameterized SQL |
| Numeric comparisons | Typed numeric expressions |
| Attribute change tracking | Complete validated object replacement initially |
| Schema evolution | Controlled migration and revalidation |

### 11.51 Open Attribute Decisions

| Decision | Resolution Stage |
|---|---|
| Complete MVP category inventory | Catalog implementation |
| Exact supported attribute definitions | Catalog implementation |
| Identity attributes per category | Catalog implementation |
| Decimal canonicalization rules | Attribute implementation |
| Schema update concurrency protocol | Section 14 |
| Attribute resource limits | Catalog and search implementation |
| Final public filter contract | Search implementation |
| Ranking weight and missing-value policy | Ranking implementation |
| Historical attribute schema tracking | Future architecture review |

### 11.52 Attribute Review Checklist

- [ ] Relational and JSONB storage boundaries are clear.
- [ ] Category schema metadata is documented.
- [ ] Supported attribute types are documented.
- [ ] Canonical measurement units are documented.
- [ ] Unknown values remain distinguishable.
- [ ] Draft and publication requirements are separated.
- [ ] Category-specific validation is defined.
- [ ] Configuration identity is documented.
- [ ] Conditional uniqueness is preserved.
- [ ] Attribute schema evolution is controlled.
- [ ] Filter operators are type-specific.
- [ ] Numeric filtering preserves numeric semantics.
- [ ] AI tools use approved attribute definitions.
- [ ] JSONB resource limits are identified.
- [ ] Attribute test scenarios are documented.

### 11.53 References

- PostgreSQL JSON Types:
  https://www.postgresql.org/docs/current/datatype-json.html

- PostgreSQL JSON Functions and Operators:
  https://www.postgresql.org/docs/current/functions-json.html

- PostgreSQL Expression Indexes:
  https://www.postgresql.org/docs/current/indexes-expressional.html

- Pydantic Documentation:
  https://docs.pydantic.dev/

- SQLAlchemy Documentation:
  https://docs.sqlalchemy.org/

### 11.54 Attribute Strategy Summary

The SmartShop AI attribute design
shall combine flexible JSONB
storage with controlled category
metadata and domain validation.

The design shall preserve
canonical product specifications,
reliable filtering, configuration
identity, and AI recommendation
grounding.

Core relational business facts
shall remain outside flexible
attribute structures.

The attribute strategy remains
subject to implementation,
integration testing, and
requirements verification.

---

## 12. Indexing Strategy

### 12.1 Overview

The indexing strategy defines
the proposed PostgreSQL access
structures required by SmartShop AI.

Indexes shall support efficient
relational retrieval, product
filtering, commercial comparison,
keyword search, and future
semantic search workloads.

The strategy shall balance
read performance against:

- Write overhead.
- Storage requirements.
- Maintenance costs.
- Query complexity.
- Operational reliability.

Index selection shall be guided
by documented query patterns
and measured execution behavior.

### 12.2 Indexing Objectives

| ID | Objective |
|---|---|
| IDX-OBJ-001 | Support efficient primary key retrieval. |
| IDX-OBJ-002 | Support foreign key relationships. |
| IDX-OBJ-003 | Support category and brand filtering. |
| IDX-OBJ-004 | Support exact product identifier lookup. |
| IDX-OBJ-005 | Support variant-specific offer comparison. |
| IDX-OBJ-006 | Support deterministic sorting and pagination. |
| IDX-OBJ-007 | Support structured JSONB filtering. |
| IDX-OBJ-008 | Support keyword-based product retrieval. |
| IDX-OBJ-009 | Support compatible embedding retrieval. |
| IDX-OBJ-010 | Avoid redundant index structures. |
| IDX-OBJ-011 | Control write and storage overhead. |
| IDX-OBJ-012 | Support measurable performance verification. |

### 12.3 Index Design Principles

Indexes shall be introduced
according to identifiable
application access patterns.

The initial strategy shall follow
these principles:

- Preserve integrity indexes.
- Prioritize common query patterns.
- Evaluate referencing foreign keys.
- Match composite index ordering
  to representative predicates.
- Avoid unnecessary low-selectivity
  standalone indexes.
- Avoid duplicate equivalent indexes.
- Measure execution plans.
- Consider write amplification.
- Introduce specialized indexes
  incrementally.
- Document ownership and purpose.

An index shall not be considered
successful solely because it
exists in the database.

### 12.4 PostgreSQL Index Type Inventory

| Index Type | Intended Usage |
|---|---|
| B-tree | Equality, range queries, ordering, relational references. |
| Unique B-tree | Primary and business identity uniqueness. |
| Partial B-tree | Selected lifecycle or commercial record subsets. |
| GIN | JSONB containment, supported JSONB operators, full-text search. |
| Expression Index | Frequently queried derived expressions. |
| HNSW | Approximate vector similarity retrieval, candidate. |
| IVFFlat | Alternative approximate vector retrieval, candidate. |
| BRIN | Future physically correlated large datasets. |
| GiST | Specialized future access patterns. |

HNSW and IVFFlat shall be
evaluated through the pgvector
strategy in Section 13.

### 12.5 Primary Key Index Strategy

All ten MVP tables shall
receive primary key indexes
through their primary key
constraints.

| Table | Primary Key Constraint |
|---|---|
| users | pk_users |
| categories | pk_categories |
| brands | pk_brands |
| products | pk_products |
| product_variants | pk_product_variants |
| product_identifiers | pk_product_identifiers |
| merchants | pk_merchants |
| offers | pk_offers |
| data_sources | pk_data_sources |
| product_embeddings | pk_product_embeddings |

Equivalent standalone indexes
on the same primary key columns
shall not be created without
a specific justification.

### 12.6 Business Uniqueness Indexes

Business uniqueness shall be
protected through the constraints
and unique indexes defined in
Section 9.

| Key | Proposed Index or Constraint | Status |
|---|---|---|
| UK-001 | uq_users_external_identity | Required |
| UK-002 | Canonical email uniqueness | Policy pending |
| UK-003 | uq_categories_slug | Proposed baseline |
| UK-004 | uq_brands_slug | Proposed baseline |
| UK-005 | Brand normalized name uniqueness | Policy pending |
| UK-006 | uq_products_slug | Proposed baseline |
| UK-007 | ux_product_variants_configuration | Identity policy required |
| UK-008 | uq_product_identifiers_namespace | Namespace policy required |
| UK-009 | uq_merchants_slug | Proposed baseline |
| UK-010 | ux_offers_external_listing | Listing policy required |
| UK-011 | uq_data_sources_source_key | Proposed baseline |
| UK-012 | uq_product_embeddings_identity | Proposed baseline |

Indexes generated by UNIQUE
constraints shall be included
in redundancy reviews.

Pending business uniqueness
rules shall not be silently
replaced by non-unique indexes.

### 12.7 Index Naming Conventions

| Index Category | Naming Pattern |
|---|---|
| Standard index | ix_table_columns |
| Unique index | ux_table_business_key |
| Partial index | ix_table_columns_predicate |
| Expression index | ix_table_expression |
| Vector index | ix_table_vector_strategy |

Representative names:

    ix_products_category_id
    ix_offers_variant_currency_price
    ix_product_variants_attributes_gin
    ix_product_variants_ram_gb

Names shall describe the
primary access pattern
without exceeding applicable
PostgreSQL identifier limits.

### 12.8 Query Pattern Inventory

| ID | Query Pattern | Principal Predicate |
|---|---|---|
| IQ-001 | Resolve application user | Issuer and subject |
| IQ-002 | Retrieve category children | parent_id |
| IQ-003 | Retrieve category products | category_id and publication state |
| IQ-004 | Retrieve brand products | brand_id |
| IQ-005 | Retrieve product by slug | slug |
| IQ-006 | Retrieve product variants | product_id |
| IQ-007 | Retrieve exact external identifier | Type, namespace, normalized value |
| IQ-008 | Retrieve variant identifiers | variant_id |
| IQ-009 | Compare variant offers | variant_id, currency, price |
| IQ-010 | Retrieve merchant offers | merchant_id |
| IQ-011 | Retrieve source records | data_source_id |
| IQ-012 | Filter product specifications | JSONB attributes |
| IQ-013 | Filter numeric specifications | Typed attribute expression |
| IQ-014 | Search product descriptions | Full-text search expression |
| IQ-015 | Retrieve compatible embeddings | Variant and model configuration |
| IQ-016 | Perform semantic retrieval | Compatible vector similarity |
| IQ-017 | Paginate catalog results | Stable ordered key |
| IQ-018 | Retrieve offer observation information | observed_at |

Index selection shall reflect
the actual combinations of
predicates used by the
application.

### 12.9 Foreign Key Indexing Strategy

PostgreSQL foreign key constraints
shall not be assumed to create
indexes automatically on referencing
columns.

Foreign key indexes may support:

- Parent-child joins.
- Related entity retrieval.
- Referential integrity checks.
- Parent deletion operations.
- Administrative data management.

Existing composite indexes may
provide sufficient coverage.

A duplicate standalone index
shall not be introduced when
an existing suitable index
provides the required access.

### 12.10 Foreign Key Index Coverage

| Foreign Key | Proposed Index Coverage |
|---|---|
| categories.parent_id | ix_categories_parent_id |
| products.category_id | ix_products_category_id |
| products.brand_id | ix_products_brand_id |
| products.data_source_id | ix_products_data_source_id |
| product_variants.product_id | ix_product_variants_product_id |
| product_identifiers.variant_id | ix_product_identifiers_variant_id |
| product_identifiers.data_source_id | ix_product_identifiers_data_source_id |
| offers.variant_id | ix_offers_variant_currency_price |
| offers.merchant_id | ix_offers_merchant_id |
| offers.data_source_id | ix_offers_data_source_id |
| product_embeddings.variant_id | uq_product_embeddings_identity |

The embedding identity unique
index begins with variant_id.

It may therefore provide suitable
coverage for variant-specific
embedding lookup.

Its effectiveness shall be
verified against representative
queries.

The partial configuration
uniqueness index shall not
be considered complete coverage
for all product_variants rows.

### 12.11 Baseline Relational Index Inventory

| ID | Index Name | Table | Indexed Columns |
|---|---|---|---|
| IDX-001 | ix_categories_parent_id | categories | parent_id |
| IDX-002 | ix_products_category_id | products | category_id |
| IDX-003 | ix_products_brand_id | products | brand_id |
| IDX-004 | ix_products_data_source_id | products | data_source_id |
| IDX-005 | ix_product_variants_product_id | product_variants | product_id |
| IDX-006 | ix_product_identifiers_variant_id | product_identifiers | variant_id |
| IDX-007 | ix_product_identifiers_data_source_id | product_identifiers | data_source_id |
| IDX-008 | ix_offers_variant_currency_price | offers | variant_id, currency, price, id |
| IDX-009 | ix_offers_merchant_id | offers | merchant_id |
| IDX-010 | ix_offers_data_source_id | offers | data_source_id |

These ten proposed indexes
represent the initial relational
access strategy.

Primary key and business
uniqueness indexes are excluded
from this inventory.

The actual migration sequence
shall introduce indexes alongside
the corresponding business tables.

### 12.12 Representative Relational Index Definitions

```sql
CREATE INDEX ix_categories_parent_id
ON categories (parent_id);

CREATE INDEX ix_products_category_id
ON products (category_id);

CREATE INDEX ix_products_brand_id
ON products (brand_id);

CREATE INDEX ix_products_data_source_id
ON products (data_source_id);

CREATE INDEX ix_product_variants_product_id
ON product_variants (product_id);

CREATE INDEX ix_product_identifiers_variant_id
ON product_identifiers (variant_id);

CREATE INDEX ix_product_identifiers_data_source_id
ON product_identifiers (data_source_id);

CREATE INDEX ix_offers_variant_currency_price
ON offers (variant_id, currency, price, id);

CREATE INDEX ix_offers_merchant_id
ON offers (merchant_id);

CREATE INDEX ix_offers_data_source_id
ON offers (data_source_id);
```

The definitions are proposed
migration inputs.

They shall not be executed
independently of the approved
database migration strategy.

### 12.13 Composite Index Strategy

Composite indexes shall support
frequently combined query predicates.

The proposed offer comparison index
uses:

    variant_id
    currency
    price
    id

The ordering reflects:

- Equality filtering by variant.
- Equality filtering by currency.
- Price-based ordering.
- Stable identifier tie-breaking.

Column ordering shall be evaluated
against actual query patterns.

### 12.14 Offer Comparison Index

```sql
CREATE INDEX ix_offers_variant_currency_price
ON offers (
    variant_id,
    currency,
    price,
    id
);
```

Representative query:

```sql
SELECT
    id,
    merchant_id,
    price,
    currency,
    shipping_cost,
    observed_at,
    is_demo
FROM offers
WHERE variant_id = :variant_id
  AND currency = 'CHF'
  AND is_active = TRUE
ORDER BY price ASC, id ASC
LIMIT :page_size;
```

The query illustrates the
primary index access pattern.

It does not implement the
complete public offer
eligibility policy.

The index does not guarantee
that the query planner will
always select an index scan.

### 12.15 Composite Index Prefix Behavior

B-tree composite indexes shall
be designed with the order
of their indexed columns
in mind.

For the index:

    (variant_id, currency, price, id)

Expected useful patterns include:

| Query Pattern | Expected Suitability |
|---|---|
| variant_id equality | Strong candidate |
| variant_id and currency equality | Strong candidate |
| variant_id, currency, and price range | Strong candidate |
| variant_id and currency with price ordering | Strong candidate |
| currency-only filtering | Less direct access pattern |
| price-only filtering | Less direct access pattern |

Database planner behavior may
depend on data distribution,
statistics, selected PostgreSQL
version, and query structure.

The index shall not be described
as unusable solely because a
leading column is absent.

### 12.16 Partial Index Strategy

Partial indexes may be introduced
when common queries consistently
target a meaningful subset of
database records.

Potential predicates include:

    status = 'published'
    is_active = TRUE
    configuration_key IS NOT NULL
    external_offer_id IS NOT NULL

Partial indexes shall be selected
according to observed query
patterns and data distribution.

The query predicate shall be
compatible with the index
predicate.

Partial indexes shall not
replace complete reference
coverage where inactive or
excluded records remain relevant
to integrity operations.

### 12.17 Published Product Index Candidate

```sql
CREATE INDEX ix_products_category_published
ON products (
    category_id,
    id
)
WHERE status = 'published';
```

Representative query:

```sql
SELECT id, name, slug
FROM products
WHERE category_id = :category_id
  AND status = 'published'
ORDER BY id
LIMIT :page_size;
```

The index may support published
catalog browsing.

It shall remain a workload-driven
candidate rather than an
unconditional baseline addition.

It shall not automatically
replace the complete category
foreign key index.

### 12.18 Active Offer Index Candidate

```sql
CREATE INDEX ix_offers_active_comparison
ON offers (
    variant_id,
    currency,
    price,
    id
)
WHERE is_active = TRUE;
```

The index may support frequent
active offer comparison queries.

The index predicate does not
verify merchant activity,
source approval, freshness,
product publication, or
verification eligibility.

Those conditions shall remain
part of the application query
and business policy.

The proposed baseline full
comparison index and this
partial alternative shall be
evaluated for redundant cost.

### 12.19 Time-Dependent Index Predicates

Index definitions shall not
depend on changing current
time expressions.

The application shall not
define an offer freshness
index using a continuously
changing predicate based on
the current time.

Freshness shall be evaluated
using observation timestamps
and bound cutoff values.

Representative query:

```sql
SELECT id, price, currency
FROM offers
WHERE observed_at >= :freshness_cutoff;
```

A standard timestamp index
may be considered when this
query pattern becomes significant.

### 12.20 JSONB Indexing Strategy

The product_variants.attributes
column may use a GIN index
to support common structured
attribute queries.

The initial strategy shall
distinguish:

- Exact JSON containment.
- Attribute key existence.
- Supported JSONPath predicates.
- Numeric range comparisons.
- Frequently queried expressions.

A general JSONB GIN index
shall not be assumed to
optimize every possible JSONB
query.

### 12.21 GIN Operator Class Selection

| Operator Class | Relevant Capabilities |
|---|---|
| jsonb_ops | Key existence, containment, supported JSONPath queries. |
| jsonb_path_ops | Containment and supported JSONPath queries, without general key-existence support. |

The proposed initial general-purpose
operator class is jsonb_ops.

The selection supports both
containment and key-existence
query patterns.

The jsonb_path_ops alternative
may be evaluated for containment-heavy
workloads and index size
optimization.

The application shall not create
both equivalent-purpose GIN indexes
without measured justification.

### 12.22 JSONB GIN Index Candidate

```sql
CREATE INDEX ix_product_variants_attributes_gin
ON product_variants
USING GIN (
    attributes jsonb_ops
);
```

Representative containment query:

```sql
SELECT id, product_id
FROM product_variants
WHERE attributes @> '{"ram_gb": 24}'::jsonb;
```

Representative key-existence query:

```sql
SELECT id, product_id
FROM product_variants
WHERE attributes ? 'ram_gb';
```

The GIN index shall be introduced
when structured attribute filtering
is implemented.

The effectiveness shall be
evaluated using representative
category and attribute distributions.

### 12.23 Alternative JSONB GIN Index

```sql
CREATE INDEX ix_product_variants_attributes_path
ON product_variants
USING GIN (
    attributes jsonb_path_ops
);
```

This definition represents
an alternative indexing strategy.

It shall not be introduced
automatically alongside the
general-purpose JSONB GIN index.

The selected operator class
shall match supported
application query operations.

### 12.24 Numeric Attribute Expression Indexes

Frequently queried numeric
specifications may receive
targeted expression indexes.

Candidate attributes include:

- ram_gb
- storage_gb
- battery_mah
- screen_size_inches
- refresh_rate_hz
- suction_pa

The initial implementation shall
not create a separate index
for every supported attribute.

Expression indexes shall be
introduced for measured or
clearly documented high-value
query patterns.

### 12.25 Safe Numeric Expression Index

A numeric expression index
shall avoid unsafe casting
of incompatible JSON values.

Representative RAM index:

```sql
CREATE INDEX ix_product_variants_ram_gb
ON product_variants (
    (
        CASE
            WHEN jsonb_typeof(
                attributes -> 'ram_gb'
            ) = 'number'
            THEN (attributes ->> 'ram_gb')::numeric
            ELSE NULL
        END
    )
);
```

The indexed expression shall
remain consistent with the
corresponding application query
expression.

Missing attributes shall remain
represented as NULL within
the expression.

The index is a performance
candidate and not a substitute
for attribute validation.

### 12.26 Numeric Range Query

```sql
SELECT id, product_id
FROM product_variants
WHERE
    CASE
        WHEN jsonb_typeof(
            attributes -> 'ram_gb'
        ) = 'number'
        THEN (attributes ->> 'ram_gb')::numeric
        ELSE NULL
    END >= :minimum_ram;
```

The expression shall preserve
numeric ordering.

String-based comparison shall
not be used for numeric
product specifications.

The application shall bind
the minimum value as a
validated numeric parameter.

### 12.27 Expression Index Limitations

Expression indexes require
consistent indexed expressions
and compatible query expressions.

Expressions shall use PostgreSQL
functions and operators permitted
within index definitions.

An expression index shall not
reference attributes from another
table directly.

For example, an index on
product_variants cannot directly
use products.category_id without
an explicitly designed derived
storage strategy.

The normalized relationship
model shall remain authoritative.

### 12.28 Full-Text Search Strategy

PostgreSQL full-text search
shall support lexical product
retrieval.

The Search Module may use:

- TSVECTOR representations.
- TSQUERY expressions.
- GIN indexes.
- Approved text search configurations.
- Search relevance ranking.

The initial MVP uses English
as its primary application
language.

Language-aware search behavior
shall be evaluated against
representative product names,
technical terminology, and
descriptions.

### 12.29 Canonical Product Search Expression

The proposed initial lexical
search expression shall use
canonical product fields.

Representative definition:

```sql
CREATE INDEX ix_products_search_fts
ON products
USING GIN (
    to_tsvector(
        'english',
        coalesce(name, '') || ' ' ||
        coalesce(model_name, '') || ' ' ||
        coalesce(description, '')
    )
);
```

The text search configuration
shall be specified explicitly.

The expression represents an
initial canonical product search
index.

It does not include fields
from related tables.

No additional generated column
is required for this expression
index design.

### 12.30 Representative Full-Text Search Query

```sql
SELECT
    id,
    name,
    slug
FROM products
WHERE status = 'published'
  AND to_tsvector(
        'english',
        coalesce(name, '') || ' ' ||
        coalesce(model_name, '') || ' ' ||
        coalesce(description, '')
      )
      @@ websearch_to_tsquery(
          'english',
          :search_query
      );
```

The query expression shall
remain consistent with the
indexed expression.

The query shall receive
additional catalog eligibility
checks where required.

Search input shall be supplied
through a validated bound
parameter.

### 12.31 Technical Identifier Search

Full-text search shall not
replace exact identifier
matching.

Identifiers such as:

- GTIN.
- Manufacturer part numbers.
- Source-local identifiers.
- Product model references.

may require exact or
specialized matching behavior.

The Search Module shall use
the product identifier
uniqueness index where
applicable.

Technical identifiers shall
not rely solely on language
stemming or tokenization.

### 12.32 Cross-Entity Search Representation

A comprehensive product search
representation may eventually
combine:

- Product names.
- Brand names.
- Category names.
- Variant specifications.
- Approved product identifiers.
- Product descriptions.

The initial normalized tables
store these facts in separate
relations.

A direct expression index
cannot independently combine
arbitrary columns from multiple
tables.

Future options may include:

- Controlled derived search documents.
- Materialized search projections.
- Dedicated indexed search tables.

Any materialized representation
shall require a documented
refresh and consistency policy.

No additional search table
is introduced by this section.

### 12.33 Search Ranking Strategy

Lexical search may calculate
relevance using approved
PostgreSQL ranking functions.

The application shall distinguish
search relevance from
user-defined business ranking.

Representative lexical ranking:

```sql
SELECT
    id,
    name,
    ts_rank_cd(
        to_tsvector(
            'english',
            coalesce(name, '') || ' ' ||
            coalesce(model_name, '') || ' ' ||
            coalesce(description, '')
        ),
        websearch_to_tsquery(
            'english',
            :search_query
        )
    ) AS relevance_score
FROM products
WHERE status = 'published'
  AND to_tsvector(
        'english',
        coalesce(name, '') || ' ' ||
        coalesce(model_name, '') || ' ' ||
        coalesce(description, '')
      )
      @@ websearch_to_tsquery(
          'english',
          :search_query
      )
ORDER BY relevance_score DESC, id ASC
LIMIT :page_size;
```

The GIN index may support
candidate retrieval.

It shall not be assumed to
provide precomputed ordering
by request-specific relevance.

### 12.34 Pagination Index Strategy

Pagination shall use deterministic
ordering.

The initial implementation may
use bounded offset pagination
where appropriate.

Keyset pagination shall be
evaluated for large result
sets and frequent sequential
navigation.

Representative offer ordering:

    ORDER BY price ASC, id ASC

The identifier provides
deterministic ordering among
records with equal prices.

### 12.35 Representative Keyset Pagination

```sql
SELECT
    id,
    price,
    merchant_id
FROM offers
WHERE variant_id = :variant_id
  AND currency = 'CHF'
  AND is_active = TRUE
  AND (price, id) > (
      :last_price,
      :last_id
  )
ORDER BY price ASC, id ASC
LIMIT :page_size;
```

The comparison cursor shall
match the selected sorting
strategy.

Cursor values shall be
validated before execution.

Changes to offer prices between
requests may affect pagination
results.

The application shall not
claim snapshot-consistent
pagination without a suitable
consistency mechanism.

### 12.36 Optional Performance Index Inventory

| ID | Index Name | Type | Intended Access Pattern |
|---|---|---|---|
| IDX-011 | ix_products_category_published | Partial B-tree | Published category browsing |
| IDX-012 | ix_offers_active_comparison | Partial B-tree | Active offer comparison |
| IDX-013 | ix_product_variants_attributes_gin | GIN | General JSONB filtering |
| IDX-014 | ix_product_variants_attributes_path | GIN alternative | Containment-heavy JSONB filtering |
| IDX-015 | ix_product_variants_ram_gb | Expression B-tree | Numeric RAM filtering |
| IDX-016 | ix_products_search_fts | GIN expression | Canonical product lexical search |
| IDX-017 | ix_offers_observed_at | B-tree | Observation timestamp queries |
| IDX-018 | ix_brands_normalized_name | B-tree | Brand matching |
| IDX-019 | ix_products_brand_published | Partial B-tree | Published brand browsing |
| IDX-020 | ix_product_embeddings_configuration_ready | Partial B-tree | Compatible ready embedding lookup |

The inventory defines candidates
rather than mandatory simultaneous
index creation.

IDX-013 and IDX-014 represent
alternative general JSONB
indexing approaches.

Specialized vector similarity
indexes shall be defined
in Section 13.

### 12.37 Index Implementation Phases

| Phase | Proposed Index Scope |
|---|---|
| Identity implementation | Primary key and external identity uniqueness. |
| Catalog implementation | Catalog primary keys, uniqueness, and relevant foreign key indexes. |
| Offer implementation | Offer relationship and comparison indexes. |
| Structured search implementation | JSONB and selected expression indexes. |
| Keyword search implementation | Full-text search index. |
| Semantic search implementation | Embedding lookup and selected vector indexes. |
| Performance optimization | Additional workload-driven indexes. |

Indexes shall be introduced
when their corresponding data
structures and query patterns
exist.

The foundation sprint does not
require every proposed index
to be implemented immediately.

### 12.38 Low-Selectivity Attribute Strategy

Boolean attributes and common
lifecycle states may have
low selectivity.

Examples:

    is_active
    is_demo
    status

A standalone index on a
low-selectivity attribute shall
not be introduced automatically.

Such attributes may be useful
within:

- Composite indexes.
- Partial index predicates.
- Selective query combinations.

Selectivity shall be evaluated
using representative data.

### 12.39 Covering Index Strategy

PostgreSQL INCLUDE columns may
support selected index-only
access patterns.

Covering indexes shall be
introduced only when justified
by observed query behavior.

Potential trade-offs include:

- Increased index size.
- Increased maintenance overhead.
- Additional write costs.
- Visibility-dependent index-only
  scan effectiveness.

The initial design shall not
require covering indexes for
all public API queries.

### 12.40 Index Redundancy Policy

Before creating an index,
the implementation shall review:

- Existing primary key indexes.
- Existing unique constraint indexes.
- Composite index prefixes.
- Partial index predicates.
- Operator classes.
- Expression equivalence.
- Existing query performance.

An index that appears similar
to another index shall not
be removed automatically.

Integrity requirements, predicates,
ordering, and workload differences
shall be considered.

### 12.41 Query Execution Plan Analysis

PostgreSQL execution plans shall
be inspected for important
application queries.

Representative command:

```sql
EXPLAIN
SELECT id, price
FROM offers
WHERE variant_id = :variant_id
  AND currency = 'CHF'
ORDER BY price ASC, id ASC;
```

EXPLAIN shall be used to inspect
the planned execution strategy.

Representative plan operations
may include:

- Sequential Scan.
- Index Scan.
- Index Only Scan.
- Bitmap Index Scan.
- Bitmap Heap Scan.
- Nested Loop.
- Hash Join.
- Merge Join.
- Sort.

The presence of a sequential
scan shall not automatically
indicate a performance problem.

### 12.42 EXPLAIN ANALYZE

Representative measurement:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, price
FROM offers
WHERE variant_id = :variant_id
  AND currency = 'CHF'
ORDER BY price ASC, id ASC;
```

EXPLAIN ANALYZE executes
the underlying statement.

Performance analysis shall
normally use controlled test
or staging environments.

Mutating statements shall not
be executed through EXPLAIN
ANALYZE against production
data without explicit review
and appropriate safeguards.

Analysis shall consider:

- Actual execution time.
- Estimated and actual row counts.
- Loop counts.
- Buffer activity.
- Sort behavior.
- Index usage.
- Planning time.

Instrumentation overhead shall
be considered when interpreting
measurements.

### 12.43 Performance Benchmark Workload

The benchmark strategy shall
include representative catalog
sizes and query distributions.

Proposed initial benchmark:

| Entity | Proposed Record Count |
|---|---:|
| Categories | 50 |
| Brands | 200 |
| Products | 100000 |
| Product variants | 150000 |
| Merchants | 100 |
| Offers | 750000 |
| Product identifiers | 150000 |
| Product embeddings | 150000 |

Embedding counts assume one
stored embedding per variant
for the illustrative workload.

The dataset shall contain
representative category diversity,
price distributions, attribute
completeness, and lifecycle states.

These values are proposed
benchmark inputs rather than
measured production volumes.

### 12.44 Performance Measurement Protocol

Benchmark reports shall record:

- PostgreSQL version.
- pgvector version where applicable.
- Dataset version and record counts.
- Database hardware or cloud resources.
- Connection pool configuration.
- Index inventory.
- Query parameters.
- Query selectivity.
- Warm and cold cache conditions.
- Concurrent request levels.
- Measurement duration.
- Latency percentiles.
- Database resource consumption.

Performance comparisons shall
use consistent benchmark
conditions.

### 12.45 API Performance Alignment

The indexing strategy shall
support the performance
objectives defined in the SRS.

The initial requirements include:

| Measurement | SRS Target |
|---|---|
| Standard read API latency | p95 at or below 300 ms under defined benchmark workload |
| Search API latency | p95 at or below 500 ms under defined benchmark workload |
| AI response latency | Measured separately |

Database query time represents
only one component of
end-to-end API latency.

Application processing,
serialization, authentication,
network communication, and
external dependencies shall
also be considered.

The indexing design does not
establish that the SRS
performance targets have
already been achieved.

### 12.46 Index Monitoring

Index behavior may be monitored
using PostgreSQL statistics.

Representative diagnostic query:

```sql
SELECT
    schemaname,
    relname,
    indexrelname,
    idx_scan,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

The statistics shall be
interpreted within the
measurement interval and
operational context.

Low index usage alone shall
not justify removal of an
integrity-related index.

Statistics may be reset or
affected by application
deployment patterns.

### 12.47 Query Statistics

The pg_stat_statements extension
may be evaluated for controlled
query workload analysis.

Potential observations include:

- Query execution frequency.
- Total execution time.
- Mean execution time.
- Resource-intensive query patterns.
- Query workload changes.

Extension installation and
configuration shall require
appropriate database permissions.

Sensitive SQL parameters and
personal information shall
not receive unrestricted
operational exposure.

### 12.48 Database Statistics and Maintenance

The query planner shall depend
on relevant database statistics.

Database maintenance shall
consider:

- ANALYZE.
- VACUUM.
- Autovacuum behavior.
- Index growth.
- Table growth.
- Dead tuples.
- Long-running transactions.

Maintenance behavior shall
be evaluated according to
actual workload characteristics.

Manual index rebuilding shall
not be introduced as an
unnecessary routine operation.

### 12.49 Index Migration Strategy

Indexes shall be created through
version-controlled Alembic migrations.

Migration review shall consider:

- Locking behavior.
- Expected creation duration.
- Existing table size.
- Write availability.
- Index dependency.
- Rollback safety.

Initial empty-table migrations
may use ordinary index creation.

Large production tables may
require concurrent index
creation where appropriate.

### 12.50 Concurrent Index Creation

PostgreSQL concurrent index
creation may reduce blocking
of ordinary table writes
during index construction.

Representative definition:

```sql
CREATE INDEX CONCURRENTLY
    ix_products_category_published
ON products (
    category_id,
    id
)
WHERE status = 'published';
```

Concurrent index creation has
additional operational and
transaction requirements.

It shall not be executed
inside an ordinary transaction
block.

Alembic migration configuration
shall account for the required
execution mode.

Failed concurrent creation
shall receive controlled
invalid-index inspection
and cleanup.

### 12.51 SQLAlchemy Index Mapping

Representative metadata definition:

```python
from sqlalchemy import Index


Index(
    "ix_offers_variant_currency_price",
    Offer.variant_id,
    Offer.currency,
    Offer.price,
    Offer.id,
)
```

Partial index example:

```python
Index(
    "ix_offers_active_comparison",
    Offer.variant_id,
    Offer.currency,
    Offer.price,
    Offer.id,
    postgresql_where=Offer.is_active.is_(True),
)
```

The examples assume the complete
Offer ORM model exists.

Model metadata and Alembic
migration definitions shall
remain consistent.

Specialized expressions and
operator classes shall receive
explicit migration review.

### 12.52 Index Rollback Strategy

Non-integrity performance indexes
may be removed when justified
by measured workload behavior.

Unique and primary key indexes
shall not be removed without
reviewing their associated
constraints.

Index replacement shall consider:

- Existing query dependencies.
- Constraint dependencies.
- Production locking.
- Available storage.
- Migration compatibility.
- Recovery procedures.

The rollback strategy shall
not compromise business
data integrity.

### 12.53 Index Testing Strategy

| ID | Test Scenario | Expected Result |
|---|---|---|
| IDX-T001 | Inspect primary key index inventory. | Ten expected MVP primary key indexes exist when all tables are implemented. |
| IDX-T002 | Retrieve user by issuer and subject. | Correct unique identity lookup. |
| IDX-T003 | Retrieve category children. | Correct parent relationship results. |
| IDX-T004 | Retrieve products by category. | Correct records and measured execution plan. |
| IDX-T005 | Retrieve variants by product. | Correct related variants. |
| IDX-T006 | Retrieve exact normalized identifier. | Correct identity lookup. |
| IDX-T007 | Compare offers by variant and currency. | Correct price ordering. |
| IDX-T008 | Compare equal-price offers. | Deterministic identifier tie-breaking. |
| IDX-T009 | Filter JSONB containment. | Correct matching variants. |
| IDX-T010 | Filter JSONB attribute existence. | Correct known-key results. |
| IDX-T011 | Filter numeric attribute range. | Correct numeric comparison semantics. |
| IDX-T012 | Query an unknown numeric attribute. | Mandatory range condition is not satisfied. |
| IDX-T013 | Search canonical product text. | Correct lexical candidate retrieval. |
| IDX-T014 | Retrieve unpublished product through public search. | Excluded. |
| IDX-T015 | Perform keyset pagination on stable data. | Correct ordered continuation. |
| IDX-T016 | Evaluate partial index predicate compatibility. | Applicable execution behavior documented. |
| IDX-T017 | Compare query performance before and after index creation. | Measured results documented. |
| IDX-T018 | Measure index storage overhead. | Storage impact documented. |
| IDX-T019 | Measure insert and update overhead. | Write impact documented. |
| IDX-T020 | Inspect potentially redundant indexes. | Redundancy review completed. |
| IDX-T021 | Execute index migration in test environment. | Migration completes successfully. |
| IDX-T022 | Execute approved performance index rollback. | Schema remains valid. |
| IDX-T023 | Benchmark standard read and search APIs. | Latency results compared with SRS targets. |
| IDX-T024 | Retrieve compatible ready embeddings. | Correct configuration and lifecycle filtering. |
| IDX-T025 | Perform concurrent workload measurement. | Query and resource behavior documented. |

Tests shall distinguish functional
correctness from performance
verification.

A test shall not require a
specific execution plan when
the planner can legitimately
choose a more efficient strategy.

### 12.54 Requirements Traceability

| Indexing Area | Related Requirements |
|---|---|
| Standard read API performance | NFR-001 |
| Search API performance | NFR-002 |
| Pagination | NFR-003, FR-009 |
| Representative catalog workload | NFR-005 |
| Keyword search | FR-007 |
| Structured filtering | FR-008 |
| Semantic retrieval | FR-010 |
| Offer comparison | FR-012 |
| User-defined ranking | FR-014 |
| Identifier retrieval | FR-006, BR-012, BR-013 |

Exact requirement references
shall be verified against the
approved SRS during final
database design review.

### 12.55 Index Design Decisions

| Design Area | Proposed Selection |
|---|---|
| Primary key indexing | PostgreSQL primary key indexes |
| Relational indexing | B-tree |
| Composite offer index | variant_id, currency, price, id |
| Conditional uniqueness | Partial unique indexes |
| General JSONB operator class | jsonb_ops |
| Alternative JSONB strategy | jsonb_path_ops, workload dependent |
| Numeric attribute indexing | Targeted expression indexes |
| Keyword retrieval | GIN full-text expression index |
| Pagination | Bounded offset, with keyset evaluation |
| Vector similarity | Section 13 decision |
| Additional indexes | Workload-driven |
| Index migration | Alembic |
| Query analysis | EXPLAIN and EXPLAIN ANALYZE |
| Performance verification | Representative benchmarks |

### 12.56 Open Indexing Decisions

| Decision | Resolution Stage |
|---|---|
| Final PostgreSQL major version | Local database setup |
| Exact benchmark workload | Performance testing |
| Final JSONB operator class | Structured search benchmarking |
| High-value expression indexes | Search workload analysis |
| Full-text search configuration | Keyword search implementation |
| Cross-entity search projection | Search architecture review |
| Offer partial index selection | Offer benchmarking |
| Keyset pagination contract | API implementation |
| Covering index requirements | Performance optimization |
| Vector index selection | Section 13 |

### 12.57 Index Review Checklist

- [ ] Primary key indexes are identified.
- [ ] Business uniqueness indexes are identified.
- [ ] Foreign key coverage is evaluated.
- [ ] Representative access patterns are documented.
- [ ] Baseline relational indexes are documented.
- [ ] Composite column ordering is justified.
- [ ] Partial index predicates are documented.
- [ ] JSONB operator classes are distinguished.
- [ ] Numeric expression indexes use safe casting.
- [ ] Full-text search indexing is documented.
- [ ] Pagination ordering is deterministic.
- [ ] Redundant index creation is controlled.
- [ ] Migration and locking considerations are documented.
- [ ] Benchmark workload candidates are documented.
- [ ] Index monitoring strategy is defined.
- [ ] Performance claims remain measurement-based.
- [ ] Index test scenarios are documented.

### 12.58 References

- PostgreSQL Indexes:
  https://www.postgresql.org/docs/current/indexes.html

- PostgreSQL Multicolumn Indexes:
  https://www.postgresql.org/docs/current/indexes-multicolumn.html

- PostgreSQL Partial Indexes:
  https://www.postgresql.org/docs/current/indexes-partial.html

- PostgreSQL Expression Indexes:
  https://www.postgresql.org/docs/current/indexes-expressional.html

- PostgreSQL JSON Types:
  https://www.postgresql.org/docs/current/datatype-json.html

- PostgreSQL Text Search Indexes:
  https://www.postgresql.org/docs/current/textsearch-indexes.html

- PostgreSQL EXPLAIN:
  https://www.postgresql.org/docs/current/using-explain.html

- PostgreSQL CREATE INDEX:
  https://www.postgresql.org/docs/current/sql-createindex.html

### 12.59 Indexing Strategy Summary

The SmartShop AI indexing strategy
shall prioritize relational
integrity, efficient common
queries, structured product
filtering, and controlled
search performance optimization.

Baseline indexes shall support
the documented application
access patterns.

Specialized indexes shall be
introduced alongside their
corresponding capabilities.

Additional optimization shall
depend on representative
execution plans, benchmark
measurements, and operational
requirements.

The indexing strategy remains
subject to migration implementation,
integration testing, and
performance verification.

---

## 13. Vector Storage and pgvector

### 13.1 Overview

SmartShop AI shall support semantic product
retrieval through vector embeddings.

Vector representations shall complement
traditional keyword search and structured
attribute filtering.

PostgreSQL with the pgvector extension
shall provide the initial vector storage
and retrieval infrastructure.

The vector architecture shall remain
consistent with the modular monolith
architecture and the authoritative
relational data model.

### 13.2 Vector Storage Objectives

| ID | Objective |
|---|---|
| VEC-OBJ-001 | Support semantic product discovery. |
| VEC-OBJ-002 | Store compatible embedding representations. |
| VEC-OBJ-003 | Preserve authoritative product data boundaries. |
| VEC-OBJ-004 | Support efficient similarity retrieval. |
| VEC-OBJ-005 | Preserve structured filtering requirements. |
| VEC-OBJ-006 | Support embedding model versioning. |
| VEC-OBJ-007 | Detect outdated semantic representations. |
| VEC-OBJ-008 | Support controlled embedding regeneration. |
| VEC-OBJ-009 | Maintain retrieval availability during provider failures. |
| VEC-OBJ-010 | Support hybrid product retrieval. |
| VEC-OBJ-011 | Measure retrieval relevance and performance. |
| VEC-OBJ-012 | Control embedding storage and operational costs. |

### 13.3 Vector Storage Alternatives

| Approach | Advantages | Trade-offs |
|---|---|---|
| PostgreSQL with pgvector | Shared relational and vector infrastructure. | Requires database resource management and index optimization. |
| Dedicated vector database | Specialized vector retrieval capabilities. | Additional infrastructure and synchronization complexity. |
| Managed vector search service | Managed scaling and retrieval infrastructure. | Additional cost and provider dependency. |
| In-memory vector retrieval | Simple experimentation. | Limited persistence and scalability. |

Selected initial approach:

    PostgreSQL with pgvector.

A dedicated vector database shall
not be required for the initial MVP.

The decision may be reconsidered
when measured workload requirements
justify architectural separation.

### 13.4 Embedding Definition

An embedding represents source
information as a numerical vector.

Embedding representations may
capture semantic relationships
between textual descriptions.

The application shall distinguish:

- Product document embeddings.
- User query embeddings.
- Similarity scores.
- Authoritative product specifications.

Embedding similarity shall not
establish factual product accuracy.

An embedding shall not replace
the source product record.

### 13.5 Vector Architecture

```mermaid
flowchart TD
    Catalog["Catalog Module"]
    Content["Canonical Embedding Content"]
    Adapter["Embedding Provider Adapter"]
    Provider["Google Embedding Model"]
    Validator["Vector Validation"]
    Storage["PostgreSQL and pgvector"]
    Search["Search Module"]
    Query["User Search Query"]

    Catalog --> Content
    Content --> Adapter
    Adapter --> Provider
    Provider --> Validator
    Validator --> Storage

    Query --> Search
    Search --> Adapter
    Search --> Storage
```

The Catalog Module shall remain
authoritative for product information.

The Search Module shall own
derived embedding records and
semantic retrieval.

External embedding providers
shall receive only the approved
information required for embedding
generation.

### 13.6 Embedding Provider Strategy

The initial architecture shall
use a provider adapter for
embedding generation.

The adapter shall abstract:

- Provider authentication.
- Model selection.
- Output dimensions.
- Retrieval task configuration.
- Request batching.
- Timeout handling.
- Response validation.
- Retry behavior.
- Provider error classification.

The application shall avoid
embedding provider-specific
logic within database repositories.

### 13.7 Proposed Embedding Configuration

| Configuration | Proposed Value |
|---|---|
| Provider | Google Gemini |
| Candidate model | gemini-embedding-001 |
| Alternative model | gemini-embedding-2 |
| Content modality | Text |
| Output dimensions | 768 |
| Similarity metric | Cosine distance |
| Database representation | VECTOR(768) |
| Initial retrieval | Exact nearest-neighbor search |
| Approximate retrieval candidate | HNSW |

This configuration represents
an initial implementation candidate.

Final model selection shall consider:

- Provider availability.
- Supported deployment regions.
- Model lifecycle and support.
- Retrieval quality.
- Output dimension support.
- Provider cost.
- Request limits.
- Index compatibility.
- Operational requirements.

The selected configuration shall
be recorded in an Architecture
Decision Record before implementation.

### 13.8 Embedding Task Compatibility

Document and query embeddings
shall use compatible retrieval
configurations.

For models supporting explicit
retrieval task types, the application
may distinguish:

    RETRIEVAL_DOCUMENT

and:

    RETRIEVAL_QUERY

Task configuration shall follow
the selected model's documented
interface.

Different embedding models shall
not be assumed to support the
same request parameters.

Model-specific configuration
shall remain inside the provider
adapter.

### 13.9 Embedding Dimensions

The vector dimension represents
the number of numerical components
in an embedding.

Candidate dimensions include:

| Dimensions | Raw Vector Storage |
|---:|---:|
| 384 | 1544 bytes |
| 768 | 3080 bytes |
| 1024 | 4104 bytes |
| 1536 | 6152 bytes |
| 3072 | 12296 bytes |

The calculations assume the
standard pgvector vector type.

Approximate raw storage:

    4 * dimensions + 8 bytes

The table does not imply that
every candidate model supports
every listed dimension.

Actual storage shall also include
table metadata, indexes, and
database storage overhead.

### 13.10 Vector Dimension Strategy

The initial physical schema
shall use a fixed-dimensional
vector column.

Proposed definition:

    VECTOR(768)

The selected dimension shall
remain compatible with:

- The embedding model.
- Query embedding generation.
- Document embedding generation.
- Vector index operator classes.
- Retrieval quality requirements.

Dimension changes shall require
controlled schema and data
migration.

The application shall not
truncate existing embeddings
arbitrarily to satisfy a
database dimension constraint.

### 13.11 Product Embeddings Entity

The existing product_embeddings
entity defined in Section 6
shall remain the authoritative
storage location for derived
product vectors.

| Column | Proposed Type | Purpose |
|---|---|---|
| id | UUID | Embedding record identity. |
| variant_id | UUID | Associated product variant. |
| embedding | VECTOR(768), proposed | Generated semantic representation. |
| model_id | VARCHAR(255) | Provider model identifier. |
| model_version | VARCHAR(128) | Effective model release or controlled model revision. |
| configuration_version | VARCHAR(128) | Application embedding configuration. |
| content_hash | VARCHAR(64) | Canonical source fingerprint. |
| status | VARCHAR(32) | Embedding lifecycle state. |
| generated_at | TIMESTAMPTZ | Successful generation time. |
| created_at | TIMESTAMPTZ | Record creation time. |
| updated_at | TIMESTAMPTZ | Last modification time. |

The vector dimension shall be
finalized before the physical
table migration.

This section does not introduce
an additional MVP business entity.

### 13.12 Model and Configuration Identity

The embedding configuration shall
identify the applicable:

- Provider.
- Model identifier.
- Effective model revision.
- Vector dimensions.
- Document task configuration.
- Query task configuration.
- Source content template.
- Content normalization policy.
- Vector normalization policy.
- Similarity metric.

The model_version value shall
not fabricate a provider revision
that is unavailable.

When an immutable provider version
is not exposed, the application
shall maintain a documented
internal model revision policy.

### 13.13 Canonical Embedding Source Content

The embedding source content may
include approved information from:

- Canonical product name.
- Product model information.
- Brand name.
- Category name.
- Product description.
- Variant name.
- Validated variant attributes.

The content shall use deterministic
formatting and ordering.

The embedding representation
shall prioritize stable product
information.

Frequently changing offer prices
shall not be included in the
initial semantic document.

Current commercial conditions
shall be retrieved separately
from authoritative offer records.

### 13.14 Representative Embedding Document

Example:

    Product: Demo Laptop Pro
    Category: Laptops
    Brand: Demo Brand
    Variant: 24 GB RAM / 1 TB SSD
    Processor: Demo Processor
    RAM: 24 GB
    Storage: 1000 GB
    Screen Size: 14 inches
    Description: Portable development laptop.

All example information is
illustrative.

The source template shall not
introduce unverified product
capabilities.

Unknown specifications shall
remain omitted or explicitly
represented according to the
approved content template.

### 13.15 Embedding Content Exclusions

The initial embedding document
shall exclude:

- User email addresses.
- Authentication credentials.
- Access tokens.
- Provider API keys.
- Confidential licensing details.
- Internal administrative notes.
- Unapproved source content.
- Frequently changing offer prices.
- Unsupported AI-generated claims.

The application shall apply
data minimization principles
before external provider requests.

### 13.16 Canonical Content Hash

The content_hash attribute
shall identify the canonical
embedding source representation.

The proposed fingerprint
algorithm is SHA-256.

Representative implementation:

```python
import hashlib
import json


def create_content_hash(content: dict) -> str:
    canonical = json.dumps(
        content,
        sort_keys=True,
        separators=(",", ":"),
        ensure_ascii=False,
        allow_nan=False,
    )

    return hashlib.sha256(
        canonical.encode("utf-8")
    ).hexdigest()
```

The input shall contain
validated canonical values.

Production serialization shall
define deterministic decimal
and Unicode representations.

The hash shall correspond to
the actual normalized source
content used for generation.

Changes to the content template
shall also be represented by
the configuration version.

### 13.17 Embedding Identity Constraint

The embedding identity shall
remain consistent with UK-012.

```sql
CONSTRAINT uq_product_embeddings_identity
UNIQUE (
    variant_id,
    model_id,
    model_version,
    configuration_version,
    content_hash
)
```

The constraint shall prevent
duplicate records for the same
source content and compatible
embedding configuration.

It does not prevent multiple
historical embedding versions.

Provider request duplication
shall be controlled separately
from database record uniqueness.

### 13.18 Embedding Lifecycle

The proposed lifecycle states are:

| Status | Meaning |
|---|---|
| pending | Generation has been requested or reserved. |
| ready | A valid compatible vector is available. |
| failed | The applicable generation attempt failed. |
| stale | The vector no longer represents current eligible source content. |

Representative lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Pending

    Pending --> Ready: Generation succeeds
    Pending --> Failed: Generation fails
    Pending --> Stale: Source becomes outdated

    Failed --> Pending: Controlled retry
    Ready --> Stale: Relevant content changes

    Stale --> [*]: Retention cleanup
```

New source content shall normally
produce a new embedding identity.

Historical stale embeddings
shall not be returned as current
semantic representations.

### 13.19 Embedding Generation Workflow

```mermaid
flowchart TD
    Start["Embedding generation requested"]
    Read["Read canonical product content"]
    Hash["Calculate source content hash"]
    Existing{"Compatible ready record exists?"}
    Reserve["Reserve pending embedding identity"]
    Provider["Request embedding outside transaction"]
    Validate["Validate provider response"]
    Recheck{"Source content still current?"}
    Ready["Persist ready embedding"]
    Stale["Discard result or classify as stale"]
    Fail["Record controlled failure"]
    End["Complete operation"]

    Start --> Read
    Read --> Hash
    Hash --> Existing

    Existing -->|Yes| End
    Existing -->|No| Reserve

    Reserve --> Provider
    Provider -->|Success| Validate
    Provider -->|Failure| Fail

    Validate -->|Valid| Recheck
    Validate -->|Invalid| Fail

    Recheck -->|Yes| Ready
    Recheck -->|No| Stale

    Ready --> End
    Stale --> End
    Fail --> End
```

Reservation and final persistence
shall use short database
transactions.

The external provider request
shall occur outside the
database transaction.

### 13.20 Embedding Response Validation

Provider responses shall be
validated before persistence.

Validation shall include:

- Expected response structure.
- Expected vector count.
- Correct vector dimensions.
- Finite numerical components.
- Compatible model configuration.
- Non-zero vector norm for
  cosine-based retrieval.
- Applicable provider error state.

Invalid provider responses
shall not become ready
embedding records.

### 13.21 Vector Normalization

Cosine-based retrieval shall
require valid non-zero vectors.

The application shall define
whether vectors are normalized
before persistence.

Where explicit normalization
is selected, the same documented
policy shall apply consistently
to document and query vectors.

Representative L2 normalization:

```python
import math


def normalize_vector(values: list[float]) -> list[float]:
    if not values:
        raise ValueError("Empty embedding")

    if not all(math.isfinite(v) for v in values):
        raise ValueError("Invalid vector component")

    norm = math.hypot(*values)

    if norm == 0 or not math.isfinite(norm):
        raise ValueError("Invalid vector norm")

    return [v / norm for v in values]
```

The production implementation
shall additionally validate
expected dimensions.

Provider-specific normalization
requirements shall be respected.

### 13.22 Similarity Metrics

| Metric | pgvector Operator | Interpretation |
|---|---|---|
| Euclidean distance | <-> | Geometric distance between vectors. |
| Negative inner product | <#> | Negative dot product for ascending retrieval. |
| Cosine distance | <=> | Difference in vector orientation. |
| L1 distance | <+> | Sum of absolute component differences. |

Selected initial metric:

    Cosine distance.

Operator and index configuration
shall remain compatible.

The availability of individual
operators shall be verified
against the pinned extension version.

### 13.23 Cosine Similarity

Cosine similarity measures
directional similarity between
two non-zero vectors.

    similarity(A, B) =
        dot(A, B) / (norm(A) * norm(B))

Cosine similarity ranges
from -1 to 1.

Cosine distance is defined as:

    distance = 1 - similarity

Lower cosine distance indicates
greater directional similarity.

Similarity values shall not
be interpreted as factual
confidence probabilities.

### 13.24 Exact Nearest-Neighbor Retrieval

Exact nearest-neighbor retrieval
shall provide the initial
semantic search baseline.

Representative query:

```sql
SELECT
    id,
    variant_id,
    embedding <=> CAST(
        :query_vector AS vector(768)
    ) AS cosine_distance
FROM product_embeddings
WHERE status = 'ready'
  AND embedding IS NOT NULL
  AND model_id = :model_id
  AND model_version = :model_version
  AND configuration_version = :configuration_version
ORDER BY
    embedding <=> CAST(
        :query_vector AS vector(768)
    ),
    id
LIMIT :candidate_limit;
```

Query vectors shall be bound
through an approved database
driver or SQLAlchemy adapter.

Exact retrieval shall serve
as the reference for approximate
index recall measurements.

The baseline shall be measured
without an applicable approximate
vector index influencing the
reference query.

### 13.25 Authoritative Retrieval Eligibility

Semantic retrieval shall verify:

- Product publication status.
- Variant eligibility.
- Category eligibility.
- Applicable source approval.
- Current source content identity.
- Compatible embedding configuration.
- Embedding readiness.
- Mandatory user-defined filters.

Commercial constraints shall
be evaluated using current
eligible offer records.

A valid vector alone shall not
establish that its associated
product is publicly eligible.

### 13.26 Representative Filtered Vector Query

```sql
SELECT
    e.variant_id,
    p.name AS product_name,
    e.embedding <=> CAST(
        :query_vector AS vector(768)
    ) AS cosine_distance
FROM product_embeddings AS e
JOIN product_variants AS v
    ON v.id = e.variant_id
JOIN products AS p
    ON p.id = v.product_id
JOIN categories AS c
    ON c.id = p.category_id
WHERE e.status = 'ready'
  AND e.embedding IS NOT NULL
  AND e.model_id = :model_id
  AND e.model_version = :model_version
  AND e.configuration_version = :configuration_version
  AND p.status = 'published'
  AND v.is_active = TRUE
  AND c.is_active = TRUE
  AND CASE
        WHEN jsonb_typeof(
            v.attributes -> 'ram_gb'
        ) = 'number'
        THEN (v.attributes ->> 'ram_gb')::numeric
        ELSE NULL
      END >= :minimum_ram
ORDER BY
    e.embedding <=> CAST(
        :query_vector AS vector(768)
    )
LIMIT :candidate_limit;
```

The query illustrates structured
filtering combined with semantic
retrieval.

It does not implement the complete
production provenance, offer
eligibility, current content,
and ranking policies.

The Search Module shall enforce
all remaining business rules.

### 13.27 Approximate Nearest-Neighbor Retrieval

Approximate nearest-neighbor
search may reduce retrieval
cost for larger vector datasets.

The initial alternatives include:

- HNSW.
- IVFFlat.

Approximate retrieval introduces
a potential trade-off between
retrieval latency and recall.

The application shall not
assume approximate results
are identical to exact
nearest-neighbor results.

### 13.28 HNSW Index Strategy

HNSW stands for Hierarchical
Navigable Small World.

It uses a graph-based
approximate nearest-neighbor
retrieval structure.

HNSW shall be evaluated
as the preferred initial
approximate index candidate.

Potential benefits include:

- Efficient approximate retrieval.
- No separate clustering training
  phase before index creation.
- Adjustable search effort.

Potential costs include:

- Increased memory usage.
- Index build duration.
- Additional write overhead.
- Index maintenance requirements.

### 13.29 Representative HNSW Index

```sql
CREATE INDEX ix_product_embeddings_hnsw_cosine
ON product_embeddings
USING hnsw (
    embedding vector_cosine_ops
)
WITH (
    m = 16,
    ef_construction = 64
);
```

The parameters represent
initial benchmark candidates.

They shall not be interpreted
as measured optimal values.

The vector operator class
shall match the selected
cosine distance metric.

### 13.30 HNSW Search Configuration

Representative transaction-local
search setting:

```sql
SET LOCAL hnsw.ef_search = 80;
```

Increasing search effort may
improve retrieval recall
at the cost of additional
query processing.

Candidate values shall be
evaluated against measured
recall, latency, and resource
consumption.

Transaction-local settings
shall avoid unintended
configuration leakage across
pooled database connections.

### 13.31 IVFFlat Index Strategy

IVFFlat organizes vectors
into partitioned groups
for approximate retrieval.

The approach shall be
evaluated as an alternative
to HNSW.

IVFFlat index creation shall
use representative existing
vector data.

The number of lists and
searched probes shall be
selected through benchmark
measurements.

### 13.32 Representative IVFFlat Index

```sql
CREATE INDEX ix_product_embeddings_ivfflat_cosine
ON product_embeddings
USING ivfflat (
    embedding vector_cosine_ops
)
WITH (
    lists = 100
);
```

Representative search setting:

```sql
SET LOCAL ivfflat.probes = 10;
```

The parameters are illustrative.

They shall be adjusted for
the actual dataset and
retrieval workload.

The application shall not
automatically maintain both
approximate index types.

### 13.33 Vector Index Comparison

| Criterion | Exact Search | HNSW | IVFFlat |
|---|---|---|---|
| Retrieval | Exact | Approximate | Approximate |
| Recall | Exact reference | Configurable | Configurable |
| Specialized index | Not required | Graph-based | Cluster-based |
| Index build cost | None for ANN | Potentially high | Dataset-dependent |
| Memory requirements | Query-dependent | Potentially high | Generally lower than HNSW |
| Search parameters | Not applicable | ef_search | probes |
| Initial project role | Baseline | Preferred ANN candidate | Alternative ANN candidate |

Final selection shall be
measurement-driven.

### 13.34 Vector Index Dimension Compatibility

The selected vector index
shall support the configured
embedding dimensions.

The standard vector operator
classes for HNSW and IVFFlat
shall be evaluated against
their documented dimension limits.

The proposed 768-dimensional
representation is intended
to remain within the standard
vector ANN indexing limits.

Alternative representations
such as halfvec may be
evaluated only when justified.

Reduced-precision representations
shall receive retrieval quality
and compatibility testing.

### 13.35 Filtered Approximate Retrieval

Approximate vector retrieval
combined with restrictive
filters may return fewer
eligible results than requested.

The application shall evaluate:

- Candidate over-fetching.
- Iterative index scans where
  supported by the extension.
- Appropriate relational indexes.
- Partial vector indexes.
- Exact-search fallback.

Mandatory user constraints
shall not be relaxed merely
to increase result counts.

Approximate retrieval results
shall receive authoritative
eligibility validation.

### 13.36 Vector Candidate Retrieval

The Search Module shall
retrieve a bounded candidate
set before final response
construction.

Candidate limits shall be
selected according to:

- Requested result size.
- Filter selectivity.
- Retrieval recall.
- Ranking requirements.
- Query latency.
- Resource constraints.

The application shall distinguish
candidate retrieval limits
from public response limits.

A candidate limit shall not
silently determine the semantics
of an exact mandatory filter.

### 13.37 Hybrid Search Architecture

```mermaid
flowchart TD
    Request["Validated Search Request"]
    Lexical["Keyword Retrieval"]
    Semantic["Semantic Retrieval"]
    Filters["Mandatory Structured Constraints"]
    Fusion["Candidate Deduplication and Rank Fusion"]
    Verify["Authoritative Eligibility Validation"]
    Ranking["Business Ranking"]
    Results["Search Results"]

    Request --> Lexical
    Request --> Semantic
    Request --> Filters

    Filters --> Lexical
    Filters --> Semantic

    Lexical --> Fusion
    Semantic --> Fusion

    Fusion --> Verify
    Verify --> Ranking
    Ranking --> Results
```

Hybrid search shall combine
complementary retrieval
mechanisms.

Keyword relevance, vector
similarity, and user-defined
business ranking shall remain
distinct concepts.

### 13.38 Reciprocal Rank Fusion

Reciprocal Rank Fusion is
proposed as the initial
hybrid retrieval combination
strategy.

Representative formula:

    RRF(d) = sum(
        1 / (k + rank_i(d))
    )

Where:

- d represents a candidate.
- rank_i(d) represents its
  one-based rank in retrieval
  list i.
- k represents a configurable
  fusion constant.

A candidate absent from a
retrieval list shall receive
no contribution from that list.

Proposed initial constant:

    k = 60

The constant shall be evaluated
through retrieval quality
benchmarks.

### 13.39 Representative Rank Fusion Logic

```python
from collections import defaultdict


def reciprocal_rank_fusion(
    ranked_lists: list[list[str]],
    k: int = 60,
) -> list[tuple[str, float]]:
    scores: dict[str, float] = defaultdict(float)

    for ranked_list in ranked_lists:
        unique_ids = list(dict.fromkeys(ranked_list))

        for rank, candidate_id in enumerate(
            unique_ids,
            start=1,
        ):
            scores[candidate_id] += 1 / (k + rank)

    return sorted(
        scores.items(),
        key=lambda item: (-item[1], item[0]),
    )
```

Input retrieval lists shall
use the same candidate identity
granularity.

The initial fusion granularity
is proposed to be product
variant identity.

Product-level lexical results
shall be mapped to eligible
variant candidates before fusion.

### 13.40 User-Defined Ranking Boundary

Hybrid retrieval relevance
shall not replace the mandatory
user-defined ranking capability
required by FR-014.

The application shall distinguish:

- Mandatory requirements.
- Retrieval relevance.
- Optional ranking preferences.
- Commercial comparison criteria.

Mandatory constraints shall
always be satisfied before
optional ranking preferences
are applied.

A relevance score shall not
override an explicit maximum
budget or required specification.

### 13.41 Embedding Refresh Strategy

Embedding refresh shall be
triggered when relevant
canonical source content changes.

Potential triggers include:

- Product name changes.
- Product description changes.
- Brand information changes.
- Category information changes.
- Variant specification changes.
- Embedding model changes.
- Embedding configuration changes.
- Source template changes.

Ordinary offer price changes
shall not require regeneration
when prices are excluded
from the embedding document.

### 13.42 Stale Embedding Detection

The application shall identify
outdated representations through
content fingerprints and
configuration identity.

A ready embedding whose source
content no longer matches
the current canonical content
shall not remain eligible.

Relevant source updates shall
mark affected embedding records
stale within the controlled
business update transaction.

Changes to shared brand and
category information shall
include affected dependent
variants in the consistency
policy.

A reconciliation mechanism
shall identify missed refreshes
or inconsistent lifecycle states.

### 13.43 Embedding Generation Idempotency

Embedding generation shall
use the existing composite
business uniqueness key.

Repeated requests for the
same source and configuration
shall not create duplicate
embedding records.

The database uniqueness rule
does not guarantee exactly
one external provider request.

Concurrent generation shall
use a controlled claim or
reservation mechanism.

Without a durable worker lease,
a failed or interrupted request
may require reconciliation and
bounded regeneration.

### 13.44 Failed Generation Recovery

Provider failures shall receive
controlled classification.

Examples include:

- Timeout.
- Rate limiting.
- Temporary provider unavailability.
- Invalid authentication.
- Unsupported model configuration.
- Invalid embedding response.

Transient failures may receive
bounded retries.

Permanent configuration errors
shall not trigger unrestricted
repeated requests.

Pending records interrupted by
application termination shall
be recoverable through the
approved reconciliation policy.

### 13.45 Retrieval Fallback Strategy

Semantic retrieval shall not
be the only product discovery
mechanism.

When the embedding provider
is unavailable, the application
shall continue to support
eligible keyword and structured
search where possible.

The response shall identify
degraded retrieval behavior
when required by the API
contract.

The application shall not
fabricate semantic similarity
results.

### 13.46 Vector Retention Strategy

Derived embedding records may
be removed when they are no
longer required.

Retention shall consider:

- Current model configuration.
- Historical configurations.
- Stale source content.
- Regeneration costs.
- Rollback requirements.
- Available storage.

Authoritative product information
shall not be removed merely
because an embedding is obsolete.

The controlled cascade policy
defined in Section 8 shall
remain applicable to authorized
physical variant deletion.

### 13.47 Model Migration Strategy

An embedding model migration
shall not mix incompatible
vector spaces in one retrieval
operation.

Proposed migration stages:

1. Define the replacement configuration.
2. Validate provider availability.
3. Establish compatible vector storage.
4. Generate replacement embeddings.
5. Evaluate retrieval quality.
6. Validate coverage and latency.
7. Switch the active configuration.
8. Monitor operational behavior.
9. Retain or remove previous vectors
   according to the rollback policy.

A dimension change may require
a separate vector column or
storage structure during migration.

Such a change shall receive
explicit schema review.

### 13.48 Vector Storage Capacity Planning

The initial benchmark assumes:

    150000 product variants

and:

    One 768-dimensional embedding
    per variant.

Approximate raw vector storage:

    (4 * 768 + 8) * 150000

    = 462000000 bytes

    = 462 MB

This estimate excludes:

- Table metadata.
- Additional embedding versions.
- Vector indexes.
- WAL.
- Database backups.
- Temporary query resources.

Actual storage shall be measured
in the selected PostgreSQL
environment.

### 13.49 Vector Retrieval Evaluation Metrics

| Metric | Purpose |
|---|---|
| Recall@K | Compare approximate results with exact reference results. |
| Precision@K | Measure relevant results among the first K candidates. |
| MRR | Measure the rank of the first relevant result. |
| NDCG@K | Evaluate ranked relevance quality. |
| Filter compliance rate | Verify mandatory constraint satisfaction. |
| Embedding coverage | Measure eligible variants with current embeddings. |
| Retrieval latency | Measure semantic query processing time. |
| Provider error rate | Measure embedding generation failures. |
| Regeneration rate | Measure embedding refresh workload. |

ANN recall and business relevance
shall be measured independently.

A high approximate recall
value does not establish
that the embedding model
produces relevant product results.

### 13.50 Proposed Vector Benchmark

| Parameter | Proposed Candidate |
|---|---|
| Product variants | 150000 |
| Vector dimensions | 768 |
| Retrieval result sizes | 10, 20, 50 |
| Exact baseline | Enabled |
| HNSW evaluation | Enabled |
| IVFFlat evaluation | Optional alternative |
| Structured filter evaluation | Enabled |
| Hybrid search evaluation | Enabled |
| Concurrent query evaluation | Enabled |
| ANN Recall@10 target | At least 0.95, proposed |
| Mandatory filter compliance | 100 percent required |

The ANN recall target is
a proposed engineering
benchmark objective.

It shall not be represented
as an approved SRS requirement
without traceability review.

### 13.51 SQLAlchemy Vector Mapping

Representative mapping:

```python
from pgvector.sqlalchemy import Vector
from sqlalchemy.orm import Mapped, mapped_column


EMBEDDING_DIMENSIONS = 768

embedding: Mapped[list[float] | None] = mapped_column(
    Vector(EMBEDDING_DIMENSIONS),
    nullable=True,
)
```

The dimension value shall
follow the approved
physical configuration.

The selected SQLAlchemy,
database driver, pgvector
Python package, and extension
versions shall be tested
together.

### 13.52 SQLAlchemy Similarity Query

Representative query construction:

```python
from sqlalchemy import select


distance = ProductEmbedding.embedding.cosine_distance(
    query_vector
)

statement = (
    select(
        ProductEmbedding.variant_id,
        distance.label("cosine_distance"),
    )
    .where(
        ProductEmbedding.status == "ready",
        ProductEmbedding.embedding.is_not(None),
        ProductEmbedding.model_id == active_model_id,
        ProductEmbedding.model_version == active_model_version,
        ProductEmbedding.configuration_version
        == active_configuration_version,
    )
    .order_by(distance)
    .limit(candidate_limit)
)
```

The example assumes the
complete ORM model and
validated query vector exist.

Authoritative catalog and
commercial eligibility rules
shall be added by the
Search Module.

### 13.53 Embedding Observability

The application shall observe:

- Generation request counts.
- Generation duration.
- Provider failure counts.
- Pending embedding counts.
- Failed embedding counts.
- Stale embedding counts.
- Current embedding coverage.
- Vector query duration.
- Hybrid retrieval duration.
- Retrieval fallback counts.
- Mandatory filter violations.

Operational metrics shall
avoid unrestricted exposure
of user query text and
other sensitive content.

### 13.54 Vector Security Boundaries

The embedding provider shall
not receive unrestricted
database access.

The AI assistant shall access
semantic retrieval through
approved application tools.

Embedding generation shall
not execute instructions
contained in product text.

Untrusted catalog descriptions
shall remain untrusted data
when used by downstream
language models.

### 13.55 Vector Test Inventory

| ID | Test Scenario | Expected Result |
|---|---|---|
| VEC-T001 | Store valid compatible vector. | Accepted. |
| VEC-T002 | Store incorrect vector dimensions. | Rejected. |
| VEC-T003 | Receive non-finite vector components. | Rejected. |
| VEC-T004 | Receive zero-norm cosine vector. | Rejected. |
| VEC-T005 | Generate identical source fingerprint twice. | Same fingerprint produced. |
| VEC-T006 | Reorder canonical JSON keys. | Equivalent fingerprint produced. |
| VEC-T007 | Change embedding source content. | Previous representation becomes ineligible. |
| VEC-T008 | Change only offer price. | No refresh when price is excluded. |
| VEC-T009 | Insert duplicate embedding identity. | Rejected or resolved idempotently. |
| VEC-T010 | Retrieve pending embedding. | Excluded. |
| VEC-T011 | Retrieve failed embedding. | Excluded. |
| VEC-T012 | Retrieve stale embedding. | Excluded. |
| VEC-T013 | Retrieve incompatible model version. | Excluded. |
| VEC-T014 | Retrieve incompatible configuration. | Excluded. |
| VEC-T015 | Retrieve archived product through semantic search. | Excluded. |
| VEC-T016 | Retrieve inactive variant. | Excluded. |
| VEC-T017 | Apply mandatory minimum RAM filter. | Every returned variant satisfies the filter. |
| VEC-T018 | Apply mandatory price constraint. | Every accepted offer satisfies the constraint. |
| VEC-T019 | Compare HNSW against exact search. | Recall and latency measured. |
| VEC-T020 | Compare IVFFlat against exact search. | Recall and latency measured when evaluated. |
| VEC-T021 | Apply restrictive ANN filters. | Result completeness and fallback evaluated. |
| VEC-T022 | Fuse lexical and semantic candidates. | Deterministic combined ranking. |
| VEC-T023 | Provider request times out. | Controlled failure and fallback. |
| VEC-T024 | Provider rate limit occurs. | Bounded retry policy applied. |
| VEC-T025 | Source changes during generation. | Old result does not become current. |
| VEC-T026 | Concurrent generation requests use same identity. | No duplicate database records. |
| VEC-T027 | Embedding generation process terminates unexpectedly. | Reconciliation policy can recover pending work. |
| VEC-T028 | Migrate to incompatible vector dimensions. | Controlled migration required. |
| VEC-T029 | Delete an authorized unreferenced variant. | Associated embeddings removed. |
| VEC-T030 | Submit unsupported AI-generated product facts. | Unsupported facts are not accepted as evidence. |

Tests shall distinguish:

- Database integrity.
- Provider adapter behavior.
- Retrieval correctness.
- Approximate index quality.
- Hybrid ranking quality.
- Operational resilience.

### 13.56 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Semantic product discovery | FR-010 |
| Keyword search fallback | FR-007 |
| Mandatory structured filters | FR-008 |
| User-defined ranking | FR-014 |
| Natural language product discovery | FR-016 |
| Authorized AI tool execution | FR-017 |
| Grounded recommendations | FR-018, FR-019, FR-020 |
| AI evaluation | FR-022 |
| Embedding infrastructure | DEP-009 |
| Search performance | NFR-002 |
| Public catalog eligibility | BR-024 |

Exact references shall be
verified against the approved
SRS during final database
design review.

### 13.57 Vector Design Decisions

| Design Area | Proposed Selection |
|---|---|
| Vector infrastructure | PostgreSQL and pgvector |
| Provider | Google Gemini adapter |
| Model | Text embedding model, final selection pending |
| Dimensions | 768, proposed |
| Vector type | VECTOR(768), proposed |
| Similarity metric | Cosine distance |
| Initial retrieval | Exact search |
| ANN candidate | HNSW |
| Alternative ANN | IVFFlat |
| Hybrid retrieval | Keyword and semantic search |
| Rank fusion | RRF |
| Content fingerprint | SHA-256 |
| Refresh policy | Content and configuration changes |
| Commercial facts | Retrieved separately |
| Failure behavior | Controlled lexical fallback |
| Vector ownership | Search Module |

### 13.58 Open Vector Decisions

| Decision | Resolution Stage |
|---|---|
| Final embedding model | Semantic search ADR |
| Provider region availability | Deployment verification |
| Final output dimensions | Retrieval benchmark |
| Vector normalization | Provider adapter implementation |
| Extension version | PostgreSQL infrastructure setup |
| HNSW parameters | ANN benchmark |
| IVFFlat evaluation | Performance analysis |
| Candidate limits | Retrieval evaluation |
| Fusion constant | Hybrid retrieval evaluation |
| Worker claim and recovery mechanism | Semantic search implementation |
| Embedding retention period | Operational design |
| Model migration storage | Future migration review |

### 13.59 Vector Review Checklist

- [ ] Embedding provider boundary is documented.
- [ ] Model and dimension selection are explicit.
- [ ] Source content excludes unnecessary sensitive information.
- [ ] Canonical source fingerprint is defined.
- [ ] Embedding identity is protected by uniqueness.
- [ ] Lifecycle states are documented.
- [ ] Provider calls occur outside database transactions.
- [ ] Current and stale embeddings are distinguishable.
- [ ] Exact retrieval provides a benchmark reference.
- [ ] Approximate retrieval trade-offs are documented.
- [ ] Mandatory filters remain authoritative.
- [ ] Hybrid retrieval is separated from business ranking.
- [ ] Fallback behavior is defined.
- [ ] Model migration compatibility is documented.
- [ ] Vector test scenarios are defined.

### 13.60 References

- pgvector:
  https://github.com/pgvector/pgvector

- pgvector Python:
  https://github.com/pgvector/pgvector-python

- Google Gemini Embeddings:
  https://ai.google.dev/gemini-api/docs/embeddings

- PostgreSQL Indexes:
  https://www.postgresql.org/docs/current/indexes.html

### 13.61 Vector Strategy Summary

SmartShop AI shall use PostgreSQL
and pgvector as its initial
semantic retrieval infrastructure.

Embeddings shall remain controlled
derived representations of
authoritative catalog data.

Semantic retrieval shall complement
keyword search and mandatory
structured filtering.

Model selection, approximate
index optimization, and hybrid
ranking shall remain subject
to representative evaluation.

The vector architecture shall
not be considered implemented
until the corresponding
migrations, provider integration,
retrieval tests, and performance
benchmarks have been completed.

---

## 14. Transaction and Data Integrity Strategy

### 14.1 Overview

SmartShop AI shall preserve data integrity
through controlled database transactions,
persistent constraints, concurrency management,
and application-level business validation.

The transaction architecture shall support
the modular monolith and shared PostgreSQL
database design.

The application shall protect business
invariants during concurrent operations,
partial failures, and repeated requests.

### 14.2 Transaction Design Objectives

| ID | Objective |
|---|---|
| TX-OBJ-001 | Preserve atomic business operations. |
| TX-OBJ-002 | Maintain referential integrity. |
| TX-OBJ-003 | Protect cross-entity business invariants. |
| TX-OBJ-004 | Prevent uncontrolled concurrent modifications. |
| TX-OBJ-005 | Support controlled rollback behavior. |
| TX-OBJ-006 | Support idempotent operations. |
| TX-OBJ-007 | Prevent stale commercial data overwrites. |
| TX-OBJ-008 | Preserve embedding lifecycle consistency. |
| TX-OBJ-009 | Control transaction duration. |
| TX-OBJ-010 | Avoid unnecessary database locks. |
| TX-OBJ-011 | Support predictable failure handling. |
| TX-OBJ-012 | Support integration and concurrency testing. |

### 14.3 ACID Principles

The database transaction strategy
shall follow ACID principles.

| Principle | Application Responsibility |
|---|---|
| Atomicity | Related database changes shall commit or roll back together. |
| Consistency | Transactions shall preserve applicable integrity constraints and business invariants. |
| Isolation | Concurrent operations shall receive appropriate visibility and locking behavior. |
| Durability | Committed changes shall receive the configured database durability guarantees. |

ACID properties do not
automatically implement all
application business rules.

Business validation shall
remain an explicit application
responsibility.

### 14.4 Transaction Boundaries

Transaction boundaries shall
correspond to complete
business operations.

Examples include:

- Local user provisioning.
- Product creation.
- Variant creation.
- Product publication.
- Product archival.
- Category hierarchy modification.
- Offer creation or update.
- Data source governance changes.
- Embedding reservation.
- Embedding completion.

Independent business operations
shall not be grouped into
one large transaction without
a documented consistency need.

### 14.5 Transaction Ownership

The application service layer
shall own business transaction
boundaries.

Repository methods shall
participate in the transaction
provided by the applicable
service operation.

Repositories shall not
independently commit changes
that belong to a larger
business operation.

Transaction ownership shall
remain explicit when
multiple application modules
participate in an operation.

### 14.6 Transaction Architecture

```mermaid
flowchart TD
    API["FastAPI Endpoint"]
    Service["Application Service"]
    UOW["Unit of Work"]
    RepoA["Catalog Repository"]
    RepoB["Offers Repository"]
    RepoC["Search Repository"]
    DB["PostgreSQL Transaction"]

    API --> Service
    Service --> UOW

    UOW --> RepoA
    UOW --> RepoB
    UOW --> RepoC

    RepoA --> DB
    RepoB --> DB
    RepoC --> DB
```

The application service shall
coordinate the required
repository operations.

The initial modular monolith
may use a shared local
database transaction when
cross-module consistency
requires it.

### 14.7 Isolation Level Strategy

The proposed default isolation
level is:

    READ COMMITTED

Higher isolation levels shall
be introduced for explicitly
identified operations.

The application shall not
assume that READ COMMITTED
alone protects every
cross-row invariant.

Explicit locking, conditional
updates, uniqueness constraints,
or serializable transactions
shall be selected according
to the operation.

### 14.8 PostgreSQL Isolation Levels

| Isolation Level | Dirty Read | Non-repeatable Read | Phantom Read | Serialization Anomaly |
|---|---|---|---|---|
| READ UNCOMMITTED | Prevented in PostgreSQL | Possible | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented | Prevented in PostgreSQL | Possible |
| SERIALIZABLE | Prevented | Prevented | Prevented | Prevented for successfully committed transactions |

PostgreSQL treats READ UNCOMMITTED
as READ COMMITTED.

Higher isolation levels may
require transaction retries.

### 14.9 Read Committed Strategy

READ COMMITTED shall support
ordinary application operations.

Each statement shall receive
the applicable committed
database snapshot.

Multiple statements within
one transaction may observe
different committed states.

Operations that depend on
previously validated records
shall use appropriate concurrency
controls.

### 14.10 Repeatable Read Strategy

REPEATABLE READ may support
operations requiring a consistent
transaction-level read snapshot.

Potential use cases include:

- Controlled report generation.
- Multi-query evaluation snapshots.
- Consistent analytical exports.

The application shall consider
transaction duration and
resource consumption.

REPEATABLE READ shall not be
assumed to prevent every
serialization anomaly.

### 14.11 Serializable Strategy

SERIALIZABLE may be evaluated
for complex invariants involving
multiple concurrent transactions.

Transactions may be rejected
when their concurrent behavior
cannot be safely serialized.

The application shall support
bounded full transaction retries
for retryable serialization
failures.

All relevant participating
operations shall follow the
applicable concurrency protocol.

### 14.12 Transaction Lifecycle

```mermaid
flowchart TD
    Start["Begin business operation"]
    Begin["Begin transaction"]
    Lock["Acquire required locks"]
    Validate["Validate current business state"]
    Write["Execute related writes"]
    Flush["Flush and validate constraints"]
    Result{"Operation successful?"}
    Commit["Commit"]
    Rollback["Rollback"]
    Response["Return committed result"]
    Error["Return controlled error"]

    Start --> Begin
    Begin --> Lock
    Lock --> Validate
    Validate --> Write
    Write --> Flush
    Flush --> Result

    Result -->|Yes| Commit
    Result -->|No| Rollback

    Commit --> Response
    Rollback --> Error
```

Business validation and
database constraint failures
shall trigger appropriate
rollback behavior.

A successful response shall
not be returned before the
required transaction commits.

### 14.13 Transaction Duration

Transactions shall remain
as short as practical.

The application shall avoid
holding active database
transactions while performing:

- External AI generation requests.
- External embedding API requests.
- Unbounded network operations.
- User interaction.
- Long-running file processing.
- Unnecessary computation.

External operations shall
normally occur before or
after the controlled local
transaction.

### 14.14 Transaction Inventory

| ID | Operation | Principal Consistency Mechanism |
|---|---|---|
| TX-001 | Provision local user | Unique external identity and controlled insert. |
| TX-002 | Synchronize user identity | Row-level update and conflict handling. |
| TX-003 | Create category | Referential and metadata validation. |
| TX-004 | Move category | Serialized hierarchy validation. |
| TX-005 | Create product and initial variants | Atomic aggregate creation. |
| TX-006 | Create or update variant | Product aggregate lock. |
| TX-007 | Publish product | Product and catalog governance lock protocol. |
| TX-008 | Archive product | Product aggregate lock and lifecycle validation. |
| TX-009 | Deactivate variant | Last eligible variant validation. |
| TX-010 | Delete variant | Lifecycle validation and foreign key protection. |
| TX-011 | Create offer | Listing identity and referenced state validation. |
| TX-012 | Update offer | Conditional observation update. |
| TX-013 | Deactivate merchant | Merchant lifecycle validation. |
| TX-014 | Change source approval | Source governance and affected eligibility. |
| TX-015 | Update category attribute schema | Coordinated schema and variant validation. |
| TX-016 | Reserve embedding generation | Composite uniqueness and controlled claim. |
| TX-017 | Complete embedding generation | Current content and configuration revalidation. |
| TX-018 | Mark affected embeddings stale | Atomic source update and lifecycle transition. |

### 14.15 Atomic Product Creation

A product and its initial
variants may be created
within one transaction.

Representative operation:

```mermaid
sequenceDiagram
    participant S as Catalog Service
    participant DB as PostgreSQL

    S->>DB: BEGIN
    S->>DB: Insert draft product
    S->>DB: Insert initial variant
    S->>DB: Insert approved identifiers

    alt All writes valid
        S->>DB: COMMIT
        DB-->>S: Committed result
    else Validation or constraint failure
        S->>DB: ROLLBACK
        DB-->>S: No partial committed product
    end
```

The operation shall preserve
all required entity relationships.

Draft products may exist
without variants when created
through an explicitly separate
draft operation.

### 14.16 Product Aggregate Locking

The canonical product shall
serve as the synchronization
root for operations that
modify its publication and
variant lifecycle invariants.

Affected operations include:

- Product publication.
- Product archival.
- Variant activation.
- Variant deactivation.
- Variant deletion.
- Relevant variant attribute changes.
- Product category reassignment.

These operations shall acquire
the required parent product
lock before evaluating or
modifying protected invariants.

### 14.17 Representative Product Lock

```sql
SELECT
    id,
    status,
    category_id
FROM products
WHERE id = :product_id
FOR UPDATE;
```

The lock shall be acquired
within an active transaction.

Current product state shall
be evaluated after obtaining
the required lock.

The operation shall revalidate
all relevant dependent state
before applying modifications.

A lock acquired by one code
path shall not protect against
other code paths that ignore
the shared lock protocol.

### 14.18 Publication Invariant

A published product shall
contain at least one
eligible product variant.

Publication eligibility may
depend on:

- Product status.
- Category eligibility.
- Variant active state.
- Required attributes.
- Applicable provenance.
- Approved configuration identity.

Variant deactivation or deletion
shall not invalidate the
publication invariant.

The application shall either
reject the conflicting operation
or perform an explicitly
authorized unpublication or
archival in the same transaction.

### 14.19 Concurrent Variant Deactivation

Consider one published
product containing two
eligible variants.

Two concurrent transactions
attempt to deactivate
different variants.

Without a shared lock
protocol, both transactions
may independently observe
one remaining eligible variant.

The final committed state
could violate the publication
invariant.

The initial protection shall
use parent product locking
and post-lock validation.

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant DB as PostgreSQL
    participant B as Transaction B

    A->>DB: Lock parent product
    B->>DB: Request same product lock

    Note over B,DB: Transaction B waits

    A->>DB: Validate eligible variants
    A->>DB: Deactivate variant A
    A->>DB: COMMIT

    DB-->>B: Product lock acquired

    B->>DB: Revalidate eligible variants
    DB-->>B: Only one eligible variant remains
    B->>DB: ROLLBACK
```

All operations that modify
the same invariant shall
follow the same synchronization
protocol.

### 14.20 Catalog Governance Coordination

Product publication may depend
on shared category definitions
and source governance.

The initial MVP shall use
a conservative transaction-level
catalog governance lock for
operations that modify these
shared publication conditions.

The lock shall coordinate:

- Category hierarchy changes.
- Category deactivation.
- Category attribute schema changes.
- Relevant source approval changes.
- Product publication and reassignment.
- Variant eligibility changes.

The proposed implementation may
use a transaction-scoped
PostgreSQL advisory lock.

The selected lock identifier
shall remain stable across
application instances.

The coarse-grained strategy
shall be measured before
introducing finer-grained
coordination.

### 14.21 Representative Advisory Lock

```sql
SELECT pg_advisory_xact_lock(
    :catalog_governance_lock_key
);
```

The lock shall use an approved
application-defined key.

Transaction-level advisory
locks shall be preferred
over unrestricted session-level
locks for this operation.

Advisory locks only protect
operations that consistently
participate in the same
application protocol.

Direct unrestricted database
writes shall not be permitted.

### 14.22 Category Hierarchy Consistency

Category parent changes
shall preserve an acyclic
hierarchy.

The hierarchy update operation
shall:

1. Acquire the catalog governance lock.
2. Retrieve the current hierarchy.
3. Validate the requested parent.
4. Reject direct self-reference.
5. Reject indirect cycles.
6. Apply the parent change.
7. Commit the transaction.

The ancestor validation shall
occur after the applicable
coordination lock is acquired.

### 14.23 Representative Ancestor Query

```sql
WITH RECURSIVE ancestors AS (
    SELECT
        id,
        parent_id
    FROM categories
    WHERE id = :proposed_parent_id

    UNION

    SELECT
        c.id,
        c.parent_id
    FROM categories AS c
    JOIN ancestors AS a
        ON c.id = a.parent_id
)
SELECT EXISTS (
    SELECT 1
    FROM ancestors
    WHERE id = :category_id
) AS would_create_cycle;
```

The operation shall reject
the requested parent assignment
when a cycle would result.

Existing corrupted hierarchy
data shall receive separate
integrity investigation.

### 14.24 Category Schema Update Consistency

Changes to category attribute
definitions may affect existing
variant eligibility.

The update operation shall:

- Acquire the catalog governance lock.
- Validate the new schema.
- Identify affected products and variants.
- Evaluate existing attribute compatibility.
- Evaluate configuration identity changes.
- Prevent invalid published states.
- Apply coordinated data changes.
- Invalidate affected embeddings where required.

Large schema changes shall
use reviewed migration plans
rather than unrestricted
interactive updates.

The application shall avoid
unbounded transaction duration
during large data transformations.

### 14.25 Source Governance Consistency

Source approval changes may
affect product and offer
eligibility.

The application shall preserve
existing provenance references
while applying the required
governance changes.

Rejected or unapproved sources
shall not contribute eligible
public data where prohibited
by the business policy.

Affected publication invariants
shall be revalidated or
transitioned consistently.

Historical source records
shall remain protected by
the foreign key policy.

### 14.26 Merchant Lifecycle Consistency

Merchant deactivation shall
not physically delete
dependent offers.

Public offer retrieval shall
evaluate current merchant
eligibility.

A merchant lifecycle change
shall not automatically
modify canonical product
specifications.

Offer mutation and merchant
lifecycle operations shall
coordinate where business
rules require a stable
merchant state.

### 14.27 Local User Provisioning

Local identity provisioning
shall be idempotent.

The external issuer and
subject pair shall provide
the business identity.

Representative insertion:

```sql
INSERT INTO users (
    id,
    external_issuer,
    external_subject,
    email,
    status
)
VALUES (
    :id,
    :external_issuer,
    :external_subject,
    :email,
    'active'
)
ON CONFLICT (
    external_issuer,
    external_subject
)
DO NOTHING
RETURNING id;
```

If the operation does not
return an inserted identifier,
the application shall retrieve
the existing user using the
validated external identity.

The existing local account
status shall remain authoritative
for local access restrictions.

Repeated provisioning shall
not automatically reactivate
a disabled account.

Email identity conflicts
shall receive separate
controlled handling.

### 14.28 Idempotency Principles

An idempotent business
operation shall preserve
the intended application
effect when repeated with
equivalent input.

Potential idempotency
mechanisms include:

- Unique business keys.
- Conditional updates.
- Controlled upsert operations.
- Stable operation identifiers.
- Explicit conflict handling.

Database uniqueness alone
does not guarantee that
external side effects occur
exactly once.

The MVP shall not claim
universal request idempotency
without a corresponding
operation identity design.

### 14.29 Offer Observation Update Strategy

Commercial offer updates
shall preserve observation
ordering.

An older observation shall
not overwrite a newer
accepted observation without
an explicit correction policy.

Observation ordering shall
use observed_at rather than
request arrival time.

Equal observation timestamps
with conflicting values shall
receive documented conflict
handling.

### 14.30 Representative Conditional Offer Update

```sql
UPDATE offers
SET
    price = :price,
    shipping_cost = :shipping_cost,
    availability_status = :availability_status,
    observed_at = :observed_at,
    verification_status = 'unverified',
    verified_at = NULL,
    updated_at = CURRENT_TIMESTAMP
WHERE id = :offer_id
  AND observed_at < :observed_at
RETURNING id;
```

The example represents an
update of a newer commercial
observation.

It resets verification state
because observed commercial
facts have changed.

The application shall separately
handle:

- Missing offer records.
- Equivalent repeated observations.
- Older observations.
- Equal-timestamp conflicts.
- Authorized data corrections.

A zero-row update shall not
automatically be interpreted
as a database failure.

### 14.31 Offer Upsert Strategy

Offer creation and update
shall use the documented
listing identity policy.

The existing external listing
partial unique index shall
protect duplicate known
listing identities.

Representative conflict target:

```sql
ON CONFLICT (
    merchant_id,
    data_source_id,
    external_offer_id
)
WHERE external_offer_id IS NOT NULL
```

The actual upsert operation
shall preserve:

- Variant identity.
- Merchant identity.
- Provenance.
- Observation ordering.
- Demo classification.
- Verification consistency.

An incoming listing that
references a different product
variant shall receive controlled
identity conflict handling.

It shall not silently transfer
existing offers to unrelated
product configurations.

### 14.32 Lost Update Prevention

A lost update occurs when
a concurrent write unintentionally
overwrites another accepted
change.

The application shall use
appropriate mechanisms including:

- Row-level locks.
- Conditional update predicates.
- Explicit update field ownership.
- Optimistic concurrency control.
- Reviewed conflict resolution.

The initial schema does not
contain a dedicated integer
version column.

A future version counter
may be introduced if required
for robust optimistic locking.

The updated_at timestamp
shall not automatically be
considered a reliable version
counter without an explicit
uniqueness and precision policy.

### 14.33 Embedding Generation Transaction Boundaries

Embedding generation shall
separate local database
operations from external
provider calls.

```mermaid
sequenceDiagram
    participant S as Search Service
    participant DB as PostgreSQL
    participant E as Embedding Provider

    S->>DB: Begin short transaction
    S->>DB: Read source and reserve identity
    S->>DB: Commit reservation

    S->>E: Request embedding
    E-->>S: Embedding response

    S->>DB: Begin completion transaction
    S->>DB: Lock and revalidate current source

    alt Source and claim remain eligible
        S->>DB: Persist ready embedding
        S->>DB: Commit
    else Source or claim is outdated
        S->>DB: Discard or classify stale result
        S->>DB: Commit controlled state
    end
```

The database transaction
shall not remain open
during the external
embedding provider request.

### 14.34 Embedding Reservation Consistency

The composite embedding
identity shall prevent
duplicate persistent records.

A generation reservation
shall identify the relevant
variant, source content,
model, and configuration.

The generation process
shall distinguish:

- Newly reserved identity.
- Existing ready representation.
- Existing pending work.
- Failed representation eligible for retry.
- Obsolete representation.

A pending record alone
shall not be treated as
a complete durable worker
ownership mechanism.

A robust worker claim,
lease, and fencing mechanism
may require future technical
storage.

### 14.35 Embedding Completion Consistency

Before an embedding becomes
ready, the completion
operation shall verify:

- The expected variant exists.
- The current canonical content
  matches the reserved hash.
- The model configuration remains
  compatible.
- The operation still owns or
  is authorized to complete
  the generation attempt.
- The returned vector is valid.

Completion shall use the
same source coordination
protocol as catalog updates.

An outdated provider response
shall not overwrite the
current eligible representation.

### 14.36 Derived Data Invalidation

Relevant catalog changes
shall invalidate affected
derived search representations.

The authoritative source
update and required stale
classification shall be
committed consistently.

The application shall not
allow an embedding to
remain publicly eligible
after its known source
content becomes outdated.

Reconciliation shall provide
additional protection against
missed invalidation or
interrupted regeneration.

### 14.37 Lock Acquisition Order

Operations requiring multiple
locks shall use a documented
global acquisition order.

Proposed initial order:

1. Catalog governance advisory lock,
   when required.
2. Relevant category or brand records.
3. Relevant data source records.
4. Relevant product records.
5. Relevant product variant records.
6. Relevant merchant records.
7. Relevant offer records.
8. Relevant embedding records.

Records of the same type
shall be locked in a
deterministic identifier order.

This sequence is a proposed
coordination protocol.

Implementation shall also
account for implicit PostgreSQL
locks caused by foreign keys,
unique constraints, and
database writes.

No operation shall acquire
an earlier lock after holding
a later conflicting lock
without explicit review.

### 14.38 Deadlock Prevention

A deadlock occurs when
transactions wait on locks
held by one another.

The application shall reduce
deadlock risk through:

- Consistent lock ordering.
- Short transaction duration.
- Bounded batch sizes.
- Limited lock scope.
- Controlled write paths.
- Avoidance of external calls
  within transactions.

Deadlocks may still occur.

The application shall support
controlled recovery.

### 14.39 Database Failure Classification

| SQLSTATE | Condition | Proposed Handling |
|---|---|---|
| 23502 | Not-null violation | Validation or internal error classification. |
| 23503 | Foreign key violation | Reference or lifecycle conflict handling. |
| 23505 | Unique violation | Duplicate identity or idempotency handling. |
| 23514 | Check violation | Data validation handling. |
| 40001 | Serialization failure | Bounded full transaction retry. |
| 40P01 | Deadlock detected | Bounded full transaction retry. |
| 55P03 | Lock not available | Operation-specific timeout or retry handling. |
| 57014 | Query canceled | Controlled timeout or cancellation handling. |

Retry behavior shall depend
on operation semantics and
failure classification.

Integrity violations shall
not receive unrestricted
automatic retries.

### 14.40 Transaction Retry Strategy

Retryable transaction failures
may receive bounded retries.

Proposed initial policy:

| Parameter | Candidate Value |
|---|---|
| Maximum attempts | 3 total attempts |
| Initial backoff | 50 milliseconds |
| Backoff strategy | Exponential with jitter |
| Maximum backoff | 500 milliseconds |
| Retryable SQLSTATE | 40001 and 40P01 |
| Retry scope | Complete business transaction |

The values are initial
implementation candidates.

Retries shall remain within
the overall request deadline.

### 14.41 Representative Retry Logic

```python
import asyncio
import random

from sqlalchemy.exc import DBAPIError


RETRYABLE_STATES = {"40001", "40P01"}


async def execute_with_retry(
    session_factory,
    operation,
    max_attempts: int = 3,
):
    for attempt in range(max_attempts):
        try:
            async with session_factory.begin() as session:
                result = await operation(session)

            return result

        except DBAPIError as exc:
            original = exc.orig

            sqlstate = (
                getattr(original, "sqlstate", None)
                or getattr(original, "pgcode", None)
            )

            if sqlstate not in RETRYABLE_STATES:
                raise

            if attempt == max_attempts - 1:
                raise

            delay = min(
                0.5,
                0.05 * (2 ** attempt),
            )

            await asyncio.sleep(
                delay + random.uniform(0, 0.025)
            )
```

The operation shall be safe
to re-execute from its
beginning.

The returned result shall
be materialized into an
appropriate response value
before session closure.

Driver-specific SQLSTATE
extraction shall be verified
during implementation.

External non-idempotent side
effects shall not be
placed inside the retried
transaction operation.

### 14.42 Transaction Timeouts

The application shall define
bounded database operation
timeouts.

Potential controls include:

- Connection acquisition timeout.
- Statement timeout.
- Lock timeout.
- Idle transaction timeout.
- Overall request deadline.

Timeout values shall be
aligned with application
and deployment requirements.

A lock timeout shall not
automatically permit an
operation to bypass the
required consistency protocol.

### 14.43 Representative Transaction-Local Timeouts

```sql
SET LOCAL lock_timeout = '2s';

SET LOCAL statement_timeout = '5s';
```

The values are illustrative
initial candidates.

Actual values shall depend
on the operation and
request latency budget.

Transaction-local settings
shall reduce unintended
configuration leakage across
pooled connections.

### 14.44 SQLAlchemy Unit of Work

The initial backend shall
use SQLAlchemy session-based
transaction management.

A Unit of Work abstraction
may coordinate repository
operations within one
transaction boundary.

The abstraction shall
support:

- Session acquisition.
- Transaction start.
- Repository participation.
- Constraint validation.
- Commit.
- Rollback.
- Resource cleanup.

The abstraction shall not
introduce unnecessary framework
complexity.

### 14.45 SQLAlchemy Session Factory

Representative asynchronous
configuration:

```python
from sqlalchemy.ext.asyncio import (
    async_sessionmaker,
    create_async_engine,
)


engine = create_async_engine(
    DATABASE_URL,
    isolation_level="READ COMMITTED",
    pool_pre_ping=True,
)

SessionFactory = async_sessionmaker(
    bind=engine,
    expire_on_commit=False,
)
```

The database URL shall
come from approved
configuration or secret
management.

The example assumes the
selected PostgreSQL asynchronous
driver is installed.

Connection pool limits and
timeouts shall be finalized
according to the deployment
resource budget.

### 14.46 Representative Transaction Context

```python
async def create_product_with_variant(command):
    async with SessionFactory.begin() as session:
        product = await product_repository.create(
            session,
            command.product,
        )

        await session.flush()

        await variant_repository.create(
            session,
            product.id,
            command.variant,
        )

        await session.flush()

        result = {
            "id": product.id,
            "status": product.status,
        }

    return result
```

The transaction context
shall commit when the
operation completes successfully.

Exceptions shall trigger
rollback and session cleanup.

Repository methods shall
not independently commit
the transaction.

The example assumes the
repositories and command
validation are implemented.

### 14.47 Session Concurrency Policy

SQLAlchemy sessions shall
not be shared across
uncontrolled concurrent
execution contexts.

The initial asynchronous
backend shall use a
separate AsyncSession for
each independent concurrent
transaction.

Concurrent tasks shall
not execute independent
database operations through
one shared AsyncSession.

A business transaction
requiring shared atomicity
shall coordinate its database
operations through the
same controlled session
without unsafe parallel use.

### 14.48 Flush and Commit Separation

Flush transfers pending ORM
changes to the database
within the current transaction.

Commit completes the
transaction.

A successful flush does
not guarantee successful
commit.

The application shall
not report a business
operation as committed
merely because flush
completed successfully.

Failures shall receive
appropriate rollback behavior.

### 14.49 Savepoint Strategy

Savepoints may support
controlled partial rollback
within a larger transaction.

Representative SQLAlchemy
operation:

```python
async with session.begin_nested():
    await process_optional_record(session)
```

Savepoints shall be used
only when partial failure
is permitted by the
business operation.

A savepoint shall not
be used to commit an
otherwise invalid aggregate.

The implementation shall
account for SQLAlchemy
flush behavior when starting
nested transactions.

### 14.50 Batch Operation Strategy

Large database operations
shall use controlled batch
sizes.

Examples include:

- Synthetic catalog seed imports.
- Product identifier reconciliation.
- Embedding regeneration.
- Attribute schema migration.
- Derived data cleanup.

Batch boundaries shall
consider:

- Transaction duration.
- Lock contention.
- Memory consumption.
- Retry costs.
- Referential dependencies.
- Partial progress recovery.

The application shall
not assume that a partially
completed multi-batch process
has global transaction atomicity.

### 14.51 Timestamp Maintenance Strategy

The proposed initial
updated_at maintenance
strategy uses controlled
application persistence
operations.

Every applicable modification
shall update the timestamp
within the same transaction.

Database-side triggers may
be introduced if multiple
write paths make application
maintenance unreliable.

Timestamp values shall
not be independently
treated as concurrency
version counters.

The application shall
preserve the finite timestamp
and ordering constraints
defined in Section 9.

### 14.52 External Side Effect Boundaries

PostgreSQL transactions
cannot automatically roll
back completed external
provider operations.

Examples include:

- Embedding API requests.
- External notifications.
- Third-party integration calls.

The application shall
distinguish local atomicity
from distributed consistency.

Future durable external
side effects may require:

- Transactional outbox.
- Idempotency records.
- Durable job coordination.
- Compensation mechanisms.

Such technical storage
shall receive explicit
architecture review.

### 14.53 Transactional Outbox Candidate

The transactional outbox
pattern may support reliable
delivery of future asynchronous
business events.

Conceptual workflow:

```mermaid
flowchart TD
    Service["Business Service"]
    Transaction["Local Database Transaction"]
    Business["Authoritative Business Record"]
    Outbox["Outbox Event Record"]
    Worker["Event Delivery Worker"]
    External["External Service"]

    Service --> Transaction

    Transaction --> Business
    Transaction --> Outbox

    Outbox --> Worker
    Worker --> External
```

The outbox pattern shall
remain a future technical
design candidate.

An outbox table is not
included in the existing
ten MVP business tables.

The pattern shall not
be claimed to guarantee
exactly-once external
delivery.

Consumers shall support
appropriate idempotency.

### 14.54 Commit Outcome Uncertainty

A connection failure during
commit may leave the
application uncertain whether
the database transaction
completed successfully.

The application shall
not automatically assume
every connection failure
means rollback occurred.

Operations with stable
business identities may
reconcile the committed
state before retrying.

Unsafe duplicate side
effects shall be prevented
through operation-specific
recovery policies.

### 14.55 Database Error Exposure

Database errors shall
be translated into
controlled application
responses.

Public errors shall not
expose:

- Raw SQL statements.
- Database credentials.
- Connection strings.
- Internal schema details.
- Unnecessary personal data.

Expected business conflicts
shall receive the documented
API error representation.

Unexpected failures shall
receive controlled server-side
classification and monitoring.

### 14.56 Transaction Observability

The application shall
observe relevant transaction
behavior.

Proposed metrics include:

- Transaction duration.
- Commit counts.
- Rollback counts.
- Integrity violation counts.
- Lock wait duration.
- Deadlock counts.
- Serialization failure counts.
- Retry counts.
- Connection pool utilization.
- Database timeout counts.
- Long-running transaction counts.

Telemetry shall avoid
unnecessary sensitive values
and high-cardinality identifiers.

### 14.57 Data Integrity Testing

Database-specific transaction
tests shall use PostgreSQL.

Tests shall verify behavior
across independent database
connections.

Sequential tests alone
shall not be considered
sufficient evidence of
concurrency safety.

Concurrency tests shall
coordinate transaction
interleaving through
controlled synchronization
mechanisms.

### 14.58 Transaction Test Inventory

| ID | Test Scenario | Expected Result |
|---|---|---|
| TX-T001 | Create product and valid initial variant. | Both records committed. |
| TX-T002 | Fail initial variant insertion during aggregate creation. | Entire aggregate transaction rolled back. |
| TX-T003 | Violate foreign key during business operation. | Invalid operation rejected. |
| TX-T004 | Provision same external identity repeatedly. | One local user identity. |
| TX-T005 | Provision same identity concurrently. | No duplicate user records. |
| TX-T006 | Provision an existing disabled identity. | Account remains disabled. |
| TX-T007 | Encounter conflicting email identity. | Controlled conflict handling. |
| TX-T008 | Publish product with eligible variants. | Publication succeeds. |
| TX-T009 | Publish product without eligible variants. | Rejected. |
| TX-T010 | Concurrently deactivate the final two variants. | Publication invariant preserved. |
| TX-T011 | Concurrently publish and deactivate a variant. | Consistent final product state. |
| TX-T012 | Archive product while related offers exist. | Dependent records preserved. |
| TX-T013 | Create concurrent category hierarchy cycle. | Invalid cycle prevented. |
| TX-T014 | Update category schema during product publication. | Consistent schema and publication state. |
| TX-T015 | Reject source during dependent publication. | Applicable eligibility rules preserved. |
| TX-T016 | Deactivate merchant during offer retrieval. | Retrieval follows documented visibility policy. |
| TX-T017 | Update offer with newer observation. | Newer commercial facts retained. |
| TX-T018 | Update offer with older observation. | Newer existing observation preserved. |
| TX-T019 | Receive equivalent repeated offer observation. | No unintended duplicate effect. |
| TX-T020 | Receive conflicting equal-timestamp observations. | Conflict policy applied. |
| TX-T021 | Concurrently create same known listing. | Listing uniqueness preserved. |
| TX-T022 | Change commercial facts of verified offer. | Verification invalidated or refreshed consistently. |
| TX-T023 | Encounter serialization failure. | Bounded full transaction retry. |
| TX-T024 | Encounter database deadlock. | Controlled rollback and retry. |
| TX-T025 | Exceed lock timeout. | Controlled operation failure. |
| TX-T026 | Fail ORM flush. | Failed transaction rolled back. |
| TX-T027 | Fail commit after successful flush. | No premature success response. |
| TX-T028 | Reserve same embedding identity concurrently. | No duplicate embedding records. |
| TX-T029 | Modify source during embedding generation. | Outdated result excluded. |
| TX-T030 | Fail external embedding request. | Local transaction is not held during failure. |
| TX-T031 | Update embedding-relevant catalog fields. | Source change and invalidation remain consistent. |
| TX-T032 | Fail optional savepoint operation. | Outer transaction remains valid where permitted. |
| TX-T033 | Exceed configured retry limit. | Controlled final failure. |
| TX-T034 | Encounter uncertain commit outcome. | Reconciliation policy applied where available. |
| TX-T035 | Inspect sessions after request completion. | No leaked active transaction or connection. |

These scenarios represent
planned implementation and
integration tests.

They have not yet been
executed.

### 14.59 Requirements Traceability

| Transaction Design Area | Related Requirements |
|---|---|
| Local account provisioning | FR-001, FR-002 |
| Authorization | FR-003, FR-031 |
| Catalog modification | FR-005, FR-006 |
| Product lifecycle integrity | BR-007, BR-010, BR-011 |
| Offer comparison integrity | FR-012, FR-015 |
| Commercial consistency | BR-014 through BR-023 |
| Semantic embedding consistency | FR-010, DEP-009 |
| Grounded AI retrieval | FR-018, FR-020 |
| Public catalog eligibility | BR-024 |
| Data licensing governance | BR-052, BR-053 |

Exact requirement references
shall be verified against
the approved SRS during
final database design review.

### 14.60 Transaction Design Decisions

| Design Area | Proposed Selection |
|---|---|
| Transaction ownership | Application service layer |
| Default isolation | READ COMMITTED |
| Complex invariant protection | Explicit synchronization protocols |
| Product lifecycle locking | Parent product row lock |
| Shared catalog governance | Transaction-level advisory lock |
| Category cycle protection | Serialized recursive validation |
| Offer update ordering | Conditional observation timestamp update |
| User provisioning | Composite identity uniqueness |
| Embedding generation | Separate reservation and completion transactions |
| External provider calls | Outside database transactions |
| Deadlock recovery | Bounded full transaction retry |
| Session concurrency | AsyncSession per independent transaction |
| Timestamp maintenance | Controlled application writes |
| Future durable event delivery | Transactional outbox candidate |

### 14.61 Open Transaction Decisions

| Decision | Resolution Stage |
|---|---|
| Final asynchronous database driver | Backend infrastructure setup |
| Connection pool configuration | Deployment and infrastructure design |
| Exact lock timeout values | Integration and performance testing |
| Advisory lock granularity | Catalog concurrency benchmark |
| Large schema update workflow | Catalog administration implementation |
| Offer equal-timestamp conflict policy | Offers Module implementation |
| Durable worker claim and fencing | Semantic generation implementation |
| General API idempotency keys | Future API architecture review |
| Optimistic version counters | Workload-driven schema review |
| Transactional outbox | Future asynchronous processing design |
| Commit uncertainty reconciliation | Operation-specific implementation |

### 14.62 Transaction Review Checklist

- [ ] Business transaction boundaries are defined.
- [ ] Repository commit behavior is controlled.
- [ ] Isolation strategy is documented.
- [ ] Product publication invariants are protected.
- [ ] Category hierarchy changes are coordinated.
- [ ] Schema changes preserve variant eligibility.
- [ ] Offer updates preserve observation ordering.
- [ ] User provisioning is idempotent.
- [ ] External provider calls occur outside transactions.
- [ ] Embedding completion revalidates source content.
- [ ] Lock acquisition order is documented.
- [ ] Deadlock and serialization recovery are defined.
- [ ] Retry behavior is bounded.
- [ ] Session concurrency restrictions are documented.
- [ ] Commit uncertainty is acknowledged.
- [ ] Transaction integration tests are defined.

### 14.63 References

- PostgreSQL Transaction Isolation:
  https://www.postgresql.org/docs/current/transaction-iso.html

- PostgreSQL Explicit Locking:
  https://www.postgresql.org/docs/current/explicit-locking.html

- PostgreSQL INSERT and ON CONFLICT:
  https://www.postgresql.org/docs/current/sql-insert.html

- PostgreSQL Error Codes:
  https://www.postgresql.org/docs/current/errcodes-appendix.html

- SQLAlchemy Transaction Management:
  https://docs.sqlalchemy.org/en/20/orm/session_transaction.html

- SQLAlchemy Asynchronous I/O:
  https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html

### 14.64 Transaction Strategy Summary

The SmartShop AI transaction
architecture shall combine
database-level integrity,
application-owned transaction
boundaries, explicit locking,
and controlled recovery.

Concurrent catalog and commercial
operations shall preserve
documented business invariants.

External AI and embedding
provider operations shall remain
outside long-running database
transactions.

The transaction strategy remains
subject to implementation,
PostgreSQL concurrency testing,
and operational performance
verification.

---

## 15. Database Security

### 15.1 Overview

SmartShop AI shall protect database
resources through layered security,
restricted database privileges,
controlled authentication, encrypted
communication, and secure operational
procedures.

Database security shall complement
the application security architecture
defined in the System Design Document.

The database shall not be directly
accessible to ordinary application
users or external AI models.

### 15.2 Database Security Objectives

| ID | Objective |
|---|---|
| SEC-DB-OBJ-001 | Prevent unauthorized database access. |
| SEC-DB-OBJ-002 | Enforce least-privilege database permissions. |
| SEC-DB-OBJ-003 | Separate runtime and migration privileges. |
| SEC-DB-OBJ-004 | Prevent SQL injection. |
| SEC-DB-OBJ-005 | Protect personal information. |
| SEC-DB-OBJ-006 | Protect database credentials. |
| SEC-DB-OBJ-007 | Encrypt production database communication. |
| SEC-DB-OBJ-008 | Protect stored data and backups. |
| SEC-DB-OBJ-009 | Preserve data provenance and integrity. |
| SEC-DB-OBJ-010 | Restrict external AI access. |
| SEC-DB-OBJ-011 | Support security monitoring. |
| SEC-DB-OBJ-012 | Support controlled recovery and incident response. |

### 15.3 Database Security Principles

The database architecture shall apply:

- Defense in depth.
- Principle of least privilege.
- Separation of duties.
- Secure configuration defaults.
- Data minimization.
- Explicit authorization.
- Environment isolation.
- Controlled secret management.
- Auditable privileged operations.

No single security mechanism
shall be assumed to provide
complete application protection.

### 15.4 Database Security Architecture

```mermaid
flowchart TD
    User["Application User"]
    Web["Next.js BFF"]
    Identity["Keycloak"]
    API["FastAPI Backend"]
    Services["Authorized Application Services"]
    Runtime["Restricted Database Runtime Role"]
    DB["PostgreSQL / Cloud SQL"]
    Migration["Controlled Migration Job"]
    Secrets["Google Cloud Secret Manager"]
    AI["External AI Provider"]

    User --> Web
    Web --> Identity
    Web --> API
    API --> Services
    Services --> Runtime
    Runtime --> DB

    Services --> AI

    Migration --> DB
    Secrets --> API
    Secrets --> Migration
```

The external AI provider shall
not receive direct database
access.

An optional BFF session store
shall use an isolated logical
storage boundary and dedicated
credentials.

### 15.5 Authentication and Authorization Boundaries

The system shall distinguish
the following security layers.

| Layer | Responsibility |
|---|---|
| Keycloak | End-user authentication and identity management. |
| FastAPI | Token validation and application authorization. |
| Application services | Business and resource-level authorization. |
| PostgreSQL | Database authentication and object privileges. |
| Google Cloud IAM | Infrastructure and service identity authorization. |

An application administrator
shall not automatically receive
database administration
privileges.

Cloud infrastructure permissions
shall not automatically grant
unrestricted database object
access.

### 15.6 Database Role Inventory

The proposed database roles are:

| Role | Responsibility | Login Policy |
|---|---|---|
| smartshop_owner | Own application database objects. | NOLOGIN |
| smartshop_migrator | Execute controlled schema migrations. | Restricted deployment identity |
| smartshop_app | Execute application runtime queries. | Restricted service identity |
| smartshop_readonly | Perform approved read-only investigations. | Restricted technical identity |
| smartshop_seed | Execute approved seed operations. | Restricted job identity |
| smartshop_session | Access isolated BFF session storage. | Conditional service identity |
| smartshop_keycloak | Access isolated Keycloak storage. | Dedicated identity if PostgreSQL is used |

These names represent logical
role definitions.

Actual production login
identities may differ when
Cloud SQL IAM authentication
is used.

### 15.7 Database Object Ownership

Application database objects
shall be owned by a dedicated
ownership role.

The runtime application role
shall not own business tables.

The ownership role shall
normally use NOLOGIN.

Migration identities may
assume the ownership role
through an explicitly approved
role membership configuration.

Runtime identities shall not
be members of the ownership
role.

### 15.8 Runtime Application Role

The smartshop_app role shall
receive only the privileges
required by implemented
application operations.

The runtime role shall not
receive:

- SUPERUSER privileges.
- CREATEROLE privileges.
- CREATEDB privileges.
- BYPASSRLS privileges.
- Unrestricted schema creation.
- Unrestricted table ownership.
- Unrestricted TRUNCATE privileges.
- Migration role membership.

Physical deletion privileges
shall be granted only where
required by approved business
or derived-data operations.

### 15.9 Migration Role

The migration identity shall
execute reviewed Alembic
migration operations.

Migration privileges shall
remain separate from normal
application runtime privileges.

The migration identity may
assume smartshop_owner
during authorized migration
execution.

The role shall not require
unrestricted PostgreSQL
superuser access.

Extension administration and
infrastructure provisioning
shall use separate approved
privileged operations where
necessary.

### 15.10 Read-Only Role

The smartshop_readonly role
shall support approved
technical investigations.

Read-only access shall be
restricted to explicitly
approved tables or views.

Personal identity records
and confidential licensing
information shall not be
included automatically.

Read-only access shall not
be interpreted as unrestricted
permission to export data.

### 15.11 Seed Data Role

The seed identity shall
execute approved development,
test, demonstration, or
reference-data operations.

The role shall not receive
unrestricted schema
administration privileges.

Seed operations shall not
modify ordinary user identity
records.

Production reference-data
seeding shall require explicit
deployment authorization.

### 15.12 Session Storage Isolation

If PostgreSQL is selected
for server-side BFF session
storage, it shall use:

- A dedicated logical storage boundary.
- Dedicated database credentials.
- Restricted session operations.
- Controlled session expiration.
- Appropriate token protection.
- Explicit retention policies.

The session role shall not
receive unrestricted access
to core business tables.

Session storage remains a
technical infrastructure
decision and is excluded
from the ten MVP business
entities.

### 15.13 Keycloak Database Isolation

Keycloak shall maintain its
own identity storage boundary.

The SmartShop AI runtime
role shall not directly
access Keycloak internal
database tables.

Keycloak shall not receive
unrestricted access to the
SmartShop AI business schema.

When a shared PostgreSQL
instance is used, separate
databases and dedicated roles
shall provide logical isolation.

The final Keycloak hosting
architecture remains subject
to deployment review.

### 15.14 Database Privilege Inventory

| Privilege | Runtime | Migration Owner Context | Read-only |
|---|---|---|---|
| CONNECT | Required | Required | Required |
| Schema USAGE | Required | Required | Required |
| SELECT | Approved tables | Allowed | Approved objects |
| INSERT | Approved tables | Allowed | Denied |
| UPDATE | Approved tables | Allowed | Denied |
| DELETE | Selected operations | Allowed | Denied |
| CREATE TABLE | Denied | Allowed | Denied |
| ALTER TABLE | Denied | Allowed | Denied |
| DROP TABLE | Denied | Allowed | Denied |
| TRUNCATE | Denied | Allowed | Denied |
| CREATE ROLE | Denied | Denied | Denied |
| SUPERUSER | Denied | Denied | Denied |

The privilege inventory
represents a logical access
policy.

Effective privileges shall
be verified after database
provisioning and migrations.

### 15.15 Representative Role Provisioning

The following example illustrates
the proposed logical role
separation.

```sql
CREATE ROLE smartshop_owner NOLOGIN;

CREATE ROLE smartshop_app
    NOLOGIN
    NOSUPERUSER
    NOCREATEDB
    NOCREATEROLE
    NOBYPASSRLS;

CREATE ROLE smartshop_readonly NOLOGIN;

CREATE ROLE smartshop_migrator
    NOLOGIN
    NOINHERIT;

GRANT smartshop_owner
TO smartshop_migrator;
```

The example defines group roles
rather than production login
credentials.

Actual login identities and
role memberships shall be
provisioned through controlled
environment configuration.

The migration identity shall
explicitly assume the approved
ownership role when required.

Cloud SQL restrictions and
PostgreSQL role membership
semantics shall be verified
against the selected version.

### 15.16 Public Schema Security

The initial physical schema
may use the PostgreSQL
public schema as defined
in Section 6.

Untrusted roles shall not
receive schema creation
privileges.

Representative hardening:

```sql
REVOKE CREATE
ON SCHEMA public
FROM PUBLIC;

GRANT USAGE
ON SCHEMA public
TO smartshop_app;
```

The implementation shall
verify effective schema
ownership and creation
permissions.

The migration owner shall
receive the creation
permissions necessary for
approved migrations.

Default search paths shall
contain only trusted schemas.

### 15.17 Representative Runtime Grants

Representative catalog privileges:

```sql
GRANT SELECT, INSERT, UPDATE
ON TABLE
    public.categories,
    public.brands,
    public.products,
    public.product_variants
TO smartshop_app;
```

Representative commercial privileges:

```sql
GRANT SELECT, INSERT, UPDATE
ON TABLE
    public.merchants,
    public.offers,
    public.data_sources
TO smartshop_app;
```

Representative derived-data
privileges:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLE public.product_embeddings
TO smartshop_app;
```

These statements represent
illustrative privilege subsets.

The complete privilege
manifest shall account for
all implemented tables and
authorized operations.

Application authorization
shall remain necessary even
when the database runtime
role can perform an operation.

### 15.18 Default Privilege Strategy

New database objects shall
receive controlled privileges.

The application shall not
automatically grant write
access to every future table.

Default privileges may be
configured for the applicable
object-creating role.

Representative hardening
for future functions:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE smartshop_owner
REVOKE EXECUTE ON FUNCTIONS
FROM PUBLIC;
```

The statement applies to
future objects created by
the specified role.

Existing object privileges
shall receive separate review.

Migration operations shall
grant required privileges
explicitly when introducing
new application objects.

### 15.19 Effective Privilege Verification

The implementation shall
verify actual effective
privileges rather than
only declared grants.

Verification shall consider:

- Role memberships.
- Inherited permissions.
- Object ownership.
- PUBLIC privileges.
- Schema privileges.
- Table privileges.
- Function execution privileges.
- Database connection privileges.

Representative diagnostic:

```sql
SELECT
    has_table_privilege(
        'smartshop_app',
        'public.products',
        'SELECT'
    ) AS can_read_products,

    has_table_privilege(
        'smartshop_app',
        'public.products',
        'TRUNCATE'
    ) AS can_truncate_products;
```

The expected runtime result
is permitted product retrieval
and denied unrestricted
truncation.

### 15.20 Network Access Strategy

Production database access
shall be restricted to
authorized application and
operational identities.

The proposed production
architecture uses Cloud SQL
with controlled connectivity.

Private database connectivity
shall be preferred where
compatible with the deployment
architecture.

The database shall not
receive unrestricted public
internet exposure.

Local Docker database access
shall remain restricted to
the intended development
environment.

### 15.21 Cloud SQL Authentication

Production database access
may use:

- Cloud SQL IAM database authentication.
- Restricted database credentials
  managed through Secret Manager.

Automatic IAM database
authentication through a
supported Cloud SQL connector
is the preferred candidate.

The selected connector and
driver shall be verified
for asynchronous SQLAlchemy
compatibility.

IAM authentication shall
not replace PostgreSQL
object-level privilege
configuration.

### 15.22 Encryption in Transit

Production communication
shall use appropriate
encrypted transport.

HTTP-based application
communication shall use HTTPS.

PostgreSQL network traffic
shall use verified TLS or
an approved encrypted
Cloud SQL connection mechanism.

Direct database connections
shall validate the server
identity according to the
selected TLS configuration.

Certificate verification
shall not be disabled
merely to resolve deployment
configuration problems.

### 15.23 Encryption at Rest

Production database storage
and backups shall use the
approved cloud encryption
mechanisms.

Cloud SQL managed encryption
shall provide the initial
storage protection baseline.

Customer-managed encryption
keys may be evaluated when
specific requirements justify
additional key management.

Encryption at rest shall
not replace access control,
data minimization, or
credential security.

### 15.24 Database Credential Management

Production database credentials
shall not be stored in:

- Git repositories.
- Source code.
- Docker images.
- Public documentation.
- Frontend JavaScript.
- Unrestricted CI logs.
- Public configuration files.

Google Cloud Secret Manager
shall support applicable
production secret storage.

Service identities shall
receive access only to
their required secrets.

Where IAM database
authentication is used,
unnecessary long-lived
database passwords shall
be avoided.

### 15.25 Local Development Secrets

Local development may use
an ignored environment file
containing disposable local
credentials.

The repository shall provide:

    .env.example

The example file shall
contain placeholders rather
than real credentials.

Representative configuration:

```dotenv
DATABASE_URL=postgresql+asyncpg://USER:PASSWORD@HOST:5432/DATABASE
```

The actual driver and
connection configuration
shall follow the approved
backend infrastructure
decision.

Development credentials shall
not be reused in production.

### 15.26 Environment Isolation

| Environment | Database Policy |
|---|---|
| Local development | Disposable local database and local credentials. |
| Integration testing | Isolated PostgreSQL test database. |
| CI | Ephemeral database with synthetic fixtures. |
| Staging | Separate controlled database and credentials. |
| Production | Restricted managed database and dedicated identities. |

Production databases shall
not be used for automated
destructive tests.

Production personal data
shall not be copied into
development or CI without
an explicitly approved
data protection process.

### 15.27 SQL Injection Prevention

All untrusted input shall
be handled through controlled
query construction.

The backend shall use:

- SQLAlchemy query expressions.
- Bound query parameters.
- Typed input validation.
- Approved field mappings.
- Approved operator mappings.

Raw user input shall not
be concatenated into
executable SQL statements.

Database privileges shall
provide an additional
protection layer but shall
not replace secure query
construction.

### 15.28 Representative Parameterized Query

```python
from sqlalchemy import text


statement = text(
    """
    SELECT id, name, slug
    FROM products
    WHERE category_id = :category_id
      AND status = 'published'
    LIMIT :page_size
    """
)

result = await session.execute(
    statement,
    {
        "category_id": category_id,
        "page_size": page_size,
    },
)
```

The input values shall
receive appropriate type
and resource-limit validation.

SQL identifiers and arbitrary
query expressions shall not
be accepted directly from
untrusted requests.

### 15.29 Dynamic Query Security

Dynamic search and ranking
queries shall use approved
query building components.

The implementation shall
allowlist:

- Sortable fields.
- Sort directions.
- Filter attributes.
- Filter operators.
- Supported ranking criteria.

Bound parameters protect
data values.

Dynamic SQL identifiers
shall be resolved through
trusted application mappings
rather than unrestricted
string interpolation.

### 15.30 Application Authorization

Database roles shall not
replace end-user authorization.

Every protected write
operation shall verify the
authenticated application's
user identity and applicable
permissions.

Administrative operations
shall require authorized
application roles.

Disabled local users shall
not receive protected
access even when an
otherwise valid identity
token is presented.

### 15.31 Row-Level Security Strategy

PostgreSQL Row-Level Security
may provide additional
record-level isolation.

The initial single-platform
catalog architecture shall
use application-level
authorization as its primary
business authorization mechanism.

RLS shall not be introduced
without a documented access
model and testing strategy.

Future vendor-specific
records may justify RLS
evaluation.

Any future RLS design
shall account for:

- Table ownership.
- BYPASSRLS privileges.
- FORCE ROW LEVEL SECURITY.
- Connection pooling.
- Trusted request identity.
- Policy evaluation.
- Cross-tenant access testing.

### 15.32 Data Classification

The classification model
defined in Section 7
shall remain applicable.

| Classification | Database Security Treatment |
|---|---|
| PUB | Controlled public API exposure after eligibility validation. |
| INT | Restricted application and operational access. |
| CONF | Explicitly authorized access and controlled logging. |
| PII | Restricted access, minimization, retention and privacy handling. |

Public product information
shall not require public
database access.

### 15.33 Personal Information Protection

Personal information in
the users entity may
include:

- Internal user identifier.
- External identity subject.
- Email address.
- Display name.
- Associated account metadata.

The application shall collect
only necessary identity
information.

Personal information shall
not be included in unrestricted
catalog responses, seed
datasets, or embedding
source content.

Privacy obligations shall
be reviewed according to
the applicable jurisdiction
and processing activities.

### 15.34 Identity Credential Boundaries

The users entity shall
not store:

- User passwords.
- Password recovery secrets.
- Raw Keycloak credentials.
- Unnecessary authentication tokens.

Authentication credentials
shall remain within the
approved identity architecture.

Any server-side session
tokens shall remain in
the isolated session
storage boundary if
persistent token storage
is required.

### 15.35 Data Retention and Deletion

Data retention shall reflect
business, security, and
applicable privacy
requirements.

The application shall
distinguish:

- Product archival.
- Commercial record retention.
- Account disablement.
- Personal information deletion.
- Derived embedding cleanup.
- Session expiration.
- Backup retention.

Account disablement shall
not automatically satisfy
a personal data deletion
requirement.

Exact retention periods
shall be documented before
production operation.

### 15.36 AI Database Access Boundary

External AI models shall
not receive database
credentials or unrestricted
SQL execution capabilities.

The AI assistant shall
access business information
through approved tools.

Tool operations shall
enforce:

- Input validation.
- Application authorization.
- Approved query patterns.
- Mandatory user filters.
- Public data eligibility.
- Response size limits.
- Grounded evidence retrieval.

Model-generated SQL shall
not be executed directly.

### 15.37 Embedding Data Protection

Embedding generation shall
use only approved source
content.

The provider adapter shall
exclude unnecessary personal,
confidential, and security
information.

Vectors shall be treated
as controlled derived
application data rather
than inherently anonymous
information.

External provider processing
and retention terms shall
receive appropriate review.

### 15.38 Data Source Governance

Source licensing and
approval metadata shall
remain protected according
to its classification.

The application shall
prevent unapproved data
from becoming eligible
public product evidence.

Changes to source approval
shall require authorized
operations.

Source metadata shall
not contain provider
passwords or API secrets.

### 15.39 Database Logging Security

Operational database and
application logs shall
avoid unnecessary exposure
of sensitive information.

The following shall not
be logged without explicit
security justification:

- Database passwords.
- Access tokens.
- Full connection strings.
- Personal identity details.
- Unrestricted SQL parameters.
- Confidential licensing information.

SQLAlchemy verbose SQL
logging shall be restricted
in production.

Error monitoring shall use
controlled diagnostic
representations.

### 15.40 Database Audit Strategy

The initial application shall
support security-relevant
operational event monitoring.

Potential events include:

- Database authentication failures.
- Unauthorized database operations.
- Privileged migration execution.
- Administrative business modifications.
- Source approval changes.
- Database configuration changes.

Infrastructure audit logs
and application event logs
shall serve distinct
responsibilities.

A dedicated audit_logs
business table remains a
post-MVP extension.

The MVP shall not claim
complete persistent audit
coverage without implementation
and verification.

### 15.41 Backup Security

Database backups shall
receive appropriate
protection.

The backup strategy shall
consider:

- Encryption.
- Restricted access.
- Retention periods.
- Recovery objectives.
- Restoration permissions.
- Environment isolation.
- Backup deletion policies.

Backup access shall not
be automatically granted
to ordinary application
runtime identities.

### 15.42 Point-in-Time Recovery

Production PostgreSQL recovery
may use the applicable
Cloud SQL backup and
point-in-time recovery
capabilities.

Recovery configuration
shall be verified against
the selected Cloud SQL
edition and deployment
settings.

Recovery Point Objective
and Recovery Time Objective
shall remain aligned with
the approved SRS and
operational design.

Backup existence shall
not be treated as evidence
of successful restoration.

### 15.43 Restoration Security

Database restoration shall
execute through a controlled
operational process.

Restoration validation
shall include:

- Schema compatibility.
- Database role configuration.
- Secret configuration.
- Network restrictions.
- Data integrity.
- Application compatibility.
- Recovery completeness.

Restored environments shall
not automatically become
publicly accessible.

### 15.44 Database Resource Protection

The application shall
prevent uncontrolled
database resource usage.

Relevant controls include:

- Connection pool limits.
- Query timeouts.
- Lock timeouts.
- Bounded result sizes.
- Bounded search filters.
- JSONB input size limits.
- Controlled vector candidate limits.
- Bounded batch operations.

Security controls shall
complement the performance
and transaction strategies
defined in Sections 12
through 14.

### 15.45 Database Dependency Security

PostgreSQL, database drivers,
SQLAlchemy, Alembic, and
pgvector versions shall
be managed through approved
dependency policies.

The application shall
consider:

- Supported release versions.
- Security updates.
- Extension compatibility.
- Dependency scanning.
- Reproducible deployments.

Extension installation shall
remain a privileged
infrastructure operation.

### 15.46 Security Threat Inventory

| ID | Threat | Principal Mitigation |
|---|---|---|
| SEC-DB-001 | Unauthorized database connection | Restricted network and authentication |
| SEC-DB-002 | Excessive runtime privileges | Least-privilege database roles |
| SEC-DB-003 | Runtime schema modification | Separate migration identity |
| SEC-DB-004 | SQL injection | Parameterized queries and allowlists |
| SEC-DB-005 | Credential exposure | Secret Manager and controlled configuration |
| SEC-DB-006 | Unencrypted database traffic | Verified encrypted transport |
| SEC-DB-007 | Unauthorized personal data access | Restricted grants and application authorization |
| SEC-DB-008 | AI-generated unrestricted database query | Approved tool boundaries |
| SEC-DB-009 | Unauthorized backup access | Restricted backup IAM and encryption |
| SEC-DB-010 | Cross-environment data exposure | Environment isolation |
| SEC-DB-011 | Sensitive information in logs | Logging minimization and redaction |
| SEC-DB-012 | Unapproved commercial data exposure | Source governance |
| SEC-DB-013 | Database resource exhaustion | Timeouts and bounded operations |
| SEC-DB-014 | Compromised migration identity | Restricted deployment access and monitoring |
| SEC-DB-015 | Unauthorized schema object creation | Schema privilege restrictions |
| SEC-DB-016 | Vulnerable database dependencies | Version management and security updates |

### 15.47 Database Security Test Inventory

| ID | Test Scenario | Expected Result |
|---|---|---|
| SEC-DB-T001 | Connect using unauthorized database identity. | Connection denied. |
| SEC-DB-T002 | Read approved product data as runtime role. | Permitted. |
| SEC-DB-T003 | Create table as runtime role. | Denied. |
| SEC-DB-T004 | Drop table as runtime role. | Denied. |
| SEC-DB-T005 | Truncate business table as runtime role. | Denied. |
| SEC-DB-T006 | Assume owner role as runtime identity. | Denied. |
| SEC-DB-T007 | Create database role as runtime identity. | Denied. |
| SEC-DB-T008 | Write business record as read-only identity. | Denied. |
| SEC-DB-T009 | Read restricted identity data as unauthorized read-only role. | Denied. |
| SEC-DB-T010 | Execute approved migration as migration identity. | Permitted. |
| SEC-DB-T011 | Submit SQL injection input through product search. | Input cannot modify query structure. |
| SEC-DB-T012 | Submit unsupported sorting expression. | Rejected. |
| SEC-DB-T013 | Submit unsupported JSONB filter operator. | Rejected. |
| SEC-DB-T014 | Attempt protected access using disabled local account. | Denied. |
| SEC-DB-T015 | Attempt administrative write as ordinary consumer. | Denied. |
| SEC-DB-T016 | Inspect frontend bundle for database credentials. | No credentials exposed. |
| SEC-DB-T017 | Inspect repository for committed production secrets. | No production secrets present. |
| SEC-DB-T018 | Inspect logs after database connection failure. | No credentials exposed. |
| SEC-DB-T019 | Attempt unencrypted production database connection. | Rejected by configured policy. |
| SEC-DB-T020 | Attempt direct database access through AI tool arguments. | Unsupported operation rejected. |
| SEC-DB-T021 | Inspect embedding content for personal information. | Unnecessary PII excluded. |
| SEC-DB-T022 | Retrieve unapproved source data publicly. | Excluded. |
| SEC-DB-T023 | Attempt CI access to production database. | Denied. |
| SEC-DB-T024 | Attempt unauthorized backup restoration. | Denied. |
| SEC-DB-T025 | Perform controlled backup restoration. | Recovery validated. |
| SEC-DB-T026 | Exceed database query resource limits. | Controlled operation failure. |
| SEC-DB-T027 | Create schema object using an untrusted role. | Denied. |
| SEC-DB-T028 | Introduce new table through migration. | Effective privileges match manifest. |
| SEC-DB-T029 | Attempt BFF session access to core business tables. | Denied when session storage exists. |
| SEC-DB-T030 | Attempt SmartShop runtime access to Keycloak tables. | Denied. |

Security tests shall execute
against representative
database roles and deployment
configurations.

Successful application
functional tests shall not
replace security verification.

### 15.48 Requirements Traceability

| Security Design Area | Related Requirements |
|---|---|
| Authentication and identity | FR-001, FR-002 |
| Role-based authorization | FR-003, FR-031 |
| Authorized AI tools | FR-017 |
| Grounded AI evidence | FR-018, FR-020 |
| Protected communication | NFR-009 |
| Resource protection | NFR-008 |
| Data licensing | NFR-045, BR-052, BR-053 |
| Administrative audit capability | FR-032 |

The complete security
requirement mapping shall
be verified against the
approved SRS and SDD
during final review.

### 15.49 Security Design Decisions

| Design Area | Proposed Selection |
|---|---|
| Security architecture | Defense in depth |
| Database permissions | Least privilege |
| Object ownership | Dedicated NOLOGIN owner |
| Runtime and migration access | Separate identities |
| Production authentication | IAM authentication preferred |
| Alternative authentication | Restricted Secret Manager credentials |
| Network access | Restricted private connectivity preferred |
| Transport security | Verified encrypted transport |
| Database namespace | Hardened public schema initially |
| End-user authorization | Keycloak and FastAPI |
| RLS | Deferred until justified |
| AI access | Approved application tools only |
| Personal information | Restricted and minimized |
| Backup protection | Encrypted and restricted |
| Environment credentials | Separate per environment |

### 15.50 Open Security Decisions

| Decision | Resolution Stage |
|---|---|
| Final Cloud SQL connection mechanism | Deployment infrastructure |
| Production IAM login configuration | Infrastructure implementation |
| Complete table privilege manifest | Module implementation |
| Physical deletion permissions | Business service implementation |
| Keycloak database hosting | Identity infrastructure |
| BFF session storage selection | Authentication implementation |
| Exact data retention periods | Operational and privacy review |
| Backup and PITR configuration | Production infrastructure |
| Customer-managed encryption keys | Security architecture review |
| Future vendor RLS policies | Post-MVP vendor architecture |

### 15.51 Database Security Review Checklist

- [ ] Runtime and migration privileges are separated.
- [ ] Business tables have controlled ownership.
- [ ] Runtime roles cannot modify the database schema.
- [ ] Effective role memberships are reviewed.
- [ ] Database network access is restricted.
- [ ] Production traffic uses encrypted transport.
- [ ] Secrets are excluded from version control.
- [ ] Development and production identities are separate.
- [ ] Queries use parameterized values.
- [ ] Dynamic query fields are allowlisted.
- [ ] Personal information is protected.
- [ ] External AI models have no direct database access.
- [ ] Backup permissions are restricted.
- [ ] Logging excludes unnecessary sensitive information.
- [ ] Database security test scenarios are documented.

### 15.52 References

- PostgreSQL Database Roles:
  https://www.postgresql.org/docs/current/user-manag.html

- PostgreSQL Privileges:
  https://www.postgresql.org/docs/current/ddl-priv.html

- PostgreSQL Default Privileges:
  https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html

- PostgreSQL Row Security:
  https://www.postgresql.org/docs/current/ddl-rowsecurity.html

- Cloud SQL IAM Authentication:
  https://cloud.google.com/sql/docs/postgres/iam-authentication

- Google Cloud Secret Manager:
  https://cloud.google.com/secret-manager/docs

- Cloud SQL PostgreSQL Documentation:
  https://cloud.google.com/sql/docs/postgres

### 15.53 Database Security Summary

SmartShop AI shall protect
its database through layered
security, restricted privileges,
controlled identities, secure
query construction, and
environment isolation.

Database runtime access
shall remain separate from
schema administration.

External AI providers and
ordinary application users
shall not receive direct
business database access.

The security architecture
shall remain subject to
implementation, privilege
verification, security testing,
and operational review.

---

## 16. Migration and Seed Data Strategy

### 16.1 Overview

SmartShop AI shall manage
database schema evolution
through version-controlled
database migrations.

Alembic shall provide the
initial migration management
infrastructure.

Database initialization,
schema evolution, reference
data, synthetic catalog data,
and integration test fixtures
shall follow explicitly
defined operational processes.

### 16.2 Migration and Seed Objectives

| ID | Objective |
|---|---|
| MIG-OBJ-001 | Provide reproducible database initialization. |
| MIG-OBJ-002 | Version-control schema changes. |
| MIG-OBJ-003 | Preserve referential integrity during migrations. |
| MIG-OBJ-004 | Support controlled schema evolution. |
| MIG-OBJ-005 | Separate migration and runtime privileges. |
| MIG-OBJ-006 | Prevent uncontrolled destructive changes. |
| MIG-OBJ-007 | Support compatible application deployments. |
| MIG-OBJ-008 | Support reproducible development datasets. |
| MIG-OBJ-009 | Provide deterministic test fixtures. |
| MIG-OBJ-010 | Preserve synthetic data classification. |
| MIG-OBJ-011 | Verify migrations through CI. |
| MIG-OBJ-012 | Support controlled recovery from migration failures. |

### 16.3 Migration Technology Selection

| Component | Responsibility |
|---|---|
| PostgreSQL | Physical database schema and constraints. |
| SQLAlchemy | Application model metadata and persistence. |
| Alembic | Schema revision management. |
| Git | Migration version control and review. |
| Docker | Reproducible local database environment. |
| GitHub Actions | Automated migration verification. |
| Cloud Run Jobs | Proposed controlled production migration execution. |

Alembic shall remain the
authoritative application
schema migration mechanism.

### 16.4 Schema Authority

The implemented database
schema shall remain
consistent with:

- Approved database design.
- SQLAlchemy model metadata.
- Reviewed Alembic revisions.
- Database integration tests.

ORM metadata alone shall
not replace database
migration history.

The production application
shall not use automatic
metadata.create_all calls
as its schema deployment
mechanism.

### 16.5 Migration Repository Structure

Proposed backend structure:

```text
apps/api/
├── app/
│   ├── db/
│   │   ├── base.py
│   │   └── session.py
│   └── modules/
│       ├── identity/
│       ├── catalog/
│       ├── offers/
│       └── search/
├── migrations/
│   ├── versions/
│   ├── env.py
│   └── script.py.mako
├── seeds/
│   ├── datasets/
│   └── runner.py
├── tests/
├── alembic.ini
└── pyproject.toml
```

The final file structure
shall remain consistent
with the approved monorepo
and backend architecture.

### 16.6 Migration Responsibilities

The migration architecture
shall distinguish:

- Database infrastructure provisioning.
- PostgreSQL extension installation.
- Role and permission provisioning.
- Application schema migration.
- Reference-data initialization.
- Demonstration data generation.
- Integration test fixture creation.

These responsibilities
shall not be combined
into an unrestricted
application startup process.

### 16.7 Alembic Configuration

The proposed Alembic
configuration shall use
the central SQLAlchemy
model metadata.

The migration environment
shall import the applicable
entity definitions before
metadata comparison.

Database connection
configuration shall be
obtained from approved
environment configuration.

Production passwords shall
not be stored in alembic.ini.

### 16.8 SQLAlchemy Naming Conventions

Constraint naming shall
remain consistent with
Sections 8, 9, and 12.

Representative metadata
configuration:

```python
from sqlalchemy import MetaData
from sqlalchemy.orm import DeclarativeBase


NAMING_CONVENTION = {
    "pk": "pk_%(table_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ix": "ix_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
}


class Base(DeclarativeBase):
    metadata = MetaData(
        naming_convention=NAMING_CONVENTION
    )
```

Explicit names shall be
provided where automatically
generated names do not
match the approved
constraint inventory.

Composite constraints,
partial indexes, and
specialized index
definitions shall receive
explicit naming review.

Check constraint names
shall follow a consistent
suffix policy to avoid
duplicating naming prefixes.

### 16.9 Migration Revision Identity

Every migration shall
have a unique Alembic
revision identifier.

Each migration shall
document its relationship
to the preceding revision.

Representative fields:

```python
revision = "revision_identifier"
down_revision = "previous_revision"
branch_labels = None
depends_on = None
```

The initial migration
shall use the appropriate
empty predecessor reference.

Actual revision identifiers
shall be generated by
the migration tooling.

### 16.10 Migration Graph

```mermaid
flowchart LR
    Base["Empty application schema"]
    R1["Initial identity schema"]
    R2["Catalog foundation"]
    R3["Commercial offer schema"]
    R4["Search infrastructure"]
    Head["Current migration head"]

    Base --> R1
    R1 --> R2
    R2 --> R3
    R3 --> R4
    R4 --> Head
```

The diagram represents
a conceptual migration
sequence.

It does not represent
existing committed
migration revisions.

### 16.11 Migration Head Strategy

The initial application
shall prefer one reviewed
linear migration history.

Concurrent development
may introduce multiple
migration heads.

Multiple heads shall
receive explicit review
before release.

Alembic merge revisions
may be used when
independent migration
branches must be
reconciled.

Applied shared migration
history shall not be
rewritten casually.

### 16.12 Migration Development Workflow

```mermaid
flowchart TD
    Design["Review database design"]
    Model["Modify SQLAlchemy models"]
    Generate["Generate candidate migration"]
    Review["Review generated operations"]
    Test["Run migration on test PostgreSQL"]
    Verify["Verify schema and integrity"]
    PR["Create reviewed pull request"]
    CI["Run migration CI checks"]
    Deploy["Execute approved deployment migration"]

    Design --> Model
    Model --> Generate
    Generate --> Review
    Review --> Test
    Test --> Verify
    Verify --> PR
    PR --> CI
    CI --> Deploy
```

Migration generation
shall not automatically
authorize production
execution.

### 16.13 Migration Autogeneration

Alembic autogeneration
may compare application
metadata with the current
database schema.

Representative command:

```bash
alembic revision --autogenerate \
  -m "create catalog foundation"
```

Generated migration
operations shall be
manually reviewed.

Autogeneration shall
not be assumed to
detect every required
schema change.

### 16.14 Autogeneration Limitations

Manual migration review
shall consider:

- Table renaming.
- Column renaming.
- Check constraints.
- Specialized indexes.
- PostgreSQL extensions.
- Vector dimensions.
- Data transformation requirements.
- Server default changes.
- Privilege changes.
- Destructive operations.

A generated drop and
create sequence shall
not be accepted as a
safe rename without
explicit verification.

### 16.15 Migration Command Inventory

| Command | Responsibility |
|---|---|
| alembic current | Inspect current database revision. |
| alembic heads | Inspect migration graph heads. |
| alembic history | Inspect migration history. |
| alembic revision | Create a migration revision. |
| alembic revision --autogenerate | Generate candidate schema changes. |
| alembic upgrade head | Apply migrations to the latest head. |
| alembic downgrade -1 | Execute one available downgrade revision. |
| alembic check | Detect changes supported by metadata comparison. |

Commands shall be executed
from the applicable backend
environment with the intended
database configuration.

The stamp command shall
not be used to bypass
unexecuted schema migrations.

### 16.16 PostgreSQL Infrastructure Preparation

Database preparation shall
include:

1. Provision PostgreSQL.
2. Establish the database.
3. Configure database ownership.
4. Provision approved roles.
5. Restrict schema privileges.
6. Install required extensions.
7. Configure migration connectivity.
8. Verify infrastructure readiness.

Infrastructure provisioning
shall remain separate
from ordinary application
runtime startup.

### 16.17 PostgreSQL Extension Migration

The pgvector extension
shall be available before
vector-dependent tables
or indexes are created.

Representative initialization:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

The installed extension
version shall be verified
against application
compatibility requirements.

Production extension
installation may require
a separately authorized
infrastructure operation.

The runtime role shall
not receive extension
administration privileges.

### 16.18 Table Dependency Order

The physical table creation
order shall remain consistent
with Section 5.

| Order | Table | Dependency Level |
|---|---|---|
| 1 | users | 0 |
| 2 | categories | 0 |
| 3 | brands | 0 |
| 4 | merchants | 0 |
| 5 | data_sources | 0 |
| 6 | products | 1 |
| 7 | product_variants | 2 |
| 8 | product_identifiers | 3 |
| 9 | offers | 3 |
| 10 | product_embeddings | 3 |

Tables within the same
dependency level may
be created in a different
order.

Extension-dependent
objects shall be created
only after their required
extensions are available.

### 16.19 Migration Implementation Phases

| Phase | Proposed Migration Scope |
|---|---|
| Foundation | Alembic configuration and database connectivity. |
| Identity | Local users and external identity uniqueness. |
| Catalog foundation | Categories, brands, data sources, and products. |
| Product configurations | Product variants and product identifiers. |
| Commercial data | Merchants and offers. |
| Structured search | Applicable JSONB and expression indexes. |
| Lexical search | Full-text search indexes. |
| Semantic search | Product embeddings and compatible vector indexes. |
| Optimization | Additional measured performance indexes. |

The migration sequence
shall follow actual
feature implementation
and dependency requirements.

The foundation sprint
shall not introduce every
future business table
prematurely.

### 16.20 Representative Initial Migration

The following example
illustrates a partial
initial users table
migration.

```python
from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql


revision = "example_users_revision"
down_revision = None
branch_labels = None
depends_on = None


def upgrade() -> None:
    op.create_table(
        "users",

        sa.Column(
            "id",
            postgresql.UUID(as_uuid=True),
            nullable=False,
        ),

        sa.Column(
            "external_issuer",
            sa.Text(),
            nullable=False,
        ),

        sa.Column(
            "external_subject",
            sa.Text(),
            nullable=False,
        ),

        sa.Column(
            "email",
            sa.String(254),
            nullable=False,
        ),

        sa.Column(
            "display_name",
            sa.String(255),
            nullable=True,
        ),

        sa.Column(
            "status",
            sa.String(32),
            nullable=False,
            server_default=sa.text("'active'"),
        ),

        sa.Column(
            "created_at",
            sa.DateTime(timezone=True),
            nullable=False,
            server_default=sa.text(
                "CURRENT_TIMESTAMP"
            ),
        ),

        sa.Column(
            "updated_at",
            sa.DateTime(timezone=True),
            nullable=False,
            server_default=sa.text(
                "CURRENT_TIMESTAMP"
            ),
        ),

        sa.PrimaryKeyConstraint(
            "id",
            name="pk_users",
        ),

        sa.UniqueConstraint(
            "external_issuer",
            "external_subject",
            name="uq_users_external_identity",
        ),

        sa.CheckConstraint(
            "status IN ('active', 'disabled')",
            name=op.f("ck_users_status"),
        ),

        sa.CheckConstraint(
            """
            isfinite(created_at)
            AND isfinite(updated_at)
            AND updated_at >= created_at
            """,
            name=op.f("ck_users_timestamps"),
        ),
    )


def downgrade() -> None:
    op.drop_table("users")
```

The example is intentionally
illustrative.

The final migration shall
include the approved email,
identity string, privilege,
and other applicable
integrity policies.

The downgrade operation
would remove stored data.

It shall not be executed
against production data
without an approved
recovery plan.

### 16.21 Upgrade Strategy

Every migration shall
provide a reviewed forward
schema transition.

Upgrade operations may
include:

- Creating tables.
- Adding columns.
- Adding constraints.
- Creating indexes.
- Performing controlled backfills.
- Modifying privileges.
- Updating compatible schema objects.

Upgrade execution shall
preserve the applicable
business data integrity
requirements.

### 16.22 Downgrade Strategy

Downgrade support shall
be evaluated for every
migration.

The design shall
distinguish:

- Reversible schema changes.
- Changes requiring data transformation.
- Destructive operations.
- Irreversible data changes.
- Recovery requiring backup restoration.

A downgrade shall not
be described as safe
merely because a downgrade
function exists.

Production recovery may
prefer a forward corrective
migration.

### 16.23 Applied Migration Immutability

Migration revisions that
have been applied to shared
environments shall normally
remain immutable.

Corrections shall use new
reviewed revisions.

Editing historical applied
migration files may create
different database states
under the same revision
identifier.

Unreleased local migration
revisions may be revised
through controlled development
procedures.

### 16.24 Expand and Contract Strategy

Schema changes affecting
running application versions
shall use compatible
deployment transitions
where practical.

The proposed strategy
consists of:

1. Expand the schema.
2. Deploy compatible application code.
3. Backfill existing records.
4. Validate transformed data.
5. Switch authoritative application behavior.
6. Remove obsolete schema elements
   only after compatibility verification.

The strategy shall reduce
deployment interruption
and incompatible schema
transitions.

### 16.25 Expand and Contract Example

Consider a future replacement
of an existing catalog
attribute column.

Expansion:

```sql
ALTER TABLE products
ADD COLUMN replacement_attribute TEXT;
```

The compatible application
version may support both
the old and new
representations.

After the controlled
backfill, the application
shall verify the replacement
data.

The obsolete column shall
be removed only when
no deployed application
version requires it.

The example does not
introduce an actual MVP
column requirement.

### 16.26 Non-Nullable Column Introduction

Adding a new mandatory
column to an existing
populated table shall
require explicit migration
planning.

A potential sequence is:

1. Add the new column as nullable.
2. Deploy compatible write behavior.
3. Backfill existing records.
4. Verify completeness.
5. Introduce NOT NULL.
6. Remove temporary compatibility logic.

The appropriate sequence
shall depend on table size,
default semantics, and
PostgreSQL version.

Fabricated business values
shall not be introduced
merely to satisfy a new
NOT NULL constraint.

### 16.27 Constraint Introduction Strategy

New constraints shall
be introduced only after
existing data has been
evaluated.

The migration shall
consider:

- Duplicate values.
- Missing mandatory information.
- Invalid foreign key references.
- Invalid lifecycle states.
- Incorrect monetary values.
- Invalid attribute representations.

Where supported, PostgreSQL
constraint validation may
be staged to reduce
operational impact.

NOT VALID and subsequent
validation shall be used
only for constraint types
that support this mechanism.

### 16.28 Data Backfill Strategy

Backfills shall transform
existing records into
the approved new
representation.

Backfill operations shall
support:

- Deterministic transformations.
- Bounded batch sizes.
- Explicit progress tracking.
- Controlled retries.
- Validation of transformed data.
- Conflict reporting.
- Recovery from partial execution.

Large backfills may use
a separate controlled
application job rather
than a single schema
migration transaction.

### 16.29 Representative Batch Backfill

The following example
illustrates bounded
processing of existing
brand records.

```python
async def backfill_brand_names(
    session_factory,
    batch_size: int = 100,
):
    while True:
        async with session_factory.begin() as session:
            brands = await load_pending_brands(
                session,
                limit=batch_size,
            )

            if not brands:
                return

            for brand in brands:
                brand.normalized_name = (
                    normalize_brand_name(
                        brand.name
                    )
                )
```

The example assumes
that pending record
selection eventually
excludes completed records.

The actual implementation
shall define the migration
predicate, update timestamps,
concurrent write protection,
and conflict handling.

### 16.30 Index Migration Strategy

Indexes shall follow the
strategy defined in
Section 12.

Initial empty-table
migrations may use
ordinary index creation.

Large populated tables
may require controlled
concurrent index creation.

Index migrations shall
verify:

- Existing index coverage.
- Operator class compatibility.
- Expected lock behavior.
- Available storage.
- Build duration.
- Invalid index cleanup.
- Constraint dependencies.

### 16.31 Concurrent Index Migration

Representative Alembic
operation:

```python
from alembic import op


def upgrade() -> None:
    with op.get_context().autocommit_block():
        op.create_index(
            "ix_offers_observed_at",
            "offers",
            ["observed_at"],
            postgresql_concurrently=True,
        )


def downgrade() -> None:
    with op.get_context().autocommit_block():
        op.drop_index(
            "ix_offers_observed_at",
            table_name="offers",
            postgresql_concurrently=True,
        )
```

Concurrent index creation
shall not execute inside
an ordinary transaction block.

The autocommit block
may commit preceding
migration work.

Such operations shall
normally be isolated in
dedicated revisions with
explicit recovery procedures.

### 16.32 Vector Migration Compatibility

Vector storage migrations
shall remain aligned with
Section 13.

The physical embedding
dimension shall be
approved before creating
the vector column.

A model or dimension
migration shall preserve
compatible retrieval
boundaries.

Existing vectors shall
not be arbitrarily
truncated to fit a new
dimension.

Incompatible vector
representations may require
parallel storage and
controlled regeneration.

### 16.33 Database Privilege Migrations

New tables and other
database objects shall
receive the privileges
required by their intended
application operations.

Migration review shall
include the security
manifest defined in
Section 15.

New application tables
shall not automatically
grant unrestricted access
to every database role.

Privilege changes shall
be implemented through
reviewed migration or
infrastructure operations.

### 16.34 Migration Execution Serialization

Only one authorized
migration process shall
modify an environment's
application schema at
a time.

The deployment process
shall prevent concurrent
migration execution.

Potential protection
mechanisms include:

- Deployment workflow concurrency control.
- Dedicated migration jobs.
- Database advisory locking.
- Controlled operator authorization.

Application instances
shall not independently
execute migrations during
startup.

### 16.35 Production Migration Deployment

The proposed production
migration architecture
shall use a dedicated
Cloud Run Job.

The migration job shall:

- Use the approved application release.
- Receive migration-specific credentials.
- Connect to the intended database.
- Verify the expected migration graph.
- Acquire the required migration coordination.
- Apply reviewed schema revisions.
- Return a verifiable execution result.

The API runtime shall
not receive migration
privileges.

### 16.36 Production Deployment Workflow

```mermaid
flowchart TD
    CI["Build and test release"]
    Review["Review migration compatibility"]
    Backup["Verify recovery readiness"]
    Job["Execute migration job"]
    Result{"Migration successful?"}
    Deploy["Deploy compatible application revision"]
    Smoke["Run smoke tests"]
    Monitor["Monitor deployment"]
    Stop["Stop release and investigate"]

    CI --> Review
    Review --> Backup
    Backup --> Job
    Job --> Result

    Result -->|Yes| Deploy
    Result -->|No| Stop

    Deploy --> Smoke
    Smoke --> Monitor
```

The workflow represents
a compatible expansion-first
deployment candidate.

Destructive or incompatible
changes shall require
additional deployment
planning.

### 16.37 Migration Failure Handling

Failed migrations shall
prevent an incompatible
application release from
being promoted.

Recovery shall consider:

- Whether the failed revision committed.
- Whether transactional DDL rolled back.
- Whether non-transactional work partially completed.
- Whether an invalid index remains.
- Whether data backfill partially completed.
- Whether the application remains compatible.

Operators shall inspect
the actual database state
before retrying or
correcting a migration.

The migration version table
shall not be manually
modified merely to hide
a failed migration.

### 16.38 Migration Rollback and Recovery

Recovery options may
include:

- Retry of a verified safe operation.
- Forward corrective migration.
- Compatible application rollback.
- Approved schema downgrade.
- Backup restoration.
- Point-in-time recovery.

The selected recovery
mechanism shall account
for potential data loss,
application compatibility,
and recovery objectives.

An application rollback
shall not be assumed to
automatically restore an
older database schema.

### 16.39 Migration CI Strategy

GitHub Actions shall
verify applicable database
migrations.

The proposed workflow
shall include:

1. Start an isolated PostgreSQL environment.
2. Verify required extensions.
3. Install pinned application dependencies.
4. Inspect Alembic migration heads.
5. Upgrade a clean database.
6. Verify implemented schema.
7. Run database integration tests.
8. Run applicable migration consistency checks.
9. Test supported downgrade and re-upgrade paths.
10. Publish controlled test results.

CI shall never execute
destructive migration tests
against production data.

### 16.40 Migration Consistency Check

Representative command:

```bash
alembic check
```

The command may identify
schema changes that would
produce candidate migration
operations.

A successful check shall
not be treated as complete
proof of schema equivalence.

Autogeneration limitations
remain applicable.

Specialized PostgreSQL
objects, constraints,
permissions, and extension
configuration shall
receive additional tests.

### 16.41 Migration Verification Strategy

Database migration tests
shall inspect:

- Expected tables.
- Column types.
- Column nullability.
- Server defaults.
- Primary keys.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Partial indexes.
- Vector dimensions.
- Extension availability.
- Effective database privileges.

Verification shall follow
the implemented feature
scope.

Future tables shall not
be required before their
approved implementation
phase.

### 16.42 Seed Data Objectives

Seed data shall provide
controlled application
initialization and
reproducible demonstration
environments.

Seed data shall support:

- Local development.
- Integration testing.
- Portfolio demonstrations.
- Search evaluation.
- Product comparison evaluation.
- Semantic retrieval benchmarks.

Seed data shall not
misrepresent demonstration
records as verified
commercial observations.

### 16.43 Data Initialization Categories

| Category | Purpose |
|---|---|
| Reference data | Approved stable application configuration. |
| Development seed data | Representative local catalog records. |
| Demo data | Clearly labeled portfolio demonstration records. |
| Test fixtures | Deterministic test-specific records. |
| Benchmark data | Larger generated performance datasets. |
| Evaluation datasets | Retrieval and AI quality assessment inputs. |

Different dataset categories
shall have separate
execution policies.

### 16.44 Reference Data Strategy

Reference data may
include:

- Approved category definitions.
- Category attribute metadata.
- Controlled source classifications.
- Required application configuration.

Reference data shall be
introduced through reviewed
migration or initialization
operations according to
its lifecycle.

Changes to reference
data shall preserve
existing business
relationships.

### 16.45 Synthetic Catalog Strategy

The initial demonstration
catalog shall prioritize
synthetic product data.

Synthetic data shall
represent realistic
application use cases
without claiming current
retailer prices or
availability.

The dataset shall support
the Swiss market context
and CHF monetary
representation.

External datasets shall
require documented approval
and usage rights before
integration.

### 16.46 Proposed Demo Categories

| Category Key | Display Name | Representative Attributes |
|---|---|---|
| laptops | Laptops | RAM, storage, processor |
| smartphones | Smartphones | Storage, battery capacity, network support |
| televisions | Televisions | Resolution, panel type, refresh rate |
| robot-vacuums | Robot Vacuums | Suction, mop support, self-emptying |

The category inventory
represents a proposed
initial demonstration scope.

Final categories and
attribute definitions
shall follow the approved
catalog implementation.

### 16.47 Proposed Synthetic Dataset Sizes

| Dataset Profile | Products | Variants | Offers |
|---|---:|---:|---:|
| Integration test profile | Scenario-dependent | Scenario-dependent | Scenario-dependent |
| Small development | 20 | 30 | 90 |
| Portfolio demonstration | 100 | 150 | 450 |
| Performance benchmark | 100000 | 150000 | 750000 |

The demonstration profile
may use approximately
three offers per variant.

Benchmark distributions
shall follow Section 12.

These quantities are
proposed dataset sizes
rather than existing
database measurements.

### 16.48 Seed Data Dependency Order

Seed operations shall
respect existing foreign
key dependencies.

Proposed catalog seed order:

1. Categories.
2. Brands.
3. Merchants.
4. Data sources.
5. Products.
6. Product variants.
7. Product identifiers.
8. Offers.
9. Embedding generation, if enabled.

Categories with parent
relationships shall be
inserted in a valid
hierarchical order.

Application users shall
normally be provisioned
through the approved
Keycloak identity flow.

Test-only users may be
created through isolated
fixtures.

### 16.49 Seed Data Source Registration

The synthetic catalog
shall reference an
explicit data source.

Representative source:

```json
{
  "name": "SmartShop Synthetic Catalog",
  "source_key": "synthetic_catalog_v1",
  "source_type": "synthetic",
  "source_url": null,
  "license_reference": "SmartShop AI internal synthetic dataset",
  "approval_status": "approved",
  "is_active": true
}
```

Approval shall represent
a controlled decision
that the original synthetic
dataset is permitted for
the intended use.

Ordinary source records
shall continue to default
to pending and inactive.

### 16.50 Representative Category Seed

```json
{
  "name": "Laptops",
  "slug": "laptops",
  "description": "Portable computing devices",
  "is_active": true,
  "attribute_schema": {
    "schema_version": 1,
    "fields": {
      "ram_gb": {
        "type": "integer",
        "label": "RAM",
        "unit": "GB",
        "required": true,
        "filterable": true,
        "comparable": true,
        "identity": true,
        "minimum": 1
      },
      "storage_gb": {
        "type": "integer",
        "label": "Storage",
        "unit": "GB",
        "required": true,
        "filterable": true,
        "comparable": true,
        "identity": true,
        "minimum": 1
      }
    }
  }
}
```

The example uses a
simplified category
definition.

The actual approved
dataset shall include
the complete applicable
attribute metadata.

### 16.51 Representative Product Seed

```json
{
  "name": "Demo Laptop Pro",
  "slug": "demo-laptop-pro",
  "model_name": "DEMO-LP-001",
  "description": "Synthetic development laptop",
  "category_key": "laptops",
  "brand_key": "demo-brand",
  "source_key": "synthetic_catalog_v1",
  "status": "draft"
}
```

Seed reference keys
shall be resolved into
actual UUID references
during controlled
persistence.

The example represents
a seed input contract
rather than a direct
database row.

### 16.52 Representative Variant Seed

```json
{
  "product_key": "demo-laptop-pro",
  "name": "24 GB RAM / 1 TB SSD",
  "model_reference": "DEMO-LP-24-1000",
  "attributes": {
    "ram_gb": 24,
    "storage_gb": 1000
  },
  "is_active": true
}
```

The configuration key
shall be generated from
the approved canonical
identity policy.

The variant shall pass
the applicable category
attribute validator.

### 16.53 Representative Merchant Seed

```json
{
  "name": "Demo Merchant A",
  "slug": "demo-merchant-a",
  "website_url": "https://merchant-a.example.com",
  "country_code": "CH",
  "is_active": true
}
```

Synthetic merchants shall
not be presented as
verified operating
retail businesses.

Reserved example domains
shall be used for
illustrative merchant
URLs.

### 16.54 Representative Offer Seed

```json
{
  "variant_key": "demo-lp-24-1000",
  "merchant_key": "demo-merchant-a",
  "source_key": "synthetic_catalog_v1",
  "external_offer_id": "DEMO-OFFER-001",
  "offer_url": "https://merchant-a.example.com/demo-laptop",
  "price": "1799.90",
  "currency": "CHF",
  "shipping_cost": "9.90",
  "availability_status": "in_stock",
  "verification_status": "unverified",
  "is_demo": true,
  "is_active": true,
  "observed_at": "2026-12-03T10:00:00Z",
  "verified_at": null
}
```

The offer represents
synthetic demonstration
information.

The observation timestamp
is illustrative and shall
not be interpreted as a
verified retailer observation.

Demo labeling shall remain
visible through API and
frontend response
representations.

Demo URLs shall not be
presented as actionable
retailer purchase links.

### 16.55 Synthetic Identifier Strategy

Synthetic product
identifiers shall use
controlled source-local
namespaces.

Example:

    identifier_type = source_local
    identifier_namespace = synthetic_catalog_v1
    identifier_value = DEMO-LP-24-1000

The application shall
not assign real GTIN
values to unrelated
synthetic products.

GTIN validation tests
may use isolated test
values solely for
validation scenarios.

### 16.56 Seed Data Publication Workflow

Synthetic product
publication shall use
the same applicable
business integrity rules
as normal catalog
publication.

```mermaid
flowchart TD
    Start["Load approved seed dataset"]
    Source["Register approved synthetic source"]
    References["Resolve reference records"]
    Draft["Create draft product"]
    Variant["Create validated variants"]
    Offers["Create labeled demo offers"]
    Validate{"Publication requirements satisfied?"}
    Publish["Publish eligible demo product"]
    Reject["Reject or retain draft with report"]

    Start --> Source
    Source --> References
    References --> Draft
    Draft --> Variant
    Variant --> Offers
    Offers --> Validate

    Validate -->|Yes| Publish
    Validate -->|No| Reject
```

Seed operations shall
not silently bypass
publication requirements.

### 16.57 Seed Data Idempotency

Repeated seed execution
shall preserve the
intended dataset identity.

The seed runner shall
use approved stable
business keys and
controlled conflict
handling.

Potential identifiers
include:

- Category slug.
- Brand slug.
- Product slug.
- Merchant slug.
- Source key.
- Configuration identity.
- External listing identity.

Repeated seeding shall
not introduce duplicate
records.

Conflicting existing
business data shall not
be overwritten without
an explicit policy.

### 16.58 Deterministic Seed Identifiers

The default application
identifier strategy
shall remain UUID v4.

Versioned seed datasets
may contain fixed UUID v4
values generated once
and retained in the
dataset.

This approach may support
reproducible relationships
across environments.

Alternatively, the seed
runner may resolve records
through stable business
keys.

Seed identifiers shall
not collide with or
overwrite unrelated
application records.

### 16.59 Seed Dataset Versioning

Seed datasets shall
receive explicit versions.

Proposed dataset layout:

```text
seeds/
├── datasets/
│   └── demo-v1/
│       ├── manifest.json
│       ├── categories.json
│       ├── brands.json
│       ├── merchants.json
│       ├── sources.json
│       ├── products.json
│       ├── variants.json
│       ├── identifiers.json
│       └── offers.json
└── runner.py
```

The dataset manifest
shall document:

- Dataset identity.
- Dataset version.
- Data classification.
- Source provenance.
- Expected record counts.
- Required application schema.
- Generation parameters where applicable.

### 16.60 Representative Dataset Manifest

```json
{
  "dataset_id": "smartshop-demo",
  "dataset_version": "1.0.0",
  "data_classification": "synthetic",
  "market": "CH",
  "currency": "CHF",
  "generation_seed": 42,
  "expected_counts": {
    "products": 100,
    "product_variants": 150,
    "offers": 450
  },
  "requires_schema": "approved catalog and offer revision"
}
```

The manifest values
represent a proposed
portfolio dataset
configuration.

The actual required
Alembic revision shall
be established when
the dataset is
implemented.

### 16.61 Seed Runner Architecture

The seed runner shall
operate as an explicit
controlled command.

Proposed conceptual
command interface:

```bash
python -m seeds.runner \
  --dataset demo-v1 \
  --dry-run
```

The dry-run operation
shall validate and report
the intended changes
without persisting them.

The actual command
interface shall be
implemented and tested
during the relevant
development phase.

### 16.62 Seed Environment Protection

Synthetic development
datasets shall not be
automatically loaded
into ordinary production
environments.

Seed execution shall
verify the intended
target environment.

Protection shall include:

- Explicit environment configuration.
- Dedicated database credentials.
- Approved target database identity.
- Dataset classification checks.
- Controlled production authorization.
- Destructive operation restrictions.

Environment labels
alone shall not be
the only protection
against incorrect
database targeting.

### 16.63 Test Fixture Strategy

Integration tests shall
use isolated deterministic
test fixtures.

Fixtures shall create
only the records required
by the applicable test
scenario.

The test environment
shall use PostgreSQL
for database-specific
integrity verification.

SQLite shall not be
treated as a complete
substitute for PostgreSQL
JSONB, vector, constraint,
or transaction testing.

### 16.64 Database Test Isolation

Test isolation may use:

- Dedicated ephemeral databases.
- Controlled schema isolation.
- Transaction rollback.
- Explicit test cleanup.

Concurrency tests shall
use independent database
sessions and connections.

Tests requiring committed
data across connections
shall use an isolation
strategy compatible with
their transaction semantics.

Production data shall
not be used as ordinary
test fixtures.

### 16.65 Embedding Test Data Strategy

Ordinary database tests
shall use deterministic
valid test vectors.

External embedding
providers shall be
mocked or replaced
with controlled adapters
where appropriate.

Live provider integration
tests shall execute
separately under
approved credentials
and budget controls.

Synthetic test vectors
shall not be represented
as meaningful semantic
quality benchmarks.

Retrieval quality tests
shall use appropriate
generated embeddings and
relevance judgments.

### 16.66 Benchmark Dataset Strategy

Performance datasets
shall follow the
benchmark assumptions
defined in Section 12.

Generation shall consider:

- Category distribution.
- Brand distribution.
- Product configuration diversity.
- Offer counts per variant.
- Price distribution.
- Attribute completeness.
- Lifecycle state distribution.
- Source classification.
- Embedding coverage.

Benchmark data shall
represent relevant
query selectivity and
application access
patterns.

### 16.67 Dataset Reproducibility

Synthetic generation
shall use an explicit
random seed where
appropriate.

Reproducibility shall
also consider:

- Generator version.
- Dataset configuration.
- Stable input ordering.
- Canonical value normalization.
- Timestamp policy.
- Identifier generation.

A fixed random seed
alone shall not guarantee
identical datasets across
all generator and
dependency versions.

### 16.68 Seed Data Cleanup

Seed cleanup shall
be restricted to the
approved target dataset
and environment.

Cleanup operations
shall preserve unrelated
application data.

Dependency-aware
deletion shall respect
the foreign key strategy
defined in Section 8.

Unrestricted TRUNCATE
operations shall not
be used as ordinary
production dataset
cleanup.

Disposable test databases
may use explicitly
approved reset procedures.

### 16.69 Migration and Seed Observability

Controlled migration and
seed execution shall
record:

- Target environment.
- Application release identity.
- Previous schema revision.
- Applied schema revisions.
- Execution duration.
- Dataset identity and version.
- Inserted record counts.
- Updated record counts.
- Skipped record counts.
- Validation failure counts.
- Controlled error details.

Logs shall exclude
credentials and
unnecessary personal
information.

### 16.70 Migration Test Inventory

| ID | Test Scenario | Expected Result |
|---|---|---|
| MIG-T001 | Upgrade an empty application database. | Expected schema created. |
| MIG-T002 | Inspect Alembic revision graph. | Approved migration heads present. |
| MIG-T003 | Upgrade an existing supported revision. | Data preserved. |
| MIG-T004 | Inspect implemented column types. | Types match approved schema. |
| MIG-T005 | Inspect primary key constraints. | Expected keys exist. |
| MIG-T006 | Inspect foreign key constraints. | Expected relationships exist. |
| MIG-T007 | Inspect business uniqueness constraints. | Expected uniqueness rules exist. |
| MIG-T008 | Inspect check constraints. | Approved constraints exist. |
| MIG-T009 | Inspect partial indexes. | Correct indexed predicates. |
| MIG-T010 | Inspect pgvector extension. | Compatible extension available. |
| MIG-T011 | Inspect embedding dimensions. | Approved dimension enforced. |
| MIG-T012 | Run migration consistency check. | No unexpected supported metadata changes. |
| MIG-T013 | Execute supported downgrade in test environment. | Expected reversible schema state. |
| MIG-T014 | Re-upgrade after supported downgrade. | Expected schema restored. |
| MIG-T015 | Attempt migration as runtime role. | Unauthorized operations denied. |
| MIG-T016 | Simulate transactional migration failure. | Applicable changes rolled back. |
| MIG-T017 | Simulate non-transactional index creation failure. | Controlled investigation and cleanup. |
| MIG-T018 | Attempt concurrent migration execution. | Schema modification serialized. |
| MIG-T019 | Perform controlled data backfill. | Existing records transformed correctly. |
| MIG-T020 | Add mandatory field with existing data. | Compatibility and integrity preserved. |
| MIG-T021 | Inspect privileges after new table migration. | Privilege manifest satisfied. |
| MIG-T022 | Deploy compatible application after migration. | Smoke tests pass. |
| MIG-T023 | Apply incompatible migration in controlled test. | Release compatibility check fails. |
| MIG-T024 | Restore database in recovery test. | Approved recovery requirements evaluated. |
| MIG-T025 | Attempt destructive migration against unauthorized target. | Execution prevented. |

### 16.71 Seed Data Test Inventory

| ID | Test Scenario | Expected Result |
|---|---|---|
| SEED-T001 | Load valid reference data. | Required records created. |
| SEED-T002 | Load valid synthetic catalog. | Expected records created. |
| SEED-T003 | Run the same seed dataset twice. | No unintended duplicates. |
| SEED-T004 | Load unknown category reference. | Rejected or reported. |
| SEED-T005 | Load invalid product attribute. | Rejected. |
| SEED-T006 | Load duplicate configuration identity. | Controlled conflict handling. |
| SEED-T007 | Load negative offer price. | Rejected. |
| SEED-T008 | Load unknown shipping cost. | NULL preserved. |
| SEED-T009 | Load known free shipping. | Zero preserved. |
| SEED-T010 | Load synthetic offer without demo classification. | Rejected. |
| SEED-T011 | Mark synthetic offer as verified retailer data. | Rejected. |
| SEED-T012 | Load unapproved source records for public publication. | Publication prevented. |
| SEED-T013 | Publish product without eligible variants. | Publication prevented. |
| SEED-T014 | Execute seed dry-run. | No database writes committed. |
| SEED-T015 | Execute development seed against unauthorized production target. | Prevented. |
| SEED-T016 | Generate dataset with same version and parameters. | Reproducibility verified. |
| SEED-T017 | Load deterministic integration fixtures. | Expected test data available. |
| SEED-T018 | Generate benchmark dataset. | Expected distribution and counts verified. |
| SEED-T019 | Clean up approved synthetic dataset. | Unrelated records preserved. |
| SEED-T020 | Inspect public demo API response. | Demo status clearly represented. |

Migration and seed tests
shall be executed against
the appropriate implemented
schema revision.

### 16.72 Requirements Traceability

| Design Area | Related Requirements |
|---|---|
| Catalog initialization | FR-005, FR-006 |
| Product retrieval datasets | FR-007, FR-008, FR-010 |
| Commercial comparison data | FR-012, FR-015 |
| Grounded AI evaluation | FR-018, FR-022 |
| CHF representation | FR-039 |
| Representative benchmark dataset | NFR-005 |
| Data licensing and approval | NFR-045, BR-052, BR-053 |
| Embedding infrastructure | DEP-009 |

The complete migration
and dataset traceability
mapping shall be verified
during final review.

### 16.73 Migration Design Decisions

| Design Area | Proposed Selection |
|---|---|
| Migration framework | Alembic |
| ORM metadata | SQLAlchemy |
| Revision history | Version-controlled, single-head preferred |
| Runtime schema creation | Prohibited in production |
| Migration execution | Dedicated privileged identity |
| Production execution | Cloud Run Job candidate |
| Schema evolution | Expand and contract where appropriate |
| Autogeneration | Candidate generation with manual review |
| Data backfills | Controlled, bounded operations |
| Recovery | Forward correction or approved recovery plan |
| CI verification | Ephemeral PostgreSQL |
| Specialized indexes | Explicit migration review |

### 16.74 Seed Data Design Decisions

| Design Area | Proposed Selection |
|---|---|
| Initial dataset | Synthetic catalog |
| Market | Switzerland |
| Monetary representation | CHF |
| Merchant identities | Explicitly synthetic |
| Demo offer labeling | Mandatory |
| Dataset format | Versioned JSON files and manifest |
| Seed identity | Stable business keys or fixed seed UUIDs |
| Repeated execution | Idempotent where defined |
| Dry-run support | Proposed |
| Test fixtures | Isolated and deterministic |
| Benchmark profiles | Separate generated datasets |
| External data | Approval and licensing required |
| Production seeding | Explicitly authorized only |

### 16.75 Open Migration and Seed Decisions

| Decision | Resolution Stage |
|---|---|
| Final PostgreSQL version | Database infrastructure task |
| Final pgvector version | Database infrastructure task |
| Final database driver | Backend setup |
| Alembic revision identifiers | Migration implementation |
| Migration coordination mechanism | Deployment implementation |
| Exact reference-data initialization process | Catalog implementation |
| Final seed command interface | Seed runner implementation |
| Synthetic category inventory | Catalog implementation |
| Complete demo dataset | Portfolio demonstration phase |
| Benchmark generator distributions | Performance evaluation |
| Production recovery objectives | Operational architecture |
| Large backfill execution process | Workload-dependent review |

### 16.76 Migration and Seed Review Checklist

- [ ] Migration framework is identified.
- [ ] Migration and runtime roles are separated.
- [ ] Schema authority is documented.
- [ ] Migration revision workflow is defined.
- [ ] Table creation dependencies are preserved.
- [ ] Required extensions precede dependent tables.
- [ ] Autogenerated migrations require manual review.
- [ ] Upgrade and downgrade limitations are documented.
- [ ] Compatible schema evolution is defined.
- [ ] Data backfill responsibilities are documented.
- [ ] Migration execution is serialized.
- [ ] Production migration recovery is documented.
- [ ] CI migration verification is defined.
- [ ] Synthetic datasets are clearly classified.
- [ ] Seed data preserves business integrity.
- [ ] Seed execution is protected against invalid targets.
- [ ] Test fixtures are isolated.
- [ ] Dataset versioning is defined.
- [ ] Migration and seed test scenarios are documented.

### 16.77 References

- Alembic Documentation:
  https://alembic.sqlalchemy.org/

- Alembic Autogeneration:
  https://alembic.sqlalchemy.org/en/latest/autogenerate.html

- Alembic Operations:
  https://alembic.sqlalchemy.org/en/latest/ops.html

- SQLAlchemy Documentation:
  https://docs.sqlalchemy.org/

- PostgreSQL ALTER TABLE:
  https://www.postgresql.org/docs/current/sql-altertable.html

- PostgreSQL CREATE INDEX:
  https://www.postgresql.org/docs/current/sql-createindex.html

- Google Cloud Run Jobs:
  https://cloud.google.com/run/docs/create-jobs

- GitHub Actions Documentation:
  https://docs.github.com/en/actions

### 16.78 Migration and Seed Strategy Summary

SmartShop AI shall manage
database schema evolution
through reviewed and
version-controlled Alembic
migrations.

Schema administration
shall remain separate
from runtime application
operations.

Synthetic and reference
datasets shall provide
controlled initialization,
development, testing,
and portfolio demonstration
capabilities.

Migration and seed
operations shall preserve
database integrity,
environment isolation,
data provenance, and
security requirements.

The strategy shall remain
subject to implementation,
migration testing, dataset
verification, and
operational review.

---

## 17. Future Database Extensions

### 17.1 Overview

The SmartShop AI database architecture
shall support incremental extension
beyond the initial MVP.

Future capabilities shall build upon
the existing relational foundations
without introducing unnecessary
complexity into the initial release.

This section defines conceptual
future entities, relationships,
integrity requirements, and
technical infrastructure candidates.

Future entity definitions shall
not be interpreted as approved
physical migration specifications.

### 17.2 Extension Design Objectives

| ID | Objective |
|---|---|
| EXT-OBJ-001 | Preserve compatibility with the MVP schema. |
| EXT-OBJ-002 | Support historical price observations. |
| EXT-OBJ-003 | Support user-owned watchlists. |
| EXT-OBJ-004 | Support target price monitoring. |
| EXT-OBJ-005 | Support reliable notification delivery. |
| EXT-OBJ-006 | Support merchant-specific authorization. |
| EXT-OBJ-007 | Support administrative audit records. |
| EXT-OBJ-008 | Support asynchronous business operations. |
| EXT-OBJ-009 | Preserve privacy and data security. |
| EXT-OBJ-010 | Support incremental schema migration. |
| EXT-OBJ-011 | Avoid premature infrastructure complexity. |
| EXT-OBJ-012 | Preserve authoritative data ownership. |

### 17.3 Extension Principles

Future database extensions shall
follow the established architectural
principles:

- Incremental implementation.
- Stable internal UUID identifiers.
- Explicit entity responsibilities.
- Relational integrity.
- Controlled deletion behavior.
- Version-controlled migrations.
- Least-privilege authorization.
- Documented data retention.
- Measured performance optimization.
- Explicit business requirements.

New capabilities shall not require
unnecessary replacement of existing
MVP entities.

### 17.4 Future Entity Inventory

| Entity ID | Table | Proposed Owner |
|---|---|---|
| ENT-011 | price_history | Price Tracking |
| ENT-012 | watchlists | Price Tracking |
| ENT-013 | watchlist_items | Price Tracking |
| ENT-014 | price_alerts | Price Tracking |
| ENT-015 | notifications | Notifications |
| ENT-016 | vendor_memberships | Vendor |
| ENT-017 | audit_logs | Administration |

Future module boundaries shall
receive architecture review
before implementation.

The existing ten MVP business
entities shall remain unchanged
by this conceptual extension.

### 17.5 Future Capability Roadmap

| Capability | Proposed Release Scope |
|---|---|
| Core catalog and comparison | MVP |
| Semantic and AI-assisted discovery | MVP |
| Historical price tracking | v1.1 |
| Watchlists | v1.1 |
| Target price alerts | v1.1 |
| Notification delivery | v1.1 |
| Vendor management | v1.2 |
| Extended administrative auditing | Post-MVP |
| Extended analytics | v1.3 |

The roadmap represents the
initial planning direction.

Final release allocation shall
follow the approved product
roadmap and requirement priorities.

### 17.6 Future Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ WATCHLISTS : owns
    WATCHLISTS ||--o{ WATCHLIST_ITEMS : contains
    PRODUCT_VARIANTS ||--o{ WATCHLIST_ITEMS : references

    OFFERS ||--o{ PRICE_HISTORY : records

    USERS ||--o{ PRICE_ALERTS : defines
    PRODUCT_VARIANTS ||--o{ PRICE_ALERTS : monitors

    USERS ||--o{ NOTIFICATIONS : receives
    PRICE_ALERTS |o--o{ NOTIFICATIONS : triggers

    USERS ||--o{ VENDOR_MEMBERSHIPS : holds
    MERCHANTS ||--o{ VENDOR_MEMBERSHIPS : authorizes

    USERS |o--o{ AUDIT_LOGS : performs
```

The diagram represents proposed
future relationships.

Physical key definitions,
nullability, deletion policies,
and indexes shall be finalized
during the relevant feature design.

### 17.7 ENT-011 - Price History

The price_history entity shall
support historical commercial
offer observations.

The offers table shall continue
to represent the latest accepted
commercial listing state.

Historical observations shall
remain independently retrievable.

Candidate attributes:

| Column | Proposed Type | Responsibility |
|---|---|---|
| id | UUID | Historical record identifier |
| offer_id | UUID | Referenced offer |
| price | NUMERIC(12,2) | Observed product price |
| currency | VARCHAR(3) | Observation currency |
| shipping_cost | NUMERIC(12,2) | Observed shipping amount |
| availability_status | VARCHAR(32) | Observed availability |
| verification_status | VARCHAR(32) | Verification state |
| is_demo | BOOLEAN | Demonstration classification |
| observed_at | TIMESTAMPTZ | Commercial observation time |
| created_at | TIMESTAMPTZ | Persistence timestamp |

The proposed attributes are
subject to provenance, retention,
and historical identity review.

### 17.8 Price History Business Rules

Historical price records shall:

- Preserve the observed monetary values.
- Preserve the observation timestamp.
- Preserve the applicable currency.
- Distinguish unknown shipping from zero.
- Preserve demonstration classification.
- Remain associated with an offer.
- Avoid unsupported historical claims.
- Support controlled retention policies.

Historical records shall normally
be append-oriented.

Corrections shall use an explicitly
documented correction policy.

Historical data shall not be
silently overwritten.

### 17.9 Current Offer and Historical Observation

```mermaid
flowchart TD
    Input["Incoming offer observation"]
    Validate["Validate listing identity and observation"]
    Lock["Coordinate current offer state"]
    Compare{"Newer accepted observation?"}
    History["Insert historical observation"]
    Current["Update current offer"]
    Commit["Commit transaction"]
    Other["Apply duplicate or late observation policy"]

    Input --> Validate
    Validate --> Lock
    Lock --> Compare

    Compare -->|Yes| History
    History --> Current
    Current --> Commit

    Compare -->|No| Other
```

The initial proposed approach
shall persist each accepted
new observation and update
the current offer atomically.

The first accepted offer
observation shall also be
considered for historical storage.

Late observations and conflicting
equal timestamps shall follow
a separate reviewed policy.

### 17.10 Price History Identity

A proposed initial observation
identity may use:

    offer_id
    observed_at

This identity shall be reviewed
against actual source behavior.

Some sources may provide multiple
distinct observations with the
same timestamp.

A stable source observation
identifier may be required.

The final uniqueness policy
shall prevent unintended
duplicate observations without
discarding legitimate corrections.

### 17.11 Price History Query Strategy

Representative historical query:

```sql
SELECT
    observed_at,
    price,
    currency
FROM price_history
WHERE offer_id = :offer_id
  AND observed_at >= :start_at
  AND observed_at < :end_at
ORDER BY observed_at ASC, id ASC;
```

Candidate index:

```sql
CREATE INDEX ix_price_history_offer_observed
ON price_history (
    offer_id,
    observed_at,
    id
);
```

The query and index are
conceptual examples.

Historical comparisons shall
preserve currency compatibility,
source eligibility, and demo
classification.

### 17.12 Price History Partitioning

Time-based PostgreSQL partitioning
may be evaluated when historical
observation volume justifies it.

Potential partitioning attribute:

    observed_at

Potential partition intervals:

- Monthly.
- Quarterly.
- Yearly.

The partition interval shall
depend on measured data volume,
retention requirements, and
query patterns.

Partitioning shall not be
introduced automatically.

If observed_at becomes a
partition key, the primary
key and uniqueness design
shall be reviewed against
PostgreSQL partitioned table
constraint requirements.

### 17.13 ENT-012 - Watchlists

The watchlists entity shall
represent user-owned collections
of saved product configurations.

Candidate attributes:

| Column | Proposed Type | Responsibility |
|---|---|---|
| id | UUID | Watchlist identifier |
| user_id | UUID | Owning application user |
| name | VARCHAR(255) | Watchlist display name |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Modification timestamp |

A user may own multiple
watchlists if supported by
the approved feature contract.

Watchlist ownership shall be
verified during every protected
read and write operation.

### 17.14 ENT-013 - Watchlist Items

The watchlist_items entity
shall associate watchlists with
saved product variants.

Candidate attributes:

| Column | Proposed Type | Responsibility |
|---|---|---|
| id | UUID | Watchlist item identifier |
| watchlist_id | UUID | Owning watchlist |
| variant_id | UUID | Saved product configuration |
| created_at | TIMESTAMPTZ | Time added |

Candidate uniqueness rule:

```sql
UNIQUE (
    watchlist_id,
    variant_id
)
```

The same product variant may
appear in different watchlists.

Duplicate entries within one
watchlist shall be prevented.

### 17.15 Watchlist Business Rules

Watchlist operations shall:

- Require authenticated access.
- Verify watchlist ownership.
- Prevent unauthorized user access.
- Prevent duplicate saved variants.
- Preserve saved configuration identity.
- Handle archived products explicitly.
- Handle inactive variants explicitly.

Saved product references shall
not be silently reassigned to
different configurations.

A saved variant that becomes
unavailable may remain visible
with an appropriate status.

### 17.16 Watchlist Deletion Strategy

Deleting a user-owned watchlist
may remove its dependent
watchlist_items through a
controlled cascading relationship.

Deleting a watchlist shall not
delete products, variants,
merchants, or offers.

Physical variant deletion shall
consider existing watchlist
references.

The exact account deletion
policy shall receive privacy
and retention review.

### 17.17 ENT-014 - Price Alerts

The price_alerts entity shall
represent user-defined target
price monitoring rules.

Candidate attributes:

| Column | Proposed Type | Responsibility |
|---|---|---|
| id | UUID | Price alert identifier |
| user_id | UUID | Owning application user |
| variant_id | UUID | Monitored product variant |
| target_price | NUMERIC(12,2) | User-defined threshold |
| currency | VARCHAR(3) | Target currency |
| is_active | BOOLEAN | Monitoring eligibility |
| last_evaluated_at | TIMESTAMPTZ | Most recent completed evaluation |
| last_triggered_at | TIMESTAMPTZ | Most recent trigger |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Modification timestamp |

The final alert contract shall
define whether users monitor
item price or total cost.

The initial candidate rule
shall use a positive CHF
target price.

### 17.18 Price Alert Constraints

Proposed row-level constraints:

```sql
CHECK (
    target_price > 0
    AND target_price < 'Infinity'::numeric
)
```

The application shall validate:

- Currency compatibility.
- User ownership.
- Variant identity.
- Offer eligibility.
- Source approval.
- Observation freshness.
- Demonstration classification.
- Applicable notification preferences.

A demo offer shall not
trigger a real commercial
notification.

An isolated demonstration
notification mode may be
introduced for portfolio testing.

### 17.19 Price Alert Evaluation Workflow

```mermaid
flowchart TD
    Schedule["Scheduled alert evaluation"]
    Alerts["Retrieve active alert rules"]
    Offers["Retrieve eligible current offers"]
    Compare{"Target condition satisfied?"}
    Dedup["Check trigger identity and policy"]
    Notification["Create notification record"]
    Skip["Continue monitoring"]

    Schedule --> Alerts
    Alerts --> Offers
    Offers --> Compare

    Compare -->|Yes| Dedup
    Compare -->|No| Skip

    Dedup --> Notification
```

The evaluation process shall
not rely on an AI-generated
estimate of product prices.

The authoritative Offers Module
shall determine whether the
target condition is satisfied.

### 17.20 Alert Deduplication Strategy

Repeated evaluation of the
same qualifying offer shall
not produce unrestricted
duplicate notifications.

The final alert policy shall
define:

- One-time alerts.
- Repeated alerts.
- Threshold crossing behavior.
- Cooldown periods.
- Alert reactivation.
- Stable trigger identity.
- Notification preferences.

The last_triggered_at column
alone shall not be considered
a complete deduplication mechanism.

Concurrent evaluations shall
use a transactionally protected
trigger identity or equivalent
approved mechanism.

### 17.21 ENT-015 - Notifications

The notifications entity shall
represent user-facing notification
records and their delivery state.

Candidate attributes:

| Column | Proposed Type | Responsibility |
|---|---|---|
| id | UUID | Notification identifier |
| user_id | UUID | Recipient user |
| price_alert_id | UUID, nullable | Associated alert |
| notification_type | VARCHAR(64) | Notification category |
| channel | VARCHAR(32) | Delivery channel |
| status | VARCHAR(32) | Delivery lifecycle state |
| deduplication_key | VARCHAR(255) | Stable notification identity |
| payload | JSONB | Validated notification content |
| sent_at | TIMESTAMPTZ, nullable | Delivery submission time |
| read_at | TIMESTAMPTZ, nullable | In-app read time |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Modification timestamp |

The final representation shall
distinguish logical notifications
from individual delivery attempts.

Multiple delivery channels may
require a separate technical
delivery-attempt entity.

### 17.22 Notification Lifecycle

Proposed delivery states:

| Status | Meaning |
|---|---|
| pending | Notification is awaiting processing. |
| processing | Delivery work has been claimed. |
| sent | Delivery has reached the defined success boundary. |
| failed | Delivery attempt failed. |
| cancelled | Notification will not be delivered. |

Representative lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing
    Pending --> Cancelled
    Processing --> Sent
    Processing --> Failed
    Failed --> Pending: Approved retry
    Failed --> Cancelled
```

The final definition of sent
shall distinguish provider
acceptance from confirmed
recipient delivery where applicable.

Read status shall remain
independent of delivery status.

### 17.23 Notification Reliability

Notification delivery shall
support:

- Controlled retry policies.
- Stable deduplication keys.
- Failure classification.
- Delivery timeout handling.
- Recipient authorization.
- Preference and consent validation.
- Controlled retention.

Repeated external delivery
attempts shall not be assumed
to provide exactly-once delivery.

A durable event coordination
mechanism may be introduced
when notification delivery
is implemented.

### 17.24 ENT-016 - Vendor Memberships

The vendor_memberships entity
shall associate authenticated
application users with authorized
merchant organizations.

Candidate attributes:

| Column | Proposed Type | Responsibility |
|---|---|---|
| id | UUID | Membership identifier |
| user_id | UUID | Application user |
| merchant_id | UUID | Authorized merchant |
| membership_role | VARCHAR(32) | Merchant-specific permission scope |
| status | VARCHAR(32) | Membership lifecycle state |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Modification timestamp |

Candidate uniqueness rule:

```sql
UNIQUE (
    user_id,
    merchant_id
)
```

The final membership model
shall define whether multiple
simultaneous merchant-specific
roles are required.

### 17.25 Vendor Authorization Architecture

Vendor access shall require:

- A valid authenticated identity.
- An enabled local user account.
- An approved application role.
- An active merchant membership.
- An eligible merchant organization.
- Authorization for the requested operation.
- Verification of resource ownership.

A global vendor role shall
not automatically authorize
access to every merchant.

The membership relationship
shall establish the approved
merchant-specific resource scope.

### 17.26 Vendor Resource Isolation

```mermaid
flowchart TD
    Request["Vendor request"]
    Identity["Validate authenticated identity"]
    Role["Validate application role"]
    Membership["Resolve active merchant membership"]
    Ownership{"Resource belongs to authorized merchant?"}
    Allow["Execute authorized operation"]
    Deny["Reject request"]

    Request --> Identity
    Identity --> Role
    Role --> Membership
    Membership --> Ownership

    Ownership -->|Yes| Allow
    Ownership -->|No| Deny
```

The Offers Module shall
enforce merchant ownership
when creating or modifying
commercial records.

A merchant identifier supplied
by the client shall not be
trusted without authorization.

### 17.27 Vendor Row-Level Security

PostgreSQL Row-Level Security
may be evaluated as an
additional vendor isolation
mechanism.

The design shall consider:

- Application identity propagation.
- Trusted merchant context.
- Transaction-local configuration.
- Database connection pooling.
- Table ownership.
- Policy bypass privileges.
- Cross-merchant access testing.

RLS shall complement rather
than replace application
authorization.

No vendor RLS policy shall
be introduced before the
authorization model is reviewed.

### 17.28 ENT-017 - Audit Logs

The audit_logs entity shall
support persistent records
of selected administrative
and security-relevant events.

Candidate attributes:

| Column | Proposed Type | Responsibility |
|---|---|---|
| id | UUID | Audit event identifier |
| actor_user_id | UUID, nullable | Associated local user |
| actor_type | VARCHAR(32) | User or system actor |
| action | VARCHAR(128) | Recorded business action |
| resource_type | VARCHAR(64) | Affected resource category |
| resource_id | VARCHAR(255) | Affected resource identifier |
| request_id | VARCHAR(128) | Correlation identifier |
| outcome | VARCHAR(32) | Operation outcome |
| metadata | JSONB | Restricted event metadata |
| occurred_at | TIMESTAMPTZ | Event occurrence time |
| created_at | TIMESTAMPTZ | Persistence timestamp |

Resource identifiers may
reference different entity
types.

Polymorphic resource references
shall not be represented as
ordinary foreign keys without
an explicit design.

### 17.29 Audit Logging Business Rules

Audit events shall record:

- The applicable actor.
- The performed action.
- The affected resource.
- The event timestamp.
- The operation outcome.
- Relevant correlation information.

Audit records shall not
contain unrestricted copies
of sensitive application data.

Passwords, tokens, database
credentials, and unnecessary
personal information shall
be excluded.

The system shall distinguish
successful business changes
from rejected or failed
operation attempts.

### 17.30 Audit Record Integrity

Audit records shall normally
be append-oriented.

Ordinary application identities
shall not receive unrestricted
audit record modification
or deletion privileges.

Successful business operations
may persist corresponding audit
events in the same transaction
where atomicity is required.

Failed operation attempts may
require a separate logging
mechanism because the business
transaction may be rolled back.

Append-oriented application
behavior shall not be described
as complete tamper-proof storage.

Additional tamper-evident or
external audit storage may
be evaluated where required.

### 17.31 Future Foreign Key Candidates

| ID | Child Reference | Parent Reference | Proposed ON DELETE |
|---|---|---|---|
| EXT-FK-001 | price_history.offer_id | offers.id | RESTRICT |
| EXT-FK-002 | watchlists.user_id | users.id | RESTRICT |
| EXT-FK-003 | watchlist_items.watchlist_id | watchlists.id | CASCADE |
| EXT-FK-004 | watchlist_items.variant_id | product_variants.id | RESTRICT |
| EXT-FK-005 | price_alerts.user_id | users.id | RESTRICT |
| EXT-FK-006 | price_alerts.variant_id | product_variants.id | RESTRICT |
| EXT-FK-007 | notifications.user_id | users.id | RESTRICT |
| EXT-FK-008 | notifications.price_alert_id | price_alerts.id | SET NULL |
| EXT-FK-009 | vendor_memberships.user_id | users.id | RESTRICT |
| EXT-FK-010 | vendor_memberships.merchant_id | merchants.id | RESTRICT |
| EXT-FK-011 | audit_logs.actor_user_id | users.id | SET NULL |

The proposed policies shall
receive privacy, retention,
and business lifecycle review.

SET NULL shall only be used
with nullable foreign keys.

Account deletion shall follow
an explicitly authorized
cross-entity cleanup or
anonymization process.

### 17.32 Future Index Candidates

| Entity | Candidate Access Pattern |
|---|---|
| price_history | offer_id, observed_at, id |
| watchlists | user_id |
| watchlist_items | watchlist_id, variant_id |
| price_alerts | variant_id, is_active |
| price_alerts | user_id |
| notifications | user_id, created_at |
| notifications | status, created_at |
| vendor_memberships | user_id, merchant_id |
| vendor_memberships | merchant_id |
| audit_logs | occurred_at |
| audit_logs | resource_type, resource_id, occurred_at |

The final index inventory
shall follow implemented
query patterns and measured
performance requirements.

Indexes shall not be created
before their corresponding
entities are implemented.

### 17.33 Technical Infrastructure Extensions

Future application capabilities
may require technical storage
structures in addition to
business entities.

Potential candidates include:

| Candidate | Responsibility |
|---|---|
| outbox_events | Durable business event publication |
| idempotency_keys | Controlled request deduplication |
| processing_jobs | Background job coordination |
| worker_claims | Durable work ownership and fencing |
| notification_delivery_attempts | Delivery retry tracking |
| sessions | Isolated BFF session persistence |
| search_documents | Derived search projections |

These names are conceptual.

They are not part of the
approved MVP business entity
inventory.

### 17.34 Transactional Outbox

A transactional outbox may
support reliable publication
of business events.

```mermaid
flowchart LR
    Service["Business Service"]
    DB["Local Database Transaction"]
    Business["Business Record"]
    Outbox["Outbox Record"]
    Worker["Delivery Worker"]
    Consumer["Event Consumer"]

    Service --> DB
    DB --> Business
    DB --> Outbox
    Outbox --> Worker
    Worker --> Consumer
```

The authoritative business
change and applicable outbox
record may commit together.

External event delivery shall
occur independently.

The implementation shall
account for repeated delivery,
worker failures, ordering,
and consumer idempotency.

### 17.35 Idempotency Storage Candidate

A dedicated idempotency
record may support operations
that require safe client
request repetition.

Potential attributes include:

- Operation identifier.
- Authorized actor scope.
- Idempotency key.
- Request fingerprint.
- Processing status.
- Stored result reference.
- Expiration timestamp.

The same key shall not
silently authorize unrelated
request content.

Sensitive response data shall
not be stored without a
documented protection policy.

### 17.36 Durable Job Coordination

Background processing may
require durable work ownership.

Potential use cases include:

- Embedding regeneration.
- Price alert evaluation.
- Notification delivery.
- Commercial data imports.
- Data reconciliation.
- Large data backfills.

The job coordination design
shall consider:

- Stable job identity.
- Worker claims.
- Lease expiration.
- Fencing.
- Retry limits.
- Failure recovery.
- Progress tracking.
- Cancellation.

The final storage mechanism
shall follow workload and
infrastructure requirements.

### 17.37 Temporal Integration Candidate

Temporal may be introduced
for durable asynchronous
business workflows.

Potential future workflows:

- Price monitoring.
- Notification delivery.
- Merchant data imports.
- Embedding regeneration.
- Controlled data processing.

Temporal workflow execution
state shall remain separate
from authoritative application
business records.

Activities shall use approved
service operations and
appropriate idempotency
mechanisms.

Temporal shall not be
introduced solely to replace
ordinary local database
transactions.

The initial MVP shall not
require Temporal infrastructure.

### 17.38 Redis Integration Candidate

Redis may be evaluated for:

- Short-lived result caching.
- Controlled rate limiting.
- Temporary coordination.
- Session storage.
- Expensive query result reuse.

PostgreSQL shall remain
authoritative for persisted
business information.

Cached results shall receive
explicit expiration and
invalidation policies.

Cache failure shall not
silently bypass authorization
or commercial eligibility.

Redis shall not become an
unreviewed substitute for
durable business persistence.

### 17.39 Future Search Projections

Derived search representations
may combine information from
multiple catalog entities.

Potential storage candidates
include:

- Materialized views.
- Dedicated search document tables.
- Controlled cached projections.
- External search infrastructure.

The selected representation
shall preserve:

- Source ownership.
- Current content identity.
- Refresh behavior.
- Eligibility validation.
- Failure recovery.

No future search projection
shall independently establish
authoritative commercial facts.

### 17.40 Future Analytics Strategy

Analytical workloads may
include:

- Product discovery trends.
- Search relevance evaluation.
- Offer coverage.
- Price changes.
- Merchant activity.
- AI response quality.
- Notification performance.

Analytical processing shall
avoid unnecessary impact
on transactional workloads.

Future reporting may use
approved derived datasets,
read replicas, or dedicated
analytical infrastructure.

Personal information shall
receive appropriate minimization
and access restrictions.

### 17.41 Future Schema Migration Strategy

Future entities shall be
introduced through reviewed
Alembic revisions.

The implementation sequence
shall consider:

1. Approved feature requirements.
2. Updated architecture documents.
3. Final entity definitions.
4. Relationship and constraint review.
5. Security and privacy assessment.
6. Migration development.
7. Integration testing.
8. Performance evaluation.
9. Controlled release.

Existing MVP data shall remain
compatible with approved
migration transitions.

### 17.42 Extension Dependency Roadmap

| Extension | Principal Dependencies |
|---|---|
| Price history | Offers and source identity |
| Watchlists | Users and product variants |
| Watchlist items | Watchlists and product variants |
| Price alerts | Users, variants, eligible offers |
| Notifications | Users, alert rules, delivery infrastructure |
| Vendor memberships | Users, merchants, authorization |
| Audit logs | Application operations and actor context |
| Outbox | Transactional event-producing operations |
| Temporal | Stable services and idempotent operations |
| Redis | Measured caching or coordination requirements |

Dependencies shall guide
feature sequencing.

Technical infrastructure may
be introduced earlier when
a mandatory MVP requirement
cannot otherwise be satisfied.

Such changes shall receive
explicit architecture review.

### 17.43 Future Extension Test Inventory

| ID | Test Scenario | Expected Result |
|---|---|---|
| EXT-T001 | Store accepted offer observation. | Historical and current records remain consistent. |
| EXT-T002 | Receive duplicate price observation. | No unintended duplicate history. |
| EXT-T003 | Receive older commercial observation. | Current offer is not incorrectly overwritten. |
| EXT-T004 | Retrieve history with mixed currencies. | Incompatible values are not directly compared. |
| EXT-T005 | Create user-owned watchlist. | Correct ownership established. |
| EXT-T006 | Insert duplicate watchlist item. | Rejected or resolved idempotently. |
| EXT-T007 | Access another user's watchlist. | Denied. |
| EXT-T008 | Delete watchlist. | Dependent items removed without deleting catalog data. |
| EXT-T009 | Create invalid target price. | Rejected. |
| EXT-T010 | Evaluate qualifying eligible offer. | Applicable alert is triggered. |
| EXT-T011 | Evaluate demo offer for real alert. | No real commercial notification. |
| EXT-T012 | Repeat identical alert evaluation concurrently. | Duplicate trigger effects prevented. |
| EXT-T013 | Fail notification provider request. | Controlled failure and retry behavior. |
| EXT-T014 | Access another merchant's offer as vendor. | Denied. |
| EXT-T015 | Disable vendor membership. | Subsequent protected vendor access denied. |
| EXT-T016 | Record authorized administrative change. | Expected audit event persisted. |
| EXT-T017 | Attempt unauthorized audit modification. | Denied. |
| EXT-T018 | Retry asynchronous processing operation. | Business idempotency preserved. |
| EXT-T019 | Lose worker ownership during processing. | Obsolete worker cannot finalize protected state. |
| EXT-T020 | Apply future extension migration. | Existing MVP data remains valid. |

These scenarios represent future
implementation requirements.

They are not part of an
executed test suite.

### 17.44 Future Extension Traceability

| Capability | Related Requirements |
|---|---|
| Watchlists | FR-023 |
| Historical prices | FR-024 |
| Target price monitoring | FR-025 |
| Price alerts | FR-026 |
| Asynchronous processing | FR-027 |
| Vendor resource access | FR-028 |
| Vendor offer modification | FR-029 |
| Commercial data imports | FR-030 |
| Administrative auditing | FR-032 |
| Administrative analytics | FR-033 |
| AI evaluation reporting | FR-034 |

Exact scope and priority
shall be verified against
the approved SRS.

A post-MVP entity shall not
be used to defer a mandatory
MVP requirement.

### 17.45 Future Extension Risks

| ID | Risk | Proposed Mitigation |
|---|---|---|
| EXT-RISK-001 | Unbounded price history growth | Retention and workload-driven partitioning |
| EXT-RISK-002 | Duplicate price notifications | Stable trigger identity and idempotency |
| EXT-RISK-003 | Cross-merchant access | Explicit membership authorization |
| EXT-RISK-004 | Unnecessary personal data retention | Privacy and deletion policies |
| EXT-RISK-005 | Stale cached commercial information | Invalidation and authoritative validation |
| EXT-RISK-006 | Duplicate external workflow effects | Idempotent service operations |
| EXT-RISK-007 | Excessive infrastructure complexity | Incremental architecture adoption |
| EXT-RISK-008 | Breaking schema evolution | Reviewed compatible migrations |
| EXT-RISK-009 | Uncontrolled audit data exposure | Restricted metadata and privileges |
| EXT-RISK-010 | Inconsistent historical provenance | Immutable observation identity and source policy |

### 17.46 Open Future Decisions

| Decision | Resolution Stage |
|---|---|
| Price observation identity | Price history design |
| Historical retention period | Operational and privacy review |
| History partitioning | Performance evaluation |
| Watchlist cardinality and limits | Watchlist feature design |
| Alert price calculation basis | Alert contract design |
| Notification delivery channels | Notification implementation |
| Trigger deduplication policy | Alert implementation |
| Vendor membership role model | Vendor authorization design |
| Vendor RLS adoption | Vendor security review |
| Audit retention and protection | Administrative architecture |
| Temporal adoption | Asynchronous workload review |
| Redis adoption | Measured infrastructure need |
| Technical storage inventory | Feature-specific architecture review |

### 17.47 Future Extension Design Decisions

| Design Area | Proposed Selection |
|---|---|
| Extension approach | Incremental |
| Business entities | Seven identified future entities |
| Historical observations | Append-oriented records |
| Watchlist identity | User-owned collections |
| Alert evaluation | Authoritative eligible offers |
| Notifications | Controlled lifecycle and deduplication |
| Vendor authorization | Merchant-specific membership |
| Audit records | Restricted append-oriented storage |
| Workflow orchestration | Temporal candidate |
| Caching | Redis candidate |
| Schema management | Reviewed Alembic migrations |
| Partitioning | Workload-driven |
| Technical entities | Explicit architecture approval |

### 17.48 Future Extension Review Checklist

- [ ] Seven future business entities are identified.
- [ ] MVP and future schema boundaries are clear.
- [ ] Historical observation semantics are documented.
- [ ] Watchlist ownership is documented.
- [ ] Alert evaluation uses authoritative commercial data.
- [ ] Notification reliability requirements are identified.
- [ ] Vendor resource isolation is documented.
- [ ] Audit record protection is documented.
- [ ] Future foreign key candidates are documented.
- [ ] Privacy and retention decisions are identified.
- [ ] Technical infrastructure remains separately classified.
- [ ] Temporal and Redis adoption remain justified by requirements.
- [ ] Future extension risks are documented.
- [ ] Mandatory MVP requirements are not deferred.

### 17.49 References

- PostgreSQL Table Partitioning:
  https://www.postgresql.org/docs/current/ddl-partitioning.html

- PostgreSQL Constraints:
  https://www.postgresql.org/docs/current/ddl-constraints.html

- Temporal Documentation:
  https://docs.temporal.io/

- Redis Documentation:
  https://redis.io/docs/latest/

### 17.50 Future Extension Summary

SmartShop AI shall support
incremental database expansion
through the existing normalized
relational foundation.

Historical pricing, watchlists,
alerts, notifications, vendor
memberships, and administrative
audit records represent planned
future capabilities.

Technical infrastructure shall
be introduced only when
justified by approved feature
and operational requirements.

All future entity definitions
remain subject to detailed
design, security review,
migration implementation,
and integration testing.

---

## 18. Requirements Traceability and Final Review

### 18.1 Overview

This section defines the requirements
traceability, architectural alignment,
design decision inventory, open
decision register, and final review
criteria for the SmartShop AI
database architecture.

The database design shall remain
consistent with the approved
Software Requirements Specification
and System Design Document.

Completion of this document shall
not be interpreted as completion
of database implementation.

### 18.2 Review Objectives

| ID | Objective |
|---|---|
| REV-OBJ-001 | Verify requirements traceability. |
| REV-OBJ-002 | Verify architecture alignment. |
| REV-OBJ-003 | Verify entity completeness. |
| REV-OBJ-004 | Verify relationship consistency. |
| REV-OBJ-005 | Verify physical schema consistency. |
| REV-OBJ-006 | Verify business integrity rules. |
| REV-OBJ-007 | Verify security architecture. |
| REV-OBJ-008 | Verify search and vector design alignment. |
| REV-OBJ-009 | Verify transaction and migration strategies. |
| REV-OBJ-010 | Document unresolved design decisions. |
| REV-OBJ-011 | Identify database implementation risks. |
| REV-OBJ-012 | Establish the database design quality gate. |

### 18.3 Related Architecture Documents

| Document | Responsibility |
|---|---|
| SRS.md | Functional and non-functional requirements |
| SDD.md | System architecture and component design |
| ERD.md | Database architecture and data integrity |
| ADR documents | Architecture decision justification |
| Sprint documentation | Implementation planning and delivery tracking |

The final review shall use
the actual approved document
versions from the repository.

Document version references
shall not be inferred solely
from draft filenames.

### 18.4 Requirements Traceability Strategy

Database design elements shall
be associated with applicable
system requirements.

Traceability shall distinguish:

- Direct database support.
- Application-level support.
- Supporting infrastructure.
- Future database extensions.
- Requirements outside database scope.

The presence of a requirement
in a traceability matrix shall
not establish implementation
or test completion.

### 18.5 Functional Requirements Traceability Matrix

| Requirement | Capability | Database Design Support | Scope |
|---|---|---|---|
| FR-001 | User registration | users, external identity uniqueness | MVP support |
| FR-002 | Authentication lifecycle | users, identity synchronization | MVP support |
| FR-003 | Role-based access | Local account state and authorization boundaries | MVP support |
| FR-004 | User profile | users, profile attributes | Priority review |
| FR-005 | Product administration | products, lifecycle constraints | MVP support |
| FR-006 | Catalog and attribute management | categories, brands, variants, identifiers | MVP support |
| FR-007 | Keyword search | Full-text search expressions and indexes | MVP support |
| FR-008 | Structured filtering | Relational predicates and JSONB | MVP support |
| FR-009 | Sorting and pagination | Stable ordering and relevant indexes | MVP support |
| FR-010 | Semantic retrieval | product_embeddings, pgvector | MVP support |
| FR-011 | Autocomplete | Catalog retrieval and future specialized query design | Priority review |
| FR-012 | Offer comparison | offers, merchants, product_variants | MVP support |
| FR-013 | Product specification comparison | Validated variant attributes | MVP support |
| FR-014 | User-defined ranking | Structured attributes and authoritative offer facts | MVP support |
| FR-015 | Commercial availability and provenance | offers, data_sources, timestamps | MVP support |
| FR-016 | Natural language product discovery | Authorized search and catalog retrieval | MVP support |
| FR-017 | Authorized AI tool execution | Restricted database access through services | MVP support |
| FR-018 | Grounded AI recommendations | Authoritative product and offer records | MVP support |
| FR-019 | Recommendation explanation | Retrievable product evidence and provenance | MVP support |
| FR-020 | Missing information handling | Nullable fields and missing JSONB keys | MVP support |
| FR-021 | Response streaming | No dedicated business table required | Application scope |
| FR-022 | AI evaluation | Controlled datasets and evaluation fixtures | Evaluation support |
| FR-023 | Watchlists | watchlists, watchlist_items | Future candidate |
| FR-024 | Historical prices | price_history | Future candidate |
| FR-025 | Target price monitoring | price_alerts | Future candidate |
| FR-026 | Price alerts | price_alerts, notifications | Future candidate |
| FR-027 | Asynchronous processing | Durable job coordination candidates | Scope review |
| FR-028 | Vendor resource access | vendor_memberships | Future candidate |
| FR-029 | Vendor offer updates | vendor_memberships, offers | Future candidate |
| FR-030 | Data imports | data_sources, catalog and offer entities | Extended implementation |
| FR-031 | Administrative authorization | users and application authorization | MVP support |
| FR-032 | Administrative auditing | Operational logs and future audit_logs | Scope review |
| FR-033 | Administrative dashboard | Authoritative database queries | Application support |
| FR-034 | AI evaluation reporting | Evaluation datasets and derived metrics | Extended implementation |
| FR-035 | OCR-related capability | No initial dedicated OCR entity | Future review |
| FR-036 | OCR-related capability | No initial dedicated OCR entity | Future review |
| FR-037 | OCR-related capability | No initial dedicated OCR entity | Future review |
| FR-038 | English language support | Attribute naming and search configuration | MVP support |
| FR-039 | CHF representation | Monetary and currency definitions | MVP support |
| FR-040 | Additional language support | Future localization strategy | Priority review |

This matrix represents the
proposed database support mapping.

Requirement titles, priorities,
release scope, and exact wording
shall be reconciled against
the approved SRS.

Future database entities shall
not imply that every associated
functional requirement may be
deferred automatically.

### 18.6 Mandatory Requirement Coverage

All mandatory SRS requirements
shall receive explicit review.

For each mandatory requirement,
the review shall determine:

- Whether database support is required.
- Which entities provide support.
- Which application services provide support.
- Which constraints preserve integrity.
- Which migrations are required.
- Which tests verify the capability.

Requirements that do not require
a dedicated database table shall
remain traceable to their actual
application or infrastructure
implementation.

No mandatory requirement shall
be considered satisfied solely
because its identifier appears
in this document.

### 18.7 Non-Functional Requirements Alignment

| Design Area | Related Requirements | Database Contribution | ERD Sections |
|---|---|---|---|
| Performance | NFR-001, NFR-002, NFR-003 | Indexes, query plans, pagination | 12, 13 |
| AI latency measurement | NFR-004, NFR-051 | Separate retrieval and provider measurements | 13 |
| Scalability | NFR-005, NFR-006, NFR-007 | Representative datasets and bounded connections | 12, 14, 16 |
| Resource isolation | NFR-008 | Query, connection, and workload limits | 12, 14, 15 |
| Transport security | NFR-009 | Encrypted database communication | 15 |
| Authorization | NFR-010, NFR-015 | Restricted application and database access | 15 |
| Input validation | NFR-011 | Typed values and database constraints | 9, 11 |
| Secret protection | NFR-012 | Environment isolation and secret management | 15, 16 |
| Resource protection | NFR-013 | Database limits supporting application rate limiting | 15 |
| Dependency security | NFR-014, NFR-016 | Controlled dependencies and secure access | 15 |
| Availability | NFR-017, NFR-020 | Controlled failures and lexical search fallback | 13, 14, 15 |
| Retry safety | NFR-018, NFR-019 | Transaction retries and idempotent operations | 14, 17 |
| Recovery | NFR-021 | Backup and restoration strategy | 15, 16 |
| Module boundaries | NFR-027 | Explicit entity ownership | 2, 4 |
| Architecture decisions | NFR-029 | Database decision inventory | 18 |
| Maintainability | NFR-030, NFR-031 | Naming conventions and Alembic migrations | 8, 9, 16 |
| Testability | NFR-032, NFR-033, NFR-035 | Integration tests and CI verification | 14, 16, 18 |
| Benchmark reproducibility | NFR-036 | Controlled generated datasets | 12, 16 |
| Observability | NFR-037, NFR-038, NFR-039 | Database and transaction monitoring | 12, 13, 14, 15 |
| Readiness | NFR-040 | Database connectivity verification | 15, 18 |
| Logging security | NFR-041 | Sensitive information minimization | 15 |
| Privacy | NFR-042, NFR-043, NFR-044, NFR-046 | Data minimization, access and deletion policies | 7, 15, 17 |
| Data licensing | NFR-045 | Source approval and provenance | 7, 15, 16 |
| AI grounding | NFR-047, NFR-048 | Authoritative catalog and offer evidence | 9, 13, 15 |
| AI evaluation | NFR-049, NFR-050 | Controlled evaluation datasets | 13, 16 |
| Portability | NFR-052, NFR-053, NFR-054 | Reproducible database environments | 16 |
| Infrastructure management | NFR-055 | Controlled provisioning and deployment | 15, 16 |


Requirements related exclusively to frontend
accessibility, UI behavior, OpenAPI documentation,
and end-to-end user journeys shall be verified
at their appropriate application layers.

Database design support shall not be interpreted
as complete satisfaction of a system-level
non-functional requirement.

Exact non-functional requirement
identifiers shall be verified
during the final source document
comparison.

### 18.8 Business Rule Alignment

| Business Area | Principal Database Mechanism | Supporting Sections |
|---|---|---|
| Identity uniqueness | Composite unique identity | 8, 9 |
| Account restrictions | Local account status | 7, 9, 15 |
| Product lifecycle | Status and archival constraints | 9, 14 |
| Product configuration | Variant relationship and configuration key | 8, 11 |
| Identifier integrity | Scoped uniqueness and validation | 8, 9 |
| Commercial pricing | Finite positive decimal values | 6, 9 |
| Shipping semantics | Nullable non-negative amount | 7, 9 |
| Source approval | Governance state and references | 9, 14, 15 |
| Demonstration data | Explicit classification | 9, 16 |
| Offer freshness | Observation timestamps and dynamic policy | 7, 9 |
| Catalog eligibility | Authoritative query validation | 9, 13, 14 |
| Mandatory filters | Typed attribute validation | 11, 13 |
| User ranking | Validated structured evidence | 11, 13 |
| AI grounding | Authorized data retrieval | 13, 15 |
| Data licensing | Protected provenance records | 15, 16 |

The final review shall verify
the applicable SRS business
rule identifiers for each area.

### 18.9 Acceptance Criteria Verification

Acceptance criteria shall
be connected to observable
system behavior.

Representative verification
areas include:

- Valid local identity provisioning.
- Authorized catalog modification.
- Product identifier rejection.
- Product filtering correctness.
- Commercial comparison accuracy.
- Mandatory ranking constraints.
- Missing information handling.
- Demonstration data labeling.
- AI recommendation grounding.
- Search and provider fallback.
- Database integrity protection.

The database design review
shall not mark implementation
acceptance criteria as passed.

Acceptance criteria shall be
verified through the implemented
application and test environment.

#### Database-Related Acceptance Criteria Mapping

| Acceptance Criteria | Verification Area | ERD Sections |
|---|---|---|
| AC-001 | Account creation and unique email | 6, 8, 9 |
| AC-003, AC-004 | Authorization and disabled accounts | 9, 15 |
| AC-005 | Authorized catalog modification | 9, 14, 15 |
| AC-006 | Identifier, reference and attribute validation | 8, 9, 11 |
| AC-007 | Published and archived product eligibility | 9, 14 |
| AC-008 | Search, filtering, sorting and pagination | 11, 12 |
| AC-009 | Semantic product retrieval | 13 |
| AC-010 | Offer comparison and provenance | 7, 9, 12 |
| AC-011 | Unknown product attributes | 7, 11 |
| AC-012 | Deterministic ranking and mandatory constraints | 11, 12, 13 |
| AC-014 | Stable pagination ordering | 12 |
| AC-015, AC-016, AC-017, AC-018 | Authorized grounded AI evidence | 13, 15 |
| AC-019, AC-020 | Tool validation and mandatory constraints | 13, 15 |
| AC-021 | Untrusted content and access boundaries | 15 |
| AC-022 | Keyword search during AI provider failure | 13 |
| AC-023 | Reproducible AI evaluation | 13, 16 |
| AC-024, AC-025, AC-026, AC-027, AC-028 | Future watchlists, price history, alerts and retry safety | 17 |
| AC-059, AC-060 | Language and CHF support | 6, 9, 11 |

This matrix identifies the database design
contribution to selected acceptance criteria.

The complete acceptance criteria shall be
verified through their corresponding
application, infrastructure, and test layers.

No acceptance criterion is considered passed
solely because its database design is documented.


### 18.10 SDD Architecture Alignment Matrix

| Architecture Area | SDD Design | ERD Contribution |
|---|---|---|
| Modular monolith | Coordinated application modules | Entity ownership and local transactions |
| Frontend and BFF | Server-side application boundary | No direct core business database access |
| Identity management | Keycloak and local users | External identity uniqueness |
| Catalog Module | Canonical product management | Categories, brands, products, variants, identifiers |
| Offers Module | Merchant and commercial information | Merchants, offers, provenance |
| Search Module | Lexical and semantic retrieval | JSONB, indexes, embeddings |
| AI Assistant | Authorized tool execution | Restricted authoritative retrieval |
| Administration | Protected administrative operations | Lifecycle rules and security controls |
| PostgreSQL | Primary relational persistence | Physical schema and constraints |
| pgvector | Semantic retrieval infrastructure | Derived vector storage |
| Cloud Run | Application deployment | Bounded database connections |
| Cloud SQL | Managed PostgreSQL | Secure database connectivity |
| Secret Manager | Credential protection | Environment-specific database access |
| Cloud Run Jobs | Controlled operational execution | Migration and future batch jobs |
| GitHub Actions | Automated verification | Migration and database integration tests |

The alignment matrix shall
be verified against the
current approved SDD.

### 18.11 MVP Entity Coverage

| Entity ID | Table | Design Ownership |
|---|---|---|
| ENT-001 | users | Identity Module |
| ENT-002 | categories | Catalog Module |
| ENT-003 | brands | Catalog Module |
| ENT-004 | products | Catalog Module |
| ENT-005 | product_variants | Catalog Module |
| ENT-006 | product_identifiers | Catalog Module |
| ENT-007 | merchants | Offers Module |
| ENT-008 | offers | Offers Module |
| ENT-009 | data_sources | Shared data ingestion infrastructure |
| ENT-010 | product_embeddings | Search Module |

Data source write authority
shall be coordinated through
approved application services.

Cross-module references shall
not imply unrestricted ownership
of another module's business
records.

### 18.12 MVP Schema Coverage

The proposed MVP database
design contains:

| Design Element | Proposed Count |
|---|---:|
| Business tables | 10 |
| Business columns | 100 |
| Primary keys | 10 |
| Internal foreign keys | 11 |
| Mandatory foreign keys | 7 |
| Optional foreign keys | 4 |
| Restrictive deletion relationships | 10 |
| Cascading deletion relationships | 1 |
| Business key candidates | 12 |
| Baseline relational indexes | 10 |
| Additional performance index candidates | 10 |
| Future business entities | 7 |

The counts shall be verified
against the actual document
before final approval.

Technical infrastructure tables
and indexes generated by
primary or unique constraints
shall be counted separately
where applicable.

### 18.13 Physical Schema Review

The final physical schema
review shall verify:

- Exact table names.
- Exact column names.
- PostgreSQL data types.
- UUID identifier definitions.
- Numeric precision and scale.
- Character length boundaries.
- Mandatory and optional attributes.
- JSONB object constraints.
- Vector dimension configuration.
- Timestamp types.
- Database defaults.
- Primary and foreign keys.

Examples appearing in later
sections shall remain consistent
with the physical schema or
be clearly identified as
illustrative alternatives.

### 18.14 Relationship Review

The relationship review shall
compare:

- Conceptual cardinalities.
- Logical entity associations.
- Mermaid ERD relationships.
- Physical foreign keys.
- Foreign key nullability.
- Referential actions.
- Business lifecycle conditions.

A draft product may have
zero variants.

A published product shall
have at least one eligible
variant under the publication
business rule.

The database relationship
diagram shall distinguish
structural cardinality from
conditional lifecycle requirements.

### 18.15 Constraint Review

The constraint inventory
shall be reviewed for:

- Primary key uniqueness.
- Foreign key integrity.
- Business identity uniqueness.
- Partial unique index predicates.
- Required attribute enforcement.
- Numeric validity.
- Lifecycle consistency.
- JSONB structural integrity.
- Timestamp validity.
- Embedding readiness.

Cross-entity rules shall
receive explicit transactional
enforcement strategies.

Open uniqueness policies
shall not be represented
as finalized physical
constraints.

### 18.16 Normalization Review

The database architecture
shall target Third Normal Form
for core relational entities.

The final review shall verify:

- Entity responsibility boundaries.
- Candidate key assumptions.
- Principal functional dependencies.
- Elimination of repeating relational groups.
- Controlled derived values.
- JSONB storage boundaries.
- Provenance relationships.
- Intentional redundancy.

Complete formal 3NF or BCNF
compliance shall not be
claimed without sufficient
functional dependency analysis.

### 18.17 JSONB Review

The JSONB review shall verify:

- Category attribute metadata.
- Supported value types.
- Canonical measurement units.
- Unknown information semantics.
- Configuration identity.
- Schema versioning.
- Filter operator allowlists.
- Numeric range validation.
- Controlled schema evolution.
- ORM change tracking.

The final design shall
preserve relational business
facts outside unrestricted
JSONB documents.

### 18.18 Index Review

The index review shall verify:

- Primary key index coverage.
- Business uniqueness indexes.
- Foreign key access patterns.
- Composite index ordering.
- Partial index predicates.
- JSONB operator classes.
- Safe expression indexes.
- Full-text search expressions.
- Vector index compatibility.
- Redundancy and maintenance costs.

Performance candidates shall
remain distinct from mandatory
integrity indexes.

Index effectiveness shall
be verified during implementation.

### 18.19 Vector Architecture Review

The vector design review
shall verify:

- Provider abstraction.
- Model compatibility.
- Output dimensions.
- Vector data type.
- Distance metric.
- Content fingerprinting.
- Model and configuration identity.
- Embedding lifecycle.
- Refresh consistency.
- Exact retrieval baseline.
- Approximate index evaluation.
- Hybrid retrieval behavior.
- Mandatory filter compliance.
- Provider failure fallback.

Proposed vector parameters
shall remain open until
their applicable implementation
and evaluation decisions
are approved.

### 18.20 Transaction Architecture Review

The transaction review
shall verify:

- Application service transaction ownership.
- Repository participation.
- Isolation level selection.
- Product publication invariants.
- Lock acquisition order.
- Category hierarchy consistency.
- Shared catalog governance.
- Observation timestamp ordering.
- Embedding reservation and completion.
- Retry safety.
- Commit uncertainty handling.
- External side effect boundaries.

Concurrency correctness shall
be verified using independent
PostgreSQL connections.

### 18.21 Security Review

The database security review
shall verify:

- Restricted runtime permissions.
- Separate migration identity.
- Controlled object ownership.
- Environment-specific credentials.
- Encrypted transport.
- Protected secret management.
- Parameterized queries.
- Dynamic query allowlists.
- Application authorization.
- Data classification.
- Personal information protection.
- AI access restrictions.
- Backup and recovery security.

Documentation review shall
not replace effective privilege
testing or security verification.

### 18.22 Migration and Seed Review

The migration and seed
strategy shall be reviewed for:

- Reproducible database initialization.
- Alembic revision consistency.
- Extension dependencies.
- Compatible schema evolution.
- Constraint migration safety.
- Controlled backfills.
- Migration execution serialization.
- CI verification.
- Synthetic dataset labeling.
- Dataset reproducibility.
- Test environment isolation.
- Seed idempotency.
- Recovery procedures.

No migration shall be marked
as successfully executed
without actual execution evidence.

### 18.23 Future Extension Review

Future extensions shall
be reviewed for:

- Correct release scope.
- Compatibility with existing entities.
- Explicit ownership.
- Candidate relationships.
- Privacy and retention requirements.
- Notification reliability.
- Vendor resource isolation.
- Technical infrastructure dependencies.
- Incremental migration requirements.

Future designs shall remain
conceptual until feature-specific
requirements and architecture
decisions are approved.

### 18.24 Database Design Decision Inventory

| ID | Design Decision | Proposed Selection | Section |
|---|---|---|---|
| DB-DEC-001 | Primary database | PostgreSQL | 1, 6 |
| DB-DEC-002 | Initial architecture | Shared modular-monolith database | 3, 4 |
| DB-DEC-003 | MVP business scope | Ten business entities | 2 |
| DB-DEC-004 | Internal identifiers | UUID | 6, 8 |
| DB-DEC-005 | Identifier generation | Application-side UUID v4 | 8 |
| DB-DEC-006 | Monetary representation | NUMERIC(12,2) | 6, 9 |
| DB-DEC-007 | Currency scope | CHF public comparison | 9 |
| DB-DEC-008 | Timestamp representation | TIMESTAMPTZ | 6 |
| DB-DEC-009 | External identity | Issuer and subject | 8 |
| DB-DEC-010 | Default deletion behavior | RESTRICT | 8 |
| DB-DEC-011 | Derived embedding deletion | Controlled CASCADE | 8 |
| DB-DEC-012 | Product lifecycle | Draft, published, archived | 9 |
| DB-DEC-013 | Configuration uniqueness | Partial unique index | 9, 11 |
| DB-DEC-014 | External listing uniqueness | Scoped partial unique index | 9 |
| DB-DEC-015 | GTIN representation | Canonical GTIN-14 | 9 |
| DB-DEC-016 | Normalization target | 3NF | 10 |
| DB-DEC-017 | Flexible attributes | JSONB | 11 |
| DB-DEC-018 | Attribute metadata | Versioned category definitions | 11 |
| DB-DEC-019 | Unknown specifications | Omitted JSON keys | 11 |
| DB-DEC-020 | Configuration fingerprint | SHA-256 | 11 |
| DB-DEC-021 | Relational indexing | B-tree | 12 |
| DB-DEC-022 | JSONB indexing | GIN, jsonb_ops candidate | 12 |
| DB-DEC-023 | Lexical retrieval | PostgreSQL full-text search | 12 |
| DB-DEC-024 | Vector infrastructure | pgvector | 13 |
| DB-DEC-025 | Embedding dimensions | 768, candidate | 13 |
| DB-DEC-026 | Similarity metric | Cosine distance | 13 |
| DB-DEC-027 | Initial vector retrieval | Exact search | 13 |
| DB-DEC-028 | Approximate index | HNSW candidate | 13 |
| DB-DEC-029 | Hybrid retrieval | RRF candidate | 13 |
| DB-DEC-030 | Embedding refresh | Content fingerprint and invalidation | 13 |
| DB-DEC-031 | Transaction isolation | READ COMMITTED | 14 |
| DB-DEC-032 | Aggregate consistency | Parent product locking | 14 |
| DB-DEC-033 | Shared catalog coordination | Transaction advisory lock candidate | 14 |
| DB-DEC-034 | Offer update ordering | Observation timestamps | 14 |
| DB-DEC-035 | Transaction ownership | Application service layer | 14 |
| DB-DEC-036 | Runtime privileges | Least privilege | 15 |
| DB-DEC-037 | Migration privileges | Separate migration identity | 15 |
| DB-DEC-038 | Production authentication | Cloud SQL IAM candidate | 15 |
| DB-DEC-039 | Database migration tool | Alembic | 16 |
| DB-DEC-040 | Initial catalog data | Synthetic dataset | 16 |
| DB-DEC-041 | Schema evolution | Expand and contract | 16 |
| DB-DEC-042 | Future history | Append-oriented observations | 17 |
| DB-DEC-043 | Future workflows | Temporal candidate | 17 |
| DB-DEC-044 | Future caching | Redis candidate | 17 |

The inventory represents
documented design selections
and candidate decisions.

It does not replace formal
Architecture Decision Records.

### 18.25 Architecture Decision Record Candidates

The following ADR candidates
shall receive review during
SSAI-005.

| Candidate | Decision Area | Related Database Decisions |
|---|---|---|
| DB-ADR-C01 | PostgreSQL and shared database architecture | DB-DEC-001, 002 |
| DB-ADR-C02 | Internal identity and UUID generation | DB-DEC-004, 005, 009 |
| DB-ADR-C03 | Data lifecycle and referential actions | DB-DEC-010 through 012 |
| DB-ADR-C04 | Hybrid relational and JSONB modeling | DB-DEC-016 through 020 |
| DB-ADR-C05 | Lexical search and database indexing | DB-DEC-021 through 023 |
| DB-ADR-C06 | Vector infrastructure and model configuration | DB-DEC-024 through 028 |
| DB-ADR-C07 | Hybrid retrieval and embedding consistency | DB-DEC-029, 030 |
| DB-ADR-C08 | Transaction and concurrency strategy | DB-DEC-031 through 035 |
| DB-ADR-C09 | Database security and role separation | DB-DEC-036 through 038 |
| DB-ADR-C10 | Migration management and schema evolution | DB-DEC-039, 041 |
| DB-ADR-C11 | Synthetic data and provenance strategy | DB-DEC-040 |
| DB-ADR-C12 | Deferred workflow and caching infrastructure | DB-DEC-043, 044 |

ADR candidate identifiers
are temporary planning references.

The final ADR numbering
shall follow the project-wide
ADR inventory.

Existing architecture decisions
shall not be duplicated without
a documented reason.

### 18.26 Open Database Decision Register

| ID | Open Decision | Resolution Stage | Implementation Impact |
|---|---|---|---|
| DB-OD-001 | PostgreSQL major version | Infrastructure setup | Database compatibility |
| DB-OD-002 | pgvector extension version | Infrastructure setup | Vector compatibility |
| DB-OD-003 | PostgreSQL driver | Backend setup | Connection management |
| DB-OD-004 | Email normalization and uniqueness | Identity implementation | Identity integrity |
| DB-OD-005 | Brand matching uniqueness | Catalog implementation | Brand identity |
| DB-OD-006 | Complete attribute schema inventory | Catalog implementation | Product validation |
| DB-OD-007 | Identity attributes per category | Catalog implementation | Variant identity |
| DB-OD-008 | Decimal and Unicode canonicalization | Catalog implementation | Deterministic fingerprints |
| DB-OD-009 | Identifier namespace encoding | Catalog implementation | Identifier uniqueness |
| DB-OD-010 | Fallback offer listing identity | Offers implementation | Commercial identity |
| DB-OD-011 | Equal observation timestamp conflicts | Offers implementation | Update consistency |
| DB-OD-012 | Offer freshness thresholds | Comparison implementation | Eligibility |
| DB-OD-013 | Final ranking contract | Ranking implementation | FR-014 |
| DB-OD-014 | Embedding model selection | Semantic search design | Retrieval compatibility |
| DB-OD-015 | Final embedding dimensions | Retrieval evaluation | Physical vector schema |
| DB-OD-016 | Vector normalization strategy | Provider adapter design | Similarity behavior |
| DB-OD-017 | ANN index parameters | Performance evaluation | Recall and latency |
| DB-OD-018 | Hybrid fusion parameters | Search evaluation | Retrieval relevance |
| DB-OD-019 | Embedding worker claims and recovery | Semantic implementation | Generation reliability |
| DB-OD-020 | Catalog lock granularity | Concurrency testing | Integrity and throughput |
| DB-OD-021 | Database connection pool sizing | Deployment design | Resource management |
| DB-OD-022 | Database timeout configuration | Integration testing | Failure handling |
| DB-OD-023 | BFF session storage | Authentication design | Session persistence |
| DB-OD-024 | Keycloak hosting and storage | Identity infrastructure | Deployment isolation |
| DB-OD-025 | Cloud SQL authentication mechanism | Deployment implementation | Database security |
| DB-OD-026 | Complete database privilege manifest | Module implementation | Access control |
| DB-OD-027 | Retention and deletion periods | Privacy and operational review | Data lifecycle |
| DB-OD-028 | Backup and recovery objectives | Operational design | Recovery |
| DB-OD-029 | Benchmark dataset distribution | Performance testing | Measurement quality |
| DB-OD-030 | Migration execution coordination | Deployment implementation | Schema integrity |
| DB-OD-031 | Final seed runner interface | Catalog implementation | Reproducibility |
| DB-OD-032 | Price history observation identity | Future extension design | Historical consistency |
| DB-OD-033 | Notification trigger identity | Future alert design | Delivery deduplication |
| DB-OD-034 | Vendor authorization and RLS | Future vendor design | Merchant isolation |
| DB-OD-035 | Temporal and Redis adoption | Workload-driven architecture review | Infrastructure complexity |

Every open decision shall
receive a responsible owner
and a resolution milestone
before the affected capability
is implemented.

Open decisions affecting
mandatory requirements shall
not remain unresolved beyond
their implementation gates.

### 18.27 Database Risk Register

| ID | Risk | Proposed Mitigation |
|---|---|---|
| DB-RISK-001 | Inconsistent schema documentation | Cross-document review and migration tests |
| DB-RISK-002 | Incorrect product configuration matching | Canonical identity and collision review |
| DB-RISK-003 | Invalid commercial data | Decimal validation and source governance |
| DB-RISK-004 | Stale offer information | Observation-based freshness policy |
| DB-RISK-005 | Unauthorized administrative writes | RBAC and restricted database roles |
| DB-RISK-006 | Cross-entity lifecycle inconsistency | Transactional invariant protection |
| DB-RISK-007 | Category hierarchy cycles | Serialized hierarchy validation |
| DB-RISK-008 | Duplicate external identities | Composite uniqueness and controlled provisioning |
| DB-RISK-009 | Embedding model incompatibility | Explicit configuration identity |
| DB-RISK-010 | Outdated embedding retrieval | Content invalidation and reconciliation |
| DB-RISK-011 | Poor approximate retrieval recall | Exact baseline and ANN benchmarking |
| DB-RISK-012 | Query performance degradation | Measured indexing and execution plan review |
| DB-RISK-013 | Excessive index maintenance | Incremental index selection |
| DB-RISK-014 | Database lock contention | Consistent lock order and bounded transactions |
| DB-RISK-015 | Connection pool exhaustion | Resource limits and short transactions |
| DB-RISK-016 | Destructive migration failure | Reviewed migrations and recovery readiness |
| DB-RISK-017 | Production seed data contamination | Target verification and dedicated credentials |
| DB-RISK-018 | Sensitive data exposure | Data minimization and restricted access |
| DB-RISK-019 | External data licensing violations | Approved source governance |
| DB-RISK-020 | Premature architectural complexity | Deferred infrastructure and incremental delivery |

Risk likelihood, impact,
ownership, and residual
risk shall be assessed
during final architecture
and implementation reviews.

### 18.28 Database Test Inventory Summary

| Test Area | Identifier Prefix | Designed Scenarios |
|---|---|---:|
| Primary and foreign key integrity | KEY-T | 24 |
| Database constraints | DBC-T | 40 |
| Normalization | NORM-T | 15 |
| Product attributes | ATTR-T | 25 |
| Indexing | IDX-T | 25 |
| Vector retrieval | VEC-T | 30 |
| Transactions | TX-T | 35 |
| Database security | SEC-DB-T | 30 |
| Migrations | MIG-T | 25 |
| Seed data | SEED-T | 20 |
| Future extensions | EXT-T | 20 |
| Total | | 289 |

The inventory counts documented
test scenarios in the indicated
sections.

Scenarios may overlap and
shall be consolidated into
an appropriate executable
test suite.

The count does not represent
executed or passing tests.

Earlier section-specific test
records, if present, shall
be included in the final
inventory reconciliation.

### 18.29 Test Implementation Responsibilities

| Test Category | Proposed Implementation |
|---|---|
| Unit tests | pytest |
| Repository tests | SQLAlchemy and PostgreSQL |
| Constraint tests | Real PostgreSQL |
| JSONB tests | Real PostgreSQL |
| Vector storage tests | PostgreSQL and pgvector |
| Concurrency tests | Independent database sessions |
| Migration tests | Alembic and ephemeral databases |
| Security tests | Restricted database identities |
| Retrieval evaluation | Controlled benchmark datasets |
| Provider integration tests | Approved live or mocked adapters |
| Performance tests | Representative workloads |

Database-specific behaviors
shall not be verified solely
through mocked repositories
or SQLite.

### 18.30 Database Design Quality Gates

| Gate ID | Review Area | Acceptance Condition |
|---|---|---|
| DB-QG-001 | Document completeness | All eighteen main sections are present. |
| DB-QG-002 | Requirements alignment | Applicable SRS requirements are mapped and reviewed. |
| DB-QG-003 | Architecture alignment | ERD and SDD contain no unresolved blocking contradictions. |
| DB-QG-004 | Entity consistency | Entity names and responsibilities match across sections. |
| DB-QG-005 | Physical schema | Types, nullability, defaults, and keys are consistent. |
| DB-QG-006 | Relationship integrity | ERD cardinalities and foreign key definitions agree. |
| DB-QG-007 | Business integrity | Constraints and cross-entity rules are documented. |
| DB-QG-008 | Search architecture | JSONB, lexical, and semantic strategies are aligned. |
| DB-QG-009 | Transaction design | Critical concurrency invariants have enforcement designs. |
| DB-QG-010 | Security design | Database permissions and access boundaries are documented. |
| DB-QG-011 | Migration design | Schema evolution and recovery strategies are documented. |
| DB-QG-012 | Future scope | MVP and future capabilities are clearly distinguished. |
| DB-QG-013 | Open decisions | Unresolved implementation decisions are recorded. |
| DB-QG-014 | Diagram validation | Mermaid diagrams render and represent intended relationships. |
| DB-QG-015 | Documentation review | Markdown, references, and examples are reviewed. |

These gates define database
design review acceptance.

Implementation acceptance
shall remain a separate
verification process.

### 18.31 Implementation Quality Gates

| Gate | Required Evidence |
|---|---|
| Schema implementation | Reviewed SQLAlchemy models |
| Migration correctness | Executed Alembic upgrade tests |
| Constraint integrity | PostgreSQL integration test results |
| Transaction safety | Concurrency test results |
| Vector compatibility | Provider and pgvector integration results |
| Security | Effective privilege and authorization tests |
| Search performance | Representative benchmark results |
| Seed reproducibility | Dataset validation and idempotency tests |
| Recovery | Controlled restoration and migration recovery tests |

These gates shall become
applicable when the corresponding
capabilities are implemented.

They shall not be marked
complete during documentation
development.

### 18.32 Cross-Document Consistency Checklist

- [ ] SRS requirement identifiers are verified.
- [ ] SRS mandatory requirement priorities are verified.
- [ ] SDD architecture boundaries are verified.
- [ ] MVP entity inventory matches the SDD.
- [ ] Future entity inventory matches the SDD.
- [ ] Database module ownership is consistent.
- [ ] Product and variant cardinality is consistent.
- [ ] Offer provenance requirements are consistent.
- [ ] Monetary and currency rules are consistent.
- [ ] Authentication and local identity rules are consistent.
- [ ] JSONB attribute validation is consistent.
- [ ] Semantic retrieval requirements are consistent.
- [ ] User-defined ranking remains within approved MVP scope.
- [ ] Database security boundaries are consistent.
- [ ] Session storage exceptions are documented.
- [ ] Deployment and migration responsibilities are consistent.
- [ ] Performance targets are represented as targets, not measured results.
- [ ] Future capabilities do not defer mandatory requirements.

### 18.33 Final Document Review Checklist

- [ ] All eighteen sections are present.
- [ ] Section numbering is consistent.
- [ ] Table names are consistent.
- [ ] Column names are consistent.
- [ ] Data type definitions are consistent.
- [ ] Primary key definitions are consistent.
- [ ] Foreign key definitions are consistent.
- [ ] Constraint identifiers are consistent.
- [ ] Index identifiers are consistent.
- [ ] Mermaid diagrams render successfully.
- [ ] JSON examples are syntactically valid.
- [ ] SQL examples have received technical review.
- [ ] Python examples have received technical review.
- [ ] Illustrative examples are clearly identified.
- [ ] Test inventory counts are verified.
- [ ] Open decisions remain explicitly documented.
- [ ] References are reviewed.
- [ ] Blocking design contradictions are resolved.

### 18.34 Design Completion Status

| Review Area | Initial Status |
|---|---|
| Main document sections | Draft prepared, verification pending |
| MVP entity coverage | Documented, verification pending |
| Conceptual and logical modeling | Documented |
| Physical schema | Proposed |
| Entity relationships | Documented |
| Constraint architecture | Documented |
| Normalization strategy | Documented |
| JSONB strategy | Documented |
| Indexing strategy | Proposed |
| Vector architecture | Proposed |
| Transaction strategy | Proposed |
| Database security | Design documented |
| Migration and seed strategy | Design documented |
| Future extensions | Conceptual |
| SRS traceability | Final verification pending |
| SDD consistency | Final verification pending |
| Diagram validation | Pending evidence |
| Database implementation | Not verified by this document |
| Database integration tests | Not verified by this document |
| Performance benchmarks | Not verified by this document |
| Pull request review | Pending |
| Development branch integration | Pending |

Review statuses shall be
updated only when supporting
evidence becomes available.

### 18.35 SSAI-004 Definition of Done

The database design task
shall be considered complete
when:

- The ERD document contains all required sections.
- The approved MVP entity inventory is documented.
- Relationships and cardinalities are documented.
- The proposed physical schema is documented.
- Constraints and business integrity rules are documented.
- Security and migration strategies are documented.
- Future extensions are distinguished from MVP scope.
- Requirements traceability is reviewed.
- SDD alignment is reviewed.
- Blocking design inconsistencies are resolved.
- Open implementation decisions are recorded.
- The documentation pull request is reviewed.
- The approved changes are merged into the intended branch.

The Definition of Done applies
to database architecture
documentation.

It does not require full
database implementation within
the scope of SSAI-004.

### 18.36 Implementation Handoff

The completed database design
shall provide input for the
following project tasks.

| Task | Responsibility | ERD Contribution |
|---|---|---|
| SSAI-005 | Architecture Decision Records | Decision inventory and open architecture choices |
| SSAI-006 | Local development environment | Configuration and environment requirements |
| SSAI-007 | Monorepo initialization | Backend directory and module boundaries |
| SSAI-008 | Next.js setup | Data consumption and API boundaries |
| SSAI-009 | FastAPI setup | Persistence and application service foundations |
| SSAI-010 | PostgreSQL and Docker | Database infrastructure and extension setup |
| SSAI-011 | Health checks and tests | Database readiness and verification strategy |
| SSAI-012 | CI pipeline | Migration and integration test automation |
| SSAI-013 | Sprint review | Documentation and foundation acceptance |

Feature-specific database
migrations shall follow the
approved implementation
roadmap.

### 18.37 Design Change Management

Future changes to the database
architecture shall consider:

- Existing requirements.
- Existing architecture decisions.
- Migration compatibility.
- Existing business records.
- Application API contracts.
- Security and privacy.
- Transaction integrity.
- Search consistency.
- Operational performance.
- Test coverage.

Significant architecture changes
shall receive ADR review.

Implemented database changes
shall remain traceable through
version-controlled migrations.

### 18.38 Pull Request Review Strategy

The SSAI-004 pull request
shall contain the reviewed
database design documentation.

The review shall verify:

- Correct target branch.
- Appropriate source branch.
- Intended file changes.
- Documentation consistency.
- Absence of unintended files.
- Applicable automated checks.
- Explicit known limitations.
- Relevant issue association.

The task shall not be marked
complete before the required
review and merge are confirmed.

### 18.39 Documentation Limitations

The database design document
defines the proposed application
data architecture.

It does not establish:

- Executed database migrations.
- Deployed PostgreSQL infrastructure.
- Implemented SQLAlchemy models.
- Successful database integration tests.
- Verified database permissions.
- Completed provider integration.
- Measured production performance.
- Completed recovery exercises.
- Implemented future business entities.

These capabilities shall receive
separate implementation and
verification evidence.

### 18.40 Final Architecture Summary

SmartShop AI shall use
PostgreSQL as the authoritative
relational business database.

The initial database design
includes ten MVP business
entities and identifies seven
future business entities.

The architecture combines:

- Normalized relational modeling.
- Stable UUID identifiers.
- Explicit foreign key relationships.
- Business uniqueness constraints.
- Controlled JSONB attributes.
- PostgreSQL lexical search.
- pgvector semantic retrieval.
- Transactional integrity.
- Restricted database access.
- Version-controlled migrations.
- Reproducible synthetic datasets.

The design preserves separation
between authoritative business
records, derived search
representations, and external
AI processing.

### 18.41 Final Review Outcome

Final review status:

    Approved - Initial Database Design Baseline.

The initial database design has undergone
requirements traceability, architecture
alignment, and structural consistency review.

The identified documentation corrections
have been applied.

The database design establishes the initial
foundation for PostgreSQL schema implementation,
SQLAlchemy models, Alembic migrations,
and database integration testing.

The design includes ten MVP business entities
and seven conceptual future business entities.

Open implementation decisions remain documented
in Section 18.26 and shall be resolved during
the applicable architecture and implementation tasks.

Repository integration was completed through
Pull Request #16 into the develop branch.

Database implementation, migration execution,
security testing, concurrency verification,
and performance benchmarking remain separate
implementation responsibilities.

Approval of this document shall not be
interpreted as successful database implementation
or production readiness verification.

Version 0.1.0 was approved and integrated
through Pull Request #16.

Version 0.1.1 introduces documentation and
decision identifier corrections identified
during the SSAI-005 architecture decision review.

Version 0.1.1 remains pending repository
integration and approval.
---
## Appendix A — Database Design Revision History

| Version | Date | Description | Status |
|---|---|---|---|
| 0.1.0 | 2026-11-29 | Initial database design covering Sections 1-18. | Approved - Initial Database Design Baseline |
| 0.1.1 | 2026-12-07 | Corrected review metadata and reconciled preliminary logical decision identifiers with the consolidated decision register during SSAI-005. | Reviewed - Pending Pull Request |


End of Document.

