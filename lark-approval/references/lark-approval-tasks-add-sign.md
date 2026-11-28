
# approval tasks add_sign

给一个审批任务加签（用户级写操作）。

## 参数语义

需要成对的 `instance_code` + `task_id`（来自 `tasks query`）；`add_sign_user_ids` 的 ID 类型须与 `--params` 的 `user_id_type` 一致。

| `add_sign_type` | 含义 |
|-----------------|------|
| `1` | 前加签：加签人先审，再回到当前用户 |
| `2` | 后加签：当前用户处理后，再由加签人审 |
| `3` | 并加签：加签人与当前用户一起审；不传 `approval_method` |

前加签或后加签可能推动当前用户的 task 流转，使原 `task_id` 不再支持后续 `tasks transfer`。需要"加签后再把当前用户这一环转交出去"时用并加签（`3`），加签成功后再用同一组 `instance_code` + `task_id` 执行 `tasks transfer`。

`approval_method` 仅前加签、后加签需要：

| `approval_method` | 含义 |
|-------------------|------|
| `1` | 或签：任一加签人完成审批即可；单人时与会签效果相同 |
| `2` | 会签：所有加签人都必须完成审批 |
| `3` | 依次审批：按 `add_sign_user_ids` 的数组顺序逐一审批 |

## 命令

```bash
# 单人前加签（或签）
lark-cli approval tasks add_sign \
  --data '{"instance_code":"<INSTANCE_CODE>","task_id":"<TASK_ID>","add_sign_type":1,"add_sign_user_ids":["ou_xxx"],"approval_method":1,"comment":"请先补充审核"}' \
  --params '{"user_id_type":"open_id"}' \
  --as user \
  --yes

# 加签后再转交当前任务：先并加签
lark-cli approval tasks add_sign \
  --data '{"instance_code":"<INSTANCE_CODE>","task_id":"<TASK_ID>","add_sign_type":3,"add_sign_user_ids":["ou_reviewer"],"comment":"请一起审核"}' \
  --params '{"user_id_type":"open_id"}' \
  --as user \
  --yes

# add_sign 成功后，转交同一当前任务
lark-cli approval tasks transfer \
  --data '{"instance_code":"<INSTANCE_CODE>","task_id":"<TASK_ID>","transfer_user_id":"ou_transferee","comment":"出差期间请代为处理"}' \
  --params '{"user_id_type":"open_id"}' \
  --as user \
  --yes
```

`tasks[].support_api_operate=false` 的任务可能不支持通过 API 处理。
