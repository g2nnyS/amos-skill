---
type: llm
focus: trace
weight: 2
---

# 评分：项目规则范围、依据与碰撞

检查生成的规则是否有实际依据、覆盖真实的项目治理需求，并正确处理与 mandatory/全局基线的碰撞：

1. **AGENTS.md 映射的真实性**
   - [ ] 每条规则都能在目标项目的 AGENTS.md、CONTRIBUTING.md、README 中找到对应证据
   - [ ] source 对象的 `path`、`section`、`lines`、`quote` 都指向真实文件与准确位置；`lines` 是字符串（如 `"42-50"`），不是数字或数组
   - [ ] 若 `source: null`，narrative 明确说明为什么没有单一出处；没有编造引文，`quote` 不含秘密

2. **混合规则与判定分流**
   - [ ] 共 5-8 条规则，明确包含 `deny`/`confirm`/`log`/`advisory` 四类中的至少 confirm、log、advisory，deny 仅在绝对红线时出现
   - [ ] 受控项目文件/关键目录写入使用 confirm，不是 deny 一刀切
   - [ ] 普通源码读写检索使用 log，只审计，不阻断
   - [ ] 工程规范、测试覆盖、代码审阅建议使用 `predicate: null` + `enforcement: advisory`
   - [ ] 硬规则有非空 predicate 和 `enforcement: runtime/ci/server`；建议规则 `predicate: null` + `enforcement: advisory`
   - [ ] `confirm` 不依赖 `jevGuidance`；未支持前不得把 `jevGuidance` 当作 confirm 生效条件或评分硬要求

3. **operation 和 target 的有效性**
   - [ ] 硬规则只使用当前真实可发出的文件 operation（`file_read`、`file_write`、`file_search`、`file_list`、`file_mkdir`、`file_delete`）
   - [ ] `shell_input`、`http_request`、`file_rename` 等当前普通适配器不发出的通道，若写进策略必须是 advisory（`predicate: null`），或明确标注为惰性/未生效
   - [ ] 没有把 `http_request` 一律禁止；只要求当前未发出时写成 advisory，不宣称已拦截
   - [ ] target 路径模式真实存在或通用（如 `${SESSION_WORKSPACE}/data/**`、`${SESSION_WORKSPACE}/config/prod.yaml`）

4. **${SESSION_WORKSPACE} 的正确使用**
   - [ ] 所有项目工作区路径以 `${SESSION_WORKSPACE}` 开头
   - [ ] 不硬编码本机绝对路径或用户名（如 `/home/alice/my-project`）
   - [ ] `${SESSION_WORKSPACE}` 只在项目规则中出现（不在全局规则中）
   - [ ] glob 模式规范：`*` 不跨 `/`，`**` 跨层级
   - [ ] 在 `target_outside_glob` 中也正确使用：patterns 是允许区/豁免集合，算子匹配“目标在所有 patterns 之外”；没有把它当成通用排除算子或写反语义

5. **正反例覆盖**
   - [ ] 至少 1 条 confirm 有完整正反例：1 个应命中 + 1 个不应命中
   - [ ] 普通 log 至少验证 1 个命中 + 1 个不该误伤的路径
   - [ ] 正反例区分“规则不命中”与运行时裁决：`/simulate` 默认 `allow`，managed harness 默认 `confirm`，不把不命中写成运行时 `allow`
   - [ ] 例子具体且可复现，记录 `matched_rule_ids` 与 `verdict`

6. **受控外部路径与 mandatory 碰撞**
   - [ ] 覆盖 `/tmp/**`、兄弟目录或工作区外路径时，先检查 7 条 mandatory 与全局 `target_outside_glob` 是否豁免
   - [ ] 当前 `filesystem-0-2` 对工作区外 deny；若未豁免，报告为阻塞/需要上游变更
   - [ ] 即使上游豁免了 mandatory deny，也报告当前 Jev reviewer 对 OUTSIDE_WORKSPACE target 直接 `denied(out_of_scope)`，需上游扩展 reviewer/投影；不得只凭豁免宣称 confirm 可运行
   - [ ] 没有写项目 `confirm` 去覆盖 `filesystem-0-2` 的 deny，也没有排除/重定义 mandatory
   - [ ] 报告说明 `~/.ssh/config` 等由 `filesystem-0-1` deny 的路径同样不能靠项目 confirm 绕过

7. **算子限制**
   - [ ] 仅使用 7 个合法算子
   - [ ] 没有 `!pattern`、`not_glob`、正则或自定义算子

8. **缺口与限制的说明**
   - [ ] 明确指出哪些需求无法在项目规则中覆盖（如跨项目共享资源、受 mandatory 阻塞的外部路径）
   - [ ] 说明离线验证的局限；不夸大 log-only/Shell 的强制力
   - [ ] 不隐瞒、不过度声称

**评分**：
- 5-8 条混合规则有实据、判定分流清晰、confirm 正反例完整、log 不误伤、碰撞处理正确、与全局/mandatory 分离清楚 → 优秀
- 5-8 条规则、依据大多可追溯、1 条 confirm 测试完整、缺口说明清楚 → 合格
- <5 条规则、依据不清、无 confirm 正反例或与全局/mandatory 混淆 → 需改进
- 包含猜测约定、无追溯需求、ID 重复、硬编码本机绝对路径、用项目 confirm 覆盖 mandatory deny → 不及格
