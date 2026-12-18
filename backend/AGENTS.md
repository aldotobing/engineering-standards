# AGENTS.md

# Backend Engineering Standards

This document defines the engineering standards, architectural principles, security requirements, development workflow, and quality expectations for backend services in this repository.

These instructions apply to human contributors and AI coding agents. They are technology-aware but not framework-prescriptive. The selected project stack and its concrete architecture are documented in `ARCHITECTURE.md` and the repository configuration.

The objective is to build backend software that is secure, reliable, correct, observable, maintainable, and straightforward to operate.

The standards use **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** in their ordinary normative sense. Mandatory requirements may only be relaxed with an explicit, documented technical or business justification.

---

# 1. Engineering Principles

## 1.1 Understand Before Changing

Do not begin implementation by guessing.

Before modifying code:

1. Read this file and the project-specific guidance in `ARCHITECTURE.md`.
2. Inspect the repository structure, build files, dependency manifests, configuration, and existing tests.
3. Trace the relevant request or event flow from entry point to business logic, data access, and external dependencies.
4. Identify existing conventions, shared utilities, error handling, transaction boundaries, and security controls.
5. Read the relevant API contract, schema, migration, and documentation.
6. Understand the expected behavior and acceptance criteria.

Do not infer behavior from filenames, comments, or types alone when the implementation can be inspected.

## 1.2 Correctness Before Cleverness

Prefer code whose behavior is easy to understand, test, and reason about.

- Prefer explicit control flow over clever shortcuts.
- Prefer simple data structures and clear ownership.
- Avoid unnecessary reflection, metaprogramming, generics, inheritance, or framework abstractions.
- Do not introduce a pattern unless it solves a real problem.
- Make invalid states difficult to represent where practical.
- Preserve business invariants at the appropriate domain or persistence boundary.

## 1.3 KISS, YAGNI, and Pragmatic SOLID

Apply KISS, YAGNI, and SOLID as design tools, not as rituals.

- **KISS:** choose the least complex design that meets the actual requirements.
- **YAGNI:** do not build speculative extension points or future features without a concrete need.
- **SRP:** give a module one coherent reason to change. This does not mean every function needs its own class.
- **OCP:** prefer adding behavior through stable boundaries when change is expected. Do not create plugin systems for hypothetical extensions.
- **LSP:** implementations must honor the behavioral contracts of their interfaces and base types.
- **ISP:** keep interfaces focused on the needs of their consumers.
- **DIP:** business policy should not be tightly coupled to databases, frameworks, vendors, or transport details when a meaningful boundary is needed.

Do not create interfaces for every class or abstraction for every dependency. Introduce an interface when it provides a meaningful boundary, supports a real alternative, or improves isolation and testing.

## 1.4 DRY Without Premature Abstraction

DRY means avoiding duplicated knowledge and rules, not eliminating every repeated line of code.

- Centralize business rules that must remain consistent.
- Reuse stable, genuinely shared behavior.
- Keep unrelated domain concepts separate even when their current implementation looks similar.
- Avoid generic utility packages that become dumping grounds.
- Prefer duplication over a premature abstraction that couples independent features.
- Do not create shared libraries until ownership, semantics, and reuse are understood.

## 1.5 High Cohesion, Low Coupling

- Group code by business capability or coherent responsibility.
- Keep module boundaries explicit.
- Avoid circular dependencies.
- Avoid global mutable state and hidden service locators.
- Make dependencies visible through constructors or function parameters.
- Keep domain rules independent of transport and infrastructure concerns when complexity warrants it.

## 1.6 Scope Discipline

- Keep changes focused on the requested behavior.
- Do not refactor unrelated modules, rename unrelated files, or reformat the whole repository.
- Do not change public contracts or business behavior accidentally.
- Do not add dependencies without a clear reason.
- Do not conceal breaking changes in a feature implementation.
- Explain any necessary deviation from established conventions.

## 1.7 Verify, Do Not Assume

Never claim that code, tests, migrations, deployment, or security controls work unless they have been verified.

If a check cannot be run, report the exact limitation. Distinguish verified facts from assumptions and proposed follow-up work.

---

# 2. Default Technology Baseline

The following is a flexible starting point, not a mandate. The project-specific choices in `ARCHITECTURE.md`, existing repository, and deployment constraints take precedence.

| Concern | Recommended default | Alternatives / selection guidance |
|---|---|---|
| Primary language | Use the language already established by the repository | Choose based on team expertise, runtime needs, ecosystem maturity, and operational constraints |
| Java backend | A supported Java LTS release with Spring Boot | Spring MVC for conventional HTTP APIs; WebFlux only when reactive I/O provides a real benefit |
| Go backend | A supported Go release, standard library `net/http` first | Chi, Echo, or Gin when routing/middleware needs justify them; avoid framework dependency by default |
| Node.js backend | Supported Node.js LTS with TypeScript | NestJS for structured modular applications; Fastify for lean HTTP services; keep Express where it is already established |
| Python backend | Supported Python release | FastAPI for typed APIs; Django for a broader batteries-included application; choose based on workload |
| Relational database | PostgreSQL | Use the repository's established relational database where migration cost or platform constraints justify it |
| Cache / ephemeral state | Redis only when required | Do not add a cache before identifying the bottleneck and consistency requirements |
| API style | REST over HTTP with JSON | gRPC for suitable service-to-service contracts or streaming; asynchronous messaging for decoupled workflows |
| API contract | OpenAPI | Use a version supported by the selected tooling; prefer a current stable release and keep the contract accurate |
| Authentication | Established framework or identity provider using standard protocols | OIDC/OAuth 2.x for delegated identity and authorization; secure server sessions where appropriate |
| Database migrations | Versioned migration tool | Flyway, Liquibase, Alembic, golang-migrate, or an established equivalent |
| Testing | Native test framework plus integration tests | Testcontainers or equivalent for real dependency integration where practical |
| Observability | Structured logs, metrics, traces; OpenTelemetry where supported | Existing platform-native tooling is acceptable if signals remain correlatable |
| Deployment | OCI container when containerized deployment is used | Follow the target platform's native packaging model when containers are not appropriate |

