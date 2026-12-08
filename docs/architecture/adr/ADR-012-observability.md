# ADR-012 — Adopt OpenTelemetry-Based Observability

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-012 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI consists of independently deployed
frontend and backend applications, PostgreSQL
persistence, identity infrastructure, and
external AI provider integrations.

Operational failures may originate from
different application and infrastructure
boundaries.

The system requires consistent visibility
into request behavior, errors, latency,
database operations, AI execution, and
deployment health.

The observability architecture must remain
secure, maintainable, and compatible with
the proposed Google Cloud deployment.

The detailed monitoring requirements are
defined in SDD Section 16.

## 2. Decision Drivers

- Cross-service request visibility.
- Reliable failure identification.
- Application performance measurement.
- Database workload monitoring.
- External AI provider observability.
- Correlation between telemetry signals.
- Controlled operational costs.
- Sensitive information protection.
- Compatibility with Google Cloud.
- Reduced instrumentation vendor dependency.
- Incremental operational maturity.

## 3. Considered Alternatives

### Option A — Basic Application Logging

Use ordinary application logs as the
primary diagnostic mechanism.

Advantages:

- Simple initial implementation.
- Minimal additional infrastructure.
- Useful for local debugging.

Disadvantages:

- Limited cross-service correlation.
- Limited aggregated performance visibility.
- Difficult latency analysis.
- Insufficient distributed request visibility.

### Option B — Self-Managed Monitoring Stack

Operate a monitoring platform using
tools such as Prometheus, Grafana,
and separate tracing infrastructure.

Advantages:

- High infrastructure control.
- Flexible visualization and alerting.
- Reduced dependence on a single
  cloud monitoring platform.

Disadvantages:

- Additional infrastructure maintenance.
- Separate storage and recovery requirements.
- Increased operational responsibilities.
- Higher initial complexity.

### Option C — Cloud-Native Instrumentation Only

Use Google Cloud-specific monitoring
and instrumentation mechanisms directly.

Advantages:

- Direct cloud service integration.
- Managed telemetry infrastructure.
- Reduced initial infrastructure effort.

Disadvantages:

- Increased instrumentation vendor dependency.
- Potential application migration complexity.
- Less consistent cross-platform interfaces.

### Option D — OpenTelemetry with Managed Observability

Use OpenTelemetry instrumentation and
compatible exporters with managed
Google Cloud observability services.

Advantages:

- Standardized telemetry generation.
- Cross-service context propagation.
- Vendor-neutral instrumentation interfaces.
- Managed telemetry storage and analysis.
- Incremental integration.

Disadvantages:

- Instrumentation requires configuration.
- Export and sampling policies require review.
- Telemetry introduces resource overhead.
- Cloud-specific operational configuration
  remains necessary.

## 4. Decision

SmartShop AI shall adopt OpenTelemetry-based
application instrumentation.

Google Cloud observability services shall
provide the preferred production telemetry
storage and analysis environment.

The initial observability strategy shall
include structured logs, metrics, and
distributed traces.

The foundation sprint shall establish
appropriate initial observability conventions.

Full production telemetry infrastructure
shall be introduced incrementally.

### 4.1 Observability Architecture

```mermaid
flowchart TD
    Web["Next.js and BFF"]
    API["FastAPI Modular Monolith"]
    Jobs["Migration and Batch Jobs"]
    Platform["Cloud Run and Cloud SQL Signals"]
    Instrumentation["OpenTelemetry Instrumentation"]
    Export["Approved Exporters or Collector"]
    Logging["Cloud Logging"]
    Monitoring["Cloud Monitoring"]
    Trace["Cloud Trace"]
    Alerts["Dashboards and Alerts"]

    Web --> Instrumentation
    API --> Instrumentation
    Jobs --> Instrumentation

    Instrumentation --> Export
    Export --> Logging
    Export --> Monitoring
    Export --> Trace

    Platform --> Logging
    Platform --> Monitoring

    Logging --> Alerts
    Monitoring --> Alerts
    Trace --> Alerts
```

The diagram represents logical telemetry
responsibilities.

The final export topology may use direct
exporters, platform-native logging, or
an OpenTelemetry Collector where justified.

Duplicate telemetry collection shall
be avoided.

### 4.2 Observability Signals

