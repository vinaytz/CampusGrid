# Technical Decisions

**Status:** Proposed (initialization, pre-Phase-1)

## How this file relates to the others

| File | Owns |
| --- | --- |
| `MASTER_SPEC.md` | product requirements — the source of truth |
| `docs/DECISION_LOG.md` | **product** decisions confirmed with the client (D-001 …) |
| `docs/DECISIONS.md` (this file) | **technical/implementation** decisions (T-001 …) |

`DECISION_LOG.md` is left intact and unmodified. Product and technical decisions are kept in
separate files so that an implementation choice can never be mistaken for a client-approved
requirement (`MASTER_SPEC.md` §27, prompt §16).

A technical decision may never contradict a product decision. Where one appears to, it is escalated
as an open question instead of being resolved unilaterally.

---

## T-001 — Two-layer scheduling: weekly-pattern solver plus calendar materializer

**Decision.** CP-SAT solves a canonical teaching week producing `WeeklyPlacement` records. A separate
deterministic materializer expands those placements across approved operational teaching days into
dated `timetable_entry` rows.

**Why.** A monolithic model over `(session, date, slot, room)` for a realistic instance (~19,000
sessions × ~90 dates × ~7 slots × ~80 rooms) is unlikely to be tractable and is hard to explain when
it fails. The weekly formulation cuts the decision space by roughly three orders of magnitude,
matches how timetables are actually published, makes the per-section afternoon-break objective
directly expressible, and confines calendar irregularity to deterministic, exhaustively testable
code.

**Permitted by.** `MASTER_SPEC.md` §5.11 — "date **or recurring pattern** representation".

**Cost.** Exact per-semester session counts are not guaranteed by weekly repetition alone; see T-002.
Assignments needing genuine date-specific placement are flagged `is_recurring = false` and handled by
a bounded second pass (Phase 2 design detail).

**Status.** Proposed. Confirm before Phase 2.

---

## T-002 — Session-count reconciliation is explicit, not implicit

**Decision.** The materializer computes delivered vs required sessions per assignment and applies a
configured `session_count_policy`. Any shortfall or surplus is reported as a structured warning with
the affected assignment named. No silent rounding.

**Why.** Blocked dates fall unevenly across weekdays — a semester can contain 13 Mondays and 11
Tuesdays — so a fixed weekly pattern cannot hit an exact per-semester count for every assignment.
Hard constraint #12 and `MASTER_SPEC.md` §8 require exact satisfaction, while §25 leaves the *basis*
of `required_sessions` (per semester, per week, or both) unresolved. Those two facts interact, and
the interaction changes the solver formulation.

**Consequence.** OQ-1 is a genuine blocker for Phase 2. It does not block Phase 1: `required_sessions`
and `session_duration_minutes` are stored as given, and a `session_count_basis` column is added only
once the answer is known.

**Status.** Open — depends on OQ-1.

---

## T-003 — Independence of the validator comes from a different representation

**Decision.** The validator consumes dated entries plus master data plus the operational calendar and
re-derives every hard check from scratch. It never reads solver state or the solver's status flag.

**Why.** The solver reasons over weekday × slot; the validator reasons over date × clock time. A
materialization defect — expansion onto a blocked date, an off-by-one in a contiguous run, session
drift — is structurally invisible to the solver and caught by the validator. This makes
`MASTER_SPEC.md` §14's "do not trust the generator" a real property rather than a duplicated check.

**Enforcement.** `ValidationReport.is_valid == False` blocks approve and publish at the service layer,
unconditionally.

**Status.** Accepted.

---

## T-004 — `timetable` is a container, `timetable_version` is the snapshot

**Decision.** `timetable` holds one row per semester plus a pointer to the published version.
`timetable_version` holds the lifecycle status, score, and lineage. `timetable_entry` references
`timetable_version_id`.

**Why.** `MASTER_SPEC.md` §5.10 gives `timetable` a `version_id` while §5.13 defines
`TimetableVersion` separately and §5.11 attaches entries to `timetable_id` — which would create one
`timetable` row per version and leave two tables describing one concept. The container/snapshot split
keeps both named entities meaningful, gives "the current published timetable for this semester" a
single stable id, and preserves version history without duplication.

**Boundary.** This is a modelling refinement, not a requirements change. The product concepts of
Timetable and Timetable Version are preserved exactly as specified.

**Status.** Proposed. Low risk; flag if the client's own vocabulary differs.

---

## T-005 — Contiguity is defined by clock time, not by sequence index alone

**Decision.** A run of slots is contiguous when sequence indices are consecutive **and**
`next.start_time − prev.end_time <= max_contiguity_gap_minutes` (configurable, default 0).

**Why.** With 50-minute periods, slots can be consecutive in sequence yet separated in time
(11:00–11:50 then 12:00–12:50 leaves 10 minutes). Treating index adjacency as contiguity would place
a "3-hour contiguous lab" across a real break. `MASTER_SPEC.md` §7 requires genuinely contiguous
placement.

