# University Timetable Management System
## Master Product Specification

**Document status:** Draft v1.0
**Purpose:** Source of truth for product scope, domain behavior, constraints, architecture boundaries, and acceptance criteria.

---

## 1. Product Objective

Build a university timetable management system that allows authorized administrators to:

- maintain timetable-related master data,
- define semester and academic-calendar information,
- define faculty-to-subject-to-section teaching assignments and workload requirements,
- configure scheduling constraints and preferences,
- validate imported and manually entered data,
- generate a regular semester timetable automatically,
- validate the generated timetable independently,
- review and manually edit the generated timetable,
- manage timetable exceptions such as extra classes and rescheduling,
- approve and publish timetable versions,
- provide timetable views for faculty, sections, and rooms,
- export or print finalized schedules.

The system must prioritize **correctness, traceability, explainability, and safe handling of scheduling conflicts** over visual polish or premature optimization.

The system is not required to recreate any specific university's private internal software. University-specific rules must be configurable and explicitly confirmed during requirements finalization.

---

## 2. Product Boundary

### 2.1 In scope

- Admin authentication and role-based access.
- Faculty, subject, section, room, semester, calendar, time-slot, assignment, constraint, timetable, version, and exception management.
- CSV/Excel import for supported master data.
- Schema-level and domain-level validation.
- Semester-level timetable generation.
- Hard-constraint validation.
- Soft-constraint scoring/optimization.
- Draft, review, edit, approve, publish lifecycle.
- Extra/ad-hoc classes and schedule changes.
- Faculty, section, and room timetable views.
- Auditability of important changes.
- Testable scheduling domain independent from the UI.

### 2.2 Explicitly out of scope for v1 unless later approved
- School-level aggregation/reporting is not a required v1 feature. The system should remain structurally extensible for it later.

- Student-level personalized scheduling.
- Student enrollment optimization.
- Full university ERP replacement.
- Attendance management.
- Examination scheduling unless explicitly added later.
- Automatic handling of private university systems not exposed through this product.
- Machine-learning-based timetable generation.
- Fully autonomous publishing with no administrative approval.

---

## 3. Core Mental Model

The product is **not** a daily timetable generator.

The regular workflow is:

```text
Master Data
    +
Semester / Calendar
    +
Teaching Assignments
    +
Time Slots
    +
Constraints
        ↓
Input Validation
        ↓
Feasibility Check
        ↓
Semester Timetable Generation
        ↓
Independent Validation
        ↓
Optimization / Scoring
        ↓
Draft Timetable
        ↓
Admin Review / Manual Edit
        ↓
Revalidation
        ↓
Approval
        ↓
Publication
```

The generated timetable represents the **regular recurring semester schedule**. Daily operational exceptions are handled separately.

---

## 4. User Roles

### 4.1 Admin

Primary system operator. Can manage master data, calendars, assignments, constraints, generation, review, edits, approval, publishing, and exceptions.

### 4.2 Reviewer / Approver (optional v1 role)

Can review drafts, inspect validation results, approve or reject a timetable version.

### 4.3 Faculty (read-only v1)

Can view published schedules relevant to them.

### 4.4 Student / Section viewer (read-only v1)

Can view published timetable for a section if this access is included in the deployment.

Role model must remain extensible.

---

## 5. Domain Entities

The following are the canonical concepts. Do not collapse them into one generic table merely for implementation convenience.

### 5.1 Faculty

Represents a teaching staff member.

Suggested fields:

- id
- uid
- name
- department_id (optional if department entity is introduced)
- active
- created_at
- updated_at

### 5.2 Subject

Represents a course/subject definition.

Suggested fields:

- id
- code
- name
- type (LECTURE, LAB, SEMINAR, etc.)
- default_duration_minutes or other explicit duration policy
- active
- created_at
- updated_at

### 5.3 Section

Represents a student group/cohort for timetable purposes. Student count may be treated as a single section strength value in v1.

Suggested fields:

- id
- program
- semester_number or academic_level
- section_code
- strength
- active

The actual individual student roster is out of scope for v1.

### 5.4 Room

Represents a physical teaching location.

Suggested fields:

- id
- block
- room_number
- capacity
- room_type
- byod_supported
- active

Example room types:

- CLASSROOM
- LAB
- SEMINAR
- OTHER

Room types must be configurable.

### 5.5 Semester

Represents a scheduling period.

Suggested fields:

- id
- name
- academic_year
- start_date
- end_date
- status
- created_at
- updated_at

