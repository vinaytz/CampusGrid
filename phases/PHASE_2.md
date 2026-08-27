# Phase 2 - Scheduling Engine, Feasibility, Validation, Optimization

## Objective

Build the core timetable engine as a domain-level component independent from UI and HTTP code.

At the end of this phase, deterministic fixture datasets must be able to produce valid semester schedules or actionable infeasibility diagnostics.

## Scope

### 1. Scheduling Domain

Create explicit domain structures for:

- scheduling requirements,
- available time intervals,
- resource availability,
- candidate placements,
- timetable entries,
- constraints,
- validation results,
- optimization metrics.

### 2. Hard Constraints

Implement and test at minimum:

- faculty collision prevention,
- section collision prevention,
- room collision prevention,
- room capacity,
- room type/tag compatibility,
- BYOD compatibility,
- blocked-date prevention,
- valid duration placement,
- required-session fulfillment,
- resource reference integrity.

### 3. Multi-hour Sessions

A multi-hour assignment must occupy compatible consecutive scheduling intervals when configured as contiguous.

Examples:

- 1-hour class = 1 base interval,
- 2-hour class = 2 consecutive intervals,
- 3-hour lab = 3 consecutive intervals.

### 4. Feasibility Analysis

Before or during generation, detect obvious impossible cases and expose:

- affected assignment,
- affected resource,
- relevant restriction,
- useful explanation.

### 5. Soft Constraints / Scoring

Create measurable scoring functions for workload balance and other agreed preferences.

Minimum initial quality dimensions:

- section daily workload balance,
- faculty daily workload balance,
- subject spread,
- consecutive-class burden,
- unnecessary gaps,
- afternoon break preference for sections,

The exact weights must be configurable.

### 6. Solver

Prefer a proper constraint optimization approach such as OR-Tools CP-SAT where appropriate.

Do not bury solver logic inside API routes.

### 7. Independent Validator

Build a validator that can inspect any timetable, including manually created fixture schedules.

It must not simply repeat the generator's internal success flag.

### 8. Metrics

Return at least:

- requested sessions,
- scheduled sessions,
- hard violations,
- soft score,
- warnings,
- generation duration/status.

## Solver Contract

Conceptual request:

```text
GenerateTimetableRequest
- semester
- calendar
- time slots
- faculty
- subjects
- sections
- rooms
- teaching assignments
- constraints
```

Conceptual result:

```text
GenerateTimetableResult
- entries
- validation result
- score
- warnings
- diagnostics
- solver status
```

## Testing Requirements

Create fixture datasets for:

1. very small valid schedule,
2. multiple sections,
3. room conflict,
4. faculty conflict,
5. section conflict,
6. room capacity restriction,
7. BYOD restriction,
8. lab requirement,
9. 2-hour session,
10. 3-hour session,
11. blocked dates,
12. afternoon-break preference,
13. balanced workload case,
14. deliberately infeasible case,
15. exact session-count verification.

The tests must prove hard constraints cannot be knowingly violated in a returned approved-quality solution.

## Acceptance Criteria

- The engine can consume domain data without depending on the frontend.
- Valid fixture datasets produce valid schedules.
- Invalid/infeasible fixtures produce useful diagnostics.
- Hard constraints are independently validated.
- Soft-quality score is measurable and reproducible.
- Session requirements are satisfied.
- Multi-hour sessions work correctly.
- Tests cover regression-prone edge cases.

## Do Not Build Yet

- full production timetable editor,
- approval workflow,
- publishing,
- complex user-facing reports.

The engine is the priority.
