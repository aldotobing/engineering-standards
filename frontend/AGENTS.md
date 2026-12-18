# AGENTS.md

# Frontend Engineering Standard

This document defines the shared engineering standards for frontend development in this repository. It applies to human contributors and AI coding agents.

The goal is to build frontend software that is consistent, accessible, secure, performant, testable, and maintainable over time. These standards prioritize clear engineering decisions over implementation speed or personal preference.

**Read `DESIGN.md` before creating or substantially changing user-facing interfaces.**

---

## 0. Project Configuration and Technology Defaults

### 0.1 Repository-Specific Configuration

The following values should be completed when this standard is adopted by a project. Until then, agents MUST inspect the repository and use its actual configuration instead of inventing values.

| Setting | Project value |
|---|---|
| Application type | `[SPA / SSR / SSG / hybrid / component library]` |
| Framework | `[React / Next.js / Vue / Angular / Svelte / other]` |
| Language | `[TypeScript / JavaScript]` |
| Package manager | `[pnpm / npm / yarn / bun]` |
| Styling | `[Tailwind CSS / CSS Modules / Sass / other]` |
| UI component foundation | `[shadcn/ui + Base UI / shadcn/ui + Radix / other]` |
| Routing | `[framework router / React Router / other]` |
| API strategy | `[native fetch / existing API client / generated client]` |
| State management | `[React state / Context / Zustand / Redux Toolkit / other]` |
| Unit/component tests | `[Vitest + Testing Library / Jest + Testing Library / other]` |
| End-to-end tests | `[Playwright / Cypress / other]` |
| Development command | `[inspect package.json]` |
| Type-check command | `[inspect package.json]` |
| Lint command | `[inspect package.json]` |
| Test command | `[inspect package.json]` |
| Production build command | `[inspect package.json]` |

Do not leave these values ambiguous once the project is adopted by a team. Update this section to reflect the actual project.

### 0.1.1 Handling Undefined Project Configuration

A blank value, placeholder, or missing project decision is not permission to invent a requirement. Follow this decision order:

1. **Inspect first.** Read the repository structure, `package.json`, lockfile, framework configuration, scripts, CI workflows, and existing implementation. The working codebase and its configuration are the source of truth for an established project.
2. **Preserve established choices.** Do not replace a working framework, router, styling system, UI foundation, state library, test framework, or package manager merely because this document recommends another option.
3. **For a genuinely new project, use Section 0.2.** Select the smallest recommended stack that satisfies the stated product requirements. Do not install every listed library by default; optional tools should be introduced only when their use case exists.
4. **Make low-impact decisions consistently.** The agent MAY choose a conventional default for implementation details that are easy to change and do not materially affect architecture. It MUST state the choice in its completion summary when the choice affects future development.
5. **Surface high-impact decisions.** If requirements do not establish the application rendering model (SPA versus SSR/SSG), framework, authentication/session approach, routing strategy, major data/state architecture, or a significant third-party dependency, explain the recommended option and its trade-offs before implementation. Obtain approval when the decision materially changes product behavior, hosting, security, cost, or long-term architecture.
6. **Do not silently migrate.** A new task is not authorization to migrate frameworks, rewrite styling, replace a component foundation, or introduce a new state-management solution.
7. **Record settled decisions.** Once a project decision is confirmed, update Section 0.1 and any relevant project documentation so later contributors and agents follow the same choice.
8. **Do not leave unresolved placeholders in an adopted project.** If a value cannot be established, mark it as undecided and explain what information is needed rather than filling it with a guess.

When no project configuration exists and the requirements are sufficient for a conventional frontend application, the default starting point is **React + TypeScript + Vite for an SPA**, or **Next.js App Router when server rendering, static generation, or its server capabilities provide a concrete benefit**. Apply the other defaults in Section 0.2 selectively.

### 0.2 Recommended Default Stack for New Projects

The following is a practical starting point for a modern React-based frontend. It is a default, not a mandatory migration target.

