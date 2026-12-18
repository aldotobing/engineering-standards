# Engineering Standards

**Practical engineering standards and AI-agent instructions for frontend and backend development.**

This repository provides a shared baseline for building software that is maintainable, secure, consistent, accessible, testable, and reliable in production. It is intended for both human engineers and AI coding agents.

The documents are reusable starting points, not rigid technology mandates. Adopt the relevant standards, record project-specific decisions, and adapt them to the product and the existing codebase.

## Contents

| Area | File | Purpose |
|---|---|---|
| Frontend | [`frontend/AGENTS.md`](frontend/AGENTS.md) | Frontend engineering rules, technology defaults, architecture, code quality, accessibility, security, performance, testing, and AI-agent workflow. |
| Frontend | [`frontend/DESIGN.md`](frontend/DESIGN.md) | Starter design system covering visual principles, design tokens, typography, color, spacing, components, responsive behavior, and interaction states. |
| Backend | [`backend/AGENTS.md`](backend/AGENTS.md) | Backend engineering rules covering architecture, pragmatic SOLID/DRY/KISS/YAGNI, API design, data integrity, security, reliability, observability, testing, and delivery. |
| Backend | [`backend/ARCHITECTURE.md`](backend/ARCHITECTURE.md) | Project-specific architecture profile and decision record for the selected stack, modules, APIs, persistence, security boundaries, integrations, and deployment. |

## Guiding Principles

The standards share a few principles across the entire engineering lifecycle:

- **Understand before changing.** Inspect the codebase, requirements, dependencies, and existing conventions before implementing a solution.
- **Prefer simple, maintainable designs.** Apply SOLID, DRY, KISS, and YAGNI pragmatically. Avoid premature abstractions, speculative features, and unnecessary complexity.
- **Preserve consistency.** Follow established project patterns and avoid introducing competing approaches without a clear reason.
- **Build security and quality in.** Treat security, accessibility, data correctness, performance, testing, and operational reliability as engineering requirements, not afterthoughts.
- **Verify, do not assume.** Run the relevant checks and tests. Never report a build, test, or behavior as verified unless it was actually verified.
- **Make important decisions explicit.** Record project-specific choices and explain material trade-offs. Do not silently turn assumptions into requirements.

## Recommended Starting Defaults

These are starting points for new projects, not instructions to migrate an existing application. The project files contain the detailed selection guidance and alternatives.

### Frontend

| Concern | Starting point |
|---|---|
| Framework | React + TypeScript |
| Client-rendered SPA | Vite |
| Server rendering / full-stack React | Next.js App Router when its capabilities provide a concrete benefit |
| Styling | Tailwind CSS v4 with semantic design tokens |
| UI components | shadcn/ui with Base UI for new projects; retain an existing Radix-based setup when already established |
| Client state | React state and Context first; add Zustand when shared client state justifies it |
| Forms | Native controls for simple cases; React Hook Form + Zod for more complex forms |
| Unit and component tests | Vitest + Testing Library |
| End-to-end tests | Playwright |

### Backend

| Concern | Starting point |
|---|---|
| Architecture | Modular monolith with clear module boundaries |
| Java | Supported Java LTS + Spring Boot |
| Go | Supported Go release + standard library `net/http`; add a router when useful |
| Node.js | Supported Node.js LTS + TypeScript; NestJS for structured applications or Fastify for lean services |
| Python | Supported Python release; FastAPI for APIs or Django for broader applications |
| Relational database | PostgreSQL |
| HTTP API | REST/JSON with an OpenAPI contract |
| Persistence changes | Versioned, reviewed database migrations |
| Operations | Structured logs, health checks, metrics, and tracing where appropriate |

Choose technology based on actual product requirements, team capability, operational constraints, and the existing platform. Do not adopt a tool simply because it appears in this list.

## How to Adopt These Standards

Copy the relevant files into the target project and use the filenames expected by your coding-agent tooling.

### Frontend project

