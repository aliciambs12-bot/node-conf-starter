# Design Document — Squad Builder

## Overview

Squad Builder is a session-scoped, mock-data prototype that lets an authenticated delivery
lead capture a delivery need and receive a ranked, explainable shortlist of internal
candidates per role, then assemble a proposed squad and export a copy-ready summary. It
answers one question: *given a specific delivery need, who are the best available people to
help right now?*

The solution is deliberately constrained (per Requirement 11): a single business unit, a
fixed 30-person mock talent pool loaded from a static seed, binary capacity (fully available
or fully committed), a rules-based deterministic scoring engine (no AI/ML), simulated SSO
(not real auth), and in-session persistence only (no cross-restart durability).

This document derives its design from the approved requirements
(`.kiro/specs/squad-builder/requirements.md`, EARS criteria + Appendix A) and incorporates
the three authoritative source documents:

- `docs/architecture.md` — the npm-workspaces monorepo topology (React 18 + Vite client,
  Express 4 + TypeScript ESM server on port 3001, optional SQLite/Prisma, Vite `/api` dev
  proxy, centralized error envelope).
- `docs/api-spec.md` — the complete REST surface under `/api`, the error-envelope codes, the
  enumerations, the identifier prefixes (`sess_`/`emp_`/`req_`/`rr_`), and the
  request/response shapes.
- `docs/ui-spec.md` — the screen-by-screen UI (Global Shell, Sign In, Workspace Home, Create
  Delivery Request, Squad Builder Workspace, Export modal), the five data-view states, design
  tokens, and WCAG 2.1 AA rules.

### Design goals and key decisions

| Decision | Rationale | Requirements |
| --- | --- | --- |
| Scoring engine is a **pure, deterministic TypeScript module** with no I/O | Auditability and testability; identical inputs always yield identical scores/rankings | 11.2, 11.6, 10.x |
| **Server-side scoring** (shortlists and re-scoring returned by the API) | Single source of truth; the client renders results and never recomputes | 5, 8.5 |
| **In-memory, session-scoped store** on the server (no Prisma/SQLite for the feature) | In-session persistence is sufficient; no cross-restart durability required | 9.1, 9.2, 11.1 |
| **Static seed module** loaded once at startup | Reproducible dataset, identical on every run | 2.1, 11.1 |
| **Availability is a hard gate**, never a scoring factor | An ineligible person can never appear regardless of weights or skill toggle | 4.4, 5.2 |
| Simulated SSO via opaque `sess_*` bearer tokens | Attributed, concurrent sessions without a real IdP | 1.1–1.4 |

### Security considerations (called out explicitly)

- **Simulated SSO is not real authentication.** A `sessionId` merely binds requests to a
  chosen mock identity; it is not an access-control mechanism and must never be treated as
  production auth (Req 1.4, 11.5).
- **CORS is currently permissive** (`cors()` with default all-origins in `server/src/index.ts`).
  Before any non-local deployment, CORS must be restricted to known origins and real
  authn/authz added, per the security note in `docs/architecture.md`.
- No real HR, calendar, identity, or enterprise integration is contacted at any point
  (Req 1.4, 11.5).

## Architecture

Squad Builder slots into the existing monorepo without changing its shape: it adds feature
routes to the Express `/api` router, an in-memory store and a pure scoring engine on the
server, and a set of token-styled React screens on the client. The Vite dev proxy continues
to forward `/api/*` to the server on `:3001`, so the apps behave as one origin in
development.

```mermaid
graph TD
  subgraph Client["client/ — React 18 + Vite SPA (:5173 dev)"]
    UI[Screens: SignIn, Home, CreateRequest, Workspace, Export]
    APIClient[API client: fetch wrapper + Bearer token + error-envelope parsing]
    UI --> APIClient
  end

  APIClient -->|/api/* via Vite proxy| Router

  subgraph Server["server/ — Express 4 + TS ESM (:3001)"]
    Router[/api router]
    Auth[Auth / session routes]
    ReqRoutes[Request / shortlist / squad / export routes]
    Store[(In-memory session-scoped store)]
    Scoring[[Pure scoring engine]]
    Seed[(Static seed module: 30 employees, catalogue, bookings)]
    ErrHandler[Centralized error handler -> error envelope]

    Router --> Auth
    Router --> ReqRoutes
    Auth --> Store
    ReqRoutes --> Store
    ReqRoutes --> Scoring
    Store --> Seed
    Scoring --> Seed
    Router --> ErrHandler
  end
```

