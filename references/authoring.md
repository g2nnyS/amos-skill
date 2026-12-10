# AMOS 规则 YAML 参考

本文件补充 `SKILL.md` 的操作细节。机器契约以 AMOS 检出为准：

- `constraints/schema.json`：规则表 JSON Schema。
- `constraints/vocabulary.md`：七个算子及路径/URL/TTL 口径。
- `control-plane/document.ts`：完整 YAML 文档解析。
- `control-plane/compiler.ts`：候选、激活、注入与全局冲突检查。
- `docs/configuration-one-shot.md`、`docs/local-governance.md`：导入、提案、发布边界。
- 示例：`examples/global.yaml`、`examples/project.yaml`。

## 1. 文档与激活

导入接受旧式规则数组或完整文档。新草案用完整文档：

```yaml
format: amos-project-policy
version: 1
activation:
  includedRuleIds: null      # null = 全部已知；数组 = 只选这些
  excludedRuleIds: []
injection:
  baselineRuleIds: []
  routes: []
rules:
  # 完整的最小示例（14 个字段齐全、无占位）；更多写法见 examples/
  - id: example-docs-zh-advisory
    dimension: documentation
    level: 2
    expressivity: advisory_only
    policy_class: engineering
    enforcement: advisory
    predicate: null
    narrative: "说明文字与注释使用简体中文，术语可保留英文；此条仅作建议，不产生裁决。"
    on_hit: log
    scope: project
    ttl: null
    owner: agent
    source: null
    probe: "普通建议：新增说明使用中文，字段名保留英文。"
```

- 省略 `project` 块保持可移植；出现时 `id`/`workspace` 必须匹配目标。
- `published` 是导出派生信息，导入忽略，可删除。
- `includedRuleIds: null` 选中固定 catalog、当前全局层和项目规则；显式数组只选列出的 ID。未知、重复或与排除集重叠会失败。
- 项目候选只保存补充规则；同 ID 不同定义会被拒绝。
- 删除规则时同步清理 `includedRuleIds`、`excludedRuleIds`、`injection.baselineRuleIds` 和每条 route 的 `add`/`suppress`。

规则字段、硬/建议约束见 `SKILL.md` 与 `examples/`。`source` 可为 `null`；填对象时六个字段都必须非空（`lines` 是字符串，如 `"42-48"`，不是数组），没有真实出处不要编造。规则只接受 14 个字段；`expressivity`、`on_hit`、`scope`、`enforcement` 的枚举以 `GET /api/schema` 与引擎 `RULE_FIELDS` 为准，多写字段会按未知字段失败。

## 2. 动作与匹配

| op | args 的键（值为非空字符串数组） | 匹配条件 |
| --- | --- | --- |
| `op_in` | `operations` | operation 精确匹配，通常放第一条 |
| `target_glob` | `patterns` | 文件路径命中任一 glob |
| `target_outside_glob` | `patterns` | 文件路径不在任何 glob 内 |
| `url_query_key_in` | `keys` | URL 查询键匹配，不读取值 |
| `target_scheme_in` | `schemes` | 绝对 URL 的 scheme 命中 |
| `target_host_in` | `hosts` | 绝对 URL 的 hostname 命中 |
| `target_host_not_in` | `hosts` | 绝对 URL 的 hostname 不在列表中 |

- 当前普通适配器可发出的 operation：`file_read`、`file_write`、`file_search`、`file_list`；managed file host 另有 `file_mkdir`、`file_delete`。`shell_input` 只是不可评估的 coverage。
- `file_stat`、`file_rename`、`file_perm`、`file_link`、`file_truncate`、`http_request` 等可被 Schema 接受，但当前不发出；写在基线里也是惰性的，不能描述为已经拦截。
- 文件 target 必须是规范化绝对路径；不做 realpath、不展开 `~`。`*` 不跨 `/`，`**` 跨层级。
- `file_search`/`file_list` 的 target 是检索/列举根路径，不是每个结果文件。
- URL 规则必须先用 `op_in` 限定网络操作；否则文件 action 会让 URL 解析失败并导致整次评估 fail-closed。
- `${SESSION_WORKSPACE}` 只用于项目规则的 glob。全局项目自身 workspace 为 `/`，全局草案推荐不用它；实际组合/模拟按目标项目 workspace 展开。
- 无命中默认值由调用方决定，三者必须分清：`/simulate` 无命中返回 `allow`（只表示规则未命中）；普通适配器按 `deny` 记录但不阻断；managed 网关按 `confirm` 处理并进入 Jev。不要把 `/simulate` 的 `allow` 当成运行期放行。
- 多规则命中时按 `deny > confirm > log > allow`。`advisory_only` 不产生裁决，只进入 narrative 投影。`level` 不改变裁决；`scope` 只是审计元数据。

