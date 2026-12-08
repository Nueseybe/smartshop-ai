# ADR-006 — Adopt Keycloak and OIDC Authentication

## Metadata

| Field | Value |
|---|---|
| ADR ID | ADR-006 |
| Status | Accepted |
| Implementation Status | Not Started |
| Date | 2026-12-07 |
| Decision Owner | Project Maintainer |
| Related Task | SSAI-005 |
| Supersedes | None |
| Superseded By | None |

## 1. Context

SmartShop AI requires secure user authentication,
role-based authorization, administrative access
control, and protected application sessions.

The system shall distinguish public catalog
access from authenticated and administrative
operations.

Future capabilities may introduce merchant-specific
authorization and additional user-owned resources.

Authentication shall remain separate from
application business logic and database
persistence responsibilities.

## 2. Decision Drivers

- Standards-based authentication.
- OpenID Connect and OAuth 2.0 compatibility.
- Secure browser authentication.
- Role-based access control.
- Centralized identity management.
- Server-side token protection.
- Backend token verification.
- Controlled account lifecycle management.
- Future merchant-specific authorization.
- Reduced custom authentication complexity.
- Infrastructure and data ownership control.
- Compatibility with the Next.js BFF architecture.

## 3. Considered Alternatives

### Option A — Keycloak

A self-managed identity and access management
solution supporting standard identity protocols.

Advantages:

- OpenID Connect and OAuth 2.0 support.
- Centralized user and role management.
- Configurable authentication policies.
- Identity federation and MFA capabilities.
- Control over identity infrastructure.
- Separation from application business logic.

Disadvantages:

- Additional service deployment.
- Security updates require operational management.
- Identity storage requires backup and recovery.
- Realm and client configuration require review.

### Option B — Managed Identity Provider

Use a managed identity platform such as Auth0.

Advantages:

- Reduced identity infrastructure maintenance.
- Managed authentication capabilities.
- Established integration tooling.

Disadvantages:

- External provider dependency.
- Potential usage-based operational costs.
- Reduced infrastructure control.
- Provider-specific configuration dependencies.

### Option C — Custom Authentication

Implement authentication and credential
management directly within FastAPI.

Advantages:

- Full control over application behavior.
- No separate identity provider service.

Disadvantages:

- Increased security implementation risk.
- Password and credential lifecycle complexity.
- Additional token and session management.
- Increased testing and maintenance requirements.
- Unnecessary duplication of established
  identity management functionality.

## 4. Decision

SmartShop AI shall adopt Keycloak as its
initial identity provider.

OpenID Connect shall provide the authentication
protocol.

OAuth 2.0 access tokens shall support
authorized access to protected backend resources.

The Next.js BFF shall operate as a confidential
server-side OIDC client.

FastAPI shall operate as a protected
resource server.

### 4.1 Responsibility Separation

| Component | Responsibility |
|---|---|
| Keycloak | Authentication and authoritative application role claims |
| Next.js BFF | OIDC client and application session management |
| FastAPI | Access token validation and authorization |
| Identity Module | Local identity synchronization and account status |
| PostgreSQL | Local application user records |
| Secret Manager | Applicable production client and service secrets |

User passwords shall remain within the
approved identity provider boundary.

The application database shall not become
a secondary password store.

### 4.2 OIDC Authentication Flow

The application shall use the Authorization
Code Flow with PKCE.

PKCE shall use the S256 challenge method.

The BFF shall validate the applicable state,
nonce, redirect URI, issuer, and token
response requirements.

Authorization codes shall be exchanged
through the server-side token endpoint.

