
# MLB Analytics Open Data (Dugout Nightly)

Weekly MLB batting and pitching with expected stats, pitch arsenals, games, ballparks and run value models. Updated every week from the live data on [dugoutnightly.com](https://dugoutnightly.com/data-license?utm_source=github).

Last update: **2026-12-28** · 61 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/mlb-analytics-open-data/main/data/"
df = pd.read_csv(base + "teams.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/mlb-analytics-open-data", "teams")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/mlb-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/mlb-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/mlb-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.24930467
- Live JSON API: https://dugoutnightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### teams
Team season metrics: record, runs scored and allowed, Pythagorean wins, expected wins, luck, batting (wOBA, xwOBA, wRC+, barrel %, chase %) and pitching (ERA, FIP, K %, xwOBA allowed, velocity).

- `data/teams.csv` (30 rows, 29 columns)

Live JSON: https://dugoutnightly.com/api/open?part=teams

### batting
Batter season lines (25+ plate appearances): counting stats plus wOBA, expected batting average (xBA), expected wOBA (xwOBA), wRC+, run expectancy (RE24), win probability added (WPA), exit velocity, barrel %, swing decisions.

- `data/batting.csv` (592 rows, 37 columns)

Live JSON: https://dugoutnightly.com/api/open?part=batting

### pitching
Pitcher season lines (25+ batters faced): counting stats plus ERA, FIP, K %, BB %, wOBA and xwOBA allowed, RE24, WPA, velocity, whiff %, CSW %.

- `data/pitching.csv` (731 rows, 33 columns)

Live JSON: https://dugoutnightly.com/api/open?part=pitching

### pitch-arsenal
Every pitcher's arsenal (25+ pitches of a type): usage overall and by batter hand, velocity, spin, induced vertical break, horizontal break, extension, whiff %, chase %, CSW %, xwOBA on contact.

- `data/pitch-arsenal.csv` (3083 rows, 18 columns)

Live JSON: https://dugoutnightly.com/api/open?part=pitch-arsenal

### games
Every finished game this season: date, teams, score, innings, hits, errors, ballpark, attendance and duration.

- `data/games.csv` (2469 rows, 18 columns)

Live JSON: https://dugoutnightly.com/api/open?part=games

### ballparks
Every ballpark: location, elevation, roof, surface, capacity, orientation and the official outfield wall distances.

- `data/ballparks.csv` (30 rows, 19 columns)

Live JSON: https://dugoutnightly.com/api/open?part=ballparks

### run-expectancy
Run expectancy: expected runs for the rest of the inning in each of the 24 base-out states, with sample sizes.

- `data/run-expectancy.csv` (24 rows, 5 columns)

Live JSON: https://dugoutnightly.com/api/open?part=run-expectancy

### linear-weights
Linear weights: run value of each event (single, double, walk, strikeout and so on) and the wOBA weights and scale.

- `data/linear-weights.csv` (7 rows, 6 columns)

Live JSON: https://dugoutnightly.com/api/open?part=linear-weights

### xstats-model
Expected-stats model: expected batting average and expected wOBA for every 1 mph exit velocity by 2 degree launch angle bin, with calibration.

- `data/xstats-model-grid.csv` (9180 rows, 4 columns)
- `data/xstats-model-calibration.csv` (10 rows, 4 columns)

Live JSON: https://dugoutnightly.com/api/open?part=xstats-model

### win-expectancy
Home win probability by inning, half, outs, base state and score difference (home minus away, -10 to +10), with calibration.

- `data/win-expectancy-table.csv` (10080 rows, 6 columns)
- `data/win-expectancy-calibration.csv` (10 rows, 4 columns)

Live JSON: https://dugoutnightly.com/api/open?part=win-expectancy

### team-records
Team record splits for the regular season, one row per club: home and away, one-run, blowout (5+ runs), extra-inning, day and night, division and interleague records, shutouts, runs, longest winning and losing streaks.

- `data/team-records.csv` (30 rows, 32 columns)

Live JSON: https://dugoutnightly.com/api/open?part=team-records

### team-game-logs
Team game logs, one row per club per finished game (regular season and postseason): opponent, score, result, running record, starting pitcher, the club's wOBA and xwOBA that day, our pre-game win probability, days since the last game and miles travelled from the previous ballpark.

- `data/team-game-logs.csv` (4938 rows, 32 columns)

Live JSON: https://dugoutnightly.com/api/open?part=team-game-logs

### standings-history
Standings day by day through the regular season, one row per club for every date on which a game was played: wins, losses, winning percentage, runs scored and allowed, games behind the division leader and division rank at the end of that day.

- `data/standings-history.csv` (5520 rows, 13 columns)

Live JSON: https://dugoutnightly.com/api/open?part=standings-history

### head-to-head
Head-to-head regular-season records, one row per club and opponent: games, wins and losses overall, at home and away, one-run games, runs scored and allowed.

- `data/head-to-head.csv` (870 rows, 14 columns)

Live JSON: https://dugoutnightly.com/api/open?part=head-to-head

### team-innings
Scoring by inning in the regular season, one row per club and inning (1 to 9, and 10 for all extra innings together): innings batted, runs scored, runs allowed, runs per inning and the share of innings in which the club scored.

- `data/team-innings.csv` (300 rows, 11 columns)

Live JSON: https://dugoutnightly.com/api/open?part=team-innings

### postseason-series
Postseason series results, one row per series (Wild Card, Division Series, League Championship Series, World Series) for every postseason in our database: winner, loser, games won by each, runs, the club with home field, first and last date.

- `data/postseason-series.csv` (22 rows, 14 columns)

Live JSON: https://dugoutnightly.com/api/open?part=postseason-series

### game-excitement
Win-probability summary of every finished game (regular season and postseason), one row per game, from our win expectancy model: excitement index (total win probability moved), biggest single swing, average and peak leverage, go-ahead plays, the largest deficit the winner overcame, the winner's lowest win probability and a walk-off flag.

- `data/game-excitement.csv` (2469 rows, 19 columns)

Live JSON: https://dugoutnightly.com/api/open?part=game-excitement

### batter-game-logs
Batter game logs for the current season (regular season and postseason), one row per player per game with a plate appearance or a baserunning event: box score line plus batted balls, average exit velocity, xwOBA, run expectancy added (RE24) and win probability added (WPA) in that game.

- `data/batter-game-logs.csv` (50770 rows, 35 columns)

Live JSON: https://dugoutnightly.com/api/open?part=batter-game-logs

### pitcher-game-logs
Pitcher game logs for the current season (regular season and postseason), one row per pitcher per appearance: role, innings, hits, runs, walks, strikeouts, pitches, decision, game score, swinging and called strikes, CSW %, fastball velocity, xwOBA allowed, RE24 and WPA in that game.

- `data/pitcher-game-logs.csv` (21208 rows, 37 columns)

Live JSON: https://dugoutnightly.com/api/open?part=pitcher-game-logs

### hitting-streaks
Hitting streaks of 10 or more games in the regular season, one row per streak: player, club, first and last date, games, at-bats, hits, home runs and batting average during the streak (games without an official at-bat or sacrifice fly do not break a streak).

- `data/hitting-streaks.csv` (126 rows, 11 columns)

Live JSON: https://dugoutnightly.com/api/open?part=hitting-streaks

### batting-splits
Batter splits for the regular season, one row per player and split with 10+ plate appearances: versus left- and right-handed pitchers, home and away, bases empty and runners on, runners in scoring position, leverage (high 1.5+, low under 0.7) and calendar month, with AVG, OBP, SLG, K %, BB %, wOBA, xwOBA, RE24 and WPA.

- `data/batting-splits.csv` (8733 rows, 24 columns)

Live JSON: https://dugoutnightly.com/api/open?part=batting-splits

### pitching-splits
Pitcher splits for the regular season, one row per pitcher and split with 10+ batters faced: versus left- and right-handed batters, home and away, bases empty and runners on, runners in scoring position, leverage and calendar month, with opponents' AVG, OBP, SLG, K %, BB %, wOBA and xwOBA allowed, RE24 and WPA.

- `data/pitching-splits.csv` (10477 rows, 24 columns)

Live JSON: https://dugoutnightly.com/api/open?part=pitching-splits

### team-splits
Team splits for the regular season, one row per club, side (batting or pitching) and split: versus pitcher or batter hand, home and away, bases empty and runners on, runners in scoring position, leverage and calendar month, with AVG, OBP, SLG, K %, BB %, wOBA and xwOBA.

- `data/team-splits.csv` (1020 rows, 21 columns)

Live JSON: https://dugoutnightly.com/api/open?part=team-splits

### lineup-slots
Production by batting-order slot in the regular season, one row per club and lineup slot (1 to 9): plate appearances, hits, home runs, AVG, OBP, SLG, K %, BB %, wOBA, xwOBA and RE24 from the hitters who batted in that slot.

- `data/lineup-slots.csv` (270 rows, 20 columns)

Live JSON: https://dugoutnightly.com/api/open?part=lineup-slots

### times-through-order
Starting pitchers by time through the batting order in the regular season, one row per starter and pass (1 first time, 2 second, 3 third time or later) with 20+ batters faced: opponents' AVG, OBP, SLG, K %, BB %, wOBA and xwOBA.

- `data/times-through-order.csv` (717 rows, 21 columns)

Live JSON: https://dugoutnightly.com/api/open?part=times-through-order

### batted-ball-batters
Batted-ball profile of every batter with 25+ batted balls in the regular season: exit velocity, launch angle, hard-hit, barrel and sweet-spot rates, ground-ball, line-drive, fly-ball and pop-up shares, pull rate, fly-ball distance, wOBA and xwOBA on contact, home runs per fly ball.

- `data/batted-ball-batters.csv` (561 rows, 21 columns)

Live JSON: https://dugoutnightly.com/api/open?part=batted-ball-batters

### batted-ball-pitchers
Batted-ball profile allowed by every pitcher with 25+ batted balls in the regular season: exit velocity, launch angle, hard-hit, barrel and sweet-spot rates allowed, ground-ball, line-drive, fly-ball and pop-up shares, fly-ball distance, wOBA and xwOBA on contact, home runs per fly ball.

- `data/batted-ball-pitchers.csv` (688 rows, 19 columns)

Live JSON: https://dugoutnightly.com/api/open?part=batted-ball-pitchers

### plate-discipline-batters
Plate discipline of every batter who saw 100+ pitches in the regular season: zone rate, swing rate in and out of the zone (chase), contact rates, whiff rate, swinging-strike and called-strike rates, CSW %, first-pitch swing and first-pitch strike rates, pitches per plate appearance.

- `data/plate-discipline-batters.csv` (585 rows, 19 columns)

Live JSON: https://dugoutnightly.com/api/open?part=plate-discipline-batters

### plate-discipline-pitchers
Plate discipline induced by every pitcher who threw 100+ pitches in the regular season: zone rate, swing rate in and out of the zone (chase), contact rates, whiff rate, swinging-strike and called-strike rates, CSW %, first-pitch strike rate, pitches per batter faced.

- `data/plate-discipline-pitchers.csv` (723 rows, 19 columns)

Live JSON: https://dugoutnightly.com/api/open?part=plate-discipline-pitchers

### pitch-types
League averages by pitch type and pitcher hand in the regular season (200+ pitches): pitchers throwing it, usage, velocity, spin, induced vertical break, horizontal break, extension, zone, swing, whiff, chase and CSW rates, exit velocity and xwOBA on contact.

- `data/pitch-types.csv` (24 rows, 20 columns)

Live JSON: https://dugoutnightly.com/api/open?part=pitch-types

### counts
League results by ball-strike count in the regular season, one row per count (0-0 to 3-2): pitches thrown, zone, swing, whiff and chase rates, fastball share, then how plate appearances that reached the count ended (AVG, OBP, SLG, K %, BB %, wOBA) and our run value of the count.

- `data/counts.csv` (12 rows, 27 columns)

Live JSON: https://dugoutnightly.com/api/open?part=counts

### zones
League results by pitch location zone and batter side in the regular season (zones 1 to 9 inside the strike zone, 11 to 14 the four areas outside it): pitches, share, swing and whiff rates, called-strike rate on takes, balls in play, exit velocity and xwOBA on contact.

- `data/zones.csv` (26 rows, 11 columns)

Live JSON: https://dugoutnightly.com/api/open?part=zones

### leverage-index
Average leverage index by game situation in the regular season, from our win expectancy model: one row per inning (10 = extra innings), half and batting team's score margin (-4 or worse to +4 or better), with plate appearances, average leverage and average win probability swing.

- `data/leverage-index.csv` (164 rows, 7 columns)

Live JSON: https://dugoutnightly.com/api/open?part=leverage-index

### league-daily
League environment day by day in the regular season, one row per date: games, runs and home runs per team game, AVG, OBP, SLG, K %, BB %, wOBA, xwOBA, average exit velocity, four-seam fastball velocity, whiff rate, game duration and attendance.

- `data/league-daily.csv` (184 rows, 25 columns)

Live JSON: https://dugoutnightly.com/api/open?part=league-daily

### biggest-plays
The 1,000 plate appearances that moved win probability the most this season (regular season and postseason), from our win expectancy model: date, inning, outs, base state, score, batter, pitcher, event, runs, win probability added, leverage index and the home team's win probability before and after.

- `data/biggest-plays.csv` (1000 rows, 24 columns)

Live JSON: https://dugoutnightly.com/api/open?part=biggest-plays

### reliever-usage
Bullpen usage and leverage in the regular season, one row per pitcher with 10+ relief appearances: games, innings, average leverage index when entering, high- and low-leverage entries, average entry inning, appearances with no day of rest, multi-inning outings, pitches per outing, saves, holds, blown saves, WPA, shutdowns and meltdowns.

- `data/reliever-usage.csv` (388 rows, 20 columns)

Live JSON: https://dugoutnightly.com/api/open?part=reliever-usage

### team-pitching-staff
Rotation versus bullpen for every club in the regular season, one row per club and role: pitchers used, appearances, innings, ERA, WHIP, K %, BB %, home runs per nine, opponents' wOBA and xwOBA, RE24 and WPA.

- `data/team-pitching-staff.csv` (60 rows, 17 columns)

Live JSON: https://dugoutnightly.com/api/open?part=team-pitching-staff

### starter-ratings
Starting pitcher ratings used by our game predictions, one row per starter this season: starts, recency-weighted batters faced, xwOBA allowed, strikeout minus walk rate, quality and the rating in Elo points above an average starter, with the date of the last start.

- `data/starter-ratings.csv` (380 rows, 11 columns)

Live JSON: https://dugoutnightly.com/api/open?part=starter-ratings

### pitch-tunneling
Pitch tunneling, one row per pitcher and pair of pitch types thrown back to back in the same plate appearance (40+ sequences): separation in inches at release, at the hitter's decision point and at the plate, late break difference, velocity gap, share of true tunnels, whiffs and chases on the second pitch, and our Tunnel Score (percentile).

- `data/pitch-tunneling.csv` (2643 rows, 23 columns)

Live JSON: https://dugoutnightly.com/api/open?part=pitch-tunneling

### matchup-projections
Batter versus pitcher projections from our matchup model (dn-mx-1), one row per pair of a qualified batter and a starter with 20+ starts this season: projected strikeout, walk and home run probability per plate appearance, projected xwOBA and the arsenal-fit adjustment in xwOBA points (positive favours the batter).

- `data/matchup-projections.csv` (16080 rows, 12 columns)

Live JSON: https://dugoutnightly.com/api/open?part=matchup-projections

### war
Nightly WAR, our wins above replacement, one row per player, club and kind (bat = position player, pit = pitcher) this season: playing time, batting, baserunning, fielding, positional, league and replacement runs, FIP and RA9 inputs, average leverage, runs above replacement and WAR (FIP-based and RA9-based for pitchers).

- `data/war.csv` (1720 rows, 22 columns)

Live JSON: https://dugoutnightly.com/api/open?part=war

### fielding
Defensive metrics from our fielding model, one row per player, club and position this season: outs played, chances, plays made and expected, outs above average, range runs, arm runs, and for catchers stolen-base attempts, caught stealing above average, called pitches, framing strikes and framing runs, with total fielding runs.

- `data/fielding.csv` (3015 rows, 21 columns)

Live JSON: https://dugoutnightly.com/api/open?part=fielding

### baserunning
Baserunning runs from our model, one row per player and club this season: steals, caught stealing, pickoffs and steal runs, extra bases taken on hits, advances on fly balls, ground balls and wild pitches, double plays grounded into versus expected, and total baserunning runs.

- `data/baserunning.csv` (728 rows, 24 columns)

Live JSON: https://dugoutnightly.com/api/open?part=baserunning

### team-positions
Production by fielding position for every club this season, one row per club and position: plate appearances, wOBA, xwOBA, RE24, strikeout rate, the league xwOBA at that position, the club's rank among the 30 and its most used player there.

- `data/team-positions.csv` (330 rows, 13 columns)

Live JSON: https://dugoutnightly.com/api/open?part=team-positions

### park-factors
Run park factors for the 30 home ballparks: games in the sample, seasons used, runs per game at home and on the road (both clubs), the raw ratio, the regression weight, our regressed run factor (1.00 = neutral) and this season's raw home run factor.

- `data/park-factors.csv` (30 rows, 12 columns)

Live JSON: https://dugoutnightly.com/api/open?part=park-factors

### power-ratings
Daily power ratings for every club this season, built only from games finished before that morning: rating (1500 = average, Elo points), rank, the results, bats and arms components, rotation and bullpen points, xwOBA for and against, and the record, runs and last-ten form going in.

- `data/power-ratings.csv` (6780 rows, 19 columns)

Live JSON: https://dugoutnightly.com/api/open?part=power-ratings

### playoff-odds
Playoff odds history from our season simulation (10,000 simulated seasons per snapshot), one row per club and snapshot (opening day, every Monday, every day of the postseason): record, rating, games left, strength of schedule, projected wins with 10th and 90th percentile, and the probability of making the playoffs, winning the division, a wild card, a bye, each round, the pennant and the World Series.

- `data/playoff-odds.csv` (1770 rows, 19 columns)

Live JSON: https://dugoutnightly.com/api/open?part=playoff-odds

### game-predictions
Our pre-game win probabilities for every game this season against the result, one row per game: home win probability, both clubs' ratings, starting pitchers, the Elo-point components of the home edge (home field, results, bats, bullpen, starters) and the final score. Model probabilities, not betting odds; this season's were computed after the fact from data available before each first pitch, with a model trained on the previous season.

- `data/game-predictions.csv` (2469 rows, 26 columns)

Live JSON: https://dugoutnightly.com/api/open?part=game-predictions

### dfs-projections
Daily fantasy projections against results for every starter this season (lineup batters and starting pitchers), one row per player per game: our walk-forward projection made only from earlier games, floor, ceiling and boom probability under DraftKings and FanDuel classic scoring, the fantasy points actually scored and the projection's components. No salaries.

- `data/dfs-projections.csv` (49380 rows, 31 columns)

Live JSON: https://dugoutnightly.com/api/open?part=dfs-projections

### model-calibration
Calibration of our models, one row per model, target, sample and probability bin: bin bounds, cases, the average prediction and what actually happened, for win expectancy, expected batting average, the matchup model (K, BB, HR, xwOBA), playoff odds, game predictions, the fielding out model and the fantasy projections.

- `data/model-calibration.csv` (133 rows, 10 columns)

Live JSON: https://dugoutnightly.com/api/open?part=model-calibration

### benchmarks
How closely our metrics match an independent reference, one row per metric: players compared, correlation, mean absolute difference, bias and RMSE (rate stats and expected stats against the league's public figures; WAR and its components against the league's sabermetric figures). Summary statistics only, no reference values.

- `data/benchmarks.csv` (33 rows, 9 columns)

Live JSON: https://dugoutnightly.com/api/open?part=benchmarks

### umpires
Home plate umpire season lines, one row per umpire this season: games, called pitches, accuracy against the rulebook zone, called strikes versus expected (also per 100 called pitches), runs moved by missed calls per game, average favour to the home team and to pitchers per game, in-game consistency and ABS challenges in his games.

- `data/umpires.csv` (91 rows, 22 columns)

Live JSON: https://dugoutnightly.com/api/open?part=umpires

### game-context
Conditions of every MLB game: ballpark coordinates, altitude and roof, day or night, first-pitch temperature, humidity, precipitation, wind relative to the field (out to center and across) and air density.

- `data/game-context.csv` (4946 rows, 31 columns)

Live JSON: https://dugoutnightly.com/api/open?part=game-context

### team-travel
Travel and rest for every club and game: miles flown, time zones crossed and direction, rest days, games in the last seven days, day game after a night game and game number on the road trip.

- `data/team-travel.csv` (14752 rows, 19 columns)

Live JSON: https://dugoutnightly.com/api/open?part=team-travel

### umpire-games
Home plate umpire scorecards, one row per game this season (regular season and postseason): umpire, called pitches, correct calls, accuracy, called strikes versus expected, missed calls, runs moved, favour to the home team and to pitchers in runs, consistency and ABS challenges.

- `data/umpire-games.csv` (2469 rows, 25 columns)

Live JSON: https://dugoutnightly.com/api/open?part=umpire-games

### missed-calls
Every missed ball-strike call this season by our rulebook-zone model, one row per pitch: game, umpire, inning, count, batter, pitcher, the call made, how many inches it missed by, the run value moved, leverage index, leverage-weighted impact and whether an ABS challenge overturned it. Derived measures only, no pitch coordinates.

- `data/missed-calls.csv` (26422 rows, 22 columns)

Live JSON: https://dugoutnightly.com/api/open?part=missed-calls

### abs-challenges
Every ABS (automated ball-strike) challenge this season, one row per challenged pitch: game, inning, count, the club and player who challenged and his role, batter, pitcher, home plate umpire, the umpire's original call, whether it was overturned, and for calls our zone model also graded as missed, the inches missed and run value.

- `data/abs-challenges.csv` (8049 rows, 24 columns)

Live JSON: https://dugoutnightly.com/api/open?part=abs-challenges

### batter-game-xstats
Expected stats and run values of every batter in every game of the current season (regular season and postseason), one row per batter per game: plate appearances and batted balls graded by our models, expected hits, expected batting average (xBA), xBA and xwOBA on contact, xwOBA per plate appearance, run expectancy added (RE24), win probability added (WPA) and average leverage, with the game's start and end time in UTC. Every number is a Dugout Nightly model output (our expected-stats, run expectancy and win expectancy models) under CC BY 4.0; official box-score statistics are deliberately not included.

- `data/batter-game-xstats.csv` (50460 rows, 21 columns)

Live JSON: https://dugoutnightly.com/api/open?part=batter-game-xstats

### pitcher-game-xstats
Expected stats allowed and run values of every pitcher in every game of the current season (regular season and postseason), one row per pitcher per game: role, batters faced and batted balls graded by our models, expected hits allowed, xBA and xwOBA allowed (overall and on contact), run expectancy saved (RE24), win probability added (WPA), leverage when entering and on average, and the CSW, whiff and chase rates we compute from every pitch, with the game's start and end time in UTC. Every number is a Dugout Nightly model output or our own pitch-by-pitch calculation under CC BY 4.0; official box-score statistics are deliberately not included.

- `data/pitcher-game-xstats.csv` (21203 rows, 26 columns)

Live JSON: https://dugoutnightly.com/api/open?part=pitcher-game-xstats

## Point-in-time and versions

- Data as of: **2026-12-28T06:11:42Z** (time of this export, UTC). Each table reflects Dugout Nightly's live data at that moment; the most recent data refresh behind these tables was 2026-12-28T06:06:17.245Z (per table: `datapackage.json`, field `data_as_of`).
- Model version: `lw,re,we,xw:2026-12-23; po,dfs:2026-12-07; gp(dn-gp-1):2026-12-28; mx(dn-mx-1):2026-12-27; code 02cc907c` (model identifiers published by the site's open API and the short hash of the site code in production when the export ran). The same value is in `datapackage.json` (`model_version`).
- This GitHub / Hugging Face / Kaggle copy is **overwritten every week** and current-season tables are recomputed, so figures can change between weeks (late corrections, model retraining). For point-in-time research (backtests, reproducible papers) use the **monthly Zenodo versions**: each one is frozen, never edited, and has its own DOI (all versions: https://doi.org/10.5281/zenodo.24930467).
- Game, match and fight times: `start_utc` and `end_utc` are ISO 8601 UTC. `end_utc` is filled only from a recorded time (never estimated) and is empty when unknown or when the game has not finished.
  - start_utc: Actual first-pitch time from the official game feed (UTC, to the second); the scheduled start time for games without a recorded first pitch (games not yet played).
  - end_utc: Wall-clock end of the game's last play as recorded in the official play-by-play (UTC, to the second), available for every finished game since 2025 (100% of completed games); null for games not finished, cancelled or postponed.
  - `games`: end_utc filled in 2469 of 2469 rows (earliest 2026-03-26)
  - `team-game-logs`: end_utc filled in 4938 of 4938 rows (earliest 2026-03-26)
  - `game-excitement`: end_utc filled in 2469 of 2469 rows (earliest 2026-03-26)
  - `batter-game-logs`: end_utc filled in 50770 of 50770 rows (earliest 2026-03-26)
  - `pitcher-game-logs`: end_utc filled in 21208 of 21208 rows (earliest 2026-03-26)
  - `biggest-plays`: end_utc filled in 1000 of 1000 rows (earliest 2026-03-27)
  - `game-predictions`: end_utc filled in 2469 of 2469 rows (earliest 2026-03-26)
  - `dfs-projections`: end_utc filled in 49380 of 49380 rows (earliest 2026-03-26)
  - `game-context`: end_utc filled in 4946 of 4946 rows (earliest 2025-03-18)
  - `team-travel`: end_utc filled in 9892 of 14752 rows (earliest 2025-03-18)
  - `umpire-games`: end_utc filled in 2469 of 2469 rows (earliest 2026-03-26)
  - `missed-calls`: end_utc filled in 26422 of 26422 rows (earliest 2026-03-26)
  - `abs-challenges`: end_utc filled in 8049 of 8049 rows (earliest 2026-03-26)
  - `batter-game-xstats`: end_utc filled in 50460 of 50460 rows (earliest 2026-03-26)
  - `pitcher-game-xstats`: end_utc filled in 21203 of 21203 rows (earliest 2026-03-26)

## How to cite
DOI: [10.5281/zenodo.24930467](https://doi.org/10.5281/zenodo.24930467) (Zenodo, always resolves to the latest version)


> Source: Dugout Nightly, dugoutnightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Dugout Nightly with a link to https://dugoutnightly.com.
Full terms: https://dugoutnightly.com/data-license

```bibtex
@dataset{mlb_analytics_open_data,
  title     = {MLB Analytics Open Data (Dugout Nightly)},
  author    = {Dugout Nightly},
  year      = {2026},
  publisher = {Zenodo},
  url       = {https://dugoutnightly.com/data-license},
  doi       = {10.5281/zenodo.24930467}
}
```

## Notes

- Metrics are computed by Dugout Nightly from public game data; definitions and methods are on https://dugoutnightly.com/methodology.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Team and league names are used only to identify the teams; this dataset is independent and not affiliated with any league or team.
