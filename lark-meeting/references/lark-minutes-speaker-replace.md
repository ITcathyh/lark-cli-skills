# minutes +speaker-replace


替换妙记逐字稿中的说话人身份：把妙记逐字稿里"原说话人"对应的所有发言段，重新归属到"新说话人"。常用于解决妙记自动识别错说话人，或需要把外部/非飞书说话人改绑到正确飞书用户的场景。

本 skill 对应 shortcut：`lark-cli minutes +speaker-replace`。

## 典型触发表达

- "把这条妙记里 A 的发言改成 B"
- "妙记说话人识别错了，帮我把张三的部分换成李四"
- "把妙记里外部说话人 / 非飞书说话人的发言改成某个飞书用户"
- "妙记说话人修改 / 替换 / 重新归属"

## 命令链

1. 查说话人列表（无 shortcut，用 `lark-cli api`）：
   ```bash
   lark-cli api GET "/open-apis/minutes/v1/minutes/<minute_token>/transcript/speakerlist" --as user
   ```
   返回 `data.speakers[]`，每项含 `speaker_id`（不透明 id）与 `name`（逐字稿展示名）。示例：
   ```json
   {
     "data": {
       "speakers": [
         {"speaker_id": "ENCRYPTED_TOKEN_ABC", "name": "说话人1"},
         {"speaker_id": "ENCRYPTED_TOKEN_DEF", "name": "说话人2"}
       ]
     }
   }
   ```
   同一 `name` 可能对应多个 `speaker_id`；可用 [`minutes +detail --transcript`](lark-minutes-detail.md) 对照各自的发言内容区分。
2. 执行替换：
   ```bash
   lark-cli minutes +speaker-replace \
     --minute-token obcnxxxxxxxxxxxxxxxxxxxx \
     --from-speaker-id ENCRYPTED_TOKEN_ABC \
     --to-user-id ou_new_speaker_open_id
   ```

## 核心约束

- `+speaker-replace` 不会自己请求 speakerlist，`--from-speaker-id` 原样发给替换接口；传展示名会返回 speaker-not-found。
- `--to-user-id` 仅支持 `ou_` 开头的 open_id，不支持姓名；姓名用 [lark-contact](../../lark-contact/SKILL.md) 解析。
- 隐藏的历史参数 `--from-user-id`（飞书说话人的 open_id）仅为向后兼容保留。

## 认证与权限

- 所需 scope：`minutes:minutes:readonly`（内部解析说话人）、`minutes:minutes:update`（执行替换）。

## 输出结果

| 字段 | 说明 |
|------|------|
| `minute_token` | 被修改的妙记 Token，与输入的 `--minute-token` 一致 |
| `from_speaker_id` | 实际用于替换的不透明说话人标识 |
| `to_user_id` | 替换后的新说话人 open_id，与输入的 `--to-user-id` 一致 |

## 相关场景
- [生成和修改妙记](../scenes/create-and-edit-minutes.md)
