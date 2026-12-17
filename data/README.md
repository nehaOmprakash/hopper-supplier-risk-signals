# Data dictionary

One row = one plant in one quarter. All values come from public EPA ECHO and OSHA records.

## ID columns

| Column | Meaning |
|---|---|
| `facility_id` | Plant ID used in this project |
| `supplier` | Parent company |
| `quarter` | Calendar quarter, e.g. `2025Q3` |
| `plant_status` | Whether an EPA compliance status exists for the plant |

## The ten model inputs (clues)

| Column | What it counts |
|---|---|
| `status_known` | 1 if an EPA compliance status exists for the plant |
| `issue_now` | 1 if an EPA or OSHA issue is recorded this quarter |
| `worst_now` | Worst EPA status now: 0 no violation, up to 3 significant violation |
| `issues_prior_4q` | Previous 4 quarters with an EPA or OSHA issue (0 to 4) |
| `inspections_prior_4q` | EPA inspections in the previous 4 quarters |
| `formal_actions_prior_8q` | Formal EPA actions, previous 8 quarters |
| `penalty_log_prior_8q` | EPA penalty dollars, previous 8 quarters (log scale) |
| `osha_serious_prior_8q` | Serious, willful, or repeat OSHA citations, previous 8 quarters |
| `osha_citations_prior_8q` | OSHA citations, previous 8 quarters |
| `osha_penalty_log_prior_8q` | OSHA penalty dollars, previous 8 quarters (log scale) |

## Target and split

| Column | Meaning |
|---|---|
| `issue_next_4q` | 1 if the plant has a public EPA or OSHA issue in the next 4 quarters (target) |
| `validation` | 0 = training (2022 to 2024, 624 rows), 1 = test (2025, 156 rows) |

`JMP_model_data.csv` has 780 rows (52 plants x 15 quarters, Q1 2022 to Q3 2025). About 27% of rows have `issue_next_4q = 1`.

`JMP_scoring_data_2026Q3.csv` has the same ten inputs for the latest quarter (Q3 2026), with no target, because the outcome is not known yet.
