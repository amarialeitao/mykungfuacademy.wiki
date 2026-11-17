# Conceptual Model

![ER model](https://raw.githubusercontent.com/amarialeitao/mykungfuacademy/IBD2627_D1_Group12/deliveries/D1/er/model.png)

## Notation and overview

The ER diagram (editable file [`model.drawio`](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/deliveries/D1/er/model.drawio)) follows the notation taught in the course (lecture T4 [2], based on Silberschatz et al. [1]):

- An **entity set** is a rectangle with its name in the header band and its attributes listed inside, written as `name : TYPE`. The primary key is underlined.
- A **weak entity set** is a double rectangle. Its **discriminator** has a dashed underline, and its **identifying relationship set** is a double diamond.
- A **relationship set** is a diamond. Its own attributes go in a rectangle linked to the diamond by a dashed line.
- **Cardinality limits** `l..h` are written on the line of each entity set: the minimum and maximum number of times one entity takes part in the relationship set (`*` = many). For example, a *student* takes part in *enrolled_in* `1..*` times. A **double line** marks total participation (l ≥ 1).
- **Composite** attributes list their components indented below them, and **derived** attributes end in `()`.
- **Specialization** uses hollow arrows pointing to the higher-level entity set: one arrow per subtype for overlapping, a single joined arrow for disjoint. A total completeness constraint is annotated with "total".

The model has **20 entity sets**: 13 strong, **3 weak** (*rank*, *plan_item*, *session_activity*) and 4 lower-level entity sets in **2 specializations**. It has **31 relationship sets**: 1 ternary, 3 identifying, and 9 with descriptive attributes. Every entity set takes part in at least one relationship set. Following the course rule on redundant attributes, no entity set repeats the key of another entity set it is related to, because each such link is expressed by a relationship set.



## Specialization, ternary relationship and weak entity sets

**person → {student, instructor}: overlapping, total.** The specialization was obtained by *generalization*: students and instructors shared name, email, phone and birth date, so these attributes moved to *person*. The same person can teach one discipline and train in another, so the specialization is overlapping (two arrows). It is also total, because the system has no other kind of person. The lower-level entity sets inherit all the attributes of *person* and have their own attributes and relationship sets: only students enroll, only instructors teach.

**event → {competition, challenge}: disjoint, total.** Both share a name, dates, a status, an organizer and a discipline. They differ in their own attributes and in how students take part: *competes_in* records division, placement and medal, while *joins* records progress. An event is exactly one of the two (single arrow, "total").

**promotion(student, rank, instructor)**, with `promoted_on` and `remarks`, records one fact: "instructor *I* promoted student *S* to rank *R* on date *D*". The course recommends binary relationships when possible. Here, two binaries (*student*-*rank* and *instructor*-*rank*) would lose information: from "Ana holds Yellow" and "João conferred Yellow" we cannot tell whether João promoted Ana. Each participant has cardinality limits `0..*`. The primary key of the relationship set is {student, rank}, because each rank is received at most once (BR-04). The current rank of a student is derived as the promotion with the highest `rank_order`.

**Weak entity sets.** A *rank* only exists within its *discipline* and is identified by the discipline's key plus the discriminator `rank_order` (identifying relationship set *has_rank*). The same holds for *plan_item* within its plan (`item_no`) and *session_activity* within its session (`activity_no`).

**Entity sets vs. relationship sets.** Several candidates from the brief ("Student Belt", "Class Attendance", "Evaluation Result", "Student Achievement", the participation entities) have no identity of their own. They are modeled as M:N relationship sets with descriptive attributes, and each one holds a single value per pair, so no multivalued relationship attribute is needed. *payment* is separated from *subscription* so that payment history and overdue debt can be queried. *criterion* is an entity set, not a multivalued attribute, because it carries its own data (`max_score`).

## Entity justification

Each of the 20 entity sets exists for a reason that a relationship set or an attribute could not cover:

- *person*: Higher-level entity set holding identity data shared by students and instructors (avoids duplicating people who both train and teach).
- *student*: Person who trains; owns goals, sessions, attendance, results and subscriptions.
- *instructor*: Person who teaches, evaluates, designs plans, organizes events and confers ranks.
- *discipline*: Martial art taught at the academy (Kung Fu, BJJ, Muay Thai, etc.); owns its own rank system.
- *rank*: Belt/level; weak entity because a rank (e.g. 'Yellow', order 3) only exists inside its discipline.
- *technique*: Catalogue item referenced by rank requirements, plans and logged activities. Rich media lives in MongoDB (D3).
- *goal*: Student objective, optionally tied to a target rank (e.g. 'reach Green belt by June').
- *training_plan*: Personalized plan an instructor designs for one student towards a target rank.
- *plan_item*: One prescribed technique/exercise of a plan; weak because it has no meaning outside its plan.
- *training_session*: Individual training a student logs outside class (actual work done, vs. the plan).
- *session_activity*: What was practised in a session; weak entity of *training_session*.
- *class*: One scheduled group lesson (dated occurrence) of a discipline.
- *evaluation*: Formal assessment of a student by an instructor in a discipline.
- *criterion*: Evaluation criterion catalogue; keeps scores comparable across evaluations.
- *event*: Higher-level entity set for competitions and challenges (shared identity, dates, organizer, discipline).
- *competition*: External or internal tournament where students compete in divisions.
- *challenge*: Community goal students join and track progress against.
- *achievement*: Badge/milestone with a measurable rule; points feed leaderboards.
- *subscription*: Membership contract; premium unlocks premium content (stored in MongoDB, D3).
- *payment*: Monthly charge of a subscription; separated so payment history and overdue debt are queryable.

## Data dictionary

Data types are conceptual PostgreSQL types. **(PK)** = primary key (underlined in the diagram). Lower-level entity sets inherit the key and attributes of the higher-level one. A weak entity set is identified by its owner's key plus its discriminator. ↳ marks a component of a composite attribute. Enumerated domains are listed as `a / b / c`.

| Entity set | Attributes : type | Constraints / domain |
|:---------|:---------------------|:-------------------|
| *person* | **`person_id`** (PK) INTEGER; `name` (composite); ↳ `first_name` VARCHAR(50); ↳ `last_name` VARCHAR(50); `email` VARCHAR(120); `phone` VARCHAR(20); `birth_date` DATE; `age()` INTEGER (derived); `registered_at` TIMESTAMP | `email`: unique; matches user@domain; `phone`: E.164 format; `birth_date`: person is at least 4 years old; `age()`: derived from birth_date; `registered_at`: default now |
| *student* ⊂ *person* | *(inherits all attributes of person; key person_id)*; `student_number` CHAR(8); `join_date` DATE; `status` VARCHAR(10); `emergency_contact` (composite); ↳ `contact_name` VARCHAR(100); ↳ `contact_phone` VARCHAR(20) | `student_number`: unique; 'S' + 7 digits; `status`: active / suspended / inactive; `emergency_contact`: required if age() < 18 |
| *instructor* ⊂ *person* | *(inherits all attributes of person; key person_id)*; `hire_date` DATE; `bio` TEXT; `hourly_rate` NUMERIC(6,2); `is_head` BOOLEAN | `hourly_rate`: >= 0; `is_head`: exactly one head instructor |
| *discipline* | **`discipline_id`** (PK) SMALLINT; `name` VARCHAR(50); `origin` VARCHAR(50); `description` TEXT | `name`: unique |
| *rank* (weak) | *(identified by owner discipline: key discipline_id, rank_order)*; `rank_order` (discriminator) SMALLINT; `name` VARCHAR(40); `color` VARCHAR(20); `min_months` SMALLINT; `min_classes` SMALLINT | `rank_order`: >= 1; consecutive per discipline; `name`: unique per discipline; `min_months`: >= 0; time at previous rank; `min_classes`: >= 0; classes since previous rank |
| *technique* | **`technique_id`** (PK) INTEGER; `name` VARCHAR(80); `category` VARCHAR(20); `difficulty` SMALLINT; `description` TEXT | `name`: unique per discipline; `category`: strike / kick / block / stance / form / throw / grappling / conditioning; `difficulty`: 1..5 |
| *goal* | **`goal_id`** (PK) INTEGER; `title` VARCHAR(100); `target_date` DATE; `status` VARCHAR(10); `created_on` DATE | `target_date`: >= created_on; `status`: open / achieved / abandoned |
| *training_plan* | **`plan_id`** (PK) INTEGER; `title` VARCHAR(100); `start_date` DATE; `end_date` DATE; `status` VARCHAR(10) | `end_date`: >= start_date; `status`: draft / active / completed / cancelled |
| *plan_item* (weak) | *(identified by owner training_plan: key plan_id, item_no)*; `item_no` (discriminator) SMALLINT; `sets` SMALLINT; `reps` SMALLINT; `duration_min` SMALLINT; `per_week` SMALLINT | `item_no`: >= 1; `sets`: >= 1; `reps`: >= 1; `duration_min`: 1..240; `per_week`: 1..7 |
| *training_session* | **`session_id`** (PK) INTEGER; `started_at` TIMESTAMP; `duration_min` SMALLINT; `effort` SMALLINT; `notes` TEXT | `started_at`: not in the future; `duration_min`: 1..480; `effort`: 1..10 (perceived effort) |
| *session_activity* (weak) | *(identified by owner training_session: key session_id, activity_no)*; `activity_no` (discriminator) SMALLINT; `reps` SMALLINT; `duration_min` SMALLINT; `self_rating` SMALLINT | `activity_no`: >= 1; `reps`: >= 1; `duration_min`: >= 1; `self_rating`: 1..5 |
| *class* | **`class_id`** (PK) INTEGER; `title` VARCHAR(80); `starts_at` TIMESTAMP; `duration_min` SMALLINT; `capacity` SMALLINT; `level` VARCHAR(12); `status` VARCHAR(10) | `duration_min`: 30..180; `capacity`: 1..40; `level`: beginner / intermediate / advanced / all; `status`: scheduled / held / cancelled |
| *evaluation* | **`evaluation_id`** (PK) INTEGER; `evaluated_on` DATE; `type` VARCHAR(12); `outcome` VARCHAR(6); `comments` TEXT | `type`: periodic / grading_exam; `outcome`: pass / fail (grading_exam only) |
| *criterion* | **`criterion_id`** (PK) SMALLINT; `name` VARCHAR(50); `description` TEXT; `max_score` SMALLINT | `name`: unique (e.g. technique, stamina); `max_score`: > 0 |
| *event* | **`event_id`** (PK) INTEGER; `name` VARCHAR(100); `start_date` DATE; `end_date` DATE; `status` VARCHAR(10) | `end_date`: >= start_date; `status`: planned / open / closed / cancelled |
| *competition* ⊂ *event* | *(inherits all attributes of event; key event_id)*; `venue` VARCHAR(100); `level` VARCHAR(13); `entry_fee` NUMERIC(6,2) | `level`: club / regional / national / international; `entry_fee`: >= 0 |
| *challenge* ⊂ *event* | *(inherits all attributes of event; key event_id)*; `metric` VARCHAR(40); `target_value` NUMERIC(8,2); `unit` VARCHAR(15) | `metric`: e.g. push-ups, training minutes; `target_value`: > 0 |
| *achievement* | **`achievement_id`** (PK) SMALLINT; `name` VARCHAR(60); `rule_type` VARCHAR(20); `threshold` INTEGER; `points` SMALLINT | `name`: unique; `rule_type`: attendance / streak / promotion / medal / challenge; `threshold`: > 0; `points`: >= 0 (leaderboards) |
| *subscription* | **`subscription_id`** (PK) INTEGER; `plan_type` VARCHAR(8); `monthly_fee` NUMERIC(6,2); `start_date` DATE; `end_date` DATE; `status` VARCHAR(10) | `plan_type`: basic / premium; `monthly_fee`: >= 0; `end_date`: >= start_date; `status`: active / paused / cancelled / expired |
| *payment* | **`payment_id`** (PK) INTEGER; `amount` NUMERIC(7,2); `due_date` DATE; `paid_at` TIMESTAMP; `method` VARCHAR(13); `status` VARCHAR(8) | `amount`: > 0; `paid_at`: required if status = paid; `method`: card / cash / bank_transfer / direct_debit; `status`: pending / paid / failed / refunded |

## Relationship sets

The primary key of each relationship set follows the course rules. M:N: the union of the participants' keys. 1:N or N:1: the key of the entity set that takes part at most once (`..1`). Identifying: the key of the weak entity set. Ternary *promotion*: {student, rank}.

| Relationship set | Participation (l..h) | Attributes | Primary key |
|:----------|:-----------------------|:-------------|:-----------------|
| *enrolled_in* | *student* `1..*`, *discipline* `0..*` | `enrolled_on` DATE, `status` VARCHAR(8) | student.person_id, discipline_id |
| *qualified_in* | *instructor* `1..*`, *discipline* `0..*` | `since` DATE, `certification` VARCHAR(80) | instructor.person_id, discipline_id |
| *has_rank* (identifying) | *discipline* `1..*`, *rank* `1..1` | - | discipline_id, rank_order |
| *belongs_to* | *technique* `1..1`, *discipline* `0..*` | - | technique_id |
| *requires* | *rank* `0..*`, *technique* `0..*` | `min_proficiency` SMALLINT | discipline_id, rank_order, technique_id |
| *promotion* (ternary) | *student* `0..*`, *rank* `0..*`, *instructor* `0..*` | `promoted_on` DATE, `remarks` TEXT | student.person_id, discipline_id, rank_order |
| *sets* | *student* `0..*`, *goal* `1..1` | - | goal_id |
| *targets* | *goal* `0..1`, *rank* `0..*` | - | goal_id |
| *follows* | *student* `0..*`, *training_plan* `1..1` | - | plan_id |
| *designs* | *instructor* `0..*`, *training_plan* `1..1` | - | plan_id |
| *aims_at* | *training_plan* `1..1`, *rank* `0..*` | - | plan_id |
| *contains* (identifying) | *training_plan* `1..*`, *plan_item* `1..1` | - | plan_id, item_no |
| *prescribes* | *plan_item* `1..1`, *technique* `0..*` | - | plan_id, item_no |
| *logs* | *student* `0..*`, *training_session* `1..1` | - | session_id |
| *executes* | *training_session* `0..1`, *training_plan* `0..*` | - | session_id |
| *includes* (identifying) | *training_session* `1..*`, *session_activity* `1..1` | - | session_id, activity_no |
| *practises* | *session_activity* `1..1`, *technique* `0..*` | - | session_id, activity_no |
| *teaches* | *instructor* `0..*`, *class* `1..1` | - | class_id |
| *class_of* | *class* `1..1`, *discipline* `0..*` | - | class_id |
| *attends* | *student* `0..*`, *class* `0..*` | `status` VARCHAR(8), `checked_in_at` TIMESTAMP | student.person_id, class_id |
| *conducts* | *instructor* `0..*`, *evaluation* `1..1` | - | evaluation_id |
| *undergoes* | *student* `0..*`, *evaluation* `1..1` | - | evaluation_id |
| *assesses* | *evaluation* `1..1`, *discipline* `0..*` | - | evaluation_id |
| *scored_on* | *evaluation* `1..*`, *criterion* `0..*` | `score` NUMERIC(4,1) | evaluation_id, criterion_id |
| *organizes* | *instructor* `0..*`, *event* `1..1` | - | event_id |
| *event_of* | *event* `0..1`, *discipline* `0..*` | - | event_id |
| *competes_in* | *student* `0..*`, *competition* `0..*` | `division` VARCHAR(40), `placement` SMALLINT, `medal` VARCHAR(6) | student.person_id, event_id |
| *joins* | *student* `0..*`, *challenge* `0..*` | `joined_on` DATE, `progress` NUMERIC(8,2), `completed_on` DATE | student.person_id, event_id |
| *earns* | *student* `0..*`, *achievement* `0..*` | `earned_on` DATE | student.person_id, achievement_id |
| *holds* | *student* `0..*`, *subscription* `1..1` | - | subscription_id |
| *settles* | *subscription* `0..*`, *payment* `1..1` | - | payment_id |

---
_Source: [`deliveries/D1/report/report.md`](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/deliveries/D1/report/report.md) on the D1 branch._