### Layering on the server

1. **Routes** (`server/src/routes/squad/*`) — thin Express handlers. They validate input,
   call into the store and the scoring engine, and shape JSON responses. They throw typed
   errors that the existing centralized `errorHandler.ts` converts into the shared envelope.
2. **Store** (`server/src/store/`) — an in-memory, session-scoped repository for sessions,
   requests, and squads. Keyed by `sessionId`; each session's request/squad data is isolated
   from every other session (Req 1.3).
3. **Scoring engine** (`server/src/scoring/`) — a pure, side-effect-free module. Given a
   request's role requirement, the candidate pool, and a scoring config, it returns ranked
   shortlists. It performs no I/O, reads no clock, and uses no randomness, so it is fully
   deterministic and unit/property testable (Req 11.2, 10.x).
4. **Seed** (`server/src/data/seed.ts`) — the single static dataset (employees, skills,
   roles, bookings, catalogue). Loaded once into the store at startup (Req 2.1, 11.1).

### Request/data flow (happy path, Req 10.10)

```mermaid
sequenceDiagram
  participant U as Delivery lead (browser)
  participant C as React SPA
  participant S as Express /api
  participant ST as In-memory store
  participant SC as Scoring engine

  U->>C: Open app (unauthenticated)
  C->>S: GET /api/auth/identities
  S->>ST: read pool identities (from seed)
  S-->>C: 200 identities
  U->>C: Select identity, Sign in
  C->>S: POST /api/auth/session {employeeId}
  S->>ST: create session (sess_*)
  S-->>C: 201 {sessionId, user}
  U->>C: Create delivery request
  C->>S: POST /api/requests (Bearer sess_*)
  S->>ST: store request (derive window + squad size + default config)
  S-->>C: 201 request
  C->>S: GET /api/requests/{id}/shortlists
  S->>SC: availability gate -> score -> rank (per role requirement)
  SC-->>S: ranked shortlists (top 5 each)
  S-->>C: 200 shortlists
  U->>C: Tune weights / toggle skill mode
  C->>S: PUT /api/requests/{id}/scoring-config
  S->>SC: re-score + re-rank with new config
  S-->>C: 200 {scoringConfig, shortlists}
  U->>C: Select candidates into squad
  C->>S: POST /api/requests/{id}/squad/members
  S->>ST: enforce one-role-per-person, update coverage
  S-->>C: 201 {member, squad}
  U->>C: Export
  C->>S: GET /api/requests/{id}/export
  S-->>C: 200 copy-ready summary + coverage
```

### Scoring pipeline

The engine processes each role requirement independently through a fixed pipeline. The
availability gate is absolute: it runs first and cannot be reintroduced by any weight or
toggle downstream (Req 4.4).

```mermaid
flowchart TD
  A[All employees in pool] --> B{Availability gate<br/>booking overlaps project window?}
  B -- overlaps --> X[Excluded: never shortlisted]
  B -- no overlap --> C{Skill mode}
  C -- hard --> D{All required skills met?}
  D -- no --> X
  D -- yes --> E[Score 5 factors]
  C -- soft --> E[Score 5 factors<br/>deficient skills lower skill match]
  E --> F[Weighted sum / 100 -> final %]
  F --> G[Sort: final score desc,<br/>then lower workload,<br/>then higher relevant proficiency,<br/>then employeeId]
  G --> H[Take top 5 -> shortlist]
```

## Components and Interfaces

### Server: API surface

All endpoints are mounted under `/api` and exactly match `docs/api-spec.md`. Protected
endpoints require `Authorization: Bearer <sessionId>` and return `401 UNAUTHENTICATED`
otherwise (Req 1.5). The starter's `GET /api/health`, `GET /api/info`, and `POST /api/echo`
remain as scaffolding and are not part of the feature surface.

