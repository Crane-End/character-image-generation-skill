# Project Records, Asset Ledger, Versioning, Snapshots, and Recovery

## 1. Project folder structure

Use a simple structure that can be maintained by the host platform. Do not create empty or fictional paths.

```text
project/
  PROJECT_SNAPSHOT.yaml
  character_profile.yaml
  CHANGELOG.md
  references/
    REF-0001-front-approved.png
    REF-0002-three-quarter-provisional.png
  prompts/
    PROMPT-0001.md
  outputs/
    GEN-0001-candidate-01.png
  reviews/
    QC-GEN-0001-01.md
  logs/
    generation_ledger.csv
    asset_ledger.csv
    failure_log.csv
  archive/
    rejected/
    superseded/
```

If file persistence is unavailable, provide these as copyable text blocks. Never claim a file exists unless it is present in the workspace or the user has provided it.

## 2. ID system

Keep IDs unique and stable within the project:

| Object | Pattern | Example |
|---|---|---|
| Character | `CHAR-NNNN` | CHAR-0001 |
| Form | `FORM-NNN` | FORM-001 |
| Profile revision | `PROF-M.m.p` | PROF-2.1.0 |
| Reference asset | `REF-NNNN` | REF-0007 |
| Prompt | `PROMPT-NNNN` | PROMPT-0012 |
| Generation task | `GEN-NNNN` | GEN-0025 |
| Candidate | `CAND-NNNN-XX` | CAND-0025-02 |
| QC report | `QC-NNNN-XX` | QC-0025-02 |
| Asset/library entry | `ASSET-NNNN` | ASSET-0042 |
| Failure event | `FAIL-NNNN` | FAIL-0018 |
| Snapshot | `SNAP-YYYYMMDD-NN` | SNAP-20270101-01 |

Do not recycle retired IDs. If IDs are imported from an existing project, preserve them unless a collision requires a documented mapping.

## 3. Asset status lifecycle

Each output must have one explicit status:

`CANDIDATE → REVIEWED → USER_SELECTED → APPROVED_REFERENCE / APPROVED_EXAMPLE / SELECTED_ARTWORK → ARCHIVED`

Alternative terminal statuses: `REJECTED`, `FAILURE_CASE`, `SUPERSEDED`.

Rules:
- A candidate is not approved merely because generation completed.
- `USER_SELECTED` means selected for a purpose; it does not automatically mean identity reference.
- `APPROVED_REFERENCE` requires explicit user approval for reference use and relevant identity checks.
- `APPROVED_EXAMPLE` requires the example-library gate in QUALITY_CONTROL.md.
- `SELECTED_ARTWORK` may be a final composition without being a canonical identity reference.
- Never overwrite an approved reference; create a new version and retain the old one if possible.

## 4. Generation ledger fields

Minimum fields:

| Field | Meaning |
|---|---|
| generation_id | GEN ID |
| candidate_id | Unique candidate ID |
| character_id / form_id | Character and active form |
| profile_version | Exact profile revision |
| task | Human-readable task |
| category_id | Stable category ID if used |
| reference_ids | Exact references used |
| change_contract | KEEP / CHANGE / OPTIONAL / DO NOT CHANGE |
| model_tool | Actual tool/model or `not recorded` |
| settings | Only settings actually exposed and used |
| prompt_id/path | Prompt record or exact prompt text reference |
| output_path | Real asset path or `not saved` |
| generated_at | Timestamp/timezone if known |
| qc_id | Review record |
| failure_code | Failure code(s), if any |
| disposition | ACCEPT / RETRY / ESCALATE / REJECT etc. |
| user_decision | Exact selection/approval/revision request |
| asset_status | Current status |

Record every candidate in a batch, not just the selected one, when maintaining a project history.

## 5. Asset ledger fields

```text
asset_id, candidate_id, asset_type, status, approved_role,
source_reference_ids, profile_version, approved_by, approved_at,
file_path, supersedes_asset_id, notes
```

Use `approved_by: user` only after explicit user approval. Do not infer approval from silence.

## 6. Failure ledger fields

```text
failure_id, generation_id, candidate_id, failure_codes,
visible_evidence, suspected_cause, confidence,
retry_level, change_made, retry_result, final_resolution
```

## 7. Naming convention

`{character_id}_{form_id}_{generation_id}_{view}_{style}_{YYYYMMDD}_{sequence}`

Example: `CHAR-0001_FORM-001_GEN-0025_three-quarter_anime_20270101_02.png`

Use simple filenames without sensitive personal information. Keep IDs in filenames aligned with ledger records.

## 8. Version rules

- Patch: typo, clarity, or non-behavioral correction.
- Minor: backward-compatible workflow, templates, or optional module additions.
- Major: breaking schema, ID policy, or core workflow changes.
- Permanent identity changes increment profile revision.
- A distinct character form gets a separate form ID and form version.
- New clothing or scene does not create a new identity version.
- One-image exceptions are stored at candidate/task level, not silently written into the permanent profile.
- Keep previous approved profile and reference versions for rollback where storage permits.