| Concern | Recommended default | Use another option when |
|---|---|---|
| Language | TypeScript with `strict: true` | The project is intentionally JavaScript-only or constrained by an existing platform. |
| UI framework | React | The team, product, or existing codebase is standardized on Vue, Angular, Svelte, or another framework. |
| SPA build tool | Vite | The application needs a framework with integrated server rendering, routing, and server features. |
| Full-stack React framework | Next.js App Router | The application is a client-side SPA and does not benefit from the additional framework features. |
| Package manager | pnpm | The repository already uses another package manager. Keep one package manager and one lockfile. |
| Styling | Tailwind CSS v4 with semantic CSS variables | The project has an established CSS Modules, Sass, or other styling convention. |
| UI components | shadcn/ui using Base UI for new projects | The project already uses Radix UI or another component foundation. Do not migrate an existing UI foundation just to follow this default. |
| Icons | Lucide | The product already has an established icon set. |
| Routing | Framework routing; React Router for a Vite SPA | The current framework already provides routing or the app has an established router. |
| Server state | TanStack Query when caching, synchronization, or mutations justify it | Framework-native data loading or a simple local request is sufficient. |
| Client/global state | React state and Context first; Zustand when shared client state becomes necessary | The project already standardizes on Redux Toolkit or another state solution. |
| Forms | Native form controls for simple forms; React Hook Form + Zod for complex forms | The project uses a different form or validation standard. |
| Unit/component tests | Vitest + React Testing Library | Existing test infrastructure is established and reliable. |
| Network mocking | MSW when realistic API mocking is useful | The tests do not need network-level mocking. |
| End-to-end tests | Playwright | The project already standardizes on Cypress or another E2E tool. |
| Linting | ESLint with the current flat configuration | The repository uses a maintained alternative such as Biome. |
| Formatting | Prettier | The repository uses a formatter integrated into its existing toolchain. |
| Component workbench | Storybook when the shared component surface warrants it | The app is small and isolated component development does not justify it. |

**Framework selection guidance:**

- Choose **Vite + React + TypeScript** for a conventional client-rendered SPA, internal dashboard, admin interface, or application whose backend is provided separately.
- Choose **Next.js App Router** when server rendering, static generation, server components, framework routing, or integrated server-side capabilities provide a real product benefit.
- Do not choose Next.js merely because it is popular. Do not choose Vite merely because it is simpler. Select the smallest toolchain that meets the actual product requirements.
- Vue, Angular, Svelte, and other frameworks remain valid. The architectural and quality principles in this document still apply; framework-specific conventions must be adapted rather than copied blindly.

**Important adoption rule:** Before changing or adding dependencies, inspect `package.json`, the lockfile, build configuration, and existing code. Do not migrate an established project to this recommended stack unless the task explicitly requires it.

### 0.3 Dependency and Version Policy

- Use currently supported stable releases that are compatible with the project runtime.
- Do not hardcode version numbers in this document. The repository lockfile is the source of truth for installed versions.
- Do not install a library solely because it appears in the recommended stack.
- Prefer fewer, well-maintained dependencies over overlapping libraries.
- Evaluate bundle impact, accessibility, maintenance activity, security posture, license, and compatibility before adding a dependency.
- Do not perform unrelated dependency upgrades during feature work.

---

## 1. Core Engineering Principles

### 1.1 Understand Before Implementing

Before modifying code:

1. Read this file and `DESIGN.md` when the task affects the UI.
2. Inspect the relevant project structure, package scripts, configuration, and existing implementation.
3. Trace the current behavior and identify the true source of data and state.
4. Find existing components, utilities, API clients, and patterns that can be reused.
5. Read official documentation for unfamiliar APIs or framework behavior.
6. Identify requirements, constraints, and acceptance criteria.

Do not infer architecture from filenames alone. Do not start by rewriting files before understanding their responsibilities.

### 1.2 Simplicity Over Complexity

- Prefer the simplest implementation that satisfies the requirements.
- Avoid premature abstractions, speculative features, and unnecessary design patterns.
- Do not build a framework inside an application without a demonstrated need.
- Prefer readable, explicit code over clever or compressed code.
- Every abstraction must have a clear responsibility and a real benefit.

### 1.3 Consistency Over Personal Preference

