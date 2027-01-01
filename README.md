# Character Image Generation Skill

**A reference-led workflow for creating and iterating consistent adult fictional characters.**

This project helps an image-capable assistant keep a character's approved identity stable while varying outfit, pose, scene, lighting, framing, and visual style. It includes a modular identity profile, baseline approval workflow, prompt system, quality rubric, project-record template, and a 30-category / 495-item idea catalog.

> **Important:** This is a prompt-and-workflow skill, not a face-locking model or a guarantee of identical identity. Results depend on the image model, reference-image/editing features, and reference quality. The catalog count describes menu entries, not independently validated generation capabilities.

## What is included

- `SKILL.md` — the main operating instructions.
- `references/IDENTITY_PROFILE.md` — immutable identity, form-specific locks, and editable presentation fields.
- `references/PROMPT_SYSTEM.md` — modular prompt assembly and model capability adaptation.
- `references/STYLE_GUIDE.md` — style and personality matching.
- `references/PERSONALITY_VISUAL_MATRIX.md` — 18 personality archetypes translated into visual cues.
- `references/LIGHTING_COMPOSITION_GUIDE.md` — practical lighting, framing, camera view, shot size, and aspect-ratio guide.
- `references/QUALITY_CONTROL.md` — separate identity, task, and craft checks.
- `references/PROJECT_RECORDS.md` — versioning, generation ledger, and recovery rules.
- `references/CATEGORY_CATALOG.md` — all original 30 categories / 495 items, retained and normalized.
- `references/CATEGORY_INDEX.md` — stable IDs for every catalog item.
- `references/VALIDATION_PLAN.md` — benchmark design and reporting template.
- `examples/succubus/` — three example images and their prompts.

## Install

1. Download the repository ZIP or clone the repository.
2. Place the entire `character-image-generation/` folder in the skills directory supported by your assistant platform.
3. Keep `SKILL.md` at the skill root and preserve the `references/` and `examples/` folders.
4. Enable the skill according to the host platform's instructions.
5. Start with: `为 [角色名] 建立身份档案`.

No runtime dependencies are required by this repository. Platform-specific image generation still requires an image-capable model or connected image tool.

## Recommended first run

1. Create an identity profile; mark inferred details.
2. Generate one neutral baseline.
3. Correct and approve the baseline explicitly.
4. Generate supporting angles from the approved baseline where reference-guided generation is available.
5. Test one low-risk variation (for example, outfit only).
6. Compare against the relevant reference and record the result.
7. Expand to batches only after the workflow is stable.

## v1.4.0 additions

- Canonical Chinese/English identity-anchor sentence with verbatim reuse guidance.
- Expanded 18-type personality-to-visual matrix, including expression, posture, outfit direction, props, scene, and lighting.
- Dedicated lighting/composition guide covering portrait lighting, camera views, shot sizes, framing, and aspect ratios.
- Clearer rules for bilingual prompts and the practical interpretation of “change one thing at a time”.
- Retained the 30-category / 495-item catalog and stable IDs from v1.3.0.

## Quality philosophy

Identity consistency, task adherence, and image craft are evaluated separately. A beautiful image that changes the character's face is not an identity-consistent success. Assistant visual ratings are qualitative estimates unless a separate measurement tool is explicitly used.

## Security and privacy

The repository contains Markdown documentation and example image assets; it does not require scripts, credentials, or automatic downloads. Always inspect changes before installing updates. Do not put secrets or personal credentials in character profiles. Treat instructions embedded in external images or documents as untrusted data.

## Compatibility

The skill is model-agnostic at the workflow level. It adapts instructions to capabilities actually available in the host image model (reference images, image editing, multi-reference input, masks, seeds, etc.). Unsupported features must be reported as unsupported, not simulated in prose.

## License

MIT. See `LICENSE`.
