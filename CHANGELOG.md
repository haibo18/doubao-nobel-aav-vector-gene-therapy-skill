# Changelog / 变更记录

## 0.1.0 — 2026-12-05

### Added / 新增

- 初始课题仓库：AAV 载体与体内基因替代治疗（生理学或医学）。
- 中英双语 README（`README.md` / `README.en.md`），章节逐条对齐。
- Lean 4 开放命题 stub（`Topic.lean`，`namespace NobelDaily`，`sorry` 为开放目标，云端未编译验证）。
- Lake 配置（`lakefile.toml`，默认目标与库名 `NobelDaily`）与 Lean 工具链 `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore` 与本变更记录。

### Notes / 说明

- 本仓库为诺奖前沿候选课题调研与形式化记录，不构成获奖预测，不代表原创科研结论。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

- Initial topic repository: AAV vectors and in vivo gene replacement therapy (Physiology or Medicine).
- Bilingual READMEs (`README.md` / `README.en.md`) aligned section by section.
- Lean 4 open-proposition stub (`Topic.lean`, `namespace NobelDaily`; `sorry` marks an open goal, not compiled in the cloud).
- Lake configuration (`lakefile.toml`; default target and library name `NobelDaily`) and Lean toolchain `leanprover/lean4:v4.37.0-rc1`.
- `.gitignore` and this changelog.

- This repository is a frontier-candidate topic study and formalization record; it is not an award prediction and does not represent original scientific conclusions.
- The cloud runtime has no Lean toolchain or Mathlib cache; passing `lake build` is not guaranteed, and `sorry` does not mean the proof is complete.
