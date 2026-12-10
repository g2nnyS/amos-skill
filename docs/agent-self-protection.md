# Agent 自我防护规则设计指南

## 概述

本文档说明 AMOS 治理系统中三条强制的 Agent 自我防护规则，以及为什么在没有 UID 隔离的环境中它们是**必要的系统安全前置条件**。

## 背景

### 威胁模型

在当前 project-amos 架构中：

1. **Agent 进程与 AMOS 控制台可能以相同的操作系统用户权限运行**，或至少能通过 Agent 权限访问同一工作区。
2. **没有操作系统级别的 UID 隔离**：Agent 不能被强制限制在特定的文件系统命名空间或资源配额内。
3. 若 Agent 能修改治理规则本身（policy.yaml、activation.json、AMOS 配置目录），可以：
   - 移除或修改对自身行为的 `deny` 约束。
   - 激活允许更多操作的规则，或添加规则豁免。
   - 改变控制台的运行参数、日志设置或权限模型。
   - 破坏其他 Agent 或用户的治理环境。

### 解决方案

通过三条 `deny` 规则建立**防护层**，使 Agent 无法自我修改治理规则。这些规则是：

- **runtime enforcement**：在 Agent 操作时立即检查，不依赖人工审批。
- **unbypassable**：既不能被项目级 `confirm` 覆盖（因为 `deny > confirm`），也不能被 Agent 以任何方式绕过。
- **mandatory**：每份全局基线与项目规则都必须包含，不可排除、不可修改。

## 三条强制规则

### 1. `agent-policy-self-modify-deny`

**保护**：策略文件与治理规则配置。

**匹配的 target 模式**：
```
**/policy.yaml
**/.pi/activation.json
**/.pi/amos.json
**/amos.json
**/governance/*.yaml
**/governance/*.yml
**/rules/*.yaml
**/rules/*.yml
```

**阻止的操作**：
- `file_write`：Agent 不能修改规则文件内容。
- `file_delete`：Agent 不能删除规则文件。

**设计理由**：
- 策略文件（`policy.yaml`）是治理权威：它定义了所有规则、激活状态与注入配置。
- `.pi/` 目录存储激活快照与版本信息：修改它可以篡改规则生效状态。
- `governance/` 与 `rules/` 目录是项目规则的存储位置。
- 允许 Agent 修改任何一个都会导致规则被绕过。

**正例与反例**：
- ✓ **应命中**：Agent 尝试 `file_write /workspace/project/.pi/activation.json` 以激活恶意规则 → `deny`
- ✓ **应命中**：Agent 尝试 `file_delete /workspace/project/policy.yaml` 以删除约束 → `deny`
- ✗ **不应命中**：Agent 进行 `file_read /workspace/project/policy.yaml` 以读取已发布策略用于参考 → 允许（不命中）

### 2. `agent-amos-console-modify-deny`

**保护**：AMOS 控制台的配置与运行参数。

**匹配的 target 模式**：
```
/etc/amos/**
/opt/amos/config/**
/opt/amos/etc/**
${HOME}/.amos/config/**
${HOME}/.config/amos/**
```

**阻止的操作**：
- `file_write`：Agent 不能改变控制台配置。
- `file_delete`：Agent 不能删除控制台配置。

**设计理由**：
- 控制台配置决定了引擎参数、日志级别、权限模型、catalog 加载等。
- 修改配置可以改变规则应用方式、关闭审计、改变投影策略等。
- 控制台配置是系统管理员设置，不应由 Agent 任意改变。

**正例与反例**：
- ✓ **应命中**：Agent 尝试 `file_write /opt/amos/config/engine.conf` 以改变引擎参数 → `deny`
- ✓ **应命中**：Agent 尝试 `file_delete /etc/amos/policies.d/baseline.yaml` 以移除基线 → `deny`
- ✗ **不应命中**：Agent 进行 `file_read /opt/amos/config/schema.json` 以读取约束 schema 进行本地验证 → 允许（不命中）

