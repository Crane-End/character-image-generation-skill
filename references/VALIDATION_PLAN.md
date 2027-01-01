# Validation Plan: Character Consistency Benchmark

## 1. Purpose

Measure how reliably a workflow preserves a character's approved identity across controlled changes. This is a project benchmark, not proof of universal model performance.

## 2. Test character and baseline

Choose one clearly adult fictional character with:

- approved neutral front baseline;
- distinctive but visible identity anchors;
- front, three-quarter, and profile references where available;
- full-body reference if body consistency is in scope;
- a written profile with confirmed and inferred attributes separated.

Do not use a weak or internally inconsistent reference set as the benchmark baseline.

## 3. Test matrix

| Test family | Example tests | Primary risk |
|---|---|---|
| View | front, three-quarter, profile, back, high/low angle | facial geometry drift |
| Crop | close-up, bust, half-body, full-body | loss of facial detail / body proportion drift |
| Outfit | casual, formal, fantasy armor, seasonal outfit | outfit leakage into identity |
| Scene | indoor, outdoor, night, snow, neon | lighting and color contamination |
| Expression | neutral, smile, anger, surprise, crying | facial feature deformation |
| Pose | standing, sitting, walking, dynamic action | anatomy and silhouette drift |
| Style | photo, anime, illustration, 3D | identity/style entanglement |
| Multi-character | duo portrait, group composition | identity assignment swaps |

## 4. Controlled protocol

1. Freeze profile and reference versions.
2. Record model/tool and settings actually used.
3. Change one primary variable group per test.
4. Generate a fixed number of candidates per test (recommend 3–4 for exploratory testing).
5. Evaluate identity, task adherence, and craft independently.
6. Record every failure; do not publish only successful examples as if they represent all attempts.
7. Repeat tests after model or prompt-system changes.

## 5. Reporting template

```text
Benchmark version:
Date:
Character/form profile version:
Model/tool and settings:
Reference set:
Test ID and change contract:
Candidates generated:
Identity pass:
Task pass:
Craft pass:
Final usable rate:
Common failure modes:
Known limitations:
Conclusion (scope-limited):
```

## 6. Claims policy

Good claim: “In our test set, 18 of 24 candidates passed the defined identity review under Model X with the listed references.”

Bad claim: “Works perfectly across all models” or “guarantees the same face in every scene.”

Do not compare results across models unless the test set, references, settings, and review procedure are sufficiently controlled.