**Status.** Accepted.

---

## T-006 — Database exclusion constraints are a net, never the rule source

**Decision.** If PostgreSQL `EXCLUDE … USING gist` constraints are used to make double-booking
physically impossible, they are applied **only to entries belonging to published versions**, and any
violation they raise is translated into a domain diagnostic before it reaches the caller.

**Why.** Two rules pull against each other. Prompt §15 and `MASTER_SPEC.md` §20 forbid the database
becoming a source of hidden scheduling rules. But `PHASE_3.md` §3 gates *approval and publishing* —
not draft saves — which means a draft must be allowed to hold a conflicting edit long enough for the
UI to show the diagnostic. A blanket exclusion constraint would make that impossible. Scoping it to
published rows satisfies both: the domain validator stays authoritative, and an invalid timetable
still cannot reach publication.

**Status.** Proposed. May be dropped entirely in favour of validator-only enforcement; decide in
Phase 4 with measurements.

---

## T-007 — Generation is asynchronous from the first API design

**Decision.** `POST /semesters/{id}/generate` returns `202 Accepted` with a `generation_run` id.
Clients poll `GET /generation-runs/{id}`. Run state lives in the database.

**Why.** A semester solve can take minutes; a synchronous endpoint would be killed by proxy or
gateway timeouts, and retrofitting async later would break the frontend contract. Persisting run
state also delivers the observability required by `MASTER_SPEC.md` §22 for free.

**Scope limit.** v1 runs the task in-process. No Celery, Redis, or external broker is introduced
until measurement justifies it (`MASTER_SPEC.md` §10).

**Status.** Proposed.

---

## T-008 — Soft constraints must be numerically defined; the gap/break conflict is explicit

**Decision.** Every soft rule has a formula and a configurable weight (see `ARCHITECTURE.md` §6).
The `IDLE_GAPS` measure explicitly **excludes** slots credited to `AFTERNOON_BREAK`.

**Why.** An afternoon break *is* an idle gap. Without the exclusion the two objectives cancel and the
generator would silently stop producing breaks while both scorers appeared to work. This interaction
carries a dedicated regression test.

**Status.** Accepted.

---

## T-009 — Typed constraint registry; category is code-owned

**Decision.** Each constraint `code` is registered in application code with its category
(`HARD`/`SOFT`), a JSON Schema for its `config`, its scope kind, and defaults. `config` is validated
on write. Configuration data cannot change a constraint's category.

**Why.** `MASTER_SPEC.md` §5.9 requires machine-readable semantics, and §10 forbids silently
converting soft rules to hard or the reverse. If category lived only in data, one row edit could turn
a preference into a publication blocker.

**Status.** Accepted.

---

## T-010 — Python 3.14 pins OR-Tools to ≥ 9.15

**Decision.** Pin `ortools >= 9.15.6755`. Verify `from ortools.sat.python import cp_model` imports
successfully as the first task of Phase 1, before any solver work is scheduled.

**Why.** The only interpreter on this machine is Python 3.14.5. PyPI exposes exactly one
cp314-compatible OR-Tools build (9.15.6755); no earlier version has a cp314 wheel, so there is no
fallback if that build is defective. Every other core dependency (FastAPI, Pydantic 2, SQLAlchemy 2,
Alembic, psycopg 3, openpyxl, pytest) resolves for 3.14.

**Contingency.** If the wheel proves unusable, pin the project to Python 3.12 or 3.13 via a
project-local interpreter. `ARCHITECTURE.md` §1 confines `ortools` to `scheduling/solver/`, so the
blast radius of either outcome is one package.

**Status.** Verified against the package index; import not yet executed.

---

## T-011 — Import uses staged rows, not streaming inserts

**Decision.** Uploads are parsed into `import_row` staging records, validated for schema and then
domain references, previewed, and committed in a single transaction only when the batch is
`VALIDATED` with zero invalid rows.

**Why.** `MASTER_SPEC.md` §17 requires that an invalid import cannot partially corrupt the database
and prefers staged behaviour. Staging also makes the actionable per-row error report a natural
by-product rather than a separate mechanism.

**Status.** Accepted.

---

## T-012 — Frontend types are generated from OpenAPI

**Decision.** Generate TypeScript types from FastAPI's OpenAPI document. Zod validates input shape
only; it never encodes a scheduling rule.

**Why.** Hand-written client types drift from the server and the drift is discovered in production.
Generation makes contract violations a build failure. Duplicating business rules in Zod would create
the second source of truth that `AGENT_WORKFLOW.md` prohibits.

**Status.** Proposed.

---

## T-013 — No pandas for imports

**Decision.** Use the standard library `csv` module plus `openpyxl`.

**Why.** Import volumes are small (master data, not analytics) and pandas would add a large
dependency with no benefit. `MASTER_SPEC.md` §10 / prompt §10: do not introduce infrastructure
without justification.