| Method & path | Purpose | Auth | Requirements |
| --- | --- | --- | --- |
| `GET /api/auth/identities` | List mock pool identities for sign-in | Public | 1.1 |
| `POST /api/auth/session` | Simulated sign-in (assume identity) | Public | 1.2, 1.3 |
| `GET /api/auth/session` | Current session identity | Session | 1.2 |
| `DELETE /api/auth/session` | Sign out | Session | 1.2 |
| `GET /api/catalog` | Reference catalogues + default weights | Session | 2.7, 8.2 |
| `POST /api/requests` | Capture a delivery need | Session | 3, 8.2 |
| `GET /api/requests/{id}` | Resume a request (with squad) | Session | 9.1 |
| `GET /api/requests/{id}/shortlists` | Ranked, explainable shortlists | Session | 4, 5, 6 |
| `PUT /api/requests/{id}/scoring-config` | Tune weights/toggle, re-score | Session | 8 |
| `GET /api/requests/{id}/squad` | Squad + coverage | Session | 7.5 |
| `POST /api/requests/{id}/squad/members` | Select a candidate into a role | Session | 7.1, 7.3, 7.4 |
| `DELETE /api/requests/{id}/squad/members/{employeeId}` | Remove a member | Session | 7.6 |
| `GET /api/requests/{id}/export` | Copy-ready summary | Session | 9.3 |

### Server: scoring engine interface

The engine is a pure module. Its public surface is small and total (every input maps to a
defined output):

```typescript
// server/src/scoring/types.ts
type Level = 'Junior' | 'Intermediate' | 'Expert'; // 1 | 2 | 3
type Role =
  | 'Business Analyst' | 'Architect' | 'Software Engineer'
  | 'Quality Engineer' | 'UIX Designer' | 'Delivery Manager';
type EmploymentType = 'Permanent' | 'Contractor';
type SkillMode = 'hard' | 'soft';

interface Weights {
  skillMatch: number; roleAlignment: number; experienceLevel: number;
  workload: number; employmentType: number; // integers, sum to 100
}

interface FactorBreakdown {
  skillMatch: { score: number; matched: number; required: number };
  roleAlignment: { score: number; type: 'exact' | 'adjacent' | 'none' };
  experienceLevel: { score: number; candidateLevel: Level; requiredLevel: Level };
  employmentType: { score: number; match: boolean };
  workload: { score: number; bookedPercent: number };
}

interface ScoredCandidate {
  employeeId: string;
  name: string;
  experienceLevel: Level;
  matchScore: number;                 // final weighted %, 0..100
  matchedSkills: MatchedSkill[];
  factors: FactorBreakdown;
  cost: number;
}

// server/src/scoring/engine.ts — pure functions, no I/O, no clock, no randomness
function isAvailable(employee: Employee, window: ProjectWindow): boolean;        // Req 4
function scoreFactors(c: Employee, rr: RoleRequirement, startDate: string): FactorBreakdown; // Req 5.4–5.10
function finalScore(f: FactorBreakdown, w: Weights): number;                     // Req 5.11
function rankShortlist(
  pool: Employee[], rr: RoleRequirement, cfg: ScoringConfig, window: ProjectWindow
): ScoredCandidate[];                                                            // Req 4,5,6
```

#### Factor formulas (Appendix A.7, fully specified)

Proficiency / experience scale: `Junior = 1`, `Intermediate = 2`, `Expert = 3`; a missing
skill is treated as `0` (Appendix A.3).

