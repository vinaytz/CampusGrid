# LLM Coding Agent Workflow

## Purpose

This file defines how the coding agent should operate on the timetable system.

## Source of Truth Order

When making implementation decisions, use this priority order:

1. Explicit user/client requirement.
2. `MASTER_SPEC.md`.
3. Current phase specification in `phases/`.
4. Existing implementation and tests.
5. Implementation documentation.
6. General engineering judgment.

Do not silently override a higher-priority source with a lower-priority assumption.

## Before Coding

1. Read `MASTER_SPEC.md`.
2. Read the active phase file.
3. Inspect the existing repository.
4. Inspect current tests.
5. Identify existing contracts that must remain stable.
6. State assumptions that materially affect behavior.

## During Coding

- Work only within the active phase unless a dependency makes another change necessary.
- Do not remove existing tests merely to make the suite pass.
- Do not disable validation to bypass a difficult case.
- Do not hard-code unresolved university rules when they should be configurable.
- Keep solver/domain code independent from API/UI code.
- Prefer explicit names and strongly typed contracts.
- Add tests for non-trivial business logic.
- Preserve backwards compatibility where practical.

## Definition of Done

A feature is not done until:

- implementation exists,
- relevant validation exists,
- tests exist,
- tests pass,
- error states are handled,
- documentation is updated when required,
- the feature matches the current phase scope.

## Prohibited Behavior

Do not:

- invent business rules silently,
- declare work complete without running tests,
- merge half-implemented placeholder behavior into critical scheduling logic,
- publish invalid timetables,
- bypass server-side validation because frontend validation exists,
- rewrite unrelated modules just because they are inconvenient,
- introduce a second source of truth for domain rules.

## End-of-Phase Report

At the end of every phase, produce:

### Completed

List implemented features and important tests.

### Not Completed

List anything still missing from the phase.

### Assumptions

List assumptions made because requirements were not explicitly defined.

### Known Issues

List bugs, technical debt, or limitations.

### Verification

Report exact test/lint/build commands and their result.

### Next Phase Readiness

State whether the next phase can start safely and identify blockers.
