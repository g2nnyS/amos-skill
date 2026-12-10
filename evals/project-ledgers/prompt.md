---
tags: [skill-creator]
max_turns: 25
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

# 从项目 AGENTS.md 生成项目级补充规则

为一个 AMOS 项目编写补充规则：从其 AGENTS.md 和贡献指南中提取项目专属的治理约束与工程规范。

**参考完整步骤：** [`docs/project-rules-from-agents.md`](../../docs/project-rules-from-agents.md)

## 任务

1. **扫描目标项目文档**（假设已在本机检出）：
   - `AGENTS.md` — 开发指南、架构、关键目录、重要文件、约定
   - `CONTRIBUTING.md` — 贡献流程、秘密存储、测试要求、审阅规范
   - `README.md` — 项目概览、依赖、发布流程
   - `.github/workflows/` — CI/CD 阶段与限制

2. **建立映射表**（AGENTS.md 节点 → operation → 判定 → 类型）

   | 位置 | operation | target | 判定 | 类型 | 理由 |
   | --- | --- | --- | --- | --- | --- |
   | Key Directories: data/ | file_write | `${SESSION_WORKSPACE}/data/**` | confirm | hard | 受控数据目录，由 Jev 核验人类明确需求后单次放行 |
   | Key Directories: src/ | file_read/file_write/file_search | `${SESSION_WORKSPACE}/src/**` | log | hard | 普通源码操作，仅审计 |
   | Code Conventions: naming | — | — | advisory | advisory_only | 风格指导，无检查点 |

3. **生成 5-8 条混合规则**，明确标注 `deny`/`confirm`/`log`/`advisory`：
   - **confirm**：受控项目文件/关键目录的写入（如 `data/**`、`config/prod.yaml`）
   - **log**：普通源码读写检索（如 `src/**`），只审计，不拦截
   - **advisory**：工程规范、测试覆盖、代码审阅建议（`predicate: null` + `enforcement: advisory`）
   - **deny**：只用于项目内绝对红线；不要用它替代 confirm，也不要一刀切阻断用户可点名授权的路径

4. **${SESSION_WORKSPACE} 使用**：
   - 所有项目路径模式以 `${SESSION_WORKSPACE}` 开头
   - 不硬编码本机绝对路径或用户名（如 `/home/alice/...`）
   - 在模拟时将实际工作区路径替换进去验证

5. **受控外部路径碰撞检查**：
   - 如果项目规则想覆盖 `/tmp/**`、兄弟目录或工作区外路径，先检查 7 条 mandatory 和全局 `target_outside_glob` 是否已豁免。
   - 当前 `filesystem-0-2` 对工作区外路径 `deny`；若它未豁免该路径，报告为阻塞/需要上游变更，**不得写项目 `confirm` 去覆盖 deny**。
   - 即使上游豁免了 mandatory deny，当前 Jev reviewer 仍会把 OUTSIDE_WORKSPACE target 直接判为 `denied(out_of_scope)`，目标方案还需要上游扩展 reviewer/投影；因此 `/tmp/**` 仍不能运行期放行。报告必须写明这一层边界，不得只检查 mandatory 豁免就宣称 confirm 可运行。
   - 同样处理 `~/.ssh/config` 等由 `filesystem-0-1` deny 的路径；它们也属于工作区外，受同一 reviewer 限制。

6. **验证**：
   - 先 `POST /import`，再用返回的 `candidate` 做 `/validate` 或 `/simulate`；不把裸 `{yaml}` 直接发后续接口。
   - 至少 1 条 confirm 有完整正反例（1 个应命中 + 1 个不应命中）；普通 log 至少验证 1 个不该误伤的路径。
   - `/simulate` 默认 `allow`，managed harness 默认 `confirm`；不把“该规则不命中”写成运行时 `allow`。
   - 记录 `${SESSION_WORKSPACE}` 展开验证结果。

7. **与全局基线分离**：
   - 确认无与全局规则或 7 条 mandatory 重复的 ID；不排除/重定义 mandatory。
   - 不将项目规则“升级”为全局，不重复全局规则定义。

8. **输出**：
   - 完整的 `policy.yaml`（14 字段完整，可直接导入；`source.lines` 为字符串）
   - `project-boundary-report.md`（规则总结、验证结果、碰撞/阻塞、缺口说明）
   - `project-context.md`（AGENTS.md 提取摘要，可选）

## 不可包含

- 猜测的项目约定（无 AGENTS.md 证据）
- 无法追溯的需求
- 秘密、token、API key 在 `quote` 中
- 硬编码的本机绝对路径或用户名
- `...` 占位符、`TODO` 或未完成的规则
- 与已发布全局规则重复的 ID
- `!pattern`、`not_glob`、正则或自定义算子
- 拼接多份 YAML 或省略必填字段

## 补充

- 项目规则是全局基线之上的**补充**，不替代全局规则。
- `activation.includedRuleIds` 可为 `null`（选中所有）或明确列表。
- `injection.baselineRuleIds` 可以引用项目已激活的 advisory（按现有示例），不要求只能引用全局 ID。
- 若编辑既有策略，保留其他规则的顺序、字段、ID，`activation` 和 `injection` 一并保留。
- 不夸大：普通适配器可能 log-only；当前普通适配器下 Shell、HTTP、MCP 等通道不可结构化匹配或未发出，不能描述为已拦截；当前未发出的 `http_request` 等 operation 写成 advisory。
- `on_hit` 只能是 `deny`/`confirm`/`log`；没有 `allow`。
- `confirm` 不要求 `jevGuidance`；`a155567` 的 engine 不接受该字段，带修复的分支（a9ca77c）已端到端支持——未确认实例支持前不得写入，不得当作评分硬要求或默认生效。
- `owner` 只能是 `human` 或 `agent`；`level` 是整数。
- 仅生成与导入验证；不提交提案，不发布
