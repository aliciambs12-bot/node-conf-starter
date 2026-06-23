# UI/UX Specification — Squad Builder

Screen-by-screen UI specification for the **Rapid Assembly of Cross-Functional Delivery
Squads ("Squad Builder")** prototype.

**Sources of truth**

- Feature behaviour: `.kiro/specs/squad-builder/requirements.md` (EARS acceptance criteria, Appendix A).
- Verification: `.kiro/specs/squad-builder/test-cases.md` (`TC-NNN`).
- Visual/interaction standards: `.kiro/steering/UI-UX-Design-Guidelines.md` and `docs/ui-ux-design-guidelines.md`.
- Stack: TypeScript (strict) · React 18 + Vite · Tailwind CSS · npm workspaces (`client/`).

**Conventions used throughout**

- This is an **internal banking** tool: optimise for efficiency, clarity, data density, and accountability.
- **Design tokens only** — no raw hex or default Tailwind palette. `brand` `#0033A0` for chrome/identity, `action` `#0A46D6` for the single primary action per view, `canvas`/`surface`/`line` for structure, semantic `success/warning/error/info` (+ `bg`) for status.
- **Money:** South African Rand, explicit currency, thousands separators, 2 decimals, tabular figures (e.g. `R 12,500.00`). Cost is **display-only** everywhere — it never affects eligibility or scoring (Req 3.6, TC-018, TC-076).
- **Dates:** unambiguous `DD MMM YYYY` (e.g. `01 Jul 2026`); show timezone on timestamps (TC-076).
- **Status:** badges/pills always carry a text label plus an icon — never colour alone (TC-077).
- **Five states for every data view:** Loading · Empty · Error · Partial/permission-restricted · Success (extends the template's three states to satisfy the mandatory guideline, TC-073).
- **Accessibility (WCAG 2.1 AA):** one `<h1>` per page, visible focus rings, full keyboard operability, labels above inputs, errors linked via `aria-describedby` (TC-075, TC-078).

---

## Global Shell (shared across all authenticated screens)

Every signed-in screen renders inside one consistent app shell so the product feels like a single system.

**Layout:**
- Top bar (`brand` `#0033A0`): Standard Bank shield (left, links to Home) — app name "Squad Builder" — environment badge (`UAT`/`PROD`) — signed-in user menu (name + Sign out) on the right.
- Left nav (collapsible, active route highlighted): Home · New request · Current squad.
- Content area on `canvas` background with white `surface` cards; max content width ~1280–1440px; breadcrumbs for depth; one clear page title per screen.

**Cross-cutting behaviour:**
- Session is attributed to the signed-in mock identity and shown in the user menu (Req 1.2, TC-002). Concurrent independent sessions are supported (Req 1.3, TC-003).
- Idle timeout with warn-and-extend; explicit Sign out clears the session.
- Warn before discarding unsaved changes (e.g. leaving the capture form).
- No real identity/HR/calendar/enterprise integration — all data is mock/seed (Req 1.4, 11.5, TC-005).

---

# Screen Specifications

## Screen: Sign In (Simulated SSO)
**Purpose:** An unauthenticated user assumes a delivery-lead identity drawn from the 30-person mock pool, establishing an attributed session. (Req 1.1, 1.2)

**Layout:**
- Centered `surface` card on a brand panel — Standard Bank shield + "Squad Builder" wordmark.
- Page title (`h1`): "Sign in to Squad Builder".
- Identity selector — searchable Select listing mock pool users (name, with role/business unit as secondary text). Label visible above the field.
- Primary button: "Sign in" (filled `action`), disabled until an identity is chosen.
- Helper/legal caption: simulated SSO for a prototype; no real identity provider is contacted.
- Environment badge visible.

**Data displayed:**
- Pool identity options: name (+ role) — from the static seed file (Req 2.1, 1.1)
- Prototype/simulated-SSO notice: static microcopy

**Interactions:**
- Choose identity → "Sign in" enables.
- Click "Sign in" → establishes a session attributed to that user, then routes to Home; identity appears in the user menu (Req 1.2, TC-002).
- Navigate directly to a protected route while unauthenticated → redirected here with "Please sign in to continue" (Req 1.5, TC-004).

**States:**
- Empty: selector shows placeholder "Select your name"; "Sign in" disabled.
- Loading: pool list shows a skeleton while the seed loads; button shows a spinner while the session is established.
- Error: page-level `error` banner — "Unable to load the talent pool. Try again." (seed load failure) with a Retry action.
- Partial/restricted: when redirected from a protected route, show an `info` banner explaining sign-in is required.
- Success: brief confirmation, then redirect to Home.

---

## Screen: Workspace Home
**Purpose:** Landing after sign-in. Start a new delivery request, or resume the request and squad assembled during this session. (Req 9.1)

**Layout:**
- PageHeader: "Welcome, {first name}" + short subtext describing the tool.
- Action bar: "New delivery request" — single primary (filled `action`), top-right.
- Current session card: summary of the in-progress request and assembled squad, with a "Continue" link into the workspace.

**Data displayed:**
- Signed-in name: session identity (Req 1.2)
- Current request: title (text) · urgency badge (Critical/High/Medium/Low) · project window `DD MMM YYYY → DD MMM YYYY` (derived, Req 3.4) · squad size `N` (derived sum of resource counts, Req 3.7) · coverage summary `filled/required`
- Last updated: timestamp with timezone (session only)

**Interactions:**
- Click "New delivery request" → opens the Create Delivery Request form.
- Click "Continue" → opens the Squad Builder Workspace for the current request.

**States:**
- Empty: "No request yet. Create your first delivery request." with the primary CTA.
- Loading: skeleton on the session summary card.
- Error: "Unable to load your session. Try again."
- Partial/restricted: not applicable in the single business-unit prototype (note retained for parity).
- Success: session summary card renders with the current request and squad.

---

## Screen: Create Delivery Request (Capture Need)
**Purpose:** Capture the project-level details and one or more per-role requirements so the system can match the right people. (Req 3)

**Layout:**
- Breadcrumb: Home / New request. Page title (`h1`): "New delivery request".
- Section 1 — "Project details" card:
  - Project title (text, required)
  - Project description (textarea, required)
  - Urgency (Select: Critical · High · Medium · Low — required, Req 3.3)
  - Project start date (date picker, required)
  - Duration band (Select: Short — 4 weeks · Medium — 12 weeks · Long — 26 weeks — required, Req 3.4)
  - Derived, read-only: Project window `DD MMM YYYY → DD MMM YYYY`; Urgency date = start date (Req 3.2, 3.4)
- Section 2 — "Role requirements" (repeatable cards; at least one): "Add role requirement" secondary button. Each card captures:
  - Role (Select from the six: Business Analyst · Architect · Software Engineer · Quality Engineer · UIX Designer · Delivery Manager — required)
  - Number of resources required (number ≥ 1, required)
  - Required skills (repeatable rows: skill from catalogue + required proficiency Junior/Intermediate/Expert — at least one, required)
  - Required experience level (Select: Junior/Intermediate/Expert — required)
  - Required employment type (Select — required)
  - Cost (display-only, ZAR — does not affect eligibility or scoring, Req 3.6, TC-018)
- Derived, read-only banner: "Squad size: N" (sum of resource counts, Req 3.7).
- Footer action bar: "Find candidates" — single primary (filled `action`); "Cancel" secondary.

**Data displayed:**
- All inputs above; selects are catalogue-driven, not free text (Req 2.7, TC-012)
- Project window: derived `DD MMM YYYY → DD MMM YYYY` (Req 3.4)
- Squad size: derived integer (Req 3.7)
- Cost: `R 0.00` formatted, display-only (TC-076)

**Interactions:**
- Change start date or duration → recompute and re-display the project window live.
- "Add role requirement" → append a new role card; "Remove" → confirm if the card has data, then remove.
- "Add skill" within a role → append a skill + proficiency row; remove per row.
- Edit any resource count → live-update the derived squad size.
- "Find candidates" (submit) → validate all mandatory fields; if valid, run the availability gate + scoring and navigate to the Squad Builder Workspace.
- Invalid submit → block submission, show an error summary at the top, mark each missing field inline with icon + text, and keep submit disabled until valid; name the specific missing field (Req 3.8, TC-019b, TC-019c, TC-075).

**States:**
- Empty: fresh form with one empty role-requirement card; "Find candidates" disabled until valid.
- Loading: on submit, primary button shows a spinner while matching runs.
- Error: validation summary banner + inline field errors linked via `aria-describedby`; on match failure, "Unable to generate shortlists. Try again."
- Partial/restricted: not applicable.
- Success: navigates to the Squad Builder Workspace with ranked shortlists.

---

## Screen: Squad Builder Workspace (Shortlists, Scoring & Coverage)
**Purpose:** Review ranked, explainable shortlists per role; tune the scoring rules; select people into a proposed squad; and track coverage against the need. (Req 5, 6, 7, 8)

**Layout:**
- PageHeader: project title + urgency badge + project window. "Export squad summary" — single primary (filled `action`), top-right.
- Left panel — "Scoring configuration":
  - Five weight controls with values: Skill match 40 · Role alignment 20 · Experience level 20 · Workload 10 · Employment type 10 (defaults, Req 8.2). A running total enforces a sum of 100 (Req 8.3).
  - Hard/Soft skill toggle (affects skill matching only, Req 8.4).
  - Urgency and duration shown read-only as decision context (Req 8.6, TC-053).
- Main area — one section (or tab) per role requirement, headed with a coverage chip "Role — X/Y filled". Within each: the top-5 ranked candidate cards (Req 6.1). Each candidate card shows:
  - Name, overall match % (large, tabular figures)
  - Per-factor breakdown badges: skill match (e.g. "Skills 3/3"), role alignment (Exact/Adjacent/None), experience level, employment type, workload % (Req 6.5)
  - "Select" button (secondary), and an expandable "Scoring detail" disclosure (Req 6.6)
  - Cost (ZAR, display-only)
- Right panel (sticky) — "Squad coverage": per role `filled/required` with remaining gaps highlighted (Req 7.5); list of selected members with role + match % and a "Remove" action.

**Data displayed:**
- Candidate name: seed (Req 2.3)
- Overall match %: 0–100 weighted score (Req 5.3, 5.11)
- Per-factor breakdown: skill match (matched out of required), role alignment (exact/adjacent/none), experience level, employment type, workload % (Req 6.5)
- Cost: `R 12,500.00`, display-only (TC-076)
- Coverage: `filled/required` per role; total gaps (Req 7.5)
- Scoring config: weights (sum 100), hard/soft toggle, urgency + duration context (Req 8)

**Interactions:**
- Adjust any weight → enforce the sum-to-100 constraint, then re-score and re-rank all shortlists live (Req 8.3, 8.5, TC-050, TC-052).
- Flip hard/soft toggle → re-score skills only and re-rank; other factors unchanged (Req 8.4, TC-051).
- Expand/collapse "Scoring detail" → reveal or hide the full per-factor calculation without losing the overall score (Req 6.6, TC-041).
- "Select" a candidate → add to the proposed squad; coverage updates; candidate marked selected. Selection has no capacity/availability impact (Req 7.1, 7.2, TC-043).
- Attempt to select someone already assigned to another role in this request → block the second selection and show "Already assigned to {role}" (Req 7.4, TC-045).
- "Remove" a member → free the slot; coverage updates; no over-allocation warnings (Req 7.6, TC-047).
- "Export squad summary" → open the Export modal (Req 9.3).

**States:**
- Empty (per role): "No qualifying candidates for {Role}." — only qualifying candidates are ever shown; excluded/ineligible people are never listed (Req 6.3, 6.4, TC-038, TC-058).
- Loading: skeleton candidate cards while initial scoring or a re-score after a config change runs.
- Error: "Unable to score candidates. Try again." with Retry; if weights do not sum to 100, an inline `error` note on the config panel and the configuration cannot be applied (TC-050).
- Partial/restricted: when fewer than five candidates qualify, show all of them with no padding and a quiet note "Showing all N qualifying candidates" (Req 6.2, TC-037, TC-059). Urgency is surfaced prominently as context but never auto-adjusts weights (TC-065).
- Success: ranked shortlists render in descending score order with tie-breaks applied (Req 5.13); coverage updates as selections change.

---

## Screen: Export Squad Summary (Modal)
**Purpose:** Produce a copy-ready summary of the assembled squad so the delivery lead can share the outcome. (Req 9.3)

**Layout:**
- Modal titled "Export squad summary" (title states the action). Focus is trapped; Esc and "Close" return focus to the trigger.
- Body: a formatted, copy-ready preview block containing:
  - Project title; project dates `DD MMM YYYY → DD MMM YYYY`; urgency band
  - Per role: selected person(s) with match %, matched skills, experience level, and cost (ZAR, display-only)
  - Coverage line: slots filled versus required
- Actions: "Copy to clipboard" — single primary; "Close" secondary.

**Data displayed:**
- Project title, dates, urgency: from the request (Req 9.3)
- Per role selections: name · match % · matched skills · experience level · cost (ZAR, display-only) (Req 9.3, TC-056)
- Coverage line: `filled/required` per role and overall (Req 9.3)

**Interactions:**
- "Copy to clipboard" → copy the summary text; show a transient toast "Summary copied" (auto-dismiss ~4–6s).
- "Close" / Esc → dismiss and return focus to the trigger.
- If coverage has gaps → show a non-blocking `warning` banner "Some roles are not fully covered" so the lead exports knowingly.

**States:**
- Empty: if no candidates are selected, show "Select at least one candidate to export." and disable "Copy to clipboard".
- Loading: brief skeleton while the summary is assembled.
- Error: "Unable to build the summary. Try again."
- Partial/restricted: coverage-gap `warning` banner (above) — informational, does not block export.
- Success: preview renders; "Copy to clipboard" enabled; copy confirmed via toast.

---

## Traceability (screens → requirements / test cases)

| Screen | Requirements | Representative test cases |
|---|---|---|
| Global Shell | 1.2, 1.3, 1.4, 11.5 | TC-002, TC-003, TC-005 |
| Sign In (Simulated SSO) | 1.1, 1.2, 1.5 | TC-001, TC-002, TC-004 |
| Workspace Home | 9.1, 3.4, 3.7 | TC-054 |
| Create Delivery Request | 3.1–3.8, 2.7 | TC-013–TC-019c, TC-075, TC-076 |
| Squad Builder Workspace | 5, 6, 7, 8 | TC-036–TC-053, TC-058, TC-059, TC-065, TC-073, TC-074, TC-077 |
| Export Squad Summary | 9.3 | TC-056, TC-066 |

> Confirm exact brand hex values, the official Standard Bank shield logo files, and the
> licensed brand typeface against the official Standard Bank Brand Guidelines before
> go-live. Full WCAG 2.1 AA conformance requires manual testing with assistive
> technologies and expert review in addition to automated checks.
