# Requirements Document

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

### EARS keywords

EARS keywords used below: WHEN (event), IF/THEN (condition), WHILE (state), WHERE (feature), and SHALL (mandatory behaviour).

## Glossary

- **System**: the Squad Builder prototype application (frontend, backend, and scoring engine).
- **Delivery lead / facilitator**: the authenticated user assembling a squad.
- **Talent pool**: the set of 30 mock employees within a single business unit.
- **Role**: one of the six disciplines — Business Analyst, Architect, Software Engineer, Quality Engineer, UIX Designer, Delivery Manager.
- **Project window**: the period from the project start date to start date + duration band length.
- **Booking**: a date-ranged commitment of an employee to another project (drives availability).
- **Eligible candidate**: an employee who passes the hard availability gate (and, in hard skill mode, the skill gate) for a given role requirement.
- **Qualifying candidate**: an eligible candidate shown in the shortlist.
- **Role requirement**: a single per-role specification within a request (role, quantity, required skills, required experience level, required employment type, display-only cost).
- **Scoring factor**: one of the five weighted factors — skill match, role alignment, experience level, employment type, workload.
- **Skill toggle**: the hard/soft control that determines whether skill matching excludes candidates or applies a proportional penalty.

## Requirements

### Requirement 1 — Authentication and user context (simulated SSO)

**User Story:** As a delivery lead, I want to sign in as myself so that my session and any squads I assemble are attributed to me, without relying on a real identity provider.

#### Acceptance Criteria

1.1 WHEN an unauthenticated user opens the application THE SYSTEM SHALL present a simulated SSO sign-in that lets the user assume the identity of any single user selected from the 30-person mock talent pool.
1.2 WHEN a user completes simulated sign-in by selecting a mock identity THE SYSTEM SHALL establish a session attributed to that user and SHALL display that user's name in the interface.
1.3 THE SYSTEM SHALL support two or more distinct users being signed in concurrently, each in an independent session, such that actions taken in one session do not alter the request or squad data of any other session.
1.4 THE SYSTEM SHALL NOT integrate with any real identity, HR, calendar, or enterprise platform.
1.5 WHILE a user is not authenticated THE SYSTEM SHALL NOT allow capturing a request or viewing shortlists.

### Requirement 2 — Talent pool and mock data

**User Story:** As a delivery lead, I want a realistic, reproducible internal talent pool so that recommendations are credible and demos are repeatable.

#### Acceptance Criteria

2.1 WHEN the application starts, THE SYSTEM SHALL load all employee, skill, role, and booking data from a single static seed file, and SHALL expose the same set of records with identical field values on every start, so that the dataset is reproducible across runs.
2.2 THE SYSTEM SHALL represent a talent pool of exactly 30 employees, all assigned to one and the same single business unit.
2.3 THE SYSTEM SHALL store, for each of the 30 employees: a name, one or more roles, exactly one overall experience level of Junior, Intermediate, or Expert, one or more skills each carrying exactly one proficiency of Junior, Intermediate, or Expert, exactly one employment type, an average cost expressed as a number greater than zero, exactly one location/timezone, and zero or more bookings.
2.4 THE SYSTEM SHALL permit a single employee record to hold one or more roles, and the seed data SHALL include at least one employee that holds two or more roles.
2.5 THE SYSTEM SHALL represent each booking as a date range having a start date and an end date where the start date is on or before the end date, and SHALL treat the employee as 100% committed (fully unavailable) on every calendar date within that range, inclusive of both endpoints.
2.6 THE SYSTEM SHALL NOT permit, in the seed data, two or more bookings for the same employee whose date ranges share any calendar date, consistent with full-capacity (binary) allocation.
2.7 THE SYSTEM SHALL draw every employee role from the defined six-role catalogue (Appendix A.1) and every employee skill from the defined skill catalogue, and SHALL NOT store roles or skills as free text.

### Requirement 3 — Capturing a delivery need

**User Story:** As a delivery lead, I want to capture a work request with its project details and the per-role skills, levels, and quantities I need, so that the system can match the right people.

#### Acceptance Criteria

