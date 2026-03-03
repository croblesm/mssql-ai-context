# Business Rules — TaskManager

## Task Status Transitions
Status moves in one direction only: todo → in-progress → done
A Task CANNOT go from done back to in-progress without a ManagerOverride flag set to true.
Every status change must be recorded in TaskStatusHistory (who changed it, when, old value, new value).

## Priority Rules
Tasks with Priority = 'critical' MUST have at least one assignee in TaskAssignments
before they can be saved. Enforce this at the application layer and in stored procedures.

## Data Retention
NEVER hard-delete Tasks, Projects, or Users.
Use soft deletes: add a DeletedAt DATETIME2 column, set it on delete, filter it in queries.
Only Comments can be hard-deleted.

## Assignments
A User cannot be assigned to the same Task twice.
Enforce this with a unique constraint on (TaskId, UserId) in TaskAssignments.

## Tags
Tags are global (not scoped to a Project) and case-insensitive.
Before creating a Tag, check if one with the same Name already exists (case-insensitive).
Reuse existing Tags rather than creating duplicates.
