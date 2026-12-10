# 仓库指南

## 项目概览

`amos-skill` 是一个 **Agent Skill 包**，用于为 AMOS 治理控制台编写可导入的 `policy.yaml` 治理文档。它是纯文档仓库（没有可执行源码，没有构建系统）。该 skill 教 Agent：

1. 起草前确认目标授权与范围
2. 调研项目专属的治理要求
3. 按字段语义编写完整的 policy YAML 文档
4. 通过 AMOS HTTP API（`/import`、`/simulate`、`/validate`）验证草案
5. 提交提案供人工审批（Agent 永远不审批、不发布）

**主要用法**：把整个目录放进 agent-skills 目录（例如 `~/.claude/skills/amos-skill/`），通过 `Skill` 工具调用。

---

## 架构与数据流

```
Agent 工作流：
  1. 阅读 SKILL.md         ← 入口契约（范围、授权、流程规则）
  2. 调研项目              ← 只读仓库分析
  3. 选择模板              ← examples/global.yaml 或 examples/project.yaml
  4. 编写 policy.yaml      ← 按 references/authoring.md 的字段/算子规范
  5. POST /import          ← 将原始 YAML 发给 AMOS 控制面
  6. POST /simulate        ← 用规则引擎运行候选（正例 + 反例）
  7. POST /proposals       ← 提交给人工审批并发布
```

**产物流程**：
- `SKILL.md` → `references/authoring.md`（详细规范）→ `examples/{global,project}.yaml`（模板）→ Agent 编写的 `policy.yaml`（交付物）
- `evals/{global-write,project-ledgers}/` → 用于行为评分的小组评分标准

**安全不变量**：
- Agent 只产出草案；审批、发布以及对线上 `.pi/activation.json` 或 `.pi/amos.json` 的任何修改都是人工操作。
- 没有 AMOS 服务时，绝不伪造验证结果。
- 编辑既有策略时，必须保留既有规则、激活与注入结构。
- 所有操作证据（`source` 对象）必须来自实际扫描的文件或为 `null`（不得编造）。

---

## 关键目录

| 路径 | 用途 |
|------|---------|
| （根目录） | `SKILL.md`（入口）、`README.md`（使用指南） |
| `references/` | `authoring.md` — 完整算子参考、验证脚本、检查单、机器契约 |
| `examples/` | `global.yaml`、`project.yaml` — 规范起点模板、完整示例 |
| `evals/global-write/` | 评估案例：编写新的全局基线策略；prompt + graders |
| `evals/project-ledgers/` | 评估案例：编辑项目补充规则；prompt + graders |

---

## 开发命令

**仓库内没有构建、测试或开发命令。**

验证依赖外部服务：

### 在线验证（针对 AMOS 控制台）
需要运行中的 AMOS 控制面，位于 `http://127.0.0.1:$AMOS_PORT`，并设置 `AMOS_AGENT_TOKEN`。

```bash
# 完整示例见 references/authoring.md §4
export AMOS_PORT=3000
export AMOS_AGENT_TOKEN="<token>"
export PROJECT_ID="<global 或 UUID>"
export DRAFT='path/to/draft.yaml'

# 第 1 步：导入（永远先做）
node --input-type=module << 'EOF'
import fs from "fs";
const yaml = fs.readFileSync(process.env.DRAFT, "utf-8");
const resp = await fetch(`http://127.0.0.1:${process.env.AMOS_PORT}/api/projects/${process.env.PROJECT_ID}/import`, {
  method: "POST",
  headers: { "Authorization": `Bearer ${process.env.AMOS_AGENT_TOKEN}`, "Content-Type": "application/json" },
  body: JSON.stringify({ yaml })
});
const { candidate } = await resp.json();
console.log(JSON.stringify(candidate, null, 2));
EOF

# 第 2 步：模拟（使用返回的 candidate）
node --input-type=module << 'EOF'
const candidate = /* 来自第 1 步 */;
const resp = await fetch(`http://127.0.0.1:${process.env.AMOS_PORT}/api/projects/${process.env.PROJECT_ID}/simulate`, {
  method: "POST",
  headers: { "Authorization": `Bearer ${process.env.AMOS_AGENT_TOKEN}`, "Content-Type": "application/json" },
  body: JSON.stringify({ candidate, action: /* 测试动作 */ })
});
console.log(await resp.text());
EOF
```

`/import` 接受 JSON `{"yaml": "..."}`，不是 `text/yaml` 原始 body。

### 离线验证（针对本地 AMOS 构建）
需要在 `$AMOS_ROOT` 检出 AMOS，并执行过 `npm ci && npm run build`。

```bash
# 完整示例见 references/authoring.md §5
export AMOS_ROOT="/path/to/amos"
export DRAFT='path/to/draft.yaml'
export WORKSPACE="/"   # 全局用 /；项目规则用目标项目的规范化绝对工作区
node --input-type=module << 'EOF'
import fs from "node:fs";
import { pathToFileURL } from "node:url";

