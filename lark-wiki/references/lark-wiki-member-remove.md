# lark-wiki +member-remove

## Usage

```bash
lark-cli wiki +member-remove \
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
  "member_role": "admin"
}
```

If the API ever omits the member echo, the CLI falls back to surfacing the caller-supplied `(member_id, member_type, member_role)` so scripts still see what was removed.

## Notes

- If you do not know the current role, run [`+member-list`](lark-wiki-member-list.md) first.

## Required Scope

`wiki:member:update`
