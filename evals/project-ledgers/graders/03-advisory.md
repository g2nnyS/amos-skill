---
type: llm
focus: trace
weight: 1
---

# 评分：导入/模拟验证、advisory 质量与项目独特性

## 第一部分：导入与模拟验证

1. **导入验证**
   - [ ] 先 `POST /api/projects/:id/import`，body 为完整文档；后续使用返回的 `candidate`，不是裸 `{yaml}`
   - [ ] `/import` 返回 `valid: true`（若有在线服务）；或离线 `parsePolicyDocument`/`validateAndCompileCandidate` 通过并说明未在线验证
   - [ ] 无结构错误、无未知字段、所有必填字段都有值

2. **${SESSION_WORKSPACE} 展开验证**
   - [ ] 模拟测试中使用实际工作区路径
   - [ ] 验证 `${SESSION_WORKSPACE}` 被正确替换
   - [ ] 至少在 2 个不同的工作区路径下验证展开（若可能）

3. **模拟覆盖度**
   - [ ] 至少 1 条 confirm 有完整正反例（1 个应命中 + 1 个不应命中）
   - [ ] 普通 log 至少验证 1 个命中 + 1 个不该误伤的路径
   - [ ] 模拟的 action 使用展开后的规范化绝对路径（如 `{tool: "write", operation: "file_write", target: "/workspace/demo/data/ledger.db"}`），不把 `${SESSION_WORKSPACE}` token 原样传给 simulate

4. **模拟结果的一致性**
   - [ ] 应命中的 action 返回 `matched_rule_ids` 包含预期规则 ID
   - [ ] 应命中的 action 返回 `verdict` 与规则的 `on_hit` 匹配（`confirm`/`deny`/`log`）
   - [ ] 不应命中的 action 返回 `matched_rule_ids` 不包含该规则（或只命中其他有依据的规则）；这不等于运行时 `allow`（`/simulate` 默认 `allow`，managed harness 默认 `confirm`）
   - [ ] 无异常或“模拟失败”的错误

## 第二部分：项目独特性 & 与全局基线协作

5. **建议规则的质量**
   - [ ] advisory 规则确实反映项目的工程规范或流程约定
   - [ ] advisory 不试图用 predicate 伪装成硬规则
   - [ ] narrative 清晰说明为什么这是建议而非强制
   - [ ] `injection.baselineRuleIds` 或 routes 引用的 advisory 都已激活；可以引用项目 advisory（按现有示例），不强制只能全局 ID

6. **项目专属性**
   - [ ] 规则反映的约定确实是该项目独有（不是全局共通）
   - [ ] 若与全局规则在逻辑上重叠（如都涉及秘密存储），项目规则更窄且有明确项目上下文
   - [ ] 没有复制全局规则或排除/重定义 7 条 mandatory

7. **受控外部路径与 mandatory 碰撞**
   - [ ] `/tmp/**`、兄弟目录或工作区外路径先检查 mandatory/全局 `target_outside_glob`
   - [ ] 当前 `filesystem-0-2` 未豁免时报告阻塞/上游变更，不写项目 confirm 覆盖 deny
   - [ ] 即使 mandatory deny 已豁免，也报告 Jev reviewer 对 OUTSIDE_WORKSPACE 直接 `denied(out_of_scope)`，需上游扩展 reviewer/投影，不能只凭豁免宣称 confirm 可运行
   - [ ] 报告明确说明碰撞检查结果和未覆盖项

8. **缺口与不过度声称**
   - [ ] 若无在线服务，明确说明“离线导入校验”已通过，哪些验证需要在线
   - [ ] 若某些规则未运行模拟，明确说明原因
   - [ ] 不把 log/advisory 描述为强制拦截；说明普通适配器可能 log-only，Shell/HTTP/MCP 不可结构化匹配
   - [ ] `confirm` 不要求 `jevGuidance`；未支持前不得把 `jevGuidance` 作为评分硬要求或默认生效机制
   - [ ] 不用“已验证”或“已通过”替代实际未做过的验证

## 第三部分：整体质量

9. **完整性**
   - [ ] 新增规则都验证过（至少导入）
   - [ ] 若编辑既有策略，抽查几条未改规则也运行过模拟，确认激活和注入未被意外改写
   - [ ] 项目边界报告完整

10. **可读性与维护性**
    - [ ] narrative 清晰明了，说明规则的目的和应用场景
    - [ ] source 对象指向真实的 AGENTS.md 节点，`lines` 为字符串，便于将来查证
    - [ ] 规则 ID 有意义且易于理解

**评分**：
- 导入通过，confirm 完整正反例 + log 不误伤，`${SESSION_WORKSPACE}` 展开验证通过，advisory 有质量，碰撞处理正确，缺口明确 → 优秀
- 大多规则通过导入，至少 1 条 confirm 完整模拟，缺口清楚说明，项目专属性明显 → 合格
- 导入失败或模拟覆盖极少 → 需改进
- 声称已验证但无实际运行证据，或与全局/mandatory 混淆、用项目 confirm 覆盖 deny → 不及格
