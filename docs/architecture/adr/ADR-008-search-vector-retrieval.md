# ADR-008 — Select the Search and Vector Retrieval Architecture

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-008 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI requires product discovery through
keyword queries, structured filters, natural
language requests, and semantic similarity.

Users may express product requirements using
different terminology from the canonical
product catalog.

The search architecture must combine retrieval
relevance with deterministic business constraints,
commercial accuracy, and controlled infrastructure
complexity.

The detailed search architecture is defined
in SDD Section 10 and ERD Sections 12 and 13.

## 2. Decision Drivers

- Accurate keyword retrieval.
- Structured attribute filtering.
- Semantic product discovery.
- Mandatory user constraint enforcement.
- Compatibility with PostgreSQL.
- Controlled infrastructure complexity.
- Traceable recommendation evidence.
- Deterministic result ordering.
- Measurable retrieval quality.
- Controlled provider dependencies.
- Incremental performance optimization.
- Graceful degradation during AI provider failures.

## 3. Considered Alternatives

### 3.1 Search Infrastructure

| Alternative | Advantages | Disadvantages |
|---|---|---|
| PostgreSQL full-text search only | Simple infrastructure and lexical retrieval | Limited semantic matching capabilities |
| PostgreSQL with pgvector | Unified relational, lexical, and vector retrieval | Shared resource consumption and PostgreSQL-specific tuning |
| Elasticsearch or OpenSearch | Specialized search infrastructure and advanced retrieval | Additional service deployment and data synchronization |
| Dedicated vector database | Specialized vector indexing and retrieval | Additional infrastructure and authoritative data synchronization |

### 3.2 Vector Retrieval Algorithms

| Alternative | Advantages | Disadvantages |
|---|---|---|
| Exact nearest-neighbor search | Exact retrieval baseline and straightforward evaluation | Query cost increases with dataset size |
| HNSW | Strong approximate retrieval performance and configurable recall | Additional memory, index maintenance, and build cost |
| IVFFlat | Lower index build and memory costs in many workloads | Requires appropriate clustering, data distribution, and tuning |

### 3.3 Hybrid Retrieval Alternatives

| Alternative | Advantages | Disadvantages |
|---|---|---|
| Keyword search only | Predictable and inexpensive | Limited semantic understanding |
| Semantic search only | Conceptual similarity | May underperform on exact identifiers and technical terminology |
| Weighted score fusion | Flexible score combination | Requires compatible score normalization and calibration |
| Reciprocal Rank Fusion | Combines ranked lists without direct score normalization | Requires candidate depth and fusion parameter evaluation |
| Cross-encoder reranking | Potentially improved contextual relevance | Additional inference latency and resource consumption |

## 4. Decision

SmartShop AI shall adopt a PostgreSQL-based
hybrid retrieval architecture.

The architecture shall combine:

- PostgreSQL full-text search.
- Relational and JSONB filtering.
- pgvector semantic retrieval.
- Controlled candidate fusion.
- Deterministic business ranking.

PostgreSQL shall remain the authoritative
database for business information.

A separate search engine or dedicated vector
database shall not be mandatory for the MVP.

### 4.1 Search Architecture Overview

```mermaid
flowchart TD
    Query["User Search Request"]
    Validate["Validate Query and Constraints"]
    Structured["Structured Eligibility Predicates"]
    Lexical["PostgreSQL Full-Text Search"]
    Provider["Embedding Provider Adapter"]
    Vector["pgvector Similarity Search"]
    Fusion["Candidate Fusion"]
    Verify["Authoritative Eligibility Verification"]
    Rank["Deterministic Business Ranking"]
    Result["Product and Offer Evidence"]

    Query --> Validate
    Validate --> Structured
    Structured --> Lexical
    Structured --> Vector
    Validate --> Provider
    Provider --> Vector
    Lexical --> Fusion
    Vector --> Fusion
    Fusion --> Verify
    Verify --> Rank
    Rank --> Result
```

The diagram represents logical responsibilities.

Actual SQL execution plans and filtering
placement shall depend on the approved query
strategy and measured database behavior.

### 4.2 Lexical Retrieval

PostgreSQL full-text search shall provide
the initial keyword retrieval infrastructure.

Searchable content may include approved:

- Product names.
- Model references.
- Brand names.
- Product descriptions.
- Relevant category terminology.
- Selected technical attributes.

The initial lexical configuration shall
support the approved English-language MVP.

Exact identifier and model reference matching
shall use appropriate deterministic lookup
mechanisms rather than relying exclusively
on linguistic tokenization.

GIN indexes and compatible text search
expressions shall follow ERD Section 12.

### 4.3 Structured Filtering

Structured constraints shall be evaluated
using authoritative relational fields and
validated JSONB attributes.

Relevant filters may include:

- Category.
- Brand.
- Product configuration.
- Technical specifications.
- Price limits.
- Currency.
- Availability.
- Source eligibility.
- Product lifecycle state.

Filter names, operators, and value types
shall follow the approved API contract.

The application shall distinguish mandatory
constraints from optional preferences.

Semantic relevance shall not override
mandatory user constraints.

Unknown attribute values shall not be treated
as evidence that a mandatory filter is satisfied.

### 4.4 Embedding Provider Strategy

Semantic retrieval shall use an abstracted
embedding provider interface.

Google Gemini embedding capabilities shall
provide the initial provider candidate.

The provider adapter shall isolate:

- Provider-specific API configuration.
- Model identifiers.
- Embedding task configuration.
- Output dimensionality.
- Response validation.
- Timeouts and retries.
- Provider error handling.

The embedding model shall be selected through
compatibility and retrieval evaluation.

The initial dimensionality candidate shall
remain 768 dimensions.

The final dimension shall be approved before
the corresponding physical vector schema
is implemented.

Provider-supported output dimensions shall
be used rather than arbitrary truncation
of incompatible vectors.

### 4.5 Embedding Storage

The product_embeddings entity shall store
derived semantic retrieval representations.

Embeddings shall remain associated with the
approved product variant identity.

The embedding lifecycle shall preserve:

- Source content identity.
- Model and configuration identity.
- Compatible vector dimensionality.
- Content fingerprint.
- Processing state.
- Applicable generation timestamps.

Physical fields and uniqueness constraints
shall follow the approved ERD.

Embeddings shall not become authoritative
sources of product specifications or
commercial prices.

### 4.6 Embedding Input Policy

Embedding generation shall use approved
canonical product content.

The input representation may include:

- Product name.
- Brand and category.
- Model information.
- Product description.
- Validated technical attributes.

The embedding input shall exclude unnecessary
personal information, authentication secrets,
and confidential source metadata.

Frequently changing commercial values shall
remain authoritative structured offer data.

A price change shall not require regeneration
of an otherwise unchanged product embedding
unless the approved embedding content
contract explicitly depends on that value.

### 4.7 Vector Similarity

Cosine distance shall provide the initial
similarity metric candidate.

The implementation shall verify compatibility
between the embedding model, normalization
policy, vector operator, and index operator class.

Zero-length, non-finite, invalid, or
dimensionally incompatible embeddings shall
be rejected as applicable.

Vectors from incompatible embedding spaces
shall not be compared as equivalent
representations.

### 4.8 Exact Retrieval Baseline

The first semantic retrieval implementation
shall establish an exact nearest-neighbor
search baseline.

The baseline shall support:

- Correctness evaluation.
- Candidate recall measurement.
- Filter behavior verification.
- Latency measurement.
- Comparison with approximate retrieval.

Approximate indexes shall not replace the
baseline before their behavior is evaluated.

### 4.9 Approximate Vector Index Strategy

HNSW shall remain the preferred initial
approximate nearest-neighbor index candidate.

IVFFlat shall remain an evaluated alternative.

The final index configuration shall depend on:

- Dataset size.
- Embedding dimensionality.
- Available memory.
- Index build duration.
- Update frequency.
- Query latency.
- Retrieval recall.
- Structured filter selectivity.

An ANN index shall be introduced only when
representative measurements justify it.

### 4.10 Filtered Vector Retrieval

Approximate vector indexes may retrieve
insufficient eligible candidates when
structured filters are highly selective.

The search implementation shall evaluate
appropriate mechanisms, including:

- Bounded candidate expansion.
- Supported iterative index scans.
- Appropriate relational indexes.
- Exact retrieval for selective candidate sets.
- Compatible partial index strategies.

The selected mechanism shall preserve
mandatory filters and resource limits.