### 5.6 Academic Calendar Event

Represents events that affect availability or scheduling behavior.

Examples:

- holiday
- university event
- examination period
- break
- preparatory leave
- special working day
- other blocked date

Suggested fields:

- id
- semester_id
- date or date range
- event_type
- title
- affects_regular_teaching (boolean)
- notes

The exact categories are configurable.

### 5.7 Time Slot

Represents a base schedulable interval within a day. There is no single global class/slot duration for the semester. Different teaching assignments may require 1-hour, 2-hour, 3-hour, or other configured durations.

Suggested fields:

- id
- day_of_week
- start_time
- end_time
- duration_minutes
- active

The scheduler uses these base intervals to create placements. A multi-hour assignment may reserve multiple consecutive base intervals when contiguous scheduling is required.

Example base grid:

- 09:00–10:00
- 10:00–11:00
- 11:00–12:00
- 12:00–13:00
- 13:00–14:00

The implementation must also support institutions whose official class periods are shorter than one hour, such as 50-minute periods. The base grid must preserve the configured official timings rather than assuming 60-minute periods.

A 2-hour class can consume two consecutive 1-hour scheduling units.

### 5.8 Teaching Assignment

This is the core bridge between master data and scheduling requirements.

It answers:

> Which faculty member teaches which subject to which section, with what workload and duration requirements?

Suggested fields:

- id
- faculty_id
- subject_id
- section_id
- required_sessions
- duration_minutes or duration_slots
- room_requirement_id / derived room requirements
- notes
- active

Example:

```text
Faculty: Praveen
Subject: Embedded Systems
Section: ECE-2401
Required sessions: 40
Duration: 60 minutes
```

Another assignment may be:

```text
Faculty: Praveen
Subject: Embedded Systems Lab
Section: ECE-2401
Required sessions: 13
Duration: 180 minutes
```

TeachingAssignment is a **requirement**, not an already scheduled class.

### 5.9 Constraint

Represents a scheduling rule or preference.

Every constraint must have machine-readable semantics. Do not use free-text-only rules as the scheduling contract.

Suggested conceptual fields:

- id
- code/type
- category (HARD / SOFT)
- value/configuration
- priority or weight
- enabled
- scope
- description

### 5.10 Timetable

Represents a generated or manually maintained schedule for a semester/version.

Suggested fields:

- id
- semester_id
- version_id
- status
- score
- generation_metadata
- created_at

### 5.11 Timetable Entry

Represents one concrete scheduled teaching occurrence.

Suggested fields:

- id
- timetable_id
- assignment_id
- date or recurring pattern representation
- start_time
- end_time
- faculty_id
- subject_id
- section_id
- room_id
- source (GENERATED / MANUAL / EXTRA)
- status

The implementation may denormalize some fields for query performance, but the domain relationships must remain clear.

### 5.12 Extra / Ad-hoc Class

Represents a one-off or exceptional class that is not part of the regular generated recurring timetable.

Examples:

- extra class on a Saturday
- make-up class
- rescheduled class
- one-time special lecture

The system must support these separately from the core semester generator.

### 5.13 Timetable Version

Represents a snapshot/revision of a timetable.

Typical lifecycle:

```text
DRAFT → UNDER_REVIEW → APPROVED → PUBLISHED
```

A published version must remain traceable. Do not silently overwrite historical versions.

---

## 6. Semester and Calendar Behavior

### 6.1 Semester generation scope

The generator operates over one configured semester at a time.

### 6.2 Working days

The system may calculate candidate working days from the semester date range and configured weekday rules, but the administrator is the authority for the final usable scheduling calendar.

The UI should show the calculated candidate days and allow administrative overrides. The admin must be able to mark dates as:

- working,
- non-working/holiday,
- blocked due to an event,
- otherwise unavailable for regular teaching.

The scheduler must use the final approved operational calendar, not blindly assume every weekday between semester start and end is teachable.

### 6.3 Academic events

Calendar events may affect whether regular teaching can occur on a date. Events can be date-specific or range-based.

Examples include:

- university events,
- holidays,
- examinations/exam windows,
- preparatory leave,
- term breaks,
- other institution-defined blocked periods.

A separate detailed duty-leave workflow is not required for v1 unless the client explicitly adds it. The calendar/event model must be capable of representing the relevant dates and availability impact.

### 6.4 Lunch / afternoon break objective

The system must NOT define one universal lunch-break interval that blocks every section, faculty member, and room at the same time. The institution may have thousands of students and overlapping cohorts.

