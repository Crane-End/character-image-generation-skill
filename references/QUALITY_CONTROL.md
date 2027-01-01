# Quality Control, Failure Recovery, and Asset Admission

## 1. Three independent quality axes

Do not collapse all quality into one score. Assess only what is visible and relevant to the task.

### A. Identity consistency

Check:
- face shape and facial feature relationships;
- eye shape, spacing, iris color, brows, nose, and mouth;
- hair identity, hairline, and signature texture;
- permanent marks and form-specific features;
- body silhouette only when visible and relevant.

### B. Task adherence

Check:
- requested changes are present;
- locked attributes are preserved;
- view, crop, pose, and composition match;
- scene, props, output format, and exclusions match.

### C. Image craft

Check:
- anatomy and spatial coherence;
- lighting and color control;
- composition and visual hierarchy;
- detail and rendering consistency;
- artifacts in hands, face, text, edges, and accessories.

Scores, if used, are structured visual estimates, not biometric measurements. Label them `assistant visual estimate`. Avoid false decimal precision. Do not compare scores across models as if they were calibrated on a common scale.

## 2. Hard-fail gates

A candidate cannot pass the relevant gate if:
- a user-locked identity feature is visibly changed;
- the character's identity is clearly different;
- a permanent mark, iris color, or signature form feature is missing or replaced where it should be visible;
- group-image identities are swapped;
- the requested primary change is absent;
- a prohibited element is introduced;
- the output is corrupted or unusable for its intended purpose.

Aesthetic quality never overrides a hard failure.

## 3. Decision labels

Use one overall disposition, plus separate axis results:

- `ACCEPT`: no hard failure; all required axes meet the task's bar.
- `ACCEPT_WITH_NOTE`: usable with a disclosed, non-critical deviation.
- `RETRY`: a specific, plausibly correctable failure exists.
- `ESCALATE`: repeated failure, unresolved conflict, missing capability, or model limitation.
- `REJECT`: unusable or violates a hard requirement.
- `NOT_ASSESSED`: insufficient image/reference access.

## 4. Failure taxonomy

Use one or more IDs. Add a short evidence note; do not assign a code without observing the problem.

| Code | Failure | Typical symptoms | First corrective action |
|---|---|---|---|
| F01 | Identity drift | Face/eye/hair identity changes | Re-route to closest approved face reference; simplify scene |
| F02 | View/angle drift | Requested view distorts or changes features | Use matching view reference; reduce angle change |
| F03 | Reference conflict | Different refs disagree | Remove redundant/conflicting refs; keep primary baseline authoritative |
| F04 | Outfit mismatch | Garment, color, structure wrong | Specify silhouette/material/key components; isolate outfit task |
| F05 | Pose/anatomy | Limbs, hands, joints, balance fail | Simplify pose; use less occlusion; supported edit if available |
| F06 | Composition/crop | Wrong shot size, cut-off, framing | State subject placement, crop boundaries, aspect ratio |
| F07 | Style drift | Rendering style changes unexpectedly | Use approved style reference or reduce style adjectives |
| F08 | Scene/lighting contamination | Scene color changes identity appearance | Separate identity colors from environmental light; neutralize light |
| F09 | Accessory/signature loss | Signature item disappears or mutates | Add a targeted feature constraint and matching detail ref |
| F10 | Text/render artifact | Unwanted text, watermark, malformed detail | Remove unnecessary text; use tool-supported cleanup if available |
| F11 | Model/tool limitation | Repeated failure despite controlled simplification | Change supported workflow/model or stop |
| F12 | Instruction ambiguity | Competing requirements or unclear priority | Clarify the change contract before another attempt |

## 5. Failure recovery and staged degradation

Default limit: initial attempt plus **two targeted retries**. The user may request a different limit, but explain cost/quality trade-offs.

For every failure:
1. Assign failure code(s) and cite visible evidence.
2. Identify the likely cause and confidence (`high / medium / low`).
3. Select one primary corrective action.
4. Record what changed from the previous attempt.
5. Retry only if a meaningful change is possible.

Recommended degradation ladder for identity or composition failures:

| Level | Strategy | Use when |
|---|---|---|
| D0 | Original task | First attempt |
| D1 | Re-route to closest approved reference; remove irrelevant refs | Wrong/mixed reference influence |
| D2 | Simplify crop or shot size (e.g. full-body → half-body) | Face is too small or hard to preserve |
| D3 | Reduce angle, pose, expression, and occlusion complexity | Complex geometry causes drift |
| D4 | Simplify scene, lighting, and simultaneous changes | Too many variables compete |
| D5 | Use edit/inpainting/mask or another verified supported workflow | Local correction is feasible and tool supports it |
| D6 | Stop, disclose limitation, and ask user to choose a compromise or alternate tool | Repeated failure or capability ceiling |

The ladder is diagnostic, not a requirement to apply every level. Do not reduce the user's core request without telling them. A compromise result must be labelled as such.

**Retry discipline:** do not change several unrelated factors at once. If a coherent task bundle fails, split it into smaller tests to isolate the cause. Do not merely add adjectives to an unchanged prompt.

