# Implementation Architecture

**Status:** Proposed (initialization, pre-Phase-1)
**Authority:** `MASTER_SPEC.md` is the product source of truth. This document describes *how* the
specified product will be built. It must never be used to redefine *what* the product does.
Technical decisions and their rationale live in `docs/DECISIONS.md`.

---

## 1. Layering

Dependency direction is strictly downward. No layer may import from a layer above it.

```text
              ┌──────────────────────────────┐
   React SPA  │ presentation (no scheduling) │
              └──────────────┬───────────────┘
                             │ HTTP / JSON (OpenAPI)
              ┌──────────────▼───────────────┐
   FastAPI    │ api/       routers, DTOs, auth deps
              ├──────────────────────────────┤
              │ services/  use-cases, transactions, authz
              ├──────────────────────────────┤
              │ scheduling/ feasibility, solver, materializer
              │ validation/ independent validator
              │ scoring/    soft-constraint scorers
              ├──────────────────────────────┤
              │ domain/    pure entities + rules (no I/O)
              ├──────────────────────────────┤
              │ repositories/ + db/  SQLAlchemy, Alembic
              └──────────────────────────────┘
                             │
                      PostgreSQL (Neon)
```

Enforced import rules (checked by lint config in Phase 1):

| Package | May import | Must NOT import |
| --- | --- | --- |
| `domain/` | stdlib only | fastapi, sqlalchemy, ortools, pydantic models of the API layer |
| `validation/`, `scoring/` | `domain/` | fastapi, sqlalchemy, ortools |
| `scheduling/solver/` | `domain/`, `ortools` | fastapi, sqlalchemy |
| `services/` | `domain/`, `scheduling/`, `validation/`, `scoring/`, `repositories/` | fastapi request objects |
| `api/` | `services/`, DTOs | ortools, sqlalchemy session internals |

`ortools` is imported in exactly one package: `scheduling/solver/`. Swapping the solver must not
touch the domain, the validator, or the API.

---

## 2. Backend structure

```text
backend/
  app/
    core/            config, settings, security, error types, logging
    api/
      v1/            routers (one module per resource), dependencies, DTO schemas
    services/        master_data, calendar, timegrid, assignments, constraints,
                     imports, generation, review, exceptions, publishing, exports
    domain/
      entities/      Faculty, Subject, Section, Room, TimeSlot, Semester,
                     OperationalDay, TeachingAssignment, RoomRequirement,
                     WeeklyPlacement, TimetableEntry
      constraints/   registry, typed configs, HARD/SOFT catalog
      contracts/     SchedulingProblem, GenerationResult, ValidationReport,
                     FeasibilityReport  (plain dataclasses)
      rules/         pure predicates: room compatibility, contiguity, capacity
    scheduling/
      problem_builder.py    persistence/DTO -> SchedulingProblem
      feasibility/          cheap pre-generation analysis (no solver)
      solver/               CP-SAT weekly-pattern model  <-- only ortools import
      materializer/         weekly pattern -> dated entries + reconciliation
    validation/      independent hard/soft checks over dated entries
    scoring/         measurable soft-constraint scorers
    repositories/    SQLAlchemy data access, one module per aggregate
    db/              engine, session, ORM models, alembic/
    imports/         csv/xlsx parsers, staged import pipeline
  tests/
    unit/  fixtures/  integration/  api/  solver/
```

### Domain / service boundary

- `domain/` holds data and rules that are true regardless of storage or transport. Pure functions,
  frozen dataclasses, no side effects, fully unit-testable without a database.
- `services/` own transactions, authorization, and orchestration. A service is the only place that
  may combine repository writes with engine calls. Every mutating service method runs in one
  transaction and emits an audit record.

---

## 3. The scheduling engine

The engine is split into three independently testable stages. This split is the central
architectural decision of the project; see `DECISIONS.md` T-001 and T-002.

### Stage A — Weekly pattern solver (CP-SAT)

