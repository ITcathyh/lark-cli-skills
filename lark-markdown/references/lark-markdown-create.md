# markdown +create

在 Drive 中创建一个原生 Markdown 文件（`.md`），支持创建到普通 Drive 文件夹或 Wiki 节点下。

## 命令

```bash
# 直接用行内内容创建
lark-cli markdown +create \
  --name README.md \
  --content '# Hello'

# 从本地 .md 文件创建
lark-cli markdown +create \
  --file ./README.md

# 创建到指定文件夹
lark-cli markdown +create \
  --folder-token fldcn_xxx \
  --file ./README.md

# 创建到指定 wiki 节点
lark-cli markdown +create \
  --wiki-token wikcn_xxx \
  --file ./README.md
```

## 关键约束

- `--content` 与 `--file` 必须二选一
- `--folder-token` 只能是 Drive 文件夹，`--wiki-token` 只能是 Wiki 节点；两者都接受对应的完整 URL 并归一成 token
- 只有 docx/sheet/base 等文档 URL 时，先用 `lark-cli wiki +node-get --node-token <url>` 解析出 Wiki `node_token`
- 传 `--wiki-token` 时，返回值中不会附带 `/file/<token>` URL，因为 wiki 承载文件没有稳定的独立 file URL

## 返回值

```json
{
  "ok": true,
  "identity": "user",
  "data": {
    "file_token": "boxcnxxxx",
    "file_name": "README.md",
    "size_bytes": 1234
  }
}
```

以 bot 身份创建时，CLI 会尝试为当前 CLI 用户授予该文件的 `full_access`，结果里额外返回 `permission_grant`：`status = granted` 表示已授权；`skipped` 表示本地没有可用的当前用户 `open_id`（用户 `auth login` 后才可授权）；`failed` 表示文件已创建但授权失败，附失败原因。自动授权不等于 owner 转移。

## 错误码

- `not_found` / `1061044`：父目录或 wiki 节点不存在，或 token 类型放错参数。
- `quota_exceeded` / `1061101`：目标存储空间配额已满。
- `server_error` / `233523001`：服务端错误。
