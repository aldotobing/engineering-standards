# Backend Architecture and Project Profile

This document records the actual architecture and technical decisions for this backend project. Unlike the general engineering rules in `AGENTS.md`, this file is project-specific and MUST be updated as decisions are verified or approved.

AI coding agents and contributors MUST read this document before making architectural, persistence, API, security, or deployment changes.

A `TODO`, blank value, or unresolved option means that the decision has not yet been recorded. It is not permission to invent a requirement. Follow the **Resolving Undefined Configuration and TODOs** policy in `AGENTS.md`:

- For an existing project, inspect source code, dependency manifests, configuration, migrations, deployment files, and actual behavior, then record verified facts.
- For a new project, use the defaults in `AGENTS.md` and the selection guidance below for ordinary choices that fit the requirements.
- For high-impact decisions such as authentication, authorization, tenant isolation, data classification, public contracts, data migration, or production infrastructure, recommend an option and obtain project-owner approval before committing to an assumption.
- If evidence is insufficient, leave the item marked as unresolved and record it in the Open Decisions section. Do not fabricate a value.

This file may contain unresolved TODOs during discovery and project setup. Before treating the architecture documentation as complete or production-ready, resolve all applicable TODOs, remove unused alternatives, and record any accepted exceptions. Provisional decisions MUST be labelled as provisional and confirmed before production use.

---

# 1. Project Profile

| Item | Project decision |
|---|---|
| Service / application name | TODO |
| Business purpose | TODO |
| Service type | TODO: modular monolith / microservice / worker / API / batch process |
| Primary consumers | TODO: browser app / mobile app / other services / partners / internal operators |
| Critical business workflows | TODO |
| Data classification | TODO: public / internal / confidential / sensitive / regulated |
| Availability / latency expectations | TODO |
| Deployment target | TODO: VPS / Kubernetes / ECS / serverless / platform-as-a-service / other |
| Repository owner / team | TODO |

## 1.1 Open Decisions

Keep unresolved decisions visible here rather than allowing agents to make silent assumptions. Remove an item when it is verified, approved, or no longer applicable.

| Decision | Why it matters | Recommended option / available evidence | Owner | Status |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | Open |

Status values: `Open`, `Proposed`, `Approved`, `Provisional`, or `Not applicable`.

# 2. Technology Stack

Record the choices actually used in this repository. Do not list alternatives as if they are installed dependencies.

| Concern | Selected technology | Version / policy | Reason / notes |
|---|---|---|---|
| Language | TODO | TODO | TODO |
| Runtime | TODO | TODO | TODO |
| Framework / HTTP router | TODO | TODO | TODO |
| API style | TODO: REST / gRPC / GraphQL / messaging | TODO | TODO |
| API contract | TODO: OpenAPI / Protobuf / GraphQL schema | TODO | TODO |
| Database | TODO | TODO | TODO |
| Database driver / ORM | TODO | TODO | TODO |
| Migration tool | TODO | TODO | TODO |
| Cache | TODO: none / Redis / other | TODO | TODO |
| Message broker / queue | TODO: none / RabbitMQ / Kafka / cloud queue / other | TODO | TODO |
| Authentication provider | TODO | TODO | TODO |
| Authorization model | TODO: RBAC / ABAC / ReBAC / combination | TODO | TODO |
| Validation | TODO | TODO | TODO |
| Logging | TODO | TODO | TODO |
| Metrics / tracing | TODO | TODO | TODO |
| Testing | TODO | TODO | TODO |
| Build / package manager | TODO | TODO | TODO |
| Container / deployment | TODO | TODO | TODO |

## 2.1 Default Selection Guidance

Use these options as a starting point for new projects, not as a reason to replace a working stack:

