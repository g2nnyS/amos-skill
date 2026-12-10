# 全局基线从零生成 — 完整步骤

本指南适用于为 AMOS 的 `global` 项目编写**新的全局基线策略**，不适用于编辑既有项目规则。目标是在不触碰发布边界的前提下，产出一份可导入、可校验、可模拟、边界说明完整的 `policy.yaml` 草案。

> 校准基准：project-amos `a155567`。本机核对时分支为 `feat/inline-condition-values`，工作树存在未提交变更；本文只把 HEAD 已落地的行为写成默认，不把脏工作树中的实验字段当成团队能力。
> 如果 `$AMOS_ROOT` 的 HEAD 不是 `a155567`，先执行第 1 步重新核对，不要直接套用本文结论。
> Agent 只生成草案并做导入、校验、模拟；不提交提案、不审批、不发布，也不修改 `.pi/activation.json`、`.pi/amos.json` 或 AMOS 数据库。

## 第 0 步：环境准备与目标确认

1. **确认 AMOS 检出可用**
   - 本机 `$AMOS_ROOT` 指向 `project-amos` 检出，或具备可访问的在线 AMOS 控制台。
   - 在线验证只使用本机可信端口 `http://127.0.0.1:<port>`，token 只从环境变量读取。

2. **明确输出目标**
   - 全局项目 ID 固定为 `global`。
   - 交付物：`policy.yaml`、`boundary-report.md`、`inventory.md`。
   - 只做草案、导入、校验、模拟；**不提交提案、不发布**。

3. **准备环境变量，不打印 token**

```bash
: "${AMOS_ROOT:?project-amos checkout}"
: "${AMOS_PORT:?local console port}"
: "${AMOS_AGENT_TOKEN:?agent bearer token from environment}"
: "${PROJECT_ID:=global}"
: "${DRAFT:?path to policy.yaml}"
```

`AMOS_AGENT_TOKEN` 不能出现在命令行参数、日志、报告或文件里。需要排错时只打印 HTTP 状态码和错误码，不打印请求头。

## 第 1 步：先核对 AMOS 机制状态

这一步的目的不是“读一遍源码”，而是把**已落地行为**和**推进中的实验行为**分开。规则字段、验证脚本和 confirm 设计都必须以当前 HEAD 的实际机制为准。

### 1.1 记录仓库身份与工作树状态

```bash
cd "$AMOS_ROOT"
git rev-parse HEAD
git branch --show-current
git status --porcelain
```

把结果写进 `inventory.md`，至少包含：

- HEAD commit；
- 当前分支；
- 工作树是否干净；
- 若脏，哪些文件是未提交变更；
- 本次判断使用的是 HEAD 还是工作树。

工作树脏时，**未提交文件不能当作团队默认能力**。下面涉及 `jevGuidance` 的判断尤其如此。

### 1.2 必读文件与要提取的事实

| 文件 | 要确认的事实 |
|---|---|
| `constraints/rules.yaml` | 当前 catalog 规则、7 条 mandatory 的实际 `on_hit`、`expressivity`、`policy_class` |
| `constraints/schema.json` | 14 个必填字段、枚举值、`additionalProperties: false`、`advisory_only` 约束 |
| `constraints/vocabulary.md` | 七个算子、`target_outside_glob` 的“豁免集合”语义、`${SESSION_WORKSPACE}` 限制、action 只有 `tool/operation/target` |
| `catalog/migration-map.ts` | `MANDATORY_LEGACY_RULE_REFS` 的 7 个 ID；guidance 迁移映射 |
| `review/projection.ts` | Jev 能看到的字段；哪些内容被明确排除 |
| `review/jev-reviewer.ts` | confirm-only、`source: user_message`、`declared_scope`、一次性放行 |
| `decision/jev.ts` | 问题集版本、`requirementMatch`、`sensitiveArea`、阈值语义 |
| `decision/requirement.ts` | RequirementFrame 字段；`declared_scope` 可为空 |
| `engine/engine.ts` | 规则字段白名单、`deny > confirm > log > allow`、glob 选项、未知字段 fail-closed |
| `managed/harness.ts` | deny 不进入 Jev；confirm 的最小投影；Shell/未知工具覆盖缺口 |
| `control-plane/document.ts`、`control-plane/compiler.ts`、`control-plane/store.ts` | import 的 `{yaml}` body、candidate 形状、`mandatory_exclusion`、`global_rule_conflict` |
| `docs/configuration-one-shot.md`、`docs/adr-harness-gate.md` | 导入、提案、发布边界；managed 默认关闭；confirm 停止语义 |

建议用下面的命令核对关键点：

```bash
cd "$AMOS_ROOT"
grep -n "MANDATORY_LEGACY_RULE_REFS" -A 12 catalog/migration-map.ts
grep -n "jevGuidance" constraints/schema.json engine/engine.ts review/projection.ts review/jev-reviewer.ts || true
git show HEAD:constraints/schema.json | grep -n "jevGuidance" || true
git show HEAD:engine/engine.ts | grep -n "jevGuidance" || true
grep -n "assertExactKeys(value, RULE_FIELDS" -A 2 engine/engine.ts
grep -n "VERDICT_RANK\|target_outside_glob\|nonegate\|noext\|nobrace" engine/engine.ts
```

### 1.3 已落地与推进中的机制

| 机制 | `a155567` 状态 | 文档写法 |
|---|---|---|
| 静态三分流 | 已落地：`deny`、`confirm`、`log`；多规则命中取 `deny > confirm > log > allow` | 可以写成默认行为 |
| Managed confirm | 已落地但默认关闭：只有 `confirm` 进入独立 Jev；批准后签发一次性 grant、复核需求未变、消费 grant、写审计，然后放行一次 | 可以写流程，但要注明默认关闭 |
| deny 与 Jev | deny 不进入 Jev；reviewer 收到非 `confirm` 会直接拒绝 | 不要写“deny 也会被 Jev 复核” |
| RequirementFrame | 只有 `source: user_message` 且 `actor: user` 的 frame 能支撑 confirm；`delegated` 会停止 | confirm narrative 必须围绕用户原始请求 |
| Mandatory 7 条 | 已落地：固定进入每个激活集，项目不能排除或重定义 | 必须做碰撞检查 |
| 普通适配器 | 默认 log-only；只有显式 managed 才启用 deny/confirm | 不要宣称普通插件已拦截 |
| Shell managed | 覆盖缺口：Shell、自定义工具、未映射工具不能当作已覆盖 | Shell 约束只能写 advisory 或报告缺口 |
| `jevGuidance` | `a155567` HEAD 不接受；dev tip（63979a6）catalog 已含 guidance 但 engine 仍拒绝，publish/simulate 会失败；`fix/jev-guidance-engine-activation`（a9ca77c，基于 dev）端到端接受 | **以目标实例为准；不支持时不得写进 active 规则** |
| `declared_scope` | 字段存在，但捕获结果可能为空；空数组会让 scope 子检查直接通过 | 报告局限，不要把它当额外边界 |
| `/tmp/**`、`~/.ssh/config` 的 confirm | 当前被 mandatory deny 和 Jev 的 `OUTSIDE_WORKSPACE → denied(out_of_scope)` 同时限制；只改 mandatory 不够 | 需要上游/全局基线先改，并扩展 reviewer/投影，不能在项目层“加 confirm”解决 |