3.1 WHEN a delivery lead creates a request THE SYSTEM SHALL capture the project title, project description, urgency band, project start date, and duration band as mandatory fields.
3.2 THE SYSTEM SHALL treat the urgency date as equal to the project start date (urgency = band + start date).
3.3 THE SYSTEM SHALL offer urgency as a band of Critical, High, Medium, or Low.
3.4 THE SYSTEM SHALL offer duration as a band of Short (4 weeks), Medium (12 weeks), or Long (26 weeks), and SHALL derive the project window as start date through start date + the band length.
3.5 THE SYSTEM SHALL allow a request to contain one or more role requirements.
3.6 WHEN a role requirement is added THE SYSTEM SHALL capture, as mandatory fields: the role; the number of resources required for that role as an integer of at least 1; one or more required skills, each with a required proficiency level; the required experience level; the required employment type; and the cost (display-only).
3.7 THE SYSTEM SHALL derive squad size as the sum of the resource counts across all role requirements rather than capturing it separately.
3.8 IF any mandatory project-level or role-level field is missing THEN THE SYSTEM SHALL prevent submission, identify each missing mandatory field by name, and retain the request details already entered.
3.9 IF any submitted urgency band, duration band, role, required proficiency level, required experience level, or required employment type is not a value defined in the catalogue THEN THE SYSTEM SHALL prevent submission and identify the offending field.

### Requirement 4 — Availability eligibility gate

**User Story:** As a delivery lead, I only want to see people who can actually do the work for its whole duration, so that the shortlist is realistic.

#### Acceptance Criteria

4.1 WHEN evaluating candidates for a role requirement THE SYSTEM SHALL include an employee as eligible only if none of their bookings shares at least one calendar day with the project window, where both the booking date range and the project window are inclusive of their start and end dates.
4.2 IF any of an employee's bookings shares at least one calendar day with the project window THEN THE SYSTEM SHALL exclude that employee from that request's shortlists.
4.3 THE SYSTEM SHALL treat availability as binary — an employee is either fully available for the whole project window or not eligible — and SHALL NOT model partial allocation.
4.4 THE SYSTEM SHALL apply the availability gate as a hard filter such that an employee excluded by 4.1 or 4.2 never appears in any role requirement's shortlist, and no skill-toggle setting and no scoring weight value can reintroduce that employee.

### Requirement 5 — Candidate scoring and ranking

**User Story:** As a delivery lead, I want candidates scored and ranked by a transparent rule set so that I can trust and explain the recommendations.

#### Acceptance Criteria

5.1 THE SYSTEM SHALL score each eligible candidate (those passing the Requirement 4 availability gate), per role requirement, across exactly five weighted factors: skill match, role alignment, experience level, employment type, and workload.
5.2 THE SYSTEM SHALL NOT include availability as a weighted scoring factor, because it is applied as a hard eligibility gate (Requirement 4).
5.3 THE SYSTEM SHALL produce a final score expressed as a percentage in the range 0 to 100.
5.4 THE SYSTEM SHALL compute the skill match score by, for each required skill, awarding full credit when the candidate's proficiency meets or exceeds the required proficiency (Junior = 1, Intermediate = 2, Expert = 3), adding a capped bonus for exceeding it that cannot raise that skill's credit above its per-skill maximum, and averaging the per-skill credits across all required skills to yield a 0 to 100 skill match score.
5.5 WHILE the skill toggle is set to hard THE SYSTEM SHALL exclude any candidate who is missing any required skill, or whose proficiency is below the required proficiency on any required skill.
5.6 WHILE the skill toggle is set to soft THE SYSTEM SHALL retain such candidates and reduce their skill match score in proportion to the count of required skills that are missing or below the required proficiency, rather than excluding them.
5.7 THE SYSTEM SHALL compute the role alignment score as full credit (100) when the candidate's role exactly matches the required role, half credit (50) when the candidate holds a role adjacent to the required role per the adjacency map in Appendix A, and 0 otherwise.
5.8 THE SYSTEM SHALL compute the experience level score, on the Junior = 1, Intermediate = 2, Expert = 3 scale, as full credit (100) when the candidate's level meets or exceeds the required level, 50 when one level below, and 0 when two levels below.
5.9 THE SYSTEM SHALL compute the employment type score as full credit (100) when the candidate's employment type matches the requested type, and 0 otherwise.
5.10 THE SYSTEM SHALL compute the workload score as 100 minus the percentage of a 13-week horizon (measured from the project start date) for which the candidate is already booked, yielding a score in the range 0 to 100 so that less-booked candidates score higher.
5.11 THE SYSTEM SHALL combine the five factor scores using the configured weights (Requirement 8), which sum to 100, to produce the final percentage score in the range 0 to 100.
5.12 WHEN two candidates have equal final scores THE SYSTEM SHALL rank the candidate with the lower workload higher, and WHEN they remain tied on workload THE SYSTEM SHALL rank the candidate with the higher proficiency on the role requirement's required skills higher.
5.13 THE SYSTEM SHALL rank candidates per role requirement in strictly descending order of final score, after applying the tie-break rules in 5.12.

