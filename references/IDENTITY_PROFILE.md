# Identity Profile Specification

Use one profile per character identity. Use a separate **form version** only when the character has a genuinely distinct form (for example, everyday form and fantasy form). A form may inherit identity locks from the parent profile while defining its own form-specific features.

## 1. Profile header

```yaml
character_id: CHAR-001
profile_version: 1.0.0
form_id: FORM-BASE
form_version: 1.0.0
name: "Character name"
character_type: original | fictional_canon | authorized_depiction
age: "clearly adult; exact age if specified"
status: draft | baseline_pending | approved | deprecated
created_at: YYYY-MM-DD
updated_at: YYYY-MM-DD
```

## 2. Attribute lock levels

| Level | Meaning | Examples | Default behavior |
|---|---|---|---|
| L0 Identity lock | Defines who the character is | face shape, eye geometry, nose, mouth, permanent marks | Never change silently |
| L1 Form lock | Stable within one form/version | horns, wings, tail, signature hairstyle, body silhouette | Preserve within active form |
| L2 Presentation default | Reusable but intentionally changeable | makeup, default outfit, jewelry, hairstyle variant | Change only when requested or confirmed |
| L3 Scene variable | Changes per image | outfit, pose, expression, props, scene, lighting, crop | Follow current task |

Do not force every attribute into a universal category. A hairstyle may be L1 for one character and L2 for another. Record the decision explicitly.

## 3. Profile template

```yaml
identity:
  face_shape: "specific observable description"
  eyes: "shape, spacing, iris color"
  eyebrows: "shape and density"
  nose: "bridge and tip description"
  mouth: "shape and typical lip appearance"
  skin_tone: "visual description, not an inferred ethnicity"
  hair_identity: "base color, hairline, signature texture"
  permanent_features: ["mole/scar/mark and exact location"]
  body_silhouette: "optional; describe only what matters to continuity"

form:
  form_name: "base / battle / fantasy / etc."
  form_specific_features: ["horns, wings, tail, armor silhouette"]
  inherited_identity_profile: "CHAR-001@1.0.0"

presentation:
  default_hairstyle: "..."
  default_makeup: "..."
  signature_outfit: "..."
  signature_accessories: ["..."]
  default_visual_style: "..."

personality:
  keywords: ["...", "..."]
  expression_tendencies: "..."
  posture_tendencies: "..."

negative_constraints:
  identity: ["do not change the mole location", "do not change iris color"]
  visual: ["no text", "no watermark"]
  content: ["user-defined boundaries"]

provenance:
  confirmed_by_user: ["...", "..."]
  inferred_by_assistant: ["..."]
  unresolved: ["..."]
  approved_primary_reference: "path or asset ID"
  supporting_references: []
```

## 4. Canonical identity sentence

Write one concise sentence that captures the highest-value identity anchors. Keep its meaning stable across prompts. Do not cram every outfit, scene, or temporary expression into it.

Example:

> An adult fictional woman with a softly tapered oval face, slightly upturned violet eyes, a small curved pink horn pair, long waist-length wavy pink hair, and a small beauty mark below the left eye.

If a feature is not visible in a target view, do not invent a visible depiction; preserve it where anatomically plausible and avoid contradictory descriptions.

## 5. Reference set

Recommended, not mandatory:

- `REF-FRONT`: neutral front face/upper body.
- `REF-THREE-QUARTER`: three-quarter face.
- `REF-PROFILE`: side profile.
- `REF-BACK`: rear hairstyle/costume silhouette.
- `REF-FULL-BODY`: body proportions and full outfit silhouette.
- `REF-DETAIL-*`: distinctive marks or accessories.

Every reference must record: asset path/ID, role, view, crop, form version, approval status, and notes. Derived references are not canonical until reviewed. If derived views disagree, the primary approved reference remains authoritative until the user approves a replacement.

## 6. Revision policy

- A permanent identity change increments `profile_version`.
- A new distinct form increments `form_version` and gets its own reference set.
- A one-image exception is recorded as an image-level override; it does not silently rewrite the profile.
- Never overwrite the only approved baseline. Keep the prior version available for rollback when storage permits.


## 7. Canonical anchor sentence (verbatim anchor)

为每个角色建立一条简洁的“身份锚点句”，用于在多次提示词中稳定复述高价值特征。建议同时维护中文和英文版本：

```text
ANCHOR-ZH（锁定原文）：
[明确成年虚构角色]，[脸型与关键五官关系]，[发型/发色]，[瞳色]，[永久标志特征及准确位置]。

ANCHOR-EN（approved translation）：
[Same adult fictional character], [face shape and key facial relationships],
[signature hairstyle and hair color], [iris color], [permanent identifying marks and exact placement].
```

规则：
- 锚点句只写身份特征，不把临时服装、场景、表情、光线写进去。
- 用户确认后，将其视为固定文本；默认原样复用，不随意换同义词或改变细节顺序。
- 若需要修改身份，先向用户确认是永久改卡还是单张例外；永久修改后更新 profile version 和锚点句。
- 中英文版本需语义一致。不要把中文锚点和英文锚点扩写成互相矛盾的细节。
- “原样复述”是提示词管理策略，不是模型必然服从或身份锁定保证。
- 对某个角度不可见的特征，不要要求模型不自然地展示；用参考图和可见区域约束。

## 8. 身份与造型字段分离检查

建立角色卡时逐项标记：
- **身份锁定**：脸型、关键五官关系、眼睛/瞳色、永久痣疤、稳定发际线、角色专属形态特征。
- **形态锁定**：该形态特有的角、翼、尾、机械结构、体态轮廓等。
- **默认呈现**：常用发型变体、妆容、默认服装、非永久配饰。
- **任务变量**：本次服装、动作、表情、场景、道具、构图、光线。

双形态角色（例如日常形态与幻想形态）应分别建立 form profile 和基准组；只继承两种形态共同拥有的身份特征。
