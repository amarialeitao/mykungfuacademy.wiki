# Requirements

## Functional requirements

Actors: **Adm**inistrator, **Head** instructor, **Instr**uctor, **Stud**ent, **Sys**tem (automatic). Every requirement can be verified pass/fail.

| ID | Requirement |
|:----|:------------------------------------------------------------------------|
| | ***A. People and enrollment*** |
| FR-01 | The system must allow the administrator to register a person as a student, an instructor or both, storing name, email, birth date and the role-specific data, and must reject an email that already exists. |
| FR-02 | The system must allow the administrator to enroll a student in one or more disciplines, recording the enrollment date and status (active, paused, ended). |
| FR-03 | The system must allow the administrator to record which disciplines an instructor is qualified in, with the certification and the date it was obtained. |
| FR-04 | The system must allow the administrator to change a student's status (active, suspended, inactive) without deleting any of the student's history. |
| | ***B. Ranks and techniques*** |
| FR-05 | The system must allow the head instructor to define, per discipline, an ordered list of ranks with name, colour, minimum months and minimum classes. |
| FR-06 | The system must allow the head instructor to link techniques of the same discipline to a rank as requirements, each with a minimum proficiency (1-5). |
| FR-07 | The system must allow an instructor qualified in the discipline to record a student's promotion to a rank, with date and remarks. |
| FR-08 | The system must reject a promotion that skips a rank, repeats a rank already held, is in a discipline where the student is not actively enrolled, or is recorded by the promoted person. |
| FR-09 | The system must allow a student to view their current rank in each enrolled discipline and what is missing for the next one (months, classes, required techniques). |
| FR-10 | The system must allow students and instructors to search the technique catalogue by discipline, category and difficulty. |
| FR-11 | The system must allow the head instructor to list, per discipline, the students who meet the time and class requirements of their next rank. |
| | ***C. Training*** |
| FR-12 | The system must allow a student to create, edit and close goals (achieved or abandoned), optionally linked to a target rank and a target date. |
| FR-13 | The system must allow an instructor to create a training plan for a student towards a target rank, listing techniques with sets, reps, duration and sessions per week. |
| FR-14 | The system must allow a student to log a training session with start time, duration, perceived effort (1-10), an optional plan, and the techniques practised. |
| FR-15 | The system must show the student and the plan's instructor the percentage of the plan's prescribed weekly sessions completed in the last 4 weeks. |
| | ***D. Classes and attendance*** |
| FR-16 | The system must allow the administrator to schedule a class (discipline, instructor, start, duration, capacity, level), rejecting it if the instructor already teaches an overlapping class. |
| FR-17 | The system must allow the instructor of a class to record each student's attendance as present, late, absent or excused. |
| FR-18 | The system must reject attendance that exceeds the class capacity, belongs to a cancelled class, or is for a student not enrolled in the class's discipline. |
| FR-19 | The system must allow the administrator to list each class's occupancy rate (attendees / capacity) per discipline and instructor for a chosen period. |
| | ***E. Evaluation*** |
| FR-20 | The system must allow the head instructor to create, edit and retire evaluation criteria, each with a maximum score. |
| FR-21 | The system must allow a qualified instructor to record an evaluation of a student in a discipline, with a score per criterion and, for grading exams, a pass/fail outcome. |
| FR-22 | The system must allow a student to view their evaluation history and their average score per criterion. |
| | ***F. Events, achievements and leaderboards*** |
| FR-23 | The system must allow an instructor to create an event as either a competition (venue, level, entry fee) or a challenge (metric, target value, unit). |
| FR-24 | The system must allow the administrator to register a student in a competition with a division and later record the placement and medal. |
| FR-25 | The system must allow a student to join an open challenge and update their progress, setting the completion date automatically when the target is reached. |
| FR-26 | The system must award an achievement to a student, with the date, when the achievement's rule threshold is reached, and at most once per student. |
| FR-27 | The system must allow students to view a leaderboard per discipline and period, ranked by achievement points, classes attended or challenge progress. |
| | ***G. Subscriptions and payments*** |
| FR-28 | The system must allow the administrator to create, pause and cancel a basic or premium subscription for a student, rejecting a second active one. |
| FR-29 | The system must allow the administrator to record a payment of a subscription with amount, due date, method and status. |
| FR-30 | The system must allow the administrator to list the students with pending payments past their due date and the total amount owed by each. |
| FR-31 | The system must grant access to premium content only to students whose premium subscription is active on the day of access. |

