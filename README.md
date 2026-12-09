# Atlas task selection

- **Default (`incomplete`) view:** returns only unfinished tasks.
- **All (`all`) view:** returns completed and unfinished tasks.
- **Order:** both views preserve the input order of the tasks they return.
- **Stored records:** selecting a view does not delete or modify the original task records. Completed tasks are hidden from the default result, not removed from storage.

Use `select_tasks(tasks)` for the default unfinished view and `select_tasks(tasks, "all")` when the complete task list is needed.
