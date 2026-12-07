# Where and How Shots Become Goals – Premier League 2017/18
 
KNIME workflow that analyses how the probability of scoring depends on **where** and **how** a shot is taken, using Wyscout event data from the 2017/18 Premier League season and pre-match betting odds from football-data.co.uk.
 
**Authors:** William Nilsson, Carl Bonander
**Course:** Data Science (TDSR22), Jönköping University
 
## Contents
 
| File | Description |
|---|---|
| `Football_Analysis.knwf` | The complete KNIME workflow (exported, includes the `data` folder) |
| `README.md` | This file |
 
## How to open the workflow
 
1. Install **KNIME Analytics Platform 5.x** (the workflow was built in 5.12).
2. Download `Football_Analysis.knwf` from this repository.
3. In KNIME, choose **File → Import workflow** (or drag the file into the KNIME Explorer).
4. Open the workflow and click **Execute all**. All nodes should turn green.
 
All paths are relative (`knime://knime.workflow/data/...`), so the workflow runs without changing any file paths.
 
## What the workflow does
 
1. **Data loading** – reads all Premier League 2017/18 event files (643,150 events).
2. **Shot extraction** – sorts events, adds the previous event with *Lag Column* and keeps all shots (8,881). The models use open-play shots (8,451 shots, 914 goals).
3. **Feature engineering**
   - `goal` / `goal_label` (Wyscout tag 101)
   - `distance` (m) and `angle` (degrees) to goal
   - `body_part` (right foot / left foot / head) and `counter_attack` (tag 1901)
   - `preceding_action` (Cross, Through ball, Other pass, Set piece, Duel, Opponent action, Other)
4. **External data** – joins `row_per_match.csv` (betting odds for 380 matches), converts the odds to win probabilities with the bookmaker margin removed, and adds `team_win_prob` and Favourite/Underdog to each shot.
5. **Descriptive analysis** – goal rate per feature (bar charts) and a pitch heatmap of goal % per zone.
6. **Modelling** – three logistic regression models (70/30 split stratified on `goal_label`, seed 42):
   - **M1** – where the shot is taken (distance, angle)
   - **M2** – where + how (adds body part, counter attack, preceding action)
   - **M3** – M2 + team strength from the odds
7. **Evaluation** – ROC/AUC, Brier score, log loss, calibration bins, total xG vs actual goals, and a time-based validation (gameweeks 1–30 vs 31–38).
8. **Output** – figures are written to `data/figures`, tables to `data/tables`, and a dashboard component shows the main results.
 
## Key results
 
| Model | AUC | Brier | Log loss | Total xG (test) vs actual |
|---|---|---|---|---|
| Baseline | – | 0.096 | 0.342 | – |
| M1 (where) | 0.747 | 0.087 | 0.303 | 279.9 vs 274 |
| M2 (where + how) | 0.774 | 0.084 | 0.292 | 276.9 vs 274 |
| M3 (+ team strength) | 0.775 | – | – | 274.7 vs 274 |
 
Time-based validation (train gameweeks 1–30, test 31–38): M2 AUC 0.789, total xG 193.4 vs 189 actual goals.
 
## Data sources
 
- Pappalardo, L. et al. (2019). *A public data set of spatio-temporal match events in soccer competitions.* Scientific Data 6, 236. (Wyscout data)
- Football-Data.co.uk – Premier League 2017/18 results and betting odds.
 