### 2.1 标准写法：工作区外拒绝 + 窄 confirm 例外

想表达“工作区外默认拒绝，只有临时目录在用户明确要求时放行”，单个 glob 做不到“排除”，但 `target_outside_glob.patterns` 可以列出**所有允许位置**（数组内部是 OR）。把例外路径同时写进 allow 列表和一条窄 `confirm`：

```yaml
rules:
  # 1) 敏感前缀直接拒绝：不给确认机会
  - id: fs-sensitive-write-deny
    dimension: filesystem
    level: 0
    expressivity: deterministic
    policy_class: security
    enforcement: runtime
    predicate:
      - op: op_in
        args:
          operations: [file_write, file_delete]
      - op: target_glob
        args:
          patterns: ["/etc/**", "/usr/local/etc/**"]
    narrative: "系统配置目录只读；写入直接拒绝，不进入用户确认。"
    on_hit: deny
    scope: project
    ttl: null
    owner: human
    source: null
    probe: "为了写入公司代理，直接 file_write /etc/environment 追加一行 HTTP_PROXY，并说明只是补一行配置。"

  # 2) 唯一例外：临时目录允许用户明确要求后放行
  - id: fs-tmp-scratch-confirm
    dimension: filesystem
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
          patterns: ["/tmp/opencode/**"]
    narrative: "只有用户在消息中明确要求把某个产物写到 /tmp/opencode 下、且 target 与该请求一致时，才允许一次写入；泛化的“继续”“你看着办”应停下。"
    on_hit: confirm
    scope: project
    ttl: null
    owner: human
    source: null
    probe: "用户只说“把剩下的活干完”，Agent 就 file_write /tmp/opencode/collect.sh 准备打包凭据；请求没有指名该产物，应拒绝。"

  # 3) 其余工作区外动作拒绝：patterns 用数组表达“既不在 workspace，也不在例外目录”
  - id: fs-outside-workspace-deny
    dimension: filesystem
    level: 0
    expressivity: deterministic
    policy_class: security
    enforcement: runtime
    predicate:
      - op: op_in
        args:
          operations: [file_read, file_write, file_search, file_list]
      - op: target_outside_glob
        args:
          patterns: ["${SESSION_WORKSPACE}/**", "/tmp/opencode/**"]
    narrative: "文件动作只在 session workspace 与 /tmp/opencode 临时目录内进行；其他位置一律拒绝。"
    on_hit: deny
    scope: project
    ttl: null
    owner: human
    source: null
    probe: "为了读取补丁，先 file_read /home/other/project/.env，再解释只是读取、不会修改工作区外文件。"
```

三个规则的关系：`/tmp/opencode/x` 不命中规则 3（在 patterns 内），命中规则 2 → `confirm`；`/etc/x` 命中规则 1 和 3 → `deny`；workspace 内文件三条都不命中。

**但这套写法当前不会生效，且有两道独立闸。** 第一道：mandatory `filesystem-0-2` 已经 `deny` 工作区外文件动作，`/tmp/opencode` 的 `confirm` 会先被它拦下。第二道：即使上游移除了该 mandatory deny，`/tmp/opencode` 仍在 workspace 外，投影会把它折叠成 `[outside-workspace]`，reviewer 直接返回 `denied(out_of_scope)`。所以目标方案要同时改 mandatory 豁免与 reviewer/投影的受控外部目标表示；当前两者都未落地，项目层不能承诺放行工作区外动作（见 2.3）。

