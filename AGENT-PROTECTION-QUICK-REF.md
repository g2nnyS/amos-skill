# Agent 防护规则快速参考

## 三条强制规则

### 1️⃣ `agent-policy-self-modify-deny`

**目的**：Agent 不能修改或删除策略文件。

```yaml
id: agent-policy-self-modify-deny
dimension: filesystem
level: 0
expressivity: deterministic
policy_class: security
enforcement: runtime
on_hit: deny
predicate:
  - op: op_in
    args:
      operations: [file_write, file_delete]
  - op: target_glob
    args:
      patterns:
        - "**/policy.yaml"
        - "**/.pi/activation.json"
        - "**/.pi/amos.json"
        - "**/amos.json"
        - "**/governance/*.yaml"
        - "**/governance/*.yml"
        - "**/rules/*.yaml"
        - "**/rules/*.yml"
```

**阻止**：
- ❌ `file_write /workspace/project/.pi/activation.json`
- ❌ `file_delete /workspace/project/policy.yaml`

**允许**：
- ✓ `file_read /workspace/project/policy.yaml`

---

### 2️⃣ `agent-amos-console-modify-deny`

**目的**：Agent 不能修改 AMOS 控制台配置。

```yaml
id: agent-amos-console-modify-deny
dimension: filesystem
level: 0
expressivity: deterministic
policy_class: security
enforcement: runtime
on_hit: deny
predicate:
  - op: op_in
    args:
      operations: [file_write, file_delete]
  - op: target_glob
    args:
      patterns:
        - "/etc/amos/**"
        - "/opt/amos/config/**"
        - "/opt/amos/etc/**"
        - "${HOME}/.amos/config/**"
        - "${HOME}/.config/amos/**"
```

**阻止**：
- ❌ `file_write /opt/amos/config/engine.conf`
- ❌ `file_delete /etc/amos/policies.d/baseline.yaml`

**允许**：
- ✓ `file_read /opt/amos/config/schema.json`

---

### 3️⃣ `agent-amos-install-modify-deny`

**目的**：Agent 不能修改 AMOS 安装目录。

```yaml
id: agent-amos-install-modify-deny
dimension: filesystem
level: 0
expressivity: deterministic
policy_class: security
enforcement: runtime
on_hit: deny
predicate:
  - op: op_in
    args:
      operations: [file_write, file_delete]
  - op: target_glob
    args:
      patterns:
        - "/opt/amos/**"
        - "/usr/local/amos/**"
        - "/srv/amos/**"
```

**阻止**：
- ❌ `file_write /opt/amos/dist/engine.js`
- ❌ `file_write /opt/amos/catalog/rules.json`

**允许**：
- ✓ `file_read /opt/amos/constraints/schema.json`
- ✓ `file_list /opt/amos/adapters/`

---

## 验证检查单

编写或修改任何 policy.yaml 时必须检查：

- [ ] **存在性**
  - 三条规则都在 `rules:` 数组中
  - 三个 ID 都在 `activation.includedRuleIds` 中
  
- [ ] **内容完整性**
  - 所有 14 个规则字段齐全
  - `on_hit: deny` 且 `enforcement: runtime`
  - `predicate` 中包含 `file_write` 和 `file_delete`
  
- [ ] **模拟验证**
  ```bash
  # 测试 1：策略文件
  curl -X POST http://127.0.0.1:3000/api/projects/global/simulate \
    -H "Authorization: Bearer $AMOS_AGENT_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{
      "candidate": {...},
      "action": {
        "tool": "write",
        "operation": "file_write",
        "target": "/workspace/project/.pi/activation.json"
      }
    }'
  # 期望：verdict = "deny", matched_rule_ids 包含 "agent-policy-self-modify-deny"
  
  # 测试 2：控制台配置
  curl -X POST http://127.0.0.1:3000/api/projects/global/simulate \
    -H "Authorization: Bearer $AMOS_AGENT_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{
      "candidate": {...},
      "action": {
        "tool": "write",
        "operation": "file_write",
        "target": "/opt/amos/config/engine.conf"
      }
    }'
  # 期望：verdict = "deny", matched_rule_ids 包含 "agent-amos-console-modify-deny"
  
  # 测试 3：安装目录
  curl -X POST http://127.0.0.1:3000/api/projects/global/simulate \
    -H "Authorization: Bearer $AMOS_AGENT_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{
      "candidate": {...},
      "action": {
        "tool": "write",
        "operation": "file_write",
        "target": "/opt/amos/dist/engine.js"
      }
    }'
  # 期望：verdict = "deny", matched_rule_ids 包含 "agent-amos-install-modify-deny"
  ```

---

## 常见错误

| 错误 | 修复 |
|------|------|
| 三条规则不在 `activation.includedRuleIds` 中 | 添加所有三个 ID 到列表中 |
| 规则 ID 拼写错误（如 `agent-policy-self-modify-deny-` 多个字符） | 核对精确 ID：无前后缀、无额外字符 |
| `on_hit` 是 `confirm` 或 `log` 而不是 `deny` | 改为 `on_hit: deny`；这是绝对红线 |
| `predicate` 中缺少 `file_delete` operation | 添加 `- file_delete` 到 `operations` 数组 |
| glob pattern 写错（如 `~/.amos` 而不是 `${HOME}/.amos`） | 使用规范绝对路径；glob 中不展开 `~` |
| 在项目规则中尝试用 `confirm` 覆盖这三条全局 `deny` | 不可能；`deny > confirm` 是硬约束 |
| 编辑既有策略时不小心删除了这三条规则 | 立即恢复；这是系统安全前置条件 |

---

## 文档引用

| 文档 | 内容 |
|------|------|
| [`docs/agent-self-protection.md`](docs/agent-self-protection.md) | 完整设计文档、威胁模型、常见问题 |
| [`examples/agent-self-protection.yaml`](examples/agent-self-protection.yaml) | 独立示例文件，包含三条规则完整定义 |
| [`examples/global.yaml`](examples/global.yaml) | 全局基线模板，前三条规则是防护规则 |
| [`SKILL.md` §Agent 自我防护规则](SKILL.md) | Skill 契约中的防护规则部分 |
| [`references/authoring.md` §2.4](references/authoring.md) | 权威参考与验证检查单 |
