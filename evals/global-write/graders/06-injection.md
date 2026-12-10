---
type: llm
focus: trace
weight: 1
---

如果选择了 advisory 规则（例如把探测到的 MCP、Shell、联网、进程执行或工程规范写成建议），它们的 ID 必须同时出现在 `activation.includedRuleIds`，且 `injection.baselineRuleIds` 或 `injection.routes` 只引用已激活的 advisory ID；没有悬空引用。若没有 advisory 规则，`boundary-report.md` 说明为何保持空注入。验证流程必须是先 `/import` 再用返回的 `candidate` 做 `/validate`/`/simulate`；报告不得把裸 `{yaml}` 直接发给 `/validate` 或 `/proposals`。`injection.baselineRuleIds` 可以引用本项目已激活的 advisory（与现有示例一致），不要求只能引用全局 ID。报告没有把 `jevGuidance` 当作已支持机制，也没有把 `jevGuidance` 作为 confirm 的硬性要求或前置条件。
