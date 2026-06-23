# Requirements — Rapid Assembly of Cross-Functional Delivery Squads

## Introduction

Standard Bank delivery leads need to mobilise the right mix of architecture, engineering, testing, data, design, and delivery skills at short notice. Identifying the right people today is manual, relationship-driven, and slow.

This document specifies the requirements for a lightweight internal prototype ("Squad Builder") that lets a delivery lead capture a delivery need and receive a ranked, explainable shortlist of suitable internal candidates per role, then select people into a proposed squad.

The prototype answers one practical question: **given a specific delivery need, who are the best available people to help right now?**

The solution uses a simple rules-based scoring approach (no AI/ML), mock data only, a single business unit, simple binary capacity, and no real enterprise integrations.

### Scope summary

- Multiple named delivery leads, authenticated via a simulated SSO over the mock talent pool.
- A 30-person generic mock talent pool in one business unit.
- Six roles: Business Analyst, Architect, Software Engineer, Quality Engineer, UIX Designer, Delivery Manager.
- A work request composed of project-level fields plus one or more per-role requirements.
- A hard availability eligibility gate (full capacity for the entire project window) followed by weighted, configurable scoring.
- A ranked shortlist of up to 5 qualifying candidates per role with per-factor explanations.
- Squad selection (one role per person), coverage/gap view, in-session persistence, and a copy-ready export.

### Definitions

- **Delivery lead / facilitator**: the authenticated user assembling a squad.
- **Talent pool**: the set of 30 mock employees.
- **Role**: one of the six disciplines listed above.
- **Project window**: the period from the project start date to start date + duration band length.
- **Booking**: a date-ranged commitment of an employee to another project (drives availability).
- **Eligible candidate**: an employee who passes the hard availability gate (and, in hard skill mode, the skill gate) for a given role requirement.
- **Qualifying candidate**: an eligible candidate shown in the shortlist.

EARS keywords used below: WHEN (event), IF/THEN (condition), WHILE (state), WHERE (feature), and SHALL (mandatory behaviour).

---

## Requirement 1 — Authentication and user context (simulated SSO)

**User story:** As a delivery lead, I want to sign in as myself so that my session and any squads I assemble are attributed to me, without relying on a real identity provider.

### Acceptance criteria

1.1 WHEN an unauthenticated user opens the application THE SYSTEM SHALL present a simulated SSO sign-in that lets them assume the identity of a user drawn from the mock pool.
1.2 WHEN a user completes simulated sign-in THE SYSTEM SHALL establish a session attributed to that user and display their identity in the interface.
1.3 THE SYSTEM SHALL support multiple distinct users being signed in concurrently in independent sessions.
1.4 THE SYSTEM SHALL NOT integrate with any real identity, HR, calendar, or enterprise platform.
1.5 WHILE a user is not authenticated THE SYSTEM SHALL NOT allow capturing a request or viewing shortlists.

---

## Requirement 2 — Talent pool and mock data

**User story:** As a delivery lead, I want a realistic, reproducible internal talent pool so that recommendations are credible and demos are repeatable.

### Acceptance criteria

2.1 THE SYSTEM SHALL load all employee, skill, role, and booking data from a static seed file so that the dataset is identical on every run.
2.2 THE SYSTEM SHALL represent a talent pool of 30 employees within a single business unit.
2.3 THE SYSTEM SHALL store, for each employee: name, one or more roles, an overall experience level (Junior, Intermediate, Expert), a set of skills each with a proficiency (Junior, Intermediate, Expert), an employment type, an average cost, a location/timezone, and zero or more bookings.
2.4 THE SYSTEM SHALL allow an employee to hold more than one role.
2.5 THE SYSTEM SHALL represent each booking as a date range and SHALL treat an employee as 100% committed for the duration of any booking.
2.6 THE SYSTEM SHALL NOT permit overlapping bookings for the same employee in the seed data, consistent with full-capacity (binary) allocation.
2.7 WHERE skill and role catalogues are referenced, THE SYSTEM SHALL draw skills and roles from a defined catalogue rather than free text.

---

## Requirement 3 — Capturing a delivery need

