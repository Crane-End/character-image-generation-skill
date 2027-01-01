# Character Image Generation Skill

## 中文介绍

**一套基于生命周期的成人虚构人物创作工作流：创建、维护、评估、恢复，换场景尽量不换脸。**

这个项目不只是提示词集合。它覆盖人物建档、身份档案、基准图确认、参考图管理、受控生成、失败恢复、质量审核、作品准入、项目台账和中断恢复。

> **能力边界：** 这是文档与工作流 skill，不是锁脸模型，不能保证像素级一致或跨模型一致。实际效果取决于生图工具、参考图、编辑功能和任务难度。

核心能力：

- 身份档案四级锁定 + 规范锚点句
- 主基准图确认 + 派生参考图审核
- 模块化提示词 + 模型能力适配
- 18 型性格视觉矩阵 + 光线构图指南
- 失败分类 F01–F12、定向重试、D0–D6 降级阶梯
- 身份、任务、工艺三项独立质量检查
- 规范资产状态（带中文标签），状态与用途分开
- 正式示例与参考图的准入门槛
- 唯一 ID + 生成/失败/资产三本台账
- 项目快照，中断后可恢复
- 30 大类 / 495 条目录，稳定 ID

当前版本：**v1.5.2**（2027-01-01）。示例彩蛋在 `examples/succubus/`，同一人物绯樱七张图，提示词全公开。

---

**A lifecycle-based workflow for creating, maintaining, evaluating, and resuming consistent adult fictional characters.**

This project is designed as more than a prompt collection. It covers character intake, identity profiling, baseline approval, reference management, controlled generation, failure recovery, quality review, asset admission, project records, and interruption recovery.

> **Capability boundary:** This is a documentation and workflow skill, not a face-locking model. It cannot guarantee pixel-identical identity or cross-model consistency. Actual results depend on the image tool, references, supported editing features, and task complexity.

Current version: **v1.5.2** (2027-01-01). See `CHANGELOG.md`.

## Core capabilities

- Identity profile with four lock levels and canonical anchor wording.
- Primary baseline approval and derived reference review.
- Modular prompt system with model capability adapter.
- 18-type personality-to-visual matrix and lighting/composition guide.
- Failure taxonomy, targeted retry rules, and staged degradation.
- Separate identity, task, and craft quality checks.
- Canonical asset statuses with Chinese labels; asset status is kept separate from intended role.
- Formal admission gate for official examples and references.
- Unique IDs and generation, failure, and asset ledgers.
- Project snapshots and recovery after interruption.
- 30 categories / 495 catalog entries with stable IDs.

## Repository map

- `SKILL.md` — core runtime instructions and stage gates.
- `references/IDENTITY_PROFILE.md` — identity locks, forms, anchors, and references.
- `references/PROMPT_SYSTEM.md` — prompt assembly and capability adaptation.
- `references/PERSONALITY_VISUAL_MATRIX.md` — personality-to-visual mapping.
- `references/LIGHTING_COMPOSITION_GUIDE.md` — lighting, camera, framing, and aspect ratio.
- `references/STYLE_GUIDE.md` — style matching.
- `references/QUALITY_CONTROL.md` — failure handling, quality gates, example admission.
- `references/PROJECT_RECORDS.md` — IDs, ledgers, snapshots, and recovery.
- `references/WORKFLOW_TEMPLATES.md` — copy-ready templates and filled examples.
- `references/CATEGORY_CATALOG.md` / `CATEGORY_INDEX.md` — 30 categories / 495 entries.
- `references/VALIDATION_PLAN.md` — benchmark protocol.
- `examples/succubus/` — seven example images of one character （绯樱）: three originals plus four Kirito-generated views (baseline, side, daily outfit, dusk terrace) with identity wording and admission notes.
- `examples/project-ledger/` — illustrative generation, asset, and failure ledger CSV files.
- `templates/` — blank snapshot and ledger templates ready to copy.

## Quick start

1. Ask: `为 [角色名] 建立身份档案`.
2. Confirm identity locks and mark inferred details.
3. Generate a neutral baseline and obtain explicit user approval.
4. Create only relevant derived references; review each one.
5. For each task, write a KEEP / CHANGE / OPTIONAL / DO NOT CHANGE contract.
6. Generate candidates and record all outcomes.
7. Diagnose failures before targeted retries.
8. Apply quality and admission gates before promoting any asset.
9. Update the ledger and project snapshot at milestones.

## Operational principles

- A generated image is a candidate, not automatically an approved asset.
- A user-selected artwork is not automatically a valid identity reference.
- A failure must produce a diagnosis and a changed retry strategy.
- A retry limit prevents endless attempts; default is one initial attempt plus two targeted retries.
- An official example requires provenance, quality gates, and explicit user approval.
- Project recovery uses verified files and records only. Missing assets must be disclosed.

## Asset status vocabulary

Use the canonical values `CANDIDATE`, `REVIEWED`, `USER_SELECTED`, `APPROVED_REFERENCE`, `APPROVED_EXAMPLE`, `SELECTED_ARTWORK`, `REJECTED`, `FAILURE_CASE`, `SUPERSEDED`, and `ARCHIVED`. Chinese meanings and the distinction between status and intended asset role are defined in `references/PROJECT_RECORDS.md`. Do not substitute aliases such as `REVIEW_PASSED` or `FORMAL_REFERENCE`.

## Quality thresholds

The suggested 8/10 identity and craft thresholds are internal editorial criteria for example admission, not biometric scores or scientific measurements. The skill reports assistant visual estimates as estimates and names any external tool used for actual measurements.

## Install

1. Download the ZIP or clone the repository.
2. Place the complete `same-face-character/` folder (formerly `character-image-generation/`) in the skill directory supported by your assistant platform.
3. Preserve `SKILL.md`, `references/`, and `examples/`.
4. Enable the skill using the host platform's instructions.

No runtime dependencies or automatic network downloads are required. Image generation requires an image-capable host model/tool.

## Validation and known limits

The repository's structure, documentation, category index, and ZIP integrity can be checked locally. This release does not claim that all 495 catalog entries have been tested. No cross-model generation stress test or biometric identity measurement is included.

## License

MIT. See `LICENSE`.