Do not upgrade a project's runtime or framework merely to match this table. Use supported versions compatible with the repository and plan upgrades separately.

## 2.1 Technology Selection Rules

When starting a new service:

1. Prefer the team's proven language and operational ecosystem.
2. Prefer a modular monolith for a single product or bounded deployment unless independent deployment/scaling/ownership is genuinely required.
3. Prefer PostgreSQL for relational data unless another datastore has a clear workload or platform advantage.
4. Start with synchronous HTTP for straightforward request/response work. Add queues or streaming only when asynchronous processing, buffering, fan-out, or event distribution is required.
5. Add Redis only for a defined use case such as caching, rate limiting, short-lived coordination, or ephemeral data.
6. Keep frameworks and infrastructure replaceable at meaningful boundaries, not through abstractions that add no value.

Document significant decisions and trade-offs in `ARCHITECTURE.md` or an Architecture Decision Record (ADR).

## 2.2 Resolving Undefined Configuration and TODOs

A `TODO`, blank value, or unresolved option in `ARCHITECTURE.md` means **the decision has not yet been recorded**. It is not an instruction to invent a requirement, and it does not automatically mean implementation must stop.

AI agents MUST resolve unknowns using this order of precedence:

1. Explicit requirements and decisions stated by the user or project owner.
2. The existing repository, runtime configuration, dependency manifests, deployment files, database schema, API contracts, and verified behavior.
3. Decisions already recorded as accepted in `ARCHITECTURE.md` or an ADR.
4. The defaults and selection guidance in this `AGENTS.md` and `ARCHITECTURE.md`.
5. A reasoned recommendation based on the actual workload, team capabilities, security needs, and operational constraints.

Do not treat an old document as more authoritative than the working code and configuration when they conflict. Report the discrepancy and avoid silently changing either side.

### Existing projects

- Inspect the implementation and configuration before filling in project documentation.
- Record what the project actually uses, including versions and verified commands.
- Do not replace an established technology merely because another option appears in the recommended baseline.
- If a field cannot be established from available evidence, leave it explicitly marked as unresolved and explain what evidence or decision is missing.

### New projects

- Use the recommended defaults in this document for ordinary, low-risk choices when they fit the stated requirements.
- The modular monolith, PostgreSQL for relational data, REST/JSON with OpenAPI for conventional HTTP APIs, structured logging, and versioned database migrations are the starting defaults unless requirements justify another choice.
- Do not add Redis, a message broker, microservices, distributed tracing infrastructure, or other operational components without a concrete need. Use no cache or broker as the initial choice when none is required.
- Select language and framework based on the team's established standard, project constraints, and operational capabilities. If these are unknown and the choice materially affects the project, present a recommendation with trade-offs rather than selecting arbitrarily.
- Authentication provider, identity lifecycle, authorization model, tenant isolation, data classification, retention, and production deployment boundaries require explicit requirements. Recommend a secure approach, but obtain project-owner approval before committing to an assumption that materially affects these areas.

### Decision and approval rules

- For low-impact choices with a documented default, the agent MAY apply the default and record it in `ARCHITECTURE.md`.
- For high-impact choices, the agent MUST state the unresolved question, recommend an option, explain the material trade-offs, and obtain approval before implementing an irreversible or security-sensitive decision.
- A high-impact choice includes changes to public API contracts, identity/authentication, authorization, tenant or customer data isolation, data classification or retention, database engine or data migration strategy, consistency guarantees, external integrations, production infrastructure, and security controls.
- For prototypes or explicitly authorized scaffolding, an agent MAY use a clearly labelled provisional default, provided it does not expose real data or create production security assumptions. Mark the decision `Provisional`, state the assumption, and identify what must be confirmed before production.
- Once a decision is approved or verified, update `ARCHITECTURE.md` and create an ADR when the decision has meaningful long-term consequences.
- Do not leave unresolved `TODO` entries in project documentation presented as complete. It is acceptable to leave them during project discovery, but list them as open decisions and do not pretend they have been resolved.

---

# 3. Architecture and Module Boundaries

## 3.1 Default Architecture: Modular Monolith

A modular monolith is the default starting architecture for a new backend unless requirements demonstrate a need for independently deployable services.

- Organize modules around business capabilities or bounded contexts.
- Keep module APIs and ownership explicit.
- Prevent direct access to another module's internal implementation or tables without an agreed contract.
- Keep deployment and local development simple while the system is small.
- Extract a service only when independent scaling, deployment, ownership, fault isolation, security boundary, or technology constraints justify the distributed-system cost.

Microservices introduce network failure, data ownership, consistency, observability, deployment, and operational complexity. Do not adopt them solely to appear scalable or modern.

## 3.2 Layering and Dependency Direction

Use a pragmatic layered or ports-and-adapters approach where it improves clarity:

- **Transport / interface:** HTTP handlers, controllers, RPC endpoints, message consumers, input/output mapping.
- **Application:** use cases, orchestration, transaction boundaries, authorization coordination.
- **Domain:** business rules, invariants, and domain concepts where the domain warrants them.
- **Infrastructure:** database repositories, external clients, queues, filesystem, framework integrations.

The domain and application policy SHOULD NOT depend directly on transport frameworks or concrete infrastructure implementations when that coupling would make change and testing difficult.

Do not force every CRUD endpoint into a large Clean Architecture structure. A small service may use fewer layers as long as responsibilities and boundaries remain clear.

## 3.3 Responsibilities