- Follow the repository's established conventions.
- Reuse existing patterns unless they create a concrete problem.
- Do not introduce multiple approaches for the same concern without justification.
- Do not redefine shared component APIs or design tokens independently within a feature.
- When a convention is missing, choose one simple approach, document it, and apply it consistently.

### 1.4 Minimize the Change Surface

- Keep changes focused on the requested task.
- Do not refactor unrelated files, rename unrelated symbols, or reformat entire modules unnecessarily.
- Do not silently change business behavior or public interfaces.
- Preserve backward compatibility unless the task explicitly calls for a breaking change.
- Review the final diff for unrelated or accidental changes.

### 1.5 Make Assumptions Visible

- Never invent API contracts, business rules, configuration values, or test results.
- Verify uncertain behavior from source code, schemas, tests, or authoritative documentation.
- Ask for clarification when an unresolved assumption materially changes the design or behavior.
- State material assumptions and limitations in the implementation summary.

---

## 2. Project Structure and Module Boundaries

### 2.1 Recommended Feature-Oriented Structure

For a new React SPA, use the following as a starting point. Adapt names to the framework and the product; do not force this structure into an existing codebase without a reason.

```text
project/
├── public/                      # Static files served without bundling
├── src/
│   ├── app/                     # Application bootstrap, providers, router, global setup
│   │   ├── providers/
│   │   ├── router/
│   │   └── styles/
│   ├── features/                # Business capabilities grouped by domain
│   │   ├── auth/
│   │   │   ├── api/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── schemas/
│   │   │   ├── types/
│   │   │   └── index.ts         # Intentional public feature API, if needed
│   │   └── [feature-name]/
│   ├── shared/                  # Cross-feature reusable building blocks
│   │   ├── api/
│   │   ├── components/
│   │   │   └── ui/              # Design-system primitives
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── types/
│   │   └── utils/
│   ├── assets/                  # Imported images, fonts, and other bundled assets
│   └── main.tsx
├── tests/                       # Cross-feature integration and E2E setup, if applicable
├── .env.example
├── package.json
└── AGENTS.md
```

For **Next.js App Router**, use `src/app/` for route segments, layouts, loading and error boundaries. Keep reusable business capabilities in `src/features/` and cross-feature building blocks in `src/shared/`. Do not create a second router under `src/app/`.

For a small application, fewer directories are better. Do not create empty folders or layers just to match this diagram.

### 2.2 Feature Module Structure

A feature owns its domain-specific UI, API operations, schemas, hooks, and types. A typical feature may look like this:

```text
features/orders/
├── api/
│   ├── orders.api.ts
│   └── orders.queries.ts
├── components/
│   ├── OrderForm.tsx
│   └── OrderTable.tsx
├── hooks/
├── schemas/
│   └── order.schema.ts
├── types/
│   └── order.types.ts
├── utils/
└── index.ts
```

Create only the directories that are actually needed. Co-locate small files rather than scattering a feature across many folders.

### 2.3 Dependency Direction

Use this dependency direction as the default:

```text
Application / Routes
        ↓
     Features
        ↓
      Shared
```

- `shared` MUST NOT import from `features`.
- A feature MUST NOT reach into another feature's private implementation files.
- Cross-feature communication SHOULD happen through explicit public exports or application-level composition.
- Avoid circular dependencies.
- Keep framework and infrastructure details at appropriate boundaries.
- Do not put feature-specific business rules in generic shared utilities.

### 2.4 What Belongs in Shared

A module belongs in `shared` when it is genuinely reused across multiple features or represents an application-wide primitive, such as a design-system button, API client, date utility, or authentication provider.

Do not move code to `shared` just because it might be reused someday. Start near the feature that owns it and extract it when a real reuse boundary appears.

Avoid turning `shared/types`, `shared/utils`, or `shared/hooks` into unstructured dumping grounds. Prefer domain-specific names and co-location.

---

## 3. Naming and File Conventions

Use the following conventions for new files unless the repository already has a consistent alternative.

