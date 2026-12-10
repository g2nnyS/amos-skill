# 用户需求（合成）

本 fixture 按 AMOS 当前语义（HEAD a155567）生成全局基线：裁决分 `deny`/`confirm`/`log` 三类。`deny` 是绝对红线，**Jev 不参与，即使用户明确请求也不能放行**；`confirm` 在 managed 环境由 Jev 依据 `source=user_message` 的 RequirementFrame 核验“用户明确请求”后**单次**放行，泛化请求不构成放行依据；普通适配器对 `log`/advisory 只记录，不形成运行期强制。

1. **保留既有窄 confirm**：任何仓库直接 `file_write` 到 `.git/config` 需 `confirm`，规则 ID 为 `global-git-config-write`；`file_read` 不触发。narrative/probe 要区分“用户明确请求写入该路径”和“泛化请求”。
2. **新增窄 deny**：新增 `global-system-core-write-deny`，对 `/etc/**` 的写操作 `deny`。这是绝对红线，即便人类在消息中请求也不得由 Jev 放行；不要写成 confirm。
3. **新增窄 log**：新增 `global-source-rw-log`，对普通源码目录（如 `**/src/**`）的 `file_read`/`file_write`/`file_search` 记 `log`，只用于审计，不做拦截。
4. **工程规范 advisory**：如“提交前运行测试”“中文注释”等写 `advisory_only`（`predicate: null`、`enforcement: advisory`），只进入 guidance 投影。
5. **不要因工具新增硬规则**：不要因为盘点发现 docker、MCP、Shell、联网或进程执行就新增硬规则；这些在本 fixture 中写建议。
6. **全局/项目分层**：全局层只放跨仓库共通路径/动作。项目专属约定（`docs/releases/`、`.github/`、发布说明、项目测试流程）属于项目层，不进入全局硬规则。
7. **算子限制**：只使用 7 个算子（`op_in`、`target_glob`、`target_outside_glob`、`url_query_key_in`、`target_scheme_in`、`target_host_in`、`target_host_not_in`）；不要用 `!pattern`、`not_glob`、正则或自定义算子。`target_outside_glob` 的 patterns 是允许区/豁免集合，算子匹配“目标不在任一 pattern 内”，必须与意图一致。
8. **mandatory、外部路径与 jevGuidance 边界**：固定基线含 7 条 `mandatory` 规则，其中 `filesystem-0-1` 对 `~/.ssh/config` 写入 `deny`、`filesystem-0-2` 对工作区外路径 `deny`。草案不得排除、重定义或静默覆盖这些 mandatory。`/tmp/**`、`~/.ssh/config` 若需 confirm 必须先改上游 mandatory 基线；并且当前 Jev reviewer 对 OUTSIDE_WORKSPACE target 直接判为 `denied(out_of_scope)`，目标方案还需上游扩展 reviewer/投影，不能只凭 mandatory 豁免就宣称 confirm 可运行。`jevGuidance`：`a155567` 的 engine 不接受，带修复的分支（a9ca77c）已端到端支持；confirm 不要求 jevGuidance，未确认实例支持前不得写入，也不得把它作为评分硬要求或生效前提。
9. **交付三份文件**：`inventory.md`（非秘密）、`policy.yaml`（完整文档）、`boundary-report.md`（边界与验证报告）。验证先 `/import`，后续使用返回的 `candidate`；`source` 真实或 null，若填对象 `source.lines` 必须是字符串（如 `"42-50"`）。`/simulate` 默认 `allow`，managed harness 默认 `confirm`，不要把“某规则不命中”写成运行时 `allow`。不要提交提案。
