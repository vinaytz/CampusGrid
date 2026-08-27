# Domain Glossary

## Faculty
A teaching staff member identified by a university UID.

## Subject
A course/subject definition with a code, name, type, and duration-related requirements.

## Section
A student group/cohort treated as one scheduling unit in v1. Individual student rosters are out of scope. `strength` is the number of students assigned to the section.

## Room
A physical teaching location with capacity and configurable capability tags/properties such as `LAB`, `CLASSROOM`, and `BYOD`.

## Teaching Assignment
The requirement that a particular faculty member teaches a particular subject for a particular section, including required session count, duration, and room/capability requirements. It is the bridge between master data and scheduling.

## Time Slot
A base schedulable time interval using the institution's configured official timings. It is not necessarily one hour.

## Session
One occurrence of a Teaching Assignment. A session may consume one or more consecutive base time slots.

## Timetable Entry
The concrete scheduled occurrence containing date, start/end time, faculty, subject, section, and room.

## Academic Calendar Event
A holiday, university event, exam window, break, or other event that affects the availability of dates for regular teaching.

## Extra / Ad-Hoc Class
A one-off teaching occurrence added outside the normal generated semester pattern.

## Hard Constraint
A rule that an approved timetable must not violate.

## Soft Constraint
A preference that contributes to timetable quality but may be traded off when necessary.

## Afternoon Break Preference
A soft objective to give each section at least one free base interval during a configurable afternoon window. It is not a globally synchronized lunch break.

## Feasibility
Whether the required teaching sessions can be scheduled while satisfying all hard constraints and the available resources/calendar.

## Timetable Version
A traceable revision of a timetable during draft, review, approval, or publication.