The solver reasons about **one canonical teaching week**, not about ~90 individual dates.

Decision: for each teaching assignment, choose a set of weekly placements
`(day_of_week, start_slot_sequence, room_id)`.

Hard constraints modelled in CP-SAT:

- no two placements share a `(day_of_week, slot, faculty)` triple
- no two placements share a `(day_of_week, slot, section)` triple
- no two placements share a `(day_of_week, slot, room)` triple
- `room.capacity >= section.strength`
- room type / BYOD / capability tags satisfy the assignment's room requirement
- allowed-room whitelist and fixed-room restrictions respected
- a multi-slot session occupies contiguous compatible slots (see §5)
- placements only in slots on teachable weekdays, and within declared faculty/room availability

Objective: weighted sum of the soft-constraint penalties in §6.

`MASTER_SPEC.md` §5.11 explicitly permits "date or recurring pattern representation", which is
what makes this legal. Rationale for choosing it: §4 below.

### Stage B — Calendar materializer (pure, deterministic, no solver)

Expands each weekly placement across every **approved operational teaching day** whose
`day_of_week` matches, producing dated `TimetableEntry` records. It then reconciles delivered
session counts against `required_sessions` per assignment and applies the configured
session-count policy, producing either a clean result or structured `make_up_required` warnings.

This stage contains no search. It is ordinary code with exhaustive unit tests.

### Stage C — Independent validator

Consumes **dated entries plus master data plus the operational calendar** and re-derives every
hard-constraint check from scratch. It never reads solver state and never trusts the solver's
status flag.

The independence here is real, not nominal: the solver reasons over weekday×slot, the validator
reasons over date×clock-time. A materialization bug — a placement expanded onto a blocked date, an
off-by-one in a contiguous run, a session-count drift — is invisible to the solver and caught by
the validator. The validator also runs against hand-written fixtures and manually edited drafts,
which is what `MASTER_SPEC.md` §14 requires.

Service-layer gate: `ValidationReport.is_valid == False` blocks approval and publishing
unconditionally (`MASTER_SPEC.md` §24.1).

### Stage 0 — Feasibility analysis (before A)

Cheap arithmetic checks that run without the solver and produce actionable diagnostics in the shape
of `MASTER_SPEC.md` §12:

1. per-section required slot-units vs available weekly slot-units × teaching weeks
2. per-faculty required vs available slot-units
3. per-capability-class room supply vs demand (type + BYOD + minimum capacity)
4. duration fit: does any contiguous run of the required length exist on any teachable weekday?
5. allowed-room whitelist non-empty and compatible with the requirement
6. master-data integrity: no inactive or dangling references
7. calendar sanity: at least one teachable day; per-weekday teaching-day counts

Each issue carries `{severity, code, message, scope, required, available}` so the UI can name the
affected assignment and resource instead of reporting a generic failure.

---

## 4. Why a weekly pattern rather than direct dated placement

A realistic instance has on the order of 60 sections × 8 assignments × 40 sessions ≈ 19,000
sessions, each choosing among ~90 dates × ~7 slots × ~80 rooms. A monolithic CP-SAT model over
`(session, date, slot, room)` is unlikely to be tractable and would be hostile to explain when it
fails.

The weekly formulation reduces the decision space by roughly three orders of magnitude, matches how
universities actually publish timetables ("Mon 09:00 Embedded Systems, 36-301"), makes the
per-section afternoon-break objective naturally expressible, and keeps the calendar's irregularity
in deterministic code where it can be tested exhaustively.

**Known cost:** exact per-semester session counts cannot be guaranteed by weekly repetition alone,
because blocked dates fall unevenly across weekdays (13 Mondays but 11 Tuesdays). This is a
material interaction between hard constraint #12 and open requirement §25 and must be resolved
before Phase 2 begins — see `DECISIONS.md` T-002 and Open Question OQ-1.