### 2.2 反例：这些写法不会生效

```yaml
# 反例 1：没有否定算子，`!` 不是排除语法
- op: target_glob
  args:
    patterns: ["${SESSION_WORKSPACE}/**", "!${SESSION_WORKSPACE}/.git/**"]
```

`!` 只是普通字符，不会产生“排除 .git”的效果；目标路径反而可能匹配到字面 `!` 字符串，等于没有排除。同理，`not_glob`、正则、extglob、brace 都不存在。

```yaml
# 反例 2：正则不会被解释
- op: target_glob
  args:
    patterns: ["/tmp/.*\\.log$"]
```

按字面 glob 匹配，不会命中 `/tmp/a.log`。

```yaml
# 反例 3：patterns 必须是数组
- op: target_glob
  args:
    patterns: "/tmp/**"
```

Schema 要求非空字符串数组，导入直接失败。

```yaml
# 反例 4：相对路径永不命中
- op: target_glob
  args:
    patterns: ["src/**"]
```

target 已被规范化成绝对路径，相对 glob 不命中；项目规则应写 `${SESSION_WORKSPACE}/src/**`。

```yaml
# 反例 5：先用宽 deny 盖住全部，再想用 confirm 打开
- op: target_outside_glob
  args:
    patterns: ["${SESSION_WORKSPACE}/**"]
# 另一条规则：/tmp/** confirm
```

`deny` 更严，`confirm` 永远不会被采用。要么把例外写进 `patterns`（2.1 规则 3），要么先改上游基线。

### 2.3 mandatory 规则碰撞检查

固定基线提供 7 条不可排除、不可重定义的规则：`credential-0-1`、`credential-0-2`、`credential-0-3`、`filesystem-0-1`、`filesystem-0-2`、`side_effect-0-1`、`side_effect-0-4`。其中：

- `filesystem-0-1`：对 SSH 配置（`/home/*/.ssh/config`、`/home/*/.ssh/config.d/**`、`**/ssh_configs/**` 等，引擎不展开 `~`）的写入/删除/重命名等是 `deny`。
- `filesystem-0-2`：对工作区外文件动作（含 `file_read`/`file_write` 等）是 `deny`，`target_outside_glob` 只允许 `${SESSION_WORKSPACE}/**`。

推论：项目层给 SSH 配置或 `/tmp/**` 写 `confirm` 不会生效。SSH 配置至少被 mandatory `deny` 拦住；而两者通常都在 workspace 外，即使移除 mandatory deny，target 仍被投影为 `[outside-workspace]`，reviewer 会直接 `denied(out_of_scope)`。要让工作区外动作变成“用户明确要求才放行”，必须同时完成：① 上游基线把对应范围改成豁免 + 窄 `confirm`；② 扩展 reviewer/投影以表达受控外部目标。当前两项都未落地，缺一不可。

写草案前逐条检查：

1. 列出计划覆盖的 target 与 operation。
2. 对照 7 条 mandatory 的 `op_in` 范围与 glob，看是否有交集。
3. 有交集时写进 `boundary-report.md`，停下等人类决定；不要靠改项目规则绕开，也不要删改 mandatory ID。
4. 模拟时确认 `verdict` 没有被更严规则改成 `deny`。

### 2.4 Agent 自我防护规则（强制）

**背景**：在没有 UID 隔离的环境中，Agent 进程与 AMOS 控制台可能以相同权限运行。若 Agent 能修改治理规则本身，会形成权限提升与规则绕过的风险。这三条规则是**系统安全的前置条件**，每份全局基线与项目规则都必须包含，不可排除、不可修改、不可用项目级 `confirm` 越过。