| Ecosystem | Sensible default |
|---|---|
| Java | Supported Java LTS + Spring Boot + Maven or Gradle |
| Go | Supported Go release + `net/http`; add Chi, Echo, or Gin only when useful |
| Node.js | Supported Node.js LTS + TypeScript + NestJS for structured services or Fastify for lean services |
| Python | Supported Python release + FastAPI for APIs or Django for a broader application |
| Relational persistence | PostgreSQL |
| Cache | Redis only for a specific caching, coordination, or ephemeral-state requirement |
| API contract | OpenAPI for HTTP APIs; Protobuf for gRPC |
| Observability | Structured logs, metrics, traces, and OpenTelemetry where supported |
| Integration tests | Native test framework plus real database/dependency instances, often via Testcontainers |

### Default resolution rules

For a new project, the defaults above may be selected without repeatedly asking for approval when they fit the requirements. Apply these additional rules:

- **Architecture:** start with a modular monolith. Do not select microservices without a demonstrated need for independent deployment, scaling, ownership, fault isolation, or a separate security boundary.
- **HTTP API:** start with REST/JSON and OpenAPI for conventional request/response APIs. Use gRPC, GraphQL, or messaging only when their specific benefits match the consumer and workload requirements.
- **Relational persistence:** PostgreSQL is the default when relational persistence is needed and no existing platform constraint dictates otherwise.
- **Cache and broker:** default to none. Add Redis or a message broker only for a documented use case and failure/consistency plan.
- **Authentication and authorization:** there is no universal provider or authorization model. Establish identity flows, actors, resource ownership, tenant boundaries, and permission requirements before selecting them. Enforce least privilege and server-side authorization regardless of the selected model.
- **Observability:** use structured logs with correlation identifiers as a baseline. Add metrics and distributed tracing appropriate to the runtime and deployment platform; prefer OpenTelemetry when supported.
- **Migrations:** use versioned, reviewable migrations compatible with the chosen language and database. Do not make undocumented schema changes at application startup in production.
- **Language and framework:** follow the team's supported standard when known. Otherwise recommend a suitable option based on workload, team expertise, ecosystem maturity, and operations; do not pretend there is one universally correct backend stack.

If a selected default has material cost, security, compliance, data portability, or operational implications not covered by the requirements, record it as `Proposed` and request approval before production commitment.

## 2.2 Commands

Document exact, repository-verified commands. Do not invent commands or rely on commands from another project.

| Purpose | Command |
|---|---|
| Install dependencies | TODO |
| Run locally | TODO |
| Run all tests | TODO |
| Run unit tests | TODO |
| Run integration tests | TODO |
| Format | TODO |
| Lint / static analysis | TODO |
| Type check / compile | TODO |
| Build artifact | TODO |
| Run database migrations | TODO |
| Generate API clients / code | TODO |
| Run locally with dependencies | TODO |

---

# 3. Architecture Style and Boundaries

## 3.1 Chosen Architecture

Selected style: TODO

Default recommendation: **modular monolith with explicit business modules and pragmatic layered/ports-and-adapters boundaries**.

Explain the reason for the selected style:

- TODO

Explain which constraints may justify a different structure:

- TODO

## 3.2 Request / Message Flow

Describe the real execution path. Example only:

```text
HTTP / RPC / Message Entry Point
            |
            v
Transport Handler / Controller / Consumer
            |
            v
Authentication + Authorization + Input Validation
            |
            v
Application Use Case / Service
            |
            +------> Domain Rules / Invariants
            |
            +------> Repository / Unit of Work
            |                 |
            |                 v
            |              Database
            |
            +------> External Client / Publisher
                              |
                              v
                    External API / Message Broker
```

Replace or annotate this diagram to match the actual middleware order, transaction boundaries, and exception flow. Do not assume that all systems use the same order.

## 3.3 Module Ownership

List business modules, their responsibilities, and the data they own.

| Module / bounded context | Responsibility | Data owned | Public contract / allowed consumers |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

Rules:

- A module owns its business rules and authoritative data.
- Other modules should use its public application interface or published contract instead of reaching into its internal implementation.
- Avoid circular module dependencies.
- Cross-module transactions must be deliberate and documented.

## 3.4 Dependency Rules

Document allowed dependency direction:

```text
Transport / Delivery  --->  Application  --->  Domain
Infrastructure        --->  Application / Domain contracts
```

