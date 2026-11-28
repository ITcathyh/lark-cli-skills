# task +update

Update an existing task in Lark.

## Recommended Commands

```bash
# Update multiple tasks' due dates
lark-cli task +update --task-id "<task_guid>,<another_task_guid>" --due "+2d"

# Update with JSON data
lark-cli task +update --task-id "<task_guid>" --data '{"description": "New description"}'
```

The result contains `data.updated_fields` and `data.tasks[].confirmed`; `confirmed` holds the field values confirmed by the server after the update.
