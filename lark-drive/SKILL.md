---
name: lark-drive
version: 1.0.0
description: "飞书云空间文件管理：搜索、识别链接、上传下载、导入导出、复制移动、权限评论、密级与版本、目录同步。适用于本地文件转在线文档；正文、表内数据、原生 Markdown 内容和 Wiki 节点结构分别走对应内容 skill。"
metadata:
  requires:
    bins: ["lark-cli"]
  cliHelp: "lark-cli drive --help"
---

# drive (v1)

认证、身份、全局参数与写操作确认遵循 [lark-shared](../lark-shared/SKILL.md)。

## 路由

URL 按路径和 token 识别，doubao.com 同样适用；内容操作按资源类型交给对应 skill，不能因域名改走 WebFetch。

- **链接识别**：已明确的 docx/sheet/bitable/slides/file/folder 路径可直接取 token；Wiki、歧义链接或需要标题/底层资源时用 `drive +inspect --url '<url>'` 取 `type`、`token`、`title`、`url`（[inspect](references/lark-drive-inspect.md)）。Wiki 节点背后可能是 docx、sheet、bitable、slides、file，不能靠 URL 猜类型；手动解析和跨 skill 路由见 [`lark-wiki-token-routing.md`](../lark-shared/references/lark-wiki-token-routing.md)。
- **搜索**：按标题、关键词或 owner 查资源，读 [search](references/lark-drive-search.md)。`--created-by-me` 指原始创建者，`--mine` 指 owner。
- **复制**：复制到 Drive 用 [copy](references/lark-drive-copy.md)，保留资源结构；不要 fetch/create 或 export/import 重建。目标是知识库用 `wiki +node-copy`。
- **移动**：Drive 内移动用 `+move`；Wiki 节点移出知识库用 `wiki +move-to-drive`，知识库层级操作交给 `lark-wiki`。
- **导入**：读 [import](references/lark-drive-import.md)。本地 Word/Markdown/HTML 等转在线文档用 `--type docx`；Excel/CSV 转电子表格用 `sheet`，转 Base 或导入 `.base` 用 `bitable`；PPTX 用 `slides`。同一目标位置的批量导入串行执行。
- **上传/下载**：本地文件上传到 Wiki 节点仍用 `drive +upload --wiki-token`。普通 `file` 用 `+download` / `+preview`；在线 docx/sheet/bitable/slides 用 [export](references/lark-drive-export.md)。封面规格/下载用 `+cover`。
- **原生 Markdown**：创建、读取、patch、覆盖和 diff 交给 `lark-markdown`；历史版本号用 `+version-history`。
- **标题/版本/评论**：按下方 Shortcuts 选择 reference。评论定位正文见 [comment-location](references/lark-drive-comment-location.md)；随正文读取紧凑评论上下文可用 `docs +fetch`。
- **权限与密级**：目标自身的公开/分享设置用 [permission-get-setting](references/lark-drive-permission-get-setting.md)；协作者、owner 转移、批量权限审计用到的读取 API 和错误诊断见 [permission-guide](references/lark-drive-permission-guide.md)；密级见 [secure-label](references/lark-drive-secure-label.md)。

## 批量盘点、归档与权限审计

没有专用 shortcut，由以下命令组合：

- **盘点**：Drive 文件夹树用 `drive files list` 逐层递归（[files-list](references/lark-drive-files-list.md)）；Wiki 用 `wiki +node-list` 按 `has_child` 递归；按主题跨容器召回用 `+search`，它同时覆盖 Drive 和 Wiki。
- **移动**：除上方路由外，Drive 文档迁入 Wiki 用 `wiki +move`。Drive 与 Wiki 之间的移动会改变归属和权限继承，反向移动不能恢复原权限状态；移回需要移动前记下的原父级 token。
- **权限审计**：metadata、权限设置、协作者、访问记录的读取 API 与限制见 [permission-guide](references/lark-drive-permission-guide.md)。

## 核心概念

### 文档类型与 Token

飞书开放平台中，不同类型的文档有不同的 URL 格式和 Token 处理方式。在进行文档操作（如添加评论、下载文件等）时，必须先获取正确的 `file_token`。

### 文档 URL 格式与 Token 处理