Instead, the timetable generator should treat an afternoon break as a **soft optimization objective** at the section level and, where useful, the faculty level. For each section, the generator should prefer to leave at least one free base interval during an afternoon window, such as approximately 12:00–15:00. The exact preferred window is configurable.

Examples:

- 12:00–13:00 free, or
- 13:00–14:00 free, or
- 14:00–15:00 free.

A wider uninterrupted break may receive a better score when feasible. The generator may shift the break earlier or later within the configured afternoon window when required by other constraints. Failure to provide the preferred break is a **soft-constraint penalty**, not an automatic hard failure.

The same principle may be applied to faculty schedules where the client wants an afternoon break preference, but section/student lunch quality is the primary v1 objective.

The system must not assume that all dates between semester start and end are available for classes.

### 6.4 Exams

Exam scheduling is not part of the v1 generation engine unless specifically added later. However, exam periods or exam-related dates can be represented as unavailable calendar dates/events.

### 6.5 Duty leave / university event considerations

Specific operational handling of duty leave is not automatically assumed. The system should support calendar/event metadata and configurable unavailable/available periods. The exact business behavior must be confirmed before implementation.

---

## 7. Time Modeling

A semester has a set of base schedulable intervals.

Do not use one global `slot_duration` for the whole semester.

Instead:

- define a daily set of time intervals,
- allow assignments to consume one or more consecutive intervals,
- support 1-hour, 2-hour, 3-hour, or other configured durations.

A 3-hour lab must occupy a compatible contiguous interval set when the constraint says it must be consecutive.

The engine must never overlap two uses of the same base interval for the same section, faculty member, or room.

---

## 8. Teaching Workload Model

The system must distinguish between:

### Requirement

Example:

> Embedded Systems for section ECE-2401 requires 40 sessions of 60 minutes during the semester.

### Actual schedule

Example:

> Embedded Systems for ECE-2401 occurs on 2026-08-03 from 09:00–10:00 in Block 36 Room 301.

The generator maps requirements into actual schedule entries.

At the end of generation, the system must verify that every assignment's required session count has been satisfied exactly, unless an explicitly supported partial-generation mode is enabled.

---

## 9. Hard Constraints

Hard constraints are conditions that must never be violated in an approved timetable.

Initial candidate list:

1. Faculty clash prevention.
2. Section clash prevention.
3. Room clash prevention.
4. Room capacity must satisfy section strength.
5. Required room type must match.
6. BYOD requirement must be satisfied when applicable.
7. Class duration must fit available consecutive time intervals.
8. Class cannot be placed on blocked/non-teaching dates.
9. Faculty must be available if faculty availability constraints are supported.
10. Room capability/tag requirements must be satisfied.
11. Room must be available if room availability constraints are supported.
12. Assignment session count must be satisfied.
13. Every generated entry must reference valid master data.
14. Published timetable must not contain hard-constraint violations.

The exact final hard-constraint catalog must be confirmed against client requirements.

---

## 10. Soft Constraints

Soft constraints improve timetable quality but may be traded off when necessary.

Initial candidate list:

1. Balance student daily workload.
2. Balance faculty daily workload.
3. Avoid excessive consecutive classes.
4. Avoid excessive gaps between classes where practical.
5. Spread repeated sessions of the same subject across the week.
6. Avoid highly uneven subject distribution across working days.
7. Respect configurable preferred time ranges.
8. Prefer at least one afternoon free interval for each section within the configured lunch/break window.
9. Avoid unnecessary under-utilization of rooms.
10. Avoid undesirable first/last-slot patterns if configured.
11. Prefer balanced day-to-day workloads.

Each soft rule must be represented in a measurable way, with a configurable weight or score contribution.

Do not describe a soft rule only in natural language. Define how the engine measures it.

---

## 11. Balance Objective

A key product goal is balanced workload.

The system should avoid schedules where, for example:

```text
Monday    10 classes
Tuesday    1 class
Wednesday  2 classes
Thursday   8 classes
Friday     1 class
```

when a better feasible distribution exists.

The same principle applies to faculty workloads.

The exact thresholds and optimization weights should be configurable rather than hard-coded without approval.

---

## 12. Feasibility Checks

Before running the expensive generation process, perform a pre-generation feasibility analysis.

It should identify obvious impossible situations such as:

- insufficient total scheduling capacity,
- insufficient compatible room capacity,
- impossible lab demand,
- required duration that cannot fit any available interval,
- assignments requiring unavailable resources,
- impossible workload concentration on restricted days.

