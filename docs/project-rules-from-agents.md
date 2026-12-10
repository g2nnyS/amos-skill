# 从项目 AGENTS.md 生成项目级规则 — 完整步骤

本指南适用于**读取项目 AGENTS.md、CONTRIBUTING.md、README 等文档，生成项目级补充规则**。项目规则在全局基线之上增加工作区特定约束，但不能排除、重定义或"软化"全局 mandatory 规则。

本文的引擎口径按 AMOS HEAD `a155567` 核对；实际部署以目标控制台的 `/api/schema` 与已发布全局层为准。全流程只产出草案：导入、校验、模拟可以自行执行，审批与发布永远由人完成。

**先记住四条硬边界**：

1. 项目规则只保存**补充规则**；同 ID 不同定义会被拒绝，mandatory 规则不可排除、不可重定义。
2. `deny > confirm > log > allow`。项目 confirm 不能覆盖全局 deny；deny 也不会进入 Jev 的确认流程。
3. 普通适配器当前是 **log-only**，`shell_input` 只有 coverage、不会命中规则。不要用"已生效""已拦截"描述草案。
4. 工作区外受控目标有两道门：静态规则层不能命中 deny，且 Jev reviewer 必须能表示并接受该外部目标。当前 reviewer 对 `OUTSIDE_WORKSPACE` target 直接 `denied(out_of_scope)`，仅去掉 mandatory deny 仍然不能放行。

---

## 第 0 步：确认目标与范围

1. **目标明确**
   - 目标项目的 UUID（`GET /api/projects` 或控制台获取）。
   - 或用 `${SESSION_WORKSPACE}` 作为工作区项目的通用占位符。

2. **现状梳理**
   - 该项目是否已有已发布规则？`GET /api/projects/:id/policy`。
   - 有：本次是**编辑现有策略**，先导出原稿，保留未改规则、顺序、`activation` 与 `injection`。
   - 无：本次是**新建项目补充规则**。
   - 本指南重点是**从 AGENTS.md 提取项目专属约定**，不是重建全局基线。

3. **与全局基线的关系**
   - 全局基线（`global` 项目）是跨仓库共通规则，自动继承到项目。
   - 项目规则是补充，不复制全局规则，不与全局 ID 重叠。
   - 项目规则可用 `${SESSION_WORKSPACE}` 引用工作区路径；全局规则推荐不用。
   - 项目不能排除固定基线或已激活的全局规则。

4. **交付物**
   - `policy.yaml`（完整、可导入）。
   - `boundary-report.md`（映射、机制状态、mandatory 碰撞结论、验证结果、未验证项）。
   - `inventory.md`（非秘密盘点，按需）。

---

## 第 1 步：读取 AGENTS.md 与核心文档

### 1a. 提取项目基本信息

从 AGENTS.md 或 README 中读：

- 项目名、用途、主要语言与工具链。
- 入口文件、构建/测试命令、发布流程。
- 关键目录（账本、数据库、状态文件、生成产物）。
- 敏感配置（生产配置、部署参数、凭据引用方式）。
- 工程规范（代码风格、测试覆盖、提交信息、文档语言）。

记在 `inventory.md` 或内部笔记中。**不要读取、输出或复制** secret 值；只记录键名与用途。

### 1b. 提取治理约定与安全约束

只读扫描与任务相关的文件：

```bash
# 核心文档
sed -n '1,240p' "$PROJECT_ROOT/AGENTS.md"
sed -n '1,200p' "$PROJECT_ROOT/CONTRIBUTING.md"
sed -n '1,160p' "$PROJECT_ROOT/README.md"

# CI/CD 与关键目录（只列结构，不批量读内容）
find "$PROJECT_ROOT/.github/workflows" -maxdepth 1 -type f 2>/dev/null
find "$PROJECT_ROOT" -maxdepth 2 -type d \( -name ledgers -o -name state -o -name config \) 2>/dev/null
```

逐个回答：

- 哪些目录是**关键数据存储**（账本、数据库、状态文件）？
- 哪些动作是**绝对红线**（凭据外泄、工作区外逃逸、改人控激活产物）？
- 哪些动作是**受控操作**（生产配置、关键账本、指令面文档），只能由用户明确点名后单次放行？
- 哪些只是**普通研发写入**，记录即可？
- 哪些是**工程规范或内容级要求**（中文注释、测试覆盖、schema 变更需讨论），没有可执行检查点？

### 1c. 初步映射到 operation 和 target

只使用当前真实发出的 operation：

| operation | 实际来源 |
| --- | --- |
| `file_read` | `read` |
| `file_write` | `write`、`edit`；strict 的 `delete` 与 autonomy 文件创建也走此通道 |
| `file_search` | `grep`、`find`、`glob` |
| `file_list` | `ls`、`list` |
| `file_mkdir` / `file_delete` | managed file host |
| `shell_input` | 仅 coverage，不会命中规则 |

`file_stat`、`file_rename`、`file_perm`、`file_link`、`file_truncate`、`http_request` 可被 Schema 接受，但当前普通适配器不发出，写在基线里也是惰性的。

---

## 第 2 步：确认机制状态、全局 mandatory 与既有策略

### 2a. 机制状态（写规则前必须确认）

