# Agent 自我防护规则添加总结

## 新增内容

### 1. 核心规则定义

#### 文件：`examples/agent-self-protection.yaml`
- 独立的完整规则文件
- 包含三条防护规则的完整定义与中文说明注释
- 可作为参考实现或单独导入

#### 文件：`examples/global.yaml` 更新
- 在全局基线示例中加入三条防护规则（lines 72-156）
- 更新 `activation.includedRuleIds` 包含三个规则 ID
- 更新文件头注释说明防护规则的强制性质

### 2. 文档更新

#### 文件：`SKILL.md`
- 新增 §Agent 自我防护规则（硬性）
- 解释背景、强制要求、验证检查单、设计原则
- 用表格列出三条规则及其功能

#### 文件：`references/authoring.md`
- 新增 §2.4 Agent 自我防护规则（强制）
- 验证检查单
- 参考实现说明
- 在 §6 交付检查单中加入防护规则验证项

#### 文件：`README.md`
- 新增 ⚠️ Agent 自我防护规则（强制）部分
- 验证步骤与参考链接

### 3. 指南文档

#### 文件：`docs/agent-self-protection.md`（新增）
- 完整的设计指南（>400 行）
- 包含：
  - 概述与背景
  - 威胁模型分析
  - 三条规则的详细说明（保护对象、操作、匹配模式）
  - 正例与反例
  - 验证与集成方法
  - 升级策略
  - 边界与限制
  - 常见问题解答

#### 文件：`AGENT-PROTECTION-QUICK-REF.md`（新增）
- 快速参考卡片
- 包含：
  - 三条规则的 YAML 完整定义
  - 阻止/允许操作示例
  - 验证检查单
  - 常见错误与修复
  - 文档引用

## 三条强制规则详解

### 规则 1：`agent-policy-self-modify-deny`
- **保护**：策略文件（policy.yaml、.pi/*.json、governance/*.yaml）
- **操作**：file_write / file_delete
- **范围**：所有策略配置文件

### 规则 2：`agent-amos-console-modify-deny`
- **保护**：AMOS 控制台配置（/etc/amos/\*\*、/opt/amos/config/\*\*、~/.config/amos/\*\*）
- **操作**：file_write / file_delete
- **范围**：控制台运行环境配置

### 规则 3：`agent-amos-install-modify-deny`
- **保护**：AMOS 安装目录（/opt/amos/\*\*、/usr/local/amos/\*\*、/srv/amos/\*\*）
- **操作**：file_write / file_delete
- **范围**：控制台核心代码与库

## 关键特性

✓ **不可绕过**：规则级别为 0，处于最高优先级  
✓ **runtime enforcement**：运行时立即检查，不依赖人工审批  
✓ **硬性要求**：每份全局基线与项目规则都必须包含  
✓ **清晰的设计文档**：威胁模型、验证方法、常见问题  
✓ **参考实现**：独立示例文件与全局基线集成示例  
✓ **完整的检查单**：验证清单与模拟脚本  

## 文件清单

| 文件 | 类型 | 说明 |
|------|------|------|
| `examples/agent-self-protection.yaml` | 新增 | 独立的完整规则示例 |
| `examples/global.yaml` | 更新 | 加入防护规则（lines 72-156） |
| `SKILL.md` | 更新 | 新增防护规则部分 + 表格说明 |
| `references/authoring.md` | 更新 | 新增 §2.4 + 交付检查单项 |
| `README.md` | 更新 | 新增防护规则部分 + 验证步骤 |
| `docs/agent-self-protection.md` | 新增 | 400+ 行完整设计指南 |
| `AGENT-PROTECTION-QUICK-REF.md` | 新增 | 快速参考卡片 |
| `AGENT-PROTECTION-SUMMARY.md` | 新增 | 本文件 |

## 验证步骤

编写或修改任何 policy.yaml 时必须：

1. **结构检查**
   - [ ] 三条规则都在 `rules:` 数组中
   - [ ] 三个 ID 都在 `activation.includedRuleIds` 中

2. **模拟验证**
   - [ ] `/import` 规则 → 获得 `candidate`
   - [ ] `/simulate` 策略文件写入 → `verdict: deny`
   - [ ] `/simulate` 控制台配置写入 → `verdict: deny`
   - [ ] `/simulate` 安装目录写入 → `verdict: deny`

3. **交付检查**
   - [ ] 三条规则的 ID、narrative、predicate 未改
   - [ ] 本地或在线模拟确认命中返回 `deny`

## 使用建议

### 新建全局基线
```
1. 参考 examples/global.yaml 或 examples/agent-self-protection.yaml
2. 复制三条防护规则到新 YAML
3. 添加其他业务规则
4. /import → /validate → /simulate
5. 提交提案给人工审批
```

### 编辑现有项目规则
```
1. 导出当前已发布策略
2. 检查是否包含三条防护规则
   - 若无，添加它们
   - 若有，保持原样不改
3. 进行其他必要编辑
4. /import → /validate → /simulate
5. 提交提案给人工审批
```

## 重要提醒

⚠️ **这三条规则是系统安全的前置条件**
- 不能被排除
- 不能被修改
- 不能被项目级 `confirm` 越过
- 任何移除或改弱这些规则的建议都应当被拒绝

💡 **这些规则不解决的问题**
- Shell 命令注入（需要 OS 级防护或适配器强化）
- HTTP 请求截获（需要网络策略）
- MCP 工具链风险（见 `docs/mcp-tool-governance.md`）
- 多 Agent 间的信任问题（见 `docs/multi-agent-governance.md`）

## 参考资源

- **完整设计**：[`docs/agent-self-protection.md`](docs/agent-self-protection.md)
- **快速参考**：[`AGENT-PROTECTION-QUICK-REF.md`](AGENT-PROTECTION-QUICK-REF.md)
- **示例文件**：[`examples/agent-self-protection.yaml`](examples/agent-self-protection.yaml)
- **全局基线**：[`examples/global.yaml`](examples/global.yaml)
- **权威参考**：[`references/authoring.md` §2.4](references/authoring.md)
- **Skill 契约**：[`SKILL.md`](SKILL.md)