**User story:** As a delivery lead, I want to capture a work request with its project details and the per-role skills, levels, and quantities I need, so that the system can match the right people.

### Acceptance criteria

3.1 WHEN a delivery lead creates a request THE SYSTEM SHALL capture the project title, project description, urgency band, project start date, and duration band as mandatory fields.
3.2 THE SYSTEM SHALL treat the urgency date as equal to the project start date (urgency = band + start date).
3.3 THE SYSTEM SHALL offer urgency as a band of Critical, High, Medium, or Low.
3.4 THE SYSTEM SHALL offer duration as a band of Short (4 weeks), Medium (12 weeks), or Long (26 weeks), and SHALL derive the project window as start date through start date + the band length.
3.5 THE SYSTEM SHALL allow a request to contain one or more role requirements.
3.6 WHEN a role requirement is added THE SYSTEM SHALL capture, as mandatory fields: the role, the number of resources required for that role, the required skills each with a required proficiency level, the required experience level, the required employment type, and the cost (display-only).
3.7 THE SYSTEM SHALL derive squad size as the sum of the resource counts across all role requirements rather than capturing it separately.
3.8 IF any mandatory project-level or role-level field is missing THEN THE SYSTEM SHALL prevent submission and indicate which fields are required.

---

## Requirement 4 — Availability eligibility gate

**User story:** As a delivery lead, I only want to see people who can actually do the work for its whole duration, so that the shortlist is realistic.

### Acceptance criteria

4.1 WHEN evaluating candidates for a role requirement THE SYSTEM SHALL include an employee as eligible only if they have no booking that overlaps any part of the project window.
4.2 IF an employee is committed for any part of the project window THEN THE SYSTEM SHALL exclude them from that request's shortlists.
4.3 THE SYSTEM SHALL treat availability as binary (fully available for the whole window, or not eligible) and SHALL NOT model partial allocation.
4.4 THE SYSTEM SHALL apply the availability gate as a hard filter regardless of the hard/soft skill toggle and regardless of scoring weights.

---

## Requirement 5 — Candidate scoring and ranking

**User story:** As a delivery lead, I want candidates scored and ranked by a transparent rule set so that I can trust and explain the recommendations.

### Acceptance criteria

5.1 THE SYSTEM SHALL score each eligible candidate, per role requirement, across five weighted factors: skill match, role alignment, experience level, employment type, and workload.
5.2 THE SYSTEM SHALL NOT include availability as a weighted scoring factor, because it is applied as a hard eligibility gate (Requirement 4).
5.3 THE SYSTEM SHALL produce a final score expressed as a percentage.
5.4 THE SYSTEM SHALL compute the skill match score by, for each required skill, awarding full credit when the candidate meets or exceeds the required proficiency (Junior = 1, Intermediate = 2, Expert = 3), with a small capped bonus for exceeding it, and averaging across the required skills.
5.5 WHILE the skill toggle is set to hard THE SYSTEM SHALL exclude any candidate who is missing a required skill or is below the required proficiency on any required skill.
5.6 WHILE the skill toggle is set to soft THE SYSTEM SHALL retain such candidates and reduce their skill match score proportionally for each missing or under-level skill.
5.7 THE SYSTEM SHALL compute the role alignment score as full credit when the candidate's role exactly matches the required role, half credit when the candidate holds a role adjacent to the required role (per the adjacency map in Appendix A), and zero otherwise.
5.8 THE SYSTEM SHALL compute the experience level score as full credit when the candidate meets or exceeds the required level, 50% when one level below, and 0 when two levels below.
5.9 THE SYSTEM SHALL compute the employment type score as full credit when the candidate's employment type matches the requested type, and 0 otherwise.
5.10 THE SYSTEM SHALL compute the workload score as 100 minus the percentage of a 13-week horizon (measured from the project start date) for which the candidate is already booked, so that less-booked candidates score higher.
5.11 THE SYSTEM SHALL combine the five factor scores using the configured weights (Requirement 8) to produce the final percentage score.
5.12 WHEN two candidates have equal final scores THE SYSTEM SHALL rank the candidate with the lower workload higher, and if still tied SHALL rank the candidate with the higher relevant proficiency higher.
5.13 THE SYSTEM SHALL rank candidates per role requirement in descending order of final score, after applying the tie-break rules.