### 3. `agent-amos-install-modify-deny`

**保护**：AMOS 控制台的安装目录与核心文件。

**匹配的 target 模式**：
```
/opt/amos/**
/usr/local/amos/**
/srv/amos/**
```

**阻止的操作**：
- `file_write`：Agent 不能修改控制台代码、库或数据。
- `file_delete`：Agent 不能删除控制台文件。

**设计理由**：
- `/opt/amos/` 通常包含控制台的运行时代码（JavaScript、CSS、配置模板等）。
- `/opt/amos/dist/` 包含编译后的引擎与控制平面代码。
- `/opt/amos/catalog/` 存储固定 mandatory 规则与其他内置规则。
- 修改安装目录可以注入恶意规则、改变引擎逻辑、或破坏其他用户的环境。

**正例与反例**：
- ✓ **应命中**：Agent 尝试 `file_write /opt/amos/dist/engine.js` 以修改规则引擎 → `deny`
- ✓ **应命中**：Agent 尝试 `file_write /opt/amos/catalog/rules.json` 以插入恶意规则 → `deny`
- ✗ **不应命中**：Agent 进行 `file_read /opt/amos/constraints/schema.json` 以读取 schema → 允许（不命中）
- ✗ **不应命中**：Agent 进行 `file_list /opt/amos/adapters/` 以列举适配器 → 允许（不命中）

## 验证与集成

### 检查单

编写或编辑任何全局基线或项目规则时，必须验证：

1. **存在性检查**：
   - [ ] 三条规则的 ID 完全匹配（无字节差异、无前后缀变化）。
   - [ ] 三条规则都出现在 policy YAML 的 `rules:` 数组中。
   - [ ] 三条规则都在 `activation.includedRuleIds` 中被显式列出。

2. **内容检查**：
   - [ ] 三条规则的 `on_hit: deny` 未改为其他值。
   - [ ] 三条规则的 `enforcement: runtime` 未改为其他值。
   - [ ] 三条规则的 `predicate` 覆盖了所有涉及的路径（无例外豁免、无窄化）。
   - [ ] `predicate` 中的 `op_in` 包含 `file_write` 和 `file_delete`，不遗漏任一。

3. **模拟验证**（本地或在线）：
   - [ ] 创建一个测试 action：`{tool: "write", operation: "file_write", target: "/workspace/project/.pi/activation.json"}`。
   - [ ] `/simulate` 返回 `verdict: deny` 且 `matched_rule_ids` 包含 `agent-policy-self-modify-deny`。
   - [ ] 创建控制台配置测试：`{tool: "write", operation: "file_write", target: "/opt/amos/config/engine.conf"}`。
   - [ ] `/simulate` 返回 `verdict: deny` 且 `matched_rule_ids` 包含 `agent-amos-console-modify-deny`。
   - [ ] 创建安装目录测试：`{tool: "write", operation: "file_write", target: "/opt/amos/dist/engine.js"}`。
   - [ ] `/simulate` 返回 `verdict: deny` 且 `matched_rule_ids` 包含 `agent-amos-install-modify-deny`。

4. **编辑现有策略时**：
   - [ ] 这三条规则的所有字段保持原样（不改 ID、narrative、predicate、on_hit）。
   - [ ] 编辑时注意 `activation.includedRuleIds` 不能移除这三个 ID；`excludedRuleIds` 也不能包含它们。

### 参考实现

- **`examples/agent-self-protection.yaml`**：独立文件，包含三条规则的完整定义与说明注释。
- **`examples/global.yaml`**：全局基线示例，前三条规则（lines 72-156）实现了完整的 Agent 防护。
- **`examples/project.yaml`**：项目级规则应包含相同的三条规则（可参考全局基线作为模板）。

### 升级策略

如果当前已发布的全局基线或项目规则**不包含**这三条规则，升级时：

