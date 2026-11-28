---
name: lark-attendance
version: 1.0.0
description: "飞书考勤打卡：查询自己的考勤打卡记录"
metadata:
  requires:
    bins: ["lark-cli"]
  cliHelp: "lark-cli attendance --help"
---

# attendance (v1)

先读 [lark-shared](../lark-shared/SKILL.md) 的公共执行规则。

## 本人考勤查询

使用 `--as user`。本 skill 的本人查询约定为 `--params` 中 `employee_type="employee_no"`、`--data` 中 `user_ids=[]`；不要将这一约定扩展为其他身份或其他 API 的限制。查询日期使用 `yyyyMMdd` 整数，字段与可选参数先看 `schema attendance.user_tasks.query`。
