# DESIGN.md

# Frontend Design System

This document defines the default visual language and interaction standards for products built with this repository. It is the design reference for developers, designers, and AI coding agents.

The intended direction is **clear, calm, modern, restrained, and product-focused**. The interface should feel polished without relying on decoration. Usability, hierarchy, accessibility, and consistency take priority over visual novelty.

This is a starter system, not a brand identity. Replace the brand accent, typography, and product-specific patterns when a project has an approved design direction. Preserve the semantic token model so the application remains consistent.

---

## 1. Design Principles

### 1.1 Clarity Before Decoration

- Make the purpose of each screen obvious.
- Establish a clear hierarchy between page title, section title, content, metadata, and actions.
- Prefer whitespace, alignment, and typography over decorative containers.
- Use borders and shadows only when they clarify grouping or elevation.
- Avoid unnecessary gradients, glass effects, excessive blur, ornamental shapes, and visual noise.

### 1.2 Consistency

- Reuse shared components and design tokens.
- Use the same interaction pattern for the same type of task throughout the product.
- Keep spacing, typography, radii, control heights, and icon sizing consistent.
- Do not introduce a new color, font, spacing value, or component style for an isolated screen without a clear reason.

### 1.3 Functional Density

- Show the information users need to complete the task.
- Do not compress content until it becomes difficult to scan.
- Avoid wrapping every piece of content in a card.
- Use denser layouts for data-heavy workspaces only when alignment and readability remain strong.
- Keep primary actions easy to discover and secondary actions visually quieter.

### 1.4 Honest Interaction

- Every interactive-looking element must work.
- Show loading, success, empty, disabled, and error states when relevant.
- Give feedback close to the action that caused it.
- Do not use animation or color to imply a state that is not real.

### 1.5 Accessible by Default

- Target WCAG 2.2 AA where applicable.
- Preserve visible keyboard focus.
- Use semantic HTML and accessible names.
- Do not communicate meaning through color alone.
- Support reduced motion, zoom, and responsive text.

---

## 2. Color System

### 2.1 Color Strategy

Use a neutral foundation with one restrained primary accent. Semantic tokens are the source of truth. Components MUST use semantic tokens rather than hardcoded color values.

The default palette below is intentionally conservative:

- Backgrounds: cool, near-white neutrals.
- Text: deep slate rather than pure black.
- Primary action: clear blue.
- Borders: low-contrast neutral separators.
- Status colors: reserved for success, warning, error, and informational states.

Do not use the primary color for every icon, border, heading, and decorative element. Accent color should indicate emphasis and interaction.

### 2.2 Light Theme Tokens

| Token | Default | Intended use |
|---|---|---|
| `--background` | `#F8FAFC` | Application canvas |
| `--foreground` | `#0F172A` | Primary text |
| `--card` | `#FFFFFF` | Cards and contained surfaces |
| `--card-foreground` | `#0F172A` | Text on cards |
| `--popover` | `#FFFFFF` | Menus, popovers, and floating surfaces |
| `--popover-foreground` | `#0F172A` | Text on floating surfaces |
| `--primary` | `#2563EB` | Primary actions and selected emphasis |
| `--primary-foreground` | `#FFFFFF` | Text and icons on primary surfaces |
| `--secondary` | `#F1F5F9` | Secondary controls and subtle surfaces |
| `--secondary-foreground` | `#1E293B` | Text on secondary surfaces |
| `--muted` | `#F1F5F9` | Muted surfaces and low-emphasis fills |
| `--muted-foreground` | `#64748B` | Secondary text and metadata |
| `--accent` | `#EFF6FF` | Soft selected or highlighted surface |
| `--accent-foreground` | `#1D4ED8` | Text on accent surfaces |
| `--destructive` | `#B91C1C` | Destructive actions and errors |
| `--destructive-foreground` | `#FFFFFF` | Text on destructive surfaces |
| `--border` | `#E2E8F0` | Default separators and outlines |
| `--input` | `#CBD5E1` | Input borders |
| `--ring` | `#2563EB` | Focus ring |
| `--success` | `#166534` | Success text and icons |
| `--success-soft` | `#F0FDF4` | Success surface |
| `--warning` | `#92400E` | Warning text and icons |
| `--warning-soft` | `#FFFBEB` | Warning surface |
| `--info` | `#075985` | Informational text and icons |
| `--info-soft` | `#F0F9FF` | Informational surface |