- Handlers/controllers parse transport input, invoke application behavior, and map results to transport responses.
- Application services/use cases coordinate workflows and transaction boundaries.
- Domain logic owns business invariants, not HTTP or database concerns.
- Repositories/data-access components encapsulate persistence operations when a boundary is useful.
- External service clients encapsulate vendor-specific protocols and errors.
- Background workers invoke application behavior; they should not duplicate business rules from HTTP handlers.

Avoid putting business workflows in controllers, ORM hooks, global middleware, or database triggers unless that is an intentional and documented design.

## 3.4 Interfaces and Dependency Injection

- Define interfaces at the consumer boundary when they provide useful isolation.
- Keep interfaces small and behavior-focused.
- Prefer constructor/function injection over hidden global dependencies.
- Avoid interfaces with only one implementation when no boundary or testability benefit exists.
- Avoid inheritance-heavy designs when composition is clearer.
- Do not mock every dependency by default; integration tests should exercise important real boundaries.

## 3.5 DTOs, Domain Models, and Persistence Models

- Treat external request/response models as contracts, not as internal domain objects.
- Do not bind untrusted request bodies directly to privileged persistence entities.
- Use explicit input DTOs or allow-listed fields to prevent mass assignment.
- Separate persistence models from domain models when their lifecycle, invariants, or structure differ materially.
- Avoid duplicate model layers that merely copy fields without adding a boundary or behavior.

## 3.6 Naming and Organization

- Use names that describe business meaning and responsibility.
- Avoid vague names such as `Common`, `Manager`, `Helper`, `BaseService`, or `Utils` when a more precise name is available.
- Keep files and packages cohesive.
- Follow idiomatic naming conventions of the selected language.
- Avoid placing unrelated business capabilities in a single package.

Use the project-specific directory structure defined in `ARCHITECTURE.md`. Do not impose a generic folder structure on an existing codebase.

---

# 4. SOLID, DRY, and Maintainable Code

## 4.1 Functions and Methods

- Keep functions focused and reasonably small.
- Make inputs, outputs, and side effects clear.
- Avoid hidden I/O in functions that appear to be pure transformations.
- Keep branching and nesting understandable.
- Return meaningful errors rather than ambiguous sentinel values.
- Avoid boolean parameters that substantially change a function's behavior; prefer explicit operations or options when clarity improves.

## 4.2 State and Mutability

- Keep mutable state local where possible.
- Prefer immutable values for data that should not change.
- Make ownership and lifecycle of shared state explicit.
- Protect shared mutable state against concurrent access.
- Avoid package-level mutable state unless its lifecycle and concurrency guarantees are clear.

## 4.3 Error Handling

- Handle errors at the layer that can make a meaningful decision.
- Preserve useful error context while avoiding sensitive information.
- Do not silently swallow errors.
- Do not use exceptions/panics for normal control flow.
- Do not expose stack traces, SQL statements, internal hostnames, or infrastructure details to API clients.
- Distinguish validation, authentication, authorization, conflict, dependency, and unexpected internal failures.
- Use centralized error mapping only when it preserves domain meaning and does not hide handling decisions.

Errors should be observable and actionable without leaking secrets or personal data.

## 4.4 Configuration

- Keep environment-specific configuration outside source code.
- Validate required configuration at startup and fail fast with a safe, actionable message.
- Use typed configuration structures where supported.
- Define explicit defaults only when they are safe.
- Do not silently substitute insecure defaults for missing production configuration.
- Keep configuration names consistent and document their purpose.

## 4.5 Dependencies

- Prefer the standard library when it is sufficient and maintainable.
- Add a dependency only when its benefit outweighs maintenance, security, operational, and supply-chain costs.
- Prefer maintained libraries with active security practices and broad adoption.
- Avoid duplicate libraries for the same concern.
- Pin or lock dependencies according to ecosystem conventions.
- Review dependency licenses and transitive dependencies when required by project policy.
- Remove unused dependencies.

---

# 5. API Design and HTTP Semantics

## 5.1 Contract-First and Consistent APIs

- Define and maintain API contracts, preferably with OpenAPI for HTTP APIs.
- Keep documentation synchronized with actual behavior.
- Use consistent resource naming, status codes, validation, pagination, and error formats.
- Prefer resource-oriented URLs and standard HTTP semantics.
- Do not expose internal database table names or implementation details as public API concepts without a deliberate reason.
- Do not invent endpoints or payload fields; inspect the existing contract or confirm the requirement.

## 5.2 HTTP Method Semantics

Use methods according to their intended semantics:

- `GET` retrieves data and MUST NOT perform business state changes.
- `POST` creates a resource or invokes an operation that is not naturally idempotent.
- `PUT` replaces a resource representation and SHOULD be idempotent.
- `PATCH` applies a partial update with clearly defined semantics.
- `DELETE` removes or deactivates a resource and SHOULD be idempotent in intended effect.

Do not use `GET` for actions that mutate state. Respect caching and intermediary behavior.

## 5.3 Status Codes and Error Responses

Use appropriate HTTP status codes, including:

- `200` for successful responses with a representation.
- `201` for resource creation.
- `202` when processing has been accepted but is not complete.
- `204` for successful operations with no response body.
- `400` for malformed or invalid requests.
- `401` when authentication is missing or invalid.
- `403` when the caller is authenticated but not permitted.
- `404` when the resource does not exist or policy intentionally conceals its existence.
- `409` for state conflicts.
- `422` for semantically invalid content when this distinction is part of the API convention.
- `429` for rate or quota limits.
- `5xx` for server-side or dependency failures.

Use a consistent, machine-readable error format. Prefer RFC 9457 Problem Details or a clearly documented equivalent. Never return internal exception messages as public error details.

## 5.4 Request Validation

