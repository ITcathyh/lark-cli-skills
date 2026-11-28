# mail +message-trash

`mail +message-trash` is the preferred shortcut for soft-deleting existing messages.

Obtain real `message_id` values from `+triage`, `+message`, or `+messages` before running it; authorization follows the [shared confirmation rule](../../lark-shared/references/lark-shared-high-risk-approval.md).

## Common Commands

```bash
lark-cli mail +message-trash --message-ids <id1>,<id2> --yes
```

## Behavior

- Message IDs are locally validated, de-duplicated in first-seen order, and sent in batches of 20.
- The shortcut calls `POST /open-apis/mail/v1/user_mailboxes/<mailbox>/messages/batch_trash` sequentially.
- Single batch POST failures mark every message in that batch with the same failure reason; later batches still run.
- JSON output is intentionally compact:

```json
{
  "success_message_ids": ["id1"],
  "failed_message_ids": [
    {"message_id": "id2", "reason": "api error"}
  ]
}
```

## When Raw API Is Still Appropriate

Use raw `mail user_mailbox.messages batch_trash` only when reproducing backend/API behavior exactly for diagnostics. For normal soft deletion, prefer this shortcut because it handles validation, batching, compact output, and `--yes` confirmation consistently.