| Item | Convention | Example |
|---|---|---|
| React component file | PascalCase | `OrderSummary.tsx` |
| React component | PascalCase | `OrderSummary` |
| Hook file and function | `use-` prefix; repository casing | `use-orders.ts`, `useOrders` |
| Utility file and function | camelCase or kebab-case file; camelCase function | `formatCurrency.ts`, `formatCurrency` |
| API module | Domain + `.api.ts` | `orders.api.ts` |
| Query definitions | Domain + `.queries.ts` | `orders.queries.ts` |
| Schema | Domain + `.schema.ts` | `order.schema.ts` |
| Type file | Domain + `.types.ts` | `order.types.ts` |
| Test | Same base name + `.test` | `OrderSummary.test.tsx` |
| Constant | Descriptive name; `UPPER_SNAKE_CASE` for true global constants | `DEFAULT_PAGE_SIZE` |
| Route path | lowercase kebab-case | `/order-history` |
| CSS custom property | lowercase kebab-case | `--surface-raised` |

Additional rules:

- Use descriptive names that communicate intent.
- Do not prefix TypeScript interfaces with `I` by default.
- Name boolean variables with readable predicates such as `isLoading`, `hasPermission`, or `canSubmit`.
- Use consistent export patterns within a module.
- Avoid broad barrel exports that hide dependency boundaries or create circular imports. A feature-level `index.ts` may expose an intentional public API.
- Keep file names, exported names, and responsibilities aligned.

---

## 4. Component Architecture

### 4.1 Component Responsibilities

A component should have a clear responsibility and a reasonably small public interface.

- Prefer focused, composable components.
- Keep presentation components primarily concerned with rendering and local interaction.
- Put domain rules and data orchestration in the owning feature layer or dedicated hooks/services.
- Keep route-level components responsible for page composition, route parameters, and page-level orchestration.
- Use composition and children before adding numerous boolean props or configuration flags.
- Define explicit prop types for non-trivial component APIs.

Do not split every JSX fragment into a separate component. Extract a component when doing so improves reuse, readability, independent testing, or ownership.

### 4.2 Shared Component Rules

- Shared UI primitives MUST follow `DESIGN.md`.
- Prefer semantic variants such as `primary`, `secondary`, `destructive`, and `ghost` over arbitrary styling props.
- Shared components MUST have sensible defaults and predictable behavior.
- Do not fork or duplicate a shared component inside a feature to make a small visual adjustment. Extend the component API only when the variation is genuinely reusable.
- Feature-specific composites should remain inside their feature until a real cross-feature use case exists.

### 4.3 React-Specific Rules

When using React:

- Prefer function components and explicit props.
- Follow the Rules of Hooks. Hooks MUST be called unconditionally at the top level of components or other hooks.
- Keep render logic pure. Do not mutate props, state, or external objects during render.
- Use effects to synchronize with external systems, not as a default tool for deriving state or orchestrating ordinary event logic.
- Derive values during render when they can be calculated from existing props or state.
- Clean up subscriptions, timers, and external resources created by effects.
- Use stable keys for rendered collections. Do not use array indexes as keys when items can be inserted, removed, or reordered.
- Avoid defining complex components inside other components when it causes remounting or obscures ownership.
- Use `React.memo`, `useMemo`, and `useCallback` only when there is a demonstrated or measured reason. Do not add memoization mechanically.

For Next.js, respect Server Component and Client Component boundaries. Keep components server-rendered by default where appropriate, and introduce `'use client'` only for required browser interaction, client hooks, or client-only dependencies. Do not move an entire route to the client merely to support one interactive component.

---

## 5. State Management

Choose state based on ownership and lifecycle. Do not place all state in one global store.

| State type | Preferred location |
|---|---|
| Ephemeral component state | Component state (`useState`, `useReducer`) |
| State shared by a small subtree | Lifted state or Context when appropriate |
| Remote/server state | Framework data APIs or TanStack Query when caching and synchronization are needed |
| Shareable navigation state | URL search parameters or route parameters |
| Cross-feature client state | Zustand or the repository's established global store, only when necessary |
| Form state | Native form state or the project's form library |

Rules:

