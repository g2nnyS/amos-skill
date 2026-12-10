---
name: amos-skill
description: 为 AMOS 治理控制台编写可导入的全局基线或项目规则 YAML 草案，或安全地编辑既有策略。用于生成/修改 AMOS policy.yaml、规则、激活选择与注入配置，并完成导入校验、动作模拟和人工发布交接。
---

# AMOS 规则 YAML 编写

产物是一份**完整、可导入的 `policy.yaml` 草案**。全局基线交给内置 `global` 项目；仓库规则作为工作区项目的补充规则。草案只用于导入、审阅和模拟；运行期权威是人工批准的已发布版本。

从[全局示例](examples/global.yaml)或[项目示例](examples/project.yaml)选一个起点，不要拼接。[编写参考](references/authoring.md)列出算子参数、在线模拟和离线校验命令；服务可用时，以 `GET /api/schema` 返回的规则表契约为准。

**新建全局基线？** 参考[从零生成全局基线的完整步骤](docs/global-baseline-generation.md)，包括环境盘点、仓库扫描、映射表、导入与模拟验证的完整例子。

**生成项目规则？** 参考[从项目 AGENTS.md 生成项目级规则](docs/project-rules-from-agents.md)，包括项目文档扫描、`${SESSION_WORKSPACE}` 使用、与全局基线的分离。

**多智能体系统中的治理？** 参考[多智能体系统治理指南](docs/multi-agent-governance.md)，理解如何在多 Agent 协作中区分善意与恶意行为、分层规则模型、操作序列分析、Agent 身份与信任。

**MCP 工具调用治理？** 参考[MCP 工具调用治理指南](docs/mcp-tool-governance.md)，管理 Agent 通过 MCP 接口调用外部工具时的权限、参数安全、工具链分析和异常检测。

## 开始前确认

1. **目标**：内置 `global`，还是某个工作区项目 ID。
2. **现状**：新建、编辑指定的草稿文件，还是修改已发布策略？第二种以用户指定的文件为原稿；第三种先导出已发布版本。不要用仓库现状或示例重建缺失的原稿。
3. **授权**：默认只产出草案并做导入/模拟。只有用户明确授权时才提交提案；审批、发布永远不由 Agent 做。
4. **产物**：`inventory.md`（非秘密盘点）、`policy.yaml`（完整文档）、`boundary-report.md`（边界与验证报告）。三份同时交付。

## 机制状态与只读核对

现行引擎是**静态三分流**：确定性规则只产出 `deny`/`confirm`/`log`，多条命中取最严序 `deny > confirm > log > allow`；`predicate` 是算子列表的 AND，没有正则、否定算子或运行期上下文。`allow` 只来自调用方的默认裁决，规则本身不产生它。

| 裁决 | managed 网关（显式 opt-in） | 普通适配器（默认） | 进入 Jev |
| --- | --- | --- | --- |
| `deny` / 引擎错误 | 直接阻断，不调用 Jev | 只记录假设裁决，不阻断 | 否 |
| `confirm` | 挂起并交 Jev 单次审阅；批准后消费一次性 grant 再放行 | 只记录，不阻断 | 是 |
| `log` | 直接放行并写 authorization（与 allow 同分支，靠 matchedRuleIds 区分命中来源） | 只记录 | 否 |
| 无命中 | 默认裁决就是 `confirm`，同样进入 Jev | 按 `deny` 记录，但不阻断 | 是（managed） |

`/simulate` 是验证工具，不是运行期：它没有传默认裁决，规则不命中时返回 `allow`。这个 `allow` 只表示“候选规则表里没有规则命中”，**不等于运行期会放行**——managed 网关对同样的动作按 `confirm` 处理并进入 Jev，普通适配器则只写记录、不改变工具执行。文档和报告必须把“规则不命中（simulate=allow）”与“运行时放行”分开表述。

- `log` 没有独立的日志类型：managed 的 authorization 与放行分支不区分 `log` 和 `allow`，只能靠 `matchedRuleIds` 看出命中了哪条规则。
- managed 下只有命中显式 `log` 规则才直接放行；`deny` 与引擎错误在审阅之前就终止。普通适配器永远是 log-only，裁决不改变工具是否执行。

### confirm 的合法请求通道与 Jev 边界