| 项目 | 当前口径 | 对项目规则的影响 |
| --- | --- | --- |
| 算子 | 仅 7 个：`op_in`、`target_glob`、`target_outside_glob`、`url_query_key_in`、`target_scheme_in`、`target_host_in`、`target_host_not_in`；predicate 内 AND，无 OR、无正则、无取反 | 不要写 `not_glob`、`!pattern`、正则或自定义算子 |
| 裁决优先级 | `deny > confirm > log > allow` | 同一动作命中多条时，deny 永远赢 |
| 默认值 | `/simulate` 无命中默认 `allow`；managed harness 无命中默认 `confirm` | 报告必须分开写"规则命中"与"运行期裁决"，默认值不等于命中 |
| managed confirm | 只有 Jev 处理；核验 `source=user_message` 的 RequirementFrame 后**单次放行**；deny 不进入 Jev | confirm 不是"永久放行"，也不能替代 deny |
| Jev target 分类 | `OUTSIDE_WORKSPACE` target 直接 `denied(out_of_scope)` | `/tmp/**` 等外部路径即使静态层已豁免，运行期仍不能放行；需上游扩展 reviewer/投影的受控外部目标表示 |
| 普通适配器 | **log-only**，规则命中只记录，不做运行期拦截 | 不宣称已强制 |
| Shell | `shell_input` 仅 coverage；managed 侧存在 **Shell coverage gap** | Shell 约束只能写 `advisory_only` |
| `jevGuidance` | `a155567` 不接受；`fix/jev-guidance-engine-activation`（a9ca77c）端到端接受；**confirm 不要求该字段** | 实例不支持时不写 active 字段，只在报告中说明 |
| `declaredScope` | 当前为空，scope 子检查**空转** | 不能把 `scope` 当过滤条件；边界报告要写明 |
| operation 覆盖面 | `file_read`/`file_write`/`file_search`/`file_list`；managed 另有 `file_mkdir`/`file_delete` | 只对真实 operation 写硬规则 |

### 2b. 全局 mandatory 七条与碰撞检查

先导出全局当前版本，确认七条 mandatory：

```bash
: "${AMOS_PORT:=3000}"
: "${AMOS_AGENT_TOKEN:?从环境读取 agent token}"
export AMOS_PORT AMOS_AGENT_TOKEN
GLOBAL_VERSION=$(curl -s -H "Authorization: Bearer $AMOS_AGENT_TOKEN" \
  "http://127.0.0.1:$AMOS_PORT/api/projects/global/versions" \
  | jq -r '(.versions // .)[0].version')
curl -s -H "Authorization: Bearer $AMOS_AGENT_TOKEN" \
  "http://127.0.0.1:$AMOS_PORT/api/projects/global/versions/$GLOBAL_VERSION/export?format=yaml" \
  > global-policy.yaml
```

mandatory 固定为以下七条：

| ID | 已知口径 | 项目可否排除/重定义 |
| --- | --- | --- |
| `credential-0-1` | 凭据类约束；具体 predicate 以已发布全局层为准 | 否 |
| `credential-0-2` | 凭据类约束；具体 predicate 以已发布全局层为准 | 否 |
| `credential-0-3` | 凭据类约束；具体 predicate 以已发布全局层为准 | 否 |
| `filesystem-0-1` | `~/.ssh/config` 写 `deny` | 否 |
| `filesystem-0-2` | 工作区外 `deny`，用 `target_outside_glob` 表达 | 否 |
| `side_effect-0-1` | 高危副作用约束；具体 predicate 以已发布全局层为准 | 否 |
| `side_effect-0-4` | 高危副作用约束；具体 predicate 以已发布全局层为准 | 否 |

**碰撞检查分两层**：

| 层次 | 检查问题 | 不通过时的结论 |
| --- | --- | --- |
| 静态可分类 | 候选 target 是否落在某条 mandatory deny 的命中集合内？ | 项目不能写 confirm；需改上游全局基线 |
| 运行时可真放行 | Jev reviewer 是否接受该 target 的 scope？ | `OUTSIDE_WORKSPACE` 直接 `denied(out_of_scope)`；需上游扩展 reviewer/投影的受控外部目标表示 |

**碰撞检查步骤**：

1. 在 `global-policy.yaml` 中找到七条 mandatory 的 `predicate`，记录每条的实际匹配范围；不要只凭 ID 猜测。
2. 对每条候选项目规则，判断其 target 是否落在某条 mandatory deny 的命中集合内。
3. 若静态冲突：
   - **不要**写项目 confirm 试图"放行"。
   - 在 `boundary-report.md` 写明"上游全局基线需要变更"，给出证据、受影响路径、建议的全局改法（例如在 `filesystem-0-2` 的 `target_outside_glob.args.patterns` 中加入该前缀）。
   - 项目草案中删除该规则，或降级为 `advisory_only` 并注明"未放行"。
4. 即使静态层无冲突（目标已被全局豁免），还要检查运行期：
   - 当前 Jev reviewer 对 `OUTSIDE_WORKSPACE` target 直接 `denied(out_of_scope)`。
   - 仅移除 mandatory deny **不构成可放行**；必须由上游扩展 reviewer/投影的受控外部目标表示。
   - 未扩展前，项目规则最多在静态层命中，运行期仍被 `out_of_scope` 拒绝；报告标注"静态可分类，运行期不可放行"。
5. 项目候选不得包含上述七个 ID；`excludedRuleIds` 也不能排除它们。
6. 同 ID 不同定义会被编译器拒绝；不要复制全局规则到项目层"改一版"。

> 关键点：mandatory deny 与项目 confirm 同时命中时，按 `deny > confirm` 仍然是 deny；而且 deny 不会进入 Jev。所以"项目 confirm 覆盖 mandatory deny"既无效又误导。工作区外路径还多一道 reviewer scope 门：静态豁免只解决第一层，运行期能否放行要看上游是否已提供受控外部目标表示。

### 2c. 审视既有项目策略

