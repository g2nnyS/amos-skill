# amos-skill 实操指南

这份指南会告诉你如何实际使用 amos-skill 来为你的 Agent 系统设计和实施治理规则。

---

## 快速开始（5 分钟）

### 步骤 1：安装 amos-skill

选择一种方式：

**方式 A：从 GitHub（推荐 - 现在可用）**
```bash
# 安装到 Claude Code 或其他 Agent 客户端
npx skills install https://github.com/g2nnyS/amos-skill.git

# 或使用 SSH
npx skills install git@github.com:g2nnyS/amos-skill.git
```

**方式 B：等待 npm 发布**
```bash
# 一键安装（npm 发布后可用）
npx skills install @g2nnyS/amos-skill
npm install -g @g2nnyS/amos-skill
```

**方式 C：本地 git 克隆**
```bash
git clone https://github.com/g2nnyS/amos-skill.git
cp -r amos-skill ~/.claude/skills/
# 重启客户端
```

### 步骤 2：确认安装成功

Agent 客户端应该能识别 `amos-skill`。如果使用 Skill 工具，直接告诉 Agent：

```
使用 amos-skill 为我的系统编写治理规则。
请参考 SKILL.md 中的入口说明。
```

---

## 使用场景 1：为新系统生成全局基线规则（1-2 小时）

**适用于**：你需要为整个组织或多个项目制定统一的治理规则。

### 完整流程

#### 阶段 1：准备（15 分钟）

**1. 阅读入门文档**
```bash
# 打开这些文件，按顺序读
1. README.md           ← 了解项目全貌
2. SKILL.md            ← 理解工作流约束
3. docs/global-baseline-generation.md  ← 阅读详细的 8 步指南
```

**2. 确保你有这些信息**
- 组织的安全政策文档（SECURITY.md、CONTRIBUTING.md）
- Project AMOS 的仓库地址或运行的 AMOS 服务
- 本机的 Node.js、npm 等工具
- 一个明确的写作角色（谁要批准这些规则）

#### 阶段 2：环境盘点（20 分钟）

告诉 Agent：

```
请为我做一个环境盘点。需要的信息包括：
1. 本机操作系统、架构、主要工具版本
2. Claude Code 或其他 Agent 客户端的 skills 目录结构
3. 已有的 Agent 或自动化系统
4. 现有的安全工具（如容器、VM、沙箱）

输出：inventory.md（不包含秘密信息）
```

#### 阶段 3：扫描规则源（30 分钟）

告诉 Agent：

```
请扫描 project-amos 仓库（https://github.com/g2nnyS/project-amos）
并提取：
1. 已有的操作类型定义（operation types）
2. 现有的规则示例
3. 治理的关键约定（enforcement 类型等）

建立一个映射表：
  - 源头（policy/security 文档中的约定）
  - Operation（对应的 AMOS operation 类型）
  - 判定（应该 allow/deny/confirm）
  - 实例（真实的攻击或合法场景）

参考：docs/global-baseline-generation.md 第 3 步
```

#### 阶段 4：编写 10+ 条规则（60 分钟）

告诉 Agent：

```
现在为全局项目编写 10+ 条治理规则。

要求：
1. 使用提供的映射表作为基础
2. 每条规则必须有完整的 14 个字段（见 SKILL.md）
3. 每条规则必须有 source 对象（指向扫描的文件和行号）
4. 混合硬规则和建议规则（至少 3 个建议）
5. 覆盖：秘密管理、文件操作、网络、MCP 工具等

参考模板：examples/global.yaml
参考完整指南：docs/global-baseline-generation.md 第 4 步

输出：policy.yaml（完整的 policy 文档）
```

#### 阶段 5：验证与模拟（30 分钟）

**如果有运行的 AMOS 服务**：

