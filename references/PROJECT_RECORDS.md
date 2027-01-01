# Project Records, Versioning, and Recovery

## 1. Recommended project structure

```text
project/
  character_profile.md
  references/
    REF-FRONT.png
    REF-THREE-QUARTER.png
    REF-PROFILE.png
    REF-BACK.png
    REF-FULL-BODY.png
  prompts/
    PROMPT-0001.md
  outputs/
    candidate-0001.png
  logs/
    generation_log.csv
    quality_reports.md
  CHANGELOG.md
```

Create only files that the platform can actually store. If file persistence is unavailable, provide the same information as a copyable text record.

## 2. Naming convention

`{character_id}_{form_id}_{category_id}_{view}_{style}_{YYYYMMDD}_{sequence}`

Example: `CHAR-001_FORM-BASE_C02-021_three-quarter_anime_20270101_001.png`

Avoid putting sensitive personal information in filenames.

## 3. Generation ledger fields

| Field | Description |
|---|---|
| candidate_id | Unique candidate identifier |
| character_id / form_id | Character and active form |
| profile_version | Identity profile version |
| reference_ids | Exact references used |
| category_id | Stable catalog ID, if applicable |
| change_contract | What changed and what stayed locked |
| model_tool | Actual model/tool name if known |
| settings | Only settings actually exposed/used |
| prompt_path | Prompt record location |
| output_path | Output asset location |
| assessment | Identity/task/craft status |
| assessment_type | User-confirmed / assistant estimate / tool-measured |
| user_decision | Selected / rejected / revision requested |
| created_at | Date/time with timezone if known |

## 4. Version rules

- Patch (`1.0.1`): typo, wording, or non-behavioral correction.
- Minor (`1.1.0`): backward-compatible workflow or template addition.
- Major (`2.0.0`): breaking profile schema, command, or catalog-ID changes.
- Never reuse a retired catalog ID.
- Keep previous approved profile and baseline versions when storage permits.
- A new outfit is not a new character identity version; a permanent face redesign is.
- A distinct form gets a separate form ID and reference set, while inheriting identity only where appropriate.

## 5. Recovery after interruption

Resume only from records that are available in the current workspace. Verify:

1. character and form IDs;
2. approved profile version;
3. primary baseline and reference asset availability;
4. last completed candidate ID;
5. pending batch items;
6. model/tool availability.

If any critical reference is missing, do not pretend it is available. Ask the user to reattach it or proceed with a clearly disclosed reduced-reference workflow.

## 6. Minimal export record

```yaml
project_id: PROJECT-001
character_id: CHAR-001
form_id: FORM-BASE
profile_version: 1.0.0
approved_primary_reference: "REF-FRONT.png"
last_candidate_id: CAND-0004
pending_tasks: ["C02-021", "C03-004"]
model_tool: "not recorded"
last_status: "paused"
```

## 台账示例行（借鉴补充）
苏晚棠 | v2 | 日常-咖啡馆 | 写实 | 针织长裙 | 窗边 | 半身竖3:4 | 基准正面 | 2027-01-01 | 文件名 | 身份9/审美10 | 选定