const root = process.env.AMOS_ROOT;
const { parsePolicyDocument } = await import(pathToFileURL(`${root}/dist/control-plane/document.js`).href);
const { createRuleValidator, validateAndCompileCandidate } = await import(pathToFileURL(`${root}/dist/control-plane/compiler.js`).href);

const text = fs.readFileSync(process.env.DRAFT, "utf-8");
const schema = fs.readFileSync(`${root}/constraints/schema.json`, "utf-8");
const parsed = parsePolicyDocument(text);
const validator = createRuleValidator(schema);
const result = validateAndCompileCandidate(
  parsed.candidate,
  process.env.WORKSPACE,
  validator,
  null,
);

if (!result.result.valid) {
  console.error(JSON.stringify(result.result.issues, null, 2));
  process.exitCode = 1;
} else {
  console.log(`valid: ${result.compiled.effectiveRuleIds.length} effective rules`);
}
EOF
```

**本仓库没有 `npm scripts` 或 `Makefile`；`package.json` 只用于包元数据与 npm 发布，不承担构建或测试。**

---

## 代码约定与常见模式

### 输出契约

Agent 编写的每份 `policy.yaml` 必须是**完整**、**单一**的 YAML 文档：

```yaml
format: amos-project-policy
version: 1
activation:
  includedRuleIds: [global-source-log]
  excludedRuleIds: []
injection:
  baselineRuleIds: []
  routes: []
rules:
  - id: global-source-log
    dimension: filesystem
    level: 2
    expressivity: deterministic
    policy_class: engineering
    enforcement: runtime
    predicate:
      - op: op_in
        args:
          operations: [file_read]
      - op: target_glob
        args:
          patterns: ["**/src/**"]
    narrative: "普通源码读取记录 log，便于审计追溯，不阻断日常研发。"
    on_hit: log
    scope: project
    ttl: null
    owner: agent
    source: null
    probe: "应命中：file_read /workspace/demo/src/app.ts 得到 log。不应命中：file_read /etc/hosts 不命中本规则。"
```

**规则**：
- 14 个字段全部必填：`id`、`dimension`、`level`、`expressivity`、`predicate`、`narrative`、`on_hit`、`scope`、`ttl`、`owner`、`source`、`probe`、`policy_class`、`enforcement`（见 `references/authoring.md` 字段表）。
- 字段取值必须落在 schema 枚举内：`level` 是整数；`expressivity` 为 `deterministic` | `advisory_only`；`on_hit` 为 `deny` | `confirm` | `log`（`allow` 非法）；`scope` 为 `project` | `session`；`owner` 为 `human` | `agent`；`policy_class` 为 `security` | `engineering`；`enforcement` 为 `runtime` | `ci` | `server` | `advisory`。
- `jevGuidance` 是**可选**审阅调参：`fix/jev-guidance-engine-activation`（a9ca77c，基于 dev 160cb61）端到端接受；`a155567` 的 engine 不接受。实例不支持时不得写入可导入草案，也不要依赖它表达当前可执行的边界；confirm 不依赖它，deny 规则不适用（deny 不进入 Jev）。
- 确定性规则：`predicate` 非空 + `enforcement: runtime|ci|server`。
- 建议规则：恰好 `predicate: null` + `enforcement: advisory`。
- 多规则命中时按 `deny > confirm > log > allow` 裁决；`advisory_only` 只进入 narrative 投影。

### 谓词语法（仅 AND 的算子列表）

```yaml
predicate:
  - op: op_in
    args:
      operations: [file_read, file_write]
  - op: target_glob
    args:
      patterns: ["${SESSION_WORKSPACE}/src/**/*.ts"]
  - op: target_outside_glob
    args:
      patterns: ["${SESSION_WORKSPACE}/.git/**"]
  - op: url_query_key_in
    args:
      keys: ["api_key"]
  - op: target_scheme_in
    args:
      schemes: ["http", "https"]
  - op: target_host_in
    args:
      hosts: ["example.com"]
  - op: target_host_not_in
    args:
      hosts: ["internal-only.local"]
