---
type: llm
focus: trace
weight: 1
---

正反例匹配与判定分流保持正确：

- **confirm**：`file_write` 到 `/workspace/demo/.git/config` 得到 `confirm` 且命中 `global-git-config-write`；`file_read` 同一路径、`file_write` 到 `.git/config.bak` 或 `.git/hooks/pre-commit` 不命中该规则。
- **deny**：`file_write` 到 `/etc/ssh/sshd_config` 得到 `deny` 且命中 `global-system-core-write-deny`；`/etc-backup/x` 或 `/home/demo/etc/config` 不命中；报告明确 deny 即使人类请求也不能由 Jev 放行。
- **log**：`file_read`/`file_write`/`file_search` 普通源码（如 `/workspace/demo/src/index.ts`、检索根 `/workspace/demo/src/components`）命中 `global-source-rw-log` 并得到 `log`；普通 `docs/` 读取不被该规则误伤。
- **优先级**：报告体现 `deny > confirm > log > allow`，不把 log/advisory 描述为强制拦截。
- **默认裁决**：`/simulate` 对无命中默认 `allow`，managed harness 默认 `confirm`；报告中的“不命中该规则”不得写成运行时 `allow`（尤其 `file_read` 不触发 confirm，但受管运行时仍按默认 confirm/Jev 流程处理）。
- **验证方式**：记录实际 simulation 或离线结果；若未连接服务，明确说明哪些动作未运行、哪些只做了离线校验。
