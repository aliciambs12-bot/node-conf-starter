# UI/UX Design Guidelines — Internal Banking Web Application

> Reference document for designing and building internal-facing web applications
> aligned to the Standard Bank corporate identity. Use this as the source of truth
> for visual styling, component behaviour, and UX standards during development.
>
> **Stack this targets:** React 18 + Vite + TypeScript + Tailwind CSS 3.4.

> **Brand colours below are derived from the supplied sign-in screen and Standard
> Bank's public identity. Confirm exact hex values, the official logo files, and
> the licensed brand typeface against the official Standard Bank Brand Guidelines
> before go-live.**

---

## 1. Purpose & Audience

This is an application for **internal bank users** (operations, back office, support,
risk, ops-admin), not retail customers. That changes the priorities:

- **Efficiency over decoration.** Internal users perform the same tasks many times a
  day. Optimise for speed, keyboard use, and information density.
- **Clarity and trust.** Users act on real money and customer data. The UI must make
  state, consequences, and errors unambiguous.
- **Consistency.** Every screen should feel like one system. Re-use components and
  patterns instead of inventing new ones.
- **Accountability.** Sensitive and financial actions need confirmation, traceability,
  and clear permissions.

---

## 2. Core Design Principles

1. **Show the user where they are and what they can do.** Persistent navigation,
   breadcrumbs, and clear page titles.
2. **Make the primary action obvious.** One primary (filled blue) button per view.
   Everything else is secondary or tertiary.
3. **Prevent errors before they happen.** Validate inline, disable invalid actions,
   confirm destructive/financial ones.
4. **Default to data density, but keep it scannable.** Internal tools favour tables,
   filters, and compact layouts — supported by clear hierarchy and whitespace.
5. **Never hide system state.** Loading, saving, success, and failure must always be
   visible.
6. **Accessible by default.** Target WCAG 2.1 AA. Banks are routinely held to this.

---

## 3. Brand Foundation

### 3.1 Logo

- Use the official **Standard Bank shield**. White shield on blue for dark/brand
  backgrounds; full-colour (blue) shield on white/light backgrounds.
- **Clear space:** keep a minimum padding equal to the height of the shield's inner
  notch on all sides. Never crowd the mark.
- **Minimum size:** do not render the shield below 24px tall in UI chrome.
- **Placement:** top-left of the global header, links to the app home/dashboard.
- **Don't:** stretch, recolour, add shadows/outlines, rotate, or place on a
  low-contrast background.

### 3.2 Colour Palette

The identity is anchored by a deep Standard Bank blue with a brighter interaction
blue for actions, on a light neutral canvas.

#### Brand / Primary

| Token | Hex | Use |
|---|---|---|
| `brand-blue` (primary) | `#0033A0` | Global header, brand surfaces, primary emphasis |
| `brand-blue-dark` | `#002569` | Hover/pressed on brand surfaces, dark hero panels |
| `action-blue` | `#0A46D6` | Primary buttons, key interactive elements |
| `action-blue-hover` | `#0838AE` | Primary button hover/active |
| `link-blue` | `#0A46D6` | Text links |

#### Neutrals (UI canvas & text)

| Token | Hex | Use |
|---|---|---|
| `bg-canvas` | `#F2F3F5` | App background |
| `surface` | `#FFFFFF` | Cards, panels, inputs |
| `border` | `#D9DDE3` | Dividers, input borders |
| `text-primary` | `#16181D` | Headings, primary text |
| `text-secondary` | `#5A6170` | Secondary text, captions |
| `text-disabled` | `#9AA1AD` | Disabled labels, placeholders |

#### Semantic (status & feedback)

| Token | Hex | Use |
|---|---|---|
| `success` | `#1B873F` | Success messages, positive balances |
| `success-bg` | `#E7F4EC` | Success banner background |
| `warning` | `#B7791F` | Warnings, pending states |
| `warning-bg` | `#FBF3E2` | Warning banner background |
| `error` | `#C0341D` | Errors, validation, destructive actions |
| `error-bg` | `#FBEAE7` | Error banner background |
| `info` | `#0A46D6` | Informational notices |
| `info-bg` | `#E7EDFB` | Info banner background |

**Accessibility rule:** body text must meet **4.5:1** contrast; large text and UI
components **3:1**. White text on `action-blue` and `brand-blue` passes; never put
small text directly on `bg-canvas` in `text-disabled`. Never rely on colour alone to
convey status — pair with an icon and/or text label.

### 3.3 Typography

- **Preferred:** the licensed Standard Bank brand typeface if available to the app.
  Otherwise use a clean, neutral sans-serif and a robust system fallback stack.
- **Recommended fallback:** `Inter, "Segoe UI", system-ui, Arial, sans-serif`.
- **Numbers:** use tabular/lining figures for tables and any monetary values so
  digits align vertically.

