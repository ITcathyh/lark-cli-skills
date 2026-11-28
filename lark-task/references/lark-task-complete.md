# task +complete

Mark a task as completed.

## Recommended Commands

```bash
# Complete a task
lark-cli task +complete --task-id "<task_guid>"
```

The result contains `data.status`, `data.completed_at`, and `data.already_completed`. `status: done` with a non-zero `completed_at` confirms completion; `already_completed: true` means the shortcut observed an already-completed task and skipped the PATCH.
