# Observations

## Issues Found

The original schema defined the business columns without database-level integrity rules. As a result, `tasks.title`, `users.name`, `users.email`, and `projects.project_name` could be stored as `NULL`; multiple users could use the same email address; task priorities accepted values outside the intended 1–5 range; and a task could reference a project ID that did not exist. These weaknesses meant that direct SQL writes could bypass application-level validation and leave inconsistent data in the database.

## Constraints Implemented

The fixed schema adds the following protections:

| Constraint | Column | Purpose |
|---|---|---|
| `NOT NULL` | `users.name`, `users.email`, `projects.project_name`, `tasks.title` | Ensures every required identity and descriptive field has a value. |
| `UNIQUE` | `users.email` | Prevents duplicate account identifiers and preserves reliable email-based identity. |
| `CHECK` | `tasks.priority` | Restricts priorities to the valid inclusive range from 1 through 5. |
| `FOREIGN KEY` | `tasks.project_id` referencing `projects(id)` | Prevents orphan tasks from pointing to projects that do not exist. |

## Result

The valid records in `sample_data.sql` insert successfully after the constraints are applied. The four statements in `invalid_data.sql` are rejected by PostgreSQL: the missing task title fails the `NOT NULL` constraint, the repeated Alice email fails the `UNIQUE` constraint, priority `10` fails the `CHECK` constraint, and project ID `999` fails the `FOREIGN KEY` constraint. The database therefore accepts valid sample records while blocking each invalid case tested by the challenge.