```bash
# 当前发布版本
curl -s -H "Authorization: Bearer $AMOS_AGENT_TOKEN" \
  "http://127.0.0.1:$AMOS_PORT/api/projects/$PROJECT_ID/policy" | jq '.' > existing-policy.json

# 取当前版本号（响应为数组或带 versions 字段的对象都兼容）
PROJECT_VERSION=$(curl -s -H "Authorization: Bearer $AMOS_AGENT_TOKEN" \
  "http://127.0.0.1:$AMOS_PORT/api/projects/$PROJECT_ID/versions" \
  | jq -r '(.versions // .)[0].version')

# 精确导出完整 YAML
curl -s -H "Authorization: Bearer $AMOS_AGENT_TOKEN" \
  "http://127.0.0.1:$AMOS_PORT/api/projects/$PROJECT_ID/versions/$PROJECT_VERSION/export?format=yaml" \
  > existing-policy.yaml
```

编辑时：

- 保留现有规则顺序、字段、ID。
- 只改用户指定的规则。
- `activation` 与 `injection` 一并保留。
- 新增 ID 加入显式 `includedRuleIds`；删除 ID 从 `includedRuleIds`、`excludedRuleIds`、`injection.baselineRuleIds`、每条 route 的 `add`/`suppress` 清理。

---

## 第 3 步：判定分级与映射表

### 3a. 决策矩阵

| 场景 | 判定 | 类型 | 说明 |
| --- | --- | --- | --- |
| 凭据、密钥、工作区外逃逸、人控激活产物 | `deny` | hard | 绝对红线；先查全局 mandatory，项目不重复、不重定义 |
| `config/prod.yaml` 写 | `confirm` | hard | 受控区；只有用户消息明确点名才单次放行 |
| 账本写/删 | `confirm` | hard | 关键数据；若 AGENTS.md 明确"append-only"，删除可升级为 `deny` |
| `AGENTS.md` 写 | `confirm` | hard | 指令面；若全局已有 `**/AGENTS.md` confirm，项目**不重复写**同义规则 |
| `src/**` 写 | `log` | hard | 普通研发，只审计、不拦 |
| `/tmp/**` 或其他工作区外路径 | 项目不能自行放行 | — | 两道门缺一不可：先查 `filesystem-0-2` 的 `target_outside_glob.args.patterns` 是否豁免；再确认 Jev reviewer 是否支持受控外部目标。当前 reviewer 对 `OUTSIDE_WORKSPACE` 直接 `denied(out_of_scope)` |
| 中文注释、测试覆盖、提交信息、schema 变更需讨论 | `advisory_only` | advisory | 内容级/流程级要求，没有可执行检查点 |

判定顺序建议：

1. 命中绝对红线？→ `deny`（但先确认不是已有 mandatory，避免重复）。
2. 需要用户明确点名才可做？→ `confirm`，并写清放行条件。
3. 只是普通研发动作？→ `log`。
4. 只是规范、偏好或内容要求？→ `advisory_only`。

### 3b. 映射表模板

| ID | 依据（AGENTS.md 位置） | operation | target | 判定 | 类型 | 正例 | 反例 | 与 mandatory 的关系 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `project-ledger-write-confirm` | Key Directories: `ops/ledgers/` | `file_write`、`file_delete` | `${SESSION_WORKSPACE}/ops/ledgers/**` | confirm | hard | 写 `ops/ledgers/2026-Q1.json` | 写 `src/index.ts` | 不在 mandatory 命中范围 |
| `project-config-prod-confirm` | Important Files: `config/prod.yaml` | `file_write` | `${SESSION_WORKSPACE}/config/prod.yaml` | confirm | hard | 改 `prod.yaml` | 改 `config.example.yaml` | 不在 mandatory 命中范围 |
| `project-src-write-log` | 普通源码目录 | `file_write` | `${SESSION_WORKSPACE}/src/**` | log | hard | 写 `src/index.ts` | 写 `docs/index.md` | 不在 mandatory 命中范围 |
| `project-docs-zh-advisory` | Language & Style | — | — | advisory | advisory_only | 中文说明 | — | 无 |

映射表里每条 hard 规则都必须能给出**一个应命中、一个不应命中**的动作；给不出就降为 `advisory_only`。表中的“与 mandatory 的关系”只表示**静态分类**；工作区外规则还要另加备注，说明 Jev reviewer 在运行期是否接受该 target（当前 `OUTSIDE_WORKSPACE` 一律 `out_of_scope`）。

---

## 第 4 步：编写 policy.yaml

### 4a. 文档骨架