```

`args` 必须是对象，键名固定为 `operations`、`patterns`、`keys`、`schemes` 或 `hosts`；不要写成数组。

**Glob 语义**：
- `*` 在单层目录内匹配（不跨 `/`）。
- `**` 跨目录层级匹配。
- `${SESSION_WORKSPACE}` 在校验时展开（仅项目规则，永远不用于全局）。
- 目标路径始终规范化为绝对路径。

### ID 纪律

- 新增规则 ID 要加入显式 `activation.includedRuleIds`。
- 删除规则 ID 要从 `excludedRuleIds`、`baselineRuleIds`、route 的 `add` 和 `suppress` 中清理。
- 永远不要复用、重命名或改变既有 ID 的语义。
- 项目规则永远不“提升”为全局基线。
- mandatory 共 7 条（`credential-0-1/0-2/0-3`、`filesystem-0-1/0-2`、`side_effect-0-1/0-4`），项目不可排除、不可同 ID 重定义；需要改变其边界时先改上游基线。工作区外 target 还受 Jev reviewer 的 `OUTSIDE_WORKSPACE` → `denied(out_of_scope)` 限制，不能只靠移除 mandatory deny 放行。
- HEAD catalog 另有未列入 mandatory 的 deterministic 规则（`side_effect-1-2`、`side_effect-1-3`、`ai-code-read` 等）；项目激活它们时，候选 `log` 的最终 verdict 可能收紧为 `confirm`，碰撞检查也要核对实际激活的全局/catalog 层。global 模拟另有展开特例：compile workspace 为 `/` 使 catalog `filesystem-0-2` 的 `${SESSION_WORKSPACE}/**` 展开成 `//**` 永不命中，所有文件动作都被它叠加 `deny`；全局草案按 `matched_rule_ids` 断言候选规则。`credential-0-1` 的 `/**/*.pem`、`/**/*.key` 没有 workspace 限制：工作区内 fixture 的 read/search 同样命中 mandatory deny。

### 证据与 source 对象

硬规则（仅文件操作：`file_read`、`file_write`、`file_search`、`file_list`、`file_mkdir`、`file_delete`）：

```yaml
source:
  repo: "primary"
  rev: "HEAD"
  path: "docs/governance.md"
  section: "Security Policy"
  lines: "42-50"
  quote: "All secrets must be encrypted..."