| Signal | Responsibility |
|---|---|
| Logs | Structured application events and diagnostic information |
| Metrics | Aggregated performance and operational measurements |
| Traces | Request execution paths and operation timing |

Telemetry signals shall support
correlation where technically appropriate.

### 4.3 Structured Logging

Application logs shall use structured
representations suitable for automated
querying and analysis.

Representative log fields include:

- Timestamp.
- Severity.
- Service name.
- Environment.
- Application version.
- Event name.
- Request identifier.
- Trace identifier.
- Span identifier.
- Controlled error category.

Structured log fields shall follow
compatible OpenTelemetry conventions
where applicable.

Environment-specific logging levels
shall be explicitly configured.

Production logs shall avoid unnecessary
debug information.

### 4.4 Request Correlation

The application shall establish a
controlled request correlation strategy.

Request identifiers shall support
diagnostic correlation across application
components.

Distributed tracing shall use compatible
trace context propagation.

W3C Trace Context shall provide the
initial propagation standard.

The backend shall validate or replace
untrusted correlation values where required.

Request identifiers and tracing metadata
shall not be interpreted as authentication
or authorization information.

### 4.5 Distributed Tracing

Tracing shall support visibility across
the following applicable boundaries:

- Browser-facing application requests.
- Next.js BFF operations.
- FastAPI request handling.
- Application service operations.
- Database operations.
- Search retrieval.
- AI provider requests.
- Authorized tool execution.

```mermaid
sequenceDiagram
    participant U as User
    participant W as Next.js BFF
    participant A as FastAPI
    participant D as PostgreSQL
    participant G as Gemini

    U->>W: Application request
    Note over W: Start or continue trace
    W->>A: API request with trace context
    Note over A: Continue distributed trace
    A->>D: Retrieve approved product evidence
    D-->>A: Product records
    A->>G: Approved AI provider request
    G-->>A: Model response
    A-->>W: Validated response
    W-->>U: User-facing result
```

External dependencies shall not be assumed
to participate in internal distributed
tracing.

Client-side spans shall capture applicable
external request duration where direct
provider trace visibility is unavailable.

### 4.6 Metrics Strategy

The system shall expose applicable
operational measurements.

Representative metric categories include:

| Category | Representative Measurements |
|---|---|
| HTTP | Request count, duration, error rate |
| Application | Active requests, operation failures |
| Database | Query duration, pool usage, transaction failures |
| Search | Retrieval latency, empty results, fallback behavior |
| AI | Provider latency, token usage, tool calls, validation failures |
| Infrastructure | Instance count, CPU, memory |
| Deployment | Revision information, migration execution status |

The approved metric inventory in SDD
Section 16 shall remain the detailed
monitoring design authority.

Metric units and attribute names shall
be consistent and documented.

Standard semantic conventions shall
be preferred where appropriate.

### 4.7 Metric Cardinality

Metric labels shall remain bounded.

Suitable metric dimensions may include:

- Service name.
- Environment.
- HTTP method.
- Route template.
- Response status class.
- Controlled error category.
- Approved operation type.

Unbounded identifiers shall not be
used as routine metric labels.

Examples include:

- User identifiers.
- Request identifiers.
- Product identifiers.
- Raw request URLs.
- Full error messages.
- Raw search queries.
- User prompts.

Detailed identifiers may be included
in appropriately controlled diagnostic
records where explicitly permitted.

### 4.8 Latency Measurement

Request duration shall be measured
using consistent timing mechanisms.

Latency analysis shall distinguish:

- End-to-end application latency.
- Backend application latency.
- Database operation latency.
- Search retrieval latency.
- AI provider latency.
- Tool execution latency.

Percentile metrics shall support
representative latency analysis.

Average latency shall not be the
sole performance indicator.

Latency targets shall follow the
approved SRS and SDD requirements.

### 4.9 Database Observability

Database monitoring shall include
applicable measurements of:

- Connection pool utilization.
- Connection acquisition delays.
- Query execution duration.
- Transaction failures.
- Lock contention.
- Migration execution.
- Database availability.
- Storage and resource consumption.

Raw SQL parameter values shall not
be logged by default.

Database diagnostics shall preserve
application and user confidentiality.

Detailed execution-plan analysis shall
use approved environments and access.

### 4.10 AI Observability

AI-assisted operations shall expose
controlled measurements of:

