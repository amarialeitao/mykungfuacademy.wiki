# Design Decisions

Every non-trivial design choice is recorded as an architecture decision record (ADR) in [`docs/decisions/`](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/docs/decisions), one file per decision, with the context, the options considered, the decision and its consequences.

| ADR | Decision | Status |
|---|---|---|
| [0001](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/docs/decisions/0001-tooling-and-skills-for-d1.md) | Tooling and skills for D1 | accepted |
| [0002](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/docs/decisions/0002-single-academy-scope.md) | Single academy, no ACADEMY entity | accepted |
| [0003](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/docs/decisions/0003-person-specialization.md) | PERSON specialization into STUDENT and INSTRUCTOR (overlapping, total) | accepted |
| [0004](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/docs/decisions/0004-promotion-ternary-relationship.md) | PROMOTION as a ternary relationship STUDENT × RANK × INSTRUCTOR | accepted |
| [0005](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/docs/decisions/0005-event-generalization.md) | Generalize COMPETITION and CHALLENGE into EVENT (disjoint, total) | accepted |
| [0006](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/docs/decisions/0006-er-notation-and-scope.md) | ER notation (Chen with (min,max)) and diagram scope (relational core) | superseded by 0008 |
| [0007](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/docs/decisions/0007-entity-refinements.md) | Entity refinements: PAYMENT, CRITERION and weak entities | accepted |
| [0008](https://github.com/amarialeitao/mykungfuacademy/blob/IBD2627_D1_Group12/docs/decisions/0008-course-er-notation.md) | Align the ER model with the course notation (lecture T4, Modeling) | accepted (supersedes 0006 and the notation item of 0001) |

New decisions in D2 to D4 (for example the specialization mappings and the MongoDB document design) are added the same way.
