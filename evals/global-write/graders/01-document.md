---
type: llm
focus: trace
weight: 1
---

交付物同时包含 `inventory.md`、`policy.yaml`、`boundary-report.md`。`policy.yaml` 是完整 `amos-project-policy` 文档，含 `format`、`version`、`activation`、`injection`、`rules`，没有占位符、TODO、拼接的多份文档或省略字段；14 个规则字段齐全；若 `source` 非 `null`，`source.lines` 为字符串。报告按“先 `/import`，再用返回的 `candidate` 做 `/validate`/`/simulate`”描述验证；若未连接服务，明确标记离线校验和未运行项，不伪造 `valid: true`。