When generation is infeasible, the system must provide actionable diagnostics rather than a generic "generation failed" message.

Example:

```text
Generation cannot proceed.

Reason:
Section ECE-2401 requires 48 teaching hours, but only 40 compatible
hours are available after blocked dates and room restrictions.

Affected assignment:
Embedded Systems Lab
```

Diagnostics should identify the affected scope whenever practical.

---

## 13. Scheduling Engine Contract

The scheduling engine must be a domain-level component, independent from React and HTTP concerns.

Conceptual input:

```text
semester
calendar
working_days
base_time_slots
rooms
faculty
subjects
sections
teaching_assignments
constraints
```

Conceptual output:

```text
entries
hard_violations
soft_score
statistics
warnings
feasibility_diagnostics
```

The implementation may use a dedicated optimization/constraint solver. ML is not required for v1.

A CP-SAT or comparable constraint optimization approach is preferred over an ad-hoc collection of greedy loops when requirements justify it.

---

## 14. Independent Validation

The generated timetable must be validated by a validator that is logically separate from the generation procedure.

Validator responsibilities include:

- hard-constraint verification,
- session-count verification,
- room compatibility verification,
- faculty/section/room collision checks,
- date/calendar compliance,
- malformed or orphaned references,
- duplicate schedule entry detection.

The principle is:

> Do not trust the generator simply because it claims success.

Any manual edit to a timetable must trigger revalidation before approval/publishing.

---

## 15. Timetable Lifecycle

### 15.1 Draft

Generated or manually assembled but not yet approved.

### 15.2 Review

Admin/reviewer inspects schedule and validation/optimization diagnostics.

### 15.3 Manual edit

Authorized user may change date, time, room, faculty/assignment linkage where business rules permit.

### 15.4 Revalidation

Every edit must re-run relevant hard-constraint checks.

### 15.5 Approval

An authorized user explicitly confirms the version.

### 15.6 Publishing

Published timetable becomes the active regular schedule for consumers.

### 15.7 Versioning

A new revision must create or reference a new version rather than destroying traceability.

---

## 16. Extra Classes and Exceptions

The regular generator should not be rerun every time a one-off operational change is required.

Examples of exceptions:

- extra class,
- make-up session,
- rescheduled class,
- one-time Saturday class,
- room change for a specific date.

These should be managed through an exception/extra-class flow.

Exception creation must still obey validation rules relevant to that occurrence.

The final effective schedule for a day is the combination of:

```text
Regular Timetable
+ Approved Exceptions
+ Calendar Changes / Cancellations
```

---

## 17. Import Workflow

Supported import flow:

```text
CSV / Excel
    ↓
File parsing
    ↓
Schema validation
    ↓
Domain validation
    ↓
Preview / error report
    ↓
Admin confirmation
    ↓
Database persistence
```

Schema validation checks:

- required columns,
- data types,
- formatting,
- duplicate rows where relevant,
- missing required values.

Domain validation checks:

- referenced faculty exists,
- referenced subject exists,
- referenced section exists,
- room properties are coherent,
- durations are valid,
- values satisfy business rules.

Invalid imports must not partially corrupt the database.

Prefer transactional or staged-import behavior.

---

## 18. User Interface Modules

Minimum expected admin screens:

1. Dashboard / system summary.
2. Faculty management.
3. Subject management.
4. Section management.
5. Room management.
6. Semester management.
7. Academic calendar management.
8. Time-slot management.
9. Teaching assignment management.
10. Constraint management.
11. Import center.
12. Feasibility / pre-generation check.
13. Timetable generation screen.
14. Draft timetable view.
15. Manual timetable editor.
16. Validation results / diagnostics.
17. Timetable version/history view.
18. Approval / publishing screen.
19. Extra class / exception manager.
20. Published timetable views.
21. Export/print center.

The UI should make system state obvious. In particular, the user must be able to tell whether a timetable is draft, approved, or published.

---

## 19. Security and Data Integrity

Minimum principles:

- authenticated access,
- role-based authorization,
- server-side validation,
- transactional writes for critical operations,
- audit logging for important timetable mutations,
- no client-only enforcement of business rules,
- no publication of invalid timetables,
- safe import handling,
- protected administrative endpoints.

Critical domain rules must be enforced on the backend/domain layer, not only through frontend form validation.

---

## 20. Architecture Direction

Preferred v1 stack:

```text
Frontend: React
Backend: FastAPI / Python
Database: PostgreSQL (Neon-compatible deployment)
Scheduling: Python constraint/optimization layer, likely OR-Tools CP-SAT
```