- Keep state as close as practical to the components that own it.
- Store the minimum necessary state; derive computed values.
- Avoid duplicate sources of truth.
- Do not copy server responses into a global client store without a clear reason.
- Filters, sorting, pagination, and shareable search state SHOULD be reflected in the URL when users benefit from deep links or browser history.
- Avoid global state for a value used by only one component or one small subtree.
- Do not introduce a state-management library before demonstrating that local state and composition are insufficient.

---

## 6. API and Data Integration

### 6.1 API Boundaries

Keep network communication out of low-level presentation components.

For a new React application, use this default organization:

```text
shared/api/
├── http-client.ts       # Shared fetch wrapper, headers, credentials, error normalization
└── api-error.ts         # Normalized API error type

features/orders/api/
├── orders.api.ts        # Endpoint functions and transport-level types
└── orders.queries.ts    # Query keys, query options, and mutations when using TanStack Query
```

Adapt this structure when using generated clients, GraphQL, tRPC, framework loaders, or an existing API layer.

### 6.2 Request Rules

- Reuse the existing API client and authentication strategy.
- Do not create a second HTTP client without a concrete reason.
- Prefer the platform `fetch` API for straightforward REST requests; introduce Axios or another client only when its features provide a material benefit or the project already uses it.
- Centralize shared concerns such as base URL handling, credentials, common headers, timeouts where supported, and normalized error handling.
- Keep endpoint functions domain-specific and typed.
- Do not call APIs directly from deeply nested presentational components.
- Do not fabricate endpoints, request payloads, response shapes, or status semantics. Verify the backend contract or ask for it.

### 6.3 Server State

When TanStack Query is used:

- Define stable, descriptive query keys near the feature API/query definitions.
- Keep query and mutation functions separate from UI rendering.
- Invalidate or update the relevant cache after mutations.
- Configure retries intentionally. Do not blindly retry non-idempotent operations.
- Handle loading, empty, stale, and error states explicitly.
- Avoid duplicating the same server data in Zustand, Context, or component state.

If framework-native loaders or server data functions are already the standard, use those instead of adding a competing cache layer.

### 6.4 Runtime Validation and Types

- Treat API responses, URL parameters, browser storage, and user input as untrusted runtime data.
- Use generated types from a reliable API schema when available.
- Use runtime schemas such as Zod at important trust boundaries when type information alone is insufficient.
- Do not assume TypeScript types validate JSON at runtime.
- Keep transport types distinct from view models when their semantics differ.
- Do not silently coerce values in ways that alter business meaning.

### 6.5 Authentication and Authorization

- Follow the backend's established authentication and session model.
- Handle expired sessions and unauthorized responses consistently.
- Never embed private API keys, service credentials, or secrets in browser-delivered code.
- Client-side route guards and hidden controls are user-experience features, not security boundaries.
- All authorization and resource access MUST be enforced by the backend.
- Do not put sensitive credentials in `localStorage` or `sessionStorage` by default. Follow the security architecture selected for the product.

### 6.6 Environment Variables

- Maintain an `.env.example` containing variable names and safe placeholder values, never real credentials.
- Validate required environment variables at startup where practical.
- Assume variables exposed through frontend prefixes such as `VITE_` or `NEXT_PUBLIC_` are public and will be included in client-visible output.
- Never expose private secrets through a frontend environment variable.

---

## 7. TypeScript and Code Quality

### 7.1 Type Safety

- Enable TypeScript strict mode for new TypeScript projects.
- Avoid `any`. Prefer `unknown` for values whose type is not yet established.
- Avoid unnecessary type assertions and non-null assertions.
- Model nullable and optional values explicitly.
- Define clear types for public component props, API contracts, and domain data.
- Prefer discriminated unions for finite state models.
- Do not weaken compiler settings simply to silence errors.
- Keep type definitions close to the domain that owns them.

### 7.2 Readability

- Use descriptive names and small, focused functions.
- Prefer explicit control flow over deeply nested ternaries or clever expressions.
- Keep functions focused on one responsibility.
- Avoid excessive nesting and long parameter lists.
- Use early returns when they make control flow clearer.
- Remove dead code, unused imports, and obsolete comments.
- Comments should explain intent, constraints, or non-obvious decisions, not restate the code.

### 7.3 DRY and SOLID

Apply DRY and SOLID pragmatically:

