# Decision Log

## D-001: Semester-level generation
Regular timetable generation occurs for a semester. Daily changes are handled as exceptions rather than regenerating the whole semester.

## D-002: Admin controls operational calendar
The system may calculate candidate working days, but the admin confirms/overrides the actual usable working calendar.

## D-003: No universal lunch block
Lunch is not modeled as one globally blocked period. The generator prefers an afternoon free interval per section as a soft constraint.

## D-004: Room compatibility via tags/properties
Rooms expose capabilities such as room type and BYOD as structured data. The generator selects compatible rooms. Fixed-room restrictions may be added through assignment-level allowed-room constraints if required.

## D-005: No school-level feature in v1
School-level aggregation/reporting is deferred. The domain should remain extensible.

## D-006: Post-generation independent validation
Generated schedules are independently revalidated before approval/publishing.