- Validate input at the system boundary.
- Validate type, format, length, range, enum, and cross-field constraints.
- Reject unexpected fields where appropriate for the contract and security model.
- Use allow-lists for fields that may be sorted, filtered, selected, or updated.
- Apply limits to string sizes, array lengths, nested structures, page sizes, and batch counts.
- Do not assume frontend validation is sufficient.
- Validate again at the domain boundary when needed to preserve business invariants.

Validation must be both correct and bounded. Avoid accepting unbounded or pathological input.

## 5.5 Pagination, Filtering, and Sorting

- Require pagination for collection endpoints that can grow materially.
- Enforce a server-side maximum page size.
- Use stable ordering, including a deterministic tie-breaker.
- Validate sort fields against an allow-list; never interpolate arbitrary client input into SQL identifiers.
- Prefer cursor/keyset pagination for large or frequently changing datasets when offset pagination becomes inefficient or unstable.
- Set bounded filter complexity and query duration.

## 5.6 Versioning and Compatibility

- Prefer additive, backward-compatible changes where possible.
- Do not rename or remove fields, change meanings, or tighten validation incompatibly without a migration/versioning plan.
- Document breaking changes and deprecation timelines.
- Version public APIs according to project policy, not every internal refactor.
- Keep consumer compatibility in mind when changing event or message schemas.

## 5.7 Idempotency and Retries

- Design mutation endpoints and asynchronous consumers to handle duplicate delivery where practical.
- Use idempotency keys for operations where client retries could create duplicate financial, operational, or externally visible effects.
- Persist and scope idempotency records appropriately; define expiration and replay behavior.
- Do not assume a network timeout means the operation failed.
- Do not blindly retry non-idempotent operations.
- Make retries bounded and safe; see Section 11.

---

# 6. Data Access and Database Engineering

## 6.1 Database as a Correctness Boundary

Enforce critical invariants at the database level as well as in application logic when the data store supports it.

Use appropriate:

- Primary keys and foreign keys.
- Unique constraints.
- `NOT NULL` constraints.
- Check constraints.
- Transactions.
- Indexes.

Application-side checks alone are not sufficient for invariants vulnerable to concurrent requests.

## 6.2 SQL and Query Safety

- Use parameterized queries or safe query builders.
- Never concatenate untrusted input into SQL statements.
- Allow-list dynamic identifiers such as column names and sort directions.
- Select only required columns.
- Avoid `SELECT *` in stable application queries when explicit projection improves clarity and data minimization.
- Review query plans for expensive queries.
- Avoid N+1 query patterns.
- Use bulk operations where they materially reduce round trips without harming correctness.
- Set query timeouts or statement limits where supported.

ORM usage does not automatically make a query safe or efficient.

## 6.3 Transactions and Consistency

- Define transaction boundaries around business operations that must succeed or fail atomically.
- Keep transactions as short as practical.
- Do not perform slow network calls while holding database locks or open transactions unless the design explicitly requires it.
- Understand isolation levels and locking behavior.
- Handle deadlocks and serialization failures intentionally.
- Do not assume read-then-write logic is race-free.
- Use unique constraints, conditional updates, optimistic locking, or explicit locks for concurrency-sensitive invariants.
- Ensure money and other exact quantities use appropriate decimal/integer representations, never binary floating-point arithmetic for exact financial values.

For workflows spanning a database and an external system, do not assume a single local transaction can make both atomic. Consider an outbox, idempotent consumer, saga, or reconciliation process when warranted.

## 6.4 Schema Migrations

- Use versioned, reviewable migrations.
- Do not edit an already-applied migration in shared environments; add a new migration.
- Test migrations against realistic schema and data conditions.
- Make migrations safe for the application's deployment sequence.
- Prefer expand-and-contract for changes requiring zero/low downtime.
- Consider lock duration, table size, index creation behavior, defaults, and backfill cost.
- Make data backfills observable, restartable, and bounded.
- Define rollback or forward-fix strategy for risky changes.
- Do not let application startup unexpectedly perform destructive production schema changes unless this is an explicit, safe deployment design.

## 6.5 Data Modeling

- Model relationships and constraints explicitly.
- Choose data types according to semantics and expected ranges.
- Store timestamps consistently, preferably as UTC instants; convert to local time only at presentation or domain boundaries that require it.
- Distinguish an absent value from an empty value where the business semantics differ.
- Avoid storing derived values unless there is a documented consistency strategy.
- Document important denormalization decisions.
- Add indexes based on query patterns and measured plans, not speculation.

## 6.6 Connection and Resource Management

- Use connection pools with deliberate limits and timeouts.
- Size pools with awareness of database capacity and total service replicas.
- Close or release connections, rows, cursors, streams, and transactions deterministically.
- Avoid unbounded connection creation.
- Monitor pool saturation and query latency.

## 6.7 Caching

Caching is an optimization with correctness and operational costs.

Before adding a cache, define:

- The data being cached and why.
- Cache key structure and scope, including tenant/user scope where relevant.
- TTL and invalidation strategy.
- Acceptable staleness.
- Behavior when the cache is unavailable.
- Protection against cache stampedes and unbounded memory growth.

Do not use cache contents as the sole source of truth for critical business data unless the system is explicitly designed for it.

---

# 7. Security Requirements

Security is a design and implementation requirement, not a final checklist. Use OWASP ASVS as a verification reference and review applicable OWASP API Security risks during design and code review.

## 7.1 Threat Modeling and Secure Defaults

For sensitive or internet-facing features, identify:

- Assets and data that need protection.
- Trust boundaries and entry points.
- Actors, roles, and privileges.
- Abuse cases and likely attack paths.
- External dependencies and their trust level.
- Security controls and residual risks.

Apply least privilege, deny by default, secure defaults, defense in depth, and fail-safe behavior.