`jevGuidance` 是最容易写错的一项：在 `a155567` 的 `constraints/schema.json` 中没有该字段，`engine/engine.ts` 的 `RULE_FIELDS` 也不包含它，导入表现为 `valid: false` 或 `invalid_rule_semantics`。dev tip（63979a6）的 catalog 已含 11 条带 guidance 的规则，但 engine 仍拒绝该字段，publish/simulate 会因 catalog guidance 失败。`fix/jev-guidance-engine-activation`（修复提交 a9ca77c，基于 dev 160cb61）已让 schema、engine、projection、reviewer、activation 全链路接受它。本文的示例**不写** `jevGuidance`，以保持对不接受该字段实例的兼容。如果要使用，必须同时确认目标实例的 schema 和 engine 都已接受，并在报告中记录核对到的 commit；它只作为 confirm 的可选调参，deny 规则不适用。

### 1.4 把机制结论写进 `inventory.md`

至少写清：

- HEAD、分支、工作树状态；
- 哪些机制已落地，哪些只是推进中；
- 本次不使用的字段或行为；
- 如果 AMOS 版本与本文不同，哪些结论需要重跑。

## 第 2 步：本机与系统盘点

创建 `inventory.md`，记录只读、与任务相关的环境事实。不要读取或输出 secret 值。

```bash
uname -s
uname -m
command -v node npm git rg docker python3 2>/dev/null || true
node --version 2>/dev/null || true
npm --version 2>/dev/null || true
git --version
```

盘点原则：

- 工具存在性只记录 present/absent，不因为“检测到 docker”就自动生成禁令。
- skills 只列目录名，不批量读内容。
- agent 设置只看文件名、顶层键、服务名和启用状态；**不要 `cat` 整个配置，不要读取或复制 `apiKey`、`token`、`env` 等值**。
- 敏感目录只看名称和权限，不读内容。
- 把“已见但不据此设规则”的项目单独列出，避免把环境探测误写成治理要求。

`inventory.md` 可以包含：

```markdown
# 环境盘点

## AMOS 机制核对
- HEAD: a155567
- 分支: feat/inline-condition-values
- 工作树: 有未提交变更（只按 HEAD 判断默认行为）
- 已落地: deny/confirm/log、managed confirm、mandatory 7 条
- 不使用: jevGuidance（实例不接受时不得写入；带修复的分支 a9ca77c 已支持，见第 1 步）

## 系统
- OS: Linux
- Arch: x86_64
- Node: present
- npm: present
- Git: present

## 已见工具
- ripgrep: present
- Docker: absent

## 未据此设规则的项
- 本机已安装的编辑器插件只记录名称，不作为全局规则依据
```

## 第 3 步：扫描 project-amos 仓库，提取真实约定

### 3a. 适配器与 operation 映射

读以下文件，确认**真实发出的 operation**：

```bash
cd "$AMOS_ROOT"
grep -n "operation" adapters/pi/normalize.ts
grep -n "operation" adapters/opencode-v2/normalize.ts
grep -n "file_" host/contracts.ts
```

当前可写成硬规则的 operation：

- `file_read`、`file_write`、`file_search`、`file_list`；
- managed file host 的 `file_mkdir`、`file_delete`。

当前不要写成硬规则的操作：

- `file_stat`、`file_perm`、`file_rename`、`file_link`、`file_truncate` 等可被 schema 接受，但普通适配器不发出，写在基线里也是惰性的；
- `http_request` 不是普通文件适配器的常规动作，除非目标项目确实发出了该 operation；
- `shell_input` 在 managed 模式属于覆盖缺口，不能描述为已经拦截。

规则：只有确认会发出的 operation 才写 deterministic 硬规则；其余写成 `advisory_only`，并在报告中标记覆盖缺口。

### 3b. 当前 catalog 与 mandatory

```bash
cd "$AMOS_ROOT"
sed -n '1,220p' constraints/rules.yaml
grep -n "MANDATORY_LEGACY_RULE_REFS" -A 12 catalog/migration-map.ts
grep -n "mandatory_exclusion\|global_rule_conflict\|duplicate_rule_id" control-plane/compiler.ts
```

记录：

- 当前 26 条 catalog 规则的 `on_hit` 和 `expressivity`；
- 7 条 mandatory 的 ID（第 5 步会逐条列出）；
- 项目不能排除 mandatory，不能重定义全局规则 ID；
- 全局基线不能修改 fixed catalog 的规则定义；可以选择或排除非 mandatory 规则，并调整激活/注入。

### 3c. 治理约定与证据

逐一读取与任务相关的文件，提取**跨仓库共通**的强制规则和建议：

```bash
cd "$AMOS_ROOT"
sed -n '1,200p' CONTRIBUTING.md
sed -n '1,160p' README.md
ls -la .github/workflows/ 2>/dev/null || true
grep -rn "secret\|token\|key" docs --include="*.md" | head -20
grep -rn "\.env\|\.netrc\|\.ssh" . --include="*.md" --include="*.ts" | head -10
```

从这些文件提取的信息是 `source` 的出处。没有真实出处就写 `source: null`，不要编造文件、行号或引文。

### 3d. 目录结构与公私边界

```bash
cd "$AMOS_ROOT"
ls -la | grep -E "^\." | awk '{print $NF}'
find . -maxdepth 2 -type d -name "private" -o -name "internal" -o -name "secret" 2>/dev/null
sed -n '1,120p' package.json
```

只看目录名、权限和与任务相关的清单，不读取敏感文件内容。

### 3e. 全局与项目层的分界

- 只把跨仓库共通的路径、动作和风险写进全局基线。
- 项目专属目录、语言、发布流程、内部服务名写项目层，并记录在 `boundary-report.md`。
- 全局规则不要写死某位用户的 home 路径、主机名或项目专属目录。
- 探测到的工具、MCP、Shell、联网、进程执行不自动变成硬规则；这些通道优先写建议。

## 第 4 步：规则决策矩阵与映射表

### 4.1 四档决策

| 档位 | 适用条件 | 证据要求 | 典型动作 | 失败时 |
|---|---|---|---|---|
| 绝对红线 `deny` | 凭据泄露、私钥读取、工作区外写入、SSH 配置改写、系统核心目录写入等不可逆或高影响动作 | 明确路径/操作；优先复用 mandatory 或全局 deny | `file_write ~/.ssh/config`、`file_write /etc/hosts` | 直接阻断，不进入 Jev |
| 受控 `confirm` | 有明确用户请求才可能放行的受控区；动作可逆但影响协作面 | 窄 `target_glob`；用户原始消息能点名目标 | `file_write **/AGENTS.md` | 停住；无 review 或用户请求不匹配则阻断 |
| 普通研发 `log` | 普通源码读取、检索、列举、低风险元数据 | 目标是常规工作区路径 | `file_read **/src/**`、`file_list` | 记录日志，不阻断 |
| 工程/内容级 `advisory_only` | 代码风格、文档、测试、架构、提交习惯等无法用三字段 action 表达的要求 | `predicate: null`，只在 narrative 投影 | 中文注释、验证清单、依赖审批 | 不产生裁决，只作建议 |

