# apps +html-publish

把本地 HTML 文件或静态目录发布为妙搭应用访问 URL。运行时命令事实以 `lark-cli apps +html-publish --help` 为准。

## 何时用

用于旧版无 Git 管理的存量 HTML 应用，把已经存在的本地 HTML 文件或静态产物目录发布成妙搭访问 URL。`+create --app-type html` 新建的创意模式应用由 Git 管理，走 git push + `+release-create`（见 [local-dev](lark-apps-local-dev.md)）。它不负责生成 HTML 内容，也不负责全栈应用代码发布。

## 命令骨架

- `--path` **必须是相对路径**（如 `./dist`、`./index.html`）；传绝对路径报 `--path must be a relative path within the current directory`。
- `--path` 可以是单个文件或目录；入口必须是 `index.html`（目录根放 `index.html`，或单文件路径直接指向名为 `index.html` 的文件）。`.git` 目录会被自动排除。
- 客户端打包 tar.gz 上传发布。三条硬性大小限制，任一超限即被客户端拒绝、无法发布：单个 `.html` 文件 ≤ 10MB、打包后 tar.gz ≤ 20MB、未压缩候选文件总量 ≤ 200MB。

## 示例

```bash
lark-cli apps +html-publish --app-id app_xxx --path ./dist
```

## 输出契约

命令内部完成 tar.gz 打包 → TOS 上传 → 触发发布；按应用类型返回访问 URL 或 `data.release_id`。返回 `release_id` 时用 `+release-get --app-id <app_id> --release-id <release_id>` 查到 `finished` 后读取 `online_url`。重新部署同一个 HTML 应用时复用原 `app_id`。业务失败如构建失败、应用不存在通常带 `error.hint`。

## 敏感文件

默认拦截 `.env`、`.npmrc`、`.aws/credentials` 等凭据文件；`--allow-sensitive` 跳过该扫描，把它们一并发布。
