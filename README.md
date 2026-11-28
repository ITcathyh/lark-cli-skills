<div align="center">

# 🪶 Lark CLI Skills · Optimized

### 官方 [`larksuite/cli`](https://github.com/larksuite/cli) Skills 的精修优化版

在官方 25 个 skill 的基础上实修 24 个：剥通用知识、砍参数手册、去流程教条，按 `lark-cli 1.0.98` 逐条校准 —— 每个命令只留一条照抄即跑的真实调用。

<br />

![upstream](https://img.shields.io/badge/upstream-larksuite%2Fcli-3370ff)
![lark-cli](https://img.shields.io/badge/lark--cli-1.0.98-3370ff)
![skills](https://img.shields.io/badge/skills-24%20of%2025-2ea44f)
![files](https://img.shields.io/badge/files-526%20→%20441%20(-16%25)-2ea44f)
![review](https://img.shields.io/badge/review-Astra%20passed-9333ea)
![license](https://img.shields.io/badge/license-MIT-f59e0b)

![last commit](https://img.shields.io/github/last-commit/ITcathyh/lark-cli-skills)
![top language](https://img.shields.io/github/languages/top/ITcathyh/lark-cli-skills)
![repo size](https://img.shields.io/github/repo-size/ITcathyh/lark-cli-skills)

</div>

---

## 🎯 与官方版的区别

本仓不是另起炉灶，而是对官方 `larksuite/cli` 内置 skills 的**减法重制**：命令覆盖面不变，删掉 agent 不需要的冗余，修正与真实 CLI 行为不符的描述。

| 维度 | 优化动作 | 收益 |
| --- | --- | --- |
| 通用知识 | 删去体裁写作、通用分析与 SQL 方法、输出模板等与 lark-cli 无关的内容 | skill 只讲飞书操作，不教写作 |
| 参数手册 | 删去 `--help` / `schema` 已给出的参数表、通用 flag、scope 行与变体示例，每条命令只留一条典型调用 | 查得到就跑得通，token 占用更小 |
| 流程教条 | 删去强制流程与规划文件、审美与排版规范、回复模板、交互话术 | 交还 agent 自主决策，没有 SOP 束缚 |
| 行为准确性 | 对照 `lark-cli 1.0.98` 逐条修正与实际行为不符的说法，平台限制与错误码写在命令旁 | 文档即实测，不靠猜 |
| 工作流 | 两个 workflow skill 压成命令链 + 指向原子 skill 的链接，shortcut 说明缩成一句 | 无重复段落，路由不漂移 |
| 转发壳 | 官方 `lark-note` 仅是转发到 `lark-meeting` 的兼容入口，无业务内容，不收录 | 24 个 skill 个个有实质内容 |

净效果：**526 个文件精修到 441 个（-16%），命令覆盖不缩水**，全部文件带 SHA-256 校验。

## ✨ 特性

- **全覆盖** — 即时通讯、云文档、多维表格、幻灯片、日历会议、邮件任务、审批 OKR、妙搭应用与 OpenAPI 兜底，飞书办公全场景一张操作地图。
- **照抄即用** — 每个命令一条经过实测的典型调用，参数细节交给 `lark-cli --help`，不在文档里抄第二遍。
- **边界清晰** — 每个 skill 开头写清"什么情况该转走"，Base vs Sheets、Doc vs Wiki 这类相近能力不再走错门。
- **可校验可追溯** — 441 个文件全部纳入 `SHA256SUMS`；`manifest.json` 记录 CLI 版本、复审版本与完整清单。

## 📦 Skill 目录

### 💬 即时通讯与事件

| Skill | 能力 |
| --- | --- |
| [lark-im](lark-im/) | 消息收发与搜索、群聊成员、加急、聊天附件、Feed 置顶与交互卡片 |
| [lark-contact](lark-contact/) | 按姓名 / 邮箱查用户、按 ID 查资料、搜索可见机器人与智能体 |
| [lark-event](lark-event/) | 消息、卡片回调、审批、任务、会议等实时事件的订阅与流式消费 |

### 📄 文档与云空间

| Skill | 能力 |
| --- | --- |
| [lark-doc](lark-doc/) | Docx 正文与思维笔记的读取、创建、编辑，文内图片附件 |
| [lark-wiki](lark-wiki/) | 知识空间节点层级、成员与个人文档库管理 |
| [lark-markdown](lark-markdown/) | 飞书原生 Markdown 文件的创建、编辑与版本差异对比 |
| [lark-drive](lark-drive/) | 文件搜索、上传下载、导入导出、权限评论、密级与版本 |

### 📊 数据与演示

| Skill | 能力 |
| --- | --- |
| [lark-base](lark-base/) | 多维表格的表、记录、字段、视图、表单、仪表盘与自动化 |
| [lark-sheets](lark-sheets/) | 电子表格读写、公式、图表、透视筛选，Excel / CSV 导入导出 |
| [lark-slides](lark-slides/) | 幻灯片页面编辑、截图、模板改写与历史回滚 |
| [lark-whiteboard](lark-whiteboard/) | 云文档画板读取、图片 / SVG / 源码导出与内容编辑 |

### 🗓️ 日程、会议、邮件与任务

| Skill | 能力 |
| --- | --- |
| [lark-calendar](lark-calendar/) | 日程、参会人、忙闲查询、推荐时段与会议室预订 |
| [lark-meeting](lark-meeting/) | 会议记录、智能纪要 / 逐字稿 / 妙记，机器人参会与会中互动 |
| [lark-mail](lark-mail/) | 邮件收发搜索、草稿、收信规则、模板与新邮件监听 |
| [lark-task](lark-task/) | 任务与子任务、清单分组、成员提醒、任务智能体主页 |

### 🏢 组织管理

| Skill | 能力 |
| --- | --- |
| [lark-approval](lark-approval/) | 审批定义与实例查询、发起审批、同意 / 拒绝 / 转交 / 撤回等全操作 |
| [lark-okr](lark-okr/) | OKR 周期、目标、关键结果、对齐关系与进展评论 |
| [lark-attendance](lark-attendance/) | 个人考勤打卡记录查询 |

### 🧩 应用与扩展

| Skill | 能力 |
| --- | --- |
| [lark-apps](lark-apps/) | 妙搭（Spark / Miaoda）应用开发、创意 HTML、部署、数据库与运维 |
| [lark-openapi-explorer](lark-openapi-explorer/) | 已注册命令未覆盖时，直接查找并调用飞书原生 OpenAPI |
| [lark-skill-maker](lark-skill-maker/) | 把飞书 API 操作封装成新的可复用 skill |

### 🔁 工作流与公共基座

| Skill | 能力 |
| --- | --- |
| [lark-workflow-meeting-summary](lark-workflow-meeting-summary/) | 汇总一段时间的会议纪要，生成会议周报与内容回顾 |
| [lark-workflow-standup-report](lark-workflow-standup-report/) | 汇总日程与未完成任务，生成开工 / 站会摘要 |
| [lark-shared](lark-shared/) | 登录退出、user / bot 身份、scope 授权、权限错误等所有 skill 的公共规则 |

## 🚀 快速开始

前置要求：已安装并登录 [`lark-cli`](https://github.com/larksuite/cli)。

```bash
# 1. 克隆
git clone https://github.com/ITcathyh/lark-cli-skills.git
cd lark-cli-skills

# 2. 校验全部文件完整性（可选但推荐）
shasum -a 256 -c SHA256SUMS      # macOS
# sha256sum -c SHA256SUMS       # Linux

# 3. 安装到 skills 目录
mkdir -p ~/.agents/skills
cp -R lark-* ~/.agents/skills/
```

复制会覆盖目标目录中的同名 skill。各 skill 之间保留相对引用，请整目录一起安装，不要只拷贝单个 skill。

## 🧪 质量与验证

| 验证项 | 结果 |
| --- | --- |
| 文件完整性 | 441 / 441 通过 SHA-256 校验 |
| 独立复审 | Astra 独立复审通过，3 项发现已修复并复审 |
| 路由语义探针 | 82 / 82 符合预设 |
| Slides 工具测试 | 232 项全部通过 |

> ⚠️ 复审与测试覆盖命令路由、参数语义与 Slides 工具链；**远端业务写入未做实测**，高危写操作请先在测试租户验证。

## 🗂️ 目录结构

```text
.
├── lark-im/                     # 每个 skill = SKILL.md + references/ + scripts/ + assets/
├── lark-base/
├── ...                          # 共 24 个 lark-* 目录
├── manifest.json                # CLI 版本、复审版本、skill 清单与文件数
├── SHA256SUMS                   # 441 个文件的 SHA-256（可逐条校验）
├── LICENSE
└── README.md
```

## 📐 设计原则

1. **工具手册，不是 SOP** — 只写命令、数据模型、平台行为与错误处理；不写流程模板、审美教条和回复话术。
2. **一命令一范例** — 保留一条可直接照抄的典型调用，变体与参数表交给 `lark-cli --help`。
3. **行为忠于实测** — 所有说法对照 `lark-cli 1.0.98` 校准，平台限制和错误边界与命令放在一起。
4. **路由先于执行** — 每个 skill 明确"什么情况该转走"，相近能力边界写在开头。

## 🔗 相关项目

- [larksuite/cli](https://github.com/larksuite/cli) — 上游项目，本仓优化所基于的官方 Lark / 飞书命令行工具与原始 skills

## 📄 License

本仓基于 [larksuite/cli](https://github.com/larksuite/cli) 修改而来，上游项目采用 MIT License（© 2026 Lark Technologies Pte. Ltd.），完整许可见 [LICENSE](LICENSE)。

所有修改与优化内容 © 2026 ITcathyh，同样在 MIT License 下发布。
