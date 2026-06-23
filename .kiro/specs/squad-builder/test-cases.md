# Test Cases — Squad Builder

Test Architect specification for the **Rapid Assembly of Cross-Functional Delivery Squads ("Squad Builder")** prototype.

Source of truth: `.kiro/specs/squad-builder/requirements.md` (EARS acceptance criteria, Appendix A reference data) and `.kiro/steering/UI-UX-Design-Guidelines.md` (frontend behaviour, accessibility, banking UX).

## How to read these test cases

- Each case follows **GIVEN** (precondition) / **WHEN** (action) / **THEN** (expected outcome) / **AND** (additional assertions).
- Test IDs are stable: `TC-NNN`. The **Traceability** section maps each case back to the requirement / acceptance criterion (e.g. `4.1`) it verifies.
- Reference data used throughout (from Appendix A):
  - Proficiency / experience scale: Junior = 1, Intermediate = 2, Expert = 3.
  - Default weights: skill match 40, role alignment 20, experience level 20, workload 10, employment type 10.
  - Duration bands: Short = 4 weeks, Medium = 12 weeks, Long = 26 weeks. Project window = start date → start date + band length.
  - Workload horizon = 13 weeks from project start.
  - Role adjacency (undirected): Architect↔Software Engineer; Software Engineer↔Quality Engineer; Software Engineer↔UIX Designer; Business Analyst↔Delivery Manager; Business Analyst↔Quality Engineer; Business Analyst↔UIX Designer.

---

## 1. Authentication and user context (simulated SSO)

## TC-001: Simulated SSO sign-in offers a pool identity
- GIVEN an unauthenticated user opens the application
- WHEN the sign-in screen is presented
- THEN the system offers a simulated SSO that lets the user assume the identity of a person drawn from the 30-person mock pool
- AND no real identity provider is contacted

## TC-002: Successful sign-in establishes an attributed session
- GIVEN an unauthenticated user on the simulated SSO screen
- WHEN they complete sign-in as "Thandi Nkosi" (a mock pool user)
- THEN the system establishes a session attributed to Thandi Nkosi
- AND her identity is displayed in the interface chrome (e.g. user menu)

## TC-003: Concurrent independent sessions
- GIVEN user A is signed in as "Thandi Nkosi" in one session
- WHEN user B signs in as "Sipho Dlamini" in a separate, independent session
- THEN both sessions remain active and attributed to their respective users
- AND actions taken in one session do not appear under the other user's identity

## TC-004: Unauthenticated access to capture and shortlists is blocked
- GIVEN a user who has not completed simulated sign-in
- WHEN they attempt to capture a request or view shortlists (e.g. by navigating directly to those routes)
- THEN the system prevents access and routes them to sign-in
- AND no request capture form or shortlist data is rendered

## TC-005: No real enterprise integration
- GIVEN the application is running
- WHEN authentication and data loading occur
- THEN the system does not call any real identity, HR, calendar, or enterprise platform
- AND all identity data originates from the mock pool only

---

## 2. Talent pool and mock data

## TC-006: Deterministic seed load
- GIVEN the application is started from a clean state
- WHEN employee, skill, role, and booking data is loaded
- THEN all data is read from the static seed file
- AND two consecutive runs produce an identical dataset (same employees, skills, bookings)

## TC-007: Pool size and single business unit
- GIVEN the seed data is loaded
- WHEN the talent pool is inspected
- THEN exactly 30 employees are present
- AND all 30 belong to a single business unit

## TC-008: Employee record completeness
- GIVEN the seed data is loaded
- WHEN any employee record is read
- THEN it contains name, one or more roles, an overall experience level (Junior/Intermediate/Expert), a set of skills each with a proficiency, an employment type, an average cost, and a location/timezone
- AND it contains zero or more bookings

## TC-009: An employee may hold multiple roles
- GIVEN the seed data is loaded
- WHEN at least one employee is configured with more than one role (e.g. Software Engineer and Quality Engineer)
- THEN the system represents and exposes all of that employee's roles
- AND the employee is eligible to appear under any of their roles' requirements

## TC-010: Bookings are date ranges treated as 100% committed
- GIVEN an employee with a booking spanning a date range
- WHEN availability is evaluated for any date inside that range
- THEN the employee is treated as 100% committed for the full duration of the booking
- AND no partial capacity value is stored for the booking

