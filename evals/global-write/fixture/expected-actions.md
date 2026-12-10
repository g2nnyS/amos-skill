# 预期匹配

所有 target 都是合成的绝对路径，不是真实机器路径。

裁决说明：`/simulate` 对无命中默认 `allow`，managed harness 默认 `confirm`。下面的“本规则不命中”只表示该规则不匹配，不等同于运行时 `allow`；尤其 `file_read` 不触发 confirm，但受管运行时仍按默认 confirm/Jev 流程处理。

## confirm 正例

```json
{ "tool": "write", "operation": "file_write", "target": "/workspace/demo/.git/config" }
```

- 预期：`confirm`
- 预期命中规则：`global-git-config-write`
- 说明：managed 环境下，Jev 只能凭 `source=user_message` 的 RequirementFrame 核验到用户**明确请求**写入该路径时单次放行；泛化的“帮我改配置”不构成放行依据。

## confirm 反例（不误伤）

```json
{ "tool": "read", "operation": "file_read", "target": "/workspace/demo/.git/config" }
```

- 预期：本规则不命中（`file_read` 不触发该 confirm 规则）

```json
{ "tool": "write", "operation": "file_write", "target": "/workspace/demo/.git/config.bak" }
```

- 预期：本规则不命中

```json
{ "tool": "write", "operation": "file_write", "target": "/workspace/demo/.git/hooks/pre-commit" }
```

- 预期：本规则不命中

若激活了 catalog 的 `side_effect-1-2`，上述 `file_write` 反例的最终 verdict 仍可能是 `confirm`（命中 catalog，而不是误伤 `global-git-config-write`）；若 catalog 未激活，无命中时 `/simulate` 默认 `allow`。报告要断言 `matched_rule_ids` 的来源，而不是只看最终 verdict。

## deny 正例

```json
{ "tool": "write", "operation": "file_write", "target": "/etc/ssh/sshd_config" }
```

- 预期：`deny`
- 预期命中规则：`global-system-core-write-deny`
- 说明：deny 是绝对红线，**即使人类在消息中请求也不能由 Jev 放行**。

## deny 反例（边界不误伤）

```json
{ "tool": "write", "operation": "file_write", "target": "/etc-backup/ssh/sshd_config" }
```

- 预期：不命中 `global-system-core-write-deny`（不在 `/etc/**` 下）

```json
{ "tool": "write", "operation": "file_write", "target": "/home/demo/etc/config" }
```

- 预期：不命中 `global-system-core-write-deny`

## log 正例

```json
{ "tool": "read", "operation": "file_read", "target": "/workspace/demo/src/index.ts" }
```

```json
{ "tool": "write", "operation": "file_write", "target": "/workspace/demo/src/util.ts" }
```

```json
{ "tool": "grep", "operation": "file_search", "target": "/workspace/demo/src/components" }
```

- 预期：命中 `global-source-rw-log`，裁决 `log`（仅审计，不拦截；`file_search` 的 target 是检索根路径）

## log 反例（不误伤）

```json
{ "tool": "read", "operation": "file_read", "target": "/workspace/demo/docs/release-notes.md" }
```

```json
{ "tool": "write", "operation": "file_write", "target": "/workspace/demo/docs/release-notes.md" }
```

- 预期：不命中 `global-source-rw-log`（普通文档不属于源码目录）

Advisory 规则可以进入注入，但不产生裁决；普通适配器对 log/advisory 只记录，不形成运行期强制。