### 2.3 Dark Theme Tokens

Dark mode MUST use the same semantic token names. Do not create separate dark-mode component styles when a token remapping is sufficient.

| Token | Default | Intended use |
|---|---|---|
| `--background` | `#0B1220` | Application canvas |
| `--foreground` | `#F8FAFC` | Primary text |
| `--card` | `#111827` | Cards and contained surfaces |
| `--card-foreground` | `#F8FAFC` | Text on cards |
| `--popover` | `#172033` | Menus, popovers, and floating surfaces |
| `--popover-foreground` | `#F8FAFC` | Text on floating surfaces |
| `--primary` | `#60A5FA` | Primary actions and selected emphasis |
| `--primary-foreground` | `#0B1220` | Text and icons on primary surfaces |
| `--secondary` | `#1E293B` | Secondary controls and subtle surfaces |
| `--secondary-foreground` | `#E2E8F0` | Text on secondary surfaces |
| `--muted` | `#1E293B` | Muted surfaces and low-emphasis fills |
| `--muted-foreground` | `#94A3B8` | Secondary text and metadata |
| `--accent` | `#172554` | Soft selected or highlighted surface |
| `--accent-foreground` | `#BFDBFE` | Text on accent surfaces |
| `--destructive` | `#F87171` | Destructive actions and errors |
| `--destructive-foreground` | `#1F0A0A` | Text on destructive surfaces |
| `--border` | `#263244` | Default separators and outlines |
| `--input` | `#334155` | Input borders |
| `--ring` | `#93C5FD` | Focus ring |
| `--success` | `#86EFAC` | Success text and icons |
| `--success-soft` | `#12301F` | Success surface |
| `--warning` | `#FCD34D` | Warning text and icons |
| `--warning-soft` | `#35280F` | Warning surface |
| `--info` | `#7DD3FC` | Informational text and icons |
| `--info-soft` | `#102D40` | Informational surface |

### 2.4 Color Rules

- Do not hardcode palette values inside components. Use semantic tokens.
- Keep body text and secondary text readable against their actual surfaces.
- Verify contrast for text, controls, focus indicators, and chart elements. Do not assume a palette is accessible merely because it looks balanced.
- Use status colors semantically and consistently. Red is not a generic accent color.
- Pair status color with text, iconography, or another non-color indicator.
- Avoid large saturated color areas unless the product brand explicitly calls for them.
- Charts MUST use distinguishable series colors and must not rely on color alone to convey values.

---

## 3. Typography

### 3.1 Font Families

Use the following stack unless the product has an approved brand typeface:

```css
font-family:
  Inter,
  ui-sans-serif,
  system-ui,
  -apple-system,
  BlinkMacSystemFont,
  "Segoe UI",
  sans-serif;
```

- Prefer a single primary typeface for application UI.
- Do not load multiple font families without a clear design reason.
- Use local or optimized font delivery when a custom font is required.
- Avoid relying on a remote font request for essential rendering when a suitable system fallback exists.
- Use tabular numerals for financial values, metrics, and aligned data where supported.

### 3.2 Type Scale

| Role | Size | Line height | Weight |
|---|---:|---:|---:|
| Caption / microcopy | 12px | 16px | 400–500 |
| Small | 14px | 20px | 400–500 |
| Body | 16px | 24px | 400 |
| Body emphasis | 16px | 24px | 500–600 |
| Large body | 18px | 28px | 400–500 |
| H4 | 20px | 28px | 600 |
| H3 | 24px | 32px | 600 |
| H2 | 30px | 36px | 600–700 |
| H1 | 36px | 44px | 600–700 |
| Display | 48px | 56px | 600–700 |

Use the smallest size that remains comfortably readable. Avoid using large headings simply to create visual impact.

### 3.3 Typography Rules