Adapt this diagram to the real project. Record prohibited dependencies, framework boundaries, and any approved exceptions.

---

# 4. Suggested Project Structures

Choose one structure consistent with the language and domain. These are reference examples, not mandatory directory layouts.

## 4.1 Feature / Module-Oriented Structure

```text
src/
  modules/
    accounts/
      transport/
      application/
      domain/
      infrastructure/
      tests/
    orders/
      transport/
      application/
      domain/
      infrastructure/
      tests/
  shared/
    configuration/
    observability/
    security/
    errors/
  bootstrap/
```

Use this when business capabilities are the primary organization boundary. Keep `shared` small; it must not become a dumping ground.

## 4.2 Go Reference Structure

```text
cmd/
  api/
    main.go
  worker/
    main.go
internal/
  accounts/
  orders/
  platform/
    config/
    database/
    httpserver/
    observability/
  adapters/
    postgres/
    external/
api/
  openapi.yaml
migrations/
```

Use `internal` to keep implementation packages private to the module. Use `pkg` only when a package is intentionally designed for reuse by external consumers; do not create it by convention alone.

## 4.3 Java / Spring Reference Structure

```text
src/main/java/com/example/service/
  accounts/
    api/
    application/
    domain/
    infrastructure/
  orders/
    api/
    application/
    domain/
    infrastructure/
  shared/
    configuration/
    security/
    observability/
src/main/resources/
  application.yml
  db/migration/
src/test/java/
```

Prefer package-by-feature for business modules. Avoid a single global `controller`, `service`, and `repository` package that mixes unrelated domains as the system grows.

## 4.4 Node.js / TypeScript Reference Structure

```text
src/
  modules/
    accounts/
      accounts.routes.ts
      accounts.controller.ts
      accounts.service.ts
      accounts.repository.ts
      accounts.schema.ts
      accounts.types.ts
    orders/
      ...
  infrastructure/
    database/
    messaging/
    external-clients/
  shared/
    config/
    errors/
    observability/
  app.ts
  server.ts
```

Do not create one file per layer mechanically if a module is very small. Keep related code close together.

## 4.5 Python Reference Structure

```text
app/
  modules/
    accounts/
      router.py
      schemas.py
      service.py
      repository.py
      models.py
    orders/
      ...
  infrastructure/
    database.py
    messaging.py
    external_clients/
  core/
    config.py
    security.py
    observability.py
  main.py
migrations/
tests/
```

Adapt names and structure to framework idioms. Do not maintain duplicate layers without a clear reason.

---

# 5. API Contract

| Concern | Project convention |
|---|---|
| API base path | TODO |
| API versioning strategy | TODO |
| Content type | TODO |
| Naming convention | TODO |
| Authentication mechanism | TODO |
| Authorization enforcement | TODO |
| Request validation | TODO |
| Success response shape | TODO |
| Error response format | TODO: RFC 9457 or documented equivalent |
| Pagination convention | TODO |
| Filtering / sorting convention | TODO |
| Date/time format | TODO: generally ISO 8601 / RFC 3339 with explicit UTC offset or `Z` |
| Idempotency policy | TODO |
| Rate limit policy | TODO |
| Deprecation policy | TODO |

## 5.1 Contract Rules

- OpenAPI or the selected interface definition is the source of truth for public API contracts.
- Every endpoint must define authentication and authorization expectations.
- Document request constraints, response schemas, error cases, and pagination behavior.
- Do not expose internal entity models directly without reviewing data exposure and compatibility implications.
- Treat additive changes as the default; document breaking changes and consumer migration steps.

## 5.2 Error Contract Example

