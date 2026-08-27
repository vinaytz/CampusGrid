# Phase 3 - Review, Editing, Exceptions, Approval, Publishing

## Objective

Turn the scheduling engine into a safe operational workflow for administrators.

The system must support generated drafts, human review, controlled edits, validation, versioning, approval, publishing, and one-off schedule exceptions.

## Scope

### 1. Generation Workflow UI

Support:

- select semester,
- confirm generation inputs,
- run feasibility check,
- generate timetable,
- display solver status,
- show hard violations/warnings if any,
- show quality score and useful statistics,
- save as draft.

### 2. Timetable Review

Provide views by:

- faculty,
- section,
- room,
- day/date.

Provide clear indicators for:

- draft,
- approved,
- published.

### 3. Manual Editing

Allow authorized users to modify a draft timetable.

Typical edit dimensions:

- date,
- time,
- room,
- assignment-linked schedule data where permitted.

Every manual change must trigger relevant validation.

The UI must prevent saving known hard-constraint violations into an approved/published schedule.

### 4. Versioning

Support:

```text
Draft
  ↓
Revision
  ↓
Review
  ↓
Approval
  ↓
Published
```

Historical versions must remain traceable.

### 5. Extra / Ad-hoc Classes

Support one-off classes outside the regular recurring timetable.

Examples:

- extra Saturday class,
- make-up class,
- rescheduled occurrence,
- one-time room change.

These must not require regeneration of the entire semester timetable.

### 6. Publishing

Publishing requires:

- valid schedule,
- authorized action,
- explicit status transition,
- version creation/association,
- audit trail.

### 7. Consumer Views

Provide published views for:

- faculty,
- sections,
- rooms.

### 8. Export

Implement agreed export formats, expected to include at least print-friendly output and spreadsheet/PDF support if required by the client.

## Acceptance Criteria

- Admin can generate a draft timetable from a configured semester.
- Admin can inspect schedules from multiple perspectives.
- Admin can make edits and receive conflict diagnostics.
- An invalid manual edit cannot be approved/published.
- Extra classes can be added independently from the regular generator.
- Versions are preserved.
- Only authorized users can approve/publish.
- Published data is clearly distinguishable from draft data.

## Do Not Build Yet

- large-scale performance tuning,
- deep observability platform,
- advanced notification system,
- unrelated ERP functionality.