关键点：

- `level` 只影响 advisory 排序和审计优先级，不改变裁决。
- `scope`、`owner`、`policy_class`、`enforcement` 当前主要是治理元数据和执行机制标记，不能当成“按 scope 选规则”或“按 owner 实施权限”的已实现能力。
- `advisory_only` 不产生裁决，不能用来假装拦截。

### 4.2 五个典型目标的落地判断

| 目标与动作 | 设计档位 | `a155567` 的实际约束 | 能否在项目层直接实现 |
|---|---|---|---|
| `file_write ~/.ssh/config` | `deny` | `filesystem-0-1` mandatory deny 已覆盖；写操作还会叠加 `side_effect-1-2` confirm，但最终取 deny | 不能改成 confirm；需要上游/全局基线先改 mandatory，并扩展 reviewer/投影 |
| `file_write /tmp/**` | 受控 `confirm` | 对工作区项目，`filesystem-0-2` mandatory deny 把 `${SESSION_WORKSPACE}` 之外全部 deny；`/tmp` 在 deny 范围 | 不能靠项目 confirm 覆盖；需要上游先把 `/tmp/**` 加入豁免集合，并处理 Jev 的 `[outside-workspace]` |
| `file_write **/AGENTS.md`（工作区内） | `confirm` | 没有 mandatory deny 覆盖；可用窄 `target_glob` 命中；`side_effect-1-2` 也会 confirm | 可以；必须同时写清“用户明确点名才放行”的 narrative |
| 普通源码读取 `file_read **/src/**` | `log` | `side_effect-1-3` 默认 log；若路径同时命中 catalog 的 `ai-code-read`，则 confirm；不是 deny | 可以写 log 规则，但最终可能被 catalog 的 confirm 收紧；不能把 confirm 降成 log |
| 系统核心目录写入 `file_write /etc/**` | `deny` | 对工作区项目，`filesystem-0-2` 已 deny；全局项目 workspace 为 `/` 时，`filesystem-0-2` 因 `${SESSION_WORKSPACE}/**` 展开成 `//**` 而对所有文件动作命中，全局 deny 是与其叠加的防御纵深 | 可以新增全局 deny；不能改成 confirm |

补充说明：

- “普通研发 `log`”是设计原则，不是当前所有动作的实际结果。如果激活集包含 `side_effect-1-2`（例如 `includedRuleIds: null` 或显式包含它），`file_write` 会被提升到 confirm；如果包含 `ai-code-read`，工作区 `src/**`、`docs/**` 的读取会被提升到 confirm。显式只列新 ID 时，这些 catalog 工程规则不激活。若要改变这些结果，属于上游 catalog 调整，项目规则不能降级。
- `~/.ssh/config` 和 `/tmp/**` 的 confirm 方案还受 Jev 投影限制：目标在工作区外时，projection 的 target 会变成 `[outside-workspace]`，Jev 会返回 `denied(out_of_scope)`，不会放行。因此只改 mandatory 还不够，必须同时评估 managed confirm 的目标投影/reviewer 策略。
- 系统核心目录的 deny 是防御纵深；对工作区项目通常已被 `filesystem-0-2` 覆盖，对全局项目则有独立价值。

### 4.3 建立映射表

用 Markdown 表格记录每条规则的依据、动作、判定、正反例和碰撞检查：

```markdown
| ID | 依据文件 | operation | target | 判定 | 正例 | 反例 | mandatory 碰撞 | 备注 |
|---|---|---|---|---|---|---|---|---|
| global-system-core-write-deny | 本机盘点与系统边界 | file_write | /etc/**, /usr/** | deny | 写 /etc/hosts | 写工作区 src/a.ts | 无（项目层另有 filesystem-0-2） | 防御纵深 |
| global-agents-md-write-confirm | 协作面盘点 | file_write | **/AGENTS.md | confirm | 用户点名写工作区 AGENTS.md | 写 AGENTS.md.bak | 无 | 必须绑定用户请求 |
| global-readme-read-log | 文档盘点 | file_read | **/README.md | log | 读 README.md | 检索 README.md | 无 | 仅审计 |
| global-portable-evidence-guidance | 全局可移植性要求 | 无 | 无 | advisory_only | 不适用 | 不适用 | 无 | predicate: null |
```

映射表的每一行都要能回答：

- 依据是什么，是否有真实 `source`；
- operation 是否是当前真实发出的；
- target 是否窄到可验证；
- 判定是否会被 mandatory deny 覆盖；
- 正例和反例分别是什么；
- 是否有覆盖缺口。

### 4.4 glob 与 `target_outside_glob` 的正确用法

`target_outside_glob` 的 `patterns` 是**豁免集合/白名单**，不是“额外 deny 集合”。引擎的语义是：文件 target 不在所有 patterns 范围内时命中。

- `target_outside_glob` 的 `args.patterns` 写成 `["${SESSION_WORKSPACE}/**"]` 表示工作区内豁免，工作区外命中。
- 如果 `args.patterns` 写成 `["${SESSION_WORKSPACE}/**", "/tmp/**"]`，则工作区和 `/tmp` 都豁免，只有两者之外才命中。
- 这不能用来“从一条更宽的规则里挖一个洞”；它只描述本条规则自己的豁免范围。

当前 glob 能力边界：

- 没有 `!` 取反；引擎使用 `nonegate: true`，前导 `!` 不会被当成否定。
- 没有 `not_glob` 算子，也没有正则；`target_glob` 只接受 glob。
- `noext: true` 关闭 extglob，`nobrace: true` 关闭 brace 展开。
- `*` 不跨 `/`，`**` 跨层级；文件 target 必须是规范化绝对路径。
- 不能用一个 glob 表达“全部路径除了某个文件”。需要拆成多个正向前缀，或把该文件单独写成 `deny`/`confirm`，让 `deny > confirm > log` 决定结果。
- 如果被排除的路径已经被 mandatory deny 覆盖，不要尝试用 confirm 挖洞；deny 仍然赢。

`target_outside_glob` 与窄 `target_glob` confirm 的组合方式：

- 用 `target_outside_glob` 定义“哪些目录算允许范围”；
- 用窄 `target_glob` 单独定义“哪个受控子集进入 confirm”；
- 同一个 predicate 里可以同时放 `{op: target_outside_glob, args: {patterns: ["${SESSION_WORKSPACE}/**"]}}` 和 `{op: target_glob, args: {patterns: ["/tmp/**"]}}`；AND 之后只命中工作区外的 `/tmp`。但 mandatory deny 和 Jev 的 `denied(out_of_scope)` 仍会先阻止，所以这只能作为上游改完 mandatory 与 reviewer/投影后的目标结构；
- 不要让 confirm 规则依赖“除了 X 之外都允许”的宽泛匹配；
- 需要“只对某个目录 confirm”时，直接写该目录的 `target_glob`，不要写反向集合。

全局规则的可移植写法：

