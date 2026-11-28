# lark-apps 本地开发

适用：把妙搭应用（full_stack、frontend 或 html）源码拉到本地，用本地 code agent/IDE 开发、再发布。其中调试数据库仅 full_stack 适用（frontend / html 无数据库）。

新建应用从 `+create` 开始；已有应用跳过 `+create`，解析 `app_id` 后 `+init`（或 `+git-credential-init` + `git clone`）拉到本地。

## 端到端流程（新建应用）

### full_stack

`+create(full_stack)` -> `+init`（或手动 `+git-credential-init` + `git clone`）-> 读仓库 Skill -> `npm install && npm run dev` -> 按需 `+db-*` 调库 -> commit/push/release。改动含自动化 handler 时，trigger 状态与发布的关系见 [automation](lark-apps-automation.md)。

```bash
# 新建 full_stack 应用
lark-cli apps +create --as user --name "审批系统" --app-type full_stack \
  --description "支持登录、提交申请、多级审批、状态查询"

# 初始化本地仓库
lark-cli apps +init --as user --app-id app_xxx --dir ./approval-app

# 进入仓库后按项目脚手架启动
cd ./approval-app
npm install
npm run dev

# 开发完成后：提交本次改动 -> git push origin sprint/default -> +release-create
git add <本次开发的文件>
git commit -m "feat: ..."
git push origin sprint/default
lark-cli apps +release-create --as user --app-id app_xxx --branch sprint/default --apply-reason "发布审批系统功能更新"
```

### frontend

纯前端应用（vite-react，无数据库）。流程与 full_stack 一致——`+init` 装依赖、`npm run dev`、commit/push/release——差别是无 `+db-*` 调库步骤。

```bash
lark-cli apps +create --as user --name "JSON 格式化工具" --app-type frontend \
  --description "纯前端交互工具，无需数据库"
lark-cli apps +init --as user --app-id app_xxx --dir ./json-tool
cd ./json-tool
npm install
npm run dev

git add <本次开发的文件>
git commit -m "feat: ..."
git push origin sprint/default
lark-cli apps +release-create --as user --app-id app_xxx --branch sprint/default --apply-reason "发布 JSON 格式化功能更新"
# 发布是异步的：+release-get 返回 status=finished 才算部署完成、拿到 online_url
lark-cli apps +release-get --as user --app-id app_xxx --release-id <上一步返回的 release_id>
```

### html

`+create(html)` → `+init` → 在 repo 根目录产出 HTML 及关联文件（规范见 [`creative-design`](../creative-design/creative-design.md)）→ `git add .` + `git commit` → `git push origin sprint/default` → `+release-create`（不传 `--apply-reason`）→ `+release-get`。已有 app 迭代时从 `+init` 开始。

创意模式模板无 `src/` 目录，文件直接放仓库根目录；buildless，`+init` 跳过依赖安装，无需 `npm install`。已提前生成的产物可用 `+init --source-path` 并入，或在 init 后拷到仓库根目录。

```bash
lark-cli apps +create --name "活动页" --app-type html --as user
lark-cli apps +init --app-id app_xxx --dir ./my-page
cd ./my-page
# 在 repo 根目录产出 HTML 及关联文件
git add .
git commit -m "feat: ..."
git push origin sprint/default
lark-cli apps +release-create --app-id app_xxx
```

`+init` 是便捷入口；想逐步手动控制时，先 `+git-credential-init` 拿 `repository_url`，再用原生 `git clone` / `git checkout sprint/default`。

## 仓库内领域 guide

`+init` 出的仓库在 `.agents/skills/` 下带领域 guide：`plugin-guide/SKILL.md` 定义插件目录、实例配置规则和调用代码生成方式；`trigger-guide` 定义自动化业务 handler 的实现与接入约束（Apps 触发器配置见 [automation](lark-apps-automation.md)）。`+init` 只准备本地项目，不生成或替代这些 guide；缺失时由项目维护方补齐，本 reference 不提供其安装命令或版本。

## 改完代码后部署上线

`+release-create` 部署的是远端 `sprint/default` 上**已 push** 的提交，不是本地工作区——未 commit / 未 push 的改动不会进入发布；它不检查工作区是否干净。

1. `git add <本次相关文件>` + `git commit`。
2. `git push origin sprint/default`（非 fast-forward 时先 `git pull --rebase origin sprint/default`；服务端拒绝 force-push）。
3. 发起部署，记下返回的 `release_id`：`html` 执行 `lark-cli apps +release-create --as user --app-id <app_id> --branch sprint/default`；`frontend` / `full_stack` 加 `--apply-reason "<理由>"`（规则见 [`lark-apps-release-create.md`](lark-apps-release-create.md)）。
4. `lark-cli apps +release-get --as user --app-id <app_id> --release-id <release_id>` 查询同一轮状态，状态语义见 [`lark-apps-release-get.md`](lark-apps-release-get.md)。

## 领域规则

- 代码读写走原生 `git`；CLI 负责凭证、初始化、发布和数据库调试。不存在 `apps +pull` / `apps +push` / `apps code +read` 这类代码读写 shortcut。
- `+init` 会编排 `+git-credential-init`、`git clone`、切到 `sprint/default`、运行脚手架，并在有变更时提交/推送。目标目录约束见 [`+init`](lark-apps-init.md)。
- `sprint/default` 是工作分支；`main` 是发布态快照，由 `+release-create` 成功后服务端 fast-forward 推进；服务端护栏禁直推 `main`、拒 force-push、要求 `sprint/default` fast-forward。
- 已拉到本地后，pull/push/diff/log 都用原生 git；云端 `sprint/default` 比本地新时，先 `git pull --rebase origin sprint/default`，解决冲突后再 push 和 publish。
- `git clone` / `git pull` / `git push` 报认证失败、401/403、credential helper 缺失或 token 过期时，重新执行 `lark-cli apps +git-credential-init --app-id <app_id> --as user` 刷新本地 Git 凭证后重试原 git 命令；不要手动复制 token 或把 token 拼进 remote URL。刷新也失败时，可能是环境限制（如沙箱中 macOS Keychain 不可用、Linux 加密文件目录不可写）。
- 环境变量由脚手架在本地启动时处理；需要手动刷新时用 `+env-pull`。
- DB 调试用 `+db-table-list` / `+db-table-get` / `+db-execute`；不要裸连数据库或自行拼连接串。环境语义见 [`lark-apps-db.md`](lark-apps-db.md)。在 dev 写入不能证明线上 handler 已验证；dev 的库结构变更随应用发布 `+release-create` 上线，也可用 `+db-env-migrate` 单独发布（见 db.md）。