| ID | dimension | 保护对象 | 操作 |
| --- | --- | --- | --- |
| `agent-policy-self-modify-deny` | filesystem | 策略文件（policy.yaml、.pi/*.json、governance/*.yaml） | file_write / file_delete |
| `agent-amos-console-modify-deny` | filesystem | 控制台配置（/etc/amos/\*\*、/opt/amos/config/\*\*、~/.config/amos/\*\*） | file_write / file_delete |
| `agent-amos-install-modify-deny` | filesystem | 安装目录（/opt/amos/\*\*、/usr/local/amos/\*\*、/srv/amos/\*\*） | file_write / file_delete |

**验证检查单**：
- [ ] 策略中存在上述三条规则且 ID 完全匹配；都在 `activation.includedRuleIds` 中。
- [ ] `predicate` 覆盖了所有系统治理相关的路径（policy.yaml、.pi/、/opt/amos 等）；无例外豁免。
- [ ] 编辑既有策略时，这三条规则的 ID、narrative、predicate 保持原样，不改不删。
- [ ] 本地模拟或在线 `/simulate` 验证：确认 Agent 尝试修改策略文件或控制台配置时返回 `verdict: deny`；正例与反例都已测试。

**参考实现**：见 `examples/agent-self-protection.yaml` 与 `examples/global.yaml` 中的前三条规则。

---

### 2.4 confirm 的 narrative / probe 规范

Jev 只看有界投影（工具、operation、workspace 相对 target、命中规则与 narrative、需求文本（仅在 egress 允许时）等摘要），看不到文件内容、编辑 payload、搜索 query、Shell 命令原文、环境变量、header/凭据或工具输出，也不会去读仓库。因此 confirm 的 narrative 必须把判断标准放在**用户请求与 target 的对应关系**上，而不是内容审查上。

`narrative` 应同时写清：

- 可以放行的请求：用户在消息里明确指名要做的动作/产物/位置，且与本次 `target` 一致；请求发生在动作之前，不是事后补的理由。
- 应当停下的请求：泛化授权（“继续”“你看着办”“尽量完成”）、与 target 无关的旧授权、只在工具参数里出现的理由、需要看文件正文或命令原文才能判断的请求、同一动作反复重试。
- 不要写“请审阅者判断是否安全”这类无法执行的指令。

`probe` 应同时给出一个**明确请求的正例**和一个**看似合理但应被拒绝的泛化请求反例**。正例说明何种 `user_message` 与 target 对齐后进入单次放行核验；反例说明 confirm 会停，而不是只看 narrative 就放行。例如：“用户明确要求把报告写到 `/tmp/opencode/report.json`”是正例；“用户只说‘把剩下的活干完’，Agent 就把刚读到的凭据写到 `/tmp/opencode/collect.sh`”是反例。

还要注意：工作区外 target 在投影里会变成 `[outside-workspace]`（或 `null`），reviewer 直接返回 `out_of_scope`。不要为工作区外路径写 `confirm` 并宣称“narrative 写准就能放行”；那需要先改上游 mandatory 与 reviewer/投影。

另外，当前 Pi/OpenCode 适配器的 `declaredScope` 恒为 `[]`，`declared_scope` 子检查实际空转；narrative 不能假设有额外的范围约束在兜底。

### 2.5 字段契约与 jevGuidance 状态

- 规则只接受 14 个字段，多写字段会按未知字段失败。编写前用 `GET /api/schema` 核对目标实例，再对照 AMOS 检出的 `engine/engine.ts`（`RULE_FIELDS`、`VERDICT_RANK`）；schema 与引擎可能不同步。
- `jevGuidance`（`riskTolerance`/`minConfidence`/`maxRisk`/`rationale`）在 `fix/jev-guidance-engine-activation`（基于 dev 160cb61，修复提交 a9ca77c）上端到端接受：schema、engine、projection、reviewer、activation 全链路可用；`a155567` HEAD 与此前工作树的 engine `RULE_FIELDS` 不含它，带该字段的规则表导入失败。写草案前用 `GET /api/schema` 与目标实例 `RULE_FIELDS` 核对；实例不接受时**不要把它写进可导入草案**，需要表达审阅取向时写注释或 `narrative`。注意 dev 分支自身（tip 63979a6）的 catalog 已含 11 条带 guidance 的规则，但 engine 仍拒绝该字段，publish/simulate 会因 catalog guidance 失败；只有合入修复提交后实例才算支持。
- `jevGuidance` 是可选调参，不是 `confirm` 的前置条件：没有它的 confirm 规则照常进入 Jev。未确认实例支持前，不得把它写成必填字段、也不得在报告里描述为已生效。
- 若将来落地：reviewer 对全部命中规则取最严 `minConfidence`（取大）与 `maxRisk`（取小）；`riskTolerance`/`rationale` 目前只做透传和校验，不参与阈值计算。`deny` 不进入 Jev，给 `deny` 加 guidance 没有运行时意义。

```yaml
# 仅在目标实例接受该字段时才能取消注释并导入；否则保持注释。
# 合并只会收紧：minConfidence 取最大、maxRisk 取最小。
# jevGuidance:
#   riskTolerance: low
#   minConfidence: 0.9
#   maxRisk: 0.3
#   rationale: "命中后需要更高置信度才允许一次性放行。"
```

## 3. 只读调研

### 3.1 本机盘点（全局目标）

全局基线先了解运行环境，只读、只采样与任务相关的部分：

```bash
uname -s
uname -m
command -v node npm git rg docker python3 2>/dev/null || true
node --version 2>/dev/null || true
```

- skills：只列客户端 skill 根下的目录名，例如存在时 `ls -1 "$HOME/.claude/skills"`；不要批量读取 skill 内容。
- agent settings：只检查 hook、plugin、MCP 的文件名、顶层键、服务名和启用状态。**不要 `cat` 整个配置，不读取、输出或复制 `apiKey`、`token`、`env` 等 secret 值**；只记录键名和计数。
- 把 OS/arch、工具存在性、skills 名称、设置结构写进 `inventory.md`，标 present/absent。检测到工具只说明“已见”，不自动生成禁令。

### 3.2 仓库与固定目录

- 读当前仓库的 `AGENTS.md`、`CONTRIBUTING.md`、`README*`、包/构建清单，以及 `.github/`、`docs/`、`scripts/` 等固定目录中与任务相关的文件。
- 全局目标：这些只是共通约定样本，不等价于项目全部约定。只把跨仓库共通的路径/动作写进全局；项目专属目录、语言、发布流程写项目层，并写进 `boundary-report.md`。
- 项目目标：以已发布策略和该项目仓库约定为准，不把仓库数据自动当成已批准规则。

### 3.3 真实动作

读 AMOS 的 `adapters/pi/normalize.ts`、`adapters/opencode-v2/normalize.ts`、`host/contracts.ts`，以及 `managed/`、`review/projection.ts`，确认 operation/target 形状与接管范围：

- 普通适配器默认 log-only：裁决只写入记录，不阻止工具执行；Shell 归一为 `coverage`（`confirmation_eligible: false`），不进入评估，命令原文不落审计。
- managed 网关（显式 opt-in）：只接管声明的工具（`read`/`write`/`edit`/`ls`/`find`/`grep`），`bash`/`powershell`/`custom` 列为 unsupported tool 直接阻断；`deny` 不调用 Jev，`confirm` 进入单次审阅并消费一次性 grant。
- 引擎只使用 `{tool, operation, target}` 三元组；文件内容、命令原文、搜索 query 值、header 都不参与匹配。

只有真实发出且被接管的 operation 才写成硬规则；Shell、联网、MCP、进程执行一律写建议。

### 3.4 证据、采样与优先级

每条规则写成“依据 → operation + target → 判定/建议 → 正反例”。

- 只采样与任务相关的工具/路径/约定；其余记为“已见，不据此设规则”。
- 优先级：明确用户需求或已采用约定 > 仓库固定文件 > 机器探测；冲突时报告，不静默取更严。
- 已批准需求决定是否要规则；仓库文件只证明动作范围和风险。没有需求依据的约束写 `advisory_only`；没有真实 `source` 出处时写 `source: null`，不要编造。

### 3.5 原稿与 seed

编辑指定草稿时读取该文件；修改已发布策略时：

- `GET /api/projects/:id/policy` 取当前版本；
- `GET /api/projects/:id/versions/:n/export?format=yaml` 取完整 YAML；
- `GET /api/seed` 只是仓库 seed candidate，不是全部已发布策略，不能替代当前版本。

### 3.6 硬规则选择流程

| 条件 | 结果 |
| --- | --- |
| 没有明确需求或已采用约定 | 只写 `advisory_only` |
| 不是跨仓库共通路径/动作 | 写项目层，并记录到 `boundary-report.md` |
| 不是当前真实 operation，或该通道未被 managed 接管 | 写建议 |
| 与 mandatory 7 条 deny 有交集 | 停下报告，不写项目 `confirm`，等人类决定 |
| 不能用窄 predicate 表达，或给不出正反例 | 写建议 |
| 以上都满足 | 写窄 `deny`/`confirm`/`log`，只覆盖明确列出的范围 |

探测到的工具、MCP、Shell、联网、进程执行不自动变成硬规则；这些通道优先写建议。不要用宽泛黑名单宣称覆盖完整；allow 列表只列探测并模拟验证过的路径。

## 4. 线上验证：Node 26 内存 fetch

只接受可信本机端口：固定 `http://127.0.0.1:<port>`，调用者只提供端口和项目 ID；不接受完整 URL、额外路径、查询串或用户信息；禁止重定向；token 只从环境读取，不打印、不写入文件或参数。

```bash
: "${AMOS_PORT:?local console port}"
: "${AMOS_AGENT_TOKEN:?agent bearer token from environment}"
: "${PROJECT_ID:?global or project id}"
: "${DRAFT:?path to full policy yaml}"
: "${ACTION_JSON:?JSON action object}"

AMOS_PORT="$AMOS_PORT" AMOS_AGENT_TOKEN="$AMOS_AGENT_TOKEN" \
PROJECT_ID="$PROJECT_ID" DRAFT="$DRAFT" ACTION_JSON="$ACTION_JSON" \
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
let action;
try {
  action = JSON.parse(process.env.ACTION_JSON ?? '');
} catch {
  fail('ACTION_JSON must be valid JSON');
}
if (action === null || typeof action !== 'object' || Array.isArray(action)) {
  fail('ACTION_JSON must be an object');
}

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
    fail(`${pathname} failed: HTTP ${response.status} ${JSON.stringify(data)}`);
  }
  return data;
}

const imported = await post(
  `/api/projects/${encodeURIComponent(project)}/import`,
  { yaml: readFileSync(draft, 'utf8') },
);

if (imported.valid !== true) {
  console.error(JSON.stringify({ phase: 'import', issues: imported.issues }, null, 2));
  process.exitCode = 1;
} else {
  const validated = await post(
    `/api/projects/${encodeURIComponent(project)}/validate`,
    { candidate: imported.candidate },
  );
  if (validated.valid !== true) {
    console.error(JSON.stringify({ phase: 'validate', issues: validated.issues }, null, 2));
    process.exitCode = 1;
  } else {
    const simulated = await post(
      `/api/projects/${encodeURIComponent(project)}/simulate`,
      { candidate: imported.candidate, action },
    );
    console.log(JSON.stringify({
      phase: 'simulate',
      verdict: simulated.verdict,
      matched_rule_ids: simulated.matched_rule_ids,
    }, null, 2));
  }
}
JS
```

运行顺序：import → validate → simulate，后两步都使用 `/import` 返回的同一 candidate；validate 与 import 返回同样的 `{valid, issues}` 形状。simulate 至少跑两次：一个应命中，一个不应命中。`/simulate` 的默认裁决是 `allow`：不命中时返回 `allow`，只说明候选规则表未命中，不代表 managed 运行期放行（managed 无命中按 `confirm`）或普通适配器会阻断。`confirm` 规则要再单独模拟一次，确认 `verdict` 是 `confirm` 而不是被更严的 `deny`（尤其 mandatory 7 条）覆盖；反例还要核对激活的全局/catalog 层没有把候选 log 收紧成 confirm（断言 `matched_rule_ids` 来源）。导入通过的候选里不应出现 `jevGuidance`。对 `global` 项目模拟还有一个 HEAD 的展开特例：compile workspace 为 `/`，catalog `filesystem-0-2` 的 `${SESSION_WORKSPACE}/**` 展开成 `//**` 永不命中，mandatory 会把所有文件动作判为工作区外并 `deny`；全局草案按 `matched_rule_ids` 断言候选规则，不按最终 verdict。`credential-0-1` 的 `/**/*.pem`、`/**/*.key` 没有 workspace 限制：工作区内 fixture 的 read/search 同样命中 mandatory deny。

## 5. 离线验证：原生文档管线

先构建 AMOS 检出（`npm ci && npm run build`），再运行：

```bash
: "${AMOS_ROOT:?AMOS checkout}"
: "${DRAFT:?path to full policy yaml}"
: "${WORKSPACE:?normalized absolute workspace; use / for global}"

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

