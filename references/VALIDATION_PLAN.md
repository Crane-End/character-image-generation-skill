# Validation Plan: Controlled Character Consistency Benchmark

## 1. Purpose and limits

Measure how a defined workflow performs on a defined test set. This is a project benchmark, not proof of universal model performance or biometric identity.

## 2. Freeze the test conditions

Record:
- character/form profile version;
- approved baseline and exact reference files;
- model/tool name and version if exposed;
- settings actually used;
- prompt-system version;
- date and operator;
- scoring rubric and reviewer;
- candidate count and all exclusions.

Do not compare results as if equivalent when models, reference sets, prompts, or scoring procedures differ materially.

## 3. Test matrix

| Family | Example | Primary risk |
|---|---|---|
| View | front / three-quarter / profile / back | facial geometry drift |
| Crop | close-up / bust / half / full | facial detail or proportion loss |
| Outfit | casual / formal / fantasy / seasonal | outfit leakage into identity |
| Scene | indoor / outdoor / night / snow / neon | lighting contamination |
| Expression | neutral / smile / anger / surprise / crying | facial deformation |
| Pose | standing / sitting / walking / dynamic | anatomy and silhouette |
| Style | photo / anime / illustration / 3D | identity-style entanglement |
| Multi-character | duo / group | identity assignment swaps |

## 4. Controlled protocol

1. Freeze profile and references.
2. Define one test task and change contract.
3. Record tool capabilities and settings; unknown means `not verified`.
4. Generate a predeclared number of candidates (recommend 3–4 for exploratory tests).
5. Record every candidate, including failures and retries.
6. Assess identity, task, and craft separately.
7. Apply the same gate and rubric throughout the test.
8. Repeat after a meaningful model, prompt, or reference change.

## 5. Metrics and reporting

Report:
- number generated;
- number assessed;
- identity passes / assessed;
- task passes / assessed;
- craft passes / assessed;
- final usable / assessed;
- retries per task;
- failure-code frequency;
- unassessed/excluded candidates and reasons.

Show numerators and denominators. Do not hide retries or report only selected outputs.

## 6. Release claim policy

Good: “In this 24-candidate exploratory test, 18 passed the defined review under Model X using reference set R1.”

Bad: “Perfect identity consistency across all models.”

A small test set supports only a scope-limited statement. No universal guarantee is permitted.