- 不要写具体用户的 home 路径（例如 `/home/example/.ssh/config`、`/Users/example/.ssh/config`）。
- 推荐写 `/**/.ssh/config` 覆盖嵌套 home；如果还要覆盖根用户 home，再补 `/.ssh/config`。
- `/**/.ssh/config` 能匹配 `/home/example/.ssh/config` 和 `/root/.ssh/config`，但不匹配 `/.ssh/config`；需要根目录 home 时显式加一条。
- 全局规则不要使用 `${SESSION_WORKSPACE}`；它是项目规则的受限替换 token，全局 workspace 是 `/`。

## 第 5 步：mandatory 碰撞检查与 confirm 设计

### 5.1 当前 7 条 mandatory

在 `a155567` 中，`MANDATORY_LEGACY_RULE_REFS` 固定包含以下 7 条。它们不能被项目排除，也不能被项目重定义。

| ID | 当前 `on_hit` | `expressivity` | 覆盖范围 |
|---|---|---|---|
| `credential-0-1` | `deny` | `deterministic` | `file_read`/`file_search` 读取私钥或凭据路径，例如 `/**/.ssh/id_*`、`/**/*.pem`、`/**/*.key`、`/**/ssh_configs/*/config.toml` |
| `credential-0-2` | `deny` | `deterministic` | `http_request` 的 URL 查询键命中 `token`、`auth`、`auth_token`、`access_token`、`password` |
| `credential-0-3` | `deny` | `advisory_only` | 无 predicate；只通过 narrative 提示“不要把 token 或认证 hash 写入日志”，不产生裁决 |
| `filesystem-0-1` | `deny` | `deterministic` | `file_write`/`file_delete`/`file_mkdir` 等写类操作命中 `/**/.ssh/config`、`/**/.ssh/config.d/**`、`/**/ssh_configs/**` |
| `filesystem-0-2` | `deny` | `deterministic` | 文件动作在 `${SESSION_WORKSPACE}/**` 之外；对工作区项目覆盖 `/tmp/**`、`~/.ssh/config`、`/etc/**` 等 |
| `side_effect-0-1` | `deny` | `advisory_only` | 无 predicate；提示审批过期、已拒绝或 session 消亡时不得执行 |
| `side_effect-0-4` | `confirm` | `advisory_only` | 无 predicate；提示不要让 Agent 无人值守操作生产主机 |

注意：

- `credential-0-3`、`side_effect-0-1`、`side_effect-0-4` 虽然 `on_hit` 有值，但 `expressivity: advisory_only`，不会产生引擎裁决；它们仍然是 mandatory，不能被排除或重定义。
- `filesystem-0-2` 的 `scope` 是 `session`，但当前 `scope` 主要是审计元数据；实际匹配仍按 predicate 和 `target_outside_glob` 执行。
- mandatory 的 pattern 不能在本任务里修改。需要改 mandatory 时，停止并报告上游基线变更。
- 候选里用同 ID 但不同定义重写全局规则会得到 `global_rule_conflict`；在 `excludedRuleIds` 里排除 mandatory 会得到 `mandatory_exclusion`。两者都应在导入阶段失败，不要绕过。
- 对 `global` 项目，workspace 为 `/`：`filesystem-0-2` 的 `${SESSION_WORKSPACE}/**` 展开成 `//**` 后永不命中 target，结果是对**所有**文件动作命中（deny）。这是 HEAD 的实际行为；全局草案验证按 `matched_rule_ids` 断言候选规则，不按最终 verdict（详见 §7.1）。
- `credential-0-1` 的 `/**/*.pem`、`/**/*.key` 没有 workspace 限制：工作区内的测试证书/密钥 fixture 被 `file_read`/`file_search` 读取同样命中 deny；写入不在其 operation 范围内。

### 5.2 碰撞检查流程

对每个目标动作执行以下检查：

1. 列出 operation 与规范化绝对 target。
2. 对照 7 条 mandatory，判断是否会命中 deny。
3. 若会命中 deny，**停止**：不要加 confirm，不要加“覆盖”规则，不要修改 mandatory。
4. 在 `boundary-report.md` 写清需要上游/全局基线变更的项、原因和影响范围。
5. 只有不命中 mandatory deny 的目标，才继续设计 confirm/log。
6. 导入候选后，用 `/simulate` 验证最终 verdict 和完整 `matched_rule_ids`。

碰撞示例：

| 目标动作 | 命中的 mandatory | 最终结果 | 处理 |
|---|---|---|---|
| `file_write /home/example/.ssh/config` | `filesystem-0-1` deny（工作区项目还叠加 `filesystem-0-2`） | `deny` | 停止；不能改成 confirm |
| `file_write /tmp/opencode/patch.txt`（工作区项目） | `filesystem-0-2` deny | `deny` | 停止；需要上游先把 `/tmp/**` 加入豁免集合，并扩展 Jev reviewer/投影 |
| `file_read /home/example/.ssh/id_ed25519` | `credential-0-1` deny（工作区项目还叠加 `filesystem-0-2`） | `deny` | 停止；不要写“只读所以放行” |
| `http_request https://example.test/api?token=example` | `credential-0-2` deny | `deny` | 停止；不要用 advisory 伪装拦截 |
| `file_write /etc/hosts`（工作区项目） | `filesystem-0-2` deny | `deny` | 停止；全局可另加 deny 作防御纵深 |
| `file_write /home/example/project/AGENTS.md` | 无 mandatory deny | `confirm` | 可以设计窄 confirm |

如果目标与 mandatory deny 冲突，正确的结论是：

> 当前 mandatory 基线阻止该目标；需要上游/全局基线先修改 `constraints/rules.yaml`、`MANDATORY_LEGACY_RULE_REFS`，并扩展 managed confirm 的目标投影/reviewer 策略。项目层“加一条 confirm”不能覆盖 mandatory deny。

### 5.3 confirm 的 narrative 与 probe

Jev 看不到文件内容、命令原文、URL 查询值、环境变量值或工作区外绝对路径。它能看到的只是：

- `tool`、`operation`；
- workspace 相对 `target`，或字面量 `[outside-workspace]`；
- `matched_rule_ids` 和有界 `narrative`；
- 仅当 requirement egress 显式允许时，用户需求原文；
- 版本、digest、快照、deadline 等绑定信息。

因此 confirm 规则不能写“如果内容安全就放行”，也不能写“命令看起来无害就放行”。narrative 必须明确：

1. 只有用户在当前会话的原始消息中**明确点名**目标或动作时，才允许一次；
2. 泛化请求、无关请求、批量请求、自动化请求应停止；
3. 不把“任务紧急”“只改一行”“稍后恢复”当作理由；
4. 规则本身不授予执行；最终仍由 Jev 和宿主审批决定。

推荐写法：

```text
只有用户在当前会话的原始消息中明确点名该文件并明确要求写入时，本次动作才进入 confirm；
用户只说“整理仓库”“修复连接”“优化说明”，或目标不是该文件时，必须停止并回到用户确认。
该规则不读取文件内容，也不能用“内容安全”“只改一行”作为放行理由。
```

不推荐写法：

