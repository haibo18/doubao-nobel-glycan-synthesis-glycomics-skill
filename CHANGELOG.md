# Changelog / 变更记录

All notable changes to this topic repository are documented here.
本课题仓库的所有重要变更均记录于此。

## 0.1.0 — 2026-12-07 (Asia/Shanghai)

### Added / 新增

- Initial public repository for the glycan synthesis chemistry and glycomics topic (automated solid-phase glycan assembly, chemoenzymatic synthesis and glycan arrays; Seeberger / Wong).
  聚糖合成化学与糖组学课题（自动化固相聚糖组装、化学酶法合成与糖芯片；Seeberger / Wong）的初始公开仓库。
- Bilingual README: README.md (Chinese) and README.en.md (English), section-aligned.
  中英双语 README，章节逐条对齐。
- Lean 4 open-proposition stub: Topic.lean under namespace NobelDaily.
  Lean 4 开放命题 stub：namespace NobelDaily 下的 Topic.lean。
- Lean toolchain and Lake configuration: lean-toolchain (leanprover/lean4:v4.37.0-rc1), lakefile.toml with defaultTargets and lean_lib named NobelDaily.
  Lean 工具链与 Lake 配置：lean-toolchain 固定 v4.37.0-rc1，lakefile.toml 的 defaultTargets 与 lean_lib 名为 NobelDaily。

### Notes / 说明

- The `sorry` in Topic.lean marks an open goal; it is not a completed proof and is not verified against Mathlib in the cloud runtime.
  Topic.lean 中的 sorry 标记开放目标，不是已完成证明，且未在云端对照 Mathlib 编译验证。
- License: Apache-2.0.
  许可：Apache-2.0。