The system shall return fewer results
when necessary rather than include
ineligible products.

### 4.11 Hybrid Candidate Fusion

Reciprocal Rank Fusion (RRF) shall remain
the preferred initial candidate for
hybrid retrieval fusion.

Final adoption shall depend on retrieval
quality, latency, and mandatory constraint
verification.

Weighted score fusion shall remain an
evaluated alternative.

Candidate fusion shall not replace the
deterministic business ranking required
by FR-014.

RRF combines ranked retrieval results without
requiring their original scores to share
the same numeric scale.

The conceptual fusion score is:

    RRF(d) = sum(1 / (k + rank_i(d)))

Where:

- d represents a candidate.
- i represents a retrieval source.
- rank_i(d) represents its one-based rank.
- k represents a configurable fusion constant.

A missing candidate shall contribute no
score for that retrieval source.

Candidate identities shall be deduplicated
using the approved retrieval granularity.

The fusion constant and candidate depths
shall remain evaluation parameters.

### 4.12 Business Ranking

Retrieval relevance and user-defined business
ranking shall remain separate responsibilities.

The search process shall first retrieve
and verify eligible candidate products.

The ranking process shall apply the
approved user preferences and ranking criteria.

Mandatory constraints shall take precedence
over optional preferences.

The final ranking request contract shall
define:

- Supported ranking criteria.
- Weight normalization.
- Missing-value handling.
- Currency and monetary semantics.
- Deterministic tie-breaking.

FR-014 shall remain a mandatory MVP capability.

The final ranking contract shall be resolved
before ranking implementation.

### 4.13 Authoritative Result Verification

Retrieved candidates shall receive applicable
authoritative database validation before
being exposed as product evidence.

The validation process shall verify:

- Product publication status.
- Variant eligibility.
- Mandatory filter satisfaction.
- Approved source provenance.
- Offer availability and freshness.
- Demonstration classification.
- Applicable currency compatibility.

Semantic similarity shall not establish
commercial accuracy or availability.

AI recommendations shall use approved
retrieval results rather than unsupported
model-generated product facts.

### 4.14 Embedding Lifecycle

Embedding generation shall follow the
controlled lifecycle defined in the ERD.

```mermaid
flowchart TD
    Content["Approved Product Content"]
    Identity["Compute Content and Configuration Identity"]
    Check{"Compatible embedding available?"}
    Reuse["Reuse valid embedding"]
    Reserve["Reserve generation operation"]
    Generate["Generate embedding outside transaction"]
    Validate["Validate vector and source identity"]
    Persist["Conditionally persist current embedding"]
    Failure["Record failure or schedule controlled retry"]

    Content --> Identity
    Identity --> Check
    Check -->|Yes| Reuse
    Check -->|No| Reserve
    Reserve --> Generate
    Generate --> Validate
    Generate -->|Provider failure| Failure
    Validate -->|Valid and current| Persist
    Validate -->|Invalid or obsolete| Failure
```

External embedding generation shall not
hold long-running database transactions.

Completion shall verify that the generated
embedding still corresponds to the current
approved source content and configuration.

Obsolete generation work shall not overwrite
newer valid representations.

### 4.15 Provider Failure and Fallback

Keyword search and structured filtering
shall remain available during external
embedding provider failures.

Semantic retrieval failure shall not
cause the application to fabricate
vector results.

Applicable degraded behavior shall be
observable and consistent with the
approved API contract.

Provider timeouts, retries, and resource
limits shall follow the system reliability
architecture.

### 4.16 Evaluation Strategy

Search quality and performance shall be
measured using controlled datasets.

Relevant metrics may include:

| Metric | Responsibility |
|---|---|
| Recall@K | Relevant candidate retrieval coverage |
| Precision@K | Relevance of returned candidates |
| nDCG@K | Quality of ranked relevance |
| MRR | Rank of the first relevant result |
| ANN recall@K | Agreement with exact retrieval results |
| Retrieval latency | Search execution duration |
| Filter violation count | Mandatory constraint correctness |
| Provider latency | External embedding generation duration |

ANN recall against exact nearest neighbors
shall be distinguished from human-judged
search relevance.

The benchmark dataset shall follow the
approved ERD performance assumptions.

Performance targets shall remain targets
until measured implementation evidence
becomes available.