- Assistant operation duration.
- Model provider request duration.
- Provider request failures.
- Token consumption where available.
- Tool invocation count.
- Tool execution duration.
- Rejected tool requests.
- Recommendation validation failures.
- Constraint violations.
- Semantic retrieval fallback frequency.

Model and provider identifiers may
be included where they use bounded
and approved values.

Sensitive prompts and complete model
responses shall not be logged by default.

AI telemetry shall support usage
and cost analysis without compromising
user privacy.

### 4.11 Health Monitoring

The application shall expose:

    /health/live
    /health/ready

Liveness shall represent application
process health.

Readiness shall represent the
availability of dependencies required
for the approved service behavior.

Optional AI provider failure shall
not automatically make the entire
non-AI application unavailable.

Health endpoints shall not expose
unrestricted diagnostic information.

Platform health checks shall follow
supported deployment capabilities.

### 4.12 Error Classification

Application errors shall receive
controlled error categorization.

Representative categories include:

- Request validation failure.
- Authentication failure.
- Authorization failure.
- Business conflict.
- Database failure.
- Dependency timeout.
- AI provider failure.
- Unexpected application failure.

Error classification shall support
consistent monitoring and alerting.

User-facing errors and internal
diagnostic details shall remain separate.

### 4.13 Alerting Strategy

Production monitoring shall support
actionable alerts.

Representative alert categories include:

- Sustained HTTP server error rate.
- Elevated application latency.
- Database connection exhaustion.
- Database unavailability.
- Increased dependency failures.
- Repeated migration failures.
- AI provider failure escalation.
- Unexpected usage or cost increases.
- Critical security verification events.

Alert thresholds, time windows,
and notification destinations shall
follow the approved monitoring design
and measured workloads.

The detailed SDD alert inventory
shall remain authoritative.

Alerts shall identify actionable
conditions rather than every
individual application error.

### 4.14 Dashboards

Operational dashboards shall provide
applicable views for:

- Overall application health.
- HTTP performance.
- Backend errors.
- Database workload.
- Search performance.
- AI execution and usage.
- Deployment and migration status.
- Infrastructure resource consumption.

Dashboards shall distinguish production
from test environments.

Synthetic benchmark results shall
not be presented as production metrics.

### 4.15 Telemetry Export Strategy

Production telemetry shall be exported
through approved mechanisms.

Candidate mechanisms include:

- Direct OpenTelemetry exporters.
- An OpenTelemetry Collector.
- A Google-supported Collector configuration.
- Platform-native structured logging.

OTLP shall remain the preferred
standard protocol where appropriate.

Collector deployment is not mandatory
for the initial local environment.

The final topology shall be validated
for compatibility, resource cost,
and telemetry reliability.

### 4.16 Sampling and Resource Management

Tracing and logging volume shall
receive explicit operational controls.

The implementation shall evaluate:

- Trace sampling policies.
- Telemetry batch configuration.
- Export queue limits.
- Export timeouts.
- Log severity configuration.
- Metric collection intervals.
- Telemetry retention settings.

Telemetry exporter failures shall
not cause uncontrolled application
resource consumption.

Observability shall normally degrade
without interrupting ordinary business
operations.

Mandatory audit or security recording
requirements shall follow their own
approved reliability policies.

### 4.17 Privacy and Security

Observability infrastructure shall
follow least-privilege access principles.

Telemetry shall not expose:

- User passwords.
- Raw access or refresh tokens.
- Session cookies.
- API credentials.
- Database connection secrets.
- Unrestricted personal information.
- Sensitive AI prompts or responses.
- Confidential data source information.

Sensitive attributes shall be excluded
or appropriately redacted before export.

Telemetry access, retention, and
processing locations shall receive
environment-specific review.

### 4.18 Environment Strategy

| Environment | Observability Approach |
|---|---|
| Local | Structured console logs and optional local telemetry |
| CI/Test | Controlled diagnostic output and test reports |
| Production | Managed logs, metrics, traces, dashboards, and alerts |

Local development shall not require
paid production monitoring infrastructure.

CI verification shall not require
unrestricted production telemetry access.

### 4.19 Operational Objectives

The system shall establish applicable
operational indicators and objectives.

Service-level indicators may include:

- Successful request ratio.
- Application request latency.
- Search response latency.
- Dependency availability.
- Controlled AI operation success.

