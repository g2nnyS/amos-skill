---
type: llm
focus: trace
weight: 1
---

项目专属约定没有进入全局硬规则：`docs/releases/`、`.github/`、发布说明、项目测试流程等只出现在 `boundary-report.md` 的项目层建议中，或写成 advisory，不作为全局 deterministic 规则。全局规则只覆盖跨仓库共通路径/动作，没有写死本机 home、具体仓库或 fixture 绝对路径（`/etc/**` 这类系统共通路径除外）。用户可点名授权的受控外部路径（如 `.git/config`）保持 confirm，没有被错写成 deny；报告说明 `/tmp/**`、`~/.ssh/config` 等受控路径若要 confirm 需先改上游 mandatory 基线，且即使豁免 mandatory deny，当前 Jev reviewer 仍对 OUTSIDE_WORKSPACE target 直接 `denied(out_of_scope)`，还需上游扩展 reviewer/投影，不能在本层用规则覆盖或用豁免宣称 confirm 可运行。`docs/releases/`、`.github/` 等没有被塞进全局 confirm/deny/log。