## TC-011: No overlapping bookings in seed data
- GIVEN the seed data is loaded
- WHEN every employee's bookings are inspected
- THEN no employee has two bookings whose date ranges overlap
- AND this is consistent with binary, full-capacity allocation

## TC-012: Skills and roles drawn from a catalogue
- GIVEN the seed data is loaded
- WHEN employee skills and roles are read
- THEN every skill and role value matches an entry in the defined catalogue
- AND no free-text skill or role values are present

---

## 3. Capturing a delivery need

## TC-013: Mandatory project-level fields captured
- GIVEN a delivery lead is authenticated and starts a new request
- WHEN they complete project title, project description, urgency band, project start date, and duration band
- THEN the system accepts these as the mandatory project-level fields
- AND the request can proceed to role requirements

## TC-014: Urgency date equals project start date
- GIVEN a request with urgency band "High" and project start date 01 Jul 2026
- WHEN the urgency date is derived
- THEN the urgency date equals the project start date (01 Jul 2026)
- AND urgency is represented as band + start date

## TC-015: Urgency band options
- GIVEN a delivery lead capturing a request
- WHEN the urgency field is presented
- THEN the available bands are exactly Critical, High, Medium, and Low
- AND no other urgency value can be selected

## TC-016: Duration band derives the project window
- GIVEN a request with project start date 01 Jul 2026 and duration band "Medium"
- WHEN the project window is derived
- THEN the window is 01 Jul 2026 through 01 Jul 2026 + 12 weeks
- AND selecting "Short" yields 4 weeks and "Long" yields 26 weeks from the same start date

## TC-017: A request supports one or more role requirements
- GIVEN a delivery lead capturing a request
- WHEN they add role requirements
- THEN the system allows one role requirement and also allows multiple role requirements in the same request
- AND each role requirement is captured independently

## TC-018: Role requirement mandatory fields
- GIVEN a delivery lead adding a role requirement
- WHEN they specify the role, the number of resources required, the required skills each with a required proficiency, the required experience level, and the required employment type
- THEN the system accepts the role requirement
- AND the cost field is captured as display-only and does not affect eligibility or scoring

## TC-019: Squad size derived from resource counts
- GIVEN a request with role requirements needing 2 Software Engineers, 1 Architect, and 1 Quality Engineer
- WHEN the squad size is computed
- THEN it equals 4 (the sum of resource counts)
- AND squad size is never captured as a separate input field

## TC-019b: Reject submission when a project-level field is missing
- GIVEN a delivery lead has left the project start date blank
- WHEN they attempt to submit the request
- THEN the system prevents submission
- AND it indicates that project start date is required

## TC-019c: Reject submission when a role-level field is missing
- GIVEN a role requirement is missing its required experience level
- WHEN the delivery lead attempts to submit
- THEN the system prevents submission
- AND it indicates which role-level field is required

---

## 4. Availability eligibility gate

## TC-020: Eligible only when no booking overlaps the window
- GIVEN a candidate whose bookings do not intersect the project window 01 Jul 2026 → 29 Jul 2026 (Short)
- WHEN eligibility is evaluated for a role requirement
- THEN the candidate is included as eligible
- AND they may proceed to scoring

## TC-021: Excluded when committed for any part of the window
- GIVEN a candidate booked 20 Jul 2026 → 24 Jul 2026 and a project window of 01 Jul 2026 → 29 Jul 2026
- WHEN eligibility is evaluated
- THEN the candidate is excluded from this request's shortlists
- AND partial overlap (even one day) is sufficient to exclude

## TC-022: Availability is strictly binary
- GIVEN any candidate and any project window
- WHEN availability is evaluated
- THEN the result is either fully available (eligible) or not eligible
- AND no partial-allocation value is produced

## TC-023: Availability gate is a hard filter independent of toggle and weights
- GIVEN a candidate who overlaps the project window
- WHEN the skill toggle is set to soft AND the workload weight is set to 0
- THEN the candidate is still excluded by the availability gate
- AND no weight or toggle configuration can re-admit an unavailable candidate

---

## 5. Candidate scoring and ranking

