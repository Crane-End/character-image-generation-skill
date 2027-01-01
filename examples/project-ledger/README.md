# Example project ledgers

These CSV files are **illustrative templates**, not records of real generation events.

- `generation_ledger_example.csv`: one generation candidate with its prompt, references, QC result, and user decision.
- `asset_ledger_example.csv`: how to distinguish selected artwork from an approved identity reference.
- `failure_ledger_example.csv`: a failure diagnosis and staged recovery record.

Before using them:
1. Replace all IDs and filenames with real project values.
2. Replace `REPLACE_WITH_ACTUAL_MODEL` with the actual tool name or `not recorded`.
3. Never mark `approved_by=user` unless the user explicitly approved the asset.
4. Verify that every listed path exists.
