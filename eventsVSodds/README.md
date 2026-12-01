# Events vs. Odds

**Question:** Which on-pitch actions are most strongly associated with the favourite winning, after accounting for the pre-match odds?

Data: Premier League 2017/18 (380 matches). Wyscout event data + pre-match betting odds from football-data.co.uk (`E0.csv`).
KNIME workflow: `Project - Soccer odds/`.

## What the workflow does

### 1. Build one row per match (favourite vs. underdog)
- Read the odds (`E0.csv`), `matches.csv`, `teams.csv` and `team_name_mapping.csv`.
- Map the odds file's team names to Wyscout team IDs and join the odds to the Wyscout matches (380/380 matched).
- **Favourite** = the team with the lowest average odds (BetBrain `BbAvH/D/A`).
- **`fav_prob`** = the favourite's win probability implied by the odds, with the bookmaker margin removed.
- **Target `fav_won`** = 1 if the favourite won, 0 if it drew or lost. The favourite won 211 of 380 matches (55.5%).

### 2. Count on-pitch actions per team and match
- Read all 380 event files (643,150 events).
- Rule Engines flag each event: pass, accurate pass, pass into the final third, shot, shot on target, shot in the box, duel won, high ball recovery, foul, free kick/restart, red card.
- GroupBy sums the flags to one row per team per match, plus pass accuracy.

### 3. Combine
- Join the favourite's counts and the underdog's counts onto the match table.
- Each feature becomes **favourite minus underdog** (e.g. `shot_on_target_diff`).

### 4. Model
Logistic regression, z-score normalised, 10-fold stratified cross-validation (same seed for all three models):

| Model | Inputs | Accuracy |
|---|---|---|
| Baseline | always predict "favourite wins" | 0.555 |
| 1 | odds only (`fav_prob`) | 0.632 |
| 2 | match statistics only | 0.737 |
| 3 | odds + match statistics | 0.729 |

A final model 3 trained on all 380 matches gives the coefficients:

| Feature (fav − und) | Effect on favourite winning |
|---|---|
| Shots on target | ↑ strong (p < 0.001) |
| Pre-match odds (`fav_prob`) | ↑ strong (p < 0.001) |
| Shots in the box | ↑ (p = 0.009) |
| Shots (total) | ↓ (p = 0.004) |
| Passes into final third | ↓ (p = 0.002) |
| Free kicks / restarts | ↓ (p < 0.001) |
| Fouls | ↓ (p = 0.007) |
| Duels won | ↓ (p = 0.023) |
| Passes, pass accuracy, high recoveries | no clear effect |

**Main finding:** the quality of chances matters more than their quantity. Favourites win when they get shots on target from inside the box. Pre-match strength still matters even when you know what happened in the match.

**Limitations:** association, not causation; some actions are reactions to the score (a favourite that falls behind shoots, crosses and wins more restarts); "free kick" in Wyscout also includes corners, throw-ins and goal kicks; only one season.

## CSV exports (for the other questions)

The workflow writes four tables at different stages, stored gzipped. Join them on `matchId` (and `teamId`). They read directly with `pd.read_csv("file.csv.gz")` in pandas, `read.csv()` in R, or the KNIME CSV Reader.

| File | Rows | One row per | Main columns |
|---|---|---|---|
| `events_in_matches.csv.gz` | 643,150 | event | `id, matchId, matchPeriod, eventSec, teamId, playerId, eventName, subEventName, x_start, y_start, x_end, y_end, tags` + 0/1 flags (`Pass`, `Shot`, `Foul`, `shot_on_target`, `shot_in_box`, `pass_accurate`, `pass_final_3rd`, `duel_won`, `high_recovery`, `red_card`, …) |
| `row_per_team_per_match.csv.gz` | 760 | team per match | `matchId, teamId` + counts of the flags above + `pass_acc` |
| `row_per_match.csv.gz` | 380 | match | `HomeTeam, AwayTeam, FTR, BbAvH, BbAvD, BbAvA, fav_is_home, fav_won, fav_prob, matchId, gameweek, dateutc, venue, homeTeamId, awayTeamId, homeScore, awayScore, homeScoreHT, awayScoreHT, favTeamId, undTeamId` |
| `fav_vs_und_features.csv.gz` | 380 | match | favourite's counts, underdog's counts (`_und`) and the `_diff` features used in the model |

### Possible use

- **Pass success:** `events_in_matches.csv.gz` filtered to `eventName = "Pass"`. Target `pass_accurate`. Location and length come from `x/y_start` and `x/y_end`; type comes from `subEventName`. Opposition strength comes from the odds in `row_per_match.csv.gz`.
- **Weather → fouls and cards:** `row_per_match.csv.gz` has kickoff time (`dateutc`) and `venue` for the weather lookup. `row_per_team_per_match.csv.gz` has `Foul` and `red_card`.
- **Shot → goal:** `events_in_matches.csv.gz` filtered to `eventName = "Shot"` (and `subEventName = "Free kick shot"` / `"Penalty"`). Goal = tag `101`. The preceding action is the previous event in the same match, sorted by `matchPeriod`, `eventSec`.

### Good to know

- **`tags`** are Wyscout tag IDs separated by spaces (e.g. `"703 1801"`). Match whole tags, not substrings. Useful tags: `101` goal, `102` own goal, `1801` accurate, `1802` not accurate, `1701` red card, `1702` yellow card, `1703` second yellow.
- **There is no yellow-card column yet.** Derive it from tag `1702`.
- **Coordinates** are 0–100 (% of pitch length/width), and every team attacks from left to right (x = 100 is the opponent's goal).
- **`dateutc`** is in UTC, not local time.
- **`venue`** is only a stadium name (20 venues). Add coordinates yourself for weather data.
- **Goals:** event data has 988 goals from shots and free kicks; match scores total 1,018. The difference is almost entirely own goals (29 events with tag `102`), which aren't shots.
- **Penalties** are 56 of those goals. Consider dropping or flagging them for the shot model.