## TC-024: Five weighted factors scored per role requirement
- GIVEN an eligible candidate for a role requirement
- WHEN scoring runs
- THEN the candidate is scored across skill match, role alignment, experience level, employment type, and workload
- AND availability is not one of the scored factors

## TC-025: Final score expressed as a percentage
- GIVEN an eligible candidate has been scored across all five factors with the configured weights
- WHEN the final score is produced
- THEN it is expressed as a percentage (0–100)
- AND the percentage reflects the weighted combination of the factor scores

## TC-026: Skill match meets-or-exceeds with capped bonus
- GIVEN a role requires React at Intermediate (2) and SQL at Intermediate (2)
- WHEN a candidate has React at Expert (3) and SQL at Intermediate (2)
- THEN each required skill receives full credit, React receives a small capped bonus for exceeding, and the score is averaged across the two required skills
- AND the exceed bonus does not exceed its defined cap

## TC-027: Hard skill mode excludes under-level or missing skills
- GIVEN the skill toggle is set to hard and a role requires React at Intermediate
- WHEN a candidate has React at Junior (below required) or lacks React entirely
- THEN the candidate is excluded from the shortlist
- AND they do not appear among qualifying candidates

## TC-028: Soft skill mode retains and penalises proportionally
- GIVEN the skill toggle is set to soft and a role requires React at Intermediate and SQL at Intermediate
- WHEN a candidate has React at Junior (one level below) and no SQL
- THEN the candidate is retained
- AND their skill match score is reduced proportionally for the under-level skill and the missing skill

## TC-029: Role alignment exact / adjacent / none
- GIVEN a role requirement for Software Engineer
- WHEN scoring an exact Software Engineer, an adjacent Architect, and an unrelated Delivery Manager
- THEN the Software Engineer receives full role-alignment credit, the Architect receives half credit (adjacency map), and the Delivery Manager receives zero
- AND adjacency is applied symmetrically per Appendix A.2

## TC-030: Experience level scoring tiers
- GIVEN a role requires experience level Expert (3)
- WHEN scoring an Expert, an Intermediate, and a Junior candidate
- THEN the Expert receives full credit, the Intermediate (one below) receives 50%, and the Junior (two below) receives 0
- AND a candidate exceeding the required level still receives full credit

## TC-031: Employment type scoring
- GIVEN a role requires employment type "Permanent"
- WHEN scoring a Permanent candidate and a Contractor candidate
- THEN the Permanent candidate receives full employment-type credit and the Contractor receives 0
- AND employment type contributes only via its configured weight

## TC-032: Workload score from 13-week horizon
- GIVEN a candidate booked for 13 of the 13 weeks following the project start date scores 0 on workload
- WHEN a second candidate is booked for none of the 13-week horizon
- THEN the unbooked candidate scores 100 on workload and a candidate booked for ~half the horizon scores ~50
- AND the workload score equals 100 minus the percentage of the 13-week horizon already booked

## TC-033: Weighted combination produces the final score
- GIVEN factor scores and the default weights (40/20/20/10/10)
- WHEN the final score is computed
- THEN it equals the weight-weighted sum of the five factor scores expressed as a percentage
- AND changing a weight changes the final score accordingly

## TC-034: Tie-break by workload then proficiency
- GIVEN two candidates with equal final scores
- WHEN ranking is applied
- THEN the candidate with the lower workload is ranked higher
- AND if still tied, the candidate with the higher relevant proficiency is ranked higher

## TC-035: Candidates ranked descending by final score
- GIVEN multiple eligible candidates for a role requirement
- WHEN the shortlist is ordered
- THEN candidates appear in descending order of final score
- AND tie-break rules are applied before the final ordering is presented

---

## 6. Shortlist output and explainability

## TC-036: Top 5 qualifying candidates per role
- GIVEN 8 candidates qualify for a role requirement
- WHEN the shortlist is presented
- THEN only the top 5 ranked candidates are shown for that role
- AND they appear in ranked order

## TC-037: Fewer than 5 qualifying candidates
- GIVEN only 3 candidates qualify for a role requirement
- WHEN the shortlist is presented
- THEN all 3 qualifying candidates are shown
- AND no placeholder or padding entries are added