Copy:

- `frontend/AGENTS.md` to the frontend project root as `AGENTS.md`.
- `frontend/DESIGN.md` to the same project root as `DESIGN.md`.

The agent instructions require contributors and agents to consult `DESIGN.md` before creating or substantially changing user-facing interfaces.

### Backend project

Copy:

- `backend/AGENTS.md` to the backend project root as `AGENTS.md`.
- `backend/ARCHITECTURE.md` to the same project root as `ARCHITECTURE.md`.

Complete the architecture profile as the project decisions are established. Keep unresolved decisions visible in the Open Decisions register.

### Monorepo

For a monorepo, use a shared root instruction file if the team has cross-cutting rules, then place the relevant frontend and backend instructions in the directories they govern. For example:

```text
repository/
├── AGENTS.md                 # Shared repository-wide rules (optional)
├── apps/
│   └── web/
│       ├── AGENTS.md         # Adapted from frontend/AGENTS.md
│       └── DESIGN.md         # Adapted from frontend/DESIGN.md
├── services/
│   └── api/
│       ├── AGENTS.md         # Adapted from backend/AGENTS.md
│       └── ARCHITECTURE.md   # Adapted from backend/ARCHITECTURE.md
└── ...
```

Check the instruction-discovery behavior of the coding agent in use. Not every tool discovers nested instruction files in exactly the same way. Avoid duplicating contradictory rules across files.

## How Defaults and TODOs Work

An empty field or `TODO` is an unresolved project decision, not permission for an agent to invent a requirement.

The intended decision process is:

1. **Existing project:** inspect source code, manifests, lockfiles, configuration, migrations, CI/CD, and deployment definitions. Preserve verified existing choices.
2. **New project, low-impact choice:** use the documented default when it fits the requirements, and record the choice.
3. **High-impact choice:** explain the options and trade-offs, then obtain project-owner approval before committing to decisions that materially affect architecture, data ownership, authentication, authorization, tenant isolation, security boundaries, or production infrastructure.
4. **After a decision:** update the project-specific documentation so future contributors and agents follow the same decision.
5. **Before production readiness:** resolve all applicable TODOs, remove irrelevant alternatives, and document accepted exceptions. Clearly label provisional decisions.

Agents may continue with independent work while a decision is pending, but must not cross an unresolved high-impact boundary.

## Standards vs. Enforcement

Documentation establishes expectations; it does not enforce them automatically. Projects should translate applicable rules into automated checks wherever practical.

Examples include:

- Formatting and linting in local development and CI.
- Static type checking and compilation.
- Unit, integration, component, and end-to-end tests.
- Dependency and vulnerability scanning.
- Secret detection and configuration validation.
- Database migration checks.
- Accessibility checks and performance budgets where appropriate.
- Required code review and protected-branch policies.

Use automation for repeatable checks and the standards for decisions that require engineering judgment. A passing pipeline does not replace code review, threat analysis, or operational readiness.

## Keeping the Standards Useful

Treat these documents as living engineering guidance:

- Prefer specific, actionable rules over broad slogans.
- Change a standard when there is a clear engineering reason, not for individual preference alone.
- Keep project-specific configuration in the project, not in this reusable template.
- Document exceptions with their rationale and, when relevant, an owner and review date.
- Review the standards periodically as frameworks, security guidance, and team practices evolve.
- Do not impose a new tool or migration on existing projects solely to match a recommended default.

## Contributing

Improvements are welcome. When proposing a change:

1. Explain the engineering problem it addresses.
2. Keep the guidance technology-aware but avoid unnecessary vendor lock-in.
3. Include practical examples when they clarify the rule.
4. Consider the impact on both human contributors and AI coding agents.
5. Prefer changes that improve correctness, security, maintainability, or developer experience without adding needless process.

---

**The goal is not to maximize rules or constrain every implementation. It is to give teams a clear, consistent engineering baseline while preserving room for sound technical judgment.**