The implicit flow and Resource Owner Password
Credentials grant shall not be used.

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant BFF as Next.js BFF
    participant KC as Keycloak
    participant Session as Session Store

    User->>Browser: Select sign in
    Browser->>BFF: Start authentication
    BFF-->>Browser: Redirect with state, nonce and PKCE
    Browser->>KC: Authorization request
    KC->>User: Authenticate
    KC-->>Browser: Redirect with authorization code
    Browser->>BFF: Callback with code and state
    BFF->>KC: Exchange code and PKCE verifier
    KC-->>BFF: ID token, access token, refresh token
    BFF->>BFF: Validate authentication response
    BFF->>Session: Create protected server-side session
    BFF-->>Browser: Set opaque session cookie
```

### 4.3 Token Responsibilities

| Token | Purpose |
|---|---|
| ID token | Authentication information for the OIDC client |
| Access token | Authorized access to protected backend resources |
| Refresh token | Obtain renewed tokens through approved mechanisms |

ID tokens shall not be accepted as backend
API access tokens.

Refresh tokens shall not be forwarded
to ordinary business API endpoints.

Tokens shall not be exposed through
frontend JavaScript or unrestricted logs.

### 4.4 Access Token Validation

FastAPI shall validate protected requests
using trusted Keycloak configuration.

JWT access token validation shall verify:

- Cryptographic signature.
- Approved signing algorithm.
- Expected issuer.
- Expected resource audience.
- Token expiration.
- Applicable not-before restrictions.
- Required identity claims.
- Approved token purpose and profile.
- Applicable role and permission claims.

The backend shall not trust a token solely
because its payload can be decoded.

Public signing keys shall be obtained from
the configured trusted issuer.

JWKS caching and signing key rotation shall
receive controlled handling.

Unknown or invalid signing keys shall not
cause signature verification to be bypassed.

Exact audience configuration and claim
mappings shall be finalized during identity
infrastructure implementation.

### 4.5 BFF Session Strategy

The browser shall receive an opaque
application session identifier.

Access tokens and refresh tokens shall
remain within the server-side session
boundary.

The session cookie shall use appropriate:

- HttpOnly protection.
- Secure protection in production.
- SameSite configuration.
- Restricted cookie scope.
- Session expiration.

The application shall rotate session
identifiers following successful
authentication and relevant privilege changes.

Cookie-authenticated state-changing requests
shall receive explicit CSRF protection.

SameSite cookies shall not be treated as
the only application CSRF control.

The exact session persistence mechanism
remains an open architecture decision.

Potential candidates include isolated
PostgreSQL session storage or another
approved server-side storage mechanism.

Process-local memory shall not be treated
as durable production session storage.

### 4.6 Protected API Communication

```mermaid
sequenceDiagram
    participant Browser
    participant BFF as Next.js BFF
    participant Session as Session Store
    participant API as FastAPI
    participant DB as PostgreSQL

    Browser->>BFF: Request with session cookie
    BFF->>Session: Resolve server-side session
    Session-->>BFF: Session and access token
    BFF->>API: Authorization Bearer access token
    API->>API: Validate token and permissions
    API->>DB: Verify local account status
    DB-->>API: Account state
    API->>API: Apply business authorization
    API-->>BFF: Authorized response
    BFF-->>Browser: Approved frontend response