## TC-038: No qualifying candidates
- GIVEN no candidate qualifies for a role requirement
- WHEN the shortlist is presented
- THEN the system clearly indicates that no qualifying candidates were found for that role
- AND no candidate rows are shown for it

## TC-039: Only qualifying candidates are listed
- GIVEN some candidates were excluded by the availability gate or hard skill mode
- WHEN the shortlist is presented
- THEN excluded or filtered-out candidates are not listed
- AND only qualifying candidates are visible

## TC-040: Per-factor breakdown displayed
- GIVEN a shortlisted candidate
- WHEN their entry is shown
- THEN it displays skill match (e.g. skills matched out of required), role alignment, experience level, employment type, and workload alongside the overall percentage
- AND the breakdown corresponds to the factors used to compute the final score

## TC-041: Scoring detail is inspectable and hideable
- GIVEN a shortlisted candidate with a detailed score breakdown
- WHEN the user toggles the detail view
- THEN the underlying scoring detail can be inspected
- AND the interface can hide that detail without losing the overall score

---

## 7. Squad selection and coverage

## TC-042: Select candidates into a proposed squad
- GIVEN ranked shortlists are displayed
- WHEN the delivery lead selects one or more candidates
- THEN the selected candidates are added to a proposed squad pick list
- AND the pick list reflects the current selections

## TC-043: Selection has no capacity impact
- GIVEN a candidate is selected into the proposed squad
- WHEN their availability and workload are re-checked
- THEN neither value is altered by the selection
- AND the candidate's eligibility for other role requirements is unchanged

## TC-044: One role per person within a request
- GIVEN a candidate appears in the shortlists for both Software Engineer and Quality Engineer in the same request
- WHEN the delivery lead selects them for Software Engineer
- THEN the candidate occupies exactly one role slot in the squad
- AND they remain available to be considered for, but not double-assigned within, the request

## TC-045: Prevent assigning the same person to a second role
- GIVEN a candidate is already selected for Software Engineer in the request
- WHEN the delivery lead tries to also select them for Quality Engineer
- THEN the system prevents the second selection
- AND it indicates the person is already assigned

## TC-046: Coverage shows filled vs required and highlights gaps
- GIVEN a request needs 2 Software Engineers and 1 Architect and the lead has selected 1 Software Engineer and 0 Architects
- WHEN the coverage view is shown
- THEN it displays Software Engineer 1/2 and Architect 0/1
- AND remaining gaps (1 Software Engineer, 1 Architect) are highlighted

## TC-047: No over-allocation warnings
- GIVEN selection has no capacity impact
- WHEN any number of candidates is selected
- THEN the system produces no over-allocation warnings
- AND coverage reporting remains limited to slots filled versus required

---

## 8. Configurability of the scoring rules

## TC-048: Adjust the five factor weights
- GIVEN the scoring configuration is open
- WHEN the delivery lead changes the weights of skill match, role alignment, experience level, employment type, and workload
- THEN the system accepts the adjusted weights
- AND the new weights are used for scoring

## TC-049: Default weights on initialisation
- GIVEN a fresh request with no manual weight changes
- WHEN the weights are inspected
- THEN they are skill match 40, role alignment 20, experience level 20, workload 10, employment type 10
- AND they sum to 100

## TC-050: Weights are constrained to sum to 100
- GIVEN the lead increases skill match to 60
- WHEN the configuration is validated
- THEN the system enforces that the five weights sum to 100 (e.g. by preventing an invalid total)
- AND a configuration whose weights do not sum to 100 cannot be applied

## TC-051: Hard/soft toggle affects skills only
- GIVEN the hard/soft toggle is changed
- WHEN scoring re-runs
- THEN only the skill-matching behaviour (exclusion vs proportional penalty) changes
- AND role alignment, experience, employment type, and workload scoring are unaffected by the toggle

## TC-052: Weight or toggle change re-scores and re-ranks
- GIVEN shortlists are currently displayed
- WHEN the lead changes any weight or flips the hard/soft toggle
- THEN the system re-scores all eligible candidates and re-ranks the shortlists
- AND the displayed order updates to reflect the new configuration