- **Skill match (Req 5.4–5.6).** For each required skill *i*, compute a per-skill credit
  `c_i ∈ [0,100]`:
  - candidate meets exactly (`cand == req`): `c_i = 80` (full passing credit).
  - candidate exceeds: `c_i = min(100, 80 + 10 × (cand − req))` (capped bonus; one level
    above = 90, two above = 100). The cap guarantees no skill exceeds its per-skill maximum.
  - candidate below or missing (`cand < req`): `c_i = 0`.

  `skillMatch = (Σ c_i) / N`, where `N` is the number of required skills (`0..100`).

  In **hard mode** (Req 5.5) any candidate with at least one deficient skill (`cand < req`)
  is excluded before scoring, so a qualifying candidate's `skillMatch` is the average of met
  credits. In **soft mode** (Req 5.6) deficient skills contribute `0`, so `skillMatch` falls
  in proportion to the count of deficient skills (`= average where each deficient skill
  contributes 0`); the candidate is retained.

  > Design decision: the requirement leaves the exact "full credit" base and exceed-bonus
  > magnitudes open. We fix base `= 80`, bonus `= +10` per level above (capped at the
  > per-skill maximum of `100`). This keeps the factor discriminating in hard mode (an
  > exceeding candidate outscores one who only just meets) while honouring "full credit when
  > meets-or-exceeds" and the "capped bonus" clause.

- **Role alignment (Req 5.7, Appendix A.2).** A candidate may hold multiple roles; the factor
  is the best alignment over their roles: `100` if any role equals the required role
  (`exact`); else `50` if any role is adjacent per the undirected adjacency map (`adjacent`);
  else `0` (`none`).

- **Experience level (Req 5.8).** On the 1–3 scale: meets-or-exceeds = `100`; one level below
  = `50`; two levels below = `0`.

- **Employment type (Req 5.9).** Match = `100`; mismatch = `0`.

- **Workload (Req 5.10).** Over a 13-week (91-day) horizon starting at the project start date,
  `bookedPercent = (bookedDaysInHorizon / 91) × 100` and `workload = 100 − bookedPercent`
  (`0..100`); less-booked candidates score higher. `bookedDaysInHorizon` counts calendar days
  in the horizon that fall inside any of the candidate's bookings.

- **Final score (Req 5.11).** `finalScore = (Σ weight_f × factorScore_f) / 100`. Because each
  `factorScore_f ∈ [0,100]` and the five weights are non-negative integers summing to `100`,
  `finalScore ∈ [0,100]`.

#### Ranking and tie-breaks (Req 5.12, 5.13, Appendix A.8)

Candidates are ordered by a strict, total comparator applied in sequence:

1. **Higher final score** (descending).
2. **Lower workload** — the candidate with the smaller `bookedPercent` ranks higher.
3. **Higher relevant proficiency** — the larger sum of candidate proficiency values across the
   role requirement's required skills ranks higher.
4. **`employeeId` ascending** — a deterministic final discriminator so the order is a *stable
   total order* even when criteria 1–3 are all equal (supports determinism, Req 11.2).

The top 5 ranked candidates form the shortlist (Req 6.1); if fewer than 5 qualify, all of
them are returned with a note and no padding (Req 6.2); if none qualify, an empty list with a
"no qualifying candidates" message (Req 6.3).

### Server: in-memory store interface

```typescript
// server/src/store/sessionStore.ts — session-scoped, isolated per session (Req 1.3)
interface Store {
  createSession(employeeId: string): Session;          // POST /auth/session
  getSession(sessionId: string): Session | undefined;
  deleteSession(sessionId: string): void;              // DELETE /auth/session

  createRequest(sessionId: string, input: CreateRequestInput): DeliveryRequest;
  getRequest(sessionId: string, requestId: string): DeliveryRequest | undefined;
  updateScoringConfig(sessionId: string, requestId: string, cfg: ScoringConfig): DeliveryRequest;

  addMember(sessionId: string, requestId: string, employeeId: string, rrId: string): Squad;
  removeMember(sessionId: string, requestId: string, employeeId: string): Squad;
}
```

The store reads the immutable seed for the pool/catalogue and holds mutable per-session
request and squad state. It never writes to disk; all state is lost on restart (Req 9.2).

### Client: component structure

The client uses React Router for navigation and a small auth/session context. All screens
render inside the Global Shell and use design tokens only (no raw hex / default palette),
with five explicit data-view states (Loading / Empty / Error / Partial / Success) and
WCAG 2.1 AA conventions, per `docs/ui-spec.md`.