**Status.** Proposed.

---

# Open Questions / Unresolved Decisions

Listed only where the answer materially changes implementation. No institutional rule is invented
here; each unknown becomes configuration with a documented default
(`MASTER_SPEC.md` §25, §24.9).

| # | Question | Impact | Blocks | Recommendation |
| --- | --- | --- | --- | --- |
| **OQ-1** | Is `required_sessions` per semester, per week, or both? | **Highest.** Determines the solver formulation and whether exact session counts are achievable at all — see T-001/T-002 | **Phase 2** | Store both: a per-week frequency the solver targets, and a per-semester total the materializer reconciles against. Needs client confirmation |
| **OQ-2** | When weekday counts differ (13 Mondays, 11 Tuesdays), is a small shortfall acceptable with a make-up warning, or must the count be exact? | High. Decides whether hard constraint #12 is satisfiable by weekly repetition | **Phase 2** | Configurable `session_count_policy`: `EXACT` \| `ALLOW_SHORTFALL_WITH_MAKEUP` \| `ALLOW_SURPLUS_TRIM`. Default `ALLOW_SHORTFALL_WITH_MAKEUP` |
| **OQ-3** | Must labs always be contiguous? | Medium. Changes placement search | Phase 2 | Per-assignment `requires_contiguous`, default `true` |
| **OQ-4** | Maximum daily teaching hours per faculty and per section; maximum consecutive classes | Medium. Hard limits vs soft penalties behave very differently | Phase 2 | Registry constraints, **soft** by default, promotable to hard only on written client instruction |
| **OQ-5** | Can Saturday be used for regular scheduling? | Medium. Changes available capacity and feasibility maths | Phase 1 (calendar) | `semester.teaching_weekdays`; admin sets it per semester |
| **OQ-6** | Minimum/maximum subject frequency per week; mandatory weekly frequency for some subjects | Medium | Phase 2 | Optional per-assignment min/max weekly frequency, unset by default |
| **OQ-7** | Are faculty and room availability windows in v1 scope? | Medium. Two extra tables and extra hard constraints | Phase 1 (schema) | Design the schema to accept them; implement only on confirmation |
| **OQ-8** | Exact afternoon window and target break length | Low. Already soft | Phase 2 | Default window 12:00–15:00, target 60 min, both configurable |
| **OQ-9** | Duty-leave handling | Low for v1 | — | Represent as calendar events; no dedicated workflow until requested |
| **OQ-10** | Who may approve vs publish; is Reviewer a distinct v1 role? | Medium. Shapes the role model and audit trail | Phase 3 | Separate `approve` and `publish` permissions from the start; both default to ADMIN |
| **OQ-11** | Required export formats (print, XLSX, PDF?) | Low. Isolated | Phase 3 | Build print-friendly HTML plus XLSX; add PDF on request |
| **OQ-12** | May a room host class types other than its `room_type`? | Medium. Strict typing can make feasible instances infeasible | Phase 2 | Compatibility matrix in configuration; strict exact-match default |
| **OQ-13** | Can one faculty member teach two sections simultaneously under any arrangement (combined classes)? | Medium. Would weaken a hard constraint | Phase 2 | Not supported by default. If needed, model as a merged section rather than by relaxing the clash rule |
| **OQ-14** | Is Student/Section viewer access included in this deployment? | Low. Affects auth surface | Phase 3 | Role exists in the model; expose only on confirmation |
| **OQ-15** | Component library for the frontend (Tailwind + shadcn/ui vs MUI) | Low. Reversible early, expensive late | Phase 1 | Tailwind + shadcn/ui for control over dense timetable grids |

## Documentation conflicts found in the specification

Recorded for the spec owner; none were altered.

| # | Finding | Severity |
| --- | --- | --- |
| **X-1** | `MASTER_SPEC.md` has **two sections numbered 6.4** — "Lunch / afternoon break objective" (line 421) and "Exams" (line 439). Cross-references to "§6.4" are ambiguous | Cosmetic |
| **X-2** | §5.10/§5.11/§5.13 describe Timetable and TimetableVersion in a way that yields two tables for one concept — resolved as T-004 | Modelling |
| **X-3** | §5.7 TimeSlot lists no `semester_id`, but `PHASE_1.md` requires `Semester → Time Slots`. Resolved by adding `semester_id` | Trivial |
| **X-4** | Hard constraint #12 ("session count must be satisfied") plus §8 ("satisfied exactly") depend on §25's unresolved `required_sessions` basis — a hard rule resting on an open requirement | **Material** — OQ-1 |
| **X-5** | §2.2's first bullet is a prose statement separated from the list that follows | Cosmetic |
| **X-6** | Prompt §16 asks for `docs/DECISIONS.md`, while `docs/DECISION_LOG.md` already exists. Resolved by keeping both with distinct ownership (see header) — nothing deleted | Structural |