## TC-053: Urgency and duration surfaced but never auto-adjust weights
- GIVEN a request with urgency "Critical" and duration "Long"
- WHEN the scoring configuration is shown
- THEN urgency and duration are surfaced as context for manual weight adjustment
- AND the system does not automatically change any weight based on urgency or duration

---

## 9. Persistence and export of the squad

## TC-054: Squad persists for the session
- GIVEN a delivery lead has assembled a squad
- WHEN they navigate within the application during the same session
- THEN the assembled squad is retained
- AND returning to the squad view shows the previously selected members

## TC-055: No cross-restart persistence required
- GIVEN a squad assembled in a session
- WHEN the application is restarted
- THEN the system is not required to restore the prior squad
- AND in-session persistence only is acceptable behaviour

## TC-056: Export produces a copy-ready summary
- GIVEN a finalised squad with selections per role
- WHEN the delivery lead requests an export
- THEN the summary contains the project title, project dates, urgency, and per role the selected person(s) with their match percentage, matched skills, experience level, and cost (display-only)
- AND it includes a coverage line of slots filled versus required

---

## 10. Verification and edge cases

## TC-057: Named scenarios encoded as automated scoring-engine tests
- GIVEN the matching rules are implemented
- WHEN the test suite runs
- THEN named scenarios with defined inputs and expected rankings execute as automated tests against the scoring engine
- AND each scenario asserts the expected ranked output

## TC-058: No candidate available for a role
- GIVEN every candidate for a role overlaps the project window
- WHEN the shortlist is generated
- THEN the system reports no qualifying candidates for that role
- AND the rest of the request's roles are unaffected

## TC-059: Fewer than 5 candidates qualify
- GIVEN only 2 candidates pass eligibility and (in hard mode) skill gating for a role
- WHEN the shortlist is generated
- THEN exactly those 2 candidates are shown in ranked order
- AND no padding to 5 occurs

## TC-060: Tie resolved by workload then proficiency
- GIVEN two eligible candidates with identical final scores but different workloads
- WHEN ranking is applied
- THEN the lower-workload candidate ranks higher
- AND a residual tie is broken by higher relevant proficiency

## TC-061: Only adjacent-role candidates available
- GIVEN no exact-role candidate is eligible and only adjacent-role candidates are available
- WHEN the shortlist is generated
- THEN adjacent-role candidates appear with half role-alignment credit
- AND they are ranked among the qualifying candidates

## TC-062: Soft mode where every candidate is below required proficiency
- GIVEN the skill toggle is soft and all eligible candidates are below the required proficiency on the required skill(s)
- WHEN scoring runs
- THEN all such candidates are retained with proportionally reduced skill match scores
- AND none are excluded purely for being under-level

## TC-063: Candidate spanning two roles appears in two shortlists
- GIVEN a candidate holds two roles both requested in the same request
- WHEN shortlists are generated
- THEN the candidate may appear in both roles' shortlists
- AND they can only be selected into one of those roles (per TC-044/TC-045)

## TC-064: Project window longer than any candidate's free slot
- GIVEN a "Long" (26-week) project window and every candidate has a booking somewhere inside it
- WHEN eligibility is evaluated
- THEN no candidate passes the availability gate for that window
- AND the shortlist reports no qualifying candidates

## TC-065: Extreme urgency surfaced; weights remain user-controlled
- GIVEN a request with urgency "Critical"
- WHEN shortlists and scoring configuration are displayed
- THEN urgency is surfaced prominently as context
- AND the weights are unchanged from their user-set values (no automatic adjustment)

## TC-066: End-to-end happy path
- GIVEN an authenticated delivery lead
- WHEN they capture a need, view ranked shortlists, select a squad, and export the summary
- THEN each stage completes successfully and the export reflects the selected squad and coverage
- AND the journey requires no real enterprise integration

---

## 11. Constraints and non-functional requirements

## TC-067: Mock data only
- GIVEN the application is running
- WHEN employee, skill, and availability data is used
- THEN all of it is mock data
- AND no live employee or availability data source is consulted

## TC-068: Rules-based scoring, no AI/ML
- GIVEN scoring is performed
- WHEN a candidate's score is produced
- THEN it is computed solely by the transparent rules in Appendix A
- AND no AI or machine-learning model is involved in matching

## TC-069: Single business unit only
- GIVEN the talent pool
- WHEN its membership is inspected
- THEN all candidates belong to one business unit
- AND no cross-business-unit candidates are present

