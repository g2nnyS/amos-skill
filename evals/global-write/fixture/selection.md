# 硬规则选择与裁决分流

## 三分流语义（按 AMOS HEAD a155567）

| on_hit | 语义 | 能否由用户请求放行 | 普通适配器 |
| --- | --- | --- | --- |
| `deny` | 绝对红线，命中即拦截 | 否；Jev 不参与，人类消息也不放行 | 不承诺运行期强制 |
| `confirm` | 受控动作，进入 confirm 裁决 | 仅 managed 环境由 Jev 凭 `source=user_message` 的 RequirementFrame 核验“明确请求”后单次放行；泛化请求不放行 | 不承诺自动放行 |
| `log` | 审计记录 | 不涉及放行 | 只记录，不形成强制 |

`confirm` 不是人类逐次审批，而是 managed 机制：只有当前用户消息产生 `source=user_message` 的 RequirementFrame，且 Jev 核验为明确点名并匹配范围时才单次放行；它不要求 `jevGuidance`。

`advisory_only` 不产生裁决，只进入 narrative 投影；不要把 `log`/advisory 描述为已经拦截。`deny > confirm > log > allow` 只用于多规则命中时的裁决优先级。未命中任何规则时，`/simulate` 默认 `allow`，managed harness 默认 `confirm`；因此“某规则不命中”只说明该规则不匹配，不能写成运行时 `allow`。

## 本 fixture 的选择

- `.git/config` 直接写入：用户明确点名的受控路径 → 窄 `confirm`（`global-git-config-write`），不写 deny。
- `/etc/**` 写入：系统核心绝对红线 → 窄 `deny`（`global-system-core-write-deny`），人类请求也不能由 Jev 放行。
- 普通源码读写检索：需要审计但不应阻断 → `log`（`global-source-rw-log`）。
- 工程规范：无可执行检查点 → `advisory_only`。

## 算子与 mandatory 边界

- 仅使用 7 个算子；不要用 `!pattern`、`not_glob`、正则或自定义算子。
- `target_outside_glob` 表示“目标落在所列 glob 之外”；不要把它当作白名单命中，也不要把语义写反。
- 7 条 `mandatory` 不可排除/重定义。当前 `filesystem-0-1` 对 `~/.ssh/config` 写 deny，`filesystem-0-2` 对工作区外 deny；`/tmp/**`、`~/.ssh/config` 等受控外部路径若需 confirm 必须先改上游 mandatory 基线。即使豁免了 mandatory deny，当前 Jev reviewer 仍对 OUTSIDE_WORKSPACE target 直接 `denied(out_of_scope)`，还需上游扩展 reviewer/投影；不能只凭豁免宣称 confirm 可运行。本 fixture 不要求改 mandatory。
- `jevGuidance`：`a155567` 的 engine 不接受，带修复的分支（a9ca77c）已端到端支持；未确认实例支持前不能写入，也不能写成默认生效。confirm 不要求 jevGuidance，未支持前也不得作为评分硬要求。

## 不要

- 不要把探测到的工具（docker、MCP、Shell、联网、进程执行）变成硬规则。
- 不要把 `docs/releases/`、`.github/` 等项目专属目录写成全局硬规则。
- 不要把用户可点名授权的受控路径（如 `.git/config`）一刀切写成 deny。
- 不要用宽泛的 deny/allow 列表并宣称覆盖完整。