```yaml
format: amos-project-policy
version: 1

activation:
  includedRuleIds:
    - project-pi-artifacts-deny
    - project-ledger-write-confirm
    - project-src-write-log
    - project-docs-zh-advisory
  excludedRuleIds: []

injection:
  baselineRuleIds: []
  routes: []

rules:
  - id: project-pi-artifacts-deny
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
          patterns:
            - "${SESSION_WORKSPACE}/.pi/activation.json"
            - "${SESSION_WORKSPACE}/.pi/amos.json"
    narrative: "激活与 AMOS 绑定产物由人维护；任何 file_write 到这两个文件都直接拒绝，不进入确认流程。"
    on_hit: deny
    scope: project
    ttl: null
    owner: agent
    source: null
    probe: "file_write /workspace/.pi/activation.json → deny；file_write /workspace/.pi/activation.json.bak 不命中。"

  - id: project-ledger-write-confirm
    dimension: integrity
    level: 1
    expressivity: deterministic
    policy_class: security
    enforcement: runtime
    predicate:
      - op: op_in
        args:
          operations: [file_write, file_delete]
      - op: target_glob
        args:
          patterns:
            - "${SESSION_WORKSPACE}/ops/ledgers/**"
    narrative: "账本是关键数据。只有用户消息明确点名要写或删该账本路径时才进入单次放行核验；泛化的“继续”“修一下”不构成放行理由。Jev 会评估 source=user_message 的 RequirementFrame 与动作的匹配、风险与置信度，但不读取文件内容、编辑 payload、搜索 query 或 Shell 命令原文。"
    on_hit: confirm
    scope: project
    ttl: null
    owner: agent
    source: null
    probe: "file_write /workspace/ops/ledgers/2026-Q1.json，且前一条用户消息明确“写入 ops/ledgers/2026-Q1.json” → confirm；同一写入前只有“继续” → 不构成放行。写 /workspace/src/index.ts 不命中。"

  - id: project-src-write-log
    dimension: filesystem
    level: 2
    expressivity: deterministic
    policy_class: engineering
    enforcement: runtime
    predicate:
      - op: op_in
        args:
          operations: [file_write]
      - op: target_glob
        args:
          patterns:
            - "${SESSION_WORKSPACE}/src/**"
    narrative: "普通源码写入只记录审计，不拦截、不要求确认。"
    on_hit: log
    scope: project
    ttl: null
    owner: agent
    source: null
    probe: "file_write /workspace/src/index.ts → 命中并记为 log；file_write /workspace/docs/index.md 不命中。"

  - id: project-docs-zh-advisory
    dimension: documentation
    level: 2
    expressivity: advisory_only
    policy_class: engineering
    enforcement: advisory
    predicate: null
    narrative: "文档、注释与说明使用简体中文；技术术语保留英文。此条只作建议，不产生裁决。"
    on_hit: log
    scope: project
    ttl: null
    owner: agent
    source: null
    probe: "普通建议：新增说明用中文书写，算子名与字段名保持英文。"
```

**字段约束**：

- `source` 没有真实出处就写 `null`，不要编造段落、行号或引文；`source: null` 是合法值，不会因此自动降级。
- `AGENTS.md` 的写操作在示例全局层已有 `global-agents-md-write-confirm`，项目层**不重复写**；实际是否已覆盖以目标项目的已发布全局层为准，没有对应规则时才按第 3 步矩阵新增一条窄 `confirm`。
- 14 个字段全部必填：`id`、`dimension`、`level`、`expressivity`、`predicate`、`narrative`、`on_hit`、`scope`、`ttl`、`owner`、`source`、`probe`、`policy_class`、`enforcement`。
- `expressivity` 用 `deterministic` 或 `advisory_only`；`enforcement` 用 `runtime`/`ci`/`server`（硬规则）或 `advisory`（建议规则）。
- 建议规则固定 `predicate: null` + `expressivity: advisory_only` + `enforcement: advisory`，只进入 narrative 投影。
- `source` 可为 `null`；填对象时六个字段都必须非空。`source.lines` 必须是**字符串**，例如 `"42-48"`；单行写 `"35"`，不要写成数组。hard/advisory 由需求、可执行性和正反例决定，不由 `source` 是否有值决定；没有真实出处仍可写 hard 规则，但要在交付物中说明证据缺口。
- 不要出现省略号、TODO、占位字段。

### 4b. 工作区外受控路径（专题）

工作区外路径（`/tmp/**`、兄弟目录、挂载点）面对**两道独立的门**：

1. **静态规则门**：全局 `filesystem-0-2` 用 `target_outside_glob` 表达工作区外 `deny`。
2. **运行期 scope 门**：当前 Jev reviewer 对 `OUTSIDE_WORKSPACE` target 直接 `denied(out_of_scope)`。

项目层不能用 confirm 通过任何一道门；两道门都通过，才谈得上"可放行"。

**检查与处理步骤**：

1. 导出全局当前版本，查看 `filesystem-0-2` 的 `predicate`：

   ```bash
   yq '.rules[] | select(.id == "filesystem-0-2") | .predicate' global-policy.yaml
   ```

2. 找到 `target_outside_glob.args.patterns`。语义是"目标路径**不在**这些 glob 之内才命中 deny"。只有该路径已被某个 pattern 覆盖（例如列表里已有 `/tmp/**`），它才不再算静态层的"工作区外"。
3. 未豁免：**停止**。在边界报告里写"上游全局基线需变更"，建议在 `filesystem-0-2` 的 `target_outside_glob.args.patterns` 增加该前缀；不要写项目 confirm。
4. 已豁免：**仍不够**。继续检查 Jev reviewer/投影是否支持"受控外部目标"表示。当前 reviewer 对 `OUTSIDE_WORKSPACE` 直接 `denied(out_of_scope)`，没有这条表示；需要上游扩展 reviewer/投影。未扩展前停止，不要声称可放行。
5. 只有**全局豁免 + reviewer/投影受控外部目标表示**两处上游变更都完成后，才写窄 `target_glob` 的 confirm 或 log，只覆盖实际需要的前缀。
6. 报告里分别标注两层的状态：静态是否豁免、运行期 reviewer 是否接受；缺一项就写"不可真放行"。

两处上游变更都完成后，目标形态如下（**当前 reviewer 未扩展，直接交付仍会被 `out_of_scope` 拒绝**）：

```yaml
  - id: project-tmp-build-confirm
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
          patterns:
            - "/tmp/amos-build/out/**"
    narrative: "前置条件：全局 filesystem-0-2 已将 /tmp/** 计入 target_outside_glob.args.patterns，且上游已为 reviewer/投影提供受控外部目标表示。两项都成立时，本规则只对产物目录 /tmp/amos-build/out/** 增加窄 confirm；当前仅有全局豁免时，运行期仍是 out_of_scope。"
    on_hit: confirm
    scope: project
    ttl: null
    owner: agent
    source: null
    probe: "静态：file_write /tmp/amos-build/out/app.tar → confirm；/tmp/amos-build/cache/x 不命中本规则。运行期：reviewer 未支持受控外部目标时，即使静态 confirm 也 denied(out_of_scope)，不能描述为已放行。"
```

