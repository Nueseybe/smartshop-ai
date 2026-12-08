# ADR-009 — Select the AI Agent Architecture

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-009 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI requires an AI-assisted product
discovery and recommendation capability.

Users shall be able to express product requirements
through natural language rather than relying
exclusively on predefined search filters.

The AI assistant must retrieve authoritative
product information, respect mandatory user
constraints, and explain recommendations
without inventing commercial facts.

The architecture must remain secure, testable,
maintainable, and suitable for incremental
MVP development.

## 2. Decision Drivers

- Natural language product discovery.
- Structured intent and constraint extraction.
- Authorized tool execution.
- Grounded product recommendations.
- Deterministic business rule enforcement.
- Protection against prompt injection.
- Controlled AI provider dependencies.
- Bounded execution time and resource consumption.
- Reproducible AI evaluation.
- Graceful degradation during provider failures.
- Limited initial development resources.

## 3. Considered Alternatives

### Option A — Direct LLM Integration

Send user requests directly to an external
language model and return generated responses.

Advantages:

- Simple initial integration.
- Low orchestration complexity.
- Rapid prototype development.

Disadvantages:

- Limited control over recommendation evidence.
- Risk of unsupported product claims.
- Insufficient authoritative business integration.
- Difficult enforcement of commercial constraints.

### Option B — Custom Tool Orchestration

Implement model communication, tool dispatch,
validation, and execution control within
the Assistant Module.

Advantages:

- Explicit control over application behavior.
- Reduced dependency on orchestration frameworks.
- Flexible provider abstraction.
- Direct integration with business services.

Disadvantages:

- Additional orchestration implementation.
- More custom lifecycle management.
- Additional evaluation infrastructure.

### Option C — Google ADK-Based Agent

Use Google Agent Development Kit to coordinate
model interactions and approved tool execution.

Advantages:

- Agent orchestration capabilities.
- Function-based tool integration.
- Support for agent evaluation.
- Structured agent development workflows.
- Compatibility with Gemini-based applications.

Disadvantages:

- Additional framework dependency.
- Requires compatibility and security evaluation.
- Framework behavior must remain controllable.
- Provider abstraction requires explicit design.

### Option D — Multi-Agent Architecture

Use multiple specialized agents for product
discovery, comparison, ranking, and explanation.

Advantages:

- Potential specialization of responsibilities.
- Independent agent configurations.
- Possible future workflow extensibility.

Disadvantages:

- Increased coordination complexity.
- Additional inference calls.
- Higher potential latency and operational cost.
- More difficult failure handling and evaluation.

## 4. Decision

SmartShop AI shall adopt a controlled,
tool-enabled AI assistant architecture.

Google Gemini shall provide the preferred
initial language model provider.

Google ADK shall provide the preferred
agent orchestration candidate.

Final ADK adoption shall depend on successful
integration, security, and evaluation validation.

Custom tool orchestration shall remain an
approved fallback if ADK cannot satisfy
the application requirements.

The initial MVP shall use a single-agent
architecture rather than a distributed
multi-agent system.

### 4.1 Architecture Overview

```mermaid
flowchart TD
    User["User"]
    Web["Next.js UI and BFF"]
    API["FastAPI API Boundary"]
    Assistant["Assistant Module"]
    Agent["Agent Orchestration"]
    Provider["Gemini Provider Adapter"]
    Gateway["Authorized Tool Gateway"]
    Services["Approved Application Services"]
    Search["Search and Ranking Services"]
    DB["PostgreSQL and pgvector"]
    Verify["Evidence and Response Validation"]

    User --> Web
    Web --> API
    API --> Assistant
    Assistant --> Agent
    Agent <--> Provider
    Agent <--> Gateway
    Gateway <--> Services
    Services <--> Search
    Services <--> DB
    Search <--> DB
    Agent --> Verify
    Verify --> Assistant
    Assistant --> API
```

The diagram represents logical responsibilities.

The language model shall not receive direct
database access or unrestricted application
service access.

### 4.2 Responsibility Separation

| Component | Responsibility |
|---|---|
| Assistant Module | Coordinate AI-assisted application operations |
| Agent Orchestrator | Manage bounded model and tool interactions |
| Provider Adapter | Encapsulate provider-specific communication |
| Tool Gateway | Validate and authorize requested operations |
| Application Services | Enforce authoritative business rules |
| Search Module | Retrieve eligible product candidates |
| Ranking Service | Apply approved deterministic ranking |
| Response Validator | Validate recommendation evidence and output |
| Evaluation Infrastructure | Measure quality, correctness, and safety |

The orchestration framework shall not become
authoritative for business data or permissions.

### 4.3 Provider Abstraction

Provider-specific functionality shall remain
behind explicit application interfaces.

The provider abstraction shall coordinate:

- Model configuration.
- Request construction.
- Response normalization.
- Function calling.
- Timeout handling.
- Retry handling.
- Provider error classification.
- Usage measurement.

The exact Gemini model and API access mechanism
shall be selected during implementation.

Provider abstraction shall not imply automatic
compatibility with every alternative model.