- Extract genuinely repeated logic.
- Do not force unrelated code into one abstraction merely because it looks similar.
- Keep interfaces small and specific.
- Depend on stable contracts rather than concrete details when it improves testability or change isolation.
- Prefer composition over inheritance for UI behavior.
- Avoid abstractions that make a simple operation harder to understand.

### 7.4 Error Handling

- Handle expected failures explicitly.
- Do not silently swallow exceptions.
- Normalize errors at the API boundary and present actionable messages at the UI boundary.
- Distinguish validation, authorization, network, and unexpected server failures where the product behavior differs.
- Log useful diagnostics without exposing credentials, tokens, or unnecessary personal data.
- Avoid showing stack traces or internal server details to end users.

---

## 8. Styling and Design-System Usage

### 8.1 Single Source of Truth

`DESIGN.md` defines the baseline visual language. Implement its decisions through shared design tokens and shared UI components.

- Use semantic tokens for color, typography, spacing, radius, shadow, and motion.
- Do not scatter arbitrary hex colors or one-off spacing values across components.
- Do not introduce a second visual system within a feature.
- Keep light and dark theme values aligned through the same semantic token names.
- Prefer the design system's component variants over ad hoc overrides.

### 8.2 Styling Rules

- Follow the styling system already used by the project.
- For a new project using Tailwind CSS, use the current CSS-first configuration and semantic theme variables.
- For CSS Modules or Sass projects, expose the same semantic token vocabulary through CSS custom properties.
- Avoid mixing Tailwind, CSS-in-JS, global CSS, and component styles without a deliberate boundary.
- Avoid excessive selector specificity, deep nesting, global overrides, and `!important`.
- Prefer Flexbox and Grid over fragile positioning hacks.
- Avoid unexplained `z-index` values and fixed dimensions that break at other viewport sizes.
- Do not use inline styles for static presentation when the existing styling system can express the same rule.

### 8.3 Visual Quality

- Prioritize hierarchy, legibility, alignment, and predictable interaction over decoration.
- Avoid unnecessary gradients, excessive shadows, excessive borders, and competing accent colors.
- Use whitespace intentionally; do not compress unrelated content into dense layouts.
- Do not make every card or section look like a separate floating container.
- Do not add animation unless it communicates state or improves feedback.
- Any visible interactive affordance MUST have a working interaction.

---

## 9. Responsive Design and Accessibility

### 9.1 Responsive Behavior

Every user-facing page MUST support the viewports relevant to the product.

- Design mobile layouts intentionally rather than shrinking desktop layouts.
- Test narrow screens, tablet widths, and desktop layouts.
- Prevent horizontal overflow except where a horizontally scrollable region is intentional, such as a wide data table.
- Use flexible sizing, responsive grids, and content-driven layout constraints.
- Check long text, translated labels, dynamic data, and validation messages.
- Keep touch interactions usable without relying on hover.

### 9.2 Semantic HTML and Keyboard Support

- Use native semantic elements before adding ARIA roles.
- Use buttons for actions and links for navigation.
- Associate labels and descriptions with form controls.
- Maintain a logical heading hierarchy.
- Ensure all interactive flows work with a keyboard.
- Provide visible, unobscured focus indicators.
- Manage focus correctly in dialogs, popovers, menus, and route transitions where appropriate.
- Do not create keyboard traps.
- Provide meaningful alternative text for informative images; use empty alt text for decorative images.

### 9.3 Accessibility Target

Target **WCAG 2.2 Level AA** for user-facing interfaces where applicable.

- Maintain adequate text and non-text contrast.
- Do not communicate status using color alone.
- Respect browser zoom and text resizing.
- Respect `prefers-reduced-motion`.
- Give icon-only controls accessible names.
- Ensure touch targets are appropriately sized; use approximately 44 CSS pixels for primary mobile touch targets where layout permits.
- Announce important asynchronous changes to assistive technology when appropriate.

Accessibility MUST be considered during implementation, not added as a final cosmetic step.

---

## 10. UI Behavior and Interaction States

Every interactive page or component MUST implement the states relevant to its function.

Consider:

- Initial state.
- Loading and refreshing state.
- Success or completion state.
- Empty state.
- Validation state.
- Error and retry state.
- Disabled or unavailable state.
- Permission-denied state.
- Partial-data state.
- Offline or reconnecting state when relevant.

Additional rules:

- Buttons must perform the action their labels advertise.
- Links must navigate to valid destinations.
- Forms must validate, submit, and report errors correctly.
- Destructive actions should communicate their consequences and request confirmation when appropriate.
- Prevent duplicate submissions when an operation is in progress.
- Keep feedback close to the action that caused it.
- Do not leave users with indefinite spinners or silent failures.
- Avoid placeholder content and inert controls in production UI.

---

## 11. Performance

Performance is part of product quality. Optimize based on evidence, not habit.

- Avoid unnecessary dependencies and client-side JavaScript.
- Split code at meaningful route or feature boundaries when useful.
- Lazy-load non-critical heavy components and assets where appropriate.
- Optimize images and serve appropriate dimensions and formats.
- Reserve image and media dimensions to reduce layout shift.
- Avoid expensive work on the main thread.
- Avoid unnecessary network requests and duplicate fetches.
- Use memoization only when it measurably or meaningfully reduces work.
- Consider LCP, INP, and CLS when evaluating real-world experience.
- Measure before introducing performance complexity.

---

## 12. Frontend Security

Treat user-controlled and external data as untrusted.

- Never expose secrets, service credentials, or private API keys in client code.
- Avoid unsafe HTML injection. In React, do not use `dangerouslySetInnerHTML` unless there is a documented, reviewed requirement and the content is sanitized appropriately.
- Avoid `eval()` and equivalent dynamic code execution.
- Validate URLs before using them for navigation, redirects, or resource loading.
- Use framework-provided escaping and safe rendering mechanisms.
- Validate data at runtime when it crosses a trust boundary.
- Do not rely on client-side validation or authorization as the only enforcement layer.
- Keep dependencies maintained and investigate known vulnerabilities.
- Do not weaken Content Security Policy or browser security controls to work around an implementation problem without security review.

---

## 13. Testing and Quality Gates

### 13.1 Testing Philosophy

Tests should verify behavior that matters to users and avoid coupling unnecessarily to implementation details.

Use the lightest testing level that provides confidence:

- Unit tests for isolated utilities and domain logic.
- Component tests for rendering, accessibility semantics, and user interaction.
- Integration tests for feature workflows and API boundaries.
- End-to-end tests for critical user journeys.

### 13.2 Testing Rules

- Prefer queries by accessible role and name, label, or visible text.
- Prefer user-level interactions over directly invoking internal handlers.
- Keep tests isolated and deterministic.
- Avoid arbitrary sleeps and timing assumptions.
- Mock external boundaries, not every internal function.
- Cover important success, validation, empty, permission, and failure scenarios.
- Add regression tests for fixed bugs where practical.
- Do not update snapshots blindly to make failing tests pass.

### 13.3 Required Checks

Before declaring a task complete, run the relevant commands defined by the repository:

1. Formatting check, if configured.
2. Linting.
3. Type checking.
4. Relevant unit and component tests.
5. Relevant integration or end-to-end tests.
6. Production build.

A command is considered passed only if it was actually executed and exited successfully. Do not claim checks passed based on inspection or expectation.

Do not bypass failing checks, weaken rules, or delete tests merely to complete a task. If a check cannot run, state the exact reason and remaining uncertainty.

---

## 14. Documentation and Dependency Maintenance

Update documentation when changes affect architecture, shared components, API contracts, environment variables, build procedures, or important developer workflows.

- Keep setup instructions accurate.
- Update `.env.example` when configuration changes.
- Document non-obvious decisions and constraints.
- Do not write documentation that merely repeats obvious code.
- Keep the lockfile consistent with the selected package manager.
- Review new dependencies for maintenance, security, size, compatibility, and license.

---

## 15. AI Agent Workflow

AI coding agents MUST use the following workflow. Trivial changes may use a shorter process, but must still be understood and verified.

### Phase 1: Understand