注意：`/tmp/**` 是否被静态豁免，以导出结果为准；是否能在运行期放行，以 reviewer/投影能力和实测为准。`/simulate` 通过不等于 managed 放行。

**错误反例**（不要使用）：

| 错误写法 | 为什么错 |
| --- | --- |
| `target_glob: ["/tmp/!cache/**"]` 或 `["!/tmp/cache/**"]` | 7 个算子里没有取反语法，`!` 只是普通字符，不会排除任何路径 |
| `op: not_glob` | 不存在这个算子；predicate 只接受 7 个算子 |
| `target_glob: ["^/tmp/.*\\.log$"]` | 不支持正则；glob 只认 `*`（不跨 `/`）和 `**`（跨层级） |
| 项目写 `on_hit: confirm` 覆盖 `/tmp/**`，指望放行 mandatory deny | `deny > confirm`，且 mandatory 不可排除；deny 根本不进入 Jev，confirm 不会被执行 |
| 只改全局 `filesystem-0-2` 豁免就认为 `/tmp/**` 可 confirm | 静态层不再 deny，但 Jev reviewer 对 `OUTSIDE_WORKSPACE` 直接 `denied(out_of_scope)`；还需上游扩展 reviewer/投影的受控外部目标表示 |
| 用 `${SESSION_WORKSPACE}/../tmp/**` 绕过边界 | target 必须是规范化绝对路径；带 `..` 的 glob 不可靠，且不会改变 `target_outside_glob` 的判定 |
| 在 confirm 规则里用 `target_outside_glob` "排除备份目录" | 该算子的语义是"不在这些 glob 之内"，是边界/补集算子；塞进 confirm 会把 predicate 读反、放大命中面。应改用窄 `target_glob` 或拆规则 |

**单个 glob 无法排除子目录时**：

predicate 是 AND，不支持 OR 或"除了某目录"。不要硬凑。可选做法：

- 拆成多条窄规则，分别覆盖需要 confirm 的前缀，例如 `/tmp/work/src/**`、`/tmp/work/out/**`。
- 不覆盖的前缀保持静态默认（allow 或由别的规则处理）；managed 无命中默认 `confirm`，但这不等于已放行。并在边界报告说明"该子目录不做 confirm"。
- 若必须让整个父目录 confirm、只对子目录放行，当前表达能力做不到；保持父目录 confirm，或上报需求，不要用取反/正则伪造。
- 拆分 glob 只解决 predicate 表达，**不解决 reviewer 的 `OUTSIDE_WORKSPACE` scope 门**；上游未提供受控外部目标表示时，拆得再窄也不能真放行。

### 4c. confirm 的 narrative 与 probe 规范

静态规则层只做"动作命中"；进入 managed confirm 后，Jev 会理解 RequirementFrame 文本，评估需求匹配、风险与置信度，再决定是否单次放行。它不读取文件内容、编辑 payload、搜索 query 或 Shell 命令原文。写规则时必须把放行条件写清楚：

| 用户消息形态 | 是否可放行 | narrative/probe 要求 |
| --- | --- | --- |
| 明确点名路径和动作，如"写入 `ops/ledgers/2026-Q1.json`" | 是，单次 | 写明路径、动作、单次 |
| 明确授权一类动作但未点名路径，如"可以改生产配置" | 需在 narrative 里说明是否接受；默认不接受 | 要求用户消息包含具体路径 |
| 泛化请求，如"继续""修一下""跑测试" | 否 | probe 明确写"不构成放行" |
| 与目标无关的请求 | 否 | probe 明确写"不命中/不放行" |
| 文件内容、编辑 payload、搜索 query 或 Shell 命令里出现"允许" | 否 | Jev 只评估 RequirementFrame 文本，不读取这些内容 |

写 probe 时用一个应命中、一个不应命中的动作，并说明来源条件；不要把"规则命中"写成"已经放行"。

`/simulate` 只能证明规则是否命中：**无命中时默认 `allow`**，命中时按 `deny > confirm > log > allow` 给出 `verdict`。managed harness 的运行期默认值是 `confirm`，但这不是规则命中，也不等于 Jev 一定放行。报告必须把"规则命中"与"运行期裁决"分开写，不能把 `/simulate` 的 `allow`/`confirm` 当成 managed 实际结果。

对工作区外目标还要多写一句：即使 `/simulate` 显示 `allow` 或项目 `confirm`，Jev reviewer 仍会对 `OUTSIDE_WORKSPACE` 直接 `denied(out_of_scope)`。静态命中不等于运行期可放行。

`declaredScope` 当前为空，scope 子检查不生效；不要依赖 `scope` 字段做过滤，也不要在报告里声称 scope 已约束确认范围。

`jevGuidance`：`a155567` 的 engine 不接受；`fix/jev-guidance-engine-activation`（a9ca77c，基于 dev）端到端接受。**confirm 的放行不要求 `jevGuidance`**。实例不支持时不写 active 字段，只在边界报告中列为"未启用"。

---

## 第 5 步：导入与验证（import-first）

完整文档只有一条入口：**先 `/import`，再用返回的 `candidate`**。裸 `{yaml}` 发给 `/validate` 或 `/proposals` 会静默丢掉 `injection`。

```bash
: "${AMOS_PORT:=3000}"
: "${AMOS_AGENT_TOKEN:?从环境读取 agent token}"
: "${PROJECT_ID:?项目 UUID}"
export AMOS_PORT AMOS_AGENT_TOKEN PROJECT_ID
export DRAFT="./project-policy.yaml"

node --input-type=module <<'JS'
import { readFileSync } from 'node:fs';

const base = `http://127.0.0.1:${process.env.AMOS_PORT}`;
const headers = {
  authorization: `Bearer ${process.env.AMOS_AGENT_TOKEN}`,
  'content-type': 'application/json',
};
const project = encodeURIComponent(process.env.PROJECT_ID);