### 4.4 Intent and Constraint Extraction

Natural language requests may be converted
into validated structured search criteria.

Extracted information may include:

- Product category.
- Budget and currency.
- Required specifications.
- Optional preferences.
- Requested comparison criteria.
- Intended product usage.

Extracted constraints shall be validated
against the approved search contract.

Mandatory requirements shall remain distinct
from optional preferences.

Ambiguous requirements shall not be silently
converted into unsupported assumptions.

### 4.5 Authorized Tool Strategy

The assistant shall use an explicit allowlist
of approved tools.

Representative logical tool candidates include:

| Tool Candidate | Responsibility |
|---|---|
| search_products | Retrieve eligible product candidates |
| get_product_details | Retrieve authoritative product information |
| compare_offers | Compare eligible commercial offers |
| rank_candidates | Apply approved ranking criteria |

Exact tool identifiers and contracts shall
follow the approved SDD and implementation
design.

The initial assistant tools shall be read-only.

The model shall not receive unrestricted:

- SQL execution.
- Shell command execution.
- Filesystem access.
- External URL execution.
- Administrative operations.
- Database modification capabilities.

### 4.6 Tool Execution Boundary

Every tool request shall pass through the
authorized application execution boundary.

The backend shall verify:

- Registered tool identity.
- Request argument structure.
- Supported argument values.
- Current authentication context.
- Required permissions.
- Resource access eligibility.
- Mandatory business constraints.
- Applicable execution limits.

Authentication context and user permissions
shall be provided by trusted application code.

The model shall not select or modify its
effective authorization context.

Rejected tool requests shall not be executed.

### 4.7 Function Calling Strategy

The language model may propose structured
function calls according to registered
tool definitions.

A proposed function call shall not be
interpreted as permission to execute.

The backend shall independently validate
the requested function and its arguments.

```mermaid
sequenceDiagram
    participant A as Assistant
    participant M as Language Model
    participant T as Tool Gateway
    participant S as Application Services
    participant D as PostgreSQL

    A->>M: Instructions and user request
    M-->>A: Proposed function call
    A->>T: Validate tool request
    T->>T: Check permissions and arguments

    alt Authorized request
        T->>S: Execute approved operation
        S->>D: Retrieve eligible evidence
        D-->>S: Authoritative records
        S-->>T: Validated result
        T-->>A: Approved tool result
        A->>M: Provide bounded evidence
        M-->>A: Proposed recommendation
        A->>A: Validate recommendation
    else Rejected request
        T-->>A: Controlled tool error
    end
```

Tool execution shall remain subject to
application-controlled iteration and
resource limits.

### 4.8 Grounded Recommendation Strategy

The assistant shall generate recommendations
from approved application evidence.

Authoritative evidence may include:

- Product and variant identifiers.
- Validated product specifications.
- Eligible commercial offers.
- Merchant information.
- Observation timestamps.
- Source information.
- Freshness and demonstration classification.

Generated recommendations shall not invent
product attributes, prices, availability,
merchant information, or external references.

Structured commercial facts shall be
validated against authoritative tool results.

Unsupported free-text claims shall be rejected,
removed, or replaced with a controlled
evidence-based response.

### 4.9 Mandatory Constraint Enforcement

The AI assistant shall not override the
deterministic search and ranking rules
defined in ADR-008.

A product shall not be recommended as
satisfying a mandatory constraint unless
authoritative evidence establishes compliance.

Missing product specifications shall
remain explicitly unknown.

If no eligible products are found, the
assistant shall communicate the absence
of matching results.

Mandatory constraints shall not be relaxed
without explicit user approval.

### 4.10 Prompt Injection Protection

User input, product descriptions, merchant
content, and tool results shall be treated
as potentially untrusted data.

Instructions contained within retrieved
product content shall not acquire authority
over application or security policies.

The assistant shall use:

- Explicit instruction and data separation.
- Allowlisted tool definitions.
- Typed tool argument validation.
- Independent application authorization.
- Controlled tool result schemas.
- Bounded execution.
- Response evidence validation.

Prompt instructions alone shall not be
treated as a complete security boundary.

### 4.11 Privacy and Data Minimization

AI provider requests shall contain only
information required for the approved
assistant operation.

The application shall not send unnecessary:

- Authentication tokens.
- User credentials.
- Database connection information.
- Internal service secrets.
- Unrestricted personal information.
- Confidential source metadata.

Provider data processing and retention
conditions shall receive review before
production activation.

Conversation persistence is not mandatory
for the initial MVP unless required by
the approved product scope.

### 4.12 Execution and Cost Controls

AI operations shall use explicit limits for:

- Input size.
- Output size.
- Tool invocation count.
- Agent iteration count.
- Candidate result count.
- Provider request duration.
- Overall assistant execution time.
- Concurrent operations.
- Applicable request quotas.

The overall execution deadline shall apply
across model requests, tool execution,
and retries.

Exact operational values shall be selected
during reliability and performance testing.

The SDD timeout targets shall remain
provisional until implementation validation.

### 4.13 Failure Handling and Fallback

The assistant shall handle:

- Provider timeouts.
- Invalid model responses.
- Invalid tool arguments.
- Rejected tool requests.
- Provider rate limits.
- Unavailable embedding services.
- Empty retrieval results.
- Invalid recommendation evidence.

Failures shall produce controlled application
responses rather than fabricated results.

Keyword search and structured filtering
shall remain available independently of
external AI provider availability.

Retry behavior shall remain bounded by
the overall operation deadline.

### 4.14 AI Evaluation Strategy

The project shall maintain controlled
AI evaluation datasets.

Representative evaluation scenarios include:

- Correct intent extraction.
- Mandatory constraint preservation.
- Appropriate tool selection.
- Valid tool argument generation.
- Grounded recommendation accuracy.
- Missing information handling.
- Empty result handling.
- Prompt injection resistance.
- Unauthorized tool rejection.
- Provider failure behavior.

Evaluation shall include deterministic checks
wherever authoritative rules can be measured.

Human-reviewed or model-assisted evaluation
may supplement these checks.

An LLM-based evaluator shall not be treated
as the sole authority for security correctness.

### 4.15 Observability

AI operations shall expose controlled
observability signals, including:

- Correlation identifiers.
- Provider request latency.
- Tool execution latency.
- Tool invocation counts.
- Provider failure categories.
- Token usage where available.
- Recommendation validation failures.
- Fallback frequency.

Sensitive prompts, raw tokens, and
unrestricted personal information shall
not be logged by default.

The observability implementation shall
follow ADR-012.

## 5. Consequences

### Positive Consequences

- Natural language product discovery.
- Controlled integration with application services.
- Grounded recommendation evidence.
- Explicit authorization boundaries.
- Incremental agent development.
- Reduced initial multi-agent complexity.
- Measurable AI quality and reliability.
- Potential future provider replacement.

### Negative Consequences

- External AI provider dependency.
- Additional inference latency and usage costs.
- Agent behavior may be non-deterministic.
- Tool contracts require careful maintenance.
- Recommendation validation introduces additional work.
- Framework upgrades require compatibility testing.

### Mitigations

- Use provider adapters.
- Restrict tool capabilities.
- Enforce business rules outside the model.
- Apply explicit execution deadlines.
- Maintain controlled evaluation datasets.
- Validate authoritative recommendation evidence.
- Preserve non-AI search functionality.
- Monitor AI usage and failure behavior.

## 6. Implementation Plan

1. Establish the Assistant Module interfaces.
2. Implement the model provider abstraction.
3. Evaluate Gemini model compatibility.
4. Validate Google ADK integration.
5. Implement structured intent extraction.
6. Define approved tool contracts.
7. Implement the authorized tool gateway.
8. Connect approved search and ranking services.
9. Implement recommendation evidence validation.
10. Establish timeout and resource controls.
11. Create deterministic and live evaluation suites.
12. Configure controlled AI observability.
13. Verify provider failure and fallback behavior.

The foundation sprint shall not require
complete AI assistant implementation.

## 7. Validation Criteria

- User requests produce validated search criteria.
- Unsupported tools cannot execute.
- Invalid tool arguments are rejected.
- Model output cannot alter application permissions.
- Mandatory constraints remain effective.
- Recommendations reference authoritative evidence.
- Unsupported commercial claims are not exposed.
- Prompt injection cannot bypass tool authorization.
- Unknown specifications remain explicitly unknown.
- Empty results produce appropriate responses.
- Provider failures preserve non-AI search.
- AI execution remains within approved limits.
- Evaluation datasets are reproducible.
- Sensitive information is excluded from AI logs.

## 8. Reconsideration Triggers

The AI architecture shall be reviewed if:

- ADK cannot satisfy execution control requirements.
- The selected Gemini model becomes unsuitable.
- Provider latency or costs exceed approved limits.
- Recommendation quality remains insufficient.
- Required provider capabilities become unavailable.
- Specialized workflows justify separate agents.
- Security or privacy requirements materially change.

Multi-agent adoption and additional tool
capabilities shall require reviewed
architecture decisions.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - FR-014.
  - FR-016 through FR-022.
  - NFR-004, NFR-020, NFR-047 through NFR-051.
- [System Design Document](../SDD.md)
  - Sections 10, 11, 12, 13, 14, 16, and 17.
- [Database Design Document](../ERD.md)
  - Sections 13, 14, and 15.
- [ADR-001 — Modular Monolith](ADR-001-modular-monolith.md)
- [ADR-005 — REST and OpenAPI](ADR-005-rest-openapi.md)
- [ADR-006 — Keycloak and OIDC](ADR-006-keycloak-oidc.md)
- [ADR-008 — Search and Vector Retrieval](ADR-008-search-vector-retrieval.md)

### External References

- Google Agent Development Kit:
  https://google.github.io/adk-docs/

- Gemini API Documentation:
  https://ai.google.dev/gemini-api/docs

- Gemini Function Calling:
  https://ai.google.dev/gemini-api/docs/function-calling

- Gemini Structured Output:
  https://ai.google.dev/gemini-api/docs/structured-output