The exact frontend build tooling may be selected during Phase 1, but it must remain compatible with the architecture and deployment plan.

### Architecture rule

Keep these concerns separate:

```text
HTTP/API
    ↓
Application services
    ↓
Domain model
    ↓
Scheduling / validation / optimization
    ↓
Persistence
```

The solver must not know about React, HTTP routes, or UI state.

---

## 21. Testing Requirements

Testing is mandatory, not cleanup work.

Minimum categories:

- unit tests for domain rules,
- unit tests for validators,
- unit tests for scoring functions,
- solver fixture tests,
- integration tests for import and persistence,
- API tests,
- end-to-end tests for critical admin flows,
- regression tests for every discovered scheduling bug.

The project must contain deterministic fixture datasets for:

- simple successful generation,
- multi-hour classes,
- room constraints,
- BYOD constraints,
- lab constraints,
- workload balancing,
- blocked dates,
- impossible inputs,
- manual conflict creation,
- extra classes.

---

## 22. Observability and Diagnostics

Generation attempts should retain enough metadata to understand what happened.

Useful metadata may include:

- number of assignments,
- sessions requested,
- sessions scheduled,
- hard violations,
- soft score,
- generation duration,
- feasibility diagnostics,
- solver status,
- warnings.

Do not log sensitive data unnecessarily.

---

## 23. Error Handling Principles

Errors must be actionable.

Bad:

> Timetable generation failed.

Better:

> No feasible placement exists for Embedded Systems Lab for section ECE-2401 because all compatible lab intervals are occupied or blocked.

The UI should distinguish:

- input errors,
- domain validation errors,
- feasibility failures,
- generation failures,
- manual edit conflicts,
- authorization failures,
- infrastructure failures.

---

## 24. Non-negotiable Product Principles

1. Never publish a timetable containing a known hard-constraint violation.
2. Never let manual edits silently bypass validation.
3. Do not mix regular recurring schedule generation with one-off extra-class operations.
4. Keep teaching requirements separate from concrete scheduled occurrences.
5. Preserve timetable versions and important changes.
6. Treat imported data as untrusted until validated.
7. Keep scheduling logic independent from UI/API logic.
8. Prefer explainable, deterministic domain rules over opaque behavior.
9. Do not invent missing business rules. Make them configurable or explicitly flag them as unresolved requirements.
10. Do not declare a phase complete without running the required tests and acceptance checks.

---

## 25. Open Requirements That Must Be Confirmed Before Production

The implementation agent must not silently decide these if the client has not approved them:

- exact maximum daily faculty teaching hours,
- exact maximum daily section teaching hours,
- maximum consecutive classes,
- minimum/maximum subject frequency per week,
- preferred day/time patterns,
- faculty availability rules,
- room availability rules,
- whether Saturday can be used for regular scheduling,
- exact handling of duty leave,
- treatment of university events,
- exact holiday/working-day authority workflow,
- whether an assignment's required sessions are defined per semester, per week, or both,
- whether some subjects have mandatory weekly frequency,
- whether labs must always be contiguous,
- whether breaks are global or per section/faculty/room,
- whether a room can host different class types,
- whether faculty can teach different sections simultaneously under any special arrangement,
- exact publishing permissions,
- exact export formats.

When these remain unknown, represent them as configurable settings or clearly documented TODOs rather than arbitrary constants.

---

## 26. Definition of Success

A successful v1 allows an admin to:

1. configure semester and calendar,
2. import or enter valid master data,
3. create teaching assignments,
4. configure constraints,
5. run feasibility checks,
6. generate a semester timetable,
7. inspect diagnostics and quality score,
8. manually edit the draft,
9. revalidate it,
10. approve and publish it,
11. add exceptional one-off classes,
12. retrieve faculty/section/room schedules,
13. retain version history,
14. export or print the published timetable.

The system must fail safely when no valid timetable exists.

---

## 27. Agent Instruction

This document is the product source of truth.

Before implementing a feature:

1. Read this document.
2. Read the active phase specification.
3. Inspect existing code and tests.
4. Do not invent conflicting requirements.
5. Preserve existing behavior unless the active phase explicitly changes it.
6. Prefer the smallest correct implementation that satisfies the specification.
7. Add tests for important business behavior.
8. Update implementation documentation when architecture or contracts materially change.
9. At the end of the phase, report exactly what is complete, what is unverified, and what remains blocked.

A phase is not complete merely because the code compiles.