**Type scale (rem / px @16):**

| Role | Size | Weight | Line height |
|---|---|---|---|
| Display / page hero | 2rem (32) | 600 | 1.2 |
| H1 / page title | 1.5rem (24) | 600 | 1.25 |
| H2 / section | 1.25rem (20) | 600 | 1.3 |
| H3 / card title | 1.125rem (18) | 600 | 1.35 |
| Body | 1rem (16) | 400 | 1.5 |
| Body small / table | 0.875rem (14) | 400 | 1.45 |
| Caption / legal | 0.75rem (12) | 400 | 1.4 |

---

## 4. Design Tokens (drop-in)

### 4.1 Tailwind config

Paste into `client/tailwind.config.js` (`theme.extend`):

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        brand: {
          DEFAULT: '#0033A0',
          dark: '#002569',
        },
        action: {
          DEFAULT: '#0A46D6',
          hover: '#0838AE',
        },
        canvas: '#F2F3F5',
        surface: '#FFFFFF',
        ink: {
          DEFAULT: '#16181D',
          secondary: '#5A6170',
          disabled: '#9AA1AD',
        },
        line: '#D9DDE3',
        success: { DEFAULT: '#1B873F', bg: '#E7F4EC' },
        warning: { DEFAULT: '#B7791F', bg: '#FBF3E2' },
        error: { DEFAULT: '#C0341D', bg: '#FBEAE7' },
        info: { DEFAULT: '#0A46D6', bg: '#E7EDFB' },
      },
      fontFamily: {
        sans: ['Inter', 'Segoe UI', 'system-ui', 'Arial', 'sans-serif'],
      },
      borderRadius: {
        DEFAULT: '6px',
        lg: '10px',
      },
      boxShadow: {
        card: '0 1px 2px rgba(16,24,40,0.06), 0 1px 3px rgba(16,24,40,0.10)',
      },
    },
  },
  plugins: [],
};
```

### 4.2 CSS variables (alternative / theming)

```css
:root {
  --brand: #0033a0;
  --brand-dark: #002569;
  --action: #0a46d6;
  --action-hover: #0838ae;
  --canvas: #f2f3f5;
  --surface: #ffffff;
  --ink: #16181d;
  --ink-secondary: #5a6170;
  --ink-disabled: #9aa1ad;
  --line: #d9dde3;
  --success: #1b873f;
  --warning: #b7791f;
  --error: #c0341d;
  --info: #0a46d6;
  --radius: 6px;
  --space-unit: 4px; /* spacing scale base */
}
```

---

## 5. Layout & Spacing

- **Spacing scale (4px base):** 4, 8, 12, 16, 24, 32, 48, 64. Use Tailwind's `1,2,3,4,6,8,12,16`.
- **Grid:** 12-column, max content width ~1280–1440px for dense data apps. Tables can
  span full width.
- **App shell:**
  - **Top bar** (brand blue `#0033A0`): logo left, app name, global search, user menu,
    notifications, environment badge (e.g. `UAT`/`PROD`) on the right.
  - **Left sidebar:** primary navigation, collapsible, shows active item clearly.
  - **Content area** (`canvas` background) with white cards/panels.
- **Breakpoints:** `sm 640 / md 768 / lg 1024 / xl 1280 / 2xl 1536`. Internal tools
  are mostly desktop — prioritise `lg`+ but keep usable down to tablet.
- **Density:** default to comfortable; offer a compact table mode for power users.

---

## 6. Component Standards

### 6.1 Buttons

| Variant | Style | Use |
|---|---|---|
| **Primary** | Filled `action-blue`, white text, radius 6px | The single main action per view (e.g. *Submit*, *Sign in*) |
| **Secondary** | White fill, `action-blue` border + text | Alternative actions (e.g. *Register*, *Cancel-adjacent*) |
| **Tertiary / ghost** | No border, blue text | Low-emphasis inline actions |
| **Destructive** | `error` fill or `error` outline | Delete, reverse, reject — always confirmed |

- Min height 40px (44px touch). Clear hover, active, focus, disabled, and loading
  (spinner + disabled) states. Never have two competing primary buttons.

### 6.2 Forms & inputs

- Labels always visible above the field (not placeholder-only).
- Show required/optional explicitly. Group related fields; use sections for long forms.
- **Validation:** inline, on blur and on submit. Error text below the field in `error`
  colour with an icon; never colour-only.
- Provide helper text for formats (account number, amount, dates).
- Disable submit until the form is valid; show a summary of errors at the top for
  long forms.
- Mask sensitive entries (PINs, secrets) with reveal toggles where appropriate.

### 6.3 Tables / data grids (the workhorse of internal banking)

- Sticky header, zebra or hairline row separators, right-align numeric/currency
  columns, left-align text.
