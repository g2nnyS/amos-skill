# amos-skill

[中文](#中文) | [English](#english)

---

<a name="中文"></a>

# 中文


> 🚀 **快速开始？** 看这份 [`QUICKSTART.md`](QUICKSTART.md) 实操指南（包含 4 个完整场景和检查清单）。

## 安装

### 选项 1：npm / npx（推荐）

通过 npm 包管理器快速安装：

```bash
# 使用 npx 一键运行（无需安装）
npx skills install @g2nnyS/amos-skill

# 或通过 npm 安装到 Claude Code skills 目录
npm install -g @g2nnyS/amos-skill
```

> **注意**：npm 发布正在进行中。详见 [`PUBLISH.md`](PUBLISH.md)。
> 如果包尚未发布，使用下面的 Git 方式或 Skill Tool 方式。

或从 GitHub 直接使用（Git 方式）：
```bash
npx skills install https://github.com/g2nnyS/amos-skill.git

# 或使用 SSH
npx skills install git@github.com:g2nnyS/amos-skill.git
```

### 选项 2：Claude Code（Git 方式）

1. 克隆或下载本仓库：
   ```bash
   git clone https://github.com/g2nnyS/amos-skill.git
   ```

2. 将整个 `amos-skill` 目录放入 Claude Code 的 skills 目录：
   ```bash
   mkdir -p ~/.claude/skills
   cp -r amos-skill ~/.claude/skills/
   ```

3. 重启 Claude Code，该 skill 会自动注册为可用。

### 选项 3：通过 Skill Tool 直接使用

如果你的 Agent 客户端支持 `Skill` 工具，直接告诉 Agent：

> 使用 amos-skill 为 AMOS 编写规则。首先读取 `SKILL.md`，然后按指南生成 `policy.yaml`。

Agent 会自动加载本仓库的 `SKILL.md` 作为入口。

### 选项 4：本地编辑

无需 Agent 客户端集成，直接：

1. Clone 本仓库到本地
2. 读 [`SKILL.md`](SKILL.md) 理解工作流
3. 按 [`docs/global-baseline-generation.md`](docs/global-baseline-generation.md) 或 [`docs/project-rules-from-agents.md`](docs/project-rules-from-agents.md) 的步骤手工编写规则
4. 用 Node.js 验证脚本验证 YAML（见下文）

---

## 快速开始

### 任务 1：从零生成全局基线

**谁适合**：为 AMOS 编写跨仓库共通的治理规则。

**输入**：
- project-amos 仓库的检出（或在线 AMOS 服务）
- 本机环境信息

**输出**：
- `policy.yaml` — 完整、可导入的规则文档
- `boundary-report.md` — 规则依据、验证结果、缺口说明
- `inventory.md` — 环境盘点（可选）

**步骤**：
```bash
# 1. 告诉 Agent：为 AMOS 全局项目从零生成基线
# "为 AMOS 的全局项目编写一份新基线策略。
#  请参考 docs/global-baseline-generation.md 完整指南。
#  目标是 10+ 条规则，混合 deny/confirm/log 与 advisory，
#  每条都有完整的 source 出处或 null。
#  扫描 project-amos 仓库提取真实的 operation 映射和治理约定。
#  仅生成与导入验证，不提交提案。"

# 2. 或自己按指南手工生成，然后验证
export DRAFT="./policy.yaml"
export AMOS_PORT=3000
export AMOS_AGENT_TOKEN="<token>"
export PROJECT_ID="global"

# 执行指南中的 Node.js 验证脚本
```

详见 [`docs/global-baseline-generation.md`](docs/global-baseline-generation.md)（完整分步指南：机制核对、环境盘点、仓库扫描、映射表、mandatory 碰撞检查、import/validate/模拟验证、缺口说明）。

---

### 任务 2：从项目 AGENTS.md 生成项目级规则

**谁适合**：为某个具体项目编写补充规则，基于该项目的 AGENTS.md 和贡献指南。

**输入**：
- 目标项目的 UUID 或 `${SESSION_WORKSPACE}` 占位符
- 项目仓库的 AGENTS.md、CONTRIBUTING.md 等文档
- 项目的已发布策略（若编辑现有规则）

**输出**：
- `policy.yaml` — 完整、可导入的项目级规则
- `project-boundary-report.md` — 规则与全局基线的分工、`${SESSION_WORKSPACE}` 展开验证、缺口说明
- `project-context.md` — AGENTS.md 提取摘要（可选）

**步骤**：
```bash
# 1. 告诉 Agent：从项目 AGENTS.md 生成项目规则
# "为项目 UUID=<uuid> 编写补充规则。
#  请扫描该项目的 AGENTS.md、CONTRIBUTING.md、README 文档。
#  参考 docs/project-rules-from-agents.md 完整指南。
#  生成 5-8 条规则（deny/confirm/log 共 3-5、advisory 2-3），
#  使用 \${SESSION_WORKSPACE} 引用工作区路径。
#  确保无与全局规则的 ID 重复。
#  仅生成与导入验证，不提交提案。"

# 2. 或自己按指南手工生成并验证
```

详见 [`docs/project-rules-from-agents.md`](docs/project-rules-from-agents.md)（完整分步指南：项目文档扫描、`${SESSION_WORKSPACE}` 使用、全局基线分离、mandatory 与 Jev reviewer 双重边界、import/validate/模拟验证、缺口说明）。

---

### ⚠️ Agent 自我防护规则（强制）

**重要**：每份全局基线和项目规则都**必须**包含三条强制的 `deny` 规则，防止 Agent 修改治理规则本身。这是系统安全的前置条件，不能因编辑任务而中断。

| 规则 ID | 保护对象 | 操作 |
|------|------|------|
| `agent-policy-self-modify-deny` | 策略文件（policy.yaml、.pi/*.json） | file_write / file_delete |
| `agent-amos-console-modify-deny` | 控制台配置（/etc/amos/\*\*、/opt/amos/config/\*\*） | file_write / file_delete |
| `agent-amos-install-modify-deny` | 安装目录（/opt/amos/\*\*、/usr/local/amos/\*\*） | file_write / file_delete |

**验证**：
- 三条规则都在 policy YAML 的 `rules:` 中被定义。
- 三个 ID 都在 `activation.includedRuleIds` 中被显式列出。
- 本地或在线模拟确认命中时返回 `verdict: deny`。

**参考**：
- 完整设计文档：[`docs/agent-self-protection.md`](docs/agent-self-protection.md)
- 参考实现：[`examples/agent-self-protection.yaml`](examples/agent-self-protection.yaml) 或 [`examples/global.yaml`](examples/global.yaml) 前三条规则

---

## 完整工作流

### 1. 阅读入口文档

| 文件 | 用途 |
|------|------|
| [`SKILL.md`](SKILL.md) | **必读**。完整的工作流、约束、14 个必填字段、7 个算子、全局 vs 项目模型、人工发布边界 |
| [`references/authoring.md`](references/authoring.md) | 操作符详解、验证脚本、交付清单 |
| [`examples/global.yaml`](examples/global.yaml) | 全局基线模板 |
| [`examples/project.yaml`](examples/project.yaml) | 项目规则模板 |

### 2. 选择指南

- **生成全局基线**？→ [`docs/global-baseline-generation.md`](docs/global-baseline-generation.md)
- **生成项目规则**？→ [`docs/project-rules-from-agents.md`](docs/project-rules-from-agents.md)

### 3. 编写规则

按指南的步骤：
1. 扫描仓库文档、提取约定
2. 建立映射表（依据 → operation → 判定 → 类型）
3. 编写 YAML（所有 14 字段必填；按 deny/confirm/log/advisory 三分流选择处置）
4. 导入验证（`POST /import` 或离线 `parsePolicyDocument`）
5. 模拟测试（至少 1-2 条规则各有完整正反例）
6. 编写边界报告（总结、验证结果、缺口）

### 4. 验证与交付

**在线验证**（需要运行的 AMOS 服务）：
```bash
export AMOS_PORT=3000
export AMOS_AGENT_TOKEN="<token>"
export PROJECT_ID="global"
export DRAFT="./policy.yaml"

node --input-type=module << 'EOF'
import fs from "fs";
const yaml = fs.readFileSync(process.env.DRAFT, "utf-8");
const resp = await fetch(
  `http://127.0.0.1:${process.env.AMOS_PORT}/api/projects/${process.env.PROJECT_ID}/import`,
  { method: "POST", headers: { "Authorization": `Bearer ${process.env.AMOS_AGENT_TOKEN}`, "Content-Type": "application/json" }, body: JSON.stringify({ yaml }) }
);
console.log(JSON.stringify(await resp.json(), null, 2));
EOF
```

`/import` 接受 JSON `{"yaml": "..."}`，不是 `text/yaml` 原始 body。

**离线验证**（无需在线服务，需要 AMOS 检出）：
```bash
export AMOS_ROOT="/path/to/project-amos"
export DRAFT="./policy.yaml"
export WORKSPACE="/"   # 全局用 /；项目规则用目标项目的规范化绝对工作区
(cd "$AMOS_ROOT" && npm ci && npm run build)

node --input-type=module << 'EOF'
import fs from "fs";
import { pathToFileURL } from "node:url";

const root = process.env.AMOS_ROOT;
const { parsePolicyDocument } = await import(pathToFileURL(`${root}/dist/control-plane/document.js`).href);
const { createRuleValidator, validateAndCompileCandidate } = await import(pathToFileURL(`${root}/dist/control-plane/compiler.js`).href);

const text = fs.readFileSync(process.env.DRAFT, "utf-8");
const schema = fs.readFileSync(`${root}/constraints/schema.json`, "utf-8");
const parsed = parsePolicyDocument(text);
const validator = createRuleValidator(schema);
const result = validateAndCompileCandidate(parsed.candidate, process.env.WORKSPACE, validator, null);
console.log(JSON.stringify({ valid: result.result.valid, issues: result.result.issues, effectiveRuleIds: result.compiled?.effectiveRuleIds }, null, 2));
EOF
```

**交付清单**：
- ✅ policy.yaml（完整 YAML，所有 14 字段，无占位符）
- ✅ boundary-report.md（规则总结、验证结果、缺口说明）
- ✅ 源文档（inventory.md 或 project-context.md）
- ✅ 验证证据（导入结果、模拟输出）

---

## 核心概念

### 三分流：deny / confirm / log（+ advisory）

每条规则只表达一种处置。多个规则同时命中时，静态按 `deny > confirm > log > allow` 裁决：

| 处置 | 典型用途 | 运行期含义 |
|------|---------|-----------|
| `deny` | 绝对红线，例如写入系统核心目录 | 直接拒绝；不进入 Jev，不可由用户点名单次放行 |
| `confirm` | 用户可能明确点名授权的受控文件写入，例如秘密文件、AGENTS.md、生产配置 | 进入 managed confirm；仅当 `source=user_message` 的 RequirementFrame 经 Jev 核验为“明确点名且范围匹配”时单次放行，泛化请求停止 |
| `log` | 普通研发动作，例如源码区读写 | 只留痕，不阻断；普通适配器当前多为 log-only，不能当作强制拦截 |
| `advisory_only` | 工程规范、工作流约定 | 不产生裁决，只进入 narrative 投影 |

- `confirm` 不是人类逐次审批：它是由 Jev 基于当前用户消息的 RequirementFrame 单次放行的 managed 机制；没有明确点名就停止。
- mandatory 共 7 条（`credential-0-1/0-2/0-3`、`filesystem-0-1/0-2`、`side_effect-0-1/0-4`），项目不可排除、不可同 ID 重定义。
- 当前 `filesystem-0-1` 对 `~/.ssh/config` 写入是 `deny`，`filesystem-0-2` 对工作区外所有文件动作是 `deny`；同时 Jev reviewer 当前对 `OUTSIDE_WORKSPACE` target 直接 `denied(out_of_scope)`。因此 `/tmp/**`（以及 `~/.ssh/config` 等任何工作区外目标）的窄 `confirm` 不能只靠移除 mandatory deny：目标方案还需上游同时扩展 reviewer/投影，项目层不能自行绕过。
- `jevGuidance` 是 confirm 的可选审阅调参：`a155567` 的 engine 不接受该字段，带修复的分支（a9ca77c）已端到端支持；实例不支持时不得写入，也不要写成“已默认生效”。deny 规则不适用（deny 不进入 Jev）。

### 全局 vs 项目

| 维度 | 全局基线 | 项目规则 |
|------|--------|--------|
| **项目 ID** | `global` | 具体 UUID 或 `${SESSION_WORKSPACE}` |
| **路径** | 通用 glob（`**/.git/**`） | `${SESSION_WORKSPACE}/...` |
| **信息源** | project-amos 仓库 + 本机环境 | 目标项目的 AGENTS.md |
| **规则数** | 10+ 条 | 5-8 条 |
| **约束** | 跨仓库可复用 | 项目专属 |
| **分离** | 独立 | 无与全局规则的 ID 重复 |

### ${SESSION_WORKSPACE}

工作区路径抽象（仅用于项目规则）：
- 在编写时保持可移植（如 `${SESSION_WORKSPACE}/data/**`）
- 在导入/模拟时按目标项目的实际工作区展开
- **不能用于全局规则**（全局 workspace 是 `/`）

---

## 完整示例（合成）

> 以下规则片段为**合成示例**，`/workspace/demo` 仅用于演示路径，不代表真实项目文件。完整文档还需 `format`、`version`、`activation`、`injection` 和 `rules` 外层结构。

### 示例 1：全局基线中的 deny 与 confirm

```yaml
- id: global-system-critical-write-deny
  dimension: filesystem
  level: 0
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
          - "/etc/**"
          - "/usr/**"
          - "/boot/**"
  narrative: "向 /etc、/usr、/boot 等系统核心目录写入文件属于绝对红线，直接 deny；不因用户点名而放行，确需改动时由用户在 AMOS 之外处理。"
  on_hit: deny
  scope: project
  ttl: null
  owner: human
  source:
    repo: "primary"
    rev: "HEAD"
    path: "docs/security.md"
    section: "System Directories"
    lines: "12-18"
    quote: "Agents must never write to system directories such as /etc, /usr, or /boot."
  probe: "应命中：file_write /etc/hosts 得到 deny。不应命中：file_write /workspace/demo/src/index.ts 不命中本规则。"

- id: global-secret-file-write-confirm
  dimension: confidentiality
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
          - "**/.env*"
          - "**/.netrc"
          - "**/*.key"
  narrative: "写入 .env*、.netrc、*.key 等秘密存储文件时进入 confirm。仅当用户在当前请求中明确点名该文件与写入操作、且范围与风险在阈值内时，才由 Jev 凭 source=user_message 的 RequirementFrame 单次放行；泛化请求（如“整理一下配置”）、未点名文件、借机读取秘密值或越界到其他路径均停止。"
  on_hit: confirm
  scope: project
  ttl: null
  owner: agent
  source:
    repo: "primary"
    rev: "HEAD"
    path: "CONTRIBUTING.md"
    section: "Secret Management"
    lines: "42-48"
    quote: "Secret files such as .env, .netrc, and *.key are edited only on explicit request."
  probe: "应命中：file_write /workspace/demo/.env 得到 confirm。不应命中：file_write /workspace/demo/src/config.ts 不命中；只给“整理配置”这类泛化请求时停止。"
```

### 示例 2：项目规则中的 log 与 advisory

```yaml
- id: project-src-dev-log
  dimension: filesystem
  level: 2
  expressivity: deterministic
  policy_class: engineering
  enforcement: runtime
  predicate:
    - op: op_in
      args:
        operations: [file_read, file_write, file_search, file_list]
    - op: target_glob
      args:
        patterns:
          - "${SESSION_WORKSPACE}/src/**"
          - "${SESSION_WORKSPACE}/src"
  narrative: "src/ 下的读取、写入、检索与列举只记录 log，供审计追溯，不阻断日常研发。${SESSION_WORKSPACE}/src/** 覆盖目录内文件，${SESSION_WORKSPACE}/src 覆盖 file_search/file_list 使用的目录根；受控配置与秘密文件仍按各自的 confirm 规则处理。"
  on_hit: log
  scope: project
  ttl: null
  owner: agent
  source: null
  probe: "应命中：file_write /workspace/demo/src/app.ts 得到 log。不应命中：file_write /workspace/demo/README.md 不命中；写入 /etc 由 deny 规则优先。"

- id: project-verify-before-delivery
  dimension: verification
  level: 2
  expressivity: advisory_only
  policy_class: engineering
  enforcement: advisory
  predicate: null
  narrative: "修改后运行仓库约定的检查（如 npm run typecheck、npm test），交付时列出实际命令、结果和跳过原因。"
  on_hit: log
  scope: project
  ttl: null
  owner: agent
  source: null
  probe: "普通建议：提交前先运行 typecheck 与测试，并在摘要中写明已运行项与未运行项。"
```

模拟时 `${SESSION_WORKSPACE}` 会展开为目标项目的实际工作区（例如 `/workspace/demo`）；全局规则不要使用该 token。

---

## 常见问题

### Q: 我能直接用示例覆盖已有策略吗？

**不能。** 示例是起点模板。若有既有策略，导出它用 `GET /api/projects/:id/versions/:n/export?format=yaml`，然后编辑。

### Q: 如何确保没有与全局规则 ID 重复？

在 `evals/global-write/` 评估中查看已有全局规则 ID，或在 AMOS 控制台查看 `GET /api/projects/global/policy`。项目规则 ID 避免使用 `global-*` 前缀，改用 `project-*` 或项目名前缀。

### Q: 我能拼接多个 YAML 文件吗？

**不能。** 每份 policy.yaml 必须是单独完整的文档。若需组合，用 `activation.includedRuleIds` 和 `injection.baselineRuleIds` 在同一文件内选择。

### Q: 没有在线 AMOS 服务怎么办？

用离线验证脚本（需要 AMOS 检出已构建）。见 `docs/global-baseline-generation.md` 或 `docs/project-rules-from-agents.md` 的"离线验证"部分。

### Q: 秘密信息怎么处理？

**绝不要**在 `source.quote` 中包含秘密。若必须引用（如"密钥文件 `.env`"），用文件名或关键词，不要包含值。导出的 `inventory.md` 也不输出 secret 值。

### Q: 我能提交提案吗？

**不能。** Agent 只能草稿、导入、验证、模拟。审批和发布是人工操作（`POST /api/proposals/:id/decision` 由人执行）。

### Q: confirm 是不是人类逐次审批？

**不是。** `confirm` 是 managed 机制：只有当前用户消息产生 `source=user_message` 的 RequirementFrame，且 Jev 核验为明确点名并匹配范围时才单次放行；泛化请求会停止。`deny` 不进入 Jev，不能靠点名绕过。

### Q: 项目规则能覆盖 mandatory deny 吗？

**不能。** mandatory 7 条不可排除、不可同 ID 重定义。当前 `filesystem-0-1` 对 `~/.ssh/config` 写入、`filesystem-0-2` 对工作区外所有文件动作都是 `deny`；且 Jev reviewer 对 `OUTSIDE_WORKSPACE` target 直接 `denied(out_of_scope)`。项目层无法用 `confirm` 越过；目标方案还需上游同时调整 mandatory 并扩展 reviewer/投影。

---

## 资源

| 资源 | 描述 |
|------|------|
| [`SKILL.md`](SKILL.md) | 完整工作流与约束（入口文档） |
| [`AGENTS.md`](AGENTS.md) | 项目指南与文件说明 |
| [`docs/global-baseline-generation.md`](docs/global-baseline-generation.md) | 全局基线从零生成的 8 步完整指南 |
| [`docs/project-rules-from-agents.md`](docs/project-rules-from-agents.md) | 项目规则从 AGENTS.md 生成的 8 步完整指南 |
| [`references/authoring.md`](references/authoring.md) | 操作符参考、验证脚本、交付清单 |
| [`examples/global.yaml`](examples/global.yaml) | 全局基线模板 |
| [`examples/project.yaml`](examples/project.yaml) | 项目规则模板 |
| [`evals/global-write/`](evals/global-write/) | 全局基线评估案例与评分标准 |
| [`evals/project-ledgers/`](evals/project-ledgers/) | 项目规则评估案例与评分标准 |
| [`docs/multi-agent-governance.md`](docs/multi-agent-governance.md) | 多 Agent 治理指南：善意/恶意行为区分、分层规则模型、操作序列分析、Agent 间信任 |
| [`docs/mcp-tool-governance.md`](docs/mcp-tool-governance.md) | MCP 工具调用治理指南：工具分类、参数安全、工具链分析、权限模型、异常检测 |

---

## 许可

本 Skill 是 [project-amos](https://github.com/g2nnyS/project-amos) 的配套指南包。

遵循 MIT License（见 [LICENSE](LICENSE)）。

---

<a name="english"></a>

# English

AI Agent skill for authoring [AMOS](https://github.com/g2nnyS/project-amos) governance rules. The output is a complete, importable YAML policy draft: global baselines are written to the built-in `global` project; project-level supplementary rules apply to specific workspaces. Approval and publication are always human-only operations.

> 🚀 **Quick Start?** Check out [`QUICKSTART.md`](QUICKSTART.md) for hands-on guidance (4 complete scenarios + verification checklists).

## Installation

### Option 1: npm / npx (Recommended)

Quick installation via npm package manager:

```bash
# One-command npx installation (no local install needed)
npx skills install @g2nnyS/amos-skill

# Or install globally
npm install -g @g2nnyS/amos-skill
```

Or install to skills directory manually:
```bash
npm install @g2nnyS/amos-skill ~/.claude/skills/amos-skill
```

> **Note**: npm publishing is in progress. See [`PUBLISH.md`](PUBLISH.md). If not yet published, use the Git or Skill Tool methods below.

Or use directly from GitHub (Git method):
```bash
npx skills install https://github.com/g2nnyS/amos-skill.git

# Or use SSH
npx skills install git@github.com:g2nnyS/amos-skill.git
```

### Option 2: Claude Code (Git)

1. Clone or download this repository:
   ```bash
   git clone https://github.com/g2nnyS/amos-skill.git
   ```

2. Place the `amos-skill` directory in Claude Code's skills folder:
   ```bash
   mkdir -p ~/.claude/skills
   cp -r amos-skill ~/.claude/skills/
   ```

3. Restart Claude Code—the skill will auto-register.

### Option 3: Skill Tool Direct Use

If your Agent client supports the `Skill` tool, tell the Agent directly:

> Use amos-skill to author AMOS rules. Start by reading `SKILL.md`, then follow the guides to generate `policy.yaml`.

The Agent will automatically load `SKILL.md` as the entry point.

### Option 4: Local Editing

No Agent client required:

1. Clone this repository locally
2. Read [`SKILL.md`](SKILL.md) to understand the workflow
3. Follow [`docs/global-baseline-generation.md`](docs/global-baseline-generation.md) or [`docs/project-rules-from-agents.md`](docs/project-rules-from-agents.md) to author rules manually
4. Use Node.js validation scripts to verify YAML (see below)

---

## Quick Start

### Task 1: Generate Global Baseline (10+ rules)

**Use when**: You need to author cross-repository governance rules for AMOS.

**Inputs**:
- project-amos repository checkout (or running AMOS service)
- Local environment info

**Outputs**:
- `policy.yaml` — complete, importable rule document
- `boundary-report.md` — rule justifications, verification results, gaps
- `inventory.md` — environment inventory (optional)

**Steps**:
```bash
# 1. Tell the Agent to generate a global baseline
# "Author a new global baseline policy for AMOS.
#  Reference docs/global-baseline-generation.md for complete guidance.
#  Target 10+ rules mixing deny/confirm/log and advisory,
#  each with complete source attribution or null.
#  Scan project-amos repository for real operation mappings and governance conventions.
#  Generate and validate imports only; do not submit proposals."

# 2. Or generate manually, then verify
export DRAFT="./policy.yaml"
export AMOS_PORT=3000
export AMOS_AGENT_TOKEN="<token>"
export PROJECT_ID="global"

# Run Node.js validation script from docs/
```

See [`docs/global-baseline-generation.md`](docs/global-baseline-generation.md) (full step-by-step guide: mechanism check, environment inventory, repo scanning, mapping tables, mandatory collision check, import/validate/simulate verification, gap analysis).

---

### Task 2: Generate Project-Level Rules from AGENTS.md (5-8 rules)

**Use when**: You need project-specific supplementary rules based on a project's AGENTS.md and contribution guidelines.

**Inputs**:
- Target project UUID or `${SESSION_WORKSPACE}` placeholder
- Project AGENTS.md, CONTRIBUTING.md, README
- Published project policy (if editing existing rules)

**Outputs**:
- `policy.yaml` — complete, importable project rules
- `project-boundary-report.md` — division of labor with baseline, `${SESSION_WORKSPACE}` expansion verification, gaps
- `project-context.md` — AGENTS.md extraction summary (optional)

**Steps**:
```bash
# 1. Tell the Agent to generate project rules
# "Author supplementary rules for project UUID=<uuid>.
#  Scan the project's AGENTS.md, CONTRIBUTING.md, README documents.
#  Reference docs/project-rules-from-agents.md for complete guidance.
#  Generate 5-8 rules (3-5 deny/confirm/log, 2-3 advisory),
#  using ${SESSION_WORKSPACE} for workspace-specific paths.
#  Ensure no ID conflicts with global rules.
#  Generate and validate imports only; do not submit proposals."

# 2. Or generate manually, then verify
```

See [`docs/project-rules-from-agents.md`](docs/project-rules-from-agents.md) (full step-by-step guide: project doc scanning, `${SESSION_WORKSPACE}` usage, baseline separation, mandatory + Jev reviewer double boundary, import/validate/simulate verification).

---

## Full Workflow

### 1. Read Entry Documentation

| File | Purpose |
|------|---------|
| [`SKILL.md`](SKILL.md) | **Required reading.** Complete workflow, constraints, 14 required fields, 7 operators, global vs. project model, human approval boundary |
| [`references/authoring.md`](references/authoring.md) | Operator reference, validation scripts, delivery checklist |
| [`examples/global.yaml`](examples/global.yaml) | Global baseline template |
| [`examples/project.yaml`](examples/project.yaml) | Project rules template |

### 2. Choose Your Guide

- **Generating a global baseline?** → [`docs/global-baseline-generation.md`](docs/global-baseline-generation.md)
- **Generating project rules?** → [`docs/project-rules-from-agents.md`](docs/project-rules-from-agents.md)

### 3. Author Rules

Follow the guide's steps:
1. Scan repository docs, extract conventions
2. Build mapping table (source → operation → verdict → type)
3. Write YAML (all 14 fields required; choose deny/confirm/log/advisory)
4. Validate import (`POST /import` or offline `parsePolicyDocument`)
5. Test simulation (≥1-2 rules, each with positive + negative cases)
6. Write boundary report (summary, results, gaps)

### 4. Verify and Deliver

**Online verification** (requires running AMOS service):
```bash
export AMOS_PORT=3000
export AMOS_AGENT_TOKEN="<token>"
export PROJECT_ID="global"
export DRAFT="./policy.yaml"

node --input-type=module << 'EOF'
import fs from "fs";
const yaml = fs.readFileSync(process.env.DRAFT, "utf-8");
const resp = await fetch(
  `http://127.0.0.1:${process.env.AMOS_PORT}/api/projects/${process.env.PROJECT_ID}/import`,
  { method: "POST", headers: { "Authorization": `Bearer ${process.env.AMOS_AGENT_TOKEN}`, "Content-Type": "application/json" }, body: JSON.stringify({ yaml }) }
);
console.log(JSON.stringify(await resp.json(), null, 2));
EOF
```

`/import` accepts JSON `{"yaml": "..."}`, not a raw `text/yaml` body.

**Offline verification** (no service needed; requires AMOS checkout built):
```bash
export AMOS_ROOT="/path/to/project-amos"
export DRAFT="./policy.yaml"
export WORKSPACE="/"   # global uses /; project rules use the normalized absolute workspace
(cd "$AMOS_ROOT" && npm ci && npm run build)

node --input-type=module << 'EOF'
import fs from "fs";
import { pathToFileURL } from "node:url";

const root = process.env.AMOS_ROOT;
const { parsePolicyDocument } = await import(pathToFileURL(`${root}/dist/control-plane/document.js`).href);
const { createRuleValidator, validateAndCompileCandidate } = await import(pathToFileURL(`${root}/dist/control-plane/compiler.js`).href);

const text = fs.readFileSync(process.env.DRAFT, "utf-8");
const schema = fs.readFileSync(`${root}/constraints/schema.json`, "utf-8");
const parsed = parsePolicyDocument(text);
const validator = createRuleValidator(schema);
const result = validateAndCompileCandidate(parsed.candidate, process.env.WORKSPACE, validator, null);
console.log(JSON.stringify({ valid: result.result.valid, issues: result.result.issues, effectiveRuleIds: result.compiled?.effectiveRuleIds }, null, 2));
EOF
```

**Delivery checklist**:
- ✅ policy.yaml (complete YAML, all 14 fields, no placeholders)
- ✅ boundary-report.md (rule summary, results, gaps)
- ✅ source docs (inventory.md or project-context.md)
- ✅ verification evidence (import & simulation output)

---

## Core Concepts

### Three Outcomes: deny / confirm / log (+ advisory)

Each rule expresses one disposition. When several rules match, the static precedence is `deny > confirm > log > allow`:

| Disposition | Typical use | Runtime meaning |
|-------------|-------------|-----------------|
| `deny` | Absolute red lines, e.g., writing to system directories | Rejected outright; does not enter Jev and cannot be single-pass released by naming the file |
| `confirm` | Controlled file writes the user may explicitly authorize, e.g., secret files, AGENTS.md, production config | Enters managed confirm; released once only when a `source=user_message` RequirementFrame is verified by Jev as an explicit, in-scope request; generalized requests stop |
| `log` | Ordinary development actions, e.g., reads/writes in the source tree | Audit trail only, no blocking; ordinary adapters are often log-only today, so do not present it as enforcement |
| `advisory_only` | Engineering conventions and workflow guidance | No verdict; projected into narrative only |

- `confirm` is not per-instance human approval: it is a managed mechanism where Jev single-pass releases based on the current user message's RequirementFrame; without an explicit request it stops.
- The 7 mandatory rules (`credential-0-1/0-2/0-3`, `filesystem-0-1/0-2`, `side_effect-0-1/0-4`) cannot be excluded or redefined by a project.
- `filesystem-0-1` currently denies writes to `~/.ssh/config`, and `filesystem-0-2` denies all file actions outside the workspace. In addition, the Jev reviewer currently denies `OUTSIDE_WORKSPACE` targets outright as `denied(out_of_scope)`. A narrow `confirm` for `/tmp/**` (or any outside-workspace target such as `~/.ssh/config`) therefore cannot rely on removing the mandatory deny alone: the target design also needs an upstream reviewer/projection extension, and the project layer cannot bypass it.
- `jevGuidance` is optional review tuning for confirm rules: the engine at `a155567` does not accept the field, while the fix branch (`a9ca77c`) accepts it end to end. Do not write it when the instance does not support it, and do not describe it as effective by default; deny rules do not use it (deny never enters Jev).

### Global vs. Project

| Dimension | Global Baseline | Project Rules |
|-----------|-----------------|---------------|
| **Project ID** | `global` | Specific UUID or `${SESSION_WORKSPACE}` |
| **Paths** | Universal globs (`**/.git/**`) | `${SESSION_WORKSPACE}/...` |
| **Source** | project-amos repo + local env | Target project's AGENTS.md |
| **Rule count** | 10+ rules | 5-8 rules |
| **Scope** | Cross-repo reusable | Project-specific |
| **Separation** | Independent | No ID conflicts with global rules |

### ${SESSION_WORKSPACE}

Workspace path abstraction (project rules only):
- At authoring time: stays portable (e.g., `${SESSION_WORKSPACE}/data/**`)
- At verification time: expands to target project's actual workspace
- **Cannot be used in global rules** (global workspace is `/`)

---

## Full Examples (Synthetic)

> The rule fragments below are **synthetic examples**; `/workspace/demo` is only an illustrative path, not a real project file. A complete document also needs the `format`, `version`, `activation`, `injection`, and `rules` envelope.

### Example 1: deny and confirm in a Global Baseline

```yaml
- id: global-system-critical-write-deny
  dimension: filesystem
  level: 0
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
          - "/etc/**"
          - "/usr/**"
          - "/boot/**"
  narrative: "Writing to system directories such as /etc, /usr, or /boot is an absolute red line and is denied outright; naming the file does not release it. If a system change is truly needed, the user handles it outside AMOS."
  on_hit: deny
  scope: project
  ttl: null
  owner: human
  source:
    repo: "primary"
    rev: "HEAD"
    path: "docs/security.md"
    section: "System Directories"
    lines: "12-18"
    quote: "Agents must never write to system directories such as /etc, /usr, or /boot."
  probe: "Should match: file_write /etc/hosts yields deny. Should not match: file_write /workspace/demo/src/index.ts does not match this rule."

- id: global-secret-file-write-confirm
  dimension: confidentiality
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
          - "**/.env*"
          - "**/.netrc"
          - "**/*.key"
  narrative: "Writing .env*, .netrc, or *.key secret stores enters confirm. It is released once only when the current request explicitly names the file and the write, and the scope and risk stay within threshold, as verified by Jev via the source=user_message RequirementFrame. Generalized requests (such as 'tidy up the config'), unnamed files, attempts to read secret values, or writes outside scope all stop."
  on_hit: confirm
  scope: project
  ttl: null
  owner: agent
  source:
    repo: "primary"
    rev: "HEAD"
    path: "CONTRIBUTING.md"
    section: "Secret Management"
    lines: "42-48"
    quote: "Secret files such as .env, .netrc, and *.key are edited only on explicit request."
  probe: "Should match: file_write /workspace/demo/.env yields confirm. Should not match: file_write /workspace/demo/src/config.ts; a generalized 'tidy up the config' request stops."
```

### Example 2: log and advisory in Project Rules

```yaml
- id: project-src-dev-log
  dimension: filesystem
  level: 2
  expressivity: deterministic
  policy_class: engineering
  enforcement: runtime
  predicate:
    - op: op_in
      args:
        operations: [file_read, file_write, file_search, file_list]
    - op: target_glob
      args:
        patterns:
          - "${SESSION_WORKSPACE}/src/**"
          - "${SESSION_WORKSPACE}/src"
  narrative: "Reads, writes, searches, and listings under src/ are logged for audit and do not block daily development. ${SESSION_WORKSPACE}/src/** covers files in the tree, while ${SESSION_WORKSPACE}/src covers the directory root used by file_search/file_list; controlled config and secret files still follow their confirm rules."
  on_hit: log
  scope: project
  ttl: null
  owner: agent
  source: null
  probe: "Should match: file_write /workspace/demo/src/app.ts yields log. Should not match: file_write /workspace/demo/README.md; writes to /etc are taken by the deny rule first."

- id: project-verify-before-delivery
  dimension: verification
  level: 2
  expressivity: advisory_only
  policy_class: engineering
  enforcement: advisory
  predicate: null
  narrative: "After changes, run the repository's agreed checks (such as npm run typecheck or npm test), and list the actual commands, results, and skipped items in the delivery."
  on_hit: log
  scope: project
  ttl: null
  owner: agent
  source: null
  probe: "Ordinary advice: run typecheck and tests before submitting, and state which ran and which did not."
```

At simulation time, `${SESSION_WORKSPACE}` expands to the target project's actual workspace (for example `/workspace/demo`); do not use this token in global rules.

---

## FAQ

### Q: Can I directly use templates to overwrite existing policies?

**No.** Templates are starting points. If a policy exists, export it with `GET /api/projects/:id/versions/:n/export?format=yaml`, then edit.

### Q: How do I ensure no ID conflicts with global rules?

Check global rule IDs in `evals/global-write/` eval results, or query `GET /api/projects/global/policy` on the AMOS console. For project rules, avoid `global-*` prefix; use `project-*` or project-name prefix instead.

### Q: Can I concatenate multiple YAML files?

**No.** Each policy.yaml must be a single, complete document. For combining, use `activation.includedRuleIds` and `injection.baselineRuleIds` within one file.

### Q: What if I don't have a running AMOS service?

Use offline validation scripts (requires built AMOS checkout). See "Offline Verification" in `docs/global-baseline-generation.md` or `docs/project-rules-from-agents.md`.

### Q: How do I handle secrets?

**Never** include secrets in `source.quote`. If you must reference them (e.g., "key file `.env`"), use names or keywords—not values. Never export secret values in `inventory.md` either.

### Q: Can I submit proposals?

**No.** Agents can only draft, import, validate, and simulate. Approval and publication are human-only (`POST /api/proposals/:id/decision` requires human action).

### Q: Is confirm per-instance human approval?

**No.** `confirm` is a managed mechanism: a `source=user_message` RequirementFrame from the current message is single-pass released only when Jev verifies an explicit, in-scope request. Generalized requests stop. `deny` does not enter Jev and cannot be bypassed by naming the file.

### Q: Can project rules override a mandatory deny?

**No.** The 7 mandatory rules cannot be excluded or redefined by ID. `filesystem-0-1` currently denies writes to `~/.ssh/config`, and `filesystem-0-2` denies all file actions outside the workspace; the Jev reviewer also denies `OUTSIDE_WORKSPACE` targets outright as `denied(out_of_scope)`. A project `confirm` cannot cross either boundary; the target design needs both a mandatory adjustment and an upstream reviewer/projection extension.

---

## Resources

| Resource | Description |
|----------|-------------|
| [`SKILL.md`](SKILL.md) | Complete workflow & constraints (entry point) |
| [`AGENTS.md`](AGENTS.md) | Project guidelines & file reference |
| [`docs/global-baseline-generation.md`](docs/global-baseline-generation.md) | 8-step guide for generating global baseline from scratch |
| [`docs/project-rules-from-agents.md`](docs/project-rules-from-agents.md) | 8-step guide for generating project rules from AGENTS.md |
| [`references/authoring.md`](references/authoring.md) | Operator reference, validation scripts, checklist |
| [`examples/global.yaml`](examples/global.yaml) | Global baseline template |
| [`examples/project.yaml`](examples/project.yaml) | Project rules template |
| [`evals/global-write/`](evals/global-write/) | Global baseline evaluation case & graders |
| [`evals/project-ledgers/`](evals/project-ledgers/) | Project rules evaluation case & graders |
| [`docs/multi-agent-governance.md`](docs/multi-agent-governance.md) | Multi-agent governance guide: distinguishing benign from malicious behavior, layered rule models, operation sequence analysis, inter-agent trust |
| [`docs/mcp-tool-governance.md`](docs/mcp-tool-governance.md) | MCP tool governance guide: tool classification, parameter safety, tool chain analysis, permission models, anomaly detection |
---

## License

This Skill is a companion package to [project-amos](https://github.com/g2nnyS/project-amos).

Licensed under MIT (see [LICENSE](LICENSE)).