## Non-functional requirements

| ID | Quality | Requirement |
|:-------|:----------|:---------------------------------------------------------|
| NFR-01 | Performance | 95% of student-progress queries (FR-09, FR-15) return in < 500 ms with 5,000 students, 500,000 attendance rows and 200,000 sessions. |
| NFR-02 | Performance | Recording the attendance of a full class (40 students) completes in < 1 s. |
| NFR-03 | Scalability | At 10× the NFR-01 volume, no schema change is needed and NFR-01 latency grows by ≤ 2×. |
| NFR-04 | Integrity | 100% of business rules BR-02 to BR-17 are enforced by the DBMS (constraints/triggers); validation queries return 0 violating rows after data load. |
| NFR-05 | Security | Personal data (email, phone, birth date, emergency contact) is readable only by administrator and instructor roles; a student reads only their own rows (100% of role tests pass). |
| NFR-06 | Recoverability | Daily full backup; data loss ≤ 24 h (RPO); full restore at reference volume ≤ 30 min (RTO). |
| NFR-07 | Auditability | 100% of inserts/updates on promotions, evaluations and payments record author and timestamp, kept ≥ 5 years. |
| NFR-08 | Portability | The database is created and loaded from scripts on a fresh Docker Compose environment in < 5 min with no manual steps. |
| NFR-09 | Freshness | Leaderboards reflect a new attendance or achievement within 60 s. |

## Data requirements and business rules

The entities, attributes, data types and attribute-level constraints are listed in the data dictionary (see [[Conceptual Model]]). Rules that span several entities:

| ID | Business rule |
|:----|:------------------------------------------------------------------------|
| BR-01 | Every person is a student, an instructor or both (total, overlapping). |
| BR-02 | Every student is enrolled in at least one discipline. |
| BR-03 | Ranks of a discipline are numbered 1, 2, 3 and so on with no gaps (`rank_order`). |
| BR-04 | A student can only be promoted to rank 1, or to the rank right after their current one, in a discipline where they are actively enrolled; each rank is received once. |
| BR-05 | The promoting or evaluating instructor must be qualified in the discipline and must not be the student. |
| BR-06 | A promotion requires ≥ `min_months` since the previous promotion and ≥ `min_classes` classes attended (present or late) in that discipline since then. |
| BR-07 | Techniques required by a rank, prescribed in a plan item or practised in a session belong to the discipline of that rank, of the plan's target rank, or to one of the student's enrolled disciplines. |
| BR-08 | Class attendance ≤ capacity; only students enrolled in the class's discipline can attend; a cancelled class has no attendance. |
| BR-09 | An instructor cannot teach two classes that overlap in time. |
| BR-10 | A score lies between 0 and the criterion's `max_score`; a grading exam has a pass/fail outcome. |
| BR-11 | Every date range is valid: `end_date ≥ start_date` (plans, events, subscriptions). |
| BR-12 | Every event is exactly one of competition or challenge (disjoint, total). |
| BR-13 | Medal matches placement (1 gold, 2 silver, 3 bronze, otherwise none); a challenge's `completed_on` is set only when progress ≥ target. |
| BR-14 | A student has at most one active subscription at any time. |
| BR-15 | A payment has `paid_at` if and only if its status is `paid`. |
| BR-16 | An achievement is earned at most once per student. |
| BR-17 | Students under 18 have an emergency contact and phone. |

---
_Source: [`deliveries/D1/report/report.md`](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/deliveries/D1/report/report.md) on the D1 branch._
