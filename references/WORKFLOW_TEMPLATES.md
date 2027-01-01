# Workflow Templates and Filled Examples

These templates are designed to be copied into a project. Replace placeholders; do not leave illustrative values in actual records.

## 1. New character intake

```yaml
character_id: CHAR-0001
name: "角色名称"
character_type: original
age_status: "clearly adult fictional character"
profile_version: 1.0.0
status: draft
confirmed:
  - "用户明确提供的特征"
inferred:
  - "助手暂时推断的特征"
unresolved:
  - "尚未确认的关键特征"
identity_locks:
  face: "..."
  eyes: "..."
  hair_identity: "..."
  permanent_marks: []
form_locks: []
presentation_defaults: []
scene_variables: []
canonical_anchor_zh: "..."
canonical_anchor_en: "..."
```

## 2. Baseline approval record

```text
Character ID:
Profile version:
Baseline candidate ID:
Image/file:
Identity features visible:
Known limitations (e.g. profile not visible):
User decision: APPROVE / REVISE / REJECT
Exact user correction:
Approved primary reference ID:
Approval date:
```

## 3. Change contract

```text
TASK:
KEEP:
CHANGE:
OPTIONAL DEPENDENCIES:
DO NOT CHANGE:
VIEW / CROP / ASPECT:
SCENE / ACTION:
REFERENCES:
MODEL CAPABILITIES VERIFIED:
OUTPUT COUNT:
```

## 4. Failure and retry record

```text
Failure ID:
Generation / candidate ID:
Failure code(s):
Visible evidence:
Likely cause:
Cause confidence: HIGH / MEDIUM / LOW
Previous strategy:
New strategy:
Degradation level: D0 / D1 / D2 / D3 / D4 / D5 / D6
Retry number:
Result:
Disposition:
Next action:
```

## 5. Example-library admission checklist

- [ ] Identity gate passed (no locked-feature hard-fail)
- [ ] Identity score ≥8/10, if this project uses the suggested threshold
- [ ] Craft score ≥8/10, if this project uses the suggested threshold
- [ ] Task requirements satisfied
- [ ] Prompt and reference provenance recorded
- [ ] Model/tool and known settings recorded, unknowns labelled
- [ ] Candidate and failure history traceable
- [ ] Intended role specified: artwork / identity reference / style reference / public example
- [ ] User explicitly approved this role
- [ ] Asset ID and file path verified

Decision/status: CANDIDATE / REVIEWED / USER_SELECTED / APPROVED_REFERENCE / APPROVED_EXAMPLE / SELECTED_ARTWORK / REJECTED / FAILURE_CASE / SUPERSEDED / ARCHIVED

## 6. Filled example: single generation

```text
Project: PROJECT-0001
Character: CHAR-0001 / FORM-001
Profile: 2.1.0
Generation: GEN-0025
Candidate: CAND-0025-02
Task: Cafe window portrait
Category: C02-021 (illustrative; verify against the current catalog)
References: REF-0001 primary baseline; REF-0003 approved three-quarter
KEEP: face shape, violet iris, left-cheek beauty mark, signature hair color
CHANGE: knit dress and cafe setting
OPTIONAL DEPENDENCIES: hair tucked behind one ear
DO NOT CHANGE: identity, eye color, beauty mark, adult character design
View: three-quarter, half-body
Model/tool: not recorded in this illustrative example
Settings: not recorded
QC:
  Identity: PASS — assistant visual estimate
  Task: PASS — assistant visual estimate
  Craft: REVIEW — minor hand artifact
Disposition: ACCEPT_WITH_NOTE
User decision: selected as artwork, not as identity reference
Asset status: SELECTED_ARTWORK
```

## 7. Filled example: failed attempt and recovery

```text
Failure: FAIL-0003
Generation: GEN-0026
Candidate: CAND-0026-01
Failure codes: F01, F02
Evidence: face proportions visibly drifted in a strong profile angle
Likely cause: no approved profile reference; high angle change
Confidence: MEDIUM
Retry 1:
  Degradation: D1
  Change: route to closest approved three-quarter reference
  Result: REVIEW — improved but not stable
Retry 2:
  Degradation: D2 + D3
  Change: half-body crop; reduce angle to mild three-quarter
  Result: PASS for identity and task
Final:
  Disposition: ACCEPT_WITH_NOTE
  Note: profile view remains unvalidated
  Next action: create and user-review a dedicated profile reference
```

## 8. Filled example: project snapshot

```yaml
snapshot_id: SNAP-20270101-01
project_id: PROJECT-0001
character_id: CHAR-0001
form_id: FORM-001
profile_version: 2.1.0
project_stage: production
last_completed_generation: GEN-0026
last_candidate_id: CAND-0026-01
primary_reference: REF-0001
approved_references:
  - REF-0001
  - REF-0003
provisional_references: []
pending_tasks:
  - "create reviewed profile reference"
  - "winter outfit batch"
failed_or_blocked:
  - failure_id: FAIL-0003
    reason: "strong profile view caused identity drift; mitigated by mild three-quarter"
next_action: "Generate profile reference from approved baseline and request user review"
model_tool: "not recorded"
known_capability_limits:
  - "profile-view stability not validated"
files_verified_at_snapshot:
  - "character_profile.yaml"
  - "generation_ledger.csv"
snapshot_status: "example only; not a real persisted project"
```

## 9. User-facing completion summary

```text
完成：
- Character / profile version:
- Generation IDs:
- Candidate count:
- Accepted / review / rejected:
- Selected asset:
- Reference status:
- Known limitations:
- Ledger/snapshot status: saved to [verified path] / export provided / not persisted
- Recommended next action:
```