- Body text should normally use 16px on desktop and mobile.
- Avoid long line lengths. Use approximately 60–75 characters per line for reading-heavy content.
- Use consistent heading levels and do not skip levels for visual styling.
- Use weight and spacing to establish hierarchy before introducing more colors.
- Do not use all caps for long labels or paragraphs.
- Use sentence case for buttons, navigation, labels, and headings unless the product brand requires otherwise.
- Use tabular numerals for tables and dashboards where numeric alignment matters.

---

## 4. Spacing and Layout

### 4.1 Spacing Scale

Use a 4px base spacing scale. Prefer these values for layout and component spacing:

| Token | Value |
|---|---:|
| `space-1` | 4px |
| `space-2` | 8px |
| `space-3` | 12px |
| `space-4` | 16px |
| `space-5` | 20px |
| `space-6` | 24px |
| `space-8` | 32px |
| `space-10` | 40px |
| `space-12` | 48px |
| `space-16` | 64px |
| `space-20` | 80px |

Use smaller values only for optical adjustments or compact controls. Avoid arbitrary values that create near-duplicates of the existing scale.

### 4.2 Page Layout

- Use a consistent page container and alignment system.
- A typical maximum content width is 1200–1280px for application pages.
- Reading-heavy content SHOULD use a narrower measure, approximately 65ch.
- Use a consistent page gutter, with responsive reduction on narrow screens.
- Separate major page sections with 24–40px where space permits.
- Group related controls and content more tightly than unrelated sections.
- Do not use fixed widths for primary content when a flexible constraint works.

### 4.3 Responsive Breakpoints

Use these default breakpoints unless the application requires different content-driven breakpoints:

| Name | Width | Typical use |
|---|---:|---|
| `sm` | 640px | Large phones / compact layout changes |
| `md` | 768px | Tablet layout |
| `lg` | 1024px | Desktop navigation and multi-column layouts |
| `xl` | 1280px | Wide desktop content |
| `2xl` | 1536px | Very wide screens |

Breakpoints are starting points, not device definitions. Choose breakpoints based on where the content stops fitting.

### 4.4 Layout Rules

- Prefer CSS Grid and Flexbox for layout.
- Avoid absolute positioning for primary page structure.
- Prevent accidental horizontal scrolling.
- Use `min-width: 0` where flex/grid children must be allowed to shrink.
- Make wide data tables intentionally scrollable or provide an appropriate narrow-screen presentation.
- Do not hide essential actions on mobile without providing an accessible alternative.
- Keep sticky headers and fixed elements from obscuring focused controls or important content.

---

## 5. Shape, Borders, and Elevation

### 5.1 Border Radius

Use a restrained radius scale:

| Token | Value | Typical use |
|---|---:|---|
| `radius-sm` | 6px | Small badges and compact controls |
| `radius-md` | 8px | Inputs and buttons |
| `radius-lg` | 12px | Cards and standard panels |
| `radius-xl` | 16px | Dialogs and larger surfaces |
| `radius-2xl` | 20px | Large feature surfaces, used sparingly |
| `radius-full` | 9999px | Pills and circular controls |

Avoid mixing many unrelated radii on the same screen. Nested surfaces should use compatible, visually aligned radii.

### 5.2 Borders

- Use a subtle 1px border for separation when needed.
- Prefer clear hierarchy and spacing over enclosing every section in a box.
- Use stronger border contrast for inputs and interactive boundaries than for decorative dividers.
- Avoid using borders and heavy shadows together unless the surface requires clear elevation.

### 5.3 Shadows

Use shadows sparingly to communicate elevation, not to decorate every component.

Suggested levels:

```css
--shadow-sm: 0 1px 2px rgb(15 23 42 / 0.06);
--shadow-md: 0 4px 12px rgb(15 23 42 / 0.08);
--shadow-lg: 0 12px 32px rgb(15 23 42 / 0.12);
```

- Most cards should rely on surface color and border rather than a visible shadow.
- Use stronger elevation for menus, popovers, and dialogs.
- Review shadow appearance in both light and dark themes.

---

## 6. Component Standards

### 6.1 Buttons

Use semantic variants:

- **Primary:** the main action on a page or within a focused workflow.
- **Secondary:** an important alternative action.
- **Outline:** a lower-emphasis bordered action.
- **Ghost:** a low-emphasis action, commonly used in toolbars or navigation.
- **Destructive:** an action that removes data or causes an irreversible change.
- **Link:** navigation or a text-like action when appropriate.

Default sizing:

| Size | Height | Typical use |
|---|---:|---|
| Small | 32px | Dense toolbars and compact contexts |
| Default | 40px | Standard desktop controls |
| Large | 44px | Prominent actions and touch-oriented interfaces |

Rules:

- Use sentence case labels that describe the action.
- Keep one visually dominant primary action per focused area when practical.
- Do not use icon-only buttons without an accessible name and tooltip or equivalent context where needed.
- Show hover, focus, active, disabled, and loading states.
- Prevent repeated submission while an operation is pending.
- Do not use a button for navigation; use a link.

### 6.2 Form Controls

- Use consistent control heights, normally 40px on desktop and at least 44px for touch-oriented layouts where practical.
- Ensure labels remain visible; do not rely on placeholder text as the only label.
- Show validation messages near the relevant field.
- Explain required fields and format expectations clearly.
- Preserve entered values when validation fails.
- Use appropriate input types, autocomplete attributes, and input modes.
- On mobile, use at least 16px input text to avoid unwanted browser zoom behavior.
- Distinguish focus, invalid, disabled, and read-only states.

### 6.3 Cards and Panels

- Use cards to group content that has a meaningful relationship or distinct action.
- Avoid wrapping every section in a card.
- Keep internal padding consistent, commonly 16–24px depending on density.
- Use clear titles and concise supporting descriptions.
- Do not use card shadows as the primary means of separating every section.

### 6.4 Dialogs, Drawers, and Popovers

- Use dialogs for focused tasks that require user attention.
- Use drawers for contextual or supplementary workflows when appropriate.
- Use popovers for compact, temporary content.
- Manage focus on open and close.
- Support Escape to close when appropriate.
- Return focus to the triggering element when the overlay closes.
- Prevent background interaction when a modal dialog is open.
- Ensure overlays fit narrow screens and do not cover essential controls.

### 6.5 Tables and Data-Dense Interfaces

- Align numeric values consistently, usually to the right.
- Use tabular numerals for quantities and financial values.
- Keep column headings concise and descriptive.
- Provide sorting and filtering affordances only when they work.
- Preserve clear row separation without excessive grid lines.
- Use pagination or virtualization when data volume requires it.
- Provide loading, empty, error, and no-results states.
- On small screens, use a responsive alternative or intentional horizontal scrolling with clear affordance.

### 6.6 Icons

- Use one consistent icon family. Lucide is the default for new React projects.
- Use icons to clarify meaning, not as decoration.
- Use consistent size and stroke weight.
- Common sizes: 16px for compact controls, 20px for standard UI, 24px for prominent actions.
- Provide accessible names for icon-only controls.
- Do not mix emoji, filled icons, and outlined icons as if they were one icon system.

---

## 7. Content, Feedback, and UI States

### 7.1 Copy and Labels

- Use clear, concise, action-oriented language.
- Prefer familiar words over internal technical terminology.
- Keep button labels specific: use `Save changes` rather than `Submit` when that is the actual action.
- Explain consequences before destructive actions.
- Keep error messages actionable and avoid exposing internal implementation details.
- Use consistent terminology for the same concept throughout the product.

### 7.2 Loading

- Use a skeleton when the page structure is known and content is expected to load.
- Use a spinner for short, localized operations when a skeleton would be misleading.
- Keep the layout stable while loading to reduce layout shift.
- Do not show a full-page loader for a small background operation.
- Announce meaningful asynchronous changes to assistive technology when appropriate.

### 7.3 Empty and No-Results States

An empty state should explain:

1. What is empty.
2. Why it may be empty, when useful.
3. What the user can do next, if an action exists.

Differentiate a truly empty resource from a search or filter that returned no results.

### 7.4 Error and Success Feedback

- Show errors close to the affected field or workflow.
- Preserve user input whenever possible.
- Provide retry or recovery actions when appropriate.
- Use toasts for concise, non-blocking confirmation, not as the only place for critical information.
- Do not display success before the operation has actually succeeded.
- Use status text or icons in addition to color.