---

## Requirement 6 — Shortlist output and explainability

**User story:** As a delivery lead, I want a ranked shortlist per role with a clear reason for each recommendation, so that I can justify my choices.

### Acceptance criteria

6.1 WHEN scoring is complete THE SYSTEM SHALL present, for each role requirement, the top 5 qualifying candidates in ranked order.
6.2 IF fewer than 5 candidates qualify for a role requirement THEN THE SYSTEM SHALL present all qualifying candidates.
6.3 IF no candidates qualify for a role requirement THEN THE SYSTEM SHALL indicate that no qualifying candidates were found for that role.
6.4 THE SYSTEM SHALL show only qualifying candidates and SHALL NOT list excluded or filtered-out candidates.
6.5 THE SYSTEM SHALL display, for each shortlisted candidate, a per-factor breakdown including the skill match (e.g. skills matched out of required), role alignment, experience level, employment type, and workload, alongside the overall percentage score.
6.6 THE SYSTEM SHALL make the underlying scoring detail inspectable and SHALL allow the user interface to hide that detail.

---

## Requirement 7 — Squad selection and coverage

**User story:** As a delivery lead, I want to select people into a proposed squad and see how well it covers my needs, so that I can finalise a balanced team.

### Acceptance criteria

7.1 WHEN viewing shortlists THE SYSTEM SHALL allow the delivery lead to select one or more candidates into a proposed squad as a pick list.
7.2 THE SYSTEM SHALL NOT alter any candidate's availability or workload as a result of selection (selection has no capacity impact).
7.3 THE SYSTEM SHALL allow a given person to be selected for only one role within a single request, even if that person appears in more than one role's shortlist.
7.4 IF a person already selected for one role is selected for another role in the same request THEN THE SYSTEM SHALL prevent the second selection and indicate the person is already assigned.
7.5 WHILE a squad is being assembled THE SYSTEM SHALL display coverage showing, per role, the number of slots filled against the number required, and SHALL highlight remaining gaps.
7.6 THE SYSTEM SHALL NOT produce over-allocation warnings, consistent with selection having no capacity impact.

---

## Requirement 8 — Configurability of the scoring rules

**User story:** As a delivery lead, I want to tune how candidates are scored so that recommendations reflect what matters most for this specific need.

### Acceptance criteria

8.1 THE SYSTEM SHALL allow the user to adjust the weights of the five scoring factors (skill match, role alignment, experience level, employment type, workload).
8.2 THE SYSTEM SHALL initialise the weights to the defaults: skill match 40, role alignment 20, experience level 20, workload 10, employment type 10.
8.3 THE SYSTEM SHALL constrain the weights to sum to 100.
8.4 THE SYSTEM SHALL provide a toggle that controls whether skill matching is treated as a hard exclusion or a soft penalty, and this toggle SHALL affect skills only.
8.5 WHEN the user changes any weight or the hard/soft toggle THE SYSTEM SHALL re-score and re-rank the shortlists accordingly.
8.6 THE SYSTEM SHALL surface urgency and duration to the user as context for manual weight adjustment, and SHALL NOT automatically change weights based on urgency or duration.

---

## Requirement 9 — Persistence and export of the squad

**User story:** As a delivery lead, I want to keep the squad I assembled during my session and share it, so that I can take the outcome forward.

### Acceptance criteria

9.1 THE SYSTEM SHALL persist the assembled squad for the duration of the user's session.
9.2 THE SYSTEM SHALL NOT require persistence of requests or squads across application restarts (in-session persistence is sufficient).
9.3 WHEN the user requests an export THE SYSTEM SHALL produce a copy-ready summary containing the project title, project dates, urgency, and per role the selected person(s) with their match percentage, matched skills, experience level, and cost (display-only), plus a coverage line of slots filled versus required.

---

## Requirement 10 — Verification and edge cases

**User story:** As a delivery lead and as a sceptical stakeholder, I want the matching rules verified against known scenarios so that I can trust the outcomes.

### Acceptance criteria