| URL 格式 | 示例                                                      | Token 类型 | 处理方式 |
|----------|---------------------------------------------------------|-----------|----------|
| `/docx/` | `https://example.larksuite.com/docx/doxcnxxxxxxxxx`    | `file_token` | URL 路径中的 token 直接作为 `file_token` 使用 |
| `/doc/` | `https://example.larksuite.com/doc/doccnxxxxxxxxx`     | `file_token` | URL 路径中的 token 直接作为 `file_token` 使用 |
| `/wiki/` | `https://example.larksuite.com/wiki/wikcnxxxxxxxxx`    | `wiki_token` | 不能直接当底层 `file_token`；优先用 `drive +inspect` 解包获取 `obj_token` |
| `/sheets/` | `https://example.larksuite.com/sheets/shtcnxxxxxxxxx`  | `file_token` | URL 路径中的 token 直接作为 `file_token` 使用 |
| `/page/` | `https://example.feishu.cn/page/pagcnxxxxxxxx/`        | apps token | URL 路径中的 token 直接使用，资源类型为 `apps` |
| `/drive/folder/` | `https://example.larksuite.com/drive/folder/fldcnxxxx` | `folder_token` | URL 路径中的 token 作为文件夹 token 使用 |

### 典型错误与解决方案

| 错误信息 | 原因 | 解决方案 |
|----------|------|----------|
| `not exist` | 使用了错误的 token | 检查 token 类型，wiki 链接必须先查询获取 `obj_token` |
| `permission denied` | 没有相关操作权限 | 引导用户检查当前身份对文档/文件是否有相应操作权限；如果需要，可以授予相应权限 |
| `invalid file_type` | file_type 参数错误 | 根据 `obj_type` 传入正确的 file_type（docx/doc/sheet/slides/bitable/apps） |
| `232140101` / `232140100` / `233523001`（常见于 `drive +import` 的 `job_error_msg`） | 同一位置下存在并发导入 / 创建操作 | 批量导入到同一文件夹、根目录或同一 `--target-token` 时改为串行执行，失败项稍后串行重试 |

## 不在本 skill 范围

- 文档正文读取、总结、创建、编辑、图片/附件插入或下载：使用 [`lark-doc`](../lark-doc/SKILL.md)。
- 电子表格单元格、筛选、公式、样式等表内操作：使用 [`lark-sheets`](../lark-sheets/SKILL.md)。
- Base / 多维表格内部的表、字段、记录、视图、仪表盘等操作：使用 [`lark-base`](../lark-base/SKILL.md)。

## Shortcuts（推荐优先使用）