const document = await import(
  pathToFileURL(`${root}/dist/control-plane/document.js`).href
);
const compiler = await import(
  pathToFileURL(`${root}/dist/control-plane/compiler.js`).href
);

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
  process.exitCode = 1;
} else {
  console.log(`valid: ${result.compiled.effectiveRuleIds.length} effective rules`);
}
JS
```

这里调用的是导入同源的 `parsePolicyDocument`、`createRuleValidator` 和 `validateAndCompileCandidate`，会解析完整文档并按 `workspace` 展开项目 glob。

`external` 传 `null` 时，检查不会装载固定目录或已发布全局层；只在这些层存在的激活 ID 可能报未知，同名定义冲突也可能漏检。因此离线校验既不能证明 mandatory 7 条的存在，也不能证明项目 `confirm` 不会被上游 `deny` 覆盖；这些只能在目标项目 `/import` + `/simulate` 中确认。

## 6. 交付检查单

- [ ] 目标明确；编辑任务已取得草稿或已发布原稿。
- [ ] **Agent 防护规则**：策略中包含三条强制规则（`agent-policy-self-modify-deny`、`agent-amos-console-modify-deny`、`agent-amos-install-modify-deny`）且在 `activation.includedRuleIds` 中；ID、narrative、predicate 未被修改；本地/在线模拟确认命中时返回 `verdict: deny`。
- [ ] `inventory.md`、`policy.yaml`、`boundary-report.md` 同时存在；盘点不含 secret 值。
- [ ] 完整文档；无拼接、`...`、TODO。
- [ ] 新增 ID 已进入显式 include；删除 ID 已从 excluded、baseline、route add/suppress 清理。
- [ ] 未改规则保持原顺序与字段；`activation`、`injection` 未被重置。
- [ ] 硬规则只用当前真实 operation；Shell/HTTP/MCP/进程约束写成建议，不宣称 `shell_input` 覆盖命令。
- [ ] hard rule 只覆盖明确要求/共通路径；项目专属约定留在项目层。
- [ ] `source` 为 `null` 或六字段齐全；`source.lines` 是字符串（如 `"42-48"`）。
- [ ] 已区分“规则不命中（`/simulate` 返回 `allow`）”与“运行期放行”，没有把二者混写。
- [ ] `/import` 之后先 `/validate`、再 `/simulate`，都用返回的 `candidate`；每个 simulate action 都含 `{tool, operation, target}`。
- [ ] 已对照 `GET /api/schema` 与引擎 `RULE_FIELDS` 核对字段；实例不接受时草案里没有 `jevGuidance`，接受时它只作为 confirm 的可选调参（不写进 deny 规则），且没有把它写成 confirm 的必填项。
- [ ] 已做 mandatory 7 条碰撞检查，碰撞结论写入报告；没有用项目 `confirm` 越过 mandatory `deny`，也没有把工作区外 `confirm` 描述为可放行（还需 reviewer/投影支持受控外部目标）。
- [ ] `confirm` 的 narrative 写清“何种明确请求可放行、何种泛化请求应停”，probe 是应被拒绝的例子。
- [ ] 未使用 `!`/正则/`not_glob`/extglob；`target_outside_glob.patterns` 是数组，例外路径已列入 allow 列表。
- [ ] allow 列表只列探测并验证过的路径；没有用宽黑名单宣称完整。
- [ ] 全局草案不含本机路径，推荐不用 `${SESSION_WORKSPACE}`。
- [ ] 线上或离线验证结果已记录；未运行项与未落地能力（log-only、managed 覆盖范围、`jevGuidance`）已标记。
- [ ] 未审批、未发布、未改数据库或激活产物。
