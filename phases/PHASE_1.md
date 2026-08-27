# Phase 1 - Foundation, Data Model, Imports, and Calendar

## Objective

Build the trustworthy foundation of the timetable system. At the end of this phase, the application must be able to represent a semester and all scheduling inputs, validate them, persist them safely, and expose them through a usable admin interface.

Do **not** build timetable generation in this phase.

## Scope

### Backend

- Project structure.
- Configuration/environment management.
- PostgreSQL connection.
- Database migrations.
- Domain models/entities.
- Repository/data-access layer where appropriate.
- Authentication and role foundation.
- CRUD APIs for:
  - Faculty
  - Subject
  - Section
  - Room
  - Semester
  - Academic Calendar Event
  - Time Slot
  - Teaching Assignment
  - Constraint definitions/configuration
- Import APIs/services.
- Schema and domain validation.
- Transaction-safe persistence.

### Frontend

- Admin shell/navigation.
- Authentication flow.
- CRUD screens for master data.
- Semester setup screen.
- Academic calendar screen.
- Time-slot configuration screen.
- Teaching assignment screen.
- Constraint configuration screen.
- Import center with preview/errors.

## Required Data Relationships

At minimum:

```text
Faculty ───────┐
               ↓
Subject ─→ TeachingAssignment ←─ Section
               ↓
          scheduling requirement

Room ←──────── scheduling

Semester ─→ Calendar Events
Semester ─→ Time Slots
```

## Import Requirements

Support the project's agreed CSV/Excel formats. The import process must:

1. parse,
2. validate schema,
3. validate domain references,
4. show actionable errors,
5. avoid partial corruption,
6. persist only after confirmation or safe transactional processing.

## Calendar Requirements

Support:

- semester start/end date,
- weekday scheduling policy,
- candidate working-day calculation,
- admin confirmation/override of operational working days,
- blocked dates,
- event date/range,
- optional working-day overrides.

The system may calculate candidate working days, but admins control the final operational calendar.
Do not create a universal lunch-break block in the calendar. Lunch is a scheduling-quality preference handled by the future generation engine.

## Time Requirements

Do not create one global slot duration.

Support a configurable base time-grid using the institution's actual official timings. Assignments may have durations of 1 hour, 2 hours, 3 hours, or other configured durations and may span multiple consecutive base intervals.

Store room capabilities as structured tags/properties so future scheduling can select compatible rooms for labs, BYOD requirements, classroom types, and similar requirements. Do not hard-code room selection logic into the Phase 1 CRUD layer.

## Acceptance Criteria

- All master entities can be created, edited, viewed, and deactivated where appropriate.
- Foreign-key/domain integrity is enforced.
- Invalid imports produce actionable diagnostics.
- A teaching assignment clearly maps faculty + subject + section + workload requirement.
- A semester can have calendar exceptions.
- A semester can define base time intervals.
- No timetable-generation code is required to be complete in this phase.
- Automated tests cover core validation and persistence behavior.

## Do Not Build Yet

- timetable solver,
- optimization engine,
- publishing workflow,
- complex timetable editor,
- extra-class engine.

## Phase Exit Check

The team must be able to create a complete fixture semester and inspect every scheduling input required by the future generation engine.
