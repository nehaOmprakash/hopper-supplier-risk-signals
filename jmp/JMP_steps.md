# Building and checking the model in JMP

We first built the models in Python, then rebuilt them in JMP Pro to check that the results held up in a second tool. The app uses the JMP random forest scores.

## 1. Load the data

- Open `data/JMP_model_data.csv`.
- Set `issue_next_4q` to **Nominal** (it is a yes/no target).
- Set `validation` as the validation column: 0 = training (2022 to 2024), 1 = test (2025).

## 2. Fit the models

Use **Analyze > Predictive Modeling** with `issue_next_4q` as Y, the ten clues as X (see `data/README.md`), and `validation` as Validation.

| Model | JMP platform | Setting we used |
|---|---|---|
| Random forest | Bootstrap Forest | 300 trees, Early Stopping **unchecked** |
| Decision tree | Partition | default splits |
| Neural network | Neural | default |
| Naive Bayes | Naive Bayes | default |
| Logistic regression | Fit Model, Nominal Logistic | default |

For each model, use the red triangle > **Save Columns > Save Prediction Formula**, so the probability column `Prob(issue_next_4q==1)` is saved.

Tip: by default the Bootstrap Forest can stop after only a few trees. Unchecking Early Stopping keeps all 300.

## 3. Compare on the 2025 test set

**Analyze > Predictive Modeling > Model Comparison**, grouped by `validation`. On the test rows JMP reports AUC, misclassification rate, R-square and RASE.

| Model | Test AUC (JMP) |
|---|---|
| Random forest (Bootstrap Forest) | 0.884 |
| Decision tree | 0.884 |
| Neural network | 0.880 |
| Naive Bayes | 0.861 |
| Logistic regression | 0.829 |

The random forest matched the Python result (AUC 0.879), and Python and JMP agreed on every company's band.

## 4. Score the latest quarter

- Add the rows from `data/JMP_scoring_data_2026Q3.csv` (Q3 2026, no target yet).
- The saved prediction formula fills in `Prob(issue_next_4q==1)` for those rows.
- Select the scoring rows (where `issue_next_4q` is missing) and keep the plant ID, supplier and probability.

## 5. Export

**File > Export > Text** with a comma delimiter gives `scored_plants_2026Q3.csv` (column `RF_prob_final`). Those probabilities became the `probability_pct` values in `app/Plant.csv`, with bands High (50% or more), Elevated (25% or more) and Low.
