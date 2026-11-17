# Roadmap

Each phase has a [milestone](https://github.com/amarialeitao/mykungfuacademy/milestones) with its issues, and the issues move across the [project board](https://github.com/users/amarialeitao/projects/2) (Backlog → To do → In progress → In review → Done).

## D2: Relational implementation (PostgreSQL)

- Map the ER model to tables, including the specialization mappings (new ADR)
- Enforce business rules BR-02 to BR-17 with constraints and triggers, including promotion eligibility and the achievement auto-award
- Generate synthetic data at the reference volume (5,000 students, 500,000 attendance rows, 200,000 training sessions)
- Implement the ten [[Exploratory Queries]] in SQL, plus the rank lineage as a recursive CTE
- Roles and row-level access to personal data, and an audit trail for promotions, evaluations and payments
- Create and load the database from scripts with Docker Compose
- Report, submission and the oral exam study guide

## D3: MongoDB integration

MongoDB will store the data that is schema-variable, nested or high-volume: `technique_content` (videos, articles and step lists per technique, with variable media metadata), `wearable_activity` (heart-rate and GPS time series per training session), `instructor_feedback` (free-form, threaded observations on techniques), `social_activity` (the community feed) and `training_analytics` (pre-aggregated progress documents). Each document references the relational keys (`technique_id`, `session_id`, `person_id`), so the relational core remains the source of truth for identities and rules.

- Design the collections and record the embedding and referencing choices in an ADR
- Migrate and synchronize data between PostgreSQL and MongoDB
- Pre-computed training analytics so that leaderboards update within 60 seconds

## D4: Optimization and benchmarks

- Indexing strategy for the student-progress queries (95% under 500 ms at the reference volume)
- Benchmarks at the reference volume and at 10×
- Backup and restore procedure (RPO 24 h, RTO 30 min)

## Final

- Final clean-up and merge of all phases into `master`