```

The backend shall independently validate
the received access token.

The backend shall not rely solely on
frontend route protection or BFF assertions.

### 4.7 Local Identity Model

The application shall maintain its own
local users entity.

The external identity relationship shall
use the combination of:

    external_issuer
    external_subject

This combination shall remain unique.

Email addresses shall not be used as
the sole external identity identifier.

Local identity synchronization shall
preserve the approved ERD identity rules.

Local user records shall contain only
application-required identity information.

Keycloak shall remain authoritative for
authentication credentials and application
role claims.

Local account state shall remain
authoritative for application-specific
account restrictions.

### 4.8 Role-Based Access Control

The application shall enforce the approved
role model defined in the SRS and SDD.

The initial authorization model shall
distinguish:

| Access Category | Responsibility |
|---|---|
| Anonymous visitor | Approved public catalog operations |
| Authenticated consumer | Authorized account and user operations |
| Administrator | Explicitly authorized administrative operations |
| Vendor | Future merchant-specific operations |

These categories represent conceptual
authorization responsibilities.

Exact Keycloak role identifiers shall
follow the approved identity contract.

The vendor authorization capability
shall remain within its approved
future release scope.

### 4.9 Resource-Level Authorization

Role membership alone shall not establish
unrestricted access to every resource.

Protected operations shall verify:

- Valid authentication.
- Required application permissions.
- Enabled local account state.
- Resource ownership where applicable.
- Applicable business rules.
- Resource lifecycle eligibility.

Future vendor operations shall additionally
verify active merchant membership and
resource ownership.

Administrative user roles shall not
automatically grant PostgreSQL
administration privileges.

### 4.10 Disabled Account Enforcement

A valid access token shall not bypass
local account restrictions.

Protected operations shall verify the
current local account status.

A disabled local account shall be
denied protected application access.

Local account disablement shall not
automatically imply physical deletion.

Account deletion and data retention
shall follow approved privacy policies.

### 4.11 Token Refresh and Logout

The BFF shall manage token refresh
within the server-side session boundary.

Refresh failures shall result in
controlled session invalidation or
a new authentication flow.

Concurrent token refresh operations
shall be coordinated to avoid inconsistent
session state.

Logout shall invalidate the local
application session and remove the
associated browser cookie.

Provider logout shall follow the
approved Keycloak logout flow.

Previously issued access tokens may
remain valid until their expiration
unless additional revocation controls apply.

Logout shall not be described as
instant universal JWT revocation.

### 4.12 Service Authentication Boundary

End-user authentication and infrastructure
service authentication shall remain separate.

If the production backend uses an
IAM-protected Cloud Run service:

- The application access token shall remain
  in the Authorization header.
- The Google service identity token may use
  the X-Serverless-Authorization header.
- The backend shall independently validate
  the application access token.

Infrastructure authentication shall not
replace application-level authorization.

The final deployment mechanism shall
follow ADR-010.

### 4.13 Database Security Boundary

Keycloak identity storage shall remain
isolated from SmartShop AI business data.

The backend runtime role shall not
receive unrestricted access to Keycloak
internal tables.

The optional BFF session storage shall
use a separate logical storage boundary
and restricted credentials.

Database permissions shall follow
ADR-004 and ERD Section 15.

### 4.14 Identity Infrastructure Configuration

The proposed Keycloak configuration may
include:

| Configuration Area | Candidate |
|---|---|
| Realm | Dedicated SmartShop AI realm |
| BFF client | Confidential OIDC client |
| Backend audience | Dedicated protected API audience |
| Authentication flow | Authorization Code with PKCE S256 |
| Application roles | Approved consumer and administrative roles |
| Redirect URIs | Explicit environment-specific allowlist |
| Token configuration | Restricted and documented lifetimes |
| Development deployment | Isolated local environment |

Exact realm names, client identifiers,
claim mappings, token lifetimes, and
deployment versions shall be finalized
during implementation.

### 4.15 Security Requirements

The authentication architecture shall
enforce:

- HTTPS in production.
- Approved redirect URI configuration.
- Secure server-side secret management.
- Restricted browser token exposure.
- Explicit CSRF protection.
- Appropriate session expiration.
- Controlled token refresh.
- Token signature and claim validation.
- Deny-by-default authorization.
- Local account restriction enforcement.
- Secure authentication logging.
- Restricted administrative access.

Sensitive tokens and authentication
secrets shall not be included in Git,
frontend bundles, or unrestricted logs.

## 5. Consequences

### Positive Consequences

- Centralized identity management.
- Standards-based authentication.
- Separation of authentication and business logic.
- Reduced custom credential management complexity.
- Configurable role-based access.
- Protected server-side token handling.
- Future identity and merchant extensions.
- Compatibility with the modular monolith architecture.

### Negative Consequences

- Additional identity service deployment.
- Keycloak availability becomes relevant to authentication.
- Session persistence requires explicit infrastructure.
- Token and role configuration require maintenance.
- Logout and revocation behavior require careful design.
- Identity infrastructure requires security updates.

### Mitigations

- Use established OIDC client libraries.
- Avoid custom token cryptography.
- Validate tokens using trusted issuer configuration.
- Restrict redirect URIs.
- Protect session identifiers and tokens.
- Implement explicit backend authorization.
- Verify local account restrictions.
- Establish identity integration tests.
- Document backup and recovery procedures.

## 6. Implementation Plan

1. Provision the approved identity environment.
2. Configure a dedicated Keycloak realm.
3. Configure the BFF OIDC client.
4. Establish backend audience and role mappings.
5. Implement Authorization Code Flow with PKCE.
6. Implement server-side session management.
7. Configure backend JWT validation.
8. Synchronize local application user identities.
9. Implement role and resource authorization.
10. Implement disabled account enforcement.
11. Implement token refresh and logout.
12. Establish authentication and authorization tests.

Full identity integration shall follow
its approved feature implementation
milestone.

The foundation sprint shall not be
required to implement every identity
capability prematurely.

## 7. Validation Criteria

- Users authenticate through the approved Keycloak flow.
- Invalid state and nonce values are rejected.
- Invalid PKCE verification is rejected.
- Unauthorized redirect URIs are rejected.
- Browser JavaScript cannot access session tokens.
- Missing access tokens are rejected.
- Invalid token signatures are rejected.
- Incorrect token issuers are rejected.
- Incorrect token audiences are rejected.
- Expired tokens are rejected.
- ID tokens are rejected as API access tokens.
- Ordinary consumers cannot execute admin operations.
- Disabled local accounts cannot access protected resources.
- Cookie-authenticated write operations enforce CSRF protection.
- Local sessions are invalidated after logout.
- Identity credentials remain outside application business tables.
- Authentication errors do not expose sensitive information.

## 8. Reconsideration Triggers

The identity architecture shall be reviewed if:

- Keycloak operational maintenance becomes disproportionate.
- Identity availability requirements cannot be satisfied.
- Regulatory requirements require different hosting arrangements.
- Identity federation requirements materially change.
- Required authentication capabilities become unavailable.
- A managed provider offers a substantially more suitable
  verified operational model.

Identity provider replacement shall require
a reviewed ADR and migration strategy.

## 9. Related References

- [Software Requirements Specification](../../requirements/SRS.md)
  - FR-001, FR-002, FR-003, and FR-004.
  - FR-028, FR-029, and FR-031.
  - NFR-009 through NFR-016.
- [System Design Document](../SDD.md)
  - Sections 6, 8, 9, 12, 14, and 15.
- [Database Design Document](../ERD.md)
  - Sections 7, 8, 9, 14, 15, and 17.
- [ADR-001 — Modular Monolith](ADR-001-modular-monolith.md)
- [ADR-003 — Technology Stack](ADR-003-technology-stack.md)
- [ADR-004 — Persistence Strategy](ADR-004-persistence-strategy.md)
- [ADR-005 — REST and OpenAPI](ADR-005-rest-openapi.md)
- DB-OD-023 — BFF session storage.
- DB-OD-024 — Keycloak hosting and storage.
- DB-OD-026 — Database privilege manifest.

### External References

- Keycloak Documentation:
  https://www.keycloak.org/documentation

- Keycloak OpenID Connect:
  https://www.keycloak.org/securing-apps/oidc-layers

- OpenID Connect Core:
  https://openid.net/specs/openid-connect-core-1_0.html

- OAuth 2.0 Security Best Current Practice:
  https://www.rfc-editor.org/rfc/rfc9700.html

- PKCE — RFC 7636:
  https://www.rfc-editor.org/rfc/rfc7636.html
