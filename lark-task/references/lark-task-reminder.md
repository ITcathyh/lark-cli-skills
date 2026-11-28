# task +reminder

Manage task reminders: `--set` adds a reminder relative to the due time (e.g. `15m`, `1h`, `1d`), `--remove` removes all existing reminders. Setting a task reminder requires a due date.

## Recommended Commands

```bash
# Set a reminder (e.g., 30 minutes before due)
lark-cli task +reminder --task-id "<task_guid>" --set "30"
```
