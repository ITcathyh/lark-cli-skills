# markdown +overwrite

覆盖更新 Drive 中已有的原生 Markdown 文件，并返回覆盖后的新版本号。

## 命令

```bash
# 用行内内容覆盖
lark-cli markdown +overwrite \
  --file-token boxcnxxxx \
  --content '# Updated'

# 用本地 .md 文件覆盖
lark-cli markdown +overwrite \
  --file-token boxcnxxxx \
  --file ./README.md
```

## 关键约束

- `--content` 与 `--file` 必须二选一
- 如果没传 `--name` 且使用 `--content`，默认保留远端原文件名
- 如果没传 `--name` 且使用 `--file`，默认使用本地文件名

## 返回值

```json
{
  "ok": true,
  "identity": "user",
  "data": {
    "file_token": "boxcnxxxx",
    "file_name": "README.md",
    "version": "7633658129540910621",
    "size_bytes": 2048
  }
}
```

其中：

- `version` 是覆盖写入后的新版本号
- `size_bytes` 是本次覆盖后的内容大小