```bash
# 设置环境
export AMOS_PORT=3000
export AMOS_AGENT_TOKEN="<你的 token>"
export PROJECT_ID="global"
export DRAFT="./policy.yaml"

# 导入验证
node --input-type=module << 'EOF'
import fs from "fs";
const yaml = fs.readFileSync(process.env.DRAFT, "utf-8");
const resp = await fetch(
  `http://127.0.0.1:${process.env.AMOS_PORT}/api/projects/${process.env.PROJECT_ID}/import`,
  { 
    method: "POST",
    headers: { 
      "Authorization": `Bearer ${process.env.AMOS_AGENT_TOKEN}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({ yaml })
  }
);
const result = await resp.json();
console.log(JSON.stringify(result, null, 2));
EOF
```

**如果没有 AMOS 服务（离线验证）**：

告诉 Agent：

```
请进行离线验证。需要：
1. AMOS 源码已检出并构建（npm ci && npm run build）
2. 使用 parsePolicyDocument 验证 policy.yaml 结构

参考完整脚本：docs/global-baseline-generation.md 第 5 步
```

#### 阶段 6：编写边界报告（20 分钟）

告诉 Agent：

```
现在编写 boundary-report.md，包括：

1. 规则总结（每条规则一行）
2. 验证结果（import 是否成功）
3. 模拟测试结果（至少 2 条规则各 1 个正例 + 1 个反例）
4. 缺口说明（什么没有被覆盖）
5. 建议（未来如何改进）

参考：docs/global-baseline-generation.md 第 7 步
```

### 交付物

```
✅ policy.yaml              （完整的 policy 文档）
✅ boundary-report.md       （验证和缺口分析）
✅ inventory.md             （环境盘点）
✅ mapping-table.md         （源头→operation 映射）
```

---

## 使用场景 2：为具体项目生成补充规则（1-2 小时）

**适用于**：你有一个特定的项目，需要添加项目级别的治理规则。

### 完整流程

#### 阶段 1：准备（15 分钟）

**1. 收集项目文档**
```bash
# 需要这些文件
- 项目 AGENTS.md              （Agent 和工作流描述）
- 项目 CONTRIBUTING.md         （工程规范）
- 项目 README.md              （项目概述）
- 项目的安全约束文档          （如果有）
```

**2. 准备好项目信息**
- 项目的 UUID（或使用 ${SESSION_WORKSPACE}）
- 项目已发布的全局规则 ID（确保不重复）

#### 阶段 2：项目文档扫描（20 分钟）

告诉 Agent：

```
请扫描我的项目文档，提取：

1. 项目的 AGENTS.md 中：
   - 项目描述和目的
   - Key Directories 和它们的用途
   - Security & Engineering Conventions
   - 任何 Agent 或自动化系统

2. CONTRIBUTING.md 中：
   - 开发规范
   - 代码审查流程
   - 安全要求

3. README 中：
   - 核心功能和工作流
   - 重要的文件路径

输出：project-context.md（提取的关键信息）

参考：docs/project-rules-from-agents.md 第 2-3 步
```

#### 阶段 3：建立映射表（15 分钟）

告诉 Agent：

```
建立项目级别的映射表：

AGENTS.md 节点      → Operation          → 判定           → 类型
─────────────────────────────────────────────────────────────
ops/ledgers/ 是关键文件 → file_write      → confirm       → 硬规则
Data processing 需要临时文件 → file_write (/tmp) → 报告阻塞 → 当前不可放行（mandatory deny + reviewer out_of_scope）
Agent 间通信需要验证 → —                → advisory_only → 建议（v1 没有对应 operation）
新 API 集成        → http_request      → advisory_only  → 建议（当前适配器不发出该 operation，硬规则惰性）
...

至少 5-8 条规则的映射。

参考：docs/project-rules-from-agents.md 第 4 步
```

#### 阶段 4：编写 5-8 条项目规则（45 分钟）

告诉 Agent：

```
现在为项目编写 5-8 条补充规则。

要求：
1. 基于映射表
2. 使用 ${SESSION_WORKSPACE} 表示工作区路径
3. 每条规则有完整的 14 个字段
4. 每条规则有 source 对象（指向项目文档）
5. 混合硬规则和建议（至少 1-2 个建议）
6. 确保没有与全局规则的 ID 冲突

注意事项：
- 全局规则 ID 通常以 "global-" 开头
- 项目规则 ID 应该以 "project-" 或项目名开头
- ${SESSION_WORKSPACE} 只用于项目规则，不用于全局规则

参考模板：examples/project.yaml
参考完整指南：docs/project-rules-from-agents.md 第 5 步

输出：policy.yaml（项目的 policy 文档）
```

#### 阶段 5：验证与测试（20 分钟）

```bash
# 和全局基线一样的验证流程
export PROJECT_ID="<你的项目UUID>"
export DRAFT="./policy.yaml"

# 导入并模拟
# （参考场景 1 的阶段 5）
```

#### 阶段 6：编写项目边界报告（15 分钟）

```
project-boundary-report.md 应该包括：

1. 规则与全局基线的分工
   - 全局规则覆盖：X
   - 项目规则补充：Y

2. ${SESSION_WORKSPACE} 展开验证
   - 在实际项目中展开为：/real/path

3. 测试结果
4. 缺口和未来工作
```

### 交付物

```
✅ policy.yaml                （项目的 policy 文档）
✅ project-boundary-report.md （项目级边界分析）
✅ project-context.md         （AGENTS.md 提取摘要）
```

---

## 使用场景 3：设计多 Agent 系统的信任框架（2-4 小时）

**适用于**：你有多个 Agent 相互协作，需要管理它们之间的信任。

### 完整流程

#### 阶段 1：分析 Agent 间通信（30 分钟）

读这份文档：
```bash
docs/multi-agent-governance.md 第 4 部分（多 Agent 信任模型）
```

告诉 Agent：

```
请分析我的系统中的 Agent 间通信：

1. 有哪些 Agent？
2. 它们如何相互调用？
3. 一个 Agent 会向另一个 Agent 传递什么信息？
4. 是否有敏感数据在 Agent 间流动？

输出：agent-communication-map.md（通信拓扑和数据流）
```

#### 阶段 2：识别信任风险（20 分钟）

```
告诉 Agent 完成这个检查清单：

1. 被毒化的信息：
   - 如果 Agent-A 被攻陷，会对 Agent-B 产生什么影响？

2. 权限链：
   - 有没有 Agent 可以通过另一个 Agent 提升权限？

3. 数据外泄：
   - 敏感数据会不会被一个被攻陷的 Agent 外泄？

输出：trust-risk-analysis.md
```

#### 阶段 3：设计信任框架（60 分钟）

```
读参考文档：docs/multi-agent-governance.md 第 4 部分

设计以下机制：

1. 操作签名与凭据
   - 每个 Agent 操作应该包含什么信息？
   - 如何验证 Agent 的身份？
   - 凭据如何签署操作？

2. 信息隔离
   - 什么信息可以在 Agent 间流动？
   - 什么信息必须保留在 Agent 内？
   - 如何标记信息的信任等级？

3. 权限验证
   - Agent-B 收到 Agent-A 的指令时，如何验证？
   - 验证检查清单：
     1. 验证操作签名
     2. 检查时间戳（防重放）
     3. 检查权限范围
     4. 检查目标系统是否被授权

输出：agent-trust-framework.md（详细的设计文档）
```

#### 阶段 4：编写信任规则（60 分钟）

```
基于信任框架，编写相关规则：

1. Agent 身份验证规则
2. 敏感数据流向检测规则
3. 权限链检查规则
4. 命令验证规则

每条规则都应该遵循 SKILL.md 中的 14 字段要求。

参考示例：docs/multi-agent-governance.md 第 4-5 部分
```

---

## 使用场景 4：管理 MCP 工具调用（1-2 小时）

**适用于**：你的 Agent 通过 MCP 调用外部工具，需要控制和监控。

### 快速上手

#### 阶段 1：了解 MCP 工具分类（15 分钟）

读这个：
```bash
docs/mcp-tool-governance.md 第 2 部分（MCP 工具分类与规则）
```

**4 种工具分类**（治理分类法，v1 不能按 MCP 工具名写规则；分类只落到 `file_*` 动作或 advisory）：
```
读取工具    → query_database, read_file        → log/advisory（仅底层 file_read 可见）
修改工具    → write_file, update_database      → confirm（按目标路径写窄规则）
执行工具    → execute_script, run_command      → advisory（命令内容不可结构化检查）
通信工具    → send_http, send_email, export    → advisory（http_request 当前不发出）
```

#### 阶段 2：列出你的 Agent 使用的工具（15 分钟）

```
列出格式：

Agent: data_processor
  使用的工具：
    - query_database（表 A, B）
    - write_file（/workspace/output/）
    - export_data（csv, json）
  不能使用的工具：
    - execute_script
    - run_command
    - send_http（除非内部 API）
```

#### 阶段 3：编写工具规则（30 分钟）

```
告诉 Agent：

请为我的 Agent 系统编写 MCP 工具规则。注意 v1 不能按 MCP 工具名匹配，只能对底层 file_* 动作写窄硬规则，其余写 advisory：

1. 工具分类落地
   - 读取工具：对底层 file_read/file_search/file_list 写 log
   - 修改工具：对目标路径的 file_write/file_delete 写窄 confirm
   - 执行工具：写 advisory（命令内容无法结构化检查）
   - 通信工具：写 advisory（http_request 当前不发出）

2. 参数安全规则
   - 检查路径遍历（../）
   - 检查命令注入（;, |, &）
   - 检查 SQL 注入
   - 类型匹配

3. 工具链分析规则
   - 追踪敏感数据流向
   - 检测敏感数据 + 通信工具的组合

4. 权限模型规则
   - 定义每个 Agent 的工具白名单
   - 检查权限冲突

参考：docs/mcp-tool-governance.md 第 2-5 部分

输出：mcp-tools-policy.yaml
```

#### 阶段 4：验证和模拟（20 分钟）

```
对几个常见场景进行模拟：

1. 合法场景：Agent 调用允许的工具
2. 可疑场景：Agent 尝试新工具
3. 恶意场景：Agent 尝试执行代码或数据外泄

验证规则是否正确检测。
```

---

## 检查清单：规则交付前的验证

在提交任何规则之前，完成这个清单：

### 结构检查
- [ ] 所有 14 个字段都填充了吗？
- [ ] `predicate` 或 `source` 是否为空都合理？
- [ ] `on_hit` 和 `enforcement` 的组合有意义吗？
- [ ] 没有 `...` 占位符或 TODO 吗？

### 内容检查
- [ ] 每条规则都有业务理由吗？
- [ ] `narrative` 字段清晰解释了为什么这条规则存在吗？
- [ ] 规则是否考虑了上下文（善意 vs 恶意）？
- [ ] 是否有测试场景（正例 + 反例）？

### 安全检查
- [ ] `source.quote` 中没有秘密信息吗？
- [ ] 规则不会误拒绝合法操作吗？
- [ ] 规则不会误允许危险操作吗？
- [ ] 多 Agent 系统中的信任链是否安全？

### 一致性检查
- [ ] 全局规则和项目规则的 ID 没有冲突吗？
- [ ] 命名约定一致吗（global-*, project-*）？
- [ ] `${SESSION_WORKSPACE}` 只在项目规则中使用了吗？
- [ ] MCP 工具规则是否与其他规则协调？

### 验证检查
- [ ] 规则在 AMOS 中导入成功（`valid: true`）吗？
- [ ] 至少 1-2 条规则的正反例都通过了模拟吗？
- [ ] 离线验证通过了吗？
- [ ] `boundary-report.md` 完整地记录了验证结果吗？

---

## 常见问题

### Q1：我应该从全局基线还是项目规则开始？

**A**：
- 如果你有多个项目/系统 → 先全局基线
- 如果你只有一个项目 → 先项目规则
- 如果你有现有的 AMOS 策略 → 先导出并编辑它

### Q2：我的 Agent 是第一次使用某个 API，规则应该怎么写？

**A**：用 `confirm` 规则。它是 managed 机制：只有当前用户消息产生 `source=user_message` 的 RequirementFrame、且 Jev 核验为明确点名并匹配范围时，才单次放行；泛化请求会停止。注意 `confirm` 不是人工逐次审批，也不能用来覆盖 mandatory deny。

参考：`docs/multi-agent-governance.md` 第 2 部分（Layer 2: Confirmation Rules）

### Q3：我的 Agent 失控了，如何快速响应？

**A**：
1. 立即隔离该 Agent
2. 检查它调用了哪些工具和 API
3. 更新规则，硬禁止那些危险操作
4. 重新启动 Agent

### Q4：怎样知道规则是否有效？

**A**：
1. 在 AMOS 中导入并模拟（test positive + negative cases）
2. 监控 Agent 的实际行为（日志、审计）
3. 定期审查被拒绝的操作
4. 根据真实情况调整规则

### Q5：我需要发布到 npm 吗？

**A**：
- 如果你只是为自己的系统写规则 → 不需要
- 如果你想共享规则模板 → 参考 `PUBLISH.md`
- 当前 amos-skill 本身还没有发布到 npm，参考 `PUBLISH.md` 了解流程

---

## 下一步

### 推荐的学习路径

```
Day 1：
  ├─ 读 README.md（15 分钟）
  ├─ 读 SKILL.md（20 分钟）
  └─ 选择一个场景（全局/项目/多 Agent/MCP）

Day 2-3：
  └─ 按场景的完整流程执行
      ├─ 准备 → 扫描 → 编写 → 验证 → 交付

Day 4+：
  └─ 迭代和改进
      ├─ 监控实际行为
      ├─ 收集反馈
      └─ 更新规则
```

### 获取帮助

- **技术问题**：读 `docs/` 下的相关指南
- **具体场景**：参考 `evals/` 下的评估案例和评分器
- **API 集成**：看 `examples/` 中的完整模板
- **参数验证**：查阅 `references/authoring.md` 中的操作符表

---

**现在你已经准备好使用 amos-skill 了！** 🚀

选择一个场景，按步骤走下去。Agent 或人类一起协作，完成规则的编写和验证。

祝你设计出安全、高效的 Agent 治理框架！

