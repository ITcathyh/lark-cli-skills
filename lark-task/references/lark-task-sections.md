# task sections

Group terminology and ownership routing are in the [main Skill](../SKILL.md). Parameters, permissions, and response fields: `lark-cli schema task.sections.<method>`.

Native `--page-all` stops at `--page-limit` pages (default 10); `--page-limit 0` removes the limit. An interrupted or partially failed listing does not prove a section or task is absent.

## sections.list

List sections in "My Tasks" or a specific tasklist, or resolve a section name to its GUID.

```bash
# Sections in "My Tasks" (user identity)
lark-cli task sections list --resource-type my_tasks --as user --page-all --page-limit 0

# Sections in a specific tasklist
lark-cli task sections list --resource-type tasklist --resource-id "<tasklist_guid>" --as user --page-all --page-limit 0
```

Each returned item has `name` and `guid`; the `guid` is the `section_guid`. Section names can repeat within a resource. A section name is not a tasklist name, and a section is only listed under its owning resource.

## sections.tasks

List tasks in a section.

```bash
lark-cli task sections tasks --section-guid "<section_guid>" --as user --page-all --page-limit 0
```