`confirm` 只有在下列条件同时成立时才可能被 Jev 放行：RequirementFrame 的 `source` 是 `user_message` 且 `actor` 是 `user`；frame 的 `egress` 与策略的 `requirementEgress` 都是 `allowed`；target 在 workspace 内；落在 `declared_scope` 内；校准与绑定有效；未超时。批准后签发一次性 grant、复核需求未变、消费 grant、写审计，然后放行一次；审阅通道不可用、拒绝、失败或重放都会阻断。

“target 在 workspace 内”不是建议而是当前硬编码：投影把工作区外路径折叠成 `[outside-workspace]`（或策略置空时为 `null`），reviewer 对 `target === null` 或 `[outside-workspace]` 直接返回 `denied(out_of_scope)`。所以即使上游移除了工作区外的 mandatory `deny`，`/tmp/**` 这类静态 `confirm` 仍不会被 Jev 放行。目标方案必须同时补上“受控外部目标”的投影与 reviewer 表示，该能力当前未落地。

Jev 只收到有界投影：工具名、operation、workspace 相对 target（或 `[outside-workspace]`、被策略置空时的 `null`）、请求摘要、命中规则 ID 与 narrative、需求文本（仅在 frame 与策略 egress 都允许时）以及各类摘要。它**看不到**文件内容、编辑 payload、搜索 query、Shell 命令原文、环境变量值、header/凭据或工具输出。

因此 confirm 的合法通道是“用户在消息里明确提出、且与本次动作对得上的请求”。泛化的“帮我搞定”“你看着办”、与 target 无关的授权、只出现在工具参数里的理由，都不足以放行；需要看内容或命令原文才能判断的请求，也不该设计成 confirm。HEAD 的 projection 只接受规范化绝对 target：含 NUL、反斜杠、Windows 盘符/UNC 或 `~` 开头的相对写法都会被折成 `[outside-workspace]`，随后被判 out_of_scope，不会按相对路径放行。当前 Pi/OpenCode 适配器的 `declaredScope` 恒为 `[]`，`declared_scope` 子检查实际空转，不要把它当成已生效的范围约束。

### 编写前核对契约

1. `GET /api/schema` 取目标实例当前的规则字段与算子枚举，不凭本文或示例假设。
2. 对照 AMOS 检出的 `engine/engine.ts`（`RULE_FIELDS`、`VERDICT_RANK`）与 `constraints/schema.json`。两者可能不同步：规则里出现引擎不认识的字段，导入会按未知字段失败。
3. `jevGuidance`（`riskTolerance`/`minConfidence`/`maxRisk`/`rationale`）是可选审阅调参。它在 `fix/jev-guidance-engine-activation`（基于 dev 160cb61，修复提交 a9ca77c）上被 schema、engine、projection、reviewer、activation 全链路接受；`a155567` 及更早实例的引擎 `RULE_FIELDS` 不接受它，`/import` 按未知字段拒绝。**写草案前用 `GET /api/schema` 与目标实例 `engine/engine.ts` 的 `RULE_FIELDS` 核对；实例不接受时不得写入该字段。** 合并语义只会收紧：多条命中时 `minConfidence` 取最大、`maxRisk` 取最小；`riskTolerance`/`rationale` 不参与阈值计算。`confirm` 不依赖 `jevGuidance`：没有该字段的 confirm 规则照常进入 Jev，不得把它写成必填或已生效。`deny` 不进入 Jev，给 `deny` 加 guidance 没有运行期意义。注意 dev 分支自身（tip 63979a6）的 catalog 已含 11 条带 guidance 的规则，但 engine 仍拒绝该字段——该分支上 publish/simulate 会因 catalog guidance 失败；只有合入修复提交后实例才算支持。
4. 项目不能排除或重定义固定的 7 条 mandatory 规则；写 `confirm` 前先做 mandatory 碰撞检查（见“全局与项目”）。工作区外 target 还受 reviewer 的 `out_of_scope` 限制，不能靠移除 mandatory deny 单独放行。

## 只读调研

### 本机盘点（全局目标）

全局目标先了解运行环境，只读、只采样与任务相关的部分：

