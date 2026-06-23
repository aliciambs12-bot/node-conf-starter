# API Specification — Squad Builder

REST API for the **Rapid Assembly of Cross-Functional Delivery Squads ("Squad Builder")**
prototype.

**Sources of truth**

- Feature behaviour: `.kiro/specs/squad-builder/requirements.md` (EARS acceptance criteria, Appendix A).
- Verification: `.kiro/specs/squad-builder/test-cases.md` (`TC-NNN`).
- UI flows that consume these endpoints: `.kiro/specs/squad-builder/ui-spec.md`.
- Stack & standards: `.kiro/steering/Coding Standards.md` (TypeScript strict · Node + Express · npm workspaces).

---

## Conventions

These apply to every endpoint below and match the existing server scaffolding
(`server/src/index.ts`, `server/src/middleware/errorHandler.ts`).

- **Base URL:** all routes are mounted under `/api` (e.g. `http://localhost:3001/api`).
- **Content type:** requests and responses are `application/json; charset=utf-8`.
- **Money:** numeric ZAR amounts (e.g. `12500.00`). Cost is **display-only** and never affects eligibility or scoring (Req 3.6, TC-018). The client formats it as `R 12,500.00` (TC-076).
- **Dates:** calendar dates use ISO `YYYY-MM-DD` (e.g. `2026-07-01`); timestamps use full ISO 8601 with offset (e.g. `2026-06-23T10:15:00Z`). The client renders dates as `DD MMM YYYY` (TC-076).
- **Identifiers:** prefixed opaque strings — `sess_*` (session), `emp_*` (employee), `req_*` (request), `rr_*` (role requirement).
- **Scores:** integer or one-decimal percentages in the range `0`–`100`.
- **Authentication:** simulated SSO (Req 1). `POST /api/auth/session` establishes a session and returns a `sessionId`; send it on every protected call as `Authorization: Bearer <sessionId>`. Sessions are independent and concurrent (Req 1.3). Protected endpoints return `401` when the session is missing or unknown (Req 1.5, TC-004).
- **Security note:** this is a *simulated* identity for a mock-data prototype only — it is not a real access control and must not be treated as production authentication (Req 1.4, 11.5). No real identity/HR/calendar/enterprise system is contacted.
- **Persistence:** requests and squads live for the session only; cross-restart persistence is not required (Req 9.1, 9.2).

### Error response envelope

