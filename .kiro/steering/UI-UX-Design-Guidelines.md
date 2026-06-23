---
inclusion: fileMatch
fileMatchPattern: ['client/**/*.tsx', 'client/**/*.ts', 'client/**/*.css', 'client/tailwind.config.js', 'client/postcss.config.js']
---

# UI/UX Design Guidelines

Rules for building the **client** frontend (React 18 + Vite + TypeScript + Tailwind CSS 3.4). This is an **internal banking web app** for back-office/operations users, not retail customers. Optimise for efficiency, clarity, data density, and accountability.

The full reference (brand palette, type scale, component specs) is in `docs/ui-ux-design-guidelines.md` — read it before non-trivial UI work. Confirm exact brand hex values, logo files, and typeface against the official Standard Bank brand kit before go-live.

#[[file:docs/ui-ux-design-guidelines.md]]

## Design tokens (mandatory)

- **Never hard-code hex colours, font stacks, or spacing in components.** Use Tailwind theme tokens or the CSS variables defined in the reference doc.
- `client/tailwind.config.js` currently has an empty `theme.extend`. Add the brand tokens (Section 4 of the reference) before styling new UI; do not use raw Tailwind defaults like `indigo-*` or `blue-600` for brand surfaces.
- Token roles:
  - `brand` `#0033A0` / `brand-dark` `#002569` — header, identity chrome, brand surfaces.
  - `action` `#0A46D6` / `action-hover` `#0838AE` — primary buttons and key interactive elements.
  - `canvas` `#F2F3F5` (app bg), `surface` `#FFFFFF` (cards/inputs), `line` `#D9DDE3` (borders).
  - `ink` `#16181D` / `ink.secondary` `#5A6170` / `ink.disabled` `#9AA1AD` — text.
  - Semantic pairs with `bg`: `success`, `warning`, `error`, `info`.
- Keep `brand` for identity/chrome and `action` for interaction so the primary action always stands out.
- Font: `Inter, "Segoe UI", system-ui, Arial, sans-serif`. Use tabular/lining figures for tables and monetary values.

## Layout

- App shell: brand-blue top bar (logo left → home, app name, global search, user menu, environment badge such as `UAT`/`PROD`) + collapsible left nav (highlight active route) + `canvas` content area with white cards.
- Spacing on a 4px scale (Tailwind `1,2,3,4,6,8,12,16`). 12-column grid, max content width ~1280–1440px. Desktop-first; usable down to tablet.
- Breadcrumbs for deep hierarchies; clear page titles.

## Components

- Reuse a shared component library (Button, Input, Select, Table, Modal, Badge, Alert, Card, PageHeader). Do not invent one-off patterns.
- **Buttons:** exactly one primary (filled `action`) per view; others secondary (outline) or tertiary (ghost); destructive uses `error` and is always confirmed. Min height 40px (44px touch). Provide hover/active/focus/disabled/loading states.
- **Forms:** visible labels above fields (not placeholder-only); inline validation on blur and submit with `error` text + icon; disable submit until valid; mask sensitive entries with reveal toggles.
- **Tables** (the workhorse): sticky header, right-align numeric/currency, sort/filter/paginate, consistent money/date formatting, row/bulk actions.
- **Feedback:** toast (transient), inline banner (persistent context), page-level alert (validation summaries) — each with matching semantic colour + icon + concise text.
- **Status:** badges/pills with semantic colour **and** a text label.
- **Modals:** title states the action, body states the consequence, primary button restates the verb; trap focus, close on Esc, return focus to trigger; no Enter-to-confirm on dangerous actions.
- Design all five states for every data view: **loading, empty, error, partial/permission-restricted, success.**

## Banking-specific UX

- Confirm consequential actions (payments, reversals, approvals, deletes) with a step that restates amounts, parties, and effect.
- Support maker–checker (dual control); show current state and required approver role.
- Role-based UI: show only authorised actions; explain restrictions rather than silently hiding them where helpful.
- Money: explicit currency on every amount, thousands separators, 2 decimals, tabular figures, sign **and** colour for debit/credit (never colour alone).
- Dates: unambiguous `DD MMM YYYY`; show timezone on timestamps.
- Mask sensitive data (account numbers, IDs) by default; never log secrets to the console.
- Show audit info (created/modified by + timestamps); idle timeout with warn-and-extend; warn before discarding unsaved changes.

## Accessibility (WCAG 2.1 AA — non-negotiable)

- Contrast ≥ 4.5:1 for body text, ≥ 3:1 for large text and UI components.
- Full keyboard operability with a visible focus ring on every interactive element.
- One `<h1>` per page and logical heading order; label every input (`<label>`/`aria-label`) and link errors via `aria-describedby`.
- Never convey meaning by colour alone — pair with icon/text. Respect `prefers-reduced-motion`. Target sizes ≥ 24×24px (44px touch).
- Automated checks are necessary but not sufficient; full AA conformance requires manual testing with assistive technologies and expert review.

## Microcopy

- Clear, professional, plain language. Button labels are action verbs (*Approve*, *Reverse*, *Export*), not generic *OK*/*Submit* when a specific verb is clearer.
- Errors state what happened, why (if known), and what to do next — no raw stack traces or bare codes.