## 9. Project snapshot

Create/update a snapshot after:
- baseline approval;
- reference-set approval;
- completion of a batch;
- permanent profile revision;
- a significant failure/recovery;
- project pause or handoff.

### Snapshot template

```yaml
snapshot_id: SNAP-YYYYMMDD-01
project_id: PROJECT-0001
character_id: CHAR-0001
form_id: FORM-001
profile_version: 1.0.0
project_stage: production
last_completed_generation: GEN-0025
last_candidate_id: CAND-0025-02
primary_reference: REF-0001
approved_references:
  - REF-0001
provisional_references:
  - REF-0002
pending_tasks:
  - "winter outfit half-body"
failed_or_blocked:
  - failure_id: FAIL-0003
    reason: "F01 identity drift"
next_action: "Use approved three-quarter reference and simplify crop"
model_tool: "not recorded"
known_capability_limits:
  - "mask editing not verified"
files_verified_at_snapshot:
  - "character_profile.yaml"
  - "generation_ledger.csv"
snapshot_status: "exported, not necessarily persisted"
```

Do not leave template placeholders in a real snapshot. Replace unknown values with `unknown` or `not recorded`.

## 10. Recovery after interruption

On `continue project` or equivalent, follow this order:

1. Locate the latest snapshot and relevant ledgers.
2. Verify character ID, form ID, profile version, and project stage.
3. Verify that the primary baseline and referenced assets are actually accessible.
4. Verify last generation/candidate IDs to avoid ID reuse.
5. Review pending tasks, failed items, and next action.
6. Confirm the current image tool/model and its available capabilities.
7. Summarize the recovered state and disclose missing or stale assets.
8. Resume only after critical conflicts are resolved.

### Recovery states

- `FULL_RECOVERY`: snapshot, profile, primary reference, and required records available.
- `PARTIAL_RECOVERY`: some non-critical assets or logs missing; disclose exactly what is missing.
- `BLOCKED`: primary identity source or critical profile unavailable; request the missing file or user decision.
- `NO_RECORDS`: no reliable project state found; do not pretend to remember. Offer to reconstruct from user-provided material.

If a referenced file is missing, do not silently substitute a visually similar image. Ask the user to reattach it or explicitly approve a reduced-reference workflow.

## 11. Copy-ready example: filled generation ledger row

```csv
generation_id,candidate_id,character_id,form_id,profile_version,task,category_id,reference_ids,change_contract,model_tool,settings,prompt_id,output_path,generated_at,qc_id,failure_code,disposition,user_decision,asset_status
GEN-0025,CAND-0025-02,CHAR-0001,FORM-001,2.1.0,"Cafe window portrait",C02-021,"REF-0001;REF-0003","KEEP: face/eyes/mark; CHANGE: outfit+scene; DO NOT CHANGE: identity","Example model (replace with actual)","not recorded","PROMPT-0012","outputs/GEN-0025-candidate-02.png","2027-01-01T14:30:00+08:00","QC-0025-02","none","ACCEPT_WITH_NOTE","User selected for artwork; not approved as identity reference","SELECTED_ARTWORK"
```

This row is illustrative. Replace all example IDs, model names, dates, and paths with actual project data before treating it as a real record.

## Asset states and roles 资产状态与用途

Use the canonical status vocabulary below in every ledger and snapshot. Do not create aliases such as `REVIEW_PASSED` or `FORMAL_REFERENCE`; they are not valid status values in this release.

| Canonical status | 中文 | Meaning |
|---|---|---|
| `CANDIDATE` | 候选图 | Generated, not yet reviewed |
| `REVIEWED` | 已审核 | Review completed; this alone does not mean approved or selected |
| `USER_SELECTED` | 用户选定 | Explicitly chosen by the user; intended use must still be recorded |
| `APPROVED_REFERENCE` | 正式参考图 | User-approved for a stated identity, style, or view-reference role |
| `APPROVED_EXAMPLE` | 正式示例图 | User-approved for inclusion in the official example library after all admission gates |
| `SELECTED_ARTWORK` | 正式作品 | User-selected finished artwork; not automatically a valid identity reference |
| `REJECTED` | 已拒绝 | Rejected by user or failed a hard gate |
| `FAILURE_CASE` | 失败案例 | Retained as diagnostic evidence, never treated as a successful reference |
| `SUPERSEDED` | 已被替代 | Replaced by a newer approved asset; retained for traceability |
| `ARCHIVED` | 已归档 | Retained for history and not used by default |

**Status and role are separate dimensions.** Record intended role independently (for example: final artwork, identity reference, style reference, view reference, or public example). A user-selected artwork does not automatically become an approved reference; an approved reference does not automatically become a selected final artwork. Do not force every asset through a single linear state sequence. Record the user's explicit decision and the evidence for each promotion.