**Escape hatch:** assignments that genuinely need date-specific placement are flagged
non-recurring and placed by a bounded second pass over concrete dates. Detailed design deferred to
Phase 2.

---

## 5. Time modelling and contiguity

There is no global slot duration. A semester owns an ordered base grid per weekday; slots carry
explicit `start_time`, `end_time`, `duration_minutes`, and a `sequence` index. Institutions using
50-minute periods are supported because the configured official timings are stored verbatim.

Contiguity is **not** "sequence + 1". Two slots may be adjacent in sequence yet separated in time
(11:00–11:50 then 12:00–12:50 leaves a 10-minute gap). A run of slots is contiguous when:

- sequence indices are consecutive, **and**
- `next.start_time - prev.end_time <= max_contiguity_gap_minutes` (configurable, default 0)

A session of duration *D* is placed on the shortest contiguous run whose summed duration is at
least *D*, and whether contiguity is mandatory is a per-assignment flag driven by configuration,
not a hardcoded assumption (`MASTER_SPEC.md` §25).

---

## 6. Soft constraints — measurable definitions

Every soft rule has a numeric definition and a configurable weight. Natural-language-only rules are
not acceptable as a scheduling contract (`MASTER_SPEC.md` §10).

| Code | Measure (per weekly pattern) |
| --- | --- |
| `SECTION_DAILY_BALANCE` | Σ over sections of (peak day slot-count − target), target = ceil(total ÷ teaching weekdays) |
| `FACULTY_DAILY_BALANCE` | same shape, per faculty |
| `SUBJECT_SPREAD` | Σ excess sessions of the same assignment placed on the same weekday |
| `CONSECUTIVE_BURDEN` | Σ occupied slots in any run longer than `max_consecutive_slots` |
| `IDLE_GAPS` | Σ idle slots strictly between a section's first and last occupied slot, **excluding** slots credited to `AFTERNOON_BREAK` |
| `AFTERNOON_BREAK` | per (section, weekday): 0 if ≥1 free base slot lies in the configured afternoon window; else penalty. Contiguous free minutes up to `target_break_minutes` earn additional credit |
| `ROOM_OVERSIZE` | Σ max(0, room.capacity − section.strength − `capacity_slack`) |
| `EDGE_SLOTS` | penalty per occupied first/last slot of a day, when enabled |

**Objective conflict to handle deliberately:** an afternoon break *is* an idle gap. If
`IDLE_GAPS` counted it, the two objectives would cancel. The exclusion in the `IDLE_GAPS` row is
therefore load-bearing and must be covered by a regression test.

The afternoon break is per section, is a soft penalty only, and is never implemented as a
universally blocked interval (`MASTER_SPEC.md` §6.4, `DECISION_LOG.md` D-003).

---

## 7. Constraint configuration

Constraints are typed, not free text. A registry maps each constraint `code` to:

- category (`HARD` / `SOFT`) — fixed by the registry, never flipped by configuration data
- a JSON Schema for its `config` payload, validated on write
- scope kind (`GLOBAL`, `SEMESTER`, `SECTION`, `FACULTY`, `ROOM`, `ASSIGNMENT`)
- default weight and default enabled state

Unresolved institutional rules (maximum daily hours, maximum consecutive classes, Saturday usage,
subject frequency) become registry entries with documented defaults and are surfaced in the
constraint UI. They are never inlined as constants (`MASTER_SPEC.md` §25, `AGENT_WORKFLOW.md`).

---

## 8. API structure

Versioned under `/api/v1`. Resource routers mirror the domain; long operations are asynchronous.

