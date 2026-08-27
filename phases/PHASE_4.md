# Phase 4 - Production Hardening, Security, Performance, QA, Deployment

## Objective

Make the system trustworthy for real operational use rather than merely functional in development.

## Scope

### Reliability

- transactional safety for critical operations,
- safe imports,
- graceful generation failures,
- consistent status transitions,
- retry-safe operations where relevant.

### Security

- authentication hardening,
- role-based authorization checks,
- secure environment/configuration handling,
- server-side validation,
- input sanitization where applicable,
- protected admin operations,
- secure file handling.

### Auditability

Track important actions such as:

- data imports,
- timetable generation,
- manual edits,
- approvals,
- publishing,
- exceptional changes.

### Performance

Test with representative and larger-than-demo datasets.

Measure at minimum:

- import time,
- query performance for timetable views,
- generation time,
- validation time,
- page/API responsiveness for normal use.

Do not prematurely optimize without measurements.

### QA

Run:

- unit tests,
- integration tests,
- API tests,
- end-to-end tests,
- solver regression suite,
- security checks,
- representative load tests.

### Disaster/Recovery Basics

Document:

- backup strategy for production database,
- environment recovery steps,
- migration strategy,
- rollback considerations.

### Documentation

Keep implementation documentation aligned with the final architecture.

## Acceptance Criteria

- Critical workflows are covered by automated tests.
- Security boundaries are enforced server-side.
- Production configuration is documented.
- Generation failures are recoverable and diagnosable.
- Auditability exists for critical timetable changes.
- Performance is measured against representative data.
- Deployment and rollback procedures are documented.
- No known hard-constraint violation can be introduced through normal approved workflows.