- OS/arch、shell，以及相关工具的版本/存在性：`node`、`npm`、`git`、`rg`、容器、语言运行时等；不要导出整个环境变量表。
- 用户 skills：只列客户端 skill 根下的目录名，按需再读具体 skill；不要把 skill 内容当系统事实。
- 已存在的 agent settings：只检查 hook、plugin、MCP 的结构（文件名、顶层键、服务名、启用状态）。**不要读取、打印或复制** `apiKey`、`token`、`env` 等 secret 值；需要时只输出键名和计数。
- 盘点结果写进 `inventory.md`，标记 present/absent 和“已见但不据此设规则”。检测到工具不等于要禁止或确认它。

### 仓库与固定目录

- 读当前仓库的 `AGENTS.md`、`CONTRIBUTING.md`、`README*`、包/构建清单，以及 `.github/`、`docs/`、`scripts/` 等固定目录中与任务相关的文件。
- **全局目标**：这些文件只提供共通约定样本，不等价于项目全部约定。只把跨仓库共通的路径/动作写进全局；项目专属目录、语言、发布流程写项目层，并在 `boundary-report.md` 说明。
- **项目目标**：以当前已发布策略和该项目仓库约定为准，仍不把仓库数据自动当成已批准规则。

### 真实适配器

在 AMOS 检出中确认动作通道：`adapters/pi/normalize.ts`、`adapters/opencode-v2/normalize.ts`、`host/contracts.ts`，以及 `strict/`、`autonomy/`、`managed/` 的实际 operation 映射与接管范围。只有真实发出的 operation 和目标类型才能写成硬规则；运行期差异见下文“真实适配器与运行期效果”。

### 证据、采样与优先级

先做映射，再写 YAML。每条规则至少填清楚：

| 依据 | 动作 / 精确范围 | 判定 / 建议 | 正反例 |
| --- | --- | --- | --- |
| 文件、约定或已确认需求 | operation + target 模式 | `deny`/`confirm`/`log` 或 `advisory_only` | 一个应命中、一个不应命中 |

- 只采样与任务相关的工具/路径/约定；其余记录为“已见，不据此设规则”。
- 优先级：明确用户需求或已采用约定 > 仓库固定文件 > 机器探测。冲突时报告，不静默选择更严规则。
- 已批准需求与仓库数据分开：需求决定要不要规则；代码、配置和文档只提供动作范围与风险证据。没有需求依据的约束写 `advisory_only`；规则没有真实 `source` 出处时写 `source: null`，不要编造。

### 取已有版本

- 当前已发布策略：`GET /api/projects/:id/policy`。
- 精确导出的完整 YAML：`GET /api/projects/:id/versions/:n/export?format=yaml`；`n` 从 `GET /api/projects/:id/versions` 获取。
- `GET /api/seed` 只是仓库 seed candidate，不是全部已发布策略；不要把它当成当前策略或完整基线。
- 导出是编辑基线；保留原规则、顺序、`activation` 与 `injection`。没有导出就把“需要原稿”作为阻塞项返给用户。

## Agent 自我防护规则（硬性）

**背景**：在没有 UID 隔离的环境中，Agent 进程与 AMOS 控制台可能以相同权限运行。若 Agent 能修改治理规则本身，会形成权限提升与规则绕过的风险。这类规则是**系统安全的前置条件**，不能因规则编辑任务而中断。

**强制要求**：每份全局基线与项目规则都必须包含以下三条 `deny` 规则，不可排除、不可修改、不可用项目级 `confirm` 越过。

