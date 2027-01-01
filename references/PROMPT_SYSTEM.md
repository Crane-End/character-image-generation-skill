# Modular Prompt System

## 1. Prompt assembly order

Build prompts from task-specific modules rather than one universal paragraph:

1. **Task intent** — what image is being created and what success means.
2. **Identity anchors** — canonical face and permanent features.
3. **Form anchors** — form-specific silhouette/features.
4. **Reference instruction** — which supplied image controls identity, view, outfit, or pose.
5. **Change request** — the requested variable group(s).
6. **Scene and action** — location, action, interaction, narrative beat.
7. **Camera and composition** — view, crop, distance, lens feel, aspect ratio.
8. **Lighting and color** — direction, contrast, palette, atmosphere.
9. **Visual style** — photo, anime, illustration, 3D, etc.
10. **Quality constraints** — anatomy, clarity, text policy, output requirements.
11. **Negative constraints** — only relevant exclusions; avoid bloated generic lists.

The order is a default, not a law. Follow the target model's documented prompt conventions where they differ.

## 2. Change specification

Before writing the prompt, create a compact change contract:

```text
KEEP: face, eye color, permanent marks, active form, body silhouette
CHANGE: outfit (winter coat, scarf, gloves)
OPTIONAL DEPENDENCIES: hairstyle tucked into coat collar
DO NOT CHANGE: character age, identity, signature mark, visual style
VIEW: three-quarter, medium shot
REFERENCE: REF-THREE-QUARTER + approved primary baseline
```

If the user requests several related items together, group them into one change contract. If the request conflicts with a locked field, ask whether it is a permanent revision or a one-image exception.

## 3. Reference routing

| Target task | Preferred references |
|---|---|
| Front portrait | REF-FRONT + primary baseline |
| Three-quarter portrait | REF-THREE-QUARTER + primary baseline |
| Profile | REF-PROFILE + primary baseline |
| Back view / hairstyle | REF-BACK + REF-FULL-BODY |
| Full-body outfit | REF-FULL-BODY + closest face/view reference |
| Detail crop | relevant REF-DETAIL + closest face reference |
| Group image | each character's approved reference, clearly assigned per person |

Use only references supported by the platform. If multiple references cannot be supplied, prioritize the closest matching view. Never claim that text can substitute perfectly for an unavailable visual reference.

## 4. Model capability adapter

First identify what the current model/tool actually supports:

- reference image input;
- multiple reference images;
- image editing / inpainting;
- masks or region control;
- image-to-image strength or denoise controls;
- fixed seed;
- explicit aspect ratio or size controls.

Then adapt:

| Available capability | Recommended behavior |
|---|---|
| Multi-reference + edit | Use the closest view reference and preserve unrelated regions where supported |
| Single-reference | Use the closest view; keep prompt concise and avoid large simultaneous changes |
| Reference image only | State identity reference clearly; simplify pose and scene changes |
| No reference input | Explain lower expected consistency; use canonical anchor text and conservative view changes |
| Mask / inpainting | Restrict edits to requested regions; protect face/identity regions when possible |
| Seed control | Use for reproducibility only; a seed does not lock identity |

Never fabricate model-specific parameters, syntax, or capabilities. If unknown, state `not verified` and use generic prompt text.

## 5. Prompt template

```text
[TASK]
Create [one image / a contact sheet] of the same approved adult fictional character.

[IDENTITY — KEEP]
[Canonical identity sentence, verbatim where useful.]
[Permanent marks and active form anchors.]

[REFERENCE ROUTING]
Use [reference IDs] for identity and [reference ID] for the target view.
Do not reinterpret the character as a different person.

[CHANGE CONTRACT]
Change only: [requested primary variable group].
Preserve: [locked fields].
Allowed dependencies: [related changes, if any].

[SCENE / ACTION]
[Category item, setting, action, pose, emotional beat.]

[CAMERA / COMPOSITION]
[View, shot size, camera angle, framing, aspect ratio.]

[LIGHT / COLOR]
[Light direction, contrast, palette, atmosphere.]

[STYLE]
[Target style and rendering language.]

[QUALITY]
Clear readable face, coherent anatomy, natural hands, consistent accessories,
clean composition, no unintended text or watermark.

[NEGATIVE CONSTRAINTS]
[Only task-relevant exclusions.]
```

## 6. Bilingual prompts

Use bilingual prompts only when they improve the target model's understanding or are requested. Avoid duplicating long English and Chinese passages if they introduce conflicting synonyms. Keep identity wording consistent and translate for meaning, not word-for-word repetition.

## 7. Batch generation

- Define the batch dimension (for example, 4 scene variations or 4 camera views).
- Keep identity and unrelated dimensions constant.
- Assign each candidate a unique ID.
- Use contact sheets only if the image tool supports them; otherwise present candidates individually with labels.
- Do not imply that every candidate is independently generated if the tool returns a single composite image.


## 8. Canonical anchor reuse and bilingual output

When a canonical anchor sentence exists:
1. Insert the approved sentence verbatim in the identity block.
2. Add only task-relevant visible details after it; do not silently rewrite the anchor.
3. If bilingual output is requested or useful, present English and Chinese in matching blocks with the same facts and constraints.
4. Do not duplicate every sentence in two languages if the target model may interpret repetitions as competing instructions. Prefer one primary prompt language plus a concise translation/record.
5. Keep the prompt order stable where practical: identity → form/signature features → requested change → scene/action → camera/composition → lighting/color → style → quality/exclusions.

### Compact bilingual template

```text
[IDENTITY — KEEP]
EN: [approved English anchor sentence, verbatim]
中文：[已确认的中文锚点句，原样复述]

[FORM / SIGNATURE FEATURES]
EN: [features that define this active form]
中文：[当前形态的专属标志特征]

[CHANGE CONTRACT]
KEEP: [all locked identity and form attributes]
CHANGE: [requested primary variable group]
OPTIONAL DEPENDENCIES: [only changes required for visual coherence]
DO NOT CHANGE: [explicitly protected fields]

[SCENE / ACTION]
EN: [setting, action, emotional beat]
中文：[场景、动作、情绪]

[CAMERA / LIGHT / STYLE]
EN: [view, shot size, framing, light, palette, style]
中文：[视角、景别、构图、光线、色彩、风格]
```

## 9. One-variable rule: practical interpretation

“One change at a time” is a useful diagnostic default, not an absolute restriction. For a coherent task such as “winter street outfit in snowfall,” outfit + scene + weather may be one intentional task bundle. Record the bundle in `CHANGE`; keep unrelated identity fields locked. If a result fails, simplify the bundle into smaller tests to isolate the cause.

## 10. Composition and lighting references

Use `LIGHTING_COMPOSITION_GUIDE.md` for shot size, view, lighting recipes, framing, aspect ratio, and common visual risks. Use `PERSONALITY_VISUAL_MATRIX.md` to translate character traits into expression, posture, props, scene, and lighting. Both are optional decision aids; the identity profile and user request remain authoritative.
