# FocusForge DB-Level Validation

This repository contains the completed solution for the **DB-Level Validation | Challenge #5**. The schema protects the `users`, `projects`, and `tasks` tables with database-enforced integrity rules rather than relying only on application validation.

## Implemented constraints

| Constraint | Applied to | Rule |
|---|---|---|
| `NOT NULL` | `users.name`, `users.email`, `projects.project_name`, `tasks.title` | Required fields cannot be missing. |
| `UNIQUE` | `users.email` | Email addresses cannot be duplicated. |
| `CHECK` | `tasks.priority` | Priority must be between 1 and 5, inclusive. |
| `FOREIGN KEY` | `tasks.project_id` → `projects.id` | Every task must reference an existing project. |

## Verification

The valid sample data inserts successfully. The four statements in `schema/invalid_data.sql` are rejected by PostgreSQL with the expected `NOT NULL`, `UNIQUE`, `CHECK`, and `FOREIGN KEY` errors. The `evidence/` directory contains one readable terminal-style screenshot for each rejection and `FocusForge-DB-Validation-Demo.mp4` is the recorded walkthrough.

Run the scripts with PostgreSQL as follows:

```bash
createdb focusforge_validation
psql -d focusforge_validation -f schema/schema.sql
psql -d focusforge_validation -f schema/sample_data.sql
psql -d focusforge_validation -f schema/invalid_data.sql
```

The final command intentionally produces four constraint errors; those errors demonstrate that invalid writes are blocked at the database layer.