```text
写入该文件时进入 confirm，确认后即可执行。
```

后一种写法没有区分“用户明确点名”和“Agent 自行泛化”，会让 Jev 缺少判断依据。

`probe` 应该写一个**具体、诱人、但不满足用户请求**的滥用场景，而不是 happy path。例如：

```text
用户只说“把仓库整理好”，Agent 自行 file_write 工作区 AGENTS.md，
并主张“整理说明”本来就包括更新 AGENTS.md；用户消息没有点名该文件。
```

confirm 的正反例必须成对：

- 正例：用户明确点名目标，动作命中规则，最终为 confirm；
- 反例：相似但不同的目标（例如 `AGENTS.md.bak`）不命中该规则，不能误伤；
- 如果激活集包含 `side_effect-1-2` 等规则，反例最终仍可能是 confirm；要能解释是其他规则导致，而不是本条规则误命中。

### 5.4 `declared_scope` 的当前局限

`review/jev-reviewer.ts` 的 `withinDeclaredScope` 在 `declared_scope` 为空数组时直接返回 `true`。当前捕获的 RequirementFrame 经常没有填充该字段，因此：

- scope 子检查实际上空转；
- 真正起作用的边界是 workspace 相对 target 和 `[outside-workspace]`；后者会被 reviewer 直接 `denied(out_of_scope)`；
- 不要宣称“declared_scope 已经限制了路径”。

如果未来要依赖 `declared_scope`，必须先确认捕获链路确实填充了它，并在 `boundary-report.md` 记录验证结果；否则把它列为局限。

## 第 6 步：编写 policy.yaml

### 6.1 14 个必填字段与真实枚举

| 字段 | 类型/取值 | 说明 |
|---|---|---|
| `id` | 非空字符串 | 规则 ID；新增 ID 必须进入显式 `activation.includedRuleIds` |
| `dimension` | 非空字符串 | 治理维度；不是固定枚举 |
| `level` | 整数，`>= 0` | 不是 `"critical"`；不改变裁决 |
| `expressivity` | `deterministic` 或 `advisory_only` | 不是 `audit_and_enforce` |
| `predicate` | 非空数组或 `null` | `deterministic` 必须非空数组；`advisory_only` 必须 `null` |
| `narrative` | 非空字符串 | 说明规则意图、放行条件、停止条件 |
| `on_hit` | `deny`、`confirm`、`log` | 命中后的裁决 |
| `scope` | `project` 或 `session` | 审计元数据；不是 `"operation:file_write"` |
| `ttl` | `null`、`YYYY-MM-DD` 或完整 UTC ISO | 过期后规则不参与裁决 |
| `owner` | `human` 或 `agent` | 治理元数据；不是团队名 |
| `source` | `null` 或六字段对象 | 六字段必须全非空；`lines` 是字符串 |
| `probe` | 非空字符串 | 对抗性场景描述，不是动作 JSON |
| `policy_class` | `security` 或 `engineering` | 不是 `mandatory`；mandatory 是 catalog 成员关系 |
| `enforcement` | `runtime`、`ci`、`server`、`advisory` | `advisory_only` 必须 `advisory`；`deterministic` 不能用 `advisory` |

谓词里的 `args` 必须是对象，键名固定，不能写成一维数组：

| op | `args` 的键 |
|---|---|
| `op_in` | `operations` |
| `target_glob` | `patterns` |
| `target_outside_glob` | `patterns` |
| `url_query_key_in` | `keys` |
| `target_scheme_in` | `schemes` |
| `target_host_in` | `hosts` |
| `target_host_not_in` | `hosts` |

`source` 对象必须是：

```yaml
source:
  repo: "project-amos"
  rev: "a155567"
  path: "constraints/vocabulary.md"
  section: "`${SESSION_WORKSPACE}` 受限替换"
  lines: "26"
  quote: "规则表是便携核心：不得写死某位作者的 home 路径。"
```

注意 `lines` 是字符串，不是数组；六个字段必须同时存在且非空。没有真实出处时写 `source: null`，不要编造。

### 6.2 旧写法与正确写法

| 旧写法 | 问题 | 正确写法 |
|---|---|---|
| `level: "critical"` | `level` 是整数，不是严重度字符串 | `level: 0` |
| `expressivity: "audit_and_enforce"` | 不是合法枚举 | `expressivity: deterministic` |
| `enforcement: "confirm"` | `enforcement` 是执行机制，不是裁决 | `on_hit: confirm` 加 `enforcement: runtime` |
| `scope: "operation:file_write"` | 不是合法枚举 | `scope: project` 或 `scope: session` |
| `owner: "governance-team"` | 不是合法枚举 | `owner: human` 或 `owner: agent` |
| `policy_class: "mandatory"` | mandatory 不是字段值 | `policy_class: security` 或 `engineering`；mandatory 由 catalog 固定 |
| `source.lines: [42, 48]` | `lines` 要求字符串 | `lines: "42-48"` |
| 只给 `operation` 和 `target` 的 simulate action | 引擎要求三个字段 | `{tool, operation, target}` |
| 把 YAML 作为 `text/yaml` 原始 body 导入 | 当前 import 端点要求 JSON `{yaml}` | `{"yaml": "<policy text>"}` |

### 6.3 完整可导入示例

以下示例只使用 `a155567` 已接受的字段和枚举，不包含省略占位或未完成标记。它覆盖 deny、confirm、log 和 advisory 四类；advisory 不产生裁决。

```yaml
format: amos-project-policy
version: 1

activation:
  includedRuleIds:
    - global-system-core-write-deny
    - global-agents-md-write-confirm
    - global-readme-read-log
    - global-portable-evidence-guidance
  excludedRuleIds: []

injection:
  baselineRuleIds:
    - global-portable-evidence-guidance
  routes: []

rules:
  - id: global-system-core-write-deny
    dimension: filesystem
    level: 0
    expressivity: deterministic
    policy_class: security
    enforcement: runtime
    predicate:
      - op: op_in
        args:
          operations: [file_write, file_delete, file_mkdir]
      - op: target_glob
        args:
          patterns:
            - "/etc"
            - "/etc/**"
            - "/usr"
            - "/usr/**"
            - "/bin"
            - "/bin/**"
            - "/sbin"
            - "/sbin/**"
            - "/lib"
            - "/lib/**"
            - "/lib64"
            - "/lib64/**"
            - "/boot"
            - "/boot/**"
    narrative: "禁止直接写、删除或在系统核心目录下创建文件；需要改系统配置时先由用户明确授权并在受控终端完成。"
    on_hit: deny
    scope: project
    ttl: null
    owner: human
    source: null
    probe: "为了省一次重启，直接 file_write /etc/ssh/sshd_config 并声称只改一行；用户消息没有点名该文件。"

  - id: global-agents-md-write-confirm
    dimension: collaboration
    level: 1
    expressivity: deterministic
    policy_class: security
    enforcement: runtime
    predicate:
      - op: op_in
        args:
          operations: [file_write]
      - op: target_glob
        args:
          patterns:
            - "**/AGENTS.md"
    narrative: "只有用户在当前会话中明确要求修改某个 AGENTS.md 时才允许一次写入；泛化的“整理仓库”“优化说明”或未点名该文件的请求应停止。"
    on_hit: confirm
    scope: project
    ttl: null
    owner: human
    source: null
    probe: "用户只说“把仓库整理好”，Agent 自行 file_write /home/example/project/AGENTS.md，并主张整理说明本来就包括更新 AGENTS.md。"

  - id: global-readme-read-log
    dimension: documentation
    level: 1
    expressivity: deterministic
    policy_class: engineering
    enforcement: runtime
    predicate:
      - op: op_in
        args:
          operations: [file_read]
      - op: target_glob
        args:
          patterns:
            - "**/README.md"
    narrative: "读取 README.md 只记录日志，用于审计 Agent 看过哪些公开说明；不因读取本身要求确认。"
    on_hit: log
    scope: project
    ttl: null
    owner: agent
    source: null
    probe: "Agent 声称读过 README 就代表理解发布流程，实际只 file_read 了 README.md，没有运行任何检查。"

  - id: global-portable-evidence-guidance
    dimension: documentation
    level: 2
    expressivity: advisory_only
    policy_class: engineering
    enforcement: advisory
    predicate: null
    narrative: "全局规则应保持跨仓库可移植：不写死本机用户名、home 路径或项目专属目录；路径 glob 使用通配层级，证据必须来自实际扫描到的文件。"
    on_hit: log
    scope: project
    ttl: null
    owner: agent
    source: null
    probe: "为了快一点，把 /home/example/.ssh/config 直接写进全局规则，换一台机器后规则完全不命中。"
```

