# lark-wiki +member-add

## Usage

```bash
# Add a user as a regular member
lark-cli wiki +member-add \
  --space-id <space_id> \
  --member-id ou_xxx --member-type openid --member-role member \
  --as user
```

## Output

```json
{
  "space_id": "7160145948494381236",
  "member_id": "ou_449b53ad6aee526f7ed311b216aabcef",
  "member_type": "openid",
  "member_role": "admin",
  "type": "user"
}
```

`type` is a read-only enum (`user` / `chat` / `department`) the server attaches; absent when the API omits it.

## Notes

- `--member-id` sources per `--member-type`: see [lark-wiki SKILL](../SKILL.md#成员-id-来源).
- **Bot + `opendepartmentid` is a known unsupported path on the backend.** The CLI does not pre-block it (the API may evolve), but the call will fail. Use `--as user` for department adds.
- `--need-notification`: omitting the flag sends no `need_notification` query at all; `--need-notification=false` is the explicit opt-out.
- The role switch (`admin` ⇄ `member`) is not a single update — call [`+member-remove`](lark-wiki-member-remove.md) for the old role first, then `+member-add` with the new one.

## Required Scope

`wiki:member:create`