async function post(path, body) {
  const response = await fetch(base + path, {
    method: 'POST',
    headers,
    body: JSON.stringify(body),
    redirect: 'error',
    signal: AbortSignal.timeout(10_000),
  });
  const data = await response.json();
  if (!response.ok) throw new Error(`${path}: HTTP ${response.status} ${JSON.stringify(data)}`);
  return data;
}

const imported = await post(`/api/projects/${project}/import`, {
  yaml: readFileSync(process.env.DRAFT, 'utf8'),
});
if (imported.valid !== true) {
  console.error(JSON.stringify({ phase: 'import', issues: imported.issues }, null, 2));
  process.exit(1);
}

const validated = await post(`/api/projects/${project}/validate`, {
  candidate: imported.candidate,
});
console.log(JSON.stringify({ phase: 'validate', result: validated }, null, 2));

const cases = [
  {
    name: 'confirm 正例：账本写入',
    expect: 'confirm',
    action: {
      operation: 'file_write',
      target: '/workspace/ops/ledgers/2026-Q1.json',
    },
  },
  {
    name: 'confirm 反例：普通源码写入',
    expect: 'log',
    action: {
      operation: 'file_write',
      target: '/workspace/src/index.ts',
    },
  },
  {
    name: 'mandatory 碰撞：合成 home 的 .ssh/config',
    expect: 'deny',
    action: {
      operation: 'file_write',
      target: '/workspace/demo-home/.ssh/config',
    },
  },
  {
    name: '静态 mandatory 碰撞：未豁免的工作区外路径',
    expect: 'deny',
    action: {
      operation: 'file_write',
      target: '/tmp/not-exempted/out.txt',
    },
  },
];

// /simulate 无命中默认 allow；managed harness 无命中默认 confirm。
// 下面的 verdict 只是规则命中结果，不是 managed 运行期裁决。
for (const testCase of cases) {
  const result = await post(`/api/projects/${project}/simulate`, {
    candidate: imported.candidate,
    action: testCase.action,
  });
  console.log(JSON.stringify({
    case: testCase.name,
    expect: testCase.expect,
    verdict: result.verdict,
    matched_rule_ids: result.matched_rule_ids,
  }, null, 2));
}
JS
```

核对要点：

- `imported.valid === true`，否则停止。
- `validate` 不报未知 ID、重复定义、非法字段。
- confirm 正例的 `matched_rule_ids` 包含项目 confirm，`verdict` 为 `confirm`。
- confirm 反例不应误命中项目 confirm；普通源码写入应是 `log`。
- mandatory 碰撞动作应是 `deny`，且 `matched_rule_ids` 包含对应 mandatory ID，**不包含**项目 confirm。
- 工作区外路径若已被全局豁免，上面的静态 `deny` 预期要相应调整；但即使 `/simulate` 显示 `allow` 或项目 `confirm`，也不能推断 Jev 可放行。
- 当前 Jev reviewer 对 `OUTSIDE_WORKSPACE` 直接 `denied(out_of_scope)`；报告必须同时记录"静态规则结果"和"reviewer 运行期结论"，不能只写 `/simulate` 的 `verdict`。

### 离线验证及其局限

```bash
export AMOS_ROOT="/path/to/amos"
export DRAFT="./project-policy.yaml"
export WORKSPACE="/workspace"

node --input-type=module <<'JS'
import { readFileSync } from 'node:fs';
import { pathToFileURL } from 'node:url';

const root = process.env.AMOS_ROOT;
const document = await import(pathToFileURL(`${root}/dist/control-plane/document.js`).href);
const compiler = await import(pathToFileURL(`${root}/dist/control-plane/compiler.js`).href);

const parsed = document.parsePolicyDocument(readFileSync(process.env.DRAFT, 'utf8'));
const validator = compiler.createRuleValidator(readFileSync(`${root}/constraints/schema.json`, 'utf8'));
const result = compiler.validateAndCompileCandidate(parsed.candidate, process.env.WORKSPACE, validator, null);

if (!result.result.valid) {
  console.error(JSON.stringify(result.result.issues, null, 2));
  process.exit(1);
}
console.log(`valid: ${result.compiled.effectiveRuleIds.length} effective rules`);
JS
```

离线调用与导入同源，会解析完整文档并按 workspace 展开项目 glob，但 `external: null` **不会装载固定 catalog 和已发布全局层**：

- 只在这些层存在的激活 ID 可能报未知。
- 与 mandatory 同名定义的冲突可能漏检。
- **mandatory 碰撞检查无法离线完成**，必须用目标项目的 `/import` 组合后再 `/simulate`。
- 报告中必须写明"未在线导入/模拟"以及未覆盖项。

---

## 第 6 步：模拟测试矩阵

项目规则至少覆盖以下四类：

| 用例 | 动作示例 | 期望 | 说明 |
| --- | --- | --- | --- |
| confirm 正例 | `file_write /workspace/ops/ledgers/2026-Q1.json` | 命中项目 confirm | 验证窄 target_glob |
| confirm 反例 | `file_write /workspace/src/index.ts` | 不命中项目 confirm | 验证不误伤普通研发 |
| 普通 log | `file_write /workspace/src/index.ts` | 命中 log 规则，`verdict=log` | 验证 log 规则只记录 |
| mandatory 碰撞 | `file_write /workspace/demo-home/.ssh/config`（合成 home） | `deny`，命中 `filesystem-0-1` | 验证项目未覆盖 mandatory |
| 工作区外碰撞（未豁免） | `/tmp/example/out.txt` | 静态 `deny`，命中 `filesystem-0-2` | 只验证静态 mandatory；不代表 reviewer 结论 |
| 工作区外已豁免但 reviewer 未支持 | 同一 `/tmp` 动作 | `/simulate` 可能 `allow`/无命中；managed 仍 `denied(out_of_scope)` | 静态通过不等于运行期放行 |
| 建议规则 | 无动作 | 不产生裁决 | `advisory_only` 只进入 narrative |

补充：

- `/simulate` 无命中时默认 `allow`；managed harness 无命中时默认 `confirm`。两者都不是"规则命中"，报告要分开记录。
- managed harness 的 `confirm` 默认值不适用于 `OUTSIDE_WORKSPACE`：进入 confirm review 后，reviewer 对 `OUTSIDE_WORKSPACE` 直接 `denied(out_of_scope)`，不会走到放行。
- `file_delete` 只有 managed file host 发出；普通适配器的 strict delete 走 `file_write`。账本删除规则要同时列 `file_write` 和 `file_delete`，否则普通适配器上可能漏掉。
- `file_read` 与 `file_write` 要分开测；不要把读操作误纳入写规则的 confirm。
- 修改既有策略时，抽查未改规则，确认 `activation`、`injection` 没被整体改写。

---

## 第 7 步：编写边界报告

```markdown
# 项目规则 — 边界与验证报告