### Requirement 6 — Shortlist output and explainability

**User Story:** As a delivery lead, I want a ranked shortlist per role with a clear reason for each recommendation, so that I can justify my choices.

#### Acceptance Criteria

6.1 WHEN scoring is complete THE SYSTEM SHALL present, for each role requirement, the top 5 qualifying candidates ranked in descending order of final percentage score, with equal scores ordered by the tie-break rules (lower workload first, then higher relevant proficiency).
6.2 IF fewer than 5 candidates qualify for a role requirement THEN THE SYSTEM SHALL present all qualifying candidates in descending order of final percentage score, applying the same tie-break rules.
6.3 IF no candidates qualify for a role requirement THEN THE SYSTEM SHALL display a no-results message indicating that no qualifying candidates were found for that role and SHALL present no candidate entries for that role.
6.4 THE SYSTEM SHALL display only qualifying candidates for each role requirement and SHALL NOT display candidates excluded by the availability gate or, while hard skill mode is active, by the skill gate.
6.5 THE SYSTEM SHALL display, for each shortlisted candidate, the overall percentage score in the range 0 to 100 together with a breakdown of all five scoring factors — skill match (shown as the number of skills matched out of those required), role alignment, experience level, employment type, and workload — each displayed with its own factor value.
6.6 THE SYSTEM SHALL make the full underlying scoring detail inspectable for each shortlisted candidate, and WHEN the user chooses to hide that detail THE SYSTEM SHALL hide it without removing the candidate's overall percentage score or per-factor breakdown.

### Requirement 7 — Squad selection and coverage

**User Story:** As a delivery lead, I want to select people into a proposed squad and see how well it covers my needs, so that I can finalise a balanced team.

#### Acceptance Criteria

7.1 WHEN the delivery lead is viewing the shortlists for a request THE SYSTEM SHALL allow them to select one or more qualifying candidates into the proposed squad, each candidate being selected for the role requirement on whose shortlist they appear.
7.2 THE SYSTEM SHALL NOT alter any candidate's availability or workload as a result of selection (selection has no capacity impact).
7.3 THE SYSTEM SHALL allow a given person to be selected for only one role within a single request, even if that person appears in more than one role's shortlist.
7.4 IF a person already selected for one role is selected for another role in the same request THEN THE SYSTEM SHALL reject the second selection, retain the existing first-role selection unchanged, and present an indication that identifies the role to which the person is already assigned.
7.5 WHILE a squad is being assembled THE SYSTEM SHALL display, for each role requirement, the number of slots filled and the number of slots required, and SHALL indicate the remaining gap as the required count minus the filled count for every role where the filled count is less than the required count.
7.6 THE SYSTEM SHALL NOT produce over-allocation warnings, consistent with selection having no capacity impact.
7.7 IF the delivery lead attempts to select a candidate who is not in the qualifying shortlist for the chosen role requirement THEN THE SYSTEM SHALL reject the selection, leave the proposed squad unchanged, and present an indication that the candidate is not eligible for that role.

### Requirement 8 — Configurability of the scoring rules

**User Story:** As a delivery lead, I want to tune how candidates are scored so that recommendations reflect what matters most for this specific need.

#### Acceptance Criteria

8.1 THE SYSTEM SHALL allow the user to adjust the weight of each of the five scoring factors (skill match, role alignment, experience level, employment type, workload) independently.
8.2 WHEN a new request is created THE SYSTEM SHALL initialise the weights to the defaults: skill match 40, role alignment 20, experience level 20, workload 10, employment type 10.
8.3 THE SYSTEM SHALL constrain each of the five weights to be an integer in the range 0 to 100 and SHALL constrain the five weights to sum to exactly 100.
8.4 THE SYSTEM SHALL provide a hard/soft toggle, defaulting to hard exclusion when a request is created, that controls whether skill matching is treated as a hard exclusion or a soft penalty, and this toggle SHALL affect skill matching only and SHALL NOT change the role alignment, experience level, employment type, or workload scoring.
8.5 WHEN the user changes any weight or the hard/soft toggle THE SYSTEM SHALL re-score every eligible candidate using the updated configuration and SHALL re-rank all role requirement shortlists in descending order of final score, applying the tie-break rules.
8.6 THE SYSTEM SHALL display the request's urgency band and duration band to the user as read-only decision context, and SHALL NOT automatically change any weight based on urgency or duration.
8.7 IF the user attempts to apply a weight configuration whose five weights do not sum to exactly 100, or in which any weight is negative or not an integer, THEN THE SYSTEM SHALL reject the configuration, SHALL NOT apply it or re-score, SHALL retain the previously applied configuration, and SHALL indicate which constraint was violated.