- Built-in: sort, filter, column show/hide, pagination (or virtualised infinite
  scroll for large sets), row selection, bulk actions.
- Show totals/subtotals where relevant. Format money and dates consistently.
- Provide **empty**, **loading** (skeleton), and **error** states for every table.
- Row actions in a trailing actions column or kebab menu.

### 6.4 Navigation

- Persistent left nav grouped by domain; highlight the active route.
- Breadcrumbs for deep hierarchies.
- Global search for records (accounts, customers, transactions) where applicable.

### 6.5 Feedback: alerts, toasts, banners

- **Toast:** transient confirmation of an action (auto-dismiss ~4–6s).
- **Inline banner:** persistent context (e.g. "This account is frozen").
- **Page-level alert:** validation summaries, system messages.
- Each uses the matching semantic colour + icon + concise text.

### 6.6 Status indicators

- Use badges/pills with semantic colour + label (e.g. `Pending`, `Approved`,
  `Rejected`, `Settled`). Always include text, not just colour.

### 6.7 Modals & dialogs

- Use for focused tasks and confirmations. Title states the action, body states the
  consequence, primary button restates the verb (e.g. *Reverse transaction*).
- Trap focus, close on Esc, return focus to the trigger. Destructive confirmations
  require an explicit click — no Enter-to-confirm on dangerous actions.

### 6.8 Required UI states (for every data view)

Loading · Empty · Error · Partial/permission-restricted · Success. Design all five.

---

## 7. Banking-Specific UX Standards

- **Confirm consequential actions.** Payments, reversals, approvals, account changes,
  and deletes get a confirmation step that restates amounts, parties, and effect.
- **Maker–checker (dual control).** Support workflows where one user submits and
  another approves. Make the current state and required approver role visible.
- **Role-based UI.** Show only actions the user is authorised to perform; explain when
  something is restricted rather than silently hiding it where helpful.
- **Money & numbers:** consistent currency formatting (symbol/ISO code, thousands
  separators, 2 decimals), tabular figures, explicit currency on every amount,
  colour + sign for debit/credit (never colour alone).
- **Dates & times:** consistent format, show timezone for timestamps, prefer
  unambiguous `DD MMM YYYY`.
- **Mask sensitive data** by default (account numbers, IDs) with reveal where the role
  permits; never log secrets to the console.
- **Audit visibility:** show who did what and when (created/modified by, timestamps)
  on records.
- **Session & security:** idle timeout with warning + extend option, clear sign-out,
  re-authentication for high-risk actions, visible environment badge to prevent
  acting in the wrong environment.
- **Don't lose work:** warn before navigating away from unsaved changes; autosave
  drafts for long forms where possible.

---

## 8. Accessibility (WCAG 2.1 AA)

- Colour contrast 4.5:1 text / 3:1 UI and large text.
- Full keyboard operability; visible focus rings on every interactive element.
- Logical heading order; one `h1` per page.
- Label every input (`<label>`/`aria-label`); associate errors via `aria-describedby`.
- Use semantic HTML and ARIA only where native semantics fall short.
- Respect `prefers-reduced-motion`; keep animation subtle and purposeful.
- Don't convey meaning by colour alone — pair with icon/text.
- Target sizes ≥ 24×24px (44px for touch).

> Full AA conformance requires manual testing with assistive technologies (screen
> readers, keyboard-only) and expert review — automated checks are necessary but not
> sufficient.

---

## 9. Content & Microcopy

- **Tone:** clear, professional, plain language. Avoid jargon and internal acronyms in
  user-facing text where possible.
- **Buttons:** action verbs (*Approve*, *Reverse*, *Export*), not *OK*/*Submit* when a
  specific verb is clearer.
- **Errors:** say what happened, why if known, and what to do next. No raw stack traces
  or codes alone.
- **Numbers/dates/currency:** format consistently per Section 7.

---

## 10. Implementation Notes

- Centralise tokens (Section 4) — never hard-code hex values in components.
- Build a small shared component library (Button, Input, Select, Table, Modal, Badge,
  Alert, Card, PageHeader) and re-use it everywhere.
- Keep brand blue `#0033A0` for chrome/identity and `action-blue #0A46D6` for
  interaction so the primary action always stands out.
- Verify the palette, logo files, and typeface against the official Standard Bank brand
  kit before release.

---

## 11. References

- WCAG 2.1 (Web Content Accessibility Guidelines), W3C — AA conformance target.
- Nielsen Norman Group — usability heuristics and enterprise/data-table UX guidance.
- Established enterprise design systems (e.g. patterns for data-dense apps) as general
  references — adapt to the Standard Bank identity, do not copy.

*Content compiled as internal design guidance; confirm brand specifics with the
official Standard Bank Brand Guidelines.*