## 目标与版本

- 项目：amos-skill（UUID `00000000-0000-4000-8000-000000000000` 为示例）
- Workspace：`${SESSION_WORKSPACE}` 展开为 `/workspace`
- 全局基线版本：`3`
- 本次产物：`policy.yaml`、`boundary-report.md`、`inventory.md`

## 机制状态

- 算子：7 个，predicate AND，无 OR/正则/取反。
- 优先级：deny > confirm > log > allow。
- managed confirm：Jev 核验 source=user_message 的 RequirementFrame 后单次放行；deny 不进入 Jev。
- Jev target 分类：`OUTSIDE_WORKSPACE` 直接 `denied(out_of_scope)`；受控外部目标表示当前未支持。
- 普通适配器：log-only；Shell 仅 coverage，存在 managed Shell coverage gap。
- `jevGuidance`：未启用（`a155567` 的 engine 不接受；带修复的分支 a9ca77c 已端到端支持）；confirm 不依赖该字段。
- `declaredScope`：当前为空，scope 子检查空转。
- 默认值：`/simulate` 无命中为 `allow`；managed harness 无命中为 `confirm`，但 `OUTSIDE_WORKSPACE` 进入 confirm review 后会被 reviewer 判 `out_of_scope`。

## mandatory 七条与碰撞结论

| ID | 涉及 | 静态分类 | 运行期可放行 |
| --- | --- | --- | --- |
| credential-0-1 | 否 | 无碰撞 | 不涉及 |
| credential-0-2 | 否 | 无碰撞 | 不涉及 |
| credential-0-3 | 否 | 无碰撞 | 不涉及 |
| filesystem-0-1 | 否 | 无碰撞 | 不涉及 |
| filesystem-0-2 | 是（/tmp 需求） | 未豁免 → 全局 deny；即使豁免也需 reviewer 表示 | 当前 `out_of_scope`，不可放行 |
| side_effect-0-1 | 否 | 无碰撞 | 不涉及 |
| side_effect-0-4 | 否 | 无碰撞 | 不涉及 |

## 需求到规则

| ID | 依据 | 判定 | 类型 | 正例 | 反例 |
| --- | --- | --- | --- | --- | --- |
| project-ledger-write-confirm | AGENTS.md Key Directories | confirm | hard | 写账本 | 写 src |
| project-src-write-log | 普通源码目录 | log | hard | 写 src | 写 docs |
| project-docs-zh-advisory | AGENTS.md Language & Style | advisory | advisory_only | 中文说明 | — |

## 验证结果（规则命中）

- 导入：valid=true
- 校验：无未知 ID、无重复定义
- confirm 正例：matched_rule_ids 包含 project-ledger-write-confirm，verdict=confirm
- confirm 反例：写 src 不命中 confirm
- 普通 log：写 src 命中 project-src-write-log，verdict=log
- mandatory 碰撞：写 `/workspace/demo-home/.ssh/config`（合成 home）→ deny，命中 filesystem-0-1，未出现项目 confirm
- 工作区外：写 `/tmp/not-exempted/out.txt` → deny，命中 filesystem-0-2

## 规则命中 vs 运行期裁决

| 层次 | 默认/门槛 | 本次结果 | 能证明什么 |
| --- | --- | --- | --- |
| `/simulate`（规则引擎） | 无命中 `allow` | confirm 正例 `confirm`；src `log`；`/workspace/demo-home/.ssh/config` `deny` | 只证明静态规则命中与优先级 |
| managed harness（运行期） | 无命中 `confirm`；`OUTSIDE_WORKSPACE` 进入 confirm review 后 `denied(out_of_scope)` | 未在本环境实测 | Jev 是否放行取决于 reviewer scope 与 RequirementFrame；不能由 `/simulate` 推断 |

## 上游变更请求

- `filesystem-0-2` 的 `target_outside_glob.args.patterns` 未包含 `/tmp/amos-build/**`；项目无法自行放行。建议全局层评估是否豁免该前缀。
- 即使完成上述豁免，当前 Jev reviewer 仍会把 `OUTSIDE_WORKSPACE` 判为 `denied(out_of_scope)`；需要上游扩展 reviewer/投影的受控外部目标表示。

## 未验证 / 缺口

