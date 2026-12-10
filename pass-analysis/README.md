# Football Pass Success Prediction (KNIME)

A KNIME workflow that predicts whether a football pass will be **successful**, using event data from the 2017/18 Premier League season.

> **Question:** Can the probability of a successful pass be predicted from its location, length, direction, type, time pressure, opposition strength, and the opponent's defensive pressing intensity?

Four classifiers (Decision Tree, Random Forest, Gradient Boosted Trees, Logistic Regression) are compared with 10-fold cross-validation. The best one, Gradient Boosted Trees, is then evaluated on a held-out test set, with and without undersampling, including probability calibration and Brier score.

---

## Repository contents

| Path | Description |
|---|---|
| `workflow.knime`, node folders | The KNIME workflow (`Football-Pass-probability1`) |


| Used data file | Description |
|---|---|
| `events_in_matches.csv` | Event-level data, 643,150 events (about 85 MB) |
| `teams.csv` | The 20 Premier League teams (`teamId`, name, official name, city) |
| `standings.csv` | Final 2017/18 table with xG-style stats and PPDA per club (provider column: Understat) |
| `fav_vs_und_features.csv` | One row per match (380): favourite team, underdog team, and the favourite's win probability `fav_prob` |

The data is **embedded in the workflow's data area**. All four CSV Reader nodes use *Current workflow data area* (`knime://knime.workflow/data/<file>.csv`), so the workflow runs wherever it is cloned, with no Hub access needed.

## How to run

1. Install KNIME Analytics Platform (the workflow was built with **5.12.1**).
2. Download the workflow from Git. Import or open the workflow folder in a local space.
3. Run **Execute all**.

---

## Workflow overview


The workflow runs in four stages.
 
**1. Data preparation.** Event data is filtered to only include pass events and only a few needed columns.
 
**2. Feature engineering.** Each pass is enriched with context:
- **Position** the field is divided into a 3x3 grid, which represents the position where the pass is made.
- **Pass length** the length of the pass is calculated, and where the end coordinates of the action are just a placeholder, the median value is used instead.
- **Direction of the pass** the direction of the path is calculated from the start and end coordinates in degrees.
- **Type of pass** the type of parser is taken from the Premier League event dataset. 
- **Time pressure**: time left in the match period, plus a bucket for the last 20 minutes.
- **Opponent pressing**: the opponent's PPDA (passes allowed per defensive action; lower means more intense pressing).
- **Match-up strength**: the team's and the opponent's strength, derived from the favourite's win probability, and the difference between them. The difference can be negative, which means it's not favorable. 
 
**3. Exploration.** Charts and correlations show how success rate relates to pass type, distance, direction, time left, pressing and strength, and how imbalanced the classes are (unsuccessful passes are roughly 1 in 6).
 
**4. Modelling and evaluation.**
- The data is split 85 / 15 (stratified) into development and test sets.
- Decision Tree, Random Forest, Gradient Boosted Trees and Logistic Regression are compared with stratified 10-fold cross-validation, using undersampling to handle the class imbalance.
- The best model, Gradient Boosted Trees, is trained on the development data with and without undersampling and evaluated on the test set for accuracy, per-class recall, probability calibration and Brier score.
- A dashboard component collects the key charts and metrics.
 
**The model uses nine features:**

| Feature | Meaning |
|---|---|
| `subEventId` | Pass type (simple, high, cross, ...) |
| `timeLeft`, `timeLeftLastMin` | Time pressure |
| `zone` | Pitch zone of the pass start |
| `passLength` | Pass length in metres |
| `opponentPPDA` | Opponent pressing intensity |
| `own_strength`, `opp_strength`, `strength_diff` | Match-up strength from the favourite's win probability |
| **`passSuccess`** | **Target class** |


## Results recorded in the workflow

These figures are typed into the dashboard's Table Creator nodes and summarised in its Text View, so re-running the workflow will not change them automatically.

| Model | AUC | Precision (unsuccessful) | Recall (unsuccessful) | F1 (unsuccessful) |
|---|---|---|---|---|
| Decision Tree | 0.686 | 0.305 | 0.673 | 0.420 |
| Random Forest | 0.787 | 0.385 | 0.666 | 0.487 |
| **Gradient Boosted Trees** | **0.831** | **0.451** | **0.706** | **0.550** |
| Logistic Regression | 0.746 | 0.393 | 0.603 | 0.476 |

Gradient Boosted Trees on the test set:

| Metric | Without undersampling | With undersampling |
|---|---|---|
| Accuracy | 84.83 % | 79.80 % |
| Successful passes correctly identified | 95.84 % | 81.64 % |
| Unsuccessful passes correctly identified | 32.76 % | 71.10 % |
| Brier score | 0.106 | 0.164 |

**Takeaway:** undersampling makes the model much better at spotting unsuccessful passes, but lowers overall accuracy and gives worse probability estimates. Without undersampling the predicted probabilities are better calibrated.

---

## Data source

- **Match events:** Wyscout, Premier League 2017/18. Pappalardo, L., Cintia, P., Rossi, A., et al. (2019). *A public data set of spatio-temporal match events in soccer competitions.* Scientific Data, 6, 236.
- **Standings and PPDA (`standings.csv`):** Understat, Premier League 2017/18 standings (xG, xGA, PPDA and related club statistics). Downloaded from the xGTables archive, which redistributes Understat data as CSV files: <https://www.xgtables.io/understat-data/> (accessed 2 December 2026).