```mermaid
graph TD
  App[App + Router] --> Auth[SessionProvider / useSession]
  App --> Protected[ProtectedRoute]
  App --> SignIn[SignInScreen]
  Protected --> Shell[GlobalShell: TopBar + LeftNav + breadcrumbs]
  Shell --> Home[WorkspaceHome]
  Shell --> Create[CreateRequestForm]
  Shell --> Workspace[SquadBuilderWorkspace]
  Create --> RR[RoleRequirementCard] --> SkillRow[SkillRow]
  Workspace --> Config[ScoringConfigPanel]
  Workspace --> Role[RoleShortlistSection] --> Card[CandidateCard] --> Detail[ScoringDetailDisclosure]
  Workspace --> Coverage[SquadCoveragePanel]
  Workspace --> Export[ExportModal]
  App --> ApiClient[apiClient: fetch + Bearer + error-envelope parsing]
  subgraph Shared["Token-styled primitives + DataView state wrapper"]
    Button; Select; Badge; CardUI; Banner; Skeleton; DataView
  end
```

| Component | Screen (ui-spec) | Responsibility | Requirements |
| --- | --- | --- | --- |
| `SessionProvider` / `ProtectedRoute` | Global Shell / guards | Hold session, attach Bearer, redirect unauthenticated to Sign In | 1.2, 1.5 |
| `SignInScreen` | Sign In (Simulated SSO) | Searchable identity selector; establish session | 1.1, 1.2 |
| `GlobalShell` | Global Shell | Top bar (brand), left nav, user menu, environment badge | 1.2, 1.3 |
| `WorkspaceHome` | Workspace Home | Start/resume request; session summary card | 9.1, 3.4, 3.7 |
| `CreateRequestForm` | Create Delivery Request | Project + repeatable role requirements; derived window/squad size; validation | 3.1–3.9 |
| `ScoringConfigPanel` | Squad Builder Workspace | Five weight controls (sum-to-100), hard/soft toggle, read-only urgency/duration | 8.1–8.7 |
| `RoleShortlistSection` / `CandidateCard` | Squad Builder Workspace | Ranked candidate cards, per-factor badges, select, coverage chip | 5, 6, 7.1, 7.5 |
| `ScoringDetailDisclosure` | Squad Builder Workspace | Expand/collapse full per-factor detail without losing the score | 6.6 |
| `SquadCoveragePanel` | Squad Builder Workspace | Per-role filled/required + gaps; selected members; remove | 7.5, 7.6 |
| `ExportModal` | Export Squad Summary | Copy-ready preview; copy to clipboard; gap warning | 9.3, 9.4, 9.5 |

The client never recomputes scores: it renders the shortlists, squad, and coverage returned
by the API, and re-fetches (via `PUT /scoring-config`) when weights or the toggle change
(Req 8.5).

## Data Models

### Seed and pool (Req 2)

```typescript
interface Employee {
  employeeId: string;          // emp_*
  name: string;
  roles: Role[];               // one or more; >=1 employee holds 2+ (Req 2.4)
  experienceLevel: Level;      // exactly one overall (Req 2.3)
  skills: { skill: string; proficiency: Level }[]; // one or more (Req 2.3, 2.7)
  employmentType: EmploymentType;
  averageCost: number;         // > 0, ZAR, display-only (Req 2.3, 3.6)
  location: string;            // single location/timezone
  bookings: Booking[];         // zero or more, non-overlapping (Req 2.5, 2.6)
  businessUnit: string;        // single, identical for all 30 (Req 2.2)
}

interface Booking { start: string; end: string; } // YYYY-MM-DD, start <= end, inclusive (Req 2.5)
```

Seed invariants enforced by the static dataset and asserted in tests:
- Exactly **30 employees**, all in **one** business unit (Req 2.2, 11.3).
- Every role drawn from the six-role catalogue; every skill from the skill catalogue; no free
  text (Req 2.7).
- For any employee, no two bookings share a calendar day (Req 2.6).
- Identical records with identical field values on every start (Req 2.1, 11.1).

### Catalogue (Req 2.7, 8.2)