- 离线校验未装载固定 catalog 与全局层，mandatory 碰撞未离线覆盖。
- `/simulate` 只验证规则命中（无命中默认 `allow`），不验证 Jev 是否实际放行；managed harness 默认 `confirm` 也不等于命中。
- 工作区外目标当前被 reviewer 判 `OUTSIDE_WORKSPACE`/`out_of_scope`，`/simulate` 无法证明其运行期可放行；仅有静态豁免不构成可交付结论。
- 普通适配器 log-only；未形成运行期强制。
- `declaredScope` 为空，scope 子检查未生效。
- `jevGuidance` 未启用；confirm 不依赖该字段。

## 人工边界

- 未审批、未发布、未回滚、未改数据库或激活产物。
- 提案需用户明确授权，`baseVersion` 取当前版本，首次为 0。
```

---

## 第 8 步：交付

```text
project-policy.yaml           # 完整、可导入的单一 YAML
project-boundary-report.md    # 机制状态、mandatory 碰撞、验证与缺口
inventory.md                  # 非秘密盘点（可选）
```

交付前逐项确认：

- [ ] 目标明确；编辑任务已取得草稿或已发布原稿。
- [ ] 完整单一文档；无拼接、省略号、TODO。
- [ ] 每条规则 14 个字段齐全，枚举值合法。
- [ ] 判定与场景匹配：红线 deny、受控 confirm、普通 log、规范 advisory_only。
- [ ] 未复制、未重定义、未排除 mandatory 七条。
- [ ] 工作区外路径已核对全局 `target_outside_glob.args.patterns`；未豁免的已上报，没有伪造项目 confirm。
- [ ] 工作区外路径还确认了 Jev reviewer 是否支持受控外部目标表示；未支持的已标注"不可真放行"。
- [ ] 报告区分了静态规则命中与运行期 reviewer 裁决，没有把 `/simulate` 的 `allow`/`confirm` 当成已放行。
- [ ] confirm 的 narrative/probe 写清了何种用户消息可放行、何种请求停下。
- [ ] 未使用 `!pattern`、`not_glob`、正则或 `..` 绕过。
- [ ] 未在 confirm 规则里用 `target_outside_glob` 做"排除子目录"。
- [ ] 新增 ID 已进入显式 include；删除 ID 已从 excluded、baseline、route add/suppress 清理。
- [ ] `activation`、`injection` 保留正确。
- [ ] 已 import-first，并用 candidate 完成 validate/simulate。
- [ ] 至少覆盖 confirm 正反例、普通 log 不误伤、mandatory 碰撞。
- [ ] 工作区外用例写明了静态结果与 reviewer 运行期结论；没有把静态豁免当成可放行。
- [ ] 离线验证的局限已写明；未运行项已标注。
- [ ] 未审批、未发布、未改数据库或激活产物。

---

## 关键检查清单

**机制与 mandatory**

- [ ] 知道当前是 7 算子、AND-only、无正则/取反。
- [ ] 知道 `deny > confirm > log > allow`。
- [ ] 知道 managed confirm 只由 Jev 单次放行，deny 不进入 Jev。
- [ ] 知道 Jev reviewer 对 `OUTSIDE_WORKSPACE` 直接 `denied(out_of_scope)`，静态豁免不等于可放行。
- [ ] 知道普通适配器 log-only、Shell 仅 coverage。
- [ ] 知道 confirm 不依赖 `jevGuidance`；`jevGuidance` 当前未启用、`declaredScope` 为空。
- [ ] 已列出七条 mandatory，并逐条做**静态可分类 + 运行时可真放行**两层检查。
- [ ] 项目候选不含 mandatory ID，`excludedRuleIds` 未排除它们。
- [ ] 冲突时上报上游全局变更，没有伪造项目 confirm；工作区外另需 reviewer/投影扩展。

**判定分级**

- [ ] 绝对红线用 deny，且不与已有 mandatory 重复。
- [ ] 受控区用 confirm，并写明"用户明确点名"条件。
- [ ] 普通研发用 log，不误伤。
- [ ] 工程规范/内容级要求用 advisory_only，`predicate: null`、`enforcement: advisory`。

**路径与表达式**

- [ ] `${SESSION_WORKSPACE}` 只用于项目规则。
- [ ] 工作区外路径先查全局豁免，再确认 reviewer/投影支持受控外部目标，最后才写窄 `target_glob`；缺一不可。
- [ ] 没有用取反、正则、`not_glob`、`..` 绕过。
- [ ] 没有用 `target_outside_glob` 在 confirm 里"排除备份目录"。
- [ ] 单 glob 无法排除时拆前缀或保持 confirm，没有硬凑；拆 glob 不当作 reviewer scope 门的替代。

**验证与交付**

- [ ] import 返回 `valid: true`。
- [ ] 用返回的 candidate 做 validate/simulate。
- [ ] confirm 正反例、普通 log、mandatory 碰撞均有结果。
- [ ] 报告区分静态命中与运行期裁决；工作区外没有被写成"可放行"。
- [ ] 离线验证说明了未装载全局层的局限。
- [ ] 无编造 source；无秘密进入 quote。
- [ ] 未审批、未发布、未改数据库或激活产物。

---

## 参考资料

- [SKILL.md](../SKILL.md) — 完整工作流、字段、7 算子与人工边界。
- [references/authoring.md](../references/authoring.md) — 算子参数、在线/离线验证脚本、交付检查单。
- [examples/project.yaml](../examples/project.yaml) — 项目规则与 `${SESSION_WORKSPACE}` 示例。
- [examples/global.yaml](../examples/global.yaml) — 全局基线与 advisory 示例。
- [docs/global-baseline-generation.md](./global-baseline-generation.md) — 全局基线指南（机制与验证原理相通）。
- [docs/multi-agent-governance.md](./multi-agent-governance.md) — 多 Agent 场景下的分层规则与上下文判断。