## 6. Example-library admission gate

Distinguish candidate generation, quality acceptance, user selection, and official example admission.

### Required gates for an official example

1. **Identity gate:** no hard-fail; recommended project threshold ≥8/10 when the project uses 10-point ratings.
2. **Craft gate:** recommended project threshold ≥8/10.
3. **Task gate:** requested change and required format are satisfied.
4. **Provenance gate:** prompt, reference IDs/versions, model/tool, date, and relevant settings are recorded to the extent available.
5. **Review gate:** failure history is not concealed; the selected candidate is identifiable.
6. **User approval gate:** user explicitly approves the image for the intended reference/example role.

These 8/10 thresholds are internal editorial criteria, not scientific or biometric standards. If the user prefers a different threshold, record the project-specific policy.

### Admission outcomes

- `APPROVED_EXAMPLE`: passes all applicable gates and user approved.
- `APPROVED_REFERENCE`: user explicitly approves it as an identity/style/view reference; must also pass relevant identity checks.
- `SELECTED_ARTWORK`: user selected it as a final artwork, but it is not necessarily suitable as an identity reference.
- `PROVISIONAL`: promising but missing approval or provenance.
- `REJECTED`: fails a hard gate or user rejects it.
- `FAILURE_CASE`: retained for diagnosis, never presented as a successful example.

A beautiful scene image may be `SELECTED_ARTWORK` but not `APPROVED_REFERENCE` if the face is partially hidden or distorted. A technically clean image is not canonical until the user approves it.

### Example set integrity

- Keep successful and failed attempts distinguishable.
- Do not publish only selected successes as a measured success rate.
- For benchmark claims, disclose total attempts, accepted count, model/tool, references, and test scope.
- Mark untested catalog categories `NOT_TESTED`; never imply all 495 entries have been validated.

## 7. Batch metrics

Report separately:
- identity pass rate = candidates passing identity gate / candidates assessed;
- task pass rate = candidates meeting task gate / candidates assessed;
- craft pass rate = candidates meeting craft gate / candidates assessed;
- final usable rate = candidates passing all required gates / candidates assessed.

Formula: `rate = numerator / denominator × 100%`.

Always show numerator and denominator (e.g. `8/10 = 80%`) and identify exclusions or unassessed candidates. A target such as 80% can be a project KPI, not a universal guarantee.

## 8. Evidence labels

- `USER_CONFIRMED`: explicit user approval or correction.
- `ASSISTANT_VISUAL_ESTIMATE`: assistant's qualitative assessment of visible images.
- `TOOL_MEASURED`: named external tool/metric actually used.
- `NOT_ASSESSED`: missing reference, image access, or evidence.

Never state a face-similarity percentage unless a real named measurement system produced it and its limitations are disclosed.

## 9. Review record template

```text
Candidate ID:
Character / form / profile version:
Reference IDs and versions:
Model/tool:
Settings actually used:
Identity: PASS / REVIEW / FAIL / NOT_ASSESSED — evidence:
Task adherence: PASS / REVIEW / FAIL / NOT_ASSESSED — evidence:
Image craft: PASS / REVIEW / FAIL / NOT_ASSESSED — evidence:
Scores (if used): identity __/10; craft __/10; task __/10
Assessment type:
Failure code(s):
Likely cause and confidence:
Retry level/action:
Disposition:
User decision:
Asset status:
```

## Failure worked examples 失败案例示例（按正式分类编号）

以下案例是对 F01–F12 正式故障分类的具体说明，不另行创建或改写故障编号。一个案例可同时命中多个代码，但必须以实际可观察证据为准。

- **F01 身份漂移**：face rounder than primary reference; scene、outfit、light 同时变化 → 回退为单变量修改，并逐字重申身份锚点。
- **F02 角度失控**：profile jawline broke → 改用半身构图，并提供已批准的 profile reference。
- **F03 参考图冲突**：主参考与风格/视角参考给出互相矛盾的发色或脸型 → 移除冗余冲突参考，以主基准图为身份权威来源。
- **F04 服装错误**：knit dress became shirt dress → 明确面料、领口、袖型、长度和闭合结构，仅修改服装。
- **F05 姿态/解剖问题（含手部异常）**：crossed arms merge into torso，或 holding cup 出现多余手指 → 简化动作、减少遮挡；必要时将手移出画面并裁切至胸像。
- **F06 构图错误**：full-body request returned bust crop → 优先重申景别、主体完整范围和画幅比例。
- **F07 风格漂移**：photoreal request returned anime-like → 重申风格锚点并使用合适的风格参考，身份字段保持不变。
- **F11 模型/工具能力限制**：经过三次有实质变化的定向尝试，profile view 仍持续破坏面部结构 → 停止重复重试，说明能力边界，并提出更接近的视角或经验证的替代工具/流程。

**F08 仍专指场景/光线污染**，例如环境色温导致角色固有发色看起来改变；不得用 F08 代替模型能力不足。每条真实失败记录都应包含可见证据、疑似原因、置信度、单一主要改动和重试结果。
