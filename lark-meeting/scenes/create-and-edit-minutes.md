# 生成和修改妙记、管理妙记权限

除 `minutes +apply-permission` 外，本场景的 Minutes 写命令仅支持 user；身份延续与切换按 [主 skill](../SKILL.md#身份初始化与延续)。`minutes +apply-permission` 支持 user/bot，申请的是当前 `--as` 主体的权限。

## 从本地音视频生成妙记

链路是 Drive 上传 → Minutes 创建 → 读取产物。`minutes +upload` 只接收 Drive `file_token`，不读本地文件；源文件格式、时长（≤6 小时）和大小（≤6 GB）限制见 [`minutes +upload`](../references/lark-minutes-upload.md)。

1. `drive +upload` 上传本地文件，取得 `file_token`（参数见 [`lark-drive-upload`](../../lark-drive/references/lark-drive-upload.md)）。
2. 创建妙记：

   ```bash
   lark-cli minutes +upload --file-token <file_token> --as user
   ```

   返回 `minute_url` 和 `minute_token`。成功仅表示异步创建请求已提交，命令不返回处理状态。
3. 读取产物时加 `--wait-ready`（`--help` 未列出，CLI 接受）等待妙记就绪：

   ```bash
   lark-cli minutes +detail --minute-tokens <minute_token> --wait-ready --transcript --as user
   ```

   按需替换或追加 `--summary`、`--todo`、`--chapter`、`--keyword`。

上传失败、创建失败、产物未就绪是三个独立阶段：已取得的 `file_token` 可直接用于再次创建，已取得的 `minute_token` 可直接重新查询，重复上传或重复创建会生成重复的文件或妙记。

## 修改妙记标题

`minutes +update --minute-token <token> --topic <title> --as user`。参数见 [`lark-minutes-update`](../references/lark-minutes-update.md)。

## 替换 AI 总结

`minutes +summary --minute-token <token> --summary <text> --as user` 覆盖总结全文。可渲染的 Markdown 子集见 [`lark-minutes-summary`](../references/lark-minutes-summary.md)。

## 增删改 AI 待办

妙记 AI 待办不是飞书任务；修改妙记待办用 `minutes +todo`，不走 `lark-task`。

```bash
lark-cli minutes +todo --minute-token <token> --operation add|update|delete ... --as user
```

- 多条变更可用 `--todos` 一次批量提交。
- 更新或删除需要 `todo_id`，取自 `minutes +detail --minute-tokens <token> --todo` 的返回；列表顺序不是 ID。
- 妙记待办没有独立的负责人字段，负责人以纯文本 `@姓名` 写进待办内容；创建时的 `--as` 身份不代表负责人。

批量结构、字段组合和负责人写法见 [`lark-minutes-todo`](../references/lark-minutes-todo.md)。

## 批量替换逐字稿关键词

`+word-replace` 修改妙记「转写／逐字稿／文字记录」中的字面词条（同一产物的不同叫法）。`--minute-token` 只接受裸妙记 token（如 `obcn...`）：取自 `minutes +search` / `vc +recording` 等返回的 token，或妙记 URL 路径最后一段（去掉 query）；不接受标题、会议主题或完整 URL。

```bash
lark-cli minutes +word-replace --minute-token <token> --replace-words '[{"source_word":"<old>","target_word":"<new>"}]' --as user
```

- 多组替换放在同一个 JSON 数组中。
- 至少一个关键词命中即返回成功，`data.message` 列出 Succeeded 和 Failed 关键词；重新提交已成功的词会把新词再替换一遍。
- 全部关键词都没命中返回 `not_found`，是参数问题（写法、大小写、空格），不是权限问题。

## 替换逐字稿说话人

`--from-speaker-id` 只接受 speakerlist 返回的 `speaker_id`，不接受展示名；`--to-user-id` 只接受 `ou_` open_id，姓名用 [`lark-contact`](../../lark-contact/SKILL.md) 解析。speakerlist 查询与参数见 [`lark-minutes-speaker-replace`](../references/lark-minutes-speaker-replace.md)。

## 查看妙记授权列表

查看妙记协作者及其查看 / 编辑权限用 Drive 协作者列表，参数见 [`drive +member-list`](../../lark-drive/references/lark-drive-member-list.md)：

```bash
lark-cli drive +member-list --token "<minute_url>" --as <source_identity> --format json
```

完整妙记 URL 可自动推断资源类型为 `minutes`；裸 `minute_token` 必须显式传 `--type minutes`。返回 `items[]` 以 `member_id` 标识成员。

## 分配妙记权限

把妙记分享给某人、授予查看或编辑权限，用 `drive +member-add` 修改目标妙记的协作者；`minutes +apply-permission` 只为当前调用身份向所有者申请权限，不能给他人授权。参数见 [`drive +member-add`](../../lark-drive/references/lark-drive-member-add.md)。

```bash
lark-cli drive +member-add \
  --token "<minute_url>" \
  --member-id "<open_id>" \
  --member-type openid \
  --perm view \
  --yes \
  --as <source_identity> \
  --format json
```

- 完整妙记 URL 可自动推断资源类型为 `minutes`；裸 `minute_token` 必须显式传 `--type minutes`。
- `--perm` 取 `view` 或 `edit`；妙记不支持 `full_access`。
- 目标成员已有不同权限时，`member-add` 回执不能证明权限已被覆盖或降级；以 `drive +member-list` 按 `member_id` 查到的权限为准。

## 为当前身份申请妙记权限

```bash
lark-cli minutes +apply-permission --minute-token <token> --perm view|edit --as <source_identity>
```

这是向妙记所有者发出的异步申请，所有者同意前仍无权限。申请的是当前 `--as` 主体的权限，沿用触发无权错误时的身份才能解决那次调用。`permission_denied` 表示对该妙记没有编辑权，不等于 OAuth scope 缺失。身份和权限语义见 [`lark-minutes-apply-permission`](../references/lark-minutes-apply-permission.md)。

## ASR/AI 额度不足

`minutes +upload`、`+summary`、`+todo` 和 `+word-replace` 都可能返回 `quota_exceeded`，表示 ASR/AI 额度已耗尽。`+upload` 是额度不足以转写这个音视频，妙记根本没有创建；其余三个是该妙记生成时额度就已用尽、AI 产物未完整生成，写操作无法落库。

额度详情在妙记详情页查看；CLI 无法补充或提升额度，重试同样的请求不会成功。这不是权限问题，`+apply-permission` 和 `auth login --scope` 都解决不了。
