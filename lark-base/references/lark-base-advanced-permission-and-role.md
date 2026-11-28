# Base Advanced Permission 与 Role

This is the module entry point for Base advanced permissions and roles. Use it to choose commands and understand safety boundaries. For the permission JSON itself, use [Role Permission Schema](lark-base-role-config.md).

## Command selection

| Goal | Command | Notes |
|------|---------|-------|
| Check advanced permission status | `+base-get` | Read `data.base.is_advanced`. There is no `+advperm-get` command. |

## Advanced permission precondition

Role commands (`+role-list`, `+role-get`, `+role-create`, `+role-update`, `+role-delete`) require advanced permissions to be enabled and the caller to be a Base admin. Check status with `lark-cli base +base-get --base-token <base_token>` → `data.base.is_advanced`; enable with `+advperm-enable`. A disabled Base can also return an empty `+role-list`, so an empty list does not indicate status.

## Safety boundaries

- `+role-delete` is only for custom roles. System roles such as editor/reader can be configured within supported limits, but cannot be deleted.
- `+role-update` uses delta merge: only submitted fields are updated and omitted fields (including `role_name`, `role_type` and `base_rule_map`) remain unchanged. Submit only the fields you intend to change; e.g. resubmitting `base_rule_map` with `false` values turns off copy/download.

## Common Fewshots

Use these fewshots for simple role changes. For table, field, record, dashboard, docx, or filter permission details, switch to [Role Permission Schema](lark-base-role-config.md).

Create a custom role that keeps copy/download disabled:

```bash
lark-cli base +role-create \
  --base-token <base_token> \
  --json '{"role_name":"Reviewer","role_type":"custom_role","base_rule_map":{"copy":false,"download":false}}'
```

Grant read-only access to one table:

```bash
lark-cli base +role-update \
  --base-token <base_token> \
  --role-id <role_id> \
  --json '{"table_rule_map":{"Orders":{"perm":"read_only"}}}' \
  --yes
```

## JSON SSOT

Use [Role Permission Schema](lark-base-role-config.md) for:

- `AdvPermBaseRoleConfig` top-level structure.
- `base_rule_map`, `table_rule_map`, `dashboard_rule_map`, and `docx_rule_map`.
- Table, view, field, record, dashboard, and docx permission values.
- Filter permission JSON.
- Platform constraints (role caps, record/sync-table limits, filter-field permissions).
