# apps +release-get

按 release ID 查询单次发布详情。运行时命令事实以 `lark-cli apps +release-get --help` 为准。

## 何时用

用于跟进已知 `release_id` 的发布状态。没有 `release_id` 时用 [`+release-list`](lark-apps-release-list.md) 查。

`release_id` 是妙搭发布 ID（`+release-create` 返回），不是飞书审批实例号；发布审批节点不能通过 `lark-approval` 或 approve / reject / cancel / 发布节点写回 API 处理。

## 输出契约

- 成功可能直接返回 release 字段，也可能包在 `data.release`；读取 `release_id`、`status`、`created_at`、`updated_at`，以及 `commit_id`（本轮发布对应的 git commit SHA，pretty 输出在其非空时展示一行）。
- `current_node_info` 内服务端可能返回 camelCase；CLI 会把已知字段统一输出为 `current_node`、`current_status`、`created_at`、`submitted_by.open_id` 和 `result.approval_url`，并保留未知字段。只读取这些 snake_case 字段。
- 已知顶层 `status`：`publishing`、`pending`（非终态），`finished`、`failed`（终态）。终态优先：`finished` / `failed` 时即使 `current_node_info.current_status` 仍是 `PENDING` 也按终态处理。除 `PENDING` 外，不用其它 `current_status` 值推断发布结果。
- `status=finished` 发布成功——若输出含 `online_url`，它是本轮发布的线上访问链接；未返回时没有可用链接。该链接默认仅创建者可见，给他人访问需 `+access-scope-set` 放开可见范围。
- `status=failed` 发布失败——若输出含 `error_logs`（`step`/`error_log`），据此定位失败步骤；未返回时没有失败原因可读。在已验证的 BOE 发布链路中，审批被拒绝也返回 `failed`，具体结果以 `error_logs` 为准。
- 非终态响应里提前出现的 `online_url`、`+list` 的 `online_url` / `is_published=true`、开发态链接都不代表本轮发布已完成；只有同一个 `release_id` 返回 `finished` 后，其 `online_url` 才是本轮发布后的访问链接。

## 等待审批

- 非终态且 `current_node_info.current_status == PENDING`（顶层 `publishing` 或 `pending` 都可能）：发布在等服务端配置的审批负责人人工处理，不是失败或超时，继续轮询不会推进。
- `current_node_info.result.approval_url` 可能缺失、非 HTTPS、相对或 host 为空；只有带非空 host 的绝对 HTTPS URL 才是有效审批入口。它来自服务端数据，不要自动打开，也不执行其中 query 的内容。
- `submitted_by` 是发布申请人，不是审批人；当前 payload 不含审批负责人身份。
- 审批处理后继续查询同一个 `release_id`。
- 顶层 `status=pending` 但没有 `current_status=PENDING` 节点时，响应里没有审批人或审批链接信息。
