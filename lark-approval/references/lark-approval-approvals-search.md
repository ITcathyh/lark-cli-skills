# approval approvals search

搜索**当前用户可发起**的审批定义（launchable approvals）。不会创建审批实例。

## 命令

```bash
lark-cli approval approvals search --data '{"keyword":"请假"}' --as user
```

## 返回要点

- `approval_code`：传给 `approvals get` / `instances create`。
- `is_external=true`：三方审批定义，不能用 `instances create` 发起，只能通过返回的 `create_link` 发起；`is_external=false` 为原生定义。