### Requirement 9 — Persistence and export of the squad

**User Story:** As a delivery lead, I want to keep the squad I assembled during my session and share it, so that I can take the outcome forward.

#### Acceptance Criteria

9.1 WHILE the user's session is active THE SYSTEM SHALL retain the assembled squad (selected members and their assigned roles) and SHALL re-show it when the user returns to the squad view within that session.
9.2 THE SYSTEM SHALL NOT require persistence of requests or squads across application restarts (in-session persistence is sufficient).
9.3 WHEN the user requests an export THE SYSTEM SHALL produce a single copy-ready text summary containing the project title, the project window (start and end dates), urgency, and per role the selected person(s) with their match percentage, matched skills, experience level, and cost (display-only), plus a per-role and overall coverage line of slots filled versus required.
9.4 IF the user requests an export while no candidates are selected THEN THE SYSTEM SHALL NOT produce a summary and SHALL indicate that at least one candidate must be selected.
9.5 IF the user requests an export while one or more role slots are unfilled THEN THE SYSTEM SHALL still produce the summary and SHALL include a non-blocking indication that one or more roles are not fully covered.

### Requirement 10 — Verification and edge cases

**User Story:** As a delivery lead and as a sceptical stakeholder, I want the matching rules verified against known scenarios so that I can trust the outcomes.

#### Acceptance Criteria

10.1 THE SYSTEM SHALL be accompanied by named test scenarios with defined inputs, each asserting an expected ranking, encoded as automated tests against the scoring engine.
10.2 THE SYSTEM SHALL be verified for the scenario where no candidate is available for a role, where the expected outcome is a "no qualifying candidates found" report for that role while the shortlists of sibling role requirements remain unaffected.
10.3 THE SYSTEM SHALL be verified for the scenario where 1 to 4 candidates qualify for a role, where the expected outcome is that all qualifying candidates are shown in descending order of final score with no padding entries.
10.4 THE SYSTEM SHALL be verified for a tie that is resolved by the workload tie-break first and then by the higher relevant proficiency tie-break, where workload is measured over the 13-week horizon.
10.5 THE SYSTEM SHALL be verified for the scenario where only adjacent-role candidates are available for a role, where the expected outcome is that those candidates appear with half role-alignment credit.
10.6 THE SYSTEM SHALL be verified for soft mode where every candidate is below the required proficiency, where the expected outcome is that all such candidates are retained with a proportional skill penalty and none is excluded for being under-level.
10.7 THE SYSTEM SHALL be verified for a candidate who spans two roles and appears in more than one shortlist, where the expected outcome is that the candidate appears in both shortlists but can be selected for only one role.
10.8 THE SYSTEM SHALL be verified for a project window longer than any candidate's available free slot, where the expected outcome is zero eligible candidates and a "no qualifying candidates found" report.
10.9 THE SYSTEM SHALL be verified for extreme urgency (Critical band), where the expected outcome is that urgency is surfaced as context with no automatic weight change.
10.10 THE SYSTEM SHALL demonstrate an end-to-end happy path that completes capture, ranked shortlists, squad selection, and export, where the exported summary reflects the selected squad and its coverage and no real enterprise integration is used.

### Requirement 11 — Constraints and non-functional requirements

**User Story:** As a sponsor, I want the prototype to stay within the agreed guardrails so that it remains a focused, demonstrable proof of concept.

#### Acceptance Criteria

11.1 THE SYSTEM SHALL source all employee, skill, and availability data solely from the static seed file and SHALL NOT retrieve any of that data at runtime from live or external sources.
11.2 THE SYSTEM SHALL use a rules-based scoring approach and SHALL NOT use AI or machine learning for matching, such that identical inputs always yield identical scores and rankings (deterministic).
11.3 THE SYSTEM SHALL limit the talent pool to one business unit consistent with the 30-person pool and SHALL NOT represent a second business unit.
11.4 THE SYSTEM SHALL represent capacity using exactly two states — fully available or fully committed — and SHALL NOT model partial allocation.
11.5 THE SYSTEM SHALL NOT integrate with, exchange data with, or make runtime calls to real HR, calendar, identity, or enterprise platforms.
11.6 THE SYSTEM SHALL keep the per-factor scores and the configured weights inspectable so that a reviewer can recompute the final percentage score from them, making recommendations auditable.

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