```typescript
interface Catalog {
  roles: Role[];                                  // the six roles
  skills: string[];
  experienceLevels: ['Junior','Intermediate','Expert'];
  employmentTypes: EmploymentType[];              // Permanent, Contractor
  urgencyBands: ['Critical','High','Medium','Low'];
  durationBands: { band: 'Short'|'Medium'|'Long'; weeks: 4|12|26 }[];
  defaultWeights: Weights;                         // skillMatch 40, roleAlignment 20, experienceLevel 20, workload 10, employmentType 10
}

// Undirected role adjacency for half role-alignment credit (Appendix A.2)
const ROLE_ADJACENCY: Record<Role, Role[]> = {
  'Architect': ['Software Engineer'],
  'Software Engineer': ['Architect', 'Quality Engineer', 'UIX Designer'],
  'Quality Engineer': ['Software Engineer', 'Business Analyst'],
  'UIX Designer': ['Software Engineer', 'Business Analyst'],
  'Business Analyst': ['Delivery Manager', 'Quality Engineer', 'UIX Designer'],
  'Delivery Manager': ['Business Analyst'],
};
```

### Session and request (Req 1, 3, 8, 9)

```typescript
interface Session {
  sessionId: string;           // sess_*
  user: { employeeId: string; name: string; roles: Role[]; businessUnit: string };
  createdAt: string;           // ISO 8601
  requests: Map<string, DeliveryRequest>; // isolated per session (Req 1.3)
}

type Urgency = 'Critical' | 'High' | 'Medium' | 'Low';
type DurationBand = 'Short' | 'Medium' | 'Long';

interface RoleRequirement {
  id: string;                  // rr_*
  role: Role;
  quantity: number;            // integer >= 1 (Req 3.6)
  requiredSkills: { skill: string; proficiency: Level }[]; // >=1 (Req 3.6)
  experienceLevel: Level;
  employmentType: EmploymentType;
  cost?: number | null;        // display-only ZAR, ignored by scoring (Req 3.6)
}

interface ProjectWindow { start: string; end: string; } // end = start + weeks*7 days (Req 3.4)

interface ScoringConfig {
  weights: Weights;            // sum to 100 (Req 8.3)
  skillMode: SkillMode;        // default 'hard' (Req 8.4)
}

interface DeliveryRequest {
  id: string;                  // req_*
  title: string; description: string;
  urgency: Urgency;
  startDate: string;           // YYYY-MM-DD
  durationBand: DurationBand;
  projectWindow: ProjectWindow;// derived (Req 3.4)
  urgencyDate: string;         // = startDate (Req 3.2)
  squadSize: number;           // derived = Σ quantity (Req 3.7)
  roleRequirements: RoleRequirement[]; // >=1 (Req 3.5)
  scoringConfig: ScoringConfig;        // defaults on create (Req 8.2)
  squad: Squad;
  createdBy: { employeeId: string; name: string };
  createdAt: string;
}
```

### Squad and coverage (Req 7, 9)

```typescript
interface SquadMember {
  employeeId: string; name: string;
  roleRequirementId: string;   // the single role slot they fill (Req 7.3)
  role: Role;
  matchScore: number;
  matchedSkills: string[];
  experienceLevel: Level;
  cost: number;                // display-only
}

interface Coverage {
  filled: number; required: number;            // overall
  byRole: { roleRequirementId: string; role: Role; filled: number; required: number; gap: number }[]; // Req 7.5
}

interface Squad { members: SquadMember[]; coverage: Coverage; }
```

### Derivations

- **Project window** (Req 3.4): `end = startDate + (durationWeeks × 7) days`, where
  `durationWeeks` is `4 | 12 | 26`. Window is inclusive of both endpoints for overlap checks
  (Req 4.1). Example from `api-spec.md`: `2026-07-01` + `Medium` (12w) → `2026-09-23`.
- **Urgency date** (Req 3.2): equals `startDate`.
- **Squad size** (Req 3.7): `Σ roleRequirements[i].quantity`; never captured directly.
- **Coverage gap** (Req 7.5): per role `gap = max(0, required − filled)`.

### Identifiers

Opaque prefixed strings (Req, `api-spec.md`): `sess_*` (session), `emp_*` (employee),
`req_*` (request), `rr_*` (role requirement). Generated server-side; clients treat them as
opaque.