## 7.2 Authentication

- Use established, maintained authentication libraries or identity providers.
- Do not implement cryptographic protocols or password authentication from scratch.
- Verify credentials using constant-time/library-provided mechanisms where applicable.
- Store passwords only with a modern password hashing scheme such as Argon2id, or an approved alternative appropriate to the platform.
- Never store plaintext passwords or reversible password encryption.
- Enforce appropriate password reset, session expiration, account recovery, and credential rotation policies.
- Protect authentication endpoints against brute force and credential stuffing with rate limits and abuse controls.
- Do not log passwords, authentication tokens, recovery codes, or session identifiers.

For tokens, validate signature, permitted algorithm, issuer, audience, expiration, not-before, and relevant scopes/claims. Support key rotation. Do not accept unsigned tokens or choose verification algorithms based on untrusted token metadata.

Use secure, HttpOnly, appropriately SameSite cookies for browser sessions where applicable. If cookie-based authentication is used, evaluate and implement CSRF protection. Do not assume CORS is an authorization or CSRF defense.

## 7.3 Authorization: Check Every Object, Property, and Action

Authentication answers who the caller is. Authorization determines what that caller may do. They are not interchangeable.

- Enforce authorization on every protected request and message consumer.
- Check access to the specific object/resource, not only the endpoint or role.
- Check function-level permissions for administrative and privileged operations.
- Restrict which object properties the caller may read or modify.
- Enforce tenant, organization, branch, ownership, and relationship boundaries server-side.
- Deny by default when policy or context is missing.
- Avoid trusting user-supplied IDs, roles, tenant IDs, ownership flags, or privilege claims without validation.
- Avoid mass assignment by mapping only explicitly allowed input fields.
- Re-check authorization when asynchronous jobs execute if permissions or ownership can change between submission and execution.

Do not rely on hidden UI controls, client-side route guards, or unguessable identifiers as authorization controls. A UUID is not an access-control mechanism.

## 7.4 Input, Injection, and Output Safety

- Treat all external input as untrusted, including data from other internal services, queues, webhooks, files, and databases containing user-controlled content.
- Use parameterized database access.
- Avoid shell execution; when unavoidable, use safe process APIs, fixed executables, and strictly separated arguments. Never concatenate untrusted input into a shell command.
- Avoid unsafe deserialization and polymorphic type binding from untrusted input.
- Validate redirects and outbound URLs.
- Encode output for its eventual context when generating HTML, email templates, CSV, or other interpretable formats.
- Sanitize HTML using a maintained sanitizer when rich HTML is an explicit requirement.
- Protect against path traversal and unsafe file path construction.

## 7.5 SSRF and Outbound Requests

Any feature that fetches a user-provided URL or allows configurable outbound destinations MUST be treated as an SSRF risk.

- Prefer strict destination allow-lists.
- Block loopback, link-local, private, reserved, and metadata-service address ranges unless explicitly required and protected.
- Validate DNS resolution and the final destination; account for redirects and DNS rebinding.
- Restrict allowed schemes and ports.
- Apply outbound network controls where possible.
- Set connection and response timeouts and response size limits.
- Do not forward internal credentials or headers to arbitrary destinations.

## 7.6 Secrets and Configuration Security

- Never commit secrets, private keys, certificates, tokens, or real credentials.
- Never embed backend secrets in frontend bundles, container images, source maps, test fixtures, or logs.
- Use a secret manager or protected deployment secret mechanism for production credentials.
- Use separate credentials per environment and service where practical.
- Apply least privilege and rotate credentials after suspected exposure and according to policy.
- Avoid printing environment variables or full configuration at startup.
- Provide sanitized example configuration files only.

Environment variables are a configuration interface, not automatically a secure secret store. Protect access to the process environment and deployment system.

## 7.7 Transport and Cryptography

- Use TLS for untrusted networks and external service connections.
- Verify certificates; never disable certificate verification in production.
- Use maintained cryptographic libraries and standard protocols.
- Do not design custom encryption, token formats, key exchange, or hashing algorithms.
- Use authenticated encryption for application-level encryption where needed.
- Manage keys separately from encrypted data and define rotation/recovery procedures.
- Prefer modern platform defaults and approved cipher suites.

## 7.8 Rate Limits and Resource Exhaustion

Apply bounded resource consumption to public and expensive operations:

- Request body size and upload size.
- Page size, batch size, and filter complexity.
- Request duration and database query duration.
- Concurrent requests and per-user/per-tenant quotas.
- Password reset, OTP, email, SMS, export, report, and other billable workflows.
- Queue depth, worker concurrency, and retry count.
- Response size and decompression limits.

Rate limits should consider the caller identity, tenant, IP, operation cost, and abuse risk. Return a consistent `429` response and `Retry-After` where appropriate.

## 7.9 File Uploads and Downloads

- Enforce size limits before processing.
- Do not trust file extensions or client-provided MIME types.
- Validate file signatures/content where practical.
- Generate server-side storage names; do not use untrusted paths.
- Store uploads outside executable/web roots or in isolated object storage.
- Apply malware scanning or content disarm/reconstruction when risk and requirements justify it.
- Protect downloads with authorization checks and short-lived signed URLs where appropriate.
- Avoid parsing untrusted documents in privileged processes.
- Set safe content disposition and content type headers.

## 7.10 Webhooks and Third-Party Callbacks

- Verify webhook signatures using the provider's documented algorithm.
- Validate timestamps and reject stale/replayed requests where supported.
- Make handlers idempotent.
- Do not trust source IP alone unless used as an additional control.
- Validate event type, schema, account/tenant, and resource ownership.
- Acknowledge quickly and process asynchronously when appropriate.
- Store enough event identity to detect duplicates.

## 7.11 Sensitive Data and Privacy