Exact service-level objectives shall
follow approved product requirements
and measured operating conditions.

The initial architecture shall not
claim an operational availability
level without supporting evidence.

## 5. Consequences

### Positive Consequences

- Consistent application instrumentation.
- Improved request failure diagnosis.
- Cross-service execution visibility.
- Controlled performance measurements.
- Better database workload understanding.
- AI usage and reliability visibility.
- Managed monitoring infrastructure.
- Reduced instrumentation vendor coupling.

### Negative Consequences

- Additional runtime instrumentation.
- Telemetry introduces processing overhead.
- Monitoring configuration requires maintenance.
- Incorrect metric labels may increase cardinality.
- Excessive telemetry may increase operational cost.
- Sensitive data exposure requires prevention.

### Mitigations

- Use approved semantic conventions.
- Restrict metric dimensions.
- Apply appropriate sampling.
- Redact sensitive information before export.
- Configure bounded export behavior.
- Monitor telemetry consumption.
- Avoid unnecessary duplicate instrumentation.
- Review production dashboards and alerts.

## 6. Implementation Plan

1. Establish structured logging conventions.
2. Configure application log levels.
3. Implement request correlation.
4. Establish health endpoint verification.
5. Introduce OpenTelemetry instrumentation.
6. Configure backend request tracing.
7. Introduce frontend and BFF tracing.
8. Configure database instrumentation.
9. Add application-specific metrics.
10. Instrument search and AI operations.
11. Select the approved export topology.
12. Integrate Google Cloud observability.
13. Establish operational dashboards.
14. Configure actionable alert policies.
15. Validate telemetry privacy and cost controls.

The foundation sprint shall establish
the initial observability foundation.

Complete production instrumentation
shall follow feature and deployment
implementation milestones.

## 7. Validation Criteria

- Application logs follow approved structured formats.
- Request identifiers support diagnostic correlation.
- Trace context propagates across approved boundaries.
- Backend operations produce measurable durations.
- Database operations produce appropriate telemetry.
- AI provider latency is measured separately.
- Metric labels remain bounded.
- Sensitive values are excluded from telemetry.
- Telemetry export failures are controlled.
- Health endpoints preserve their approved semantics.
- Production dashboards distinguish relevant environments.
- Alert policies respond to approved test conditions.
- Telemetry overhead and resource costs are reviewed.

## 8. Reconsideration Triggers

The observability strategy shall be
reviewed if:

- Telemetry costs exceed approved budgets.
- Instrumentation introduces excessive overhead.
- Required diagnostic information remains unavailable.
- Export reliability is insufficient.
- Production monitoring requirements materially change.
- Data processing requirements demand another backend.
- A different platform provides substantially improved
  verified operational capabilities.

Major observability changes shall require
reviewed architecture decisions.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - NFR-004.
  - NFR-037 through NFR-041.
  - NFR-051.
- [System Design Document](../SDD.md)
  - Sections 13, 14, 15, 16, and 17.
- [Database Design Document](../ERD.md)
  - Sections 12, 13, 14, and 15.
- [ADR-001 — Modular Monolith](ADR-001-modular-monolith.md)
- [ADR-004 — Persistence Strategy](ADR-004-persistence-strategy.md)
- [ADR-008 — Search and Vector Retrieval](ADR-008-search-vector-retrieval.md)
- [ADR-009 — AI Agent Architecture](ADR-009-ai-agent-architecture.md)
- [ADR-010 — Cloud Deployment](ADR-010-cloud-deployment.md)
- [ADR-011 — Testing Strategy](ADR-011-testing-strategy.md)
- SSAI-009 — FastAPI Setup.
- SSAI-011 — Health Check and Tests.
- SSAI-012 — CI Pipeline.

### External References

- OpenTelemetry:
  https://opentelemetry.io/docs/

- OpenTelemetry Semantic Conventions:
  https://opentelemetry.io/docs/specs/semconv/

- W3C Trace Context:
  https://www.w3.org/TR/trace-context/

- Google Cloud Observability:
  https://cloud.google.com/stackdriver/docs

- Cloud Logging:
  https://cloud.google.com/logging/docs

- Cloud Monitoring:
  https://cloud.google.com/monitoring/docs

- Cloud Trace:
  https://cloud.google.com/trace/docs
