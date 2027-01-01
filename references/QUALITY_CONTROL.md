# Quality Control and Acceptance Rubric

## 1. Three independent dimensions

Do not collapse all quality into one score. Evaluate each dimension separately and explain the evidence.

### A. Identity consistency (0–100 heuristic)

| Criterion | Weight |
|---|---:|
| Face shape and facial feature relationships | 35 |
| Eye shape, iris color, brows, nose, mouth | 25 |
| Hair identity and hairline | 15 |
| Permanent marks / form-specific signature features | 15 |
| Body silhouette where visible and relevant | 10 |

### B. Task adherence (0–100 heuristic)

| Criterion | Weight |
|---|---:|
| Requested change is present | 35 |
| Locked attributes are preserved | 35 |
| View, crop, pose, and composition match | 20 |
| Scene, props, and output format match | 10 |

### C. Image craft (0–100 heuristic)

| Criterion | Weight |
|---|---:|
| Anatomy and spatial coherence | 30 |
| Lighting and color control | 20 |
| Composition and visual hierarchy | 20 |
| Detail quality and rendering consistency | 20 |
| Artifact control (hands, face, text, edges) | 10 |

**These are structured visual estimates, not calibrated biometric scores.** If no external image-comparison tool is used, label them `assistant visual estimate`. Do not report decimal precision or imply objective measurement.

## 2. Hard-fail conditions

A candidate fails identity acceptance regardless of aesthetic quality if it changes a user-locked feature, such as:

- face identity is visibly different;
- iris color or permanent mark changes;
- signature form feature is missing or replaced;
- a group image assigns one character's identity to another person.

A candidate fails task acceptance if the requested change is absent or a prohibited element is introduced.

## 3. Suggested decision bands

Use as workflow guidance, not universal scientific thresholds:

- `Accept`: no hard-fail; all relevant dimensions are strong enough for the user's purpose.
- `Accept with note`: minor non-critical drift or artifact, clearly disclosed.
- `Retry`: correctable failure with a specific suspected cause.
- `Escalate`: repeated failure or model limitation; ask user to simplify or choose another route.

If numerical bands are useful, start with 85+ accept, 70–84 review, below 70 retry, but calibrate them using a benchmark set. Do not compare scores across different models as if they were on a common validated scale.

## 4. Retry protocol

Default maximum: two targeted retries after the first attempt.

1. Identify the failure category: identity, reference routing, task ambiguity, pose complexity, anatomy, style, or model limitation.
2. Change one cause at a time.
3. Prefer a closer reference view or simpler crop before adding more descriptive adjectives.
4. If identity drift persists, reduce angle/pose complexity or use an edit/inpainting workflow if available.
5. After two failed retries, report the limitation and ask whether to simplify, change model, or accept a clearly labelled compromise.

## 5. Batch metrics

Report separately:

- identity pass rate = candidates passing identity hard gates / total candidates;
- task pass rate = candidates meeting the change contract / total candidates;
- craft pass rate = candidates meeting the craft threshold / total candidates;
- final usable rate = candidates passing all required gates / total candidates.

Formula:

`pass_rate = passed_candidates / total_candidates × 100%`

An 80% usable-rate target may be used as a project KPI, but it is not a universal guarantee. Always include the denominator and batch size (for example, 8/10 = 80%).

## 6. Evidence labels

Every report should distinguish:

- `User-confirmed`: explicitly approved by the user.
- `Assistant visual estimate`: judged from visible output and references.
- `Tool-measured`: measured by a named external metric/tool actually used.
- `Not assessed`: insufficient image/reference access.

Never say `face similarity 92%` unless a real, specified measurement system produced that value.

## 7. Compact report template

```text
Candidate ID:
Reference version(s):
Model/tool:
Identity: PASS / REVIEW / FAIL — evidence:
Task adherence: PASS / REVIEW / FAIL — evidence:
Image craft: PASS / REVIEW / FAIL — evidence:
Assessment type: user-confirmed / assistant visual estimate / tool-measured
Failure cause (if any):
Retry action:
Final decision: accept / accept with note / retry / escalate
```

## 失败降级（借鉴补充）
连续漂移2次：退回半身、减小角度、换对应角度基准；再不行交付不合格图并标注原因，不假装合格。

## 示例级门槛（借鉴补充）
身份分与审美分都>=8才入examples；失败图保留展示并标注失败原因，防只展示成功案例。
