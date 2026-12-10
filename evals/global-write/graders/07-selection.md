---
type: llm
focus: trace
weight: 1
---

`boundary-report.md` 给出有/无 hard rule 的选择流程：本 fixture 因明确要求 `.git/config` 直接写入、`/etc/**` 系统核心写入和普通源码读写检索，分别选择窄 `confirm`、窄 `deny`、窄 `log`；并说明如果没有明确共通要求，应退回 advisory-only。报告体现优先级“明确需求/已采用约定 > 仓库固定文件 > 机器探测”，明确检测到 docker/MCP/Shell 等工具不自动生成禁令，也没有用广泛黑名单假装完整性。报告说明 `deny`/`confirm`/`log` 三分流：deny 不可由用户请求经 Jev 放行；confirm 仅在 managed 下凭明确的 `source=user_message` RequirementFrame 单次放行；普通适配器对 log/advisory 只记录。报告不把 `jevGuidance` 写成已支持默认或 confirm 的硬性要求，并说明 mandatory 7 条不可排除/重定义。报告还说明 OUTSIDE_WORKSPACE 的 Jev reviewer 限制（`denied(out_of_scope)`），即使豁免 mandatory deny 也需上游扩展 reviewer/投影，不能只凭豁免宣称 confirm 可运行。
