# Hopper: Early Signals for Supplier Plant Compliance Risk

**See it a year early.** Hopper uses free public EPA and OSHA records to estimate which supplier plants are likely to have a public environmental or workplace-safety issue in the next 12 months, and shows the result as simple signals (High, Elevated, Low) in a web app.

MSBA Capstone, Albers School of Business and Economics, Seattle University (Fall 2026), built with PACCAR as the project sponsor.

Team: Neha Omprakash, Niharika Raju, Tite Divava · Faculty advisor: Professor Kurt Wedgwood

> Student project. It is not an official PACCAR tool, and it does not represent PACCAR's views. All model inputs come from public government records. No PACCAR internal data is included in this repository.

---

## The problem

Truck makers depend heavily on outside suppliers. Most supplier risk views look backward: a problem at a supplier's plant is usually seen only after it happens. We asked one question:

**Will a supplier's plant have a public EPA or OSHA issue in the next four quarters?**

## Scope

- 6 tire and rubber suppliers (4 with US plants in the data)
- 52 supplier plants, 34 confirmed as tire plants (18 related sites still to confirm)
- Public EPA ECHO and OSHA records, Q1 2022 to Q3 2026
- 79 public enforcement events (50 EPA, 29 OSHA)
- Out of scope: how severe an issue will be (too few events to model), production disruption

## Approach

1. **Pull** EPA ECHO and OSHA records for 52 plants.
2. **Match** OSHA records to plants by city, state and company name.
3. **Build** one row per plant per quarter with ten clues (see `data/README.md`). 988 plant-quarters in total; 780 (Q1 2022 to Q3 2025) have a known outcome.
4. **Train and test**: train on 2022 to 2024, test on 2025 (156 rows the model never saw). Compare five models against a simple rule (count of issues in the last 4 quarters).
5. **Signal**: score the latest quarter (Q3 2026) and load the results into the app.

Signal bands: **High** = 50% chance or more, **Elevated** = 25% or more, **Low** = below 25%. A person always decides what to do with a signal.

## Results (2025 test set)

| Model | AUC (Python) | AUC (JMP) |
|---|---|---|
| Random forest | **0.879** | **0.884** (Bootstrap Forest, 300 trees) |
| Neural network | 0.868 | 0.880 |
| Naive Bayes | 0.865 | 0.861 |
| Logistic regression | 0.855 | 0.829 |
| Decision tree | 0.854 | 0.884 |
| Simple rule (issues in last 4 quarters) | 0.742 | – |

- The random forest caught **63%** of real issues (33 of 52) and wrongly flagged **9%** of clean cases (9 of 104).
- **82%** of test rows called correctly at a 50% cut-off, vs. 67% for always guessing "no issue".
- About 78% of the model's weight sits in four clues: recent issues, an issue this quarter, inspections, and EPA status.
- Python and JMP agreed on every company's band.

**Latest signals (Q3 2026), 34 confirmed tire plants:** 11 High, 8 Elevated, 15 Low; 4 critical plants.

AUC in plain words: pick one plant that had an issue and one that did not, and the model ranks the right one higher about 88% of the time.

## The app

Built in Base44, with views for three users:

| User | Question | View |
|---|---|---|
| Executive | Is anything off with this company? | Exec view: four numbers and charts |
| Department manager | Which risks should my team act on? | Top 5 signals with reasons; one step to watch, mute, postpone or lower; company risk view (likelihood from Hopper, impact and controls entered by the business) |
| Investigator | Did this plant have problems? | All plants, searchable, with each plant's record over time |

Screenshots are in `app/screenshots/`.

## Repository contents

```
data/
  JMP_model_data.csv           780 plant-quarters with a known outcome (train + 2025 test)
  JMP_scoring_data_2026Q3.csv  52 plants, latest quarter, for scoring
  README.md                    data dictionary
jmp/
  JMP_steps.md                 how we built and checked the model in JMP
  scored_plants_2026Q3.jmp     JMP table with the scored plants
  scored_plants_2026Q3.csv     JMP random forest probability per plant
app/
  Plant.csv                    plant-level signals loaded into the app
  Supplier.csv                 company-level summary loaded into the app
  screenshots/                 app screens
presentation/
  Hopper_Final_Presentation.pdf / .pptx
```

## Limits

- 18 of 52 sites still need to be confirmed as tire plants.
- Two suppliers have no US plants in the public data, so they cannot be scored this way.
- The 50% and 25% cut-offs are a starting point.
- The model predicts public violations at a plant, not production disruption.
- The test set is small (156 plant-quarters).

## Next steps

- Confirm the open sites and pilot with one purchasing team.
- Automate the quarterly EPA and OSHA data pull so signals refresh on their own.
- Expand to other categories (axles, chips, energy).

## Data sources

- U.S. EPA Enforcement and Compliance History Online (ECHO): https://echo.epa.gov
- U.S. Department of Labor, OSHA enforcement data: https://enforcedata.dol.gov

## Acknowledgments

Thanks to PACCAR for sponsoring the project, to Professor Kurt Wedgwood for his guidance, to the earlier Hopper teams whose work we built on, and to Melanie Lo, PhD and Base44 for platform access.
