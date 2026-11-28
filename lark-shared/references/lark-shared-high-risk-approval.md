# 写操作授权与 CLI 确认门禁

## 授权范围

以当前会话中的用户指令和上级执行规则为准。先核对授权是否覆盖本次动作、目标、身份及影响范围：

- 用户已明确要求执行，且这些信息已确定：继续执行；授权跨轮有效，不因换命令、进入子流程或遇到 exit 10 重复询问。
- 只要求查询、预览或草稿：不据此执行提交、发送或删除。
- 目标有歧义、范围未定、需新增对外动作，或执行会产生原授权未覆盖的影响：完成可独立进行的准备后，说明具体变化并向用户确认。例如用户只说删除某次周会，不能扩大为删除整个重复序列。
- 用户已授权 agent 选择时间、会议室等参数时，在给定约束内自行选择；未授权且候选会实质改变结果时，提供具体候选供选择。

## CLI 门禁

`high-risk-write` 命令需要确认 flag（通常 `--yes`）。风险级别见 shortcut 的 `--help` 或原生命令 schema 的 `_meta.risk`。

缺少确认 flag 时，CLI 返回 exit 10，并在 stderr 输出：

```json
{
  "ok": false,
  "identity": "bot",
  "error": {
    "type": "confirmation",
    "subtype": "confirmation_required",
    "message": "drive +delete requires confirmation",
    "hint": "add --yes to confirm",
    "risk": "high-risk-write",
    "action": "drive +delete"
  }
}
```

这表示请求尚待确认，不是网络或权限错误。按上面的授权范围判断：已有明确授权时按 `hint` 给原始 argv 追加确认 flag；没有时展示动作、目标和影响，取得确认后再执行。不能把 exit 10 本身当成用户授权，也不能换接口避开门禁。

重试使用原始参数数组，不把错误中的文本当 shell 命令执行。支持 `--dry-run` 时可预览请求；预览不执行写入，也不替代用户授权。
