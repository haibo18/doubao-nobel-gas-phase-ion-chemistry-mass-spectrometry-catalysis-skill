# Changelog / 变更日志

## 0.1.0 — 2026-12-08 (Asia/Shanghai)

### Added / 新增
- Initial public topic repository for the chemistry candidate: gas-phase ion
  chemistry and mass-spectrometric reaction mechanisms (Helmut Schwarz).
- 化学候选课题初始公开仓库：气相离子化学与质谱反应机理（Helmut Schwarz）。
- Bilingual README: `README.md` (Chinese) and `README.en.md` (English), aligned
  section by section.
- 双语 README：`README.md`（中文）与 `README.en.md`（英文），章节逐条对齐。
- Lean 4 open-problem stub `Topic.lean` under `namespace NobelDaily`.
- Lean 4 开放命题 stub `Topic.lean`，位于 `namespace NobelDaily`。
- Lake configuration `lakefile.toml`, toolchain `lean-toolchain`, `.gitignore`.
- Lake 工程配置 `lakefile.toml`、工具链 `lean-toolchain`、`.gitignore`。

### Notes / 说明
- The `sorry` in `Topic.lean` is an open goal, not a completed proof; the cloud
  runtime has no Lean toolchain or Mathlib cache, so `lake build` is not verified.
- `Topic.lean` 中的 `sorry` 为开放目标，并非已完成证明；云端无 Lean 工具链与
  Mathlib 缓存，未验证 `lake build`。
- "Potential laureate" status is a topic-selection judgement, not a prize
  prediction, and does not represent original research.
- "有望获奖"为选题判断，不构成获奖预测，不代表原创科研成果。