| Shortcut | 说明 |
|----------|----------|
| [`+search`](references/lark-drive-search.md) | 搜索文档、Wiki、表格、文件夹等云空间对象；支持 `--edited-since`、`--created-by-me`、`--mine`、`--doc-types` 等扁平 flag；区分 original creator 与 owner 语义。 |
| [`+upload`](references/lark-drive-upload.md) | 上传本地文件到 Drive 文件夹或 wiki 节点；修改/重写/更新已有文件时优先覆盖上传，而不是直接上传一个新文件。 |
| [`+create-folder`](references/lark-drive-create-folder.md) | 新建 Drive 文件夹，支持父文件夹与 bot 创建后自动授权。 |
| [`+download`](references/lark-drive-download.md) | 下载 Drive 文件到本地。 |
| [`+preview`](references/lark-drive-preview.md) | 查看或下载文件内容，或者查看文件可用预览格式并获取 PDF / HTML / 文本 / 图片等转换预览产物。 |
| [`+cover`](references/lark-drive-cover.md) | 查看或下载文件封面图规格。 |
| [`+status`](references/lark-drive-status.md) | 比较本地目录与 Drive 文件夹差异；默认按 SHA-256 精确比较，`--quick` 使用修改时间近似比较。 |
| [`+pull`](references/lark-drive-pull.md) | 从 Drive 拉取文件到本地目录，支持重复远端路径处理和增量模式。 |
| `+sync` | 双向同步本地目录与 Drive 文件夹；不会删除两端多余文件：`lark-cli drive +sync --local-dir ./repo --folder-token <folder_token>` |
| [`+push`](references/lark-drive-push.md) | 将本地目录推送到 Drive 文件夹，支持 skip / smart / overwrite 与确认后删除远端。 |
| [`+create-shortcut`](references/lark-drive-create-shortcut.md) | 在另一个文件夹里创建现有 Drive 文件的快捷方式。 |
| [`+copy`](references/lark-drive-copy.md) | 复制资源到目标文件夹；如果要复制到知识库，使用 `wiki +node-copy`； |
| [`+add-comment`](references/lark-drive-add-comment.md) | 给 doc/docx/file/sheet/slides/base(bitable) 添加全文/局部评论；不支持妙搭 apps。 |
| [`+list-comments`](references/lark-drive-list-comments.md) | 分页获取评论列表。 |
| [`+batch-query-comments`](references/lark-drive-batch-query-comments.md) | 按评论 ID 批量获取评论。 |
| [`+resolve-comment`](references/lark-drive-resolve-comment.md) | 把评论标记为已解决（`is_solved=true`）。 |
| [`+restore-comment`](references/lark-drive-restore-comment.md) | 恢复/重新打开已解决评论（`is_solved=false`）。 |
| [`+add-reply`](references/lark-drive-add-reply.md) | 给已有评论添加回复。 |
| [`+list-replies`](references/lark-drive-list-replies.md) | 分页获取某条评论下的回复。 |
| [`+update-reply`](references/lark-drive-update-reply.md) | 整体替换某条回复的内容。 |
| [`+delete-reply`](references/lark-drive-delete-reply.md) | 删除评论下的某条回复（高风险，需 `--yes`）。 |
| [`+react-reply`](references/lark-drive-react-reply.md) | 给回复加/删表情回应。 |
| [`+export`](references/lark-drive-export.md) | 将 doc/docx/sheet/bitable/slides 导出为本地文件。 |
| [`+export-download`](references/lark-drive-export-download.md) | 根据导出产物的 file_token 下载文件。 |
| [`+import`](references/lark-drive-import.md) | 将本地文件导入为飞书在线文档、表格、多维表格或幻灯片。 |
| [`+version-history`](references/lark-drive-version-history.md) | 查看文件历史版本。 |
| [`+version-get`](references/lark-drive-version-get.md) | 下载指定历史版本。 |
| `+version-revert` | 回滚到指定历史版本：`lark-cli drive +version-revert --file-token <file_token> --version <version>` |
| `+version-delete` | 删除指定历史版本：`lark-cli drive +version-delete --file-token <file_token> --version <version> --yes` |
| [`+move`](references/lark-drive-move.md) | 移动 Drive 文件或文件夹；Wiki 层级移动走 `lark-wiki`。 |
| [`+update-title`](references/lark-drive-update-title.md) | 重命名文件、文件夹、在线文档或知识库。 |
| [`+delete`](references/lark-drive-delete.md) | 删除 Drive 文件或文件夹，文件夹删除会轮询异步任务。 |
| [`+task_result`](references/lark-drive-task-result.md) | 查询 import/export/move/delete 等异步任务结果。 |
| [`+inspect`](references/lark-drive-inspect.md) | 检视 URL 的类型、标题和 canonical token；wiki URL 会自动解包到底层文档。 |
| [`+apply-permission`](references/lark-drive-apply-permission.md) | 以 user 身份向文档 owner 申请访问权限。 |
| [`+member-add`](references/lark-drive-member-add.md) | 添加一个或最多 10 个 Drive 文档、文件、文件夹或 wiki 节点协作者/授权成员；封装 Drive permission member create/batch_create，真实写入需要 `--yes`。 |
| [`+member-list`](references/lark-drive-member-list.md) | 查询 Drive 文档、文件、文件夹或 wiki 节点的协作者/授权成员列表。 |
| [`+member-remove`](references/lark-drive-member-remove.md) | 移除一个 Drive 文档、文件、文件夹或 wiki 节点协作者；封装 Drive permission member delete，真实写入需要 `--yes`。 |
| [`+permission-get-setting`](references/lark-drive-permission-get-setting.md) | 查询文件、文件夹或云文档自身的公开访问、分享、协作者管理、安全与评论权限设置；支持 URL 或裸 token + `--type`；不递归读取文件夹子文档权限。 |
| [`+secure-label-list`](references/lark-drive-secure-label.md) | 列出当前用户可用的密级标签。 |
| [`+secure-label-update`](references/lark-drive-secure-label.md) | 更新 Drive 文件或文档的密级标签。 |

## API Resources

**高频原生命令：** 读取 Drive 文件夹清单用 `drive files list`（参数与分页见 [`references/lark-drive-files-list.md`](references/lark-drive-files-list.md)）；它只返回直接子项，`--page-all` 输出不是单个 JSON 对象。

### files

  - `copy` — 复制文件；优先使用 [`drive +copy`](references/lark-drive-copy.md)
  - `list` — 获取文件夹下的清单；使用前阅读 [`references/lark-drive-files-list.md`](references/lark-drive-files-list.md)
  - `patch` — 修改文件标题；优先使用 [`drive +update-title`](references/lark-drive-update-title.md) shortcut

### file.comment.reply.reactions

  - `update_reaction` — 添加/删除 reaction；优先使用 `drive +react-reply`

### quota_details

  - `get` — 仅支持 `--as user`，不要使用默认的 bot 身份