Use RFC 9457 Problem Details or the established equivalent. Example shape:

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Request validation failed",
  "status": 400,
  "detail": "One or more fields are invalid.",
  "instance": "/v1/orders",
  "code": "VALIDATION_ERROR",
  "requestId": "request-correlation-id",
  "errors": [
    {
      "field": "quantity",
      "code": "OUT_OF_RANGE",
      "message": "Quantity must be greater than zero."
    }
  ]
}
```

This is illustrative. Keep the actual contract consistent, stable, and free of stack traces, SQL details, or sensitive information.

---

# 6. Data Architecture

## 6.1 Data Ownership

| Data domain | Authoritative store | Owning module | Retention / classification |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

Document which system is authoritative for each important piece of data. Avoid multiple writers for the same data without an explicit consistency design.

## 6.2 Database Conventions

| Concern | Project convention |
|---|---|
| Database engine | TODO |
| Schema naming | TODO |
| Table naming | TODO |
| Primary key strategy | TODO |
| Foreign key policy | TODO |
| Timestamp convention | TODO |
| Soft delete policy | TODO: use only where required by business or audit needs |
| Migration tool and location | TODO |
| Connection pool settings | TODO |
| Transaction isolation assumptions | TODO |
| Backup / restore owner | TODO |

Document important uniqueness rules, invariants, partitioning, retention, and indexing assumptions.

## 6.3 Transaction Boundaries

For each critical workflow, document:

- What must be atomic.
- Which records are read and written.
- Which constraints protect concurrent operations.
- Whether optimistic or pessimistic locking is used.
- What happens if an external API or message broker fails.
- Whether an outbox, saga, retry, or reconciliation process is needed.

| Workflow | Transaction boundary | Concurrency strategy | External side effects / recovery |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

## 6.4 Cache Policy

If a cache is used, document:

| Cached data | Key structure / scope | TTL | Invalidation | Staleness tolerance | Failure behavior |
|---|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO | TODO |

If no cache is used, state that explicitly. Do not add a cache without a consistency and invalidation policy.

---

# 7. Security Architecture

Security-sensitive behavior must be explicit. Do not leave these decisions to inference from implementation details.

## 7.1 Identity and Authentication

| Concern | Decision |
|---|---|
| Identity provider / authentication system | TODO |
| User identity key | TODO |
| Session / token type | TODO |
| Token issuer and audience | TODO |
| Token lifetime and refresh policy | TODO |
| Key storage and rotation | TODO |
| Password hashing policy, if applicable | TODO |
| Account recovery policy | TODO |
| Service-to-service identity | TODO |

## 7.2 Authorization Model

Selected model: TODO: RBAC / ABAC / ReBAC / hybrid

Define:

- Roles and permissions.
- Resource ownership rules.
- Tenant / organization / branch isolation rules.
- Administrative and support access boundaries.
- Field/property-level restrictions.
- Background worker authorization assumptions.
- System-to-system permissions.

| Actor / role | Resource | Action | Scope / condition |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

Authorization must be checked server-side for every protected operation and object. Do not assume a role check alone proves access to a specific record.

## 7.3 Trust Boundaries and Threats

List internet-facing endpoints, internal services, queues, webhooks, file ingestion, administrative surfaces, and third-party integrations.

| Entry point / boundary | Untrusted input | Main threats | Required controls |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

Review applicable OWASP ASVS and OWASP API Security Top 10 requirements. Record accepted risks and compensating controls.

## 7.4 Secrets and Sensitive Data

| Secret / data class | Storage location | Authorized consumers | Rotation / retention |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

Never place actual secret values in this document. Record references to secret-manager paths or deployment configuration names only when appropriate.

---

# 8. External Integrations and Messaging

| Dependency | Purpose | Protocol | Timeout | Retry / idempotency | Failure behavior |
|---|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO | TODO |

Document:

- Authentication mechanism and credential ownership.
- Request/response or event contracts.
- Timeout and retry budgets.
- Rate limits and quotas.
- Circuit breaker or bulkhead behavior where used.
- Idempotency strategy.
- Reconciliation and dead-letter procedures.
- Data classification shared with the provider.

For messages, document schema ownership, ordering requirements, delivery semantics, consumer groups, retention, dead-letter handling, and replay policy.

---

# 9. Observability and Operations

| Concern | Project convention |
|---|---|
| Log format and destination | TODO |
| Correlation / trace ID propagation | TODO |
| Metrics system | TODO |
| Distributed tracing | TODO |
| Health endpoints / probes | TODO |
| Alerting owner | TODO |
| Service-level objectives | TODO |
| Dashboard links | TODO |
| Runbook location | TODO |
| Incident owner / escalation | TODO |

## 9.1 Required Signals

For production services, define the key signals needed to understand:

- Traffic: request rate, job throughput, queue ingress.
- Errors: application failures, dependency failures, rejected work.
- Latency: request and critical dependency duration.
- Saturation: CPU, memory, connection pools, worker capacity, queue depth.
- Business outcomes: completion/failure of critical workflows where useful.

Do not use high-cardinality or sensitive values as metric labels. Do not expose secrets or personal information in telemetry.

## 9.2 Reliability Objectives

| Critical workflow | Success objective | Latency objective | Recovery expectation |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

Set objectives based on product needs and actual dependency capabilities, not arbitrary industry numbers.

---

# 10. Deployment and Runtime

| Concern | Project convention |
|---|---|
| Build artifact | TODO |
| Container image | TODO |
| Runtime user | TODO |
| Network exposure | TODO |
| CPU / memory limits | TODO |
| Environment configuration | TODO |
| Secret injection | TODO |
| Database migration deployment | TODO |
| Health check configuration | TODO |
| Graceful shutdown timeout | TODO |
| Rollout strategy | TODO |
| Rollback / forward-fix strategy | TODO |
| Backup / recovery process | TODO |

Record the actual CI/CD workflow and deployment owner. Keep deployment artifacts immutable between environments where practical.

---

# 11. Architecture Decision Records

Use short ADRs for decisions with material long-term effects, such as:

- Choosing a framework, database, or messaging platform.
- Splitting or combining services.
- Defining tenant isolation and authorization models.
- Choosing transaction or consistency strategies.
- Introducing caching or event-driven processing.
- Changing public API or message contracts.
- Making security or data-retention trade-offs.

Suggested location: `docs/adr/`.

Suggested ADR format:

```text
# ADR-NNN: <Decision title>