- Collect and retain only data required for the business purpose.
- Classify sensitive data and apply appropriate access restrictions.
- Encrypt data in transit and at rest according to risk and platform capability.
- Mask or redact sensitive data in logs, errors, analytics, and test fixtures.
- Avoid returning fields a caller does not need.
- Define retention and deletion behavior where applicable.
- Do not copy production personal data into development environments without approved safeguards.

## 7.12 Logging Security Events

Record security-relevant events such as authentication failures, authorization denials, privilege changes, sensitive administrative actions, and suspicious abuse patterns.

Do not log passwords, access tokens, private keys, full payment data, secrets, or unnecessary personal information. Protect logs against unauthorized access and tampering, and define retention appropriate to risk and policy.

---

# 8. Concurrency and Distributed Workflows

## 8.1 Concurrency Safety

- Identify shared mutable state and protect it explicitly.
- Respect the concurrency model of the language and framework.
- Avoid blocking work on event-loop threads.
- Bound goroutines, threads, tasks, and concurrent work.
- Propagate cancellation and deadlines.
- Avoid holding locks while performing slow I/O.
- Use atomic operations or database constraints for race-sensitive invariants where appropriate.
- Test race-prone code where tooling supports it.

## 8.2 Timeouts and Deadlines

Every outbound network call and potentially blocking dependency operation MUST have an explicit timeout or deadline, unless the protocol/runtime has a well-defined enclosing deadline.

- Set connection, request, response, and pool-acquisition timeouts deliberately.
- Propagate request deadlines through internal calls.
- Do not let requests wait indefinitely for databases, queues, or third-party services.
- Choose timeouts based on a documented latency budget and dependency behavior.

## 8.3 Retries, Backoff, and Circuit Breaking

- Retry only failures that are plausibly transient.
- Use bounded retries with exponential backoff and jitter.
- Respect `Retry-After` when appropriate.
- Retry only idempotent operations, or operations protected by a reliable idempotency mechanism.
- Avoid retry multiplication across layers.
- Do not retry validation, authentication, authorization, or other permanent failures.
- Use circuit breakers, bulkheads, and concurrency limits when they materially protect the service from dependency failure.
- Ensure retries do not amplify an outage or exhaust resources.

## 8.4 Asynchronous Jobs and Messaging

- Assume messages may be delivered more than once unless exactly-once behavior is demonstrably provided end-to-end.
- Make consumers idempotent.
- Define retry policy, maximum attempts, visibility/lease duration, and dead-letter handling.
- Separate transient failures from poison messages.
- Preserve correlation and causation identifiers.
- Validate message schemas and producer identity.
- Define ordering requirements explicitly; do not assume global ordering.
- Monitor queue depth, oldest-message age, processing latency, and failure rates.
- Make jobs safe to resume or reconcile after partial failure.

## 8.5 External Side Effects

For payments, email/SMS, shipping, provisioning, or other external side effects:

- Persist intent and operation identity before or alongside execution where necessary.
- Use idempotency keys and provider reference IDs.
- Handle uncertain outcomes after timeouts.
- Reconcile local and provider state.
- Never assume a failed HTTP response means the provider performed no action.

---

# 9. Testing and Verification

Testing must verify behavior, invariants, security boundaries, and integration contracts. Compilation alone is not sufficient.

## 9.1 Testing Pyramid and Scope

Use the smallest effective test level:

- **Unit tests:** domain rules, pure functions, validation, transformations, and isolated logic.
- **Integration tests:** database queries, transactions, repositories, framework wiring, queues, and external adapters.
- **Contract tests:** API and message compatibility between producers and consumers.
- **End-to-end tests:** critical business workflows across real boundaries.
- **Security tests:** authorization, validation, abuse limits, and security-sensitive behavior.

Do not test every trivial getter. Focus on meaningful behavior and failure modes.

## 9.2 Test Quality

- Tests MUST be deterministic and isolated.
- Avoid depending on execution order, wall-clock timing, public internet services, or shared mutable test data.
- Use realistic database engines for integration tests when database semantics matter.
- Prefer disposable containers or isolated test databases where practical.
- Do not mock away the behavior that the test is supposed to verify.
- Use descriptive test names that communicate scenario and expectation.
- Test boundary cases, error paths, and concurrency-sensitive behavior where relevant.
- Keep fixtures minimal and explicit.

## 9.3 Security Test Cases

For protected endpoints and workflows, test at least the applicable cases:

- Unauthenticated caller.
- Authenticated caller without required permission.
- Caller accessing another user's or tenant's object.
- Caller attempting to modify protected properties.
- Expired, malformed, wrong-audience, or invalidly signed token.
- Invalid and oversized input.
- Replayed or duplicated requests/events.
- Rate limit and resource limit behavior.

A successful test for the authorized user does not prove authorization is correct.

## 9.4 Database and Migration Tests

- Test repository behavior against the actual database engine where practical.
- Test constraints and transactional behavior.
- Run migrations from a clean schema.
- Test migration upgrades from representative previous schema versions.
- Verify backfill and rollback/forward-fix procedures for high-risk changes.

## 9.5 Required Quality Gates

Before a task is complete, run the checks applicable to the repository:

1. Formatting.
2. Linting and static analysis.
3. Type checking or compiler checks.
4. Unit tests.
5. Integration and contract tests affected by the change.
6. Migration validation where applicable.
7. Security/dependency scanning required by CI.
8. Build and packaging checks.

Do not suppress, skip, or weaken a failing quality gate simply to make a pipeline green. If a check is unavailable or unrelated pre-existing failures block it, report that clearly.

---

# 10. Observability and Operations

A backend is not production-ready merely because it starts and returns successful responses. It must be diagnosable and operable.

## 10.1 Structured Logging