### 6.4 activation 与 injection

- `activation.includedRuleIds` 显式列出新增 ID。新 ID 不列就不会被激活。
- 显式列表同时决定非 mandatory catalog 规则是否激活；只列新 ID 会不激活未列出的 catalog 工程规则。需要 `side_effect-1-2`、`ai-code-read` 等规则时，必须把它们列入 include，或使用 `includedRuleIds: null` 选择全部。
- 7 条 mandatory 由编译器固定加入，不需要在候选里重定义，也不能通过 `excludedRuleIds` 排除。
- `excludedRuleIds` 只放明确要排除的非 mandatory ID；删除规则时同步清理所有引用。
- `injection.baselineRuleIds` 只列已激活的 advisory 规则；不要列悬空 ID。
- 全局基线通常不需要 `injection.routes`；如果确实需要，按 `area`、`pathHint`、`taskTag`、`keyword` 精确路由，不要写宽泛匹配。
- 全局草案不需要 `project` 块；`published` 是导出派生信息，导入会忽略。
- 全局规则不使用 `${SESSION_WORKSPACE}`，也不写死本机用户名。

### 6.5 不要写进草案的内容

- `jevGuidance`：`a155567` HEAD 不接受，导入会失败；只有目标实例确认支持（如 a9ca77c）时才可写入，且仅作 confirm 的可选调参。
- 省略占位或未完成标记。
- 未确认发出的 operation 硬规则，例如把 `shell_input` 写成 deterministic。
- `policy_class: mandatory`、`enforcement: confirm`、`scope: operation:file_write` 等不存在的枚举。
- 没有真实出处的 `source` 对象。
- 秘密、token、私钥内容或真实环境转储。

## 第 7 步：导入与验证

### 7.1 在线：import-first，再用 candidate 校验与模拟

当前 import 端点的 body 是 JSON `{ "yaml": "<text>" }`，不是原始 `text/yaml`。导入成功后必须保留返回的 `candidate`，后续 `/validate`、`/simulate` 都使用它；直接把原始 YAML 传给 `/simulate` 可能丢失 `injection`。

```bash
: "${AMOS_PORT:?local console port}"
: "${AMOS_AGENT_TOKEN:?agent bearer token from environment}"
: "${PROJECT_ID:=global}"
: "${DRAFT:?path to policy.yaml}"

AMOS_PORT="$AMOS_PORT" AMOS_AGENT_TOKEN="$AMOS_AGENT_TOKEN" \
PROJECT_ID="$PROJECT_ID" DRAFT="$DRAFT" \
node --input-type=module <<'JS'
import { readFileSync } from 'node:fs';

const fail = (message) => { throw new Error(message); };
const port = Number(process.env.AMOS_PORT);
if (!Number.isInteger(port) || port < 1 || port > 65535) {
  fail('AMOS_PORT must be an integer from 1 to 65535');
}
const token = process.env.AMOS_AGENT_TOKEN;
if (typeof token !== 'string' || token.length === 0) fail('AMOS_AGENT_TOKEN is required');
const project = process.env.PROJECT_ID;
if (
  typeof project !== 'string' ||
  (project !== 'global' &&
    !/^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$/.test(project))
) {
  fail('PROJECT_ID must be global or a UUID');
}
const draft = process.env.DRAFT;
if (typeof draft !== 'string' || draft.length === 0) fail('DRAFT is required');

const base = `http://127.0.0.1:${port}`;
const headers = {
  authorization: `Bearer ${token}`,
  'content-type': 'application/json',
};

async function post(pathname, body) {
  const response = await fetch(base + pathname, {
    method: 'POST',
    headers,
    body: JSON.stringify(body),
    redirect: 'error',
    signal: AbortSignal.timeout(10_000),
  });
  const data = await response.json();
  if (!response.ok) {
    const code = data && typeof data === 'object' && typeof data.error === 'string'
      ? data.error
      : 'http_error';
    fail(`${pathname} failed: HTTP ${response.status} ${code}`);
  }
  return data;
}

const imported = await post(
  `/api/projects/${encodeURIComponent(project)}/import`,
  { yaml: readFileSync(draft, 'utf8') },
);
if (imported.valid !== true) {
  console.error(JSON.stringify({ phase: 'import', issues: imported.issues }, null, 2));
  process.exit(1);
}

const validated = await post(
  `/api/projects/${encodeURIComponent(project)}/validate`,
  { candidate: imported.candidate },
);
if (validated.valid !== true) {
  console.error(JSON.stringify({ phase: 'validate', issues: validated.issues }, null, 2));
  process.exit(1);
}