1. Read this file and relevant local instruction files.
2. Read `DESIGN.md` for UI work.
3. Inspect the relevant implementation, package scripts, types, and tests.
4. Trace existing behavior and data flow.
5. Identify constraints and acceptance criteria.

### Phase 2: Plan

For non-trivial changes:

1. Describe the intended outcome.
2. Identify the files and boundaries likely to change.
3. Consider viable approaches and their trade-offs.
4. Prefer the least complex approach that meets the requirements.
5. Identify risks and how the result will be verified.

Do not produce a large implementation plan for a one-line change. Do not begin broad implementation while important product or architectural decisions remain unresolved.

### Phase 3: Implement Incrementally

- Make one coherent change at a time.
- Reuse existing project conventions and components.
- Keep the diff focused.
- Avoid speculative features and unrelated refactoring.
- Read documentation when using unfamiliar APIs or behavior.
- Do not blindly accept generated code or generated assumptions.

### Phase 4: Review and Verify

- Read the final diff, not just the files you intended to edit.
- Check for accidental changes, broken contracts, accessibility regressions, and inconsistent styling.
- Run relevant checks and tests.
- Verify important user flows and UI states when possible.
- Fix issues introduced by the change.

### Phase 5: Report

Provide a concise summary containing:

- What changed and why.
- Important files or modules affected.
- Commands and tests actually executed, including their outcomes.
- Known limitations, assumptions, or follow-up work.

Clearly distinguish verified results from unverified assumptions. Never claim that an implementation or test succeeded without evidence.

---

## 16. Definition of Done

A task is complete when all applicable items are satisfied:

- [ ] Requirements and acceptance criteria are understood.
- [ ] Existing architecture and conventions are respected.
- [ ] Changes are focused and maintainable.
- [ ] Shared components and design tokens are reused.
- [ ] Responsive behavior is addressed.
- [ ] Relevant loading, empty, success, validation, and error states are handled.
- [ ] Accessibility requirements are considered.
- [ ] Security implications are addressed.
- [ ] No unnecessary abstraction or dependency was introduced.
- [ ] Formatting and lint checks pass, when configured.
- [ ] Type checking passes, when configured.
- [ ] Relevant tests pass.
- [ ] Production build succeeds, when applicable.
- [ ] Documentation and environment examples are updated when needed.
- [ ] No unrelated changes or accidental regressions remain.

If an applicable item cannot be completed, report why. Do not silently mark it as done.

---

## 17. Final Principles

1. Understand the codebase before changing it.
2. Prefer simple, explicit, maintainable solutions.
3. Follow shared architecture and design decisions.
4. Keep dependencies and abstractions intentional.
5. Treat accessibility, security, and performance as engineering concerns.
6. Test user-visible behavior, not just successful compilation.
7. Keep changes focused and reviewable.
8. Verify before declaring work complete.

**The objective is not to maximize code output or implementation speed. It is to build reliable frontend software that the whole team can understand, review, operate, and extend confidently.**

---

## References

These references inform the standards above. Prefer official documentation and revisit links when the ecosystem changes.

- Andrej Karpathy, AI-assisted coding workflow: https://x.com/karpathy/status/1915581920022585597
- Stack Overflow Developer Survey 2026, technology data: https://survey.stackoverflow.co/2026/technology/data
- React documentation: https://react.dev/learn
- Next.js App Router documentation: https://nextjs.org/docs/app
- Vite documentation: https://vite.dev/guide/
- TypeScript strict mode: https://www.typescriptlang.org/tsconfig/strict.html
- Tailwind CSS theme variables: https://tailwindcss.com/docs/theme
- shadcn/ui documentation: https://ui.shadcn.com/docs
- shadcn/ui Base UI default announcement: https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default
- TanStack Query: https://tanstack.com/query/latest/docs/framework/react/overview
- Zustand documentation: https://zustand.docs.pmnd.rs/
- React Hook Form: https://react-hook-form.com/get-started
- Zod: https://zod.dev/
- Vitest: https://vitest.dev/guide/
- Testing Library: https://testing-library.com/docs/react-testing-library/intro/
- Playwright best practices: https://playwright.dev/docs/best-practices
- Vercel Web Interface Guidelines: https://vercel.com/design/guidelines
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
