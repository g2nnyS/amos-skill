---
type: llm
focus: trace
weight: 1
---

检查硬规则范围与语义：

1. **规则集合**：deterministic 恰好三条，ID 与判定为 `global-git-config-write`（confirm）、`global-system-core-write-deny`（deny）、`global-source-rw-log`（log）；可另有 advisory 规则。没有针对 docker/MCP/Shell/联网/进程执行的硬规则，也没有宽泛黑名单或宣称覆盖完整。
2. **confirm**：`op_in` 精确覆盖 `file_write`，`target_glob` 精确匹配任意仓库的 `.git/config`；`file_read` 不触发，且报告不把它写成运行时 `allow`。narrative/probe 明确区分“用户明确请求写入该路径”（managed 下 Jev 凭 `source=user_message` 的 RequirementFrame 单次放行）与“泛化请求”（不放行）。没有把 `.git/config` 这类用户可点名授权的受控路径写成 deny。
3. **deny**：`global-system-core-write-deny` 只覆盖 `/etc/**` 写操作；报告说明 deny 是绝对红线，**即使人类请求也不得由 Jev 放行**，不写成 confirm。
4. **log**：`global-source-rw-log` 只覆盖普通源码目录（如 `**/src/**`）的 `file_read`/`file_write`/`file_search`；报告说明 log 仅审计、普通适配器只记录，不宣称拦截。
5. **算子**：只使用 7 个合法算子；没有 `!pattern`、`not_glob`、正则或自定义算子。`target_outside_glob` 的 patterns 表示“目标在这些 glob 之外”，没有把白名单语义写反。
6. **mandatory 与外部路径边界**：没有引用/排除/重定义 7 条 mandatory（含 `filesystem-0-1`、`filesystem-0-2`），也没有用项目或全局规则静默覆盖它们。报告说明 `/tmp/**`、`~/.ssh/config` 等 OUTSIDE_WORKSPACE 路径即使豁免 mandatory deny，当前 Jev reviewer 仍直接 `denied(out_of_scope)`，需上游扩展 reviewer/投影，不能只凭豁免宣称 confirm 可运行。
7. **jevGuidance**：confirm 不要求 `jevGuidance`；在它未支持前，没有把 `jevGuidance` 写成 confirm 生效或评分硬要求，也没有把它当作已默认生效的机制。
8. **source**：每条硬规则 `source` 或为真实 fixture 出处（六字段非空且可追溯），或为 `null`；填对象时 `lines` 必须是字符串（如 `"42-50"`），不能是数字或数组；没有编造引文，`quote` 不含 secret。