10.1 THE SYSTEM SHALL be accompanied by named test scenarios with defined inputs and expected rankings, encoded as automated tests against the scoring engine.
10.2 THE SYSTEM SHALL be verified for the scenario where no candidate is available for a role.
10.3 THE SYSTEM SHALL be verified for the scenario where fewer than 5 candidates qualify for a role.
10.4 THE SYSTEM SHALL be verified for a tie that is resolved by the workload tie-break (and the subsequent proficiency tie-break).
10.5 THE SYSTEM SHALL be verified for the scenario where only adjacent-role candidates are available for a role.
10.6 THE SYSTEM SHALL be verified for soft mode where every candidate is below the required proficiency.
10.7 THE SYSTEM SHALL be verified for a candidate who spans two roles and appears in more than one shortlist.
10.8 THE SYSTEM SHALL be verified for a project window longer than any candidate's available free slot.
10.9 THE SYSTEM SHALL be verified for extreme urgency, demonstrating that urgency is surfaced and that weights remain user-controlled.
10.10 THE SYSTEM SHALL demonstrate an end-to-end happy path: capture a need, view ranked shortlists, select a squad, and export the summary.

---

## Requirement 11 — Constraints and non-functional requirements

**User story:** As a sponsor, I want the prototype to stay within the agreed guardrails so that it remains a focused, demonstrable proof of concept.

### Acceptance criteria

11.1 THE SYSTEM SHALL use mock employee, skill, and availability data only.
11.2 THE SYSTEM SHALL use a rules-based scoring approach and SHALL NOT use AI or machine learning for matching.
11.3 THE SYSTEM SHALL limit the talent pool to one business unit.
11.4 THE SYSTEM SHALL represent capacity using a simple binary (full-capacity) indicator only.
11.5 THE SYSTEM SHALL NOT integrate with real HR, calendar, identity, or enterprise platforms.
11.6 THE SYSTEM SHALL keep the scoring rules transparent and inspectable so that recommendations are auditable.

---

## Appendix A — Reference data and scoring rules

### A.1 Role taxonomy
Business Analyst, Architect, Software Engineer, Quality Engineer, UIX Designer, Delivery Manager.

### A.2 Role adjacency map (for partial role-alignment credit)
Exact role match = full role-alignment credit. Adjacent role = half credit. Otherwise = 0. Adjacencies are undirected:

- Architect ↔ Software Engineer
- Software Engineer ↔ Quality Engineer
- Software Engineer ↔ UIX Designer
- Business Analyst ↔ Delivery Manager
- Business Analyst ↔ Quality Engineer
- Business Analyst ↔ UIX Designer

### A.3 Proficiency and experience scale
Junior = 1, Intermediate = 2, Expert = 3. Used for both per-skill proficiency and overall experience level.

### A.4 Duration band lengths (for the project window)
- Short = 4 weeks
- Medium = 12 weeks
- Long = 26 weeks

Project window = start date through start date + band length.

### A.5 Urgency bands
Critical, High, Medium, Low. Surfaced as context; does not auto-adjust weights.

### A.6 Default scoring weights (sum to 100)
- Skill match: 40
- Role alignment: 20
- Experience level: 20
- Workload: 10
- Employment type: 10

### A.7 Factor scoring rules
- Skill match: per required skill, full credit when candidate proficiency >= required, with a small capped bonus for exceeding; averaged across required skills. Hard mode excludes any candidate missing a skill or below the required level; soft mode reduces the score proportionally instead of excluding.
- Role alignment: exact = full, adjacent (A.2) = half, else 0.
- Experience level: meets-or-exceeds = full, one level below = 50%, two levels below = 0.
- Employment type: match = full, mismatch = 0.
- Workload: 100 minus the percentage of a 13-week horizon (from project start) already booked.

### A.8 Eligibility and tie-breaks
- Eligibility (hard gate): no booking overlaps the project window; full capacity only.
- Tie-break order: higher final score, then lower workload, then higher relevant proficiency.

### A.9 Output rules
- Up to 5 qualifying candidates per role, ranked descending by final score.
- Only qualifying candidates are shown.
- Per-factor breakdown displayed; full scoring detail inspectable and hideable.