All errors use the shared envelope produced by `errorHandler.ts`:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Project start date is required.",
    "status": 400,
    "timestamp": "2026-06-23T10:15:00Z"
  }
}
```

| `code` | `status` | Meaning |
| --- | --- | --- |
| `VALIDATION_ERROR` | 400 | Malformed body, missing mandatory field, or invalid enum/value |
| `UNAUTHENTICATED` | 401 | No valid session on a protected route |
| `NOT_FOUND` | 404 | Unknown request, role requirement, employee, or session |
| `ALREADY_ASSIGNED` | 409 | The person already occupies a role in this request |
| `NOT_ELIGIBLE` | 422 | Candidate is not in the role's qualifying shortlist |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

### Enumerations (catalogue-driven, Req 2.7)

- **Role:** `Business Analyst` · `Architect` · `Software Engineer` · `Quality Engineer` · `UIX Designer` · `Delivery Manager`
- **Urgency band:** `Critical` · `High` · `Medium` · `Low`
- **Duration band:** `Short` (4 weeks) · `Medium` (12 weeks) · `Long` (26 weeks)
- **Experience / proficiency level:** `Junior` (1) · `Intermediate` (2) · `Expert` (3)
- **Employment type:** `Permanent` · `Contractor` (from the catalogue)
- **Skill mode:** `hard` · `soft`
- **Scoring factors:** `skillMatch` · `roleAlignment` · `experienceLevel` · `workload` · `employmentType`

---

## GET /api/auth/identities
List the mock pool identities a user can sign in as on the simulated SSO screen. Public (no session required). (Req 1.1, TC-001)

**Request body:**
- _none_

**Success response (200):**
- identities — array of selectable identities
- identities[].employeeId — unique employee identifier
- identities[].name — display name
- identities[].roles — array of role names held by this person
- identities[].businessUnit — single business unit label (Req 2.2)

**Error responses:**
- 500 — seed/talent pool failed to load

**Example:**
Request: `GET /api/auth/identities`
Response:
```json
{
  "identities": [
    { "employeeId": "emp_017", "name": "Thandi Nkosi", "roles": ["Delivery Manager"], "businessUnit": "Group Technology" },
    { "employeeId": "emp_004", "name": "Sipho Dlamini", "roles": ["Software Engineer", "Quality Engineer"], "businessUnit": "Group Technology" }
  ]
}
```

---

## POST /api/auth/session
Establish a session by assuming a chosen pool identity (simulated sign-in). Public. (Req 1.2, TC-002, TC-003)

**Request body:**
- employeeId (string, required) — the pool identity to sign in as; must exist in the talent pool

**Success response (201):**
- sessionId — bearer token to send on subsequent protected calls
- user — the signed-in identity ( `employeeId`, `name`, `roles`, `businessUnit` )
- createdAt — ISO timestamp the session was established

**Error responses:**
- 400 — `employeeId` missing or malformed
- 404 — `employeeId` does not match any pool identity

**Example:**
Request: `{ "employeeId": "emp_017" }`
Response:
```json
{
  "sessionId": "sess_9f3a2c",
  "user": { "employeeId": "emp_017", "name": "Thandi Nkosi", "roles": ["Delivery Manager"], "businessUnit": "Group Technology" },
  "createdAt": "2026-06-23T10:15:00Z"
}
```

---

## GET /api/auth/session
Return the identity attached to the current session. Used to render the user menu and guard protected routes. (Req 1.2, TC-004)

**Request body:**
- _none_ (send `Authorization: Bearer <sessionId>`)

**Success response (200):**
- user — the signed-in identity ( `employeeId`, `name`, `roles`, `businessUnit` )
- createdAt — ISO timestamp the session was established

**Error responses:**
- 401 — no valid session

**Example:**
Request: `GET /api/auth/session` with header `Authorization: Bearer sess_9f3a2c`
Response:
```json
{
  "user": { "employeeId": "emp_017", "name": "Thandi Nkosi", "roles": ["Delivery Manager"], "businessUnit": "Group Technology" },
  "createdAt": "2026-06-23T10:15:00Z"
}
```

---

## DELETE /api/auth/session
Sign out and clear the current session. (UI: explicit Sign out)

**Request body:**
- _none_ (send `Authorization: Bearer <sessionId>`)

**Success response (204):**
- _no body_

**Error responses:**
- 401 — no valid session

**Example:**
Request: `DELETE /api/auth/session` with header `Authorization: Bearer sess_9f3a2c`
Response: `204 No Content`

---

## GET /api/catalog
Return the reference catalogues that drive the capture form's selects (no free text, Req 2.7, TC-012). Protected.

**Request body:**
- _none_

**Success response (200):**
- roles — array of the six role names
- skills — array of catalogue skill names
- experienceLevels — ordered array `["Junior","Intermediate","Expert"]`
- employmentTypes — array of employment types
- urgencyBands — array `["Critical","High","Medium","Low"]`
- durationBands — array of `{ band, weeks }` (Short/4, Medium/12, Long/26)
- defaultWeights — the default scoring weights (Req 8.2)

**Error responses:**
- 401 — not authenticated

**Example:**
Request: `GET /api/catalog`
Response:
```json
{
  "roles": ["Business Analyst","Architect","Software Engineer","Quality Engineer","UIX Designer","Delivery Manager"],
  "skills": ["React","TypeScript","SQL","Node.js","Test Automation","Figma","Stakeholder Management"],
  "experienceLevels": ["Junior","Intermediate","Expert"],
  "employmentTypes": ["Permanent","Contractor"],
  "urgencyBands": ["Critical","High","Medium","Low"],
  "durationBands": [{ "band": "Short", "weeks": 4 }, { "band": "Medium", "weeks": 12 }, { "band": "Long", "weeks": 26 }],
  "defaultWeights": { "skillMatch": 40, "roleAlignment": 20, "experienceLevel": 20, "workload": 10, "employmentType": 10 }
}
```

---

## POST /api/requests
Create a delivery request with project-level details and one or more per-role requirements. Derives the project window and squad size, and seeds the default scoring config. Protected. (Req 3, Req 8.2)

**Request body:**
- title (string, required) — project title
- description (string, required) — project description
- urgency (string, required) — one of the urgency bands
- startDate (string `YYYY-MM-DD`, required) — project start date; the urgency date equals this (Req 3.2)
- durationBand (string, required) — `Short` | `Medium` | `Long` (Req 3.4)
- roleRequirements (array, required, min 1) — per-role requirements (Req 3.5)
  - roleRequirements[].role (string, required) — one of the six roles
  - roleRequirements[].quantity (integer ≥ 1, required) — resources needed for this role
  - roleRequirements[].requiredSkills (array, required, min 1) — `{ skill, proficiency }` from the catalogue
  - roleRequirements[].experienceLevel (string, required) — required overall level
  - roleRequirements[].employmentType (string, required) — required employment type
  - roleRequirements[].cost (number, optional) — display-only ZAR; ignored by scoring (Req 3.6)

**Success response (201):**
- id — request identifier
- title, description, urgency, startDate, durationBand — as submitted
- projectWindow — `{ start, end }` derived from start date + band length (Req 3.4)
- urgencyDate — equals `startDate` (Req 3.2)
- squadSize — derived sum of `quantity` across role requirements (Req 3.7)
- roleRequirements — submitted requirements, each with an assigned `id` (`rr_*`)
- scoringConfig — `{ weights, skillMode }` initialised to defaults and `hard` (Req 8.2, 8.4)
- createdBy — `{ employeeId, name }` of the signed-in lead
- createdAt — ISO timestamp

**Error responses:**
- 400 — a mandatory project- or role-level field is missing, or an enum/value is invalid (the `message` names the field) (Req 3.8, TC-019b, TC-019c)
- 401 — not authenticated (Req 1.5)

**Example:**
Request:
```json
{
  "title": "Real-time payments dashboard",
  "description": "Build an operational dashboard for the new payments rail.",
  "urgency": "High",
  "startDate": "2026-07-01",
  "durationBand": "Medium",
  "roleRequirements": [
    {
      "role": "Software Engineer",
      "quantity": 2,
      "requiredSkills": [
        { "skill": "React", "proficiency": "Intermediate" },
        { "skill": "TypeScript", "proficiency": "Intermediate" }
      ],
      "experienceLevel": "Intermediate",
      "employmentType": "Permanent",
      "cost": 12500.00
    },
    {
      "role": "Architect",
      "quantity": 1,
      "requiredSkills": [{ "skill": "Node.js", "proficiency": "Expert" }],
      "experienceLevel": "Expert",
      "employmentType": "Permanent"
    }
  ]
}
```
Response:
```json
{
  "id": "req_abc123",
  "title": "Real-time payments dashboard",
  "description": "Build an operational dashboard for the new payments rail.",
  "urgency": "High",
  "startDate": "2026-07-01",
  "durationBand": "Medium",
  "projectWindow": { "start": "2026-07-01", "end": "2026-09-23" },
  "urgencyDate": "2026-07-01",
  "squadSize": 3,
  "roleRequirements": [
    { "id": "rr_se", "role": "Software Engineer", "quantity": 2, "requiredSkills": [{ "skill": "React", "proficiency": "Intermediate" }, { "skill": "TypeScript", "proficiency": "Intermediate" }], "experienceLevel": "Intermediate", "employmentType": "Permanent", "cost": 12500.00 },
    { "id": "rr_arch", "role": "Architect", "quantity": 1, "requiredSkills": [{ "skill": "Node.js", "proficiency": "Expert" }], "experienceLevel": "Expert", "employmentType": "Permanent", "cost": null }
  ],
  "scoringConfig": { "weights": { "skillMatch": 40, "roleAlignment": 20, "experienceLevel": 20, "workload": 10, "employmentType": 10 }, "skillMode": "hard" },
  "createdBy": { "employeeId": "emp_017", "name": "Thandi Nkosi" },
  "createdAt": "2026-06-23T10:16:00Z"
}
```

---

## GET /api/requests/{requestId}
Retrieve a request with its derived fields, current scoring config, and squad selections. Used to resume the in-session request from Home. Protected. (Req 9.1, TC-054)

**Request body:**
- _none_

**Success response (200):**
- The full request object (same shape as `POST /api/requests`), plus:
- squad — `{ members, coverage }` reflecting current selections (see `GET .../squad`)

**Error responses:**
- 401 — not authenticated
- 404 — no request with this id in the session

**Example:**
Request: `GET /api/requests/req_abc123`
Response: _request object as above, with a `squad` block (see `GET /api/requests/{requestId}/squad`)._

---

## GET /api/requests/{requestId}/shortlists
Return the ranked, explainable shortlists per role requirement, computed from the request's current scoring config. Applies the hard availability gate first (Req 4), then weighted scoring (Req 5), and returns up to 5 qualifying candidates per role (Req 6). Protected.

**Request body:**
- _none_

**Success response (200):**
- requestId — the request these shortlists belong to
- scoringConfig — the `{ weights, skillMode }` used to produce them
- shortlists — array, one entry per role requirement
  - shortlists[].roleRequirementId — `rr_*`
  - shortlists[].role — role name
  - shortlists[].required — slots required (the requirement's `quantity`)
  - shortlists[].filled — slots currently filled by selections
  - shortlists[].message — note when fewer than 5 or none qualify, else `null` (Req 6.2, 6.3, TC-037, TC-038)
  - shortlists[].candidates — up to 5, ranked descending by `matchScore` with tie-breaks applied (Req 5.12, 5.13)
    - candidate.employeeId, candidate.name
    - candidate.experienceLevel — overall level
    - candidate.matchScore — final weighted percentage (Req 5.3)
    - candidate.matchedSkills — array of `{ skill, requiredProficiency, candidateProficiency, met }`
    - candidate.cost — display-only ZAR
    - candidate.selected — `true` if already chosen for this role
    - candidate.selectable — `false` if already assigned to another role in this request (Req 7.3, 7.4)
    - candidate.factors — per-factor breakdown (Req 6.5):
      - factors.skillMatch — `{ score, matched, required }`
      - factors.roleAlignment — `{ score, type: "exact" | "adjacent" | "none" }`
      - factors.experienceLevel — `{ score, candidateLevel, requiredLevel }`
      - factors.employmentType — `{ score, match }`
      - factors.workload — `{ score, bookedPercent }` over the 13-week horizon (Req 5.10)

**Error responses:**
- 401 — not authenticated
- 404 — unknown request

**Example:**
Request: `GET /api/requests/req_abc123/shortlists`
Response:
```json
{
  "requestId": "req_abc123",
  "scoringConfig": { "weights": { "skillMatch": 40, "roleAlignment": 20, "experienceLevel": 20, "workload": 10, "employmentType": 10 }, "skillMode": "hard" },
  "shortlists": [
    {
      "roleRequirementId": "rr_se",
      "role": "Software Engineer",
      "required": 2,
      "filled": 0,
      "message": null,
      "candidates": [
        {
          "employeeId": "emp_004",
          "name": "Sipho Dlamini",
          "experienceLevel": "Expert",
          "matchScore": 92,
          "matchedSkills": [
            { "skill": "React", "requiredProficiency": "Intermediate", "candidateProficiency": "Expert", "met": true },
            { "skill": "TypeScript", "requiredProficiency": "Intermediate", "candidateProficiency": "Intermediate", "met": true }
          ],
          "cost": 12500.00,
          "selected": false,
          "selectable": true,
          "factors": {
            "skillMatch": { "score": 100, "matched": 2, "required": 2 },
            "roleAlignment": { "score": 100, "type": "exact" },
            "experienceLevel": { "score": 100, "candidateLevel": "Expert", "requiredLevel": "Intermediate" },
            "employmentType": { "score": 100, "match": true },
            "workload": { "score": 85, "bookedPercent": 15 }
          }
        }
      ]
    },
    {
      "roleRequirementId": "rr_arch",
      "role": "Architect",
      "required": 1,
      "filled": 0,
      "message": "No qualifying candidates were found for this role.",
      "candidates": []
    }
  ]
}
```

---

## PUT /api/requests/{requestId}/scoring-config
Update the scoring weights and/or the hard/soft skill toggle, then re-score and re-rank. The weights must sum to 100. The availability gate is unaffected by config (Req 4.4). Returns the updated config together with freshly ranked shortlists so the workspace can re-render in one round trip. Protected. (Req 8, TC-048–TC-052)

**Request body:**
- weights (object, required) — all five factors, each a non-negative integer; must sum to 100 (Req 8.1, 8.3)
  - weights.skillMatch (number, required)
  - weights.roleAlignment (number, required)
  - weights.experienceLevel (number, required)
  - weights.workload (number, required)
  - weights.employmentType (number, required)
- skillMode (string, required) — `hard` or `soft`; affects skill matching only (Req 8.4)

**Success response (200):**
- scoringConfig — the applied `{ weights, skillMode }`
- shortlists — re-scored, re-ranked shortlists (same shape as `GET .../shortlists`) (Req 8.5)

**Error responses:**
- 400 — weights do not sum to 100, a weight is missing/negative, or `skillMode` is invalid (TC-050)
- 401 — not authenticated
- 404 — unknown request

**Example:**
Request:
```json
{
  "weights": { "skillMatch": 50, "roleAlignment": 20, "experienceLevel": 15, "workload": 10, "employmentType": 5 },
  "skillMode": "soft"
}
```
Response:
```json
{
  "scoringConfig": { "weights": { "skillMatch": 50, "roleAlignment": 20, "experienceLevel": 15, "workload": 10, "employmentType": 5 }, "skillMode": "soft" },
  "shortlists": [ { "roleRequirementId": "rr_se", "role": "Software Engineer", "required": 2, "filled": 0, "message": null, "candidates": [ "...re-ranked..." ] } ]
}
```

Validation failure example (`400`):
```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Scoring weights must sum to 100 (received 95).", "status": 400, "timestamp": "2026-06-23T10:20:00Z" } }
```

---

## GET /api/requests/{requestId}/squad
Return the assembled squad and coverage for the request. Selection has no capacity impact and there are no over-allocation warnings (Req 7.2, 7.6). Protected. (Req 7.5)

**Request body:**
- _none_

**Success response (200):**
- requestId — the request
- members — array of selected people
  - members[].employeeId, members[].name
  - members[].roleRequirementId — the role slot they fill
  - members[].role — role name
  - members[].matchScore — their score for that role
  - members[].matchedSkills — array of matched skills
  - members[].experienceLevel — overall level
  - members[].cost — display-only ZAR
- coverage — overall and per-role coverage
  - coverage.filled — total slots filled
  - coverage.required — total slots required (squad size)
  - coverage.byRole — array of `{ roleRequirementId, role, filled, required, gap }` (Req 7.5)

**Error responses:**
- 401 — not authenticated
- 404 — unknown request

**Example:**
Request: `GET /api/requests/req_abc123/squad`
Response:
```json
{
  "requestId": "req_abc123",
  "members": [
    { "employeeId": "emp_004", "name": "Sipho Dlamini", "roleRequirementId": "rr_se", "role": "Software Engineer", "matchScore": 92, "matchedSkills": ["React","TypeScript"], "experienceLevel": "Expert", "cost": 12500.00 }
  ],
  "coverage": {
    "filled": 1,
    "required": 3,
    "byRole": [
      { "roleRequirementId": "rr_se", "role": "Software Engineer", "filled": 1, "required": 2, "gap": 1 },
      { "roleRequirementId": "rr_arch", "role": "Architect", "filled": 0, "required": 1, "gap": 1 }
    ]
  }
}
```

---

## POST /api/requests/{requestId}/squad/members
Select a qualifying candidate into a role slot. Enforces one role per person within the request (Req 7.3, 7.4). Selection does not change availability or workload (Req 7.2). Returns the updated squad and coverage. Protected. (Req 7.1, TC-042, TC-044, TC-045)

**Request body:**
- employeeId (string, required) — the candidate to select
- roleRequirementId (string, required) — the role slot to fill; the candidate must appear in that role's qualifying shortlist

**Success response (201):**
- member — the newly selected member (`employeeId`, `name`, `roleRequirementId`, `role`, `matchScore`)
- squad — the updated `{ members, coverage }` (same shape as `GET .../squad`)

**Error responses:**
- 400 — `employeeId` or `roleRequirementId` missing/malformed
- 401 — not authenticated
- 404 — unknown request, role requirement, or employee
- 409 — `ALREADY_ASSIGNED`: the person already fills another role in this request; the `message` names that role (Req 7.4, TC-045)
- 422 — `NOT_ELIGIBLE`: the candidate is not in this role's qualifying shortlist (excluded by the availability gate or hard skill mode)

**Example:**
Request: `{ "employeeId": "emp_004", "roleRequirementId": "rr_se" }`
Response:
```json
{
  "member": { "employeeId": "emp_004", "name": "Sipho Dlamini", "roleRequirementId": "rr_se", "role": "Software Engineer", "matchScore": 92 },
  "squad": {
    "members": [ { "employeeId": "emp_004", "name": "Sipho Dlamini", "roleRequirementId": "rr_se", "role": "Software Engineer", "matchScore": 92, "matchedSkills": ["React","TypeScript"], "experienceLevel": "Expert", "cost": 12500.00 } ],
    "coverage": { "filled": 1, "required": 3, "byRole": [ { "roleRequirementId": "rr_se", "role": "Software Engineer", "filled": 1, "required": 2, "gap": 1 }, { "roleRequirementId": "rr_arch", "role": "Architect", "filled": 0, "required": 1, "gap": 1 } ] }
  }
}
```

Conflict example (`409`):
```json
{ "error": { "code": "ALREADY_ASSIGNED", "message": "Sipho Dlamini is already assigned to Software Engineer in this request.", "status": 409, "timestamp": "2026-06-23T10:25:00Z" } }
```

---

## DELETE /api/requests/{requestId}/squad/members/{employeeId}
Remove a member from the squad, freeing their slot. Coverage updates; no over-allocation warnings are produced (Req 7.6). Protected. (TC-047)

**Request body:**
- _none_

**Success response (200):**
- squad — the updated `{ members, coverage }` after removal

**Error responses:**
- 401 — not authenticated
- 404 — unknown request, or the employee is not a member of this squad

**Example:**
Request: `DELETE /api/requests/req_abc123/squad/members/emp_004`
Response:
```json
{
  "squad": {
    "members": [],
    "coverage": { "filled": 0, "required": 3, "byRole": [ { "roleRequirementId": "rr_se", "role": "Software Engineer", "filled": 0, "required": 2, "gap": 2 }, { "roleRequirementId": "rr_arch", "role": "Architect", "filled": 0, "required": 1, "gap": 1 } ] }
  }
}
```

---

## GET /api/requests/{requestId}/export
Produce a copy-ready summary of the assembled squad for sharing. Includes project context, per-role selections, and a coverage line (Req 9.3, TC-056). Protected.

**Request body:**
- _none_

**Success response (200):**
- summary — a preformatted, copy-ready text block (the client copies this verbatim)
- project — `{ title, projectWindow, urgency }`
- roles — array of `{ role, required, filled, members }`, where each member has `name`, `matchScore`, `matchedSkills`, `experienceLevel`, and `cost` (display-only)
- coverage — `{ filled, required, byRole }`
- hasGaps — `true` when any role is not fully covered (drives the non-blocking warning banner in the UI)

**Error responses:**
- 400 — no candidates selected yet (nothing to export)
- 401 — not authenticated
- 404 — unknown request

**Example:**
Request: `GET /api/requests/req_abc123/export`
Response:
```json
{
  "summary": "Squad — Real-time payments dashboard\nDates: 01 Jul 2026 → 23 Sep 2026  |  Urgency: High\n\nSoftware Engineer (1/2)\n- Sipho Dlamini — 92% — React, TypeScript — Expert — R 12,500.00\n\nArchitect (0/1)\n- (no selection)\n\nCoverage: 1/3 slots filled",
  "project": { "title": "Real-time payments dashboard", "projectWindow": { "start": "2026-07-01", "end": "2026-09-23" }, "urgency": "High" },
  "roles": [
    { "role": "Software Engineer", "required": 2, "filled": 1, "members": [ { "name": "Sipho Dlamini", "matchScore": 92, "matchedSkills": ["React","TypeScript"], "experienceLevel": "Expert", "cost": 12500.00 } ] },
    { "role": "Architect", "required": 1, "filled": 0, "members": [] }
  ],
  "coverage": { "filled": 1, "required": 3, "byRole": [ { "role": "Software Engineer", "filled": 1, "required": 2, "gap": 1 }, { "role": "Architect", "filled": 0, "required": 1, "gap": 1 } ] },
  "hasGaps": true
}
```

---

## Endpoint summary

| Method & path | Purpose | Auth | Requirements |
| --- | --- | --- | --- |
| `GET /api/auth/identities` | List pool identities for sign-in | Public | 1.1 |
| `POST /api/auth/session` | Simulated sign-in | Public | 1.2, 1.3 |
| `GET /api/auth/session` | Current session identity | Session | 1.2 |
| `DELETE /api/auth/session` | Sign out | Session | 1.2 |
| `GET /api/catalog` | Reference catalogues + default weights | Session | 2.7, 8.2 |
| `POST /api/requests` | Capture a delivery need | Session | 3, 8.2 |
| `GET /api/requests/{id}` | Resume a request | Session | 9.1 |
| `GET /api/requests/{id}/shortlists` | Ranked, explainable shortlists | Session | 4, 5, 6 |
| `PUT /api/requests/{id}/scoring-config` | Tune weights/toggle, re-score | Session | 8 |
| `GET /api/requests/{id}/squad` | Squad + coverage | Session | 7.5 |
| `POST /api/requests/{id}/squad/members` | Select a candidate | Session | 7.1, 7.3, 7.4 |
| `DELETE /api/requests/{id}/squad/members/{employeeId}` | Remove a member | Session | 7.6 |
| `GET /api/requests/{id}/export` | Copy-ready summary | Session | 9.3 |

> The existing starter endpoints `GET /api/health`, `GET /api/info`, and `POST /api/echo`
> (in `server/src/routes/api.ts`) are scaffolding and are not part of the Squad Builder
> feature surface.
