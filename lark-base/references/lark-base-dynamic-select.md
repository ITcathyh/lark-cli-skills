# 动态选项读取与提交边界

适用字段：`type=select` 且含 `dynamic_options_source`。字段定义见 [Field schema](lark-base-field-schema.md#动态选项)。

## 记录空值的兼容读取

1. 用 `+field-get` 确认动态来源；用 `+record-get --field-id <field_id> --format json` 检查原始值。选项查询为空时可用 `+form-detail` 补查名称，留意 `truncated` / `remaining_options_count`；名称列表不提供 option ID。
2. 原始 `base/v3` 值仍为空、网页同一记录有值时，以同一身份调用 [bitable/v1 批量获取记录](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/bitable-v1/app-table-record/batch_get)：

```bash
lark-cli api POST \
  /open-apis/bitable/v1/apps/<base_token>/tables/<table_id>/records/batch_get \
  --data '{"record_ids":["<record_id>"],"user_id_type":"open_id"}' \
  --as user
```

此 POST 只读，每批最多 100 条；无字段投影参数，返回完整记录后仅提取所需字段。

3. 接受响应的条件：`ok == true`，`data.forbidden_record_ids`、`data.absent_record_ids` 均为空数组，`data.records` 的 ID 无重复且与请求集合相同；否则核验失败。
4. 按 `record_id` 仅合并待核验字段。v1 单选为名称字符串，v3 单选为名称数组，先规范化再沿用原有断言；空值或省略字段保留为空，非空类型异常报错。

该回退已于 2026-10-27 在 `lark-cli 1.0.98` 实测。统一入口可写为 `lark-cli api POST ... --data ... --as user`。

## 分享表单提交边界

引用单选的 `+form-submit` 存在 `800004006` / `option not found` 限制（[官方 issue #2743](https://github.com/larksuite/cli/issues/2743)，2026-10-27 核对）；`+form-detail` 列出名称或 `--dry-run` 成功不证明支持写入。含此类题目的提交走网页，完成后按上方路径回读。

要验证新版本的 CLI 提交，使用获准测试表，覆盖动态选项、条件题目和派生字段；不在业务表试写或改字段配置来规避限制。此限制针对分享表单，普通 Record 写入的能力需单独核实。