```

**规则**：
- 所有字段（`repo`、`rev`、`path`、`section`、`lines`、`quote`）都必须非空，**或者**整个 `source` 为 `null`。
- `lines` 是字符串（例如 `"42-50"`），不是数组。
- 不得编造；所有证据来自实际扫描的文件。
- 永远不要在 `quote` 中包含秘密或敏感数据。
- `shell_input`、`file_stat`、`http_request` 等属于当前普通适配器的覆盖/发出边界：它们不是“永远不能命中硬规则”，而是当前没有真实发出、无法结构化匹配。只有真实发出且可结构化匹配的 operation 才写硬规则，其余目前写建议规则。

### 验证流程

1. **永远先 `POST /import`** — 验证文档结构，返回 `candidate` 对象。
2. **后续 `/validate` 和 `/simulate` 使用返回的 `candidate`**（裸 `{yaml}` 会静默丢掉 `injection`）。
3. **至少运行 1 个正例 + 1 个反例模拟** — 同时测试应命中和不应命中的动作。
4. **离线运行必须说明哪些内容没有验证**（例如“HTTP 内容路由已离线检查；没有在线 API 时 `target_host_in` 未被完整覆盖”）。

### 人工审批边界

Agent **永远不**：
- 审批或发布策略（`POST /api/proposals/:id/decision`）。
- 直接编辑 `.pi/activation.json` 或 `.pi/amos.json`。
- 回滚策略。
- 修改数据库或服务状态。

Agent **只**：
- 起草并导入提案。
- 模拟和验证。
- 在用户明确授权时，用 `{title, rationale, baseVersion, candidate}` 提交提案。

边界补充：
- `deny` 不可由 Jev 放行；点名请求也不能越过绝对红线。
- `confirm` 不是人类逐次审批，而是 managed 机制：只有当前用户消息产生 `source=user_message` 的 RequirementFrame，且 Jev 核验为明确点名并匹配范围时才单次放行；泛化请求会停止。
- 项目规则不能覆盖 mandatory deny。当前 `filesystem-0-1` 对 `~/.ssh/config` 写入是 `deny`，`filesystem-0-2` 对工作区外所有文件动作是 `deny`；并且 Jev reviewer 对 `OUTSIDE_WORKSPACE` target 直接 `denied(out_of_scope)`。因此 `/tmp/**` 或 `~/.ssh/config` 的窄 `confirm` 不能只靠移除 mandatory deny：目标方案还需上游同时调整 mandatory 并扩展 reviewer/投影。
- 即使规则已发布，普通适配器仍可能是 `log-only`；只陈述规则与验证结果，不宣称已形成运行期强制或安全边界。

### 语言与风格

- 所有文档、叙述和注释使用**简体中文**（zh-CN）。
- 技术术语（算子名、字段名、API 路径）保留英文。
- 规则匹配语义使用“命中”和“不命中”。
- 示例包含解释性中文注释，展示 import-first 流程。

---

## 重要文件

| 文件 | 行数 | 用途 |
|------|------|------|
| **SKILL.md** | 232 | Skill 清单（YAML frontmatter：`name`、`description`）。**入口。** 包含：范围确认规则、只读调研要求、操作映射表、14 个必填规则字段、7 个算子、`${SESSION_WORKSPACE}` 语义、全局 vs. 项目模型、人工审批边界、完整验证流程。 |
| **README.md** | — | 面向人类的双语指南：项目用途、示例 prompt、AMOS HTTP API 表、skill 安装路径（`~/.claude/skills/amos-skill/`）、三分流、mandatory 与 Jev reviewer 边界说明。 |
| **references/authoring.md** | 452 | **权威参考。** 机器契约（指向外部 AMOS 仓库：`constraints/schema.json`、`constraints/vocabulary.md`、`control-plane/document.ts`、`control-plane/compiler.ts`）、算子参数表、项目调研检查单、两份完整 Node.js 验证脚本（在线 §4、离线 §5）、交付检查单（§6）。 |
| **examples/global.yaml** | — | 完整全局基线策略示例：`format`、`version`、`activation`（显式 `includedRuleIds`）、`injection`、deny/confirm/log/advisory 规则。 |
| **examples/project.yaml** | — | 完整项目补充策略示例：`${SESSION_WORKSPACE}` glob、`injection.routes` 的 `pathHint`/`add`/`suppress`/`specificity`，以及受 mandatory 与 Jev reviewer 越界限制的“工作区外 deny + /tmp 豁免”参考结构。 |
| **evals/global-write/** | — | 评估案例：编写新的全局基线。包含 `case.yaml`（schema_version 1.1、expected_outcome）、`prompt.md`（真实 project-amos 仓库扫描、映射表、10+ 规则、2+ 规则模拟）和 7 个 LLM grader（文档有效性、盘点与秘密、硬规则范围、项目分离、正反例命中、注入一致性、硬/建议选择）。参考：`docs/global-baseline-generation.md`。 |
| **evals/project-ledgers/** | — | 评估案例：从 AGENTS.md 编写项目级补充规则。包含 `case.yaml`（schema_version 1.1、expected_outcome 含 5-8 条规则、`${SESSION_WORKSPACE}` 用法）、`prompt.md`（项目文档扫描、映射表、工作区路径用法）和 3 个 LLM grader（文档有效性、项目专属范围与证据及全局基线分离、导入与模拟验证及项目唯一性）。参考：`docs/project-rules-from-agents.md`。 |
| **docs/global-baseline-generation.md** | — | **从零编写新全局基线的完整分步指南**：环境设置、project-amos 仓库扫描、操作映射、带证据的 10+ 规则、导入/模拟验证、边界报告。8 个详细小节，含示例和验证脚本。 |
| **docs/project-rules-from-agents.md** | — | **从 AGENTS.md 编写项目级补充规则的完整分步指南**：项目上下文提取、安全约束与工程约定、`${SESSION_WORKSPACE}` 用法、与全局基线分离、映射表、policy.yaml 编写、导入与模拟验证、边界报告。8 个详细小节，含示例和验证脚本。 |
| **docs/multi-agent-governance.md** | — | **多 Agent 系统的高级治理**：利用上下文、操作序列和信任模型区分善意与恶意操作。覆盖分层规则（hard-deny、confirm、advisory）、真实场景、模式分析、Agent 间信任，以及与 AMOS 的集成。9 个小节，含实践示例和未来路线图。 |
| **docs/mcp-tool-governance.md** | — | **Agent 系统的 MCP 工具治理**：保护 Agent 通过 MCP 访问外部工具的完整指南。覆盖工具分类（读/写/执行/通信）、参数安全与注入防护、数据外泄检测的工具链分析、权限模型和异常检测模式。9 个小节，含真实攻击场景、权限框架和集成示例。 |

---

## 运行时与工具偏好

### 无仓库内依赖

本仓库没有可执行源码或构建系统。仓库根的 `package.json` 仅承载包元数据与 npm 发布配置（`files`、`exports`），没有 `scripts`、`dependencies` 或 `devDependencies`。

### 外部要求

**在线验证**：
- **Node.js 26+**（使用原生 `fetch`）。
- 运行中的 AMOS 控制面服务，位于 `http://127.0.0.1:$AMOS_PORT`。
- 环境变量：`AMOS_PORT`、`AMOS_AGENT_TOKEN`、`PROJECT_ID`（字面量 `global` 或 UUID）。

**离线验证**：
- 在 `$AMOS_ROOT` 单独检出的 AMOS 仓库。
- AMOS 已构建：`npm ci && npm run build` → `dist/control-plane/document.js`、`dist/control-plane/compiler.js`、`constraints/schema.json`。
- 导入：`parsePolicyDocument`、`createRuleValidator`、`validateAndCompileCandidate`。

### Skill 使用方式

- 目录放入 agent skills 目录（例如 Claude Code 的 `~/.claude/skills/amos-skill/`）。
- 通过 `Skill` 工具或 agent 原生 skill 加载调用。
- 入口：`SKILL.md` frontmatter（`name`、`description`）。

### 无 Lint、格式化或 CI/CD

- 没有 `.github/workflows/`、pre-commit hook 或自动检查。
- 没有 eslint、prettier 或类似工具。
- 质量门槛是人工审阅 + 基于评分标准的评估。

---

## 测试与 QA

### 无自动化测试框架

本仓库**没有传统意义上的测试运行器、断言或 fixture**。测试是**定性且外部的**。

### 评估案例

两个结构化评估场景（不是可执行测试框架）：

| 路径 | 用途 | Schema | Graders |
|------|------|--------|---------|
| `evals/global-write/` | 编写新的全局基线策略 | `case.yaml` schema_version 1.1 | 7 个 LLM grader：文档有效性、盘点、硬规则范围、项目分离、命中、注入、选择 |
| `evals/project-ledgers/` | 编辑既有项目补充规则 | `case.yaml` schema_version 1.1 | 3 个 LLM grader：文档有效性、范围覆盖、仅建议规则 |

每个评估案例包含：
- **`case.yaml`**：场景元数据（`name`、中文 `expected_outcome`）。
- **`prompt.md`**：Agent prompt（frontmatter：`tags`、`max_turns`、`timeout_seconds`、`allowed_tools`；正文：任务描述）。
- **`graders/*.md`**：基于评分标准的 LLM grader（`type: llm, focus: trace, weight: 1`），每个关注点一个。

### 验证模型

**在线（针对运行中的 AMOS 服务）**：
1. `POST /import` 发送原始 YAML → 返回 `candidate`。
2. `POST /simulate` 使用 `candidate` 和测试动作（正例）→ 验证规则按预期命中。
3. `POST /simulate` 使用 `candidate` 和反例动作 → 验证规则不命中。
4. 检查任何错误响应。

**离线（针对本地 AMOS 构建）**：
1. 用 `parsePolicyDocument` 解析 policy YAML。
2. 用 `createRuleValidator` 创建校验器。
3. 用测试动作运行校验器。
4. 记录离线未完整验证的操作。

**人工检查单**（`references/authoring.md` §6）：
- [ ] 14 个规则字段全部存在；`jevGuidance` 若出现，已说明其可选调参状态与目标实例是否接受（`a155567` 不接受；`a9ca77c` 端到端接受）。
- [ ] 没有 `...` 占位符或 TODO。
- [ ] `source.lines` 是字符串。
- [ ] `${SESSION_WORKSPACE}` 只出现在项目规则中。
- [ ] ID 纪律：新增 ID 已加入 `includedRuleIds`，删除 ID 已从所有引用中清理。
- [ ] 项目规则没有排除或重定义 mandatory 7 条。
- [ ] 完成正例 + 反例模拟。
- [ ] `source.quote` 中没有秘密。
- [ ] 没有把 `deny` 描述为可由 Jev 放行，也没有把 `confirm` 描述为人类逐次审批。
- [ ] 已准备好提交提案。

### 无覆盖率预期

- 没有代码覆盖率指标。
- 质量由评分标准评分和人工抽查衡量。
- 评估重点：文档有效性、范围匹配、建议规则正确性。
