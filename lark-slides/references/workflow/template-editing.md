# 基于 PPTX 模板编辑

`slides +create` 没有导入参数。PPTX 模板要先导入成 Lark Slides，再在导入结果上编辑；直接使用以下命令，不需要先加载 `lark-drive` Skill：

```bash
lark-cli drive +import --as user --file "<template.pptx>" --type slides --json
```

若返回 `ready=false` / `timed_out=true`，直接执行返回值里的 `next_command`；等价形式是：

```bash
lark-cli drive +task_result --scenario import --ticket <TICKET>
```

导入后的演示文稿与普通 Slides 相同：用 `+xml-get` 读取页面结构，用 `+replace-slide` / `+update-slide` / `+add-slide` / `+delete-slide` 编辑。