- Status: Proposed | Accepted | Superseded | Rejected
- Date: YYYY-MM-DD

## Context
What problem or constraint requires a decision?

## Decision
What are we choosing?

## Alternatives considered
What viable options were evaluated?

## Consequences
What becomes easier, harder, more expensive, or riskier?

## Security / operational impact
What changes for security, reliability, observability, and operations?
```

---

# 12. Project-Specific Rules and Exceptions

List additional rules that are unique to this service.

- TODO

Document exceptions to `AGENTS.md` with the affected area, reason, owner, risk, and review date. A local exception must not silently weaken authentication, authorization, data protection, or other critical security controls.

---

# 13. Project Readiness Checklist

Before this document is treated as the approved source of truth for implementation or production operation, verify the following:

- [ ] Project purpose, consumers, critical workflows, and data classification are documented.
- [ ] Language, runtime, framework, dependencies, and exact repository commands are verified.
- [ ] Architecture style, module ownership, and dependency boundaries are documented.
- [ ] API contracts and compatibility/versioning rules are documented.
- [ ] Database ownership, constraints, migrations, transaction assumptions, and backup/recovery responsibilities are documented.
- [ ] Authentication, authorization, resource ownership, and tenant isolation are explicitly defined.
- [ ] Trust boundaries, secrets, sensitive data, and external integrations are documented.
- [ ] Timeouts, retries, idempotency, rate limits, and failure behavior are defined where applicable.
- [ ] Logging, metrics, tracing, alerting, and operational ownership are documented.
- [ ] Deployment, health checks, graceful shutdown, rollout, rollback, and recovery procedures are documented.
- [ ] Every remaining TODO is either resolved, marked `Not applicable`, or listed as an open decision with an owner and next action.
- [ ] Provisional decisions are clearly labelled and are not mistaken for production-approved decisions.

A project may be developed while some decisions remain open, but implementation MUST NOT silently cross an unresolved high-impact boundary. Production readiness requires explicit resolution of all applicable security, data, operational, and deployment decisions.