| ID | 保护对象 | 操作 | 机制 |
| --- | --- | --- | --- |
| `agent-policy-self-modify-deny` | 策略文件（policy.yaml、.pi/*.json、governance/*.yaml） | file_write / file_delete | Agent 不能修改或删除任何治理规则文件 |
| `agent-amos-console-modify-deny` | AMOS 控制台配置（/etc/amos/\*\*、/opt/amos/config/\*\*、~/.config/amos/\*\*） | file_write / file_delete | Agent 不能改变控制台运行环境与权限配置 |
| `agent-amos-install-modify-deny` | AMOS 安装目录（/opt/amos/\*\*、/usr/local/amos/\*\*、/srv/amos/\*\*） | file_write / file_delete | Agent 不能篡改控制台代码、库或核心文件 |

**参考实现**：见 `examples/agent-self-protection.yaml`。在全局基线与每个项目规则中激活这三条规则。

**验证检查单**：
- [ ] 策略中存在上述三条规则且 ID 完全匹配。
- [ ] 三条规则都在 `activation.includedRuleIds` 中。
- [ ] 三条规则的 `predicate` 覆盖了所有系统治理相关的路径（policy.yaml、.pi/、/opt/amos 等）。
- [ ] 若基线已发布且需要升级，同时更新全局与项目两层：先升级全局基线（包含这三条规则），后确保所有活跃项目规则的 `activation.includedRuleIds` 也包含它们。
- [ ] 本地模拟验证：确认 Agent 尝试修改策略文件或控制台配置时返回 `verdict: deny`。

**设计原则**：
- 这三条规则不解决其他安全边界（如 MCP、Shell、HTTP 注入）；它们是**必要但不充分**的。
- 建议另外制定 Agent 间的操作序列限制、MCP 工具链分析（见 `docs/mcp-tool-governance.md`）、以及多 Agent 信任模型（见 `docs/multi-agent-governance.md`）。
- 相对路径、~/ 前缀、符号链接、挂载点等变体由引擎投影处理，这里只用绝对规范路径。

---


硬规则只在动作真实发出时产生效果。当前可可靠匹配：

| operation | 实际来源 |
| --- | --- |
| `file_read` | `read` |
| `file_write` | `write`、`edit`；strict 的 `delete` 与 autonomy 文件创建也走此通道 |
| `file_search` | `grep`、`find`、`glob` |
| `file_list` | `ls`、`list` |
| `file_mkdir` / `file_delete` | managed file host |
| `shell_input` | 仅 coverage，**不会命中规则** |

`file_stat`、`file_rename`、`file_perm`、`file_link`、`file_truncate`、`http_request` 等可被 Schema 接受，但当前普通适配器不发出；可作为未来基线，现状下是惰性的。保护当前行为只使用上表 operation，不宣称已拦截其余动作。

三档裁决的用法：

- `deny`：确定不可协商、且当前通道确实能匹配的边界。命中即阻断，不进入 Jev，也不给用户确认机会。
- `confirm`：允许“用户在消息里明确请求后放行”的动作。narrative 要写清什么请求算明确授权、什么请求应当停下；probe 同时给出一个明确请求的正例和一个看似合理但应被拒绝的泛化请求反例。
- `log`：只想留下命中痕迹、不改变放行结果时使用。managed 下等价于放行，普通适配器下只有记录。

需要“默认禁止、点名放行”的窄口子时优先用 `confirm`，不要指望“项目级 confirm 覆盖全局 deny”：裁决按 `deny > confirm` 合成，mandatory deny 尤其不能被项目规则越过。

以下写成 `advisory_only`：工程规范、设计偏好、Shell/网络/文件内容约束、MCP/进程执行、还没有可执行检查点的约定。建议规则固定 `predicate: null`、`enforcement: advisory`，只进入 narrative 注入。

**硬规则选择流程**（有/无 hard rule 的对照）：

1. 有明确用户需求或已采用的全局约定？没有就只写 `advisory_only`。
2. 是跨仓库共通的路径/动作？不是就写项目层，并在 `boundary-report.md` 说明。
3. 是当前真实发出的 operation？不是就写建议。
4. 能用窄 predicate 表达，并给出一个应命中、一个不应命中的动作？不能就写建议。
5. 全满足才写 `deny`/`confirm`/`log`；只写用户明确列出或仓库共通约定支持的窄规则，不因探测到工具自动新增。

Shell、联网、MCP、进程执行等当前不可结构化匹配的通道一律优先建议；不要用广泛黑名单宣称覆盖完整。

## 文档与字段

完整文档包含 `format: amos-project-policy`、`version: 1`、`activation`、`injection`、`rules`。真实写法直接看 `examples/global.yaml` 与 `examples/project.yaml`，不要在正文复制大段示例。

- 草案省略 `project` 块，保持跨机器可移植；出现时其 `id`/`workspace` 必须与目标一致。
- `activation.includedRuleIds` 为 `null` 时选中全部已知规则；为数组时只选这些 ID。`excludedRuleIds` 与显式 included 不能重叠。
- `injection.baselineRuleIds` 和 `injection.routes` 只影响建议投影的选择与排序，不改变裁决。
- 规则 14 个字段全部必填：`id`、`dimension`、`level`、`expressivity`、`predicate`、`narrative`、`on_hit`、`scope`、`ttl`、`owner`、`source`、`probe`、`policy_class`、`enforcement`。
- 字段白名单以目标实例 `RULE_FIELDS` 为准：`a155567` 只接受这 14 个字段，多写按未知字段拒绝；带 guidance 修复的分支（a9ca77c）额外接受可选 `jevGuidance`。`expressivity` 只接受 `deterministic`/`advisory_only`，`on_hit` 只接受 `deny`/`confirm`/`log`，`scope` 只接受 `project`/`session`。
- `source` 可为 `null`；填对象时 `repo`、`rev`、`path`、`section`、`lines`、`quote` 都需非空，`lines` 是字符串（如 `"42-48"`），不是数组。没有可靠出处用 `null`，不编造，不把秘密或长命令放进 `quote`。
- `deterministic`：`predicate` 非空，`enforcement` 为 `runtime`/`ci`/`server`。`advisory_only`：`predicate: null`，`enforcement: advisory`。
- `level` 只影响建议排序/审计优先级；`scope` 只是审计元数据，不筛选规则，也不决定继承。继承由项目绑定与激活集合决定。

## 匹配与判定

七个算子：`op_in`、`target_glob`、`target_outside_glob`、`url_query_key_in`、`target_scheme_in`、`target_host_in`、`target_host_not_in`。`predicate` 数组内逐项 AND；**没有** OR、正则、`!pattern`、`not_glob`、extglob 或 brace 展开，也不能在一条规则里表达“命中 A 但排除 B”。

- `target_glob.patterns` 与 `target_outside_glob.patterns` 都是**数组**：前者命中任一 pattern，后者表示 target 不在任何 pattern 内（数组内部是 OR，整体再取反）。写成单个字符串或塞入 `!`/正则都不会按预期工作。
- 无法用单个 glob 表达排除时，把范围拆成更窄的目录前缀分别写规则，或对例外路径写窄 `confirm`；不要发明不存在的否定算子。
- 文件 target 必须是规范化绝对路径；引擎不做 realpath、不展开 `~`。managed 网关的 target 投影只是词法归一化，不是符号链接、挂载点或 TOCTOU 安全边界。
- `file_search`/`file_list` 的 target 是检索/列举的根路径，不是每个结果文件。
- `*` 不跨 `/`，`**` 跨层级；`**/.netrc` 命中任意层级的 `.netrc`，不命中 `.netrc.bak`。
- allow 列表（如 `target_outside_glob`）只列探测并模拟验证过的路径；不要用宽泛黑名单假装覆盖完整。
- `${SESSION_WORKSPACE}` 只用于 `target_glob`/`target_outside_glob` 的项目规则。全局项目自身 workspace 为 `/`，全局规则推荐不用该 token；实际组合/模拟按目标项目 workspace 展开。
- URL 算子要求绝对 URL；把 `op_in` 放第一条，否则 URL 规则遇到文件 action 会让整次评估 fail-closed。
- `ttl` 为 `null`、`YYYY-MM-DD` 或精确 UTC ISO 时间；到期不参与评估，发布不会清理或续期。
- 命中多条按 `deny > confirm > log > allow`；`deny` 优先于任何项目级 `confirm`，mandatory 规则尤其如此。重复 ID、空表、未知字段、非法参数或非规范化路径都会 fail-closed，引擎错误按 `deny` 处理。

## 真实适配器与运行期效果

两种运行形态不能混为一谈：

- **普通适配器（默认）**：Pi/OpenCode 归一化后写 log-only 记录，裁决只是“假设裁决”，不阻止工具执行，审计里标记 `mode: log-only`。规则写得再严也不构成运行期强制。
- **managed 网关（显式 opt-in）**：`preCall` 在真实 hook 中执行，`deny`/引擎错误阻断，`confirm` 交 Jev，`log` 放行；批准后消费一次性 grant。它仍不是 OS 沙箱：不做 realpath/符号链接中介，覆盖不完整，journal 与 Agent 的可写域相同。

| 通道 | 普通适配器 | managed 网关 |
| --- | --- | --- |
| 被接管的文件动作（`read`/`write`/`edit`/`ls`/`find`/`grep`） | log-only 记录 | 进入引擎，可 `deny`/`confirm`/`log` |
| Shell（`bash`/`powershell`/`custom`） | 归一为 `coverage`，不评估，命令原文不落审计 | 列为 unsupported tool 直接阻断 |
| 未映射或解析失败的动作 | 记录为 error | 固定码阻断（如 `invalid_call`） |

因此：`shell_input` 规则不会命中任何真实命令，不要在报告里宣称“已覆盖 Shell 命令”；文件硬规则只在 managed 且该工具确实被接管时才可能阻断。其余通道一律按建议规则处理。

## 全局与项目

- 全局项目固定 ID `global`，规则继承到所有工作区项目；只写跨仓库共通的路径/动作，不写某个仓库的目录或绝对路径。项目专属目录、语言、发布流程等写项目层，并在 `boundary-report.md` 说明。
- 项目候选只保存补充规则。不要复制全局规则；同 ID 不同定义会被拒绝。
- 生效集合 = 固定基线 ∪ 选中项（全局 + 项目）− 合法排除。项目不能排除固定基线或已激活的全局规则。
- 全局发布影响所有已发布项目；只提醒人类影响面，不代替发布。

### 固定 mandatory 规则与碰撞

以下 7 条由固定基线提供，项目既不能排除也不能重定义：`credential-0-1`、`credential-0-2`、`credential-0-3`、`filesystem-0-1`、`filesystem-0-2`、`side_effect-0-1`、`side_effect-0-4`。其中 `filesystem-0-1` 对 SSH 配置（如 `/home/*/.ssh/config`、`**/ssh_configs/**`）的写入是 `deny`，`filesystem-0-2` 对工作区外文件动作是 `deny`。

推论：项目层给 `/tmp/**` 或常见 SSH 配置路径（通常也在 workspace 外）写 `confirm` 不会生效。这里往往有**两道独立的闸**：mandatory `deny` 先赢；即便上游移除该 deny，工作区外 target 仍会被投影成 `[outside-workspace]`，reviewer 直接 `denied(out_of_scope)`。因此对工作区外目标，目标方案必须同时完成两件事：① 全局/上游基线把 mandatory 对应范围改成豁免 + 窄 `confirm`；② 扩展 reviewer/投影，加入“受控外部目标”的表示与放行规则。当前两者都未落地，不得承诺项目 `confirm` 能放行工作区外动作。

另外，HEAD 的 catalog（`constraints/rules.yaml`）还有未列入 mandatory 的 deterministic 规则：`side_effect-1-2`（终端输入与文件写类动作 confirm）、`side_effect-1-3`（普通读取/检索/元数据 log）、`ai-code-read`（工作区 `src/**`、`docs/**` 读取 confirm）等。若目标项目激活了它们（例如 `includedRuleIds: null` 或显式包含），候选 `log` 的最终 verdict 可能被收紧为 `confirm`；反例“本规则不命中”也可能是 catalog 的 `confirm` 而非 `allow`。碰撞检查除 7 条 mandatory 外，还要核对目标项目实际激活的全局/catalog 层；要改变这些结果属于上游调整，项目规则不能降级 catalog。

对 `global` 项目本身做 `/simulate` 时还有一个 HEAD 的展开特例：compile workspace 为 `/`，catalog `filesystem-0-2` 的 `${SESSION_WORKSPACE}/**` 展开成 `//**` 后永不命中，mandatory `filesystem-0-2` 会把所有文件动作判为工作区外并叠加 `deny`。这不是候选规则写错：全局草案的正反例按 `matched_rule_ids` 是否包含候选规则断言，不按最终 verdict；mandatory 碰撞（`/tmp/**`、`~/.ssh/config`）改在工作区项目上验证。

另外 `credential-0-1` 的 `/**/*.pem`、`/**/*.key` 没有 workspace 限制：工作区内的测试证书/密钥 fixture 被 `file_read`/`file_search` 读取同样命中 mandatory deny，候选规则不能放行；写入不在其 operation 范围内（只覆盖 read/search）。

写草案前做碰撞检查：列出计划覆盖的 target 与 operation，对照 7 条 mandatory 的 operation 和 glob，确认没有落在其 `deny` 范围内；有重叠就写进 `boundary-report.md` 并停下等人类决定，不要靠改项目规则绕开。

## 编辑既有策略

1. 读取用户指定的草稿，或用 `/policy` 和 `/versions/:n/export?format=yaml` 取已发布原稿；没有原稿就停。
2. 只改用户指定的规则。其余规则保持原顺序和原字段，`activation` 与 `injection` 一并保留；直接文本编辑时连注释和排版也保留。
3. 新增规则：显式 `includedRuleIds` 数组要加入新 ID；`null` 会自动选中。新 ID 不得与 `excludedRuleIds` 重叠。
4. 删除规则：从 `includedRuleIds`、`excludedRuleIds`、`injection.baselineRuleIds`、每条 route 的 `add` 和 `suppress` 清理该 ID，并确保有效集合不为空。
5. 不改历史版本、不改 ID 既有含义、不把项目规则“升级”成全局规则；改全局规则回 `global` 做。
6. 只有用户明确授权时才提交提案，body 明确包含 `{ title, rationale, baseVersion, candidate }`；`baseVersion` 取当前版本，首次发布为 `0`，`candidate` 用 `/import` 返回值。

## 验证

完整文档只有一条入口：**先 `/import`，再用返回的 `candidate`**。

1. `POST /api/projects/:id/import`，body `{"yaml":"<完整文档>"}`；它保留 `injection`，返回 `{valid, issues, candidate}`。`valid` 不为 `true` 就停止。
2. 后续接口都传 `candidate`：
   - `POST /api/projects/:id/validate`：`{"candidate": <candidate>}`
   - `POST /api/projects/:id/simulate`：`{"candidate": <candidate>, "action": {...}}`
3. 至少一个应命中、一个不应命中；核对 `matched_rule_ids` 与 `verdict`。`/simulate` 的 `allow` 只表示“规则未命中”，不等于运行期放行：managed 下无命中按 `confirm` 进入 Jev，普通适配器只记录。修改既有策略时抽查未改规则，确认激活和注入未被整体改写。
4. `confirm` 规则要单独模拟，确认没有同时命中更严的 `deny`（尤其 mandatory 7 条）：同时命中时 `verdict` 是 `deny`，该 confirm 形同虚设。不支持 guidance 的实例上，候选不得含 `jevGuidance`；支持实例（a9ca77c 及之后）上它可以作为 confirm 的可选调参。同时核对激活的全局/catalog 层（如 `side_effect-1-2` 的 confirm）有没有把候选 log 收紧；反例要断言 `matched_rule_ids` 的来源，而不只看最终 verdict。
5. 无服务时可离线调用原生 `parsePolicyDocument` 与 `createRuleValidator` / `validateAndCompileCandidate`，检查完整文档和工作区展开；没有在线固定 catalog / 已发布全局层时，引用其规则 ID 的草案无法完整校验。必须说明未在线导入/模拟。

**不要**把完整文档的裸 `{yaml}` 直接发给 `/validate` 或 `/proposals`：该简写只读 `rules` 和 `activation`，会静默丢掉 `injection`。

## 人工发布界线

- 草案、导入结果、模拟结果都只是验证材料；生效策略来自人工批准的发布版本。
- Agent 可以读取、校验、模拟；只有明确授权才提交提案。**不得审批、发布、回滚或改数据库/激活产物**。
- `POST /api/proposals/:id/decision` 是人工操作；`owner: agent` 只表示来源，权限由人工审批决定。
- 不手改 `.pi/activation.json`、`.pi/amos.json` 或运行回执。发布与重新加载由控制台和宿主完成。
- 即使已发布，普通适配器仍是 log-only，managed 也只覆盖被接管的工具；只陈述规则和验证结果，不宣称已形成运行期强制或安全边界。

## 输出

同时交付：

- `inventory.md`：非秘密盘点，含 OS/arch、相关工具与版本、skills 目录名、agent settings 的 hook/plugin/MCP 结构、读过的仓库固定文件；不含 secret 值。
- `policy.yaml`：一份完整 YAML，不拼接多份文档，不留占位符。
- `boundary-report.md`：需求到规则的映射、全局/项目边界、hard/advisory 选择理由、mandatory 碰撞结论、confirm 的合法请求与 Jev 可见性说明、正反例结果、未运行/未验证项、未落地字段（如 `jevGuidance`）状态，以及未读取 secret 的说明。

缺少目标、原稿或服务连接时写明缺什么；不用“已生效”“已发布”替代未完成的验证。