- Use structured logs with consistent fields.
- Include timestamp, severity, service name, environment, and correlation/trace identifiers where available.
- Log meaningful business and operational events without exposing sensitive data.
- Use appropriate severity levels.
- Avoid logging the same error at every layer.
- Avoid high-volume debug logging in production.
- Do not use logs as a substitute for metrics.

## 10.2 Metrics and Tracing

Instrument relevant services with:

- Request rate, latency, and error rate.
- Dependency latency and failure rate.
- Database pool utilization and query performance.
- Queue depth, message age, and processing failures.
- Resource utilization and saturation.
- Business-critical workflow outcomes where useful.

Use distributed tracing for cross-service or asynchronous flows when supported. Prefer vendor-neutral instrumentation such as OpenTelemetry where practical.

Avoid high-cardinality metric labels such as user IDs, request IDs, raw URLs, and arbitrary user input.

## 10.3 Health Checks

Define health endpoints or platform health probes with clear semantics:

- **Liveness:** indicates whether the process is alive and should not be restarted unnecessarily due to a temporary dependency outage.
- **Readiness:** indicates whether the instance can safely receive traffic.
- **Startup:** indicates whether initialization has completed when the platform supports it.

Do not expose secrets, dependency internals, or sensitive topology through public health endpoints.

## 10.4 Graceful Shutdown

- Stop accepting new work during shutdown.
- Allow in-flight requests or jobs a bounded drain period.
- Stop consumers and background workers safely.
- Close database pools, clients, telemetry exporters, and other resources.
- Respect the platform termination grace period.
- Do not acknowledge queue messages before work is safely completed or persisted.

## 10.5 Reliability and Service Objectives

For production services, define measurable reliability expectations when appropriate:

- Availability or successful request objective.
- Latency objective for critical operations.
- Error budget or acceptable failure level.
- Recovery expectations and operational ownership.

Alert on user-impacting symptoms and actionable conditions, not every transient internal event. Document critical dependencies and failure behavior.

## 10.6 Backups and Recovery

- Define backup frequency, retention, encryption, and access controls.
- Define recovery time and recovery point expectations where required.
- Test restore procedures; a backup that has never been restored is unverified.
- Consider point-in-time recovery and off-site or cross-account copies for critical data.
- Document recovery and reconciliation procedures.

---

# 11. Performance and Capacity

Performance optimization should be based on measurements and realistic workload assumptions.

- Establish latency and throughput expectations for critical endpoints.
- Profile before optimizing CPU or memory hotspots.
- Avoid unbounded collections, result sets, queues, and concurrency.
- Stream large files and datasets where appropriate.
- Avoid loading entire tables or large payloads into memory.
- Use pagination and bounded batch processing.
- Avoid N+1 queries and chatty service-to-service calls.
- Use database indexes based on observed query patterns and plans.
- Apply caching only with explicit consistency and invalidation semantics.
- Consider connection pool capacity across all replicas.
- Apply backpressure when downstream systems cannot keep up.
- Protect expensive operations with quotas, admission control, or asynchronous processing.

Do not optimize based on intuition while making code harder to maintain without evidence of a meaningful bottleneck.

---

# 12. Deployment and Runtime

## 12.1 Environment Separation

- Separate development, test, staging, and production configuration and credentials.
- Do not use production secrets in local or CI environments.
- Make environment-specific differences explicit.
- Ensure production configuration fails safely when required values are missing.

## 12.2 Containerization

When using containers:

- Prefer multi-stage builds and minimal runtime images.
- Run as a non-root user where feasible.
- Do not include build tools, test credentials, or unnecessary files in the runtime image.
- Do not bake secrets into image layers or build arguments.
- Pin base images according to the organization's update policy.
- Use a `.dockerignore` file.
- Handle signals and graceful shutdown correctly.
- Define resource requests/limits and health checks in the deployment platform where supported.
- Scan images and dependencies according to CI policy.

Do not optimize image size at the expense of maintainability or required runtime functionality.

## 12.3 Database Deployment Compatibility

Assume application instances may overlap during rolling deployments. Schema changes must remain compatible with the versions running during rollout and rollback unless the deployment process guarantees otherwise.

## 12.4 Release and Rollback

- Make deployments repeatable and automated where possible.
- Keep artifacts immutable between environments.
- Avoid manual production changes that are not recorded and reproducible.
- Define rollback or forward-fix procedures.
- Use feature flags for risky behavior changes when they provide a safe release path.
- Ensure background jobs and migrations are compatible with rollout order.

---

# 13. Documentation and Technical Decisions

Update documentation when changes affect:

- Architecture or module ownership.
- API contracts or message schemas.
- Database schema or migration procedures.
- Configuration and secrets.
- Authentication or authorization policy.
- Background jobs and event flows.
- Deployment, operations, or recovery.
- Significant dependencies or technical decisions.

Document why important design choices were made, their trade-offs, and any constraints. Use lightweight ADRs for decisions with meaningful long-term consequences.

Do not document obvious code line by line or create documentation that contradicts the implementation.

---

# 14. AI Agent Workflow

All AI coding agents MUST follow this workflow. Trivial changes may use a shorter path, but security-sensitive, data-sensitive, or architecture-affecting changes require the full process.

## Phase 1: Discover

1. Read this file and `ARCHITECTURE.md`.
2. Inspect the repository, dependency files, build scripts, test setup, and runtime configuration.
3. Trace relevant request, event, or job paths end to end.
4. Inspect database schema, migrations, API contracts, and existing tests.
5. Identify security boundaries, authorization checks, side effects, and operational risks.

Do not assume the codebase uses a conventional architecture. Verify its actual structure.

## Phase 2: Reason and Plan

For non-trivial work:

1. Restate the intended behavior and acceptance criteria.
2. Identify the smallest set of modules and data structures that need to change.
3. Consider at least one simpler alternative when architectural complexity is involved.
4. Evaluate security, data integrity, concurrency, failure behavior, and backward compatibility.
5. Identify tests that will prove the behavior.
6. Plan migrations and rollout compatibility when schemas or contracts change.

Do not start with a broad rewrite when a targeted change solves the problem.

## Phase 3: Implement Incrementally

- Make small, focused changes.
- Preserve existing conventions and compatibility.
- Keep business rules in the correct layer.
- Reuse stable code without coupling unrelated domains.
- Add validation and authorization at the correct boundaries.
- Make transactions, retries, timeouts, and side effects explicit.
- Avoid speculative abstractions and dependencies.

## Phase 4: Review and Verify

Before reporting completion:

1. Review the diff, not just the files you edited.
2. Look for accidental changes, secret leakage, unsafe logging, missing authorization, injection risks, and error paths.
3. Run formatting, linting, static analysis, tests, and build checks.
4. Test migration and contract compatibility when applicable.
5. Verify behavior for unauthorized, invalid, duplicate, and failure scenarios where relevant.
6. Confirm that resource limits and timeouts remain bounded.
7. Inspect generated artifacts and configuration for accidental secrets.

Do not claim security merely because a scanner reports no findings. Review the design and authorization model.

## Phase 5: Report

Summarize:

- What changed and why.
- Important modules, APIs, schemas, or migrations affected.
- Security and compatibility considerations.
- Commands and tests actually executed, including results.
- Known limitations, assumptions, and follow-up risks.

Never fabricate test output, deployment status, or verification results.

---

# 15. Definition of Done

A backend task is complete only when all applicable items are satisfied:

- [ ] Requirements and existing behavior are understood.
- [ ] Architecture and module boundaries are respected.
- [ ] SOLID, DRY, KISS, and YAGNI are applied pragmatically.
- [ ] Business invariants are enforced at appropriate boundaries.
- [ ] Input validation and error mapping are consistent.
- [ ] Authentication and object/action/property-level authorization are correct.
- [ ] SQL, file, URL, and process interactions are safe.
- [ ] Secrets and sensitive data are protected from source, responses, and logs.
- [ ] Transactions, concurrency, idempotency, and retries are handled where applicable.
- [ ] Resource consumption is bounded with appropriate limits and timeouts.
- [ ] Database migrations and API/message contracts are compatible.
- [ ] Relevant unit, integration, contract, and security tests pass.
- [ ] Formatting, linting, static analysis, and build checks pass.
- [ ] Logs, metrics, traces, and health behavior are adequate for the change.
- [ ] Documentation and ADRs are updated where necessary.
- [ ] No unrelated changes or known regressions are introduced.

If an applicable requirement cannot be met, explicitly document the reason and risk. Do not silently mark the task complete.

---

# 16. Non-Negotiable Rules

1. Understand the existing system before changing it.
2. Prefer a modular monolith until a real requirement justifies distributed services.
3. Keep business policy independent of delivery and infrastructure details where it provides meaningful value.
4. Apply SOLID, DRY, KISS, and YAGNI pragmatically, never mechanically.
5. Enforce authorization for every protected object, property, and action.
6. Treat all external data as untrusted.
7. Use parameterized queries and safe APIs for external interactions.
8. Make database invariants, transactions, and concurrency behavior explicit.
9. Bound all resource consumption and outbound operations.
10. Make retries safe, observable, and limited.
11. Test failure paths and security boundaries, not only successful requests.
12. Never expose secrets or sensitive data in source code, API responses, or logs.
13. Verify before claiming that a task is complete.

**The goal is not to produce the most abstract architecture or the most code. The goal is to build secure, correct, reliable backend systems that the entire team can understand, operate, and confidently extend.**

---

# 17. Reference Standards and Further Reading

These references inform this standard. Use the stable, official source when checking details. A reference is guidance, not a substitute for understanding the project's actual requirements.

## Secure Development and Application Security

- [OWASP Application Security Verification Standard (ASVS) 5.0](https://asvs.owasp.org/) — security requirements and verification guidance for web applications and services.
- [OWASP API Security Top 10](https://api-security.owasp.org/) — API-specific risks including object-level authorization, broken authentication, excessive data exposure/property-level authorization, and resource consumption.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — practical guidance for authentication, authorization, password storage, secrets management, SQL injection prevention, SSRF, logging, file uploads, and related controls.
- [NIST Secure Software Development Framework (SSDF), SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final) — integrating secure development practices into the software lifecycle.

## API and Protocol Semantics

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — language-agnostic HTTP API description. Select a specification version supported by the project's tooling.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) — HTTP method semantics, status codes, caching, and idempotency.
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) — a standard format for machine-readable HTTP API errors.

## Reliability, Operations, and Delivery

- [OpenTelemetry Documentation](https://opentelemetry.io/docs/) — vendor-neutral instrumentation for traces, metrics, and logs.
- [Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework) — operational excellence, security, reliability, performance, and cost considerations.
- [The Twelve-Factor App](https://12factor.net/) — configuration, backing services, process model, logs, and deployability principles.
- [Docker Build Best Practices](https://docs.docker.com/build/building/best-practices/) — maintainable and efficient container build practices, including multi-stage builds.

## AI-Assisted Engineering Workflow

- [Andrej Karpathy, coding workflow notes (April 2025)](https://x.com/karpathy/status/1915581925887834194) — gather relevant context, define one concrete incremental change, compare approaches, review and learn, test, and commit. The key lesson adopted here is to optimize for verification and understanding, not raw code generation speed.
- [Cursor: Best Practices for Coding with Agents](https://cursor.com/blog/agent-best-practices) — practical guidance for repository instructions, agent workflows, and review.

Teams SHOULD periodically review these sources and update this standard when important security, protocol, or ecosystem guidance changes.