```text
/auth/*                                   login, refresh, me
/faculty  /subjects  /sections  /rooms    master-data CRUD (+ deactivate)
/semesters                                CRUD, weekday policy
/semesters/{id}/calendar-events           events and ranges
/semesters/{id}/operational-days          derived candidates, overrides, confirm
/semesters/{id}/time-slots                base grid CRUD + grid validation
/assignments                              teaching assignments, room requirements
/constraints                              registry, effective settings
/imports                                  upload, preview, errors, commit
/semesters/{id}/feasibility               POST -> FeasibilityReport
/semesters/{id}/generate                  POST -> 202 + generation_run id
/generation-runs/{id}                     status, diagnostics, statistics
/timetables /versions/{id}                container + snapshots
/versions/{id}/entries                    read + manual edit
/versions/{id}/validate                   POST -> ValidationReport
/versions/{id}/approve  /publish          gated status transitions
/exceptions                               extra classes, cancellations, room changes
/schedules/faculty|section|room           effective consumer views
/exports/*                                print / spreadsheet / PDF
/audit                                    audit trail
```

Generation returns `202 Accepted` with a run id and is polled, so a multi-minute solve cannot be
killed by an HTTP timeout. v1 runs it as an in-process background task with run state persisted in
the database; no external queue or broker is introduced unless measurement justifies it
(`MASTER_SPEC.md` §10 / prompt §10).

---

## 9. Frontend

React + TypeScript + Vite. The build tool is a Phase 1 choice permitted by `MASTER_SPEC.md` §20.

- **Routing:** React Router, one route per admin module from `MASTER_SPEC.md` §18.
- **Server state:** TanStack Query. The server is the single source of truth; there is no
  client-side mirror of domain rules.
- **Forms:** React Hook Form + Zod for input shape only. Zod never encodes a scheduling rule —
  every business rule is enforced server-side (`MASTER_SPEC.md` §19).
- **API client:** TypeScript types generated from FastAPI's OpenAPI document, so the contract cannot
  drift silently.
- **Structure:** `src/features/<module>/{api,components,hooks,types}`, shared shell in `src/app/`,
  primitives in `src/components/`.
- **Status visibility:** a persistent version banner renders `DRAFT / UNDER_REVIEW / APPROVED /
  PUBLISHED`. A user must never be unsure which they are looking at (`MASTER_SPEC.md` §18).
- **The timetable grid is a presentation component.** It renders DTOs and reports edit intent. It
  computes no conflicts, no scores, and no placements.

Screens follow the 21 modules in `MASTER_SPEC.md` §18; Phase 1 delivers items 1–11.

---

## 10. Boundaries that must hold

1. The UI contains no scheduling logic.
2. The API layer contains no optimization algorithm.
3. The database is not a source of hidden scheduling rules. Where a database constraint duplicates a
   domain rule it exists only as a defence-in-depth net, and its error is translated into a domain
   diagnostic — see `DECISIONS.md` T-006.
4. The scheduling engine never imports React, HTTP, or ORM types.
5. The validator is independently testable against fixtures the generator never produced.
6. Business rules are explicit, named, and discoverable through the constraint registry.
7. No file mixes unrelated responsibilities; one aggregate per repository/service module.

---

## 11. Testing strategy

| Level | Target |
| --- | --- |
| unit / domain | room compatibility, contiguity, capacity, calendar derivation |
| unit / validation | each hard check, in isolation, on hand-built timetables |
| unit / scoring | each scorer, including the gap-vs-break interaction |
| solver fixtures | the 15 datasets in `PHASE_2.md`, deterministic via fixed seed |
| materializer | blocked-date skipping, uneven weekday counts, session reconciliation |
| integration | staged import atomicity, transactional writes, status transitions |
| api | authorization, validation errors, publish gating |
| e2e | fixture semester → feasibility → generate → edit → revalidate → approve → publish |
| regression | one permanent test per discovered scheduling bug |

Solver runs are seeded and time-limited so fixture tests are reproducible.

---

## 12. Observability

Every generation attempt persists a `generation_run`: counts of assignments and requested vs
scheduled sessions, hard-violation count, soft score and its breakdown, solver status, wall time,
seed, objective-weight hash, warnings, and feasibility diagnostics. This is what makes a failed or
poor-quality run explainable after the fact (`MASTER_SPEC.md` §22). Personal data is not logged.