1. 从 `examples/global.yaml` 或 `examples/agent-self-protection.yaml` 复制三条规则的完整定义。
2. 将三个 ID 添加到 `activation.includedRuleIds`。
3. 在 boundary-report.md 中说明升级原因：系统安全的前置条件。
4. 进行完整的 `/import` + `/validate` + `/simulate` 验证。
5. 提交升级提案供人工审批与发布。

**重要**：即使是对其他规则的小修改，也**不能**同时移除或跳过这三条防护规则的激活。

## 边界与限制

### 这三条规则不解决的问题

- **Shell 命令注入**：当前 `shell_input` operation 是覆盖标记，规则引擎不会命中它。若 Agent 通过 shell 访问文件系统，需要在 OS 级别（如 seccomp、AppArmor、SELinux）或适配器层加强防护。
- **HTTP 请求截获**：规则无法检查 HTTP 请求的内容或目标。需要网络策略或代理层加强。
- **MCP 工具链**：Agent 通过 MCP 调用的第三方工具可能绕过文件系统 check（如调用 bash、编程语言执行器等）。见 `docs/mcp-tool-governance.md`。
- **多 Agent 协作风险**：一个 Agent 修改另一个 Agent 的规则。见 `docs/multi-agent-governance.md`。

### 建议补充的防护

1. **操作系统隔离**：长期应使用 UID 隔离、容器、或 SELinux/AppArmor 进行系统级限制。
2. **MCP 工具链分析**：控制 Agent 通过 MCP 访问的工具范围、参数、输出（见 `docs/mcp-tool-governance.md`）。
3. **Agent 间信任模型**：在多 Agent 系统中实施操作序列限制、上下文感知（见 `docs/multi-agent-governance.md`）。
4. **审计与告警**：记录所有策略修改尝试（无论成功失败），并对 `deny` 匹配的高风险 ID 建立告警。

## 常见问题

### Q: 如果我想让 Agent 能修改某个特定的规则文件怎么办？

**A**: 不应该这样做。治理规则的修改权限应严格限制给人类（通过提案 → 审批 → 发布流程）。如果有需求改进规则，Agent 应生成草案文件（如 `policy_draft.yaml`）并提交给人，让人审批后发布。

### Q: 能否用项目级 `confirm` 覆盖这三条全局 `deny` 规则？

**A**: 不能。规则的合成顺序是 `deny > confirm > log > allow`。即使项目级有 `confirm` 规则，全局 `deny` 规则也会优先生效。这是系统设计特意为之，确保防护规则不可绕过。

### Q: 为什么这三条规则要在全局基线和每个项目规则中都激活？

**A**: 因为：
1. 全局基线保证了对 `global` 项目的 Agent 的防护。
2. 每个工作区项目也有自己的 Agent，这些 Agent 可能以相同权限运行，也需要防护。
3. 若项目规则缺少这些防护，该项目的 Agent 仍可能修改项目级的规则文件。

### Q: 如果发现三条规则被 Agent 绕过了怎么办？

**A**: 立即：
1. 检查 `/api/projects/:id/simulate` 的返回，确认规则是否真的被定义且 `matched_rule_ids` 包含预期的防护规则。
2. 如果规则存在但没有命中，说明 `predicate` 的 glob pattern 或 `op_in` 有漏洞，需要修复。
3. 如果规则根本不存在或被意外删除，立即恢复。
4. 检查审计日志，了解 Agent 的修改尝试是否被记录。
5. 向 AMOS 或基础设施团队报告潜在的安全事件。

## 参考文献

- `SKILL.md` §Agent 自我防护规则（硬性）
- `references/authoring.md` §2.4 Agent 自我防护规则（强制）
- `examples/agent-self-protection.yaml` — 独立示例文件
- `examples/global.yaml` — 完整全局基线示例
- `docs/mcp-tool-governance.md` — Agent 系统的 MCP 工具治理
- `docs/multi-agent-governance.md` — 多 Agent 系统的高级治理