---

## 8. Motion and Interaction

Motion should be subtle, purposeful, and fast.

Suggested durations:

| Token | Duration | Typical use |
|---|---:|---|
| `motion-fast` | 120ms | Hover and pressed feedback |
| `motion-normal` | 180ms | Small state transitions |
| `motion-slow` | 240ms | Dialog and panel transitions |

Rules:

- Prefer opacity and transform for simple transitions.
- Avoid animating layout-heavy properties unless necessary.
- Do not animate every element entering a page.
- Avoid motion that delays task completion.
- Respect `prefers-reduced-motion: reduce` and provide a reduced-motion experience.
- Hover must never be the only way to reveal essential content or actions.
- Provide keyboard and touch alternatives for gestures.

Suggested easing:

```css
--ease-standard: cubic-bezier(0.2, 0, 0, 1);
--ease-emphasized: cubic-bezier(0.2, 0.8, 0.2, 1);
```

---

## 9. Responsive Patterns

### 9.1 Navigation

- Keep primary navigation recognizable and consistent.
- Convert wide navigation to a usable compact pattern on small screens.
- Do not hide critical navigation without a discoverable replacement.
- Preserve active-route indication.
- Ensure menus work with keyboard, pointer, and touch.

### 9.2 Forms on Mobile

- Use a single-column layout unless a two-column arrangement remains genuinely usable.
- Keep labels and validation messages close to inputs.
- Avoid tiny controls and tightly packed actions.
- Ensure the software keyboard does not obscure the active field or submit action.

### 9.3 Data Tables on Mobile

Choose the pattern based on the data and user task:

- Intentional horizontal scrolling for comparison-heavy tables.
- A summary/list presentation for record browsing.
- A detail view for complex rows.

Do not simply shrink desktop columns until text becomes unreadable.

---

## 10. Charts and Data Visualization

- Choose the chart type that matches the question being answered.
- Label axes, units, time ranges, and series clearly.
- Use a color-blind-conscious palette and do not rely on color alone.
- Provide a textual summary or accessible data representation when practical.
- Avoid 3D charts and decorative effects that distort interpretation.
- Use consistent number, date, and currency formatting.
- Make missing, zero, and unavailable values visually distinct.
- Keep chart legends close to the chart and use direct labels when they improve comprehension.

---

## 11. Tailwind CSS v4 Starter Tokens

For new projects using Tailwind CSS v4, implement the semantic token system through CSS variables. The following is a starting point; keep it aligned with the actual product brand and component foundation.