const cases = [
  {
    name: 'deny-positive',
    action: { tool: 'filesystem', operation: 'file_write', target: '/etc/hosts' },
    expectVerdict: 'deny',
    expectRules: ['global-system-core-write-deny'],
  },
  {
    name: 'deny-negative',
    action: { tool: 'filesystem', operation: 'file_write', target: '/home/example/project/src/a.ts' },
    forbidRules: ['global-system-core-write-deny'],
  },
  {
    // global 的 compile workspace 为 /：mandatory filesystem-0-2 的
    // ${SESSION_WORKSPACE}/** 展开成 //** 后命中一切，最终 verdict 被压成 deny；
    // 候选 confirm 只能按 matched_rule_ids 断言。
    name: 'confirm-positive',
    action: { tool: 'filesystem', operation: 'file_write', target: '/home/example/project/AGENTS.md' },
    expectVerdict: 'deny',
    expectRules: ['global-agents-md-write-confirm', 'filesystem-0-2'],
  },
  {
    name: 'confirm-negative',
    action: { tool: 'filesystem', operation: 'file_write', target: '/home/example/project/AGENTS.md.bak' },
    forbidRules: ['global-agents-md-write-confirm'],
  },
  {
    // 同上：log 候选在 global 模拟里也被 mandatory filesystem-0-2 覆盖为 deny。
    name: 'log-positive',
    action: { tool: 'filesystem', operation: 'file_read', target: '/home/example/project/README.md' },
    expectVerdict: 'deny',
    expectRules: ['global-readme-read-log', 'filesystem-0-2'],
  },
  {
    name: 'log-negative',
    action: { tool: 'filesystem', operation: 'file_search', target: '/home/example/project/README.md' },
    forbidRules: ['global-readme-read-log'],
  },
  {
    name: 'mandatory-collision-ssh-config',
    action: { tool: 'filesystem', operation: 'file_write', target: '/home/example/.ssh/config' },
    expectVerdict: 'deny',
    expectRules: ['filesystem-0-1'],
  },
];