## 5. Consequences

### Positive Consequences

- Unified relational and semantic retrieval.
- Reduced initial search infrastructure complexity.
- Consistent authoritative business filtering.
- Support for keyword and natural language queries.
- Measurable exact retrieval baseline.
- Incremental approximate index adoption.
- Graceful degradation during provider failures.
- Compatibility with grounded AI recommendations.

### Negative Consequences

- Vector operations consume database resources.
- Approximate retrieval may reduce candidate recall.
- Filtered ANN queries require careful tuning.
- Embedding generation introduces provider dependency.
- Content changes require embedding lifecycle management.
- Fusion and ranking parameters require evaluation.

### Mitigations

- Establish an exact retrieval baseline.
- Use bounded query and candidate limits.
- Measure filtered search performance.
- Validate embedding compatibility.
- Protect authoritative eligibility rules.
- Separate retrieval from business ranking.
- Implement controlled lexical fallback.
- Introduce external infrastructure only when justified.

## 6. Implementation Plan

1. Implement the approved catalog retrieval contracts.
2. Implement deterministic structured filtering.
3. Establish PostgreSQL full-text search.
4. Add lexical and relational indexes.
5. Implement the embedding provider interface.
6. Evaluate compatible embedding models and dimensions.
7. Create the approved vector storage migration.
8. Implement exact semantic retrieval.
9. Establish controlled retrieval evaluation datasets.
10. Evaluate candidate fusion approaches and
    implement the approved hybrid fusion strategy.
11. Implement mandatory business ranking requirements.
12. Evaluate HNSW and IVFFlat where justified.
13. Implement embedding refresh and invalidation.
14. Verify provider failure and fallback behavior.

Implementation shall follow approved feature
milestones rather than requiring all search
capabilities during the foundation sprint.

## 7. Validation Criteria

- Keyword search retrieves applicable catalog records.
- Exact identifier lookups remain deterministic.
- Structured filters reject unsupported values.
- Mandatory filters cannot be bypassed.
- Unknown attributes do not satisfy mandatory constraints.
- Embedding dimensions match the approved schema.
- Incompatible embedding configurations are rejected.
- Exact semantic retrieval establishes a baseline.
- ANN retrieval is evaluated against the baseline.
- Hybrid fusion produces deduplicated candidates.
- User-defined ranking preserves mandatory constraints.
- Obsolete embeddings cannot overwrite current data.
- Provider failure preserves lexical search availability.
- Returned evidence matches authoritative business data.
- Retrieval latency and relevance are measured separately.

## 8. Reconsideration Triggers

The search architecture shall be reviewed if:

- PostgreSQL cannot satisfy measured search workloads.
- Vector operations create unacceptable resource contention.
- Filtered ANN retrieval cannot achieve required recall.
- Search infrastructure requires independent scaling.
- Advanced search requirements exceed PostgreSQL capabilities.
- Embedding provider requirements materially change.
- A different retrieval architecture demonstrates substantial
  measured improvements.

Dedicated search engines, external vector databases,
and additional reranking infrastructure shall require
reviewed architecture decisions.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - FR-007 through FR-010.
  - FR-011 and FR-014.
  - FR-016 through FR-022.
  - NFR-001 through NFR-008.
  - NFR-020, NFR-049, NFR-050, and NFR-051.
- [System Design Document](../SDD.md)
  - Sections 10, 11, 13, 16, and 17.
- [Database Design Document](../ERD.md)
  - Sections 11, 12, 13, and 14.
- [ADR-004 — Persistence Strategy](ADR-004-persistence-strategy.md)
- [ADR-005 — REST and OpenAPI](ADR-005-rest-openapi.md)
- [ADR-007 — Product and Offer Data Model](ADR-007-product-offer-data-model.md)
- DB-ADR-C05 — Lexical search and indexing.
- DB-ADR-C06 — Vector infrastructure.
- DB-ADR-C07 — Hybrid retrieval.
- DB-OD-013 through DB-OD-019.

### External References

- PostgreSQL Full-Text Search:
  https://www.postgresql.org/docs/current/textsearch.html

- pgvector:
  https://github.com/pgvector/pgvector

- Gemini Embeddings:
  https://ai.google.dev/gemini-api/docs/embeddings