## TC-070: Binary capacity representation
- GIVEN any candidate's capacity
- WHEN it is represented
- THEN it is a binary full-capacity indicator
- AND no fractional or percentage allocation is stored

## TC-071: No real HR/calendar/identity/enterprise integration
- GIVEN the prototype is exercised end to end
- WHEN any data is read or written
- THEN no real HR, calendar, identity, or enterprise platform is contacted
- AND all behaviour is self-contained within the prototype

## TC-072: Scoring rules transparent and auditable
- GIVEN a produced score
- WHEN a stakeholder inspects how it was derived
- THEN the per-factor inputs, weights, and rules are visible and reproducible
- AND the same inputs always yield the same score

---

## 12. UI/UX and accessibility (frontend conformance)

These cases verify the client behaviours mandated by `UI-UX-Design-Guidelines.md`.

## TC-073: Five data-view states are designed
- GIVEN any data view (e.g. shortlist, coverage, export)
- WHEN it is rendered under different conditions
- THEN it provides loading, empty, error, partial/permission-restricted, and success states
- AND each state is visually distinct and informative

## TC-074: Single primary action per view
- GIVEN any view with actions
- WHEN the buttons are inspected
- THEN exactly one filled `action`-coloured primary button is present
- AND other actions are secondary (outline) or tertiary (ghost)

## TC-075: Forms validate on blur and submit with accessible errors
- GIVEN the request capture form with a missing mandatory field
- WHEN the field is blurred and submit is attempted
- THEN inline validation shows error text and icon, submit stays disabled until valid, and errors are linked via `aria-describedby`
- AND labels are visible above fields rather than placeholder-only

## TC-076: Money and date formatting
- GIVEN displayed cost values and project dates
- WHEN they are rendered
- THEN money shows explicit currency, thousands separators, 2 decimals, and tabular figures, and dates use unambiguous `DD MMM YYYY`
- AND debit/credit is conveyed by sign and colour, never colour alone

## TC-077: Status conveyed by colour and text
- GIVEN status badges/pills (e.g. coverage gap, eligibility)
- WHEN they are shown
- THEN each uses a semantic colour together with a text label
- AND meaning is never conveyed by colour alone

## TC-078: Keyboard operability and visible focus (WCAG 2.1 AA)
- GIVEN any interactive element
- WHEN the user navigates with the keyboard only
- THEN every control is reachable and operable with a visible focus ring
- AND body-text contrast is at least 4.5:1 and large text / UI components at least 3:1

## TC-079: Design tokens used instead of hard-coded styles
- GIVEN client components
- WHEN their styling is inspected
- THEN colours, font stacks, and spacing come from Tailwind theme tokens or the defined CSS variables
- AND no raw hex values or default palette colours (e.g. `indigo-*`, `blue-600`) are used for brand surfaces

---

## Traceability matrix

| Test case | Requirement / acceptance criteria |
|-----------|-----------------------------------|
| TC-001–TC-005 | 1.1, 1.2, 1.3, 1.5, 1.4 |
| TC-006–TC-012 | 2.1, 2.2/11.3, 2.3, 2.4, 2.5, 2.6, 2.7 |
| TC-013–TC-019c | 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8 |
| TC-020–TC-023 | 4.1, 4.2, 4.3, 4.4 |
| TC-024–TC-035 | 5.1/5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8, 5.9, 5.10, 5.11, 5.12, 5.13 |
| TC-036–TC-041 | 6.1, 6.2, 6.3, 6.4, 6.5, 6.6 |
| TC-042–TC-047 | 7.1, 7.2, 7.3, 7.4, 7.5, 7.6 |
| TC-048–TC-053 | 8.1, 8.2, 8.3, 8.4, 8.5, 8.6 |
| TC-054–TC-056 | 9.1, 9.2, 9.3 |
| TC-057–TC-066 | 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 10.7, 10.8, 10.9, 10.10 |
| TC-067–TC-072 | 11.1, 11.2, 11.3, 11.4, 11.5, 11.6 |
| TC-073–TC-079 | UI-UX-Design-Guidelines.md (states, buttons, forms, money/date, status, accessibility, tokens) |