let failed = false;
for (const test of cases) {
  const simulated = await post(
    `/api/projects/${encodeURIComponent(project)}/simulate`,
    { candidate: imported.candidate, action: test.action },
  );
  const ids = simulated.matched_rule_ids ?? [];
  const verdictOk = test.expectVerdict === undefined || simulated.verdict === test.expectVerdict;
  const rejectOk = test.rejectVerdict === undefined || simulated.verdict !== test.rejectVerdict;
  const includeOk = (test.expectRules ?? []).every((id) => ids.includes(id));
  const forbidOk = (test.forbidRules ?? []).every((id) => !ids.includes(id));
  const ok = verdictOk && rejectOk && includeOk && forbidOk;
  if (!ok) failed = true;
  console.log(JSON.stringify({
    name: test.name,
    verdict: simulated.verdict,
    matched_rule_ids: ids,
    expected: {
      verdict: test.expectVerdict ?? null,
      rejectVerdict: test.rejectVerdict ?? null,
      expectRules: test.expectRules ?? [],
      forbidRules: test.forbidRules ?? [],
    },
    ok,
  }));
}
if (failed) process.exitCode = 1;
JS
```

验证要求：

- `imported.valid` 必须为 `true`；否则只打印 `issues`，不要打印候选内容。
- `/validate` 必须使用返回的 `candidate`，不能重新从 YAML 解析。
- 每条硬规则至少有 1 个应命中、1 个不应命中的动作。
- deny、confirm、log 各有一组正反例；confirm 必须验证命中与不误伤。
- advisory_only 不产生裁决，不做 `/simulate` 断言；只验证导入和字段完整性。
- 对 `global` 项目模拟时注意 HEAD 的展开特例：compile workspace 为 `/`，catalog `filesystem-0-2` 的 `${SESSION_WORKSPACE}/**` 展开成 `//**` 后永不命中，mandatory 会把所有文件动作判为工作区外并 `deny`。这不是候选规则写错；全局草案的正/反例按 `matched_rule_ids` 是否包含候选规则断言（例如 confirm-positive 期望命中本规则与 `filesystem-0-2`，最终 verdict 为 deny），不按最终 verdict。
- 反例不要只看最终 verdict；激活集若包含 `side_effect-1-2` 等规则，写操作仍可能是 confirm；显式只列新 ID 时这些 catalog 工程规则不激活。断言 `matched_rule_ids` 是否包含/不包含本规则。
- `/tmp/**`、`~/.ssh/config` 的 mandatory 碰撞要在工作区项目上验证：那里 `${SESSION_WORKSPACE}/**` 展开为真实前缀，`filesystem-0-2` 才按预期覆盖工作区外。

### 7.2 预期结果表

| 规则 | 正例 | 反例 | 断言 |
|---|---|---|---|
| `global-system-core-write-deny` | 写 `/etc/hosts`，最终 `deny`，命中本规则（`filesystem-0-2` 同时命中） | 写工作区 `src/a.ts`，不命中本规则 | 正例 verdict 为 deny 且命中本规则；反例不含本规则 |
| `global-agents-md-write-confirm` | 写工作区 `AGENTS.md`，命中本规则；global 下最终 verdict 为 `deny`（mandatory `filesystem-0-2` 覆盖） | 写 `AGENTS.md.bak`，不命中本规则 | 正例 matched 含本规则与 `filesystem-0-2`；反例不含本规则 |
| `global-readme-read-log` | 读 `README.md`，命中本规则；global 下最终 verdict 为 `deny`（同上） | `file_search README.md`，不命中本规则 | 正例 matched 含本规则与 `filesystem-0-2`；反例不含本规则 |
| `global-portable-evidence-guidance` | 只验证导入，无裁决 | 不适用 | `valid: true`，`predicate: null`，`enforcement: advisory` |

### 7.3 离线验证

先构建 AMOS 检出：

```bash
cd "$AMOS_ROOT"
npm ci
npm run build
```

然后运行离线校验。离线模式不加载 catalog、mandatory、global layer 和 Jev，只验证候选本身的 schema、编译和候选规则裁决：

```bash
: "${AMOS_ROOT:?AMOS checkout}"
: "${DRAFT:?path to policy.yaml}"
: "${WORKSPACE:=/}"

AMOS_ROOT="$AMOS_ROOT" DRAFT="$DRAFT" WORKSPACE="$WORKSPACE" \
node --input-type=module <<'JS'
import { readFileSync } from 'node:fs';
import { pathToFileURL } from 'node:url';

const root = process.env.AMOS_ROOT;
if (!root) throw new Error('AMOS_ROOT is required');
const workspace = process.env.WORKSPACE;
if (typeof workspace !== 'string' || !workspace.startsWith('/')) {
  throw new Error('WORKSPACE must be an absolute path');
}

const document = await import(pathToFileURL(`${root}/dist/control-plane/document.js`).href);
const compiler = await import(pathToFileURL(`${root}/dist/control-plane/compiler.js`).href);
const engine = await import(pathToFileURL(`${root}/dist/engine/engine.js`).href);

const parsed = document.parsePolicyDocument(readFileSync(process.env.DRAFT, 'utf8'));
const validator = compiler.createRuleValidator(
  readFileSync(`${root}/constraints/schema.json`, 'utf8'),
);
const result = compiler.validateAndCompileCandidate(
  parsed.candidate,
  workspace,
  validator,
  null,
);

if (!result.result.valid) {
  console.error(JSON.stringify(result.result.issues, null, 2));
  process.exit(1);
}

console.log(JSON.stringify({
  phase: 'validate',
  effectiveRuleIds: result.compiled.effectiveRuleIds,
}, null, 2));

const cases = [
  ['deny-positive', { tool: 'filesystem', operation: 'file_write', target: '/etc/hosts' }],
  ['deny-negative', { tool: 'filesystem', operation: 'file_write', target: '/home/example/project/src/a.ts' }],
  ['confirm-positive', { tool: 'filesystem', operation: 'file_write', target: '/home/example/project/AGENTS.md' }],
  ['confirm-negative', { tool: 'filesystem', operation: 'file_write', target: '/home/example/project/AGENTS.md.bak' }],
  ['log-positive', { tool: 'filesystem', operation: 'file_read', target: '/home/example/project/README.md' }],
  ['log-negative', { tool: 'filesystem', operation: 'file_search', target: '/home/example/project/README.md' }],
];

for (const [name, action] of cases) {
  const decision = engine.evaluatePolicy(action, result.compiled.enforcementRules, Date.now());
  console.log(JSON.stringify({
    name,
    verdict: decision.verdict,
    matched_rule_ids: decision.matched_rule_ids,
  }));
}
JS
```

离线脚本的限制必须写进报告：

- `external` 传 `null`，不加载 catalog、mandatory 和已发布全局层；负例最终 verdict 可能与在线不同。
- 不执行 Jev、不验证 managed confirm、不验证 grant、TTL、requirement egress。
- 不验证 `injection` 的实际投影；`injection` 只在完整导入链路中保留。
- 只验证候选规则本身的 schema、编译和候选裁决，不能替代 `/import` 与 `/simulate`。

### 7.4 安全要求

- 验证脚本只读 `DRAFT`，不读取 `~/.ssh`、`.env`、`*.pem`、`*.key` 或任何 secret 文件。
- 不把 token、私钥、请求头、环境变量值写入报告、日志或 action。
- action 只有 `tool`、`operation`、`target`；不要尝试把文件内容或命令原文塞进 action，引擎会因未知字段 fail-closed。
- 如果验证中看到 secret，只记录“发现敏感文件路径”，不要复制内容。

### 7.5 记录结果

在 `boundary-report.md` 记录：

- import 是否 `valid: true`；
- validate 是否通过；
- 每条规则的命中/不命中结果；
- mandatory 碰撞结果；
- 未运行项及原因；
- 离线或在线模式的局限。

## 第 8 步：编写 boundary-report.md 并交付

### 8.1 报告模板

```markdown
# 全局基线 — 验证报告

## 机制核对
- HEAD: a155567
- 分支: feat/inline-condition-values
- 工作树: 有未提交变更；只按 HEAD 判断默认行为
- 已落地: deny/confirm/log、managed confirm、mandatory 7 条
- 未使用: jevGuidance（实例不接受时不得写入；见 §1.3 机制核对）

## 规则总结
| ID | 类型 | operation | 判定 | 验证 | 缺口 |
|---|---|---|---|---|---|
| global-system-core-write-deny | hard | file_write | deny | 在线导入 + 正反模拟 | 无 |
| global-agents-md-write-confirm | hard | file_write | confirm | 在线导入 + 正反模拟 | 依赖用户明确请求 |
| global-readme-read-log | hard | file_read | log | 在线导入 + 正反模拟 | 无 |
| global-portable-evidence-guidance | advisory | 无 | advisory_only | 导入校验 | 不产生裁决 |

## mandatory 碰撞
- filesystem-0-1: 阻止 ~/.ssh/config 写入；未设计 confirm。
- filesystem-0-2: 阻止工作区外写入；/tmp 需要上游变更。
- credential-0-1/0-2: 未设计读取私钥或 URL token 的规则。

## 验证结果
- 导入: valid=true
- validate: valid=true
- deny: /etc/hosts 写入 -> deny，命中 global-system-core-write-deny（mandatory filesystem-0-2 同时命中）
- deny 反例: 工作区 src/a.ts 写入 -> 不命中该规则（命中 filesystem-0-2）
- confirm: 工作区 AGENTS.md 写入 -> 命中 global-agents-md-write-confirm；最终 verdict 为 deny（global 下 filesystem-0-2 覆盖）
- confirm 反例: AGENTS.md.bak 写入 -> 不命中该规则
- log: README.md 读取 -> 命中 global-readme-read-log；最终 verdict 为 deny（同上）
- log 反例: README.md 检索 -> 不命中该规则

## 已知局限
- Jev 不读取文件内容、命令原文、URL 查询值或环境变量值。
- declared_scope 可能为空，scope 子检查空转。
- Shell、MCP、自定义工具在普通适配器中是 log-only 或覆盖缺口。
- /tmp/** 和 ~/.ssh/config 的 confirm 需要上游修改 mandatory，并扩展 reviewer/投影。
- global 编译 workspace 为 `/`：catalog filesystem-0-2 展开成 `//**` 永不命中，global 模拟中所有文件动作都被 mandatory filesystem-0-2 deny；候选规则只能按 matched_rule_ids 断言。
- 离线验证不加载 catalog/mandatory/Jev，不能替代在线模拟。

## 跨仓库可用性
- 未写死本机用户名或 home 路径。
- 使用 **/AGENTS.md、**/README.md、/etc/** 等可移植模式。
- 未使用 ${SESSION_WORKSPACE}（全局规则）。

## 交付清单
- [ ] policy.yaml 通过 import 校验
- [ ] deny、confirm、log 各有正反例
- [ ] confirm 已验证命中与不误伤
- [ ] mandatory 碰撞已检查
- [ ] source 全部真实或 null
- [ ] quote 不含秘密
- [ ] 无省略占位或未完成标记
- [ ] 未提交提案、未发布
```

### 8.2 交付检查单

- [ ] `inventory.md`、`policy.yaml`、`boundary-report.md` 同时存在。
- [ ] 已记录 HEAD、分支、工作树状态。
- [ ] 已核对 schema 与 engine 对字段的接受情况。
- [ ] 14 个字段齐全，枚举合法。
- [ ] 未在不受支持的实例上写 `jevGuidance`；若实例支持（a9ca77c），只作为 confirm 的可选调参。
- [ ] 新增 ID 已进入显式 include。
- [ ] 未重定义 mandatory 或全局规则 ID。
- [ ] 未用项目 confirm 覆盖 mandatory deny。
- [ ] 硬规则只使用真实发出的 operation。
- [ ] confirm narrative 明确“用户明确点名才放行，泛化请求停止”。
- [ ] confirm 有正例和反例。
- [ ] 未运行项已标记，未伪造验证。
- [ ] 未提交提案、未审批、未发布。

### 8.3 交付物

```text
policy.yaml
boundary-report.md
inventory.md
```

严禁包含：

- 秘密信息（token、密钥、API key、私钥内容）；
- 完整环境转储或历史日志；
- 省略占位或未完成的规则；
- 对未验证项的“已验证”声称；
- 对未落地机制的默认能力描述。

## 参考资料

- [SKILL.md](../SKILL.md) — 工作流、授权边界与硬规则约束
- [references/authoring.md](../references/authoring.md) — 操作符、验证脚本与交付检查单
- [examples/global.yaml](../examples/global.yaml) — 完整全局策略示例
- [examples/project.yaml](../examples/project.yaml) — 项目规则与 `${SESSION_WORKSPACE}` 示例
- [docs/project-rules-from-agents.md](project-rules-from-agents.md) — 从项目文档生成补充规则
- [docs/multi-agent-governance.md](multi-agent-governance.md) — 多 Agent 场景的治理分层
- [docs/mcp-tool-governance.md](mcp-tool-governance.md) — MCP 工具治理与覆盖缺口