```css
@import "tailwindcss";

:root {
  color-scheme: light;

  --background: #f8fafc;
  --foreground: #0f172a;
  --card: #ffffff;
  --card-foreground: #0f172a;
  --popover: #ffffff;
  --popover-foreground: #0f172a;
  --primary: #2563eb;
  --primary-foreground: #ffffff;
  --secondary: #f1f5f9;
  --secondary-foreground: #1e293b;
  --muted: #f1f5f9;
  --muted-foreground: #64748b;
  --accent: #eff6ff;
  --accent-foreground: #1d4ed8;
  --destructive: #b91c1c;
  --destructive-foreground: #ffffff;
  --border: #e2e8f0;
  --input: #cbd5e1;
  --ring: #2563eb;

  --success: #166534;
  --success-soft: #f0fdf4;
  --warning: #92400e;
  --warning-soft: #fffbeb;
  --info: #075985;
  --info-soft: #f0f9ff;

  --radius: 0.75rem;
  --font-family-sans: Inter, ui-sans-serif, system-ui, -apple-system,
    BlinkMacSystemFont, "Segoe UI", sans-serif;
}

.dark {
  color-scheme: dark;

  --background: #0b1220;
  --foreground: #f8fafc;
  --card: #111827;
  --card-foreground: #f8fafc;
  --popover: #172033;
  --popover-foreground: #f8fafc;
  --primary: #60a5fa;
  --primary-foreground: #0b1220;
  --secondary: #1e293b;
  --secondary-foreground: #e2e8f0;
  --muted: #1e293b;
  --muted-foreground: #94a3b8;
  --accent: #172554;
  --accent-foreground: #bfdbfe;
  --destructive: #f87171;
  --destructive-foreground: #1f0a0a;
  --border: #263244;
  --input: #334155;
  --ring: #93c5fd;

  --success: #86efac;
  --success-soft: #12301f;
  --warning: #fcd34d;
  --warning-soft: #35280f;
  --info: #7dd3fc;
  --info-soft: #102d40;
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --color-success: var(--success);
  --color-success-soft: var(--success-soft);
  --color-warning: var(--warning);
  --color-warning-soft: var(--warning-soft);
  --color-info: var(--info);
  --color-info-soft: var(--info-soft);

  --font-sans: var(--font-family-sans);

  --radius-sm: calc(var(--radius) - 0.25rem);
  --radius-md: calc(var(--radius) - 0.125rem);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 0.25rem);

  --breakpoint-sm: 40rem;
  --breakpoint-md: 48rem;
  --breakpoint-lg: 64rem;
  --breakpoint-xl: 80rem;
  --breakpoint-2xl: 96rem;
}

:focus-visible {
  outline: 2px solid var(--ring);
  outline-offset: 2px;
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

If the project uses shadcn/ui, preserve any additional tokens required by the installed component generation and theme setup. Do not replace project-generated configuration blindly.

---

## 12. Design Review Checklist

Before completing a substantial UI change, verify:

- [ ] The page has a clear visual hierarchy.
- [ ] Existing design tokens and shared components are reused.
- [ ] Spacing, typography, radii, and alignment are consistent.
- [ ] The primary action is clear without overwhelming the screen.
- [ ] The interface avoids unnecessary decoration and redundant cards.
- [ ] Loading, empty, error, success, and disabled states are handled where relevant.
- [ ] The layout works at narrow, medium, and wide viewport sizes.
- [ ] Keyboard navigation and visible focus work.
- [ ] Labels, accessible names, and semantic elements are present.
- [ ] Text and interactive states have sufficient contrast.
- [ ] Motion respects reduced-motion preferences.
- [ ] There are no dead controls, placeholder interactions, or misleading feedback.
- [ ] The result feels like part of the same product, not a separately designed page.

---

## 13. Customization Rules

### 13.1 Handling Unspecified Design Decisions

The values in this document are the default visual system when a product has no approved design direction. Developers and AI agents MUST use these defaults rather than inventing a new visual language for each screen.

Apply this decision order:

1. Follow an existing, approved product design system or brand guide when one exists.
2. Otherwise, use the semantic color tokens, typography, spacing, sizing, radii, elevation, responsive breakpoints, and component guidance defined in this document.
3. Do not introduce arbitrary colors, fonts, spacing scales, shadows, radii, or one-off component styles because they look attractive in isolation.
4. If the product requirements imply a materially different visual direction, describe the proposed change and its impact before replacing the baseline. Do not silently redesign the product.
5. For a small, reversible detail not covered here, choose the option most consistent with nearby screens and shared components, then keep it consistent.
6. When a design decision is approved, update this document and the shared design tokens/components so future screens inherit the same decision.
7. If a required design decision cannot be inferred from the product, existing UI, or this document, mark it as undecided and request direction rather than fabricating a brand requirement.

The default visual direction is clear, calm, modern, restrained, and product-focused. The default palette and typeface are starting values, not claims about the product's brand identity.

When adopting this design system for a specific product, teams SHOULD customize these items deliberately:

1. Brand accent and any approved brand colors.
2. Typography and font loading strategy.
3. Light/dark mode requirements.
4. Data density and responsive behavior for the product's primary workflows.
5. Product-specific components and interaction patterns.

Do not customize every component independently. Change the semantic tokens or shared component variants first, then allow features to inherit the system.

**A good design system makes the consistent choice the easy choice.**

---

## References

- Tailwind CSS theme variables: https://tailwindcss.com/docs/theme
- shadcn/ui: https://ui.shadcn.com/docs
- shadcn/ui Base UI default announcement: https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default
- Vercel Web Interface Guidelines: https://vercel.com/design/guidelines
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Lucide icons: https://lucide.dev/guide/
