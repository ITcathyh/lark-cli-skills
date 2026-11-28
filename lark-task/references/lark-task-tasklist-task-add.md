# task +tasklist-task-add

Add existing tasks to a tasklist.

## Recommended Commands

```bash
# Add a task to a specific section in the tasklist
lark-cli task +tasklist-task-add \
  --tasklist-id "<tasklist_guid>" \
  --task-id "<task_guid>" \
  --section-guid "<section_guid>"
```

`--tasklist-id` also accepts a full AppLink URL. If `--section-guid` is omitted, tasks are added to the default section.
