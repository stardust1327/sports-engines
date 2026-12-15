# Running record

Every pick is logged before kickoff, graded after. One week is too small a
sample to judge an engine; the record means more as it grows.

## Against the moneyline (checked 2026-10-12)

Details, method and re-run steps: `moneyline/README.md`. Grading only; lines
never feed a pick. On every game each model rated out of sample, betting $100 on
every pick at the closing moneyline: NFL engine (2019-2025, 1,522 games) -3.4%,
NFL framework (2022-2025, 893) -4.6%, college engine (2024-2026, 1,256) -1.2%,
college framework (2022-2026, 2,356) -3.4%. That's about what betting every
favorite returns. All four pick fewer winners than the moneyline favorite, and
the closing line's win chances are more accurate than every model's.

## Backtest audit (owner's request, 2026-10-24)

The owner asked for at least 4-5 seasons of backtesting for both sports after
recent results looked off. Details, scripts and per-game files:
`audit_2026-10-24/README.md`. Nothing in the engines or frameworks changed.

- Multi-season backtests, every game predicted only from earlier plays: college
  engine 2021-2025 1945-834 (70.0%; weeks 4-8 67.3%), college framework
  2021-2025 1873-906 (67.4%; weeks 4-8 64.4%), NFL engine 2016-2025 1332-809
  (62.2%; 2016-2018, never used to pick its settings, 60.9%), NFL framework
  2022-2025 558-335 (62.5%; weeks 4-8 57.1%). Stated win chances match how often
  picks won in every tier.
- The college engine's earlier backtest covered only 2025, the season its
  ridge penalty was tuned on (2025: 71.7%; the four untuned seasons: 69.6%).
- The frameworks' backtests use the QB who actually played most in each game.
  With the previous game's starter instead (what live picks use): NFL 558-335
  either way, college 67.4% vs 67.5%. No material effect.
- Live picks match the backtest code: NFL engine 28 of 28 picks identical,
  college engine 70 of 71 (one 50.7% / 49.3% coin flip). Every logged grade
  re-checked against ESPN: no differences.
- Live so far vs expected (sum of win chances): NFL engine 11-11-1 vs 14.8,
  NFL framework 15-7-1 vs 14.5, college engine 39-25 vs 43.5, college framework
  27-18 vs 30.0. At each model's early-season backtest rate, the NFL and
  college engine records (or worse) come up about 1 time in 6. Verdict: no bug
  found; normal early-season variance, with the framework's 9-2-1 Week 5 the
  lucky outlier.

README "How far to trust it" now shows these multi-season numbers (owner
approved, 2026-10-24).

**Improvement tests (owner's question, same day):**
`proposals/improvement_tests_2026-10-24/README.md`. Tested on the same seasons:
college recency weighting, FCS-opponent down-weighting, separate pass and run
ratings (both sports), two-season calibration (college) and a 50/50
engine-framework blend (both sports). None picked more winners; two-season
calibration and the NFL blend made the win chances slightly more accurate with
the same picks. Nothing proposed for the locked method. When the two models
split, the engine has been right more often (college 57%, NFL 55%).

## College football

### 2026-10-10 (23 games from the 12:30 PM Phoenix kickoffs on)

Files: `cfb_2026-10-10.csv` (engine), and `cfb_2026-10-10_picks_and_results.pdf` /
`cfb_2026-10-10_both_lists.csv` (every game, both lists, final scores)

| Tier | Record |
|---|---|
| 70%+ | 6-1 (only Toledo lost) |
| 60-70% | 3-5 |
| Under 60% (coin flips) | 2-2 |
| **Total** | **11-8** |

No picks (starting QB out or unconfirmed): Ole Miss at Vanderbilt, UCLA at
Oregon (UCLA won 17-15), Virginia Tech at Cal, Tennessee at Arkansas.

For comparison, a pick list from an earlier Claude chat (written without
numbers behind it) went 26-10 over 36 games that day. On the 19 games both
picked it went 15-4, and it won 5 of the 6 games where the two disagreed.

## NFL

### 2026 Week 5 (official): college method with the approved NFL settings

File: `nfl_cfbmethod_2026_week05_picks.csv`. Grade it after Monday night with
`python3 nfl_cfbmethod/grade.py --season 2026 --week 5`.

| Pick | Win chance |
|---|---|
| Rams over Bills (Monday) | 74.5% |
| Jaguars over Eagles (London) | 74.5% |
| Bengals over Dolphins | 74% |
| Patriots over Raiders | 70% |
| Texans over Titans | 64% |
| Cardinals over Lions | 59% |
| Vikings over Saints | 59% |
| Colts over Steelers | 58.5% |
| Jets over Browns | 56% |
| Commanders over Giants | 56% |
| Chargers over Broncos | 56% |
| Seahawks over 49ers | 55.5% |

No pick: Bears at Packers (Caleb Williams questionable, Tyson Bagent starts),
Ravens at Falcons (Lamar Jackson out, Tyler Huntley starts).

Result (Sunday graded 2026-10-11; Rams-Bills Monday pending): **6-4-1**.
Won: Jaguars, Bengals, Patriots, Texans, Vikings, Jets. Lost: Cardinals, Colts,
Chargers, Seahawks. Tie: Giants 27, Commanders 27. Closing-line favorite went
9-1-1 on the same games; the engine's 3 picks of the market underdog all lost.
Brier: engine 0.1842, closing line 0.1356. Graded with the tie fix to `grade.py`
(2026-10-11; before it, a tie was scored as an away-team win, so this printed
6-5). Graded file: `nfl_cfbmethod_2026_week05_graded.csv`.

Final with Monday night (graded 2026-10-12 9:51 PM Phoenix): **6-5-1**. Lost
Rams 75% (Bills 37, Rams 34; closing line had the Rams at 62%). Closing-line
favorite 9-2-1 on the same 12 games. Brier: engine 0.2151, closing line 0.1566.
Picks where the engine was 5+ points more confident than the close: 1-4.
No team notes applied (both were set after kickoff). Report card:
`report_2026-10-12_week5-graded.pdf`.

### 2026 Week 5: Prompt Football framework (comparison run)

Files: `prompt_nfl_2026_week05.md` (picks in the prompt's format, with rationale,
parlay and backtest) and `prompt_nfl_2026_week05_picks.csv`. This is the owner's
five-criteria prompt scored with play-by-play numbers (`prompt_football/nfl.py`);
it went 558-335 (62.5%) on a 2022-2025 backtest, against the engine's 64.0% on
the same games.

| Pick | Win chance | Engine |
|---|---|---|
| Jaguars over Eagles (London) | 85% | agrees (74.5%) |
| Vikings over Saints | 76% | agrees (59%) |
| Bengals over Dolphins | 69% | agrees (74%) |
| Raiders over Patriots | 64% | Patriots 70% |
| Commanders over Giants | 63% | agrees (56%) |
| Steelers over Colts | 60% | Colts 58.5% |
| 49ers over Seahawks | 57% | Seahawks 55.5% |
| Jets over Browns | 57% | agrees (56%) |
| Lions over Cardinals | 56% | Cardinals 59% |
| Broncos over Chargers | 55% | Chargers 56% |
| Texans over Titans | 53% | agrees (64%) |
| Rams over Bills (Monday) | 53% | agrees (74.5%) |

Parlay ($25): Jaguars + Vikings + Bengals. Same no-picks as the engine.

Both sets side by side: `nfl_2026_week05_engine_vs_framework.pdf` (made by
`make_nfl_2026_week05_report.py`). The engine was re-run at 4:50 AM Sunday and
matched the logged picks exactly.

Result (Sunday; Rams-Bills Monday pending): **9-1-1**. Only loss: Raiders
(Patriots won 45-17). Tie: Commanders-Giants 27-27. Parlay (Jaguars + Vikings +
Bengals) hit. On the 5 games where the two models disagreed, the framework went
4-1 (Steelers, 49ers, Lions, Broncos right; Raiders wrong). Graded file:
`prompt_nfl_2026_week05_graded.csv`.

Final with Monday night: **9-2-1**. Lost Rams 53% (Bills 37, Rams 34). The Rams
were the only Week 5 game where both models picked the same team and lost.

Earlier Week 5 runs, kept to compare after the games (all pending):

- `nfl_cfbmethod-3seasons_2026_week05_picks.csv`: first tuning (3 seasons, no
  recency): Jaguars 74%, Patriots 71%, Rams 71%, Bengals 69%, Texans 63%, ...
- `nfl_cfbmethod-untuned_2026_week05_picks.csv`: college settings unchanged:
  Jaguars 79%, Rams 67%, Patriots 62%, Broncos 61%, ...
- `nfl_2026_week05_picks.csv`: the retired quarterback version: Texans 72%,
  Jaguars 66%, Patriots 64%, Broncos 60%, ...

### 2026 Week 6 (logged Sunday night 2026-10-11, before QB reports)

PDF of Week 5 graded plus these picks and the midweek college picks:
`results_and_next_picks_2026-10-11.pdf` (made by `make_2026-10-11_report.py`).

Engine file: `nfl_cfbmethod_2026_week06_picks.csv`. Framework file:
`prompt_nfl_2026_week06_picks.csv`. Recheck QBs before each kickoff.

| Game | Engine | Framework |
|---|---|---|
| Seahawks at Broncos (Thu) | Seahawks 54% | Seahawks 50% |
| Texans vs Jaguars (London) | Jaguars 56% | Jaguars 74% |
| Titans at Colts | Colts 73% | Colts 56% |
| Jets at Patriots | Patriots 67% | **Jets 51%** |
| Saints at Giants | Giants 60% | Giants 59% |
| Panthers at Eagles | Panthers 57.5% | Panthers 61.5% |
| Cardinals at Rams | Rams 75% | Rams 74% |
| Chargers at Chiefs | Chiefs 61% | Chiefs 80% |
| Bills at Raiders | Bills 68% | Bills 59% |
| Cowboys at Packers | Packers 59% | Packers 53% |
| Commanders at 49ers (Mon) | 49ers 82% | 49ers 79% |

No pick (both): Bears at Falcons (Caleb Williams status unconfirmed), Ravens at
Browns (Lamar Jackson status unconfirmed), Steelers at Buccaneers (Baker
Mayfield, thumb, return unconfirmed).

Team note added Monday night 2026-10-12, before any Week 6 kickoff: the owner
marked the Rams unreliable, docked 3 points. Cardinals at Rams with the note:
engine **Rams 67%** (75% alone), framework **Rams 66%** (74% alone, predicted
Rams 26-21). The pick doesn't change; the Rams drop out of the 70%+ tier.

Second note, 9:33 PM: the Bills, max effort, slightly boosted 1.5 points. Bills
at Raiders with the note: engine **Bills 72%** (68% alone), framework **Bills
64%** (59% alone, predicted Bills 27-23). The pick doesn't change; the engine's
Bills move up into the 70%+ tier.

### 2026 Week 6 refreshed Thursday 2026-10-15 (after Wednesday's practice reports)

Run at the owner's request, 6:35 AM Phoenix. The Sunday-night run came before
Week 5's Monday game, so both models were re-run with it included (Bills 37,
Rams 34; nflverse play-by-play and FTN charting through Week 5) and merged with
`merge_rerun.py` (all 14 games still not started). PDF:
`report_2026-10-15_week6-picks.pdf`. Win chances include the owner's team notes;
splits in bold.

| Game | Engine (official) | Framework |
|---|---|---|
| Seahawks at Broncos (Thu) | **Seahawks 53.5%** | **Broncos 51.1%** (22-21) |
| Texans vs Jaguars (London) | Jaguars 56.5% | Jaguars 71.8% (27-20) |
| Titans at Colts | Colts 72.2% | Colts 58.0% (24-22) |
| Jets at Patriots | Patriots 66.5% | Patriots 52.8% (24-23) |
| Saints at Giants | Giants 59.6% | Giants 61.5% (25-22) |
| Panthers at Eagles | Panthers 57.6% | Panthers 62.3% (26-22) |
| Cardinals at Rams* | Rams 67.4% (75.2% alone) | Rams 67.1% (75.0% alone; 27-21) |
| Chargers at Chiefs | Chiefs 61.5% | Chiefs 79.5% (27-17) |
| Bills* at Raiders | Bills 71.3% (67.2% alone) | Bills 64.3% (59.7% alone; 28-23) |
| Cowboys at Packers | Packers 58.4% | Packers 55.6% (26-24) |
| Commanders at 49ers (Mon) | 49ers 82.7% | 49ers 78.7% (29-19) |

\* The owner's team notes: Rams unreliable -3, Bills max effort +1.5. Neither
changes a pick.

No pick (both), from the official practice reports through Wednesday:
- Bears at Falcons: Caleb Williams (hamstring) Week 6 status unconfirmed: full in
  Wed estimated practice report, coach says it will be close.
- Ravens at Browns: Lamar Jackson (ankle) Week 6 status unconfirmed: did not
  practice Wed.
- Steelers at Buccaneers: Baker Mayfield (thumb) did not practice Wed; return
  unconfirmed (Jalon Daniels started the last 2).

Changes from Sunday night: the framework flipped two coin flips, Jets to
**Patriots 52.8%** (now agrees with the engine) and Seahawks to **Broncos 51.1%**
(now the only split). The engine's picks are unchanged; every win chance moved
less than a point. Same three no-picks, reasons updated.

QB check: every other starter is off the report or practiced fully on Wednesday
(full with an injury listed: Michael Penix Jr. rib, Bryce Young knee, Daniel Jones
ankle, Patrick Mahomes knee, Drake Maye shoulder, Tyler Shough hand, Jalen Hurts
calf). Thursday's game: Sam Darnold and Bo Nix are off the final report.
Commanders and 49ers (Monday) hadn't posted a report as of Wednesday evening. The
Friday lock settles Williams, Jackson and Mayfield.

### 2026 Week 6: Thursday night graded, picks refreshed Thursday 2026-10-15 evening

Run at the owner's request, 9 PM Phoenix, after Thursday's practice reports.
PDF: `report_2026-10-15_thursday-night.pdf`.

**Thursday night: Broncos 17, Seahawks 14 (OT).** Engine (official) Seahawks
53.5%: lost. Framework Broncos 51.1%: won. The closing line had the Seahawks at
58%, so the market favorite lost too. Sam Darnold and Bo Nix started, as
expected; no team note involved. Week 6 so far: **engine 0-1, framework 1-0**
(graded files `nfl_cfbmethod_2026_week06_graded.csv` and
`prompt_nfl_2026_week06_graded.csv`; the other 13 games pending).

**New no-pick: Panthers at Eagles.** The Eagles ruled Jalen Hurts out (blood
clot in his calf); Tanner McKee is expected to start. Both models had picked the
Panthers (engine 57.6%, framework 62.3%); both files now carry the no-pick.

Both models were re-run for the Sunday and Monday games with the four no-picks
and merged with `merge_rerun.py` (13 games, none started). The engine's ESPN
play-by-play now includes Thursday's game; nflverse's files didn't have it yet,
so the framework's numbers are unchanged. Every engine win chance moved less
than a point. Win chances include the owner's team notes; the models agree on
all 9 picks.

| Game | Engine (official) | Framework |
|---|---|---|
| Texans vs Jaguars (London) | Jaguars 56.6% | Jaguars 71.8% (27-20) |
| Titans at Colts | Colts 72.6% | Colts 58.0% (24-22) |
| Jets at Patriots | Patriots 66.5% | Patriots 52.8% (24-23) |
| Saints at Giants | Giants 59.9% | Giants 61.5% (25-22) |
| Cardinals at Rams* | Rams 67.2% (75.0% alone) | Rams 67.1% (75.0% alone; 27-21) |
| Chargers at Chiefs | Chiefs 61.6% | Chiefs 79.5% (27-17) |
| Bills* at Raiders | Bills 71.8% (67.8% alone) | Bills 64.3% (59.7% alone; 28-23) |
| Cowboys at Packers | Packers 58.5% | Packers 55.6% (26-24) |
| Commanders at 49ers (Mon) | 49ers 82.4% | 49ers 78.7% (29-19) |

\* The owner's team notes: Rams unreliable -3, Bills max effort +1.5. Neither
changes a pick.

No pick (both), from the practice reports through Thursday:
- Bears at Falcons: Caleb Williams (hamstring) Week 6 status unconfirmed: full
  practice Wed and Thu, but he says he still has medical protocols to complete
  and doesn't know if he'll play.
- Ravens at Browns: Lamar Jackson (ankle) Week 6 status unconfirmed: did not
  practice Wed or Thu.
- Panthers at Eagles: Jalen Hurts (blood clot in calf) ruled out by the Eagles;
  Tanner McKee expected to start.
- Steelers at Buccaneers: Baker Mayfield (thumb) did not practice Wed or Thu,
  Bucs OC says he's not quite ready this week; Jalon Daniels expected to start.

QB check: every other starter is off the report or practiced fully on Thursday
(full with an injury listed: Michael Penix Jr. ribs, Bryce Young knee, Daniel
Jones ankle, Patrick Mahomes knee, Drake Maye shoulder, Tyler Shough hand).
Monday's game: Jayden Daniels was a full participant in the Commanders' first
report; Brock Purdy isn't on the 49ers' report. Friday's game statuses (the
Friday lock) settle Williams, Jackson and Mayfield.

### 2026 Week 6 locked Friday 2026-10-16 (after the 1 PM Pacific game statuses)

Friday lock, scheduled check-in C. PDF: `report_2026-10-16_friday-lock.pdf`.
Both models re-run for the Sunday and Monday games with the no-picks (engine
re-run; framework with `--refresh` for this season's nflverse files) and merged
with `merge_rerun.py` (13 games, none started). **No pick changed and no win
chance moved**; the team notes still change no pick. Locked picks (win chances
include the owner's team notes; the models agree on all 9):

| Game | Engine (official) | Framework |
|---|---|---|
| Texans vs Jaguars (London) | Jaguars 56.6% | Jaguars 71.8% (27-20) |
| Titans at Colts | Colts 72.6% | Colts 58.0% (24-22) |
| Jets at Patriots | Patriots 66.5% | Patriots 52.8% (24-23) |
| Saints at Giants | Giants 59.9% | Giants 61.5% (25-22) |
| Cardinals at Rams* | Rams 67.2% (75.0% alone) | Rams 67.1% (75.0% alone; 27-21) |
| Chargers at Chiefs | Chiefs 61.6% | Chiefs 79.5% (27-17) |
| Bills* at Raiders | Bills 71.8% (67.8% alone) | Bills 64.3% (59.7% alone; 28-23) |
| Cowboys at Packers | Packers 58.5% | Packers 55.6% (26-24) |
| Commanders at 49ers (Mon) | 49ers 82.4% | 49ers 78.7% (29-19) |

\* The owner's team notes: Rams unreliable -3, Bills max effort +1.5.

No pick (both), from Friday's official game statuses:
- Bears at Falcons: Caleb Williams (hamstring) questionable on Friday's report:
  full practice all week, but he says he doesn't know yet if he's playing.
  Check-in F (Sunday inactives) settles it.
- Ravens at Browns: Lamar Jackson (ankle) ruled out; Tyler Huntley starts.
- Panthers at Eagles: Jalen Hurts (blood clot in calf) ruled out; Tanner McKee
  expected to start.
- Steelers at Buccaneers: Baker Mayfield (right thumb) ruled out; Jalon Daniels
  starts.

QB check: no other quarterback has a game status for Sunday (Michael Penix Jr.,
ribs, has no designation and is cleared to start; the Browns' Dillon Gabriel,
back, is out but Deshaun Watson starts). Monday's game statuses come Saturday;
Jayden Daniels and Brock Purdy have no injury news. Sunday's check (F) confirms
the early-game inactives and Williams; Monday's check (G) confirms Daniels and
Purdy.

### Team notes (NFL, the owner's; added 2026-10-12)

`team_notes.json` (the notes), `team_notes.py` (how they're applied and
graded), `team_notes_graded.csv` (every graded pick with a noted team). From
watching the games, the owner marks a team by hand, case by case: unreliable
(docked) or max effort (slightly boosted). The note moves its predicted margin
in both models for games after it was set. Official picks and records include
the notes; the model-alone numbers stay beside them.

Each note runs out 3 weeks after the owner's last read on that team unless the
owner renews it (added 9:41 PM at the owner's OK; `team_notes.py renew` logs a
new read and starts the clock over).

| Team | Note | Since | Runs out unless renewed | Graded games | Scorecard |
|---|---|---|---|---|---|
| Rams | Unreliable, -3 points | 2026-10-12 9:14 PM Phoenix | 2026-11-02 9:14 PM Phoenix | 0 | First noted game: Week 6, Cardinals at Rams |
| Bills | Max effort, +1.5 points | 2026-10-12 9:33 PM Phoenix | 2026-11-02 9:33 PM Phoenix | 0 | First noted game: Week 6, Bills at Raiders |

**Both notes cleared Saturday 2026-10-17, 1:05 AM Phoenix, at the owner's word**
("Can we remove the Bills and Rams owner note. I decided I don't like it"), before
any noted game kicked off, so neither note was ever graded. Week 6 official picks
are now the model-alone numbers; no pick changes: Cardinals at Rams, engine
**Rams 75.0%**, framework **Rams 75.0%** (was 67.2% / 67.1% with the note); Bills
at Raiders, engine **Bills 67.8%**, framework **Bills 59.7%** (was 71.8% / 64.3%).
No team notes are in force. PDF: `report_2026-10-17_nfl-week6-picks.pdf`
(re-made).

**Team notes turned off Saturday 2026-10-17, 1:10 AM Phoenix, at the owner's
word** ("Turn it off and drop the page"). No note applies to any pick, record or
PDF from here on, and the notes page is gone from the PDFs. Official NFL picks
are the engine's own. `team_notes.py` and `team_notes.json` stay in the repo as
a record. NFL Week 6 PDF re-made without the page.

**Week 6 re-run Saturday 2026-10-17, 6:45 PM Pacific, at the owner's request**
(lost copy). Both models re-run for the Sunday and Monday games (framework with
`--refresh`) and merged: no pick and no win chance changed. Monday statuses:
Jayden Daniels has no designation (Marcus Mariota out), Brock Purdy isn't on the
49ers' report; 49ers pick stands. Bears at Falcons stays a no pick: NFL Network
and ESPN sources say Caleb Williams is expected to start, but the Bears haven't
confirmed it; Sunday's inactives settle it. Latest PDF:
`report_2026-10-17_nfl-week6-picks-LATEST-saturday-night.pdf`.

**Sunday check-in (F), 2026-10-18 8:45 AM Pacific (early-game inactives).**
Caleb Williams is active and back as the Bears' starter (Bears inactives:
Case Keenum as emergency third QB, Tyson Bagent the backup; PFT and CBS
inactives tracker, Oct 18). **Bears at Falcons pick comes back**: both models
re-run for the Sunday and Monday games without that no pick (framework with
`--starter "CHI=Caleb Williams"`) and merged: engine **Falcons 69.5%**,
framework **Falcons 61.0%** (25-22). No other pick or win chance changed
(Texans-Jaguars was under way and stays as logged). Michael Penix Jr. (ribs)
active and starting for the Falcons. Still no pick: Ravens (Lamar Jackson out,
Huntley starts), Eagles (Jalen Hurts out, Tanner McKee starts), Buccaneers
(Baker Mayfield out, Jalon Daniels starts), all confirmed by the inactives.
Late games: no QB on the Chargers, Chiefs, Bills, Raiders, Cowboys, Packers,
Cardinals or Rams has a game status; Jacoby Brissett stays the Cardinals'
starter. Monday: Jayden Daniels has no designation (Marcus Mariota out);
check-in G confirms. PDF: `report_2026-10-18_nfl-week6-sunday.pdf`.

Week 5's Monday game (Bills 37, Rams 34) was the only Week 5 game where both
models picked the same team and lost (the Commanders-Giants tie aside). The
owner expected the Rams to lose, but the note was set after kickoff, so it
doesn't count for that game; a read sent before kickoff would have.

### 2026 Week 6 graded through Sunday (Monday 2026-10-19; Commanders at 49ers pending)

Graded Monday 7:50 AM Phoenix at the owner's request. PDF:
`report_2026-10-19_week6-graded.pdf`. ESPN's server was unreachable from that
session, so the final scores came from nflverse's schedule file (`games.csv`,
the same file `grade.py` reads the closing lines from); the grading itself is
the repo's `nfl_cfbmethod/grade.py` and `results/grade_picks.py`, unchanged. The
Tuesday run re-grades the whole week with ESPN after Monday night.

**Engine (official): 4-6.** Won: Bills 68%, Patriots 67%, Chiefs 62%, Packers
59%. Lost: Rams 75% (Cardinals 18, Rams 16), Colts 73% (Titans 26, Colts 20),
Falcons 69% (Bears 31, Falcons 23), Giants 60% (Saints 34, Giants 27), Jaguars
57% (Texans 34, Jaguars 31, London) and Seahawks 53% (Thursday; Broncos 17,
Seahawks 14, OT). Pending: 49ers 82%.

**Framework: 5-5.** Won: Broncos (Thursday, the only split), Patriots, Bills,
Chiefs, Packers. Lost: Jaguars, Falcons, Giants, Colts, Rams. Pending: 49ers
79%.

Closing-line check (grading only): the closing-line favorite also went 4-6 on
the engine's 10 graded games. Brier: engine 0.3073, closing line 0.2843. The
engine picked the market underdog twice (Packers won, Falcons lost); picks 5+
points more confident than the close went 1-2. All graded weeks: engine
10-11-1, closing-line favorite 13-8-1; Brier 0.2570 vs 0.2147.

Off the record (never in either record): both models would have taken the
Panthers (right; Panthers 25, Eagles 14), the Ravens (wrong; Browns 13, Ravens
10) and the Buccaneers (wrong; Steelers 26, Buccaneers 19), 1-2 each. Running
NFL total (`nopick_leans.py`): engine 1-4, framework 1-4.

Week 7 picks were not run in that session (the engine's play-by-play comes from
ESPN).

### 2026 Week 6 final (Tuesday run, 2026-10-20)

Graded Tuesday about 2:50 PM Phoenix at the owner's request. ESPN was still
unreachable (this session's network blocks `site.api.espn.com`, and PyPI too), so
the final scores again came from nflverse's `games.csv` through a wrapper that
hands them to the repo's `grade.py` and `grade_picks.py`, both unchanged. Only
the Monday game was new; the Sunday grades came out identical.

**Monday night: 49ers 23, Commanders 17.** Engine 49ers 82%: won. Framework
49ers 79%: won.

**Final: engine (official) 5-6, framework 6-5.** The framework's edge is the
Thursday split (Broncos).

Closing-line check (grading only): the closing-line favorite also went 5-6 on the
engine's 11 games. Brier: engine 0.2822, closing line 0.2635. The engine picked
the market underdog twice (1-1); picks 5+ points more confident than the close
went 2-2 (-0.79 units, -19.9% per bet). All graded weeks: engine 11-11-1,
closing-line favorite 14-8-1; Brier 0.2472 vs 0.2077; picks against the market
favorite 1-4; 5+ points more confident than the close 3-6 (-4.24 units).

Off the record: unchanged (Monday's game was a pick). Running NFL total
(`nopick_leans.py`): engine 1-4, framework 1-4.

Re-graded with ESPN's scores once ESPN was reachable again (about 3:02 PM): the
same 5-6 and 6-5, file for file.

### 2026 Week 7 (Tuesday run, 2026-10-20): framework first run (engine to follow)

Run Tuesday about 3 PM Phoenix at the owner's request. **The engine (official)
could not run**: its play-by-play comes from ESPN, which this session's network
blocks. The framework ran on nflverse data as usual, with two plumbing changes,
both outside `prompt_football/` (unchanged):
- pyarrow couldn't be installed (PyPI blocked), so the framework read nflverse's
  CSV releases of the same play-by-play and FTN charting tables instead of the
  parquet ones. Check: it reproduced the 2022-2025 backtest exactly (558-335,
  62.5%, Brier 0.2230).
- With no engine `_qbs.csv`, each team's expected starter is its last starter
  from nflverse play-by-play (most pass attempts in its last game, the same rule
  as `cfb/qbs.py`), passed with `--qbs`.

File: `prompt_nfl_2026_week07_picks.csv` (first run of the week, straight into
`results/`).

| Game (Phoenix kickoff) | Framework |
|---|---|
| Patriots at Bears (Thu 5:15 PM) | Bears 63% (26-22) |
| Steelers vs Saints (Paris, Sun 6:30 AM) | Steelers 63% (24-20) |
| 49ers at Falcons | 49ers 64% (26-21) |
| Browns at Titans | Browns 51% (23-22) |
| Colts at Vikings | Vikings 82% (27-15) |
| Dolphins at Jets | Jets 69% (26-20) |
| Broncos at Cardinals | Broncos 62% (25-21) |
| Packers at Lions | Lions 67% (28-22) |
| Rams at Raiders | Rams 63% (26-22) |
| Chiefs at Seahawks (Sun night) | Chiefs 63% (24-20) |

No pick (both models; the engine gets the same no-picks when it runs):
- Bengals at Ravens: Lamar Jackson (left ankle) Week 7 status unconfirmed:
  day-to-day, hasn't practiced since the Oct 4 injury; Jesse Minter says he could
  "potentially" practice this week (Oct 19). Tyler Huntley started the last 2.
- Buccaneers at Panthers: Baker Mayfield (dislocated right thumb) return
  unconfirmed: hasn't practiced since the injury, to be evaluated at Wednesday's
  practice; the Bucs are preparing for Jalon Daniels to start a 4th straight game
  (Oct 19).
- Giants at Texans: starter not named. Jameis Winston was benched for J.J.
  McCarthy during the Week 6 loss; John Harbaugh says the team is "honing in on a
  decision" (Oct 19).
- Cowboys at Eagles (Mon): Jalen Hurts (blood clots) on IR, expected to miss the
  rest of the season (NFL Network/ESPN, Oct 19); Tanner McKee makes his 2nd start.

QB check (news through Tuesday afternoon; the only report out is Monday's
estimate for the Thursday game): Drake Maye (right shoulder) full on the
Patriots' Monday estimate; Caleb Williams off the Bears' report. Daniel Jones
stays the Colts' starter (Shane Steichen, Oct 19; performance question, no
injury). Malik Willis (minor, undisclosed) "should be good" and was throwing
Monday (Jeff Hafley, Oct 19). Michael Penix Jr. visited the injury tent in Week
6, returned and finished ("Just say I am good"). Tyler Shough is playing through
two broken bones in his non-throwing hand. Patrick Mahomes played through his
knee listing in Week 6; Mike Macdonald kept Sam Darnold as QB1. No injury news
found for the other starters (Rodgers, Purdy, Burrow, Young, Stroud, Murray,
Geno Smith, Watson, Ward, Nix, Brissett, Love, Goff, Stafford, Cousins,
Prescott).

### 2026 Week 7 engine (official), Tuesday 2026-10-20, about 3:10 PM Phoenix

ESPN became reachable at about 3:02 PM (the owner allowed it in the account's
network settings), so the engine ran for 2026-10-22, 10-25 and 10-26 with the
four no-picks above (its first Week 7 run, straight into `results/`). Its QB
report gives the same expected starter for all 28 teams as the framework's run,
and the framework re-run with the engine's `_qbs.csv` (into `/tmp/rerun`) came
out byte-identical to the logged file, so nothing needed merging. Engine
backtest with today's data: 961-561 (70%+ 272-92, 60-70% 296-164, under 60%
393-305); 2026 so far out of sample 24-19.

Files: `nfl_cfbmethod_2026_week07_picks.csv` and `_qbs.csv` (engine),
`prompt_nfl_2026_week07_picks.csv` (framework). Splits in bold.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Patriots at Bears (Thu 5:15 PM) | Bears 50.1% | Bears 63% (26-22) |
| Steelers vs Saints (Paris, Sun 6:30 AM) | Steelers 60.5% | Steelers 63% (24-20) |
| 49ers at Falcons (10:00 AM) | 49ers 63.6% | 49ers 64% (26-21) |
| Browns at Titans (10:00 AM) | **Titans 50.7%** | **Browns 51%** (23-22) |
| Colts at Vikings (10:00 AM) | Vikings 58.0% | Vikings 82% (27-15) |
| Dolphins at Jets (10:00 AM) | Jets 75.6% | Jets 69% (26-20) |
| Broncos at Cardinals (1:05 PM) | **Cardinals 57.7%** | **Broncos 62%** (25-21) |
| Packers at Lions (1:25 PM) | Lions 58.0% | Lions 67% (28-22) |
| Rams at Raiders (1:25 PM) | Rams 79.3% | Rams 63% (26-22) |
| Chiefs at Seahawks (5:20 PM) | Chiefs 52.7% | Chiefs 63% (24-20) |

No pick (both), reasons as above: Bengals at Ravens, Buccaneers at Panthers,
Giants at Texans, Cowboys at Eagles. Off the record: engine Ravens 61%, Panthers
60%, Texans 73%, Cowboys 54%; framework Ravens 53%, Panthers 59%, Texans 70%,
Cowboys 51%.

The models agree on 8 of the 10 picks. The engine has two picks at 70%+ (Rams,
Jets); the framework has one (Vikings).

PDF: `report_2026-10-20_tuesday-run.pdf` (NFL Week 6 graded, last week's college
games graded 10-13 to 10-17, NFL Week 7 picks, college picks 10-20 to 10-23),
made with `make_report.py`.

**For the next check-ins:** Wednesday's practice reports settle Jackson and
Mayfield, plus the Giants' starter and Penix; Wednesday's report for the
Thursday game gives Maye's and Williams's statuses. A pick comes back only by
re-running both models without that no-pick (into `/tmp/rerun`, then
`merge_rerun.py`).

### 2026 Week 7 locked Saturday 2026-10-24 (owner's request; after Friday's game statuses)

Run Saturday about 4:30 AM Phoenix at the owner's request, as the Friday lock
(check-in C) for Sunday's games; no midweek or Friday check-in had been logged
since Tuesday. ESPN, nflverse and PyPI were all reachable. Both models re-run for
2026-10-25 and 10-26 with the current no-picks (engine re-run; framework with
`--refresh` and the engine's `_qbs.csv` from the same run) into `/tmp/rerun` and
merged with `merge_rerun.py` (13 games, none started; Thursday's game kept as
logged). Engine backtest with today's data: 968-554 (70%+ 272-93, 60-70%
303-162, under 60% 393-299); 2026 so far out of sample 24-19. The framework
reproduced its 2022-2025 backtest (558-335, Brier 0.2230); 2026 out of sample
27-18.

**Pick back: Giants at Texans** (engine Texans 73.3%, framework Texans 66.4%).
John Harbaugh named J.J. McCarthy the starter after Wednesday's practice: "this
is going to be our direction" (Giants.com, Oct 22). Jameis Winston is healthy and
the backup. A coach's choice going forward, not an injury fill-in, and McCarthy
has 10 career starts (Vikings), so the pick stands; framework re-run with
`--starter "NYG=J.J. McCarthy"`.

Locked picks, splits in bold:

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Steelers vs Saints (Paris, Sun 6:30 AM) | Steelers 60.5% | Steelers 63.0% (24-20) |
| 49ers at Falcons (10:00 AM) | 49ers 63.7% | 49ers 63.3% (26-22) |
| Browns at Titans (10:00 AM) | **Titans 50.6%** | **Browns 50.9%** (23-22) |
| Colts at Vikings (10:00 AM) | Vikings 58.1% | Vikings 82.3% (27-15) |
| Dolphins at Jets (10:00 AM) | Jets 75.7% | Jets 69.4% (26-20) |
| Giants at Texans (10:00 AM) | Texans 73.3% | Texans 66.4% (26-21) |
| Broncos at Cardinals (1:05 PM) | **Cardinals 57.0%** | **Broncos 62.0%** (25-21) |
| Packers at Lions (1:25 PM) | Lions 58.0% | Lions 67.2% (28-22) |
| Rams at Raiders (1:25 PM) | Rams 79.3% | Rams 63.5% (26-22) |
| Chiefs at Seahawks (5:20 PM) | Chiefs 52.9% | Chiefs 62.7% (24-20) |

No pick (both), from Friday's official game statuses:
- Bengals at Ravens: Lamar Jackson (ankle) questionable: limited in practice
  Wed-Fri, says he's trending toward playing (CBS, Oct 23); Tyler Huntley started
  the last 2.
- Buccaneers at Panthers: Baker Mayfield (right thumb) questionable: full practice
  Wed-Fri and Todd Bowles expects him to start (Field Level Media, Oct 23), not
  yet confirmed; Jalon Daniels started the last 3.
- Cowboys at Eagles (Mon): unchanged, Jalen Hurts (blood clots) on IR; Tanner
  McKee makes his 2nd start.

Off the record: engine Ravens 61.1%, Panthers 59.7%, Cowboys 53.4%; framework
Ravens 53.3%, Panthers 58.6%, Cowboys 51.0%.

QB check (Friday's game statuses, NFL.com and CBS, Oct 23): no other starting QB
has a game status. On the report without one: Patrick Mahomes (knee, full all
week), Bryce Young (knee, full all week), Jordan Love (back). Backups with
statuses: Dillon Gabriel (Browns, out), Carson Beck (Cardinals, questionable),
Drew Lock (Seahawks, questionable). Monday's statuses come later Saturday; that
game stays a no pick either way.

Changes from Tuesday: Giants at Texans is back as a pick; every other win chance
moved less than a point (largest: engine Cardinals 57.7% to 57.0%) and no pick
flipped. The models agree on 8 of 10 picks. Engine 70%+: Rams, Jets, Texans;
framework 70%+: Vikings.

PDF: `report_2026-10-24_cfb-saturday-nfl-sunday.pdf` (college graded 10-20 to
10-23, NFL picks, college picks 10-24). At the owner's request ("the NFL games
for tomorrow") its NFL page shows Sunday's 12 games only, made with
`make_report.py --dir` pointed at copies of the logged files with the NFL week
filtered to Sunday; the logged files keep all 14 games (Thursday's is final and
gets graded with the week on Tuesday).

**For the next check-ins:** Sunday's check (F) settles Jackson and Mayfield at
the early-game inactives (about 8:30 AM Phoenix); a pick comes back only by
re-running both models without that no-pick (into `/tmp/rerun`, then
`merge_rerun.py`). Monday's check (G) covers Cowboys at Eagles.

**Sunday 2026-10-25, about 2:45 AM Phoenix (owner's request):** Saturday's news
applied with `set_nopick.py` (both models; still no picks, reasons updated):
Lamar Jackson (ankle) ruled out Saturday afternoon (Adam Schefter, Jeff
Zrebiec), Tyler Huntley makes his 3rd straight start; Baker Mayfield still
questionable on the official report though Todd Bowles says he'll return
Sunday, so the pick waits for the inactives at check-in F (8:40 AM Pacific),
which re-runs both models if he's active and starting. No other quarterback
news. PDF: `report_2026-10-25_cfb-graded-nfl-weekend.pdf` (Saturday's college
games graded, NFL Sunday-Monday picks), the first with the "What to act on"
page (owner, 2026-10-24): act on Rams 79%, Jets 76%, Texans 73%; lean 49ers
64%, Steelers 60%; pass Vikings, Lions, Chiefs (under 60%), Cardinals and
Titans (under 60% and split). All seven check-ins in `CHECKINS.md` are now
scheduled tasks (owner, 2026-10-24).

**Sunday check (F), 2026-10-25, about 8:50 AM Phoenix.** Saturday's college
slate was already graded (engine 20-8, framework 18-10, entry above).
Early-game inactives: **Baker Mayfield (thumb) is active** for the Buccaneers
at Carolina (NBC Sports/Rotoworld, Oct 25, 15:34 UTC) and Todd Bowles said
Friday he returns as the starter (NFL.com, ESPN's Jenna Laine, Oct 23).
Pick back: both models re-run without that no-pick (engine for 10-25 and
10-26; framework with `--starter "TB=Baker Mayfield"` and
`--starter "NYG=J.J. McCarthy"`) into `/tmp/rerun` and merged (Steelers vs
Saints, under way in Paris, kept as logged). **Buccaneers at Panthers: engine
Panthers 59.7%, framework Panthers 60.9%** (both agree; under 60% for the
engine, so a pass on the "What to act on" page). No other pick or win chance
changed. Other early-game QBs: no starting QB inactive (FantasyPros inactives
list: only Dillon Gabriel, a Browns backup, already out); no news on the late
or night starters since Friday's statuses (none had a game status). Still no
pick (both): Bengals at Ravens (Lamar Jackson ruled out; Tyler Huntley starts)
and Cowboys at Eagles (Jalen Hurts on IR; Tanner McKee starts; Monday's check
G). PDF: `report_2026-10-25_nfl-sunday-check.pdf`.

### 2026 Week 7 final (Tuesday run, 2026-10-27)

Graded Tuesday about 7:20 AM Pacific (scheduled check-in A), all 14 games final.
Files `nfl_cfbmethod_2026_week07_graded.csv` and `prompt_nfl_2026_week07_graded.csv`.

**Engine (official) 5-7, framework 7-5** (no pick: 2 in both).
- Engine right: Rams, Steelers, Vikings, Lions, Bears. Wrong: Jets (76%),
  Texans (73%), 49ers, Panthers, Cardinals, Chiefs, Titans. 70%+ went 1-2.
- The 2 splits both went to the framework: Broncos 30-16 at Cardinals, Browns
  27-24 at Titans.
- Missed by both: Dolphins 28-25 at Jets, Giants 27-21 at Texans, Falcons 29-20
  over the 49ers, Buccaneers 43-13 at Panthers, Seahawks 20-3 over the Chiefs.

Closing-line check (grading only): on the engine's 12 games the closing-line
favorite went 8-4. Brier: engine 0.2945, closing line 0.2463. The engine picked
the market underdog 3 times (0-3); picks 5+ points more confident than the close
went 1-4 (-3.44 units). All graded weeks: engine 16-18-1, closing-line favorite
22-12-1; Brier 0.2634 vs 0.2210; against the market favorite 1-7; 5+ points more
confident than the close 4-10 (-7.68 units).

Off the record (no-pick games): Bengals 35-13 at Ravens (both leaned Ravens:
wrong), Cowboys 38-21 at Eagles (both leaned Cowboys: right). Running NFL total
(`nopick_leans.py`): engine 2-5, framework 2-5.

### 2026 Week 8 (Tuesday run, 2026-10-27)

Both models' first run of the week, straight into `results/`, about 7:30 AM
Pacific: engine for 2026-10-29, 11-01 and 11-02; framework with `--refresh` and
the engine's `_qbs.csv`. No-picks applied to both with `set_nopick.py`. Engine
backtest with today's data: 963-559 (70%+ 271-89, 60-70% 298-167, under 60%
394-303); 2026 out of sample 30-27. Framework backtest reproduced (558-335, Brier
0.2230); 2026 out of sample 34-24.

Files: `nfl_cfbmethod_2026_week08_picks.csv` and `_qbs.csv` (engine),
`prompt_nfl_2026_week08_picks.csv` (framework). Kickoffs in Phoenix time as the
engine writes them (the framework's file shows the Nov 1 games an hour earlier:
it doesn't apply the end of Eastern daylight time that morning; display only).
Splits in bold.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Panthers at Packers (Thu 5:15 PM) | **Panthers 53.7%** | **Packers 50.2%** (25-24) |
| Titans at Bengals (Sun 11:00 AM) | Bengals 78.7% | Bengals 79.0% (28-18) |
| Cardinals at Cowboys (11:00 AM) | Cowboys 58.6% | Cowboys 63.5% (27-23) |
| Vikings at Lions (11:00 AM) | **Lions 59.2%** | **Vikings 59.2%** (24-22) |
| Raiders at Jets (11:00 AM) | Jets 75.2% | Jets 63.6% (26-21) |
| Browns at Steelers (11:00 AM) | Steelers 54.0% | Steelers 63.6% (24-20) |
| Falcons at Buccaneers (11:00 AM) | **Buccaneers 52.8%** | **Falcons 51.3%** (22-21) |
| Colts at Jaguars (11:00 AM) | Jaguars 66.3% | Jaguars 85.0% (30-17) |
| Chargers at Rams (2:05 PM) | Rams 82.0% | Rams 78.8% (27-17) |
| Chiefs at Broncos (2:25 PM) | Chiefs 53.5% | Chiefs 52.3% (24-23) |
| Patriots at Dolphins (2:25 PM) | Patriots 70.2% | Patriots 64.5% (27-22) |
| Bears at Seahawks (Mon 6:15 PM) | **Seahawks 70.8%** | **Bears 50.3%** (24-23) |

No pick (both):
- Ravens at Bills: Lamar Jackson (ankle) return unconfirmed: out the last 3
  games; Jesse Minter says he's in a "decent spot" to play vs. the Bills, more
  clarity Wednesday (NFL.com, Oct 26). Tyler Huntley started the last 3.
- Eagles at Commanders (Sun night): Jalen Hurts (blood clots) on season-ending
  IR (FantasyPros, Oct 26); Tanner McKee makes his 3rd start.

Off the record: engine Bills 51.5%, Commanders 51.2%; framework Bills 57.2%,
Commanders 67.0%.

The models agree on 8 of 12 picks. Engine 70%+: Rams, Bengals, Jets, Seahawks,
Patriots; framework 70%+: Jaguars, Bengals, Rams.

QB check (news through Tuesday morning; no official reports yet): Bryce Young
(knee) full participant after Monday's walkthrough; Klint Kubiak says Kirk
Cousins stays the Raiders' starter (NFL.com roundup, Oct 26). Flagged teams with
their regular starter in place and no injury news: Vikings (Kyler Murray, last
4), Buccaneers (Baker Mayfield, back from the thumb injury Week 7), Falcons
(Michael Penix Jr.), Commanders (Jayden Daniels), Seahawks (Sam Darnold), Bears
(Caleb Williams). ESPN's injury list shows no other starting QB. No news found
for the other starters.

**For the next check-ins:** Wednesday's report settles Jackson (a pick comes
back only by re-running both models without the no-pick into `/tmp/rerun`, then
`merge_rerun.py`) and gives Young's and Love's statuses for Thursday.

**Wednesday 2026-10-28 QB check (owner's request, about 10:30 AM Phoenix,
before Wednesday's practice reports).** No pick changed; the picks are the
Tuesday run's.
- Ravens at Bills stays a no-pick in both files: Ian Rapoport expects Lamar
  Jackson to play (NFL Network, Oct 27; "believed to be close to 100 percent"),
  but there's no injury-report status or team confirmation yet. Both files'
  reason now says so (`set_nopick.py`).
- Bryce Young (knee) was a full participant Monday and Tuesday (estimates from
  walkthroughs, Packers-Panthers injury report, Oct 27); Jordan Love isn't on the
  report. Thursday's game statuses come with Wednesday's report (check-in B).
- No other starting QB in the injury news (DraftKings Network report updated Oct
  27, FantasyPros Oct 26). Eagles at Commanders stays a no-pick (Jalen Hurts on
  season-ending IR).

### 2026 Week 8 locked Friday 2026-10-30 (check-in C, after the 1 PM Pacific game statuses)

Run about 1:45 PM Pacific. ESPN, nflverse and PyPI were reachable. Both models
re-run for 2026-11-01 and 11-02 with the current no-pick (engine re-run;
framework with `--refresh`, the engine's `_qbs.csv` from the same run and
`--starter "BAL=Lamar Jackson"`) into `/tmp/rerun` and merged with
`merge_rerun.py` (13 games refreshed, none started; Thursday's Panthers at
Packers kept as logged). Engine backtest with today's data: 964-558 (70%+
273-94, 60-70% 301-163, under 60% 390-301); 2026 out of sample 30-27. Framework
backtest reproduced (558-335, Brier 0.2230); 2026 out of sample 35-24.

**Pick back: Ravens at Bills** (engine Bills 51.6%, framework Bills 52.3%; the
models agree). Lamar Jackson (ankle) has no injury designation and is set to play
Sunday, full participant this week (Ravens injury report, Oct 30; baltimoreravens.com
"Lamar Jackson Set to Play vs. Bills"; NFL.com Friday roundup: "will play Sunday
against the Bills after missing the past three contests"). He's the regular
starter returning (started the first 4), so the pick stands; framework re-run
with `--starter "BAL=Lamar Jackson"` (it had assumed Tyler Huntley, the last
starter).

No other pick changed sides. Probability moves of note: engine Patriots 70.2% ->
69.5% (now a lean, under 70%); framework Cowboys 63.5% -> 65.3%.

Locked picks (Phoenix kickoff), splits in bold:

| Game | Engine (official) | Framework |
|---|---|---|
| Ravens at Bills (Sun 11:00 AM) | Bills 51.6% | Bills 52.3% (27-26) |
| Titans at Bengals (11:00 AM) | Bengals 78.2% | Bengals 78.9% (28-18) |
| Cardinals at Cowboys (11:00 AM) | Cowboys 58.7% | Cowboys 65.3% (28-23) |
| Vikings at Lions (11:00 AM) | **Lions 59.3%** | **Vikings 59.2%** (24-22) |
| Raiders at Jets (11:00 AM) | Jets 74.8% | Jets 63.6% (26-21) |
| Browns at Steelers (11:00 AM) | Steelers 53.9% | Steelers 63.5% (24-20) |
| Falcons at Buccaneers (11:00 AM) | **Buccaneers 53.2%** | **Falcons 51.3%** (22-21) |
| Colts at Jaguars (11:00 AM) | Jaguars 66.4% | Jaguars 85.0% (30-17) |
| Chargers at Rams (2:05 PM) | Rams 81.7% | Rams 78.7% (27-17) |
| Chiefs at Broncos (2:25 PM) | Chiefs 53.6% | Chiefs 52.3% (24-23) |
| Patriots at Dolphins (2:25 PM) | Patriots 69.5% | Patriots 64.5% (27-22) |
| Bears at Seahawks (Mon 6:15 PM) | **Seahawks 70.6%** | **Bears 50.3%** (24-23) |

No pick (both): Eagles at Commanders (Sun night): Jalen Hurts (blood clots) on
season-ending IR (FantasyPros, Oct 26); Tanner McKee makes his 3rd start. Off the
record: engine Commanders 51.7%, framework Commanders 68.1%.

Engine 70%+: Rams, Bengals, Jets, Seahawks. Framework 70%+: Jaguars, Bengals, Rams.
The models agree on 9 of the 12 Sunday-Monday picks (13 of the week with Thursday: 9 agree, 4 split).

QB check (Friday game statuses): NFL.com's Week 8 injury page lists no starting QB
as out, doubtful or questionable. QBs on the reports: Lamar Jackson (full, no
designation), Baker Mayfield (full), Drake Maye (full), Malik Willis (full),
Jayden Daniels and Marcus Mariota (full), Carson Beck (Cardinals backup,
limited). Flagged teams with their regular starter in place and no injury news:
Vikings (Kyler Murray), Buccaneers (Mayfield), Falcons (Michael Penix Jr.),
Commanders (Daniels), Seahawks (Sam Darnold), Bears (Caleb Williams). Bears at
Seahawks statuses come Saturday; check-in G has the final word on Monday.

**Saturday night 2026-10-31, about 7:25 PM Phoenix (owner's request: run both
engines, PDF of results so far and upcoming picks).**
- Thursday graded (`nfl_cfbmethod_2026_week08_graded.csv`,
  `prompt_nfl_2026_week08_graded.csv`): Packers 27, Panthers 19. **Engine 0-1**
  (Panthers 54%), **framework 1-0** (Packers 50%): the split went to the
  framework. Closing-line check: the close had the Packers (engine picked the
  market underdog). All graded weeks: engine 16-19-1, closing-line favorite
  23-12-1; Brier 0.2641 vs 0.2186.
- Both models re-run for 2026-11-01 and 11-02 with the current no-pick (engine;
  framework with `--refresh`, the engine's `_qbs.csv` from the same run and
  `--starter "BAL=Lamar Jackson"`) into `/tmp/rerun` and merged with
  `merge_rerun.py`: 13 games refreshed, **no pick or win chance changed** (engine
  backtest 964-558, 2026 out of sample 30-27; framework 558-335, Brier 0.2230,
  2026 out of sample 35-24). The picks are the Friday lock's.
- Monday statuses (released Saturday): Caleb Williams isn't on the Bears' final
  report (chicagobears.com, Oct 31: T.J. Edwards returns; Malik Muhammad and
  D'Marco Jackson questionable). Sam Darnold isn't on the Seahawks' report; the
  backup Drew Lock (right elbow) is questionable (Seattle Sports, Oct 31). Both
  picks stand; check-in G confirms with the inactives.
- Sunday games: no starting QB listed out, doubtful or questionable (Sharp
  Football's all-32-teams report, Oct 31; Yahoo's Week 8 tracker); Saturday's
  moves were non-QBs (Patriots downgraded A.J. Brown and TreVeyon Henderson to
  out). Eagles at Commanders stays a no-pick (Jalen Hurts on season-ending IR).
  Check-in F confirms the early-game inactives Sunday morning.

**Sunday check (F), 2026-11-01, about 8:45-9:05 AM Pacific. No pick changed;
the picks are the Friday lock's.**
- Early games: no starting QB inactive. Lamar Jackson is active for the Ravens
  at Buffalo (Ravens inactives, NBC Sports/Rotoworld, Nov 1 16:32 UTC: QB Joe
  Fagnano the only QB out); Colts inactives list Riley Leonard as the third QB
  (colts.com, Nov 1); the other early-game QBs listed inactive are backups
  (Cardinals Carson Beck; Browns Taylen Green, Dillon Gabriel; Steelers Drew
  Allar, Will Howard; Fantasy Alarm, Nov 1 11:40 AM ET). FantasyPros' Week 8
  inactives list no QB for any early game. ESPN's injury page lists no starting
  QB in a Week 8 game as out or questionable (Hurts on IR aside).
- Late and night games: no new QB news since Saturday (Chargers, Rams, Chiefs,
  Broncos, Patriots, Dolphins: no QB with a status; their inactives come about
  90 minutes before kickoff, after this check). Eagles at Commanders stays a
  no-pick in both models (Jalen Hurts on season-ending IR; Tanner McKee starts).
  Bears at Seahawks: check-in G (Drew Lock, the backup, questionable).

### 2026 Week 8 final (Tuesday run, 2026-11-03)

All 14 games final. Graded with `nfl_cfbmethod/grade.py --season 2026 --week 8`
(engine) and `results/grade_picks.py` (framework). **Engine (official) 8-5,
framework 8-5** (no pick: Eagles at Commanders).
- Engine: W Rams 82%, Bengals 78%, Patriots 70%, Jaguars 66%, Lions 59%,
  Steelers 54%, Buccaneers 53%, Bills 52%; L Jets 75% (Raiders 38-33), Seahawks
  71% (Bears 34-17), Cowboys 59% (Cardinals 33-30), Panthers 54% (Packers 27-19),
  Chiefs 54% (Broncos 28-24). 70%+: 3-2.
- Framework: W Jaguars, Bengals, Rams, Patriots, Steelers, Bills, Bears,
  Packers; L Jets, Cowboys, Vikings, Chiefs, Falcons.
- The 4 splits went 2-2: engine won Lions and Buccaneers, framework won Packers
  and Bears.
- Closing-line check (Week 8): closing-line favorite 10-3; Brier engine 0.2383,
  close 0.1883; engine picked the market underdog 2 times (0-2). All graded
  weeks: engine 24-23-1, closing-line favorite 32-15-1; Brier 0.2566 vs 0.2121;
  engine 5+ points more confident than the close: 5-13.
- Off the record (no pick): Commanders 27, Eagles 10; both models leaned
  Commanders.

### 2026 Week 9 (Tuesday run, 2026-11-03)

Both models' first run of the week, straight into `results/`, about 8:20 AM
Pacific: engine for 2026-11-05, 11-08 and 11-09; framework with `--refresh` and
the engine's `_qbs.csv`. No-picks applied to both with `set_nopick.py`. Engine
backtest with today's data: 968-554 (70%+ 273-94, 60-70% 306-161, under 60%
389-299); 2026 out of sample 39-32. Framework backtest reproduced (558-335,
Brier 0.2230); 2026 out of sample 43-29.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Bengals at Falcons (Sun 7:30 AM, neutral site) | Bengals 58.8% | Bengals 58.9% (24-22) |
| Cowboys at Colts (11:00 AM) | Cowboys 53.5% | Cowboys 61.3% (26-23) |
| Jets at Chiefs (11:00 AM) | Chiefs 68.3% | Chiefs 68.3% (27-21) |
| Lions at Dolphins (11:00 AM) | Lions 69.6% | Lions 67.8% (28-22) |
| Browns at Saints (11:00 AM) | Saints 52.3% | Saints 52.4% (23-22) |
| Broncos at Panthers (11:00 AM) | Broncos 51.3% | Broncos 58.6% (25-22) |
| Texans at Chargers (2:05 PM) | Texans 63.0% | Texans 68.6% (25-19) |
| Packers at Patriots (2:25 PM) | Patriots 62.0% | Patriots 57.7% (25-22) |
| Raiders at 49ers (2:25 PM) | 49ers 85.9% | 49ers 82.7% (31-19) |
| Cardinals at Seahawks (2:25 PM) | Seahawks 66.1% | Seahawks 70.8% (26-19) |
| Buccaneers at Bears (6:20 PM) | Bears 55.4% | Bears 60.2% (23-20) |

The models agree on all 11 picks. Engine 70%+: 49ers. Framework 70%+: 49ers,
Seahawks.

No pick (both):
- Jaguars at Ravens (Thu): Lamar Jackson (right thumb) out, headed to IR; Tyler
  Huntley (toe) probably out; Joe Fagnano (ankle, limited Monday) not named the
  starter (Jesse Minter, baltimoreravens.com, Nov 2).
- Giants at Eagles: Jalen Hurts (blood clots) on season-ending IR; Tanner McKee
  starts (Sirianni, Nov 2). (Giants: Jaxson Dart on IR; J.J. McCarthy, named
  "our direction" Oct 22, started the last game.)
- Rams at Commanders: Matthew Stafford (throwing-arm soreness) unconfirmed;
  McVay deferring to how he feels, first practice report Wednesday (CBS Sports,
  Nov 2).
- Bills at Vikings (Mon): Kyler Murray (hamstring) undecided; O'Connell still
  evaluating, decision later in the week; Carson Wentz next in line
  (Vikings.com, Nov 2).

Off the record: engine Jaguars 70.2%, Giants 52.8%, Rams 82.9%, Bills 55.5%;
framework Jaguars 75.0%, Giants 62.6%, Rams 67.6%, Vikings 57.2%.

QB check (news through Tuesday morning; no official reports yet):
- Cardinals (CHANGE): Jacoby Brissett benched (not injured); Mike LaFleur named
  Gardner Minshew the starter "moving forward," Carson Beck the backup (Fox
  Sports, Nov 2). A coach's choice going forward, so the pick stands. The
  framework had no 2026 dropbacks for Minshew in its data yet (his Week 8 plays
  aren't in its charted data until the midweek update), so it used a league-
  average QB for him; the Friday `--refresh` picks them up.
- Colts: Shane Steichen sticks with Daniel Jones (performance question after
  the 42-7 loss, no injury; ESPN, Nov 2).
- No injury designation or news for the other flagged starters: Trevor Lawrence
  (not on the Jaguars' report), Michael Penix Jr., Jayden Daniels (elbow, played
  Week 8, not on the report), Sam Darnold (Drew Lock is the emergency third QB),
  Caleb Williams, Baker Mayfield. Patrick Mahomes (knee) and Deshaun Watson
  played Week 8 without a designation and aren't on the Week 9 report
  (DraftKings Network injury report, Nov 3).

**For the next check-ins:** Wednesday's report (B) gives Thursday's statuses
(Jaguars at Ravens stays a no-pick even if a backup is confirmed, since the
regular starter is out) and the first practice reports for Stafford and Murray. Friday's lock (C) settles Stafford; Murray's Monday status
comes Saturday (final word at check-in G).

**Midweek check (check-in B), Wednesday 2026-11-04.** Jaguars at Ravens stays
a no-pick (both models); reason refreshed with `set_nopick.py`: Lamar Jackson
(right thumb) ruled out, headed to IR; Joe Fagnano starts (Jesse Minter, Nov 3;
Fagnano off the final injury report, FantasyPros Nov 4); Tyler Huntley (toe)
out. One unconfirmed report (FantasyPros, Nov 4) says Baltimore traded for
Jacoby Brissett; doesn't change the no-pick. Trevor Lawrence: no designation
found on the Jaguars' report. Thursday's check-in B confirms inactives.

**Midweek check (check-in B), Thursday 2026-11-05 (second run of the check).**
Jaguars at Ravens stays a no-pick (both models); reason refreshed with
`set_nopick.py`: the Ravens put Lamar Jackson (right thumb, out at least 4 games)
and Tyler Huntley (turf toe, out for the season) on IR on Nov 5; Joe Fagnano
starts, Austin Reed (signed to the 53 that day) backs up (Yardbarker, Nov 5).
College: see the Thursday entry in the 2026-11-03 to 11-06 section (James
Madison at Southern Miss is a no-pick under METHOD.md section 6).

**Friday lock (check-in C), 2026-11-06, about 1:45 PM Pacific. Week 9 picks
locked Friday.** Both models re-run for 2026-11-08 and 11-09 with the current
no-picks (engine; framework with `--refresh` and the engine's `_qbs.csv` from the
same run) into `/tmp/rerun` and merged with `merge_rerun.py` (14 games
refreshed in each file). Framework backtest 558-335 (Brier 0.2230); 2026 out of
sample 44-29.

Changes:
- **Pick back: Rams at Commanders** (engine Rams 83.0%, framework Rams 67.6%,
  26-20). Matthew Stafford practiced fully Wednesday and Thursday with no
  designation (NFL.com Week 9 report; Yahoo, Nov 5: "I haven't missed a rep");
  not listed on the final report (SI game preview injury list).
- **New no pick: Cardinals at Seahawks** (was Seahawks, engine 66.1%, framework
  70.8%): Sam Darnold (quad; also a cracked rib) ruled out, week to week; Drew
  Lock (elbow) starts (Mike Macdonald, NFL.com, Nov 4). Announced Wednesday; the
  midweek checks looked only at Thursday's game, so this is the first check to
  catch it. Corrected before kickoff.
- **New no pick: Browns at Saints** (was Saints, engine 52.3%, framework 52.4%):
  Deshaun Watson (concussion) in protocol, won't start; Shedeur Sanders starts
  (Browns, ESPN/AP, Nov 6).
- Reasons refreshed (still no picks): Bills at Vikings: Kyler Murray
  (hamstring) ruled out, week to week; Carson Wentz starts (Kevin O'Connell,
  Vikings.com, Nov 5). Giants at Eagles: Jalen Hurts on season-ending IR;
  Tanner McKee (chest) starts.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Bengals at Falcons (Sun 7:30 AM, neutral site) | Bengals 58.7% | Bengals 58.9% (24-22) |
| Cowboys at Colts (11:00 AM) | Cowboys 53.8% | Cowboys 61.3% (26-23) |
| Jets at Chiefs (11:00 AM) | Chiefs 68.0% | Chiefs 68.3% (27-21) |
| Lions at Dolphins (11:00 AM) | Lions 69.6% | Lions 67.8% (28-22) |
| Rams at Commanders (11:00 AM) | Rams 83.0% | Rams 67.6% (26-20) |
| Broncos at Panthers (11:00 AM) | Broncos 51.8% | Broncos 58.6% (25-22) |
| Texans at Chargers (2:05 PM) | Texans 62.8% | Texans 68.6% (25-19) |
| Packers at Patriots (2:25 PM) | Patriots 62.1% | Patriots 57.7% (25-22) |
| Raiders at 49ers (2:25 PM) | 49ers 85.9% | 49ers 82.7% (31-19) |
| Buccaneers at Bears (6:20 PM) | Bears 55.5% | Bears 60.6% (23-20) |

The models agree on all 10 picks. Engine 70%+: 49ers, Rams. Framework 70%+:
49ers.

No pick (both): Jaguars at Ravens (played Thursday), Browns at Saints, Giants
at Eagles, Cardinals at Seahawks, Bills at Vikings (reasons above). Off the
record: engine Saints 52.3%, Giants 52.6%, Seahawks 66.0%, Bills 55.9%;
framework Saints 52.4%, Giants 62.6%, Seahawks 69.7%, Vikings 57.2%.

QB check (Friday statuses): no other starting QB in a Sunday game is out,
doubtful or questionable. On the reports with full practices and no
designation: Bryce Young, Patrick Mahomes, Malik Willis (groin), Jayden Daniels,
Drake Maye (right shoulder), Baker Mayfield (NFL.com Week 9 report). Jordan Love
not on the Packers' final report (packers.com, Nov 6). Gardner Minshew starts for
the Cardinals (named Nov 2; game is a no-pick for Seattle's QB anyway). No news
against Burrow, Penix, Prescott, Daniel Jones, Geno Smith, Goff, Shough, Nix,
Stroud, Herbert, Purdy, Cousins or Caleb Williams. Monday: Josh Allen no news;
check-in G confirms with the inactives. London game (Bengals-Falcons) kicks off
before check-in F: settled here.

**Sunday check (F), 2026-11-08, about 8:45 AM Pacific. No pick changed; the
picks are the Friday lock's.**
- Early games: no starting QB inactive. FantasyPros' Week 9 inactives list no
  QB for Cowboys, Colts, Chiefs, Jets, Lions, Dolphins, Rams, Commanders,
  Broncos or Panthers (Prescott, Jones, Mahomes, Goff, Willis, Stafford,
  Daniels, Nix, Young all off the lists); NFL.com and CBS Sports' Week 9
  inactive trackers (Nov 8) report no QB change for those games.
- Still no picks (both): Browns at Saints (Deshaun Watson expected inactive
  despite clearing the concussion protocol, Shedeur Sanders starts; NFL.com,
  Rapoport, Nov 8), Giants at Eagles (Tanner McKee active as Joe Milton III's
  backup; NFL.com, Rapoport), Cardinals at Seahawks (Sam Darnold inactive, Drew
  Lock starts; FantasyPros, ESPN), Bills at Vikings (Kyler Murray ruled out,
  Carson Wentz starts; ESPN).
- Late and night games: no new QB news since the Friday lock (Stroud, Herbert,
  Love, Maye, Purdy, Mayfield, Caleb Williams: no status or report; their
  inactives come about 90 minutes before kickoff, after this check). Monday:
  Josh Allen no news; check-in G confirms with the inactives.

**Sunday check, second session (same check-in F, about 8:45 AM Pacific).** A
duplicate run graded the college slate the same (engine 18-6, framework 14-10)
and found no pick to change. It also read ESPN's league injury feed (about 8:44
AM Pacific): the only QBs inactive in the early games are backups (Broncos Sam
Ehlinger, Panthers Haynes King, Commanders Athan Kaliakmanis, Rams Ty Simpson,
Saints Zach Wilson, Browns Taylen Green). Browns at Saints stays a no-pick;
its reason is refreshed in both models with `set_nopick.py`: Deshaun Watson
(concussion) cleared protocol but is inactive; Shedeur Sanders starts (Browns,
Akron Beacon Journal/Yahoo, ESPN, NBC Sports, Nov 8). No no-pick was waiting on a
questionable starter, so no pick came back; no re-run or PDF.

### 2026 Week 9 graded through Sunday (owner's request, Sunday night 2026-11-08; Bills at Vikings, a no-pick, pending)

Owner's request: run this weekend's college and NFL games and make a PDF of the
results. Worked on about 9:40-10:40 PM Phoenix, after Buccaneers at Bears went
final. Every picked game of the weekend was over and its picks had been logged
before kickoff (NFL locked Friday, college Saturday morning), so nothing was
re-run; the picks were graded with the repo's scripts, unchanged
(`nfl_cfbmethod/grade.py`, `results/grade_picks.py`). Files
`nfl_cfbmethod_2026_week09_graded.csv`, `prompt_nfl_2026_week09_graded.csv`.
Monday's game is a no-pick in both models; the Tuesday run re-grades the whole
week after it.

**Engine (official): 9-1. Framework: 9-1** (the same 10 picks, no splits). The
only miss: Patriots (engine 62%, framework 58%; Packers 45, Patriots 27). Engine
70%+: 2-0 (49ers 86%, Rams 83%).

Closing-line check (grading only): the closing-line favorite also went 9-1 on
the engine's 10 games. Brier: engine 0.1581, closing line 0.1298. The engine
didn't pick a market underdog this week; picks 5+ points more confident than
the close went 2-0 (+0.69 units). All graded weeks: engine 33-24-1,
closing-line favorite 41-16-1; Brier 0.2396 vs 0.1979; picks against the market
favorite 1-9; 5+ points more confident than the close 7-13 (-9.64 units).

Off the record (never in either record): both models would have taken the
Jaguars (33-10 at Baltimore), Saints (23-22 in OT over Cleveland), Giants (19-11
at Philadelphia) and Seahawks (17-3 over Arizona), 4-0 each. Bills at Vikings
pending (engine Bills 56%, framework Vikings 57%). Running NFL total
(`nopick_leans.py`): engine 7-5, framework 7-5.

PDF: `report_2026-11-08_weekend-results.pdf` (season so far, NFL Week 9 graded,
college graded 11-06 and 11-07: engine 20-7, framework 16-11).


### 2026 Week 9 final (Tuesday run, 2026-11-10)

All 15 games final. Re-graded with `nfl_cfbmethod/grade.py --season 2026 --week 9`
(engine) and `results/grade_picks.py` (framework) after Bills at Vikings (a
no-pick) went final, Bills 23-6. **Engine (official) 9-1, framework 9-1**
(unchanged from Sunday night; 5 no-picks).
- Closing-line check (Week 9, 10 games): closing-line favorite 9-1; Brier engine
  0.1581, close 0.1298. All graded weeks (58 games): engine 33-24-1,
  closing-line favorite 41-16-1; Brier 0.2396 vs 0.1979; engine picked the
  market underdog 10 times (1-9); 5+ points more confident than the close 7-13
  (-9.64 units).
- Off the record (no pick): Bills at Vikings, engine leaned Bills (W),
  framework Vikings (L). Week 9 no-pick leans: engine 5-0, framework 4-1.
  Running NFL total (`nopick_leans.py`): engine 8-5, framework 7-6.

### 2026 Week 10 (Tuesday run, 2026-11-10)

Both models' first run of the week, straight into `results/`, about 7:20-7:30
AM Pacific: engine for 2026-11-12, 11-15 and 11-16; framework with `--refresh`
and the engine's `_qbs.csv`. No-picks applied to both with `set_nopick.py`.
Engine backtest with today's data: 965-557 (70%+ 273-93, 60-70% 297-165, under
60% 395-299); 2026 out of sample 53-33. Framework backtest 558-335 (Brier
0.2230); 2026 out of sample 56-31.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Patriots at Lions (Sun 7:30 AM, neutral site) | Lions 55.9% | Lions 56.6% (26-24) |
| Jaguars at Titans (11:00 AM) | Jaguars 79.1% | Jaguars 83.2% (29-17) |
| Panthers at Saints (11:00 AM) | Panthers 50.8% | Panthers 52.1% (24-23) |
| Bills at Jets (11:00 AM) | Bills 65.7% | Bills 65.3% (27-22) |
| 49ers at Cowboys (2:25 PM) | 49ers 61.7% | 49ers 72.4% (29-22) |
| Steelers at Bengals (6:20 PM) | Bengals 63.6% | Bengals 53.2% (24-23) |

The models agree on all 6 picks. Engine 70%+: Jaguars. Framework 70%+:
Jaguars, 49ers.

No pick (both), 8 games:
- Commanders at Giants (Thu): J.J. McCarthy (hip pointer, Week 9) not yet
  confirmed; John Harbaugh: it "does look like he's going to play" Thursday (NBC
  Sports, Nov 9); Jameis Winston next. (Jayden Daniels, left elbow, estimated
  full participant on the Nov 9 report.)
- Chiefs at Falcons: Patrick Mahomes (elbow, Week 9) day-to-day; MRI showed no
  major injury, not confirmed for Sunday (Andy Reid via Forbes, Nov 9); Justin
  Fields next.
- Texans at Browns: starter not named. ESPN source report (Nov 9) says Deshaun
  Watson (cleared concussion protocol, inactive Week 9) starts; the coach hasn't
  named him; Shedeur Sanders started Week 9.
- Vikings at Packers: Kyler Murray (Grade 2 hamstring) out week to week; Carson
  Wentz benched in Week 9, Max Brosmer relieved; Week 10 starter not named (NBC
  Sports, Nov 10). A trade before today's deadline was reported possible.
- Dolphins at Colts: Malik Willis (groin) uncertain: not full speed, not yet
  seen by the medical staff (Jeff Hafley via Yahoo, Nov 9); Kyle McCord next.
- Seahawks at Raiders: Sam Darnold (quad; cracked rib) out again ("Sam will be
  another week," Mike Macdonald, ESPN, Nov 9); Drew Lock (oblique) expected to
  start.
- Rams at Cardinals: Gardner Minshew (throwing elbow, feared torn UCL) likely
  out for the season (NFL Network, Nov 9); Carson Beck likely starts, not yet
  named.
- Chargers at Ravens (Mon): Lamar Jackson (right thumb) on IR; Jacoby Brissett
  (traded from Arizona) starts (Jesse Minter, Nov 9). (Justin Herbert, left
  middle finger, X-rays negative, "should be good to go.")

Off the record: engine Giants 59.8%, Chiefs 68.8%, Texans 69.7%, Packers
64.8%, Colts 66.9%, Seahawks 75.9%, Rams 76.7%, Ravens 63.4%; framework Giants
53.1%, Chiefs 61.8%, Texans 62.4%, Vikings 54.7%, Dolphins 50.6%, Seahawks
74.1%, Rams 77.9%, Ravens 71.3%.

QB check (news Nov 8-10, no official game statuses yet): picked teams' starters
have no injury designation or new injury news found: Jared Goff, Drake Maye
(London game), Trevor Lawrence, Cam Ward, Bryce Young, Tyler Shough, Josh Allen,
Geno Smith, Brock Purdy, Dak Prescott, Aaron Rodgers, Joe Burrow. Matthew
Stafford played Week 9 with no new designation (arm soreness was Nov 3 news).

**For the next check-ins:** Wednesday (B): Thursday's game statuses for
McCarthy (and Daniels). Friday's lock (C) settles the London game's QBs
(Patriots-Lions kicks off before check-in F) and
Mahomes, Willis, the Browns' and Vikings' starters (and any deadline trade),
Beck for the Cardinals; a pick comes back only when the regular starter is
confirmed (Mahomes, Willis, Watson if he's named) by re-running both models
into `/tmp/rerun` and merging. Seahawks, Cardinals, Vikings and Ravens stay
no-picks while their regular starters are out. Monday's statuses come Saturday
(final word at check-in G).

**Midweek check (B), Wednesday 2026-11-11, about 3:50-4:10 PM Pacific.**
Thursday's game statuses (Giants and Commanders reports, Nov 11): J.J. McCarthy
(hip) no game designation, limited Monday then full Tuesday and Wednesday
(Giants.com report; SI, Nov 11); he was named the starter going forward, not an
injury fill-in, so the pick comes back. Jayden Daniels (left elbow) no
designation, full all week. Both models re-run into `/tmp/rerun` (engine for
11-12, 11-15, 11-16; framework with a freshly downloaded nflverse cache) and only
the Commanders-Giants row merged with `merge_rerun.py`; every other game stays as
logged Tuesday (the Friday lock refreshes them).

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Commanders at Giants (Thu 6:15 PM) | Giants 59.8% | Giants 53.1% (24-23) |

The models agree; under 60%, so a pass on the "What to act on" page. The other
seven Week 10 no-picks stand; their statuses come Friday (check-in C).
Thursday's check (B) confirms McCarthy and Daniels on the inactive lists.

**Midweek check (B), Thursday 2026-11-12, about 3:50-4:00 PM Pacific.** No
pick changed. Commanders at Giants stays Giants (engine 59.8%, framework
53.1%): J.J. McCarthy (hip) and Jayden Daniels (left elbow) had no game
designation on the final injury reports (Giants.com and SI, Nov 11); both are
named starters for tonight (AP via WRAL, Nov 11; Yahoo/Athlon, Nov 12). The
full inactive lists weren't posted online yet at check time; the only
Commanders inactive listed (FantasyPros) was TE Colson Yankoff, ruled out
Wednesday, and no report had either QB inactive.

**Friday lock (C), 2026-11-13, about 1:40-2:30 PM Pacific: Week 10 picks
locked Friday.** Sunday's game statuses checked on the teams' final reports
(Nov 13). Both models re-run into `/tmp/rerun` (engine for 11-15 and 11-16;
framework with `--refresh` and `--starter "CLE=Deshaun Watson"`) with the five
remaining no-picks, and merged with `merge_rerun.py` (13 games refreshed;
Thursday's final game untouched). Engine 2026 out of sample 53-33; framework
56-32.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Patriots at Lions (Sun 7:30 AM, Munich) | Lions 55.8% | Lions 56.6% (26-24) |
| Chiefs at Falcons (11:00 AM) | Chiefs 68.7% | Chiefs 61.8% (25-21) |
| Texans at Browns (11:00 AM) | Texans 69.8% | Texans 62.6% (25-21) |
| Jaguars at Titans (11:00 AM) | Jaguars 79.1% | Jaguars 83.2% (29-17) |
| Panthers at Saints (11:00 AM) | Panthers 50.9% | Panthers 52.1% (24-23) |
| Bills at Jets (11:00 AM) | Bills 65.4% | Bills 66.7% (27-22) |
| 49ers at Cowboys (2:25 PM) | 49ers 61.9% | 49ers 72.4% (29-22) |
| Steelers at Bengals (6:20 PM) | Bengals 63.6% | Bengals 53.2% (24-23) |

Changes:
- **Chiefs at Falcons: pick back, Chiefs in both.** Patrick Mahomes (knee,
  elbow) full participant Wednesday to Friday, no game designation on the final
  report (Yardbarker, Nov 13). Regular starter confirmed.
- **Texans at Browns: pick back, Texans in both.** Todd Monken confirmed
  Deshaun Watson, the regular starter (8 of 9 starts), starts; cleared
  concussion protocol, off the Week 10 injury report (Draft Sharks, Nov 11;
  Monken: "I anticipate him being our starter... he's been our starter",
  Yahoo, Nov 12). Framework re-run with `--starter "CLE=Deshaun Watson"`
  (Shedeur Sanders started Week 9).
- Other picks moved by less than 1.5 points with the refreshed data; no pick
  changed sides. The models agree on all 8 picks. Engine 70%+: Jaguars.
  Framework 70%+: Jaguars, 49ers.

No pick (both), 5 games (reasons updated in both files):
- Vikings at Packers: Kyler Murray (hamstring) ruled out on Friday's report;
  Kirk Cousins (traded from Las Vegas Nov 10) starts (Kevin O'Connell via Yahoo,
  Nov 13).
- Dolphins at Colts: Malik Willis (groin) on injured reserve, placed Nov 10,
  out at least 4 games; Kyle McCord starts (AP via WPTV, Nov 10).
- Seahawks at Raiders: Sam Darnold (quad, ribs) out; Drew Lock (elbow,
  oblique) starts, off the final report (NBC Sports, Nov 13). Raiders: Kirk
  Cousins traded to Minnesota; rookie Fernando Mendoza named starter.
- Rams at Cardinals: Gardner Minshew (throwing elbow, UCL surgery) on IR, out
  for the season; Carson Beck starts (Mike LaFleur, Nov 11).
- Chargers at Ravens (Mon): Lamar Jackson (right thumb) on IR; Jacoby Brissett
  starts. Monday's statuses come Saturday; final word at check-in G (Justin
  Herbert, left middle finger, shows no designation so far).

Off the record (engine): Packers 64.8%, Colts 66.6%, Seahawks 76.0%, Rams
76.7%, Ravens 63.7%.

QB check, picked teams (final reports Nov 13 and the Nov 12 Patriots-Lions
report): no game designation found for Drake Maye (shoulder, full all week),
Jared Goff (chest, full Thursday and Friday), Patrick Mahomes, Michael Penix
Jr., C.J. Stroud, Deshaun Watson, Trevor Lawrence, Cam Ward, Bryce Young,
Tyler Shough, Josh Allen, Geno Smith, Brock Purdy, Dak Prescott, Aaron
Rodgers, Joe Burrow. The Munich game kicks off before check-in F, so
its QBs are settled here.

**Friday lock, second session (same check-in C, about 1:40-2:20 PM Pacific).**
A duplicate run of check-in C did its own status check and re-ran both models
into `/tmp/rerun`. It reached the same calls on every game (Chiefs and Texans
picks back; the same 5 no-picks; Pittsburgh's reason updated) and identical
win chances, so the files pushed by the first session stand unchanged. Extra
sources it found: Mahomes "will carry no injury designation into Sunday's
game" (Athlon, Nov 13); Kyler Murray out for Week 10 (NBC Sports, Nov 13);
Lamar Jackson after thumb surgery expected to miss 6-10 weeks (NFL.com, Nov
13); Justin Herbert (left middle finger) listed probable (Lineups, Nov 13);
Brock Purdy not on any Week 10 list (a 2025 article about Purdy missing "Week
10" with turf toe surfaced in searches and was not used).


### 2026 Week 10 final (Tuesday run, 2026-11-17)

All 14 games final. Graded with `nfl_cfbmethod/grade.py --season 2026 --week 10`
(engine) and `results/grade_picks.py` (framework). **Engine (official) 7-2,
framework 7-2** (5 no-picks; no ties). Both lost the same two: Texans (engine
70%, framework 63%) lost 24-27 at Cleveland; Giants (engine 60%, framework 53%)
lost 21-24 to Washington. Wins: Jaguars, Chiefs, Bills, Bengals, 49ers, Lions,
Panthers.
- Closing-line check (Week 10, 9 games): closing-line favorite 7-2; Brier engine
  0.2022, close 0.1758; 5+ points more confident than the close 1-2 (-1.43
  units). All graded weeks (67 games): engine 40-26-1, closing-line favorite
  48-18-1; Brier 0.2346 vs 0.1949; engine picked the market underdog 10 times
  (1-9); 5+ points more confident than the close 8-15 (-11.07 units).
- Off the record (no picks): engine 3-2 (Colts, Seahawks, Rams won; Packers,
  Ravens lost); framework 3-2 (Rams, Seahawks, Vikings won; Ravens, Dolphins
  lost). Running NFL total (`nopick_leans.py`): engine 11-7, framework 10-8.

### 2026 Week 11 (Tuesday run, 2026-11-17)

Both models' first run of the week, straight into `results/`, about 7:20-8:00
AM Pacific: engine for 2026-11-19, 11-22 and 11-23; framework with `--refresh`
and the engine's `_qbs.csv`. No-picks applied to both with `set_nopick.py`.
Engine backtest with today's data: 964-558 (70%+ 275-95, 60-70% 307-159, under
60% 382-304); 2026 out of sample 63-37. Framework backtest 558-335 (Brier
0.2230); 2026 out of sample 63-38.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Colts at Texans (Thu 6:15 PM) | Texans 64.9% | Texans 75.1% (27-19) |
| Saints at Bears (Sun 11:00 AM) | Bears 69.2% | Bears 76.6% (28-19) |
| Titans at Cowboys (11:00 AM) | Cowboys 68.8% | Cowboys 61.7% (27-23) |
| Raiders at Broncos (2:25 PM) | Broncos 78.9% | Broncos 80.5% (29-18) |
| Jaguars at Giants (2:25 PM) | Jaguars 70.6% | Jaguars 78.1% (29-19) |
| Bengals at Commanders (Mon 6:15 PM) | Bengals 66.1% | Bengals 64.4% (27-22) |

The models agree on all 6 picks. Engine 70%+: Broncos, Jaguars. Framework 70%+:
Broncos, Jaguars, Bears, Texans.

No pick (both), 7 games:
- Dolphins at Bills: Malik Willis (groin) on injured reserve, out at least 4
  games (placed Nov 10); Kyle McCord started Week 10.
- Cardinals at Chiefs: Gardner Minshew (throwing elbow, UCL surgery) on IR, out
  for the season; Carson Beck started Week 10.
- Steelers at Eagles: Jalen Hurts (blood clots) out for the season; Joe Milton
  started the last game.
- Ravens at Panthers: Lamar Jackson (right thumb) on IR; Jacoby Brissett
  started Week 10.
- Vikings at 49ers (Sun 6:20 PM, neutral site): Kyler Murray (Grade 2
  hamstring) not confirmed: "We'll see where he's at and whether he'll
  potentially be available this week" (Kevin O'Connell via Heavy, Nov 16); Kirk
  Cousins started Week 10.
- Buccaneers at Lions: Baker Mayfield (foot/ankle, walking boot over the bye)
  status for Week 11 uncertain (NFL Network's Mike Garafolo via NFL.com, Nov
  15); Jalon Daniels next.
- Jets at Chargers: Geno Smith (left ankle; concussion evaluation in Week 10)
  having imaging, status uncertain (ESPN, Nov 16); Aaron Glenn: "Geno's our
  starter." Cade Klubnik next.

Off the record: engine Bills 78.3%, Chiefs 81.9%, Eagles 51.1%, Panthers
50.5%, 49ers 70.6%, Lions 61.3%, Jets 50.4%; framework Bills 81.5%, Chiefs
86.2%, Steelers 65.6%, Panthers 51.5%, 49ers 59.0%, Lions 55.6%, Jets 55.8%.

QB check (news Nov 15-17, no official game statuses yet):
- Raiders (CHANGE): Kirk Cousins traded to Minnesota; rookie Fernando Mendoza
  named the starter going forward (NBC Sports, Nov 10), not an injury fill-in,
  and Brett Rypien signed as the third QB "behind starter Fernando Mendoza"
  (Raiders Wire via Yahoo, Nov 16). No injury reported. Pick stands.
- Giants (CHANGE): J.J. McCarthy, named the starter going forward (Week 10
  precedent); Jaxson Dart (knee) out for the season (Yahoo, Nov 16); no new
  McCarthy injury found (he played Week 10). Pick stands.
- Colts: Daniel Jones stays the starter Thursday (Shane Steichen via NBC
  Sports, Nov 15); no injury reported.
- SPLIT with the last starter playing and no injury news, picks stand: Bears
  (Caleb Williams), Commanders (Jayden Daniels).
- Other picked teams, no QB injury news found: C.J. Stroud, Tyler Shough, Cam
  Ward, Dak Prescott, Bo Nix, Trevor Lawrence, Joe Burrow.

**For the next check-ins:** Wednesday (B): Thursday's game statuses for Jones
and Stroud. Friday's lock (C): Murray (a pick comes back only if he's
confirmed), Mayfield and Geno Smith (picks come back if confirmed), and every
picked team's starter on the final reports; re-run both models into
`/tmp/rerun` and merge. Dolphins, Cardinals, Eagles and Ravens stay no-picks
while their regular starters are out. Monday's statuses come Saturday (final
word at check-in G).

**Friday lock (C), 2026-11-20, about 1:40-2:00 PM Pacific: Week 11 picks
locked Friday.** Both models re-run into `/tmp/rerun` with the current no-picks
(engine for 11-19, 11-22, 11-23; framework with `--refresh`) and merged with
`merge_rerun.py` (12 games refreshed in each file; the Thursday game was final
and left as logged). Framework backtest now 561-332 (Brier 0.2230); 2026 out of
sample 65-37.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Colts at Texans (Thu, final) | Texans 64.9% | Texans 75.1% |
| Saints at Bears (Sun 11:00 AM) | Bears 69.1% | Bears 78.4% (28-18) |
| Titans at Cowboys (11:00 AM) | Cowboys 69.1% | Cowboys 63.4% (27-23) |
| Jets at Chargers (2:05 PM) | Jets 50.3% | Jets 56.8% (23-21) |
| Raiders at Broncos (2:25 PM) | Broncos 79.2% | Broncos 81.7% (29-18) |
| Jaguars at Giants (2:25 PM) | Jaguars 70.7% | Jaguars 80.3% (29-18) |
| Bengals at Commanders (Mon 6:15 PM) | Bengals 66.4% | Bengals 67.0% (27-22) |

Changes:
- **Jets at Chargers: pick back in both models (Jets).** Geno Smith (ankle) was
  a full participant Friday and has no injury designation (PFT via Yahoo, Nov
  20). Engine Jets 50.3% (a coin flip), framework Jets 56.8%. Footballguys'
  undated weekly table still showed him questionable; the dated Friday report
  was used.
- Win chances moved slightly with the refreshed data; no other pick changed
  side. The models agree on all 7 picks.

No pick (both), 6 games, reasons updated where the Friday reports added news:
- Dolphins at Bills: Malik Willis (groin) on injured reserve (out on the final
  report); Kyle McCord started Week 10.
- Buccaneers at Lions: Baker Mayfield (foot/right thumb) **questionable** on the
  final injury report (DNP Wed, limited Thu-Fri; Buccaneers.com, Nov 20); Todd
  Bowles says he's "trending" to start, not confirmed; Jalon Daniels next.
- Cardinals at Chiefs: Gardner Minshew on IR, out for the season; Carson Beck
  started Week 10 and is himself questionable (back; did not practice Friday,
  Bleacher Report, Nov 20).
- Steelers at Eagles: Jalen Hurts (blood clots) out for the season; Joe Milton
  started the last game (Tanner McKee also practiced fully; Week 11 starter not
  named in the sources reached).
- Ravens at Panthers: Lamar Jackson (right thumb) on IR (Tyler Huntley also
  out); Jacoby Brissett started Week 10.
- Vikings at 49ers: Kyler Murray (Grade 2 hamstring) will not play (DNP
  Wed-Thu; NBC Sports, Nov 20); Kirk Cousins starts.

Off the record: engine Bills 77.9%, Lions 61.3%, Chiefs 81.9%, Eagles 51.2%,
Panthers 50.4%, 49ers 70.4%; framework Bills 84%, Lions 56%, Chiefs 89%,
Steelers 67%, Panthers 52%, 49ers 61%. PDF: `results/report_2026-11-20_C.pdf`.

QB check, final Friday reports (Buccaneers.com, SI, Athlon, NFL.com practice
lists, Footballguys, Nov 20): no designation found for Josh Allen, Caleb
Williams, Tyler Shough, Dak Prescott, Cam Ward, Jared Goff, Patrick Mahomes
(full practice), Aaron Rodgers, Bryce Young (foot, full all week, "a full go,"
SI), Justin Herbert, Brock Purdy, Trevor Lawrence. Fernando Mendoza and Bo Nix
were not on any report that could be read in full; no injury news for either.
J.J. McCarthy: not designated, no new injury news. Monday: Joe Burrow (illness)
and Jayden Daniels (left elbow) shown as "probable" in Footballguys' table (not
an NFL designation); official statuses come Saturday.

**Friday lock, second session (scheduled check-in C, 1:40-2:00 PM Pacific).**
Ran the same steps on its own before the first session's push landed and got
the same result: same 7 picks with the same engine and framework win chances,
the same 6 no-picks (Murray ruled out, RotoWire via CBS Sports; Mayfield
questionable, NBC Sports; Beck (back) didn't practice Friday, Josh Johnson
expected to start, Mike LaFleur via NFL.com), Jets pick back (Geno Smith full
practice, no designation, PFT, Nov 20), and all 6 college games on 11-20 still
no-picks (Milivojevic ruled out; Kastantin's status not reported). Burrow
(illness) and Daniels (left elbow) practiced fully Friday with no designation
on their teams' Friday reports (A to Z Sports, Nov 20). The files and PDF
pushed by the first session stand; nothing was changed.

**For the next check-ins:** Sunday (F): inactives for the early games (Bears,
Cowboys picks; Mayfield's status decides Buccaneers at Lions) and late-game QB
news (Geno Smith, Mendoza, Nix, Lawrence, McCarthy, Herbert). A Mayfield pick
comes back only if he's active and confirmed to start (re-run both into
`/tmp/rerun`, merge). Monday (G): Burrow and Daniels inactives.

**Sunday check (F), 2026-11-22, about 8:40-9:00 AM Pacific.**
- **Buccaneers at Lions: pick back in both models (Lions).** Baker Mayfield
  (foot) is active and will start; Easton Stick is the inactive third QB
  (Buccaneers.com inactives, "Baker Mayfield Will Start", Nov 22; PFT, "Baker
  Mayfield is officially active against the Lions", Nov 22). Both models re-run
  into `/tmp/rerun` with the other 5 no-picks (framework with `--refresh`) and
  merged (12 games refreshed in each file). Engine Lions 61.3% (lean: the models
  agree), framework Lions 56.2%. No other pick or win chance changed side.
- Late games: Geno Smith has no injury designation and is expected to start
  (SI, Nov 22). No injury news found for Herbert, Mendoza, Nix, Lawrence or
  McCarthy. Picks stand.
- Cardinals: Carson Beck ruled out (ESPN, Nov 21), Josh Johnson expected to
  start; the no-pick stands (Minshew, the regular starter, out for the season);
  reason updated in both files.
- Two sessions ran this check at the same time and reached the same result; the
  first push (commit 1c62799, pick files and grades) stands, and this session
  added the RESULTS.md entries and the PDF.
- Other no-picks unchanged: Dolphins (Willis IR), Eagles (Hurts out for the
  season), Ravens (Jackson IR), Vikings (Murray out).
- Not reached: a full official inactives list for every early game (no page
  with the Lions' or other teams' lists could be read); no QB injury news was
  found for the other early-game starters, who had no designation Friday.
- PDF: `results/report_2026-11-22_F.pdf` (Saturday college graded, Week 11
  picks).
- Addendum (the session that pushed 1c62799, session_01BPUPtkc3YU7avniLsPm6cN,
  same picks): early-game inactives found for Saints-Bears and
  Titans-Cowboys (Saints Wire and Tennessean via Yahoo, about 11:32 AM ET): the
  only inactive QBs are emergency QB3s Zach Wilson (NO) and Case Keenum (CHI);
  Shough, Williams, Ward and Prescott not inactive. FantasyPros' Week 11 list
  shows only Beck and Murray (already no-picks) among Sunday QBs. Raiders'
  CHANGE flag: Fernando Mendoza was named the starter on Nov 10 after the
  Cousins trade (ESPN), a new starter going forward, so the Broncos pick stands.
  NFL.com final report: no QB listed for Jets-Chargers, Raiders-Broncos,
  Jaguars-Giants or Bengals-Commanders. No change from this addendum.

**Monday night check (G), 2026-11-23, about 3:48-4:05 PM Pacific: no change.**
Bengals at Commanders: Joe Burrow (illness) and Jayden Daniels (left elbow)
practiced fully all week with no game designation (Bengals.com final report,
updated Nov 23) and neither is on the inactive lists (WLWT, 6:47 PM ET:
Bengals Risner, Dugger, Hinton, Grandy, Robinson; Commanders Robertson,
Kaliakmanis (QB3), Henry, Barber, Togiai); Bolavip (6:00 PM ET) lists both as
starters. Pick stands in both models: Bengals (engine 66.4%, framework 67.0%).

### 2026 Week 11 final (Tuesday run, 2026-11-24)

All 13 games final. Graded with `nfl_cfbmethod/grade.py --season 2026 --week 11`
(engine) and `results/grade_picks.py` (framework). **Engine (official) 6-2,
framework 6-2** (5 no-picks; no ties). Both lost the same two: Jaguars (engine
71%, framework 80%) lost 18-23 at the Giants; Bengals (engine 66%, framework
67%) lost 20-22 at Washington. Wins: Broncos, Cowboys, Bears, Texans, Lions,
Jets. Season (logged picks): engine 46-28-1, framework 52-22-1.
- Closing-line check (Week 11, 8 games): closing-line favorite 5-3; Brier engine
  0.2119, close 0.2040; engine picked the market underdog once (Jets, won); 5+
  points more confident than the close 1-0 (+1.52 units). All graded weeks (75
  games): engine 46-28-1, closing-line favorite 53-21-1; Brier 0.2322 vs 0.1959;
  market underdog 2-9; 5+ points more confident than the close 9-15 (-9.55
  units).
- Off the record (no picks): engine 5-0 (Bills, Chiefs, Eagles, Panthers,
  49ers); framework 4-1 (Steelers lost). Running NFL total
  (`nopick_leans.py`): engine 16-7, framework 14-9.

### 2026 Week 12 (Tuesday run, 2026-11-24)

Both models' first run of the week, straight into `results/`, about 7:30-9:00
AM Pacific: engine for 2026-11-25, 11-26, 11-27, 11-29 and 11-30; framework with
`--refresh` and the engine's `_qbs.csv`. No-picks applied to both with
`set_nopick.py`; the framework was then re-run into `/tmp/rerun` with
`--starter "IND=Anthony Richardson"` and the same 7 no-picks and merged (16
games refreshed). Engine backtest with today's data: 965-557 (70%+ 273-94,
60-70% 309-165, under 60% 383-298); 2026 out of sample 74-39. Framework
backtest 561-332 (Brier 0.2230); 2026 out of sample 75-39.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Packers at Rams (Wed 6:00 PM) | Rams 81.4% | Rams 77.0% (28-18) |
| Bears at Lions (Thu 11:00 AM) | Lions 66.5% | Lions 50.4% (26-25) |
| Chiefs at Bills (Thu 6:20 PM) | Chiefs 58.7% | Chiefs 50.7% (25-24) |
| Broncos at Steelers (Fri 1:00 PM) | Broncos 61.6% | Broncos 50.7% (23-22) |
| Saints at Bengals (Sun 11:00 AM) | Bengals 71.2% | Bengals 78.3% (29-19) |
| Giants at Colts (11:00 AM) | **Colts 54.6%** | **Giants 54.5% (23-22)** |
| Titans at Jaguars (11:00 AM) | Jaguars 84.1% | Jaguars 88.7% (32-16) |
| Raiders at Browns (6:20 PM) | Browns 73.4% | Browns 69.2% (26-20) |
| Panthers at Buccaneers (Mon 6:15 PM) | Buccaneers 60.6% | Buccaneers 63.2% (24-20) |

The models agree on 8 of 9 picks; split on Giants at Colts (the framework
rates Anthony Richardson at league average, since he has almost no 2026
dropbacks; the engine doesn't use the QB). Engine 70%+: Jaguars, Rams, Browns,
Bengals.

No pick (both), 7 games:
- Eagles at Cowboys (Thu): Jalen Hurts (blood clots) on injured reserve, out for
  the season; Joe Milton to start (PhillyVoice, Nov 23).
- Jets at Dolphins: Malik Willis (groin) on injured reserve, earliest return
  Week 14; Kyle McCord starts (Heavy via Yahoo, Nov 23).
- Falcons at Vikings: Kyler Murray (Grade 2 hamstring) not confirmed: the
  Vikings were only "targeting" a Week 12 return (CBS Sports, Nov 14), no update
  since; Kirk Cousins started Weeks 10-11.
- Ravens at Texans: Lamar Jackson (right thumb, surgery) on injured reserve,
  out 6-10 weeks (Jesse Minter, Nov 13); Jacoby Brissett starts.
- Patriots at Chargers: Drake Maye (fractured fibula) out at least 6 weeks;
  Tommy DeVito starts ("Tommy's our starter," Mike Vrabel, Boston.com, Nov 23).
  Also Justin Herbert is in the concussion protocol, status unknown (ESPN, Nov
  22); DJ Uiagalelei next.
- Commanders at Cardinals: Gardner Minshew (elbow, UCL surgery) out for the
  season; Carson Beck (back) ruled out in Week 11 and Josh Johnson started;
  Week 12 starter not confirmed.
- Seahawks at 49ers: Sam Darnold (quadriceps, cracked ribs) not confirmed: "The
  plan is for Sam to start. Nothing official yet, we'll see how Wednesday goes"
  (Mike Macdonald via ClutchPoints/Yahoo, Nov 23); Drew Lock started Weeks 10-11.

Off the record: engine Cowboys 71.9%, Jets 63.3%, Vikings 56.9%, Texans 67.5%,
Patriots 58.6%, Commanders 54.9%, 49ers 61.3%.

QB check (news Nov 22-24; Wednesday's game statuses came Monday, the rest
aren't out yet):
- Colts: Daniel Jones released Nov 20; Shane Steichen named Anthony Richardson
  the starter vs the Giants ("he'll be the starter versus the Giants," AP via
  NBC Sports, Nov 20), with weekly evaluation after that and Riley Leonard the
  other QB. The regular starter isn't injured but gone, and his replacement is
  confirmed for this game, so the pick stands; the framework was re-run with
  `--starter "IND=Anthony Richardson"`.
- Packers at Rams (Wed): final report (Packers.com, Nov 23) has no game status
  for anyone; Jordan Love not listed; Matthew Stafford (right elbow) full
  participant and "expected to start" (Yardbarker, Nov 23).
- Chiefs: Patrick Mahomes (knee/right elbow) full participant on Monday's
  estimated report (Chiefs.com, Nov 23). No Bills QB listed.
- Buccaneers: Baker Mayfield playing through plantar fasciitis (Athlon, Nov 23);
  no designation (Monday-game statuses come Saturday).
- Raiders (CHANGE): Fernando Mendoza, starter going forward since Nov 10.
  Giants (CHANGE): J.J. McCarthy, starter going forward. Picks stand.
- SPLIT with the last starter playing and no injury news, picks stand: Bears
  (Caleb Williams), Browns (Deshaun Watson), Buccaneers (Mayfield).
- Other picked teams, no QB injury news found: Goff, Prescott, Allen, Nix,
  Rodgers, Burrow, Shough, McCarthy, Lawrence, Ward, Young.

**For the next check-ins:** Wednesday (B): Packers-Rams inactives before 6 PM
Phoenix; Thursday's statuses (Williams, Goff, Mahomes, Allen, Prescott). Thursday
(B): Thursday inactives; Friday's Broncos-Steelers statuses. Friday lock (C):
Darnold, Murray and Herbert (a pick comes back only if the regular starter is
confirmed); Cardinals' starter (no pick while Minshew is out); every picked
team's starter on the final reports; framework with `--refresh` and `--starter
"IND=Anthony Richardson"` (unless the Colts change again). Eagles, Dolphins,
Ravens and Patriots stay no-picks while their regular starters are out.
Monday's statuses come Saturday (final word at check-in G).

**Tuesday run, second session (same scheduled check-in A, 7:15-8:40 AM
Pacific).** Ran the same steps on its own before the first session's push
landed and got the same result: Week 11 graded 6-2 in both models, the same 9
Week 12 picks with the same win chances (within 0.1 point), the same 7 NFL
no-picks, and the same college picks and 11 no-picks for 11-24 to 11-27. The
files and PDF pushed by the first session (commit 1b849a7) stand; nothing was
changed. One extra item for the owner: Vikings. PFT (Nov 11) reported that once
healthy, Kyler Murray "is slated for a backup role" after the Cousins trade; SI
(Nov 24) lists Murray questionable, Yahoo (Nov 23) out. If the Vikings confirm
Cousins as the starter going forward, the Falcons at Vikings pick (engine Vikings
57.0%, framework Vikings 68.0%) would come back at the Friday lock; it stays a
no-pick until then. Also new: Chiefs.com (Nov 23) lists Mahomes (knee, right
elbow) as a full participant; Prescott (left hand) full.

**Midweek check (B), Wednesday 2026-11-25, about 3:50-4:30 PM Pacific.** One
change, framework only: Broncos at Steelers now **Steelers 51.1%** (was Broncos
50.7%); the engine (which doesn't use the QB) stays Broncos 61.6%, so the models
now split on that game. No no-picks added or lifted. No college games today.
- Steelers: Aaron Rodgers benched by a coaches' decision, not injured (not on
  Tuesday's injury report), and will be inactive Friday; the team named Mason
  Rudolph "the starting quarterback for the game this Friday against the Denver
  Broncos" (NFL.com, Nov 24-25; Post-Gazette, Nov 24). The Steelers are then
  reported to be releasing Rodgers after his McAfee Show comments (NFL.com, PFT
  and Yardbarker, Nov 25: "are waiving" / "expected to release"). Same case as
  the Colts this week (regular starter gone, not injured; replacement confirmed
  for this game), so the pick stands; the framework was re-run into `/tmp/rerun`
  with `--starter "PIT=Mason Rudolph"` (plus `IND=Anthony Richardson` and the same
  7 no-picks) and merged. All other games moved 0.3 point or less.
- Packers at Rams (Wed 6:00 PM Phoenix): Packers inactives (AtoZ Sports, Nov 25,
  3:48 PM Pacific) are Jacobs, Franklin, Burton, Jennings and Becton; no QB.
  Jordan Love has no designation; Matthew Stafford (right elbow) full
  participant all week, no game designation (Enforcethesport, Nov 24; Bolavip,
  Nov 25 lists both as starters). The Rams' official inactive list wasn't
  reachable before this check; no page lists either QB as out. Pick stands.
- Thursday's final statuses (out Wednesday): Caleb Williams and Jared Goff not on
  their teams' reports (Lions: Rakestraw out, Clark and Wonnum questionable,
  Lions Wire, Nov 25); Patrick Mahomes not on the Chiefs' final report (out:
  Walker, Moore, Norman-Lott); Josh Allen not among the Bills' 5 questionable
  (Syracuse via Yahoo, Nov 25); Dak Prescott (left hand) full participant, no
  game designation (CBS Sports, Nov 25). Picks stand; Eagles at Cowboys stays a
  no-pick (Hurts on IR).
- Broncos: no news found against Bo Nix.

**For Thursday's check (B):** Thursday inactives (Williams, Goff, Prescott,
Mahomes, Allen); Friday's Broncos-Steelers final statuses (Nix, Rudolph), which
kick off at noon Pacific, before the Friday lock.

**Midweek check (B), Thursday 2026-11-26, about 3:50-4:15 PM Pacific.** No
changes. Bears at Lions final and Eagles at Cowboys under way at check time
(both covered Wednesday).
- Chiefs at Bills (Thu 6:20 PM Phoenix): the official inactive lists weren't
  found before this check. Neither Patrick Mahomes nor Josh Allen is on ESPN's
  game injury list (Chiefs: Walker, Moore, Norman-Lott out; Bills: 5
  questionable, no QB) or any 2026 report found (AP, Nov 26: no QB injury news).
  Pick stands (engine Chiefs 58.7%).
- Broncos at Steelers (Fri 1:00 PM Phoenix): final game statuses out Thursday
  (Mile High Report via Yahoo, Nov 26); no QB on either team's report; Mason
  Rudolph starts, Rodgers waived (Denver Gazette, Nov 26). Pick stands (engine
  Broncos 61.6%; framework Steelers 51.1%, split).
- TCU at Texas Tech (Thu 6:00 PM Phoenix): stays a no-pick; Jaden Craig (ankle)
  out, Adam Schobel expected to start (Heartland College Sports, Nov 26).
- Friday's 10 AM Phoenix college picks (Iowa, UTSA, Akron, Toledo) and Florida:
  no QB on ESPN's injury lists for those games at check time. No other check-in
  runs before they kick off.

**Friday lock (C), 2026-11-27, about 1:40-2:30 PM Pacific. Week 12 picks locked
Friday.** Both NFL models re-run for Sunday and Monday (engine
`--date 2026-11-29 --date 2026-11-30`; framework `--refresh`, `--starter
"IND=Anthony Richardson"`) into `/tmp/rerun` and merged; Broncos at Steelers was
under way and kept as logged. Engine backtest 964-558 (70%+ 271-93); 2026 out of
sample 74-39. Framework 561-332; 2026 out of sample 76-42.

One pick changed: **Falcons at Vikings comes back** (engine Vikings 56.9%,
framework Vikings 68.2%, both agree). Kyler Murray is off the Friday injury report
and Kevin O'Connell said at Friday's press conference he's "likely to be the
backup. Carson [Wentz] would be the No. 3" (KhanList citing PFT and NBC Sports,
Nov 27), so Kirk Cousins starts by a coaching decision after the trade, not as an
injury fill-in. Same case as the Colts and Steelers this week. Cousins was the
Vikings' last starter, so the framework needed no `--starter`. Caveat: the
Vikings' official Friday report wasn't readable (the copy found stopped at
Thursday). Check-in F re-confirms with the inactives.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Saints at Bengals (Sun 11:00 AM) | Bengals 71.4% | Bengals 78.4% |
| Giants at Colts (11:00 AM) | **Colts 55.0%** | **Giants 54.6%** |
| Falcons at Vikings (11:00 AM) | Vikings 56.9% | Vikings 68.2% |
| Titans at Jaguars (11:00 AM) | Jaguars 84.0% | Jaguars 88.9% |
| Raiders at Browns (6:20 PM) | Browns 73.7% | Browns 69.3% |
| Panthers at Buccaneers (Mon 6:15 PM) | Buccaneers 60.8% | Buccaneers 63.2% |

Other win chances moved 0.4 point or less. No pick (both), 5 Sunday games:
- Jets at Dolphins: Malik Willis (groin) on IR; Kyle McCord starts. Neither QB
  is on the Dolphins' final report (Dolphins Wire via Yahoo, Nov 27).
- Ravens at Texans: Lamar Jackson on IR; Jacoby Brissett starts. Neither
  Brissett nor C.J. Stroud is on the final out lists (Texans On SI, Nov 27).
- Patriots at Chargers: Drake Maye (fibula) out; Tommy DeVito starts. Justin
  Herbert (concussion) still in protocol and missed practice Wed-Fri; DJ
  Uiagalelei "increasingly possible" to start (Matt Zenitz via Heavy; CBS
  Sports/RotoWire, Nov 27).
- Commanders at Cardinals: Gardner Minshew out for the season; Carson Beck (back
  spasms) ruled out Friday; Josh Johnson starts (ESPN; Arizona Sports, Nov 27).
  Jayden Daniels (left elbow/hand) full Wed-Thu, no game status.
- Seahawks at 49ers: Sam Darnold (quadriceps, ribs) full in practice Wed-Thu, but
  the only coach word is "That's the plan, assuming practice goes well" (Mike
  Macdonald); no final status found. **New:** Brock Purdy (ankle) missed practice
  Wednesday through Friday; Mac Jones in line to start (PFT and 49ers Webzone, Nov
  27). Both QBs are now unconfirmed.

QB check, picked teams: no QB on any 2026 Wed/Thu report or Friday news found for
Burrow, Shough, Richardson, McCarthy, Lawrence, Ward, Mendoza or Watson (team
reports from giants.com, tennesseetitans.com, raiders.com; Jaguars Friday news
via Yahoo). Most teams' official Friday game statuses weren't readable at check
time, which was only about 45 minutes after their 1 PM release. Penix (Falcons):
no Falcons QB on the injury table. Monday game: Baker Mayfield (foot, right
thumb) and Bryce Young (foot) full participants Thursday and Friday
(Buccaneers.com, Nov 27); OC Zac Robinson said the thumb has made good progress
(Rotoballer, Nov 27). Monday statuses come Saturday; check-in G has the final word.

College today: the four games left at check time are all no-picks, and all
stay no-picks:
- Texas at Texas A&M: no starter named (Elko, "No, not sure yet"; On3 reports
  both Reed and Hart will play; Athlon via Yahoo, Nov 27).
- Minnesota at Wisconsin: still no declaration ("We're not going to make any
  declarations right now," Luke Fickell; SB Nation via Yahoo, Nov 27).
- West Virginia at Utah: Michael Hawkins Jr. (ankle) doubtful on Thursday's
  Big 12 availability report; Scotty Fox Jr. likely, not confirmed. Reason
  updated in both files with `set_nopick.py`.
- Air Force at New Mexico (already under way at check time): unchanged.

**For the next checks:** Sunday (F): early-game inactives (8:30 AM Pacific) for
Burrow, Shough, Richardson, McCarthy, Cousins, Penix, Lawrence and Ward; late
and night games (Mendoza, Watson) on the latest news. Seahawks at 49ers comes back
only if both Darnold and Purdy are confirmed. Monday (G): Mayfield and Young
inactives.

**Friday lock, second session (same check-in C, about 1:40-2:50 PM Pacific).**
A duplicate run of check-in C did its own QB check and re-ran both models into
`/tmp/rerun` before the first session's push landed. It reached the same calls
on every game (Falcons at Vikings back, Vikings in both; Purdy added to the
Seahawks-49ers no-pick; the same 5 NFL no-picks; no college change) with
identical win chances, so the files and PDF pushed by the first session (commit
042bbab) stand unchanged. Extra sources it found: Kyler Murray a full
participant Friday with no designation, O'Connell: "We'll assess him where he's
at, but likely to be the backup, Carson would be the number three"
(MinnesotaSportsFan, Nov 27); Drake Maye out on the Friday report (Pats Pulpit,
Nov 27); Carson Beck out, Josh Johnson starts (Mike LaFleur via ESPN, Nov 27);
Jaxson Dart (Giants) on IR since Sept 24, McCarthy the starter since his trade
(giants.com transactions).

**Sunday check (F), 2026-11-29, about 8:40-9:20 AM Pacific. No pick changed.**
Both models keep the Friday-lock picks (Bengals, Colts/Giants split, Vikings,
Jaguars, Browns; Monday's Buccaneers waits for check-in G) and the same 5 Sunday
no-picks. Two no-pick reasons updated in both files with `set_nopick.py`.
- Early games, inactives (8:30 AM): Vikings.com inactives (Nov 29): "Kirk
  Cousins will make his third start for the Vikings"; Kyler Murray the backup;
  Wentz and Brosmer inactive. Falcons inactives (Falcons Wire via Yahoo, Nov 29):
  QB Jack Strand (emergency third QB) only; Michael Penix Jr. the starter (Heavy,
  Nov 28). Colts inactives (NBC Sports, Nov 29): QB Shane Buechele only, not
  Richardson. FantasyPros' Week 12 inactives list no QB for the Saints, Bengals,
  Giants, Colts, Titans or Jaguars. Picks stand.
- Seahawks at 49ers: stays a no-pick. Brock Purdy (ankle) ruled out, Mac Jones
  starts (Kyle Shanahan via ESPN, Nov 27); Sam Darnold off the report and
  returning. Reason updated.
- Patriots at Chargers: stays a no-pick (Maye out). Justin Herbert (concussion)
  ruled out; DJ Uiagalelei starts (ESPN, Nov 27). Reason updated.
- Commanders at Cardinals, Jets at Dolphins, Ravens at Texans: unchanged.
- Raiders at Browns (night): Fernando Mendoza set for his third start (Las Vegas
  Sun and World Today News headlines, Nov 29); no injury news on Deshaun Watson
  (the "NBC drops Watson" story, Heavy Nov 28, is about a TV promo). Pick stands.
- Not reached: the official inactive lists for the Raiders-Browns game (out
  about 4:50 PM Pacific); no later check-in is scheduled before that kickoff.

**Monday night check (G), 2026-11-30, about 3:48-4:15 PM Pacific: no change.**
Panthers at Buccaneers: Baker Mayfield (foot/right thumb) and Bryce Young (foot)
practiced fully Thursday-Saturday and carry no game designation on the final
report (Panthers.com Week 12 injury report: game status "(-)", "Not listed");
theScore's Week 12 inactives page lists Mayfield "Will play"; RotoWire (Nov 30)
lists both as the projected starters. Buccaneers' SPLIT flag: Mayfield is the
season leader in attempts and the last starter. The official inactive lists
weren't reachable before this check (Legion Report's page refused automated
reading; SI's list was from 2024; Buccaneers.com, Nov 30, says six inactives
are named before kickoff without listing them); the only Nov 30 inactive found
is WR Jalen McMillan (SI, Nov 30). No page lists either QB as out or inactive.
Pick stands in both models: Buccaneers (engine 60.8%, framework 63.2%).

### 2026 Week 12 final (Tuesday run, 2026-12-01)

All 16 games final. Graded with `nfl_cfbmethod/grade.py --season 2026 --week 12`
(engine) and `results/grade_picks.py` (framework). **Engine (official) 4-6,
framework 6-4** (6 no-picks; no ties). Wins in both: Rams, Bengals, Vikings,
Jaguars. Losses in both: Lions (39-35 Bears), Chiefs (10-13 at Buffalo), Browns
(13-16 vs the Raiders), Buccaneers (20-38 vs the Panthers). The two splits went to
the framework: Steelers 27-5 over the Broncos, Giants 34-30 at the Colts. Season
(logged picks): engine 50-34-1, framework 58-26-1.
- Closing-line check (Week 12, 10 games): closing-line favorite 7-3; Brier engine
  0.2712, close 0.2196; engine picked the market underdog 3 times (0-3); 5+ points
  more confident than the close 1-3 (-2.27 units). All graded weeks (85 games):
  engine 50-34-1, closing-line favorite 60-24-1; Brier 0.2368 vs 0.1987; market
  underdog 2-12; 5+ points more confident than the close 10-18 (-11.82 units).
- Off the record (no picks): engine 5-1 (Cowboys lost; Jets, Texans, Patriots,
  Commanders, 49ers won); framework 5-1 (same). Running NFL total
  (`nopick_leans.py`): engine 21-8, framework 19-10.

### 2026 Week 13 (Tuesday run, 2026-12-01)

Both models' first run of the week, straight into `results/`, about 7:20-8:20 AM
Pacific: engine for 2026-12-03, 12-06 and 12-07; framework with the engine's
`_qbs.csv` (no `--refresh`; the Friday lock refreshes). No-picks applied to both
with `set_nopick.py`. No `--starter` needed: every picked team's expected starter
is its last starter. Engine backtest with today's data: 962-560 (70%+ 273-95,
60-70% 303-164, under 60% 386-301); 2026 out of sample 83-46. Framework backtest
561-332 (Brier 0.2230); 2026 out of sample 86-44. Bye: Ravens, Raiders, Colts,
Jets.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Chiefs at Rams (Thu 6:15 PM) | Rams 61.8% | Rams 54.7% (24-22) |
| Jaguars at Bears (Sun 11:00 AM) | Jaguars 60.0% | Jaguars 59.6% (25-22) |
| Commanders at Titans (11:00 AM) | Commanders 57.0% | Commanders 61.6% (25-22) |
| Lions at Falcons (11:00 AM) | Lions 67.5% | Lions 63.3% (26-22) |
| Panthers at Vikings (2:25 PM) | Vikings 54.6% | Vikings 70.2% (26-19) |
| Texans at Steelers (6:20 PM) | **Texans 63.0%** | **Steelers 53.2% (23-22)** |
| Cowboys at Seahawks (Mon 6:15 PM) | Seahawks 62.0% | Seahawks 58.1% (26-23) |

The models agree on 6 of 7 picks; split on Texans at Steelers. No engine pick
reaches 70%. Leans (60-70%, both agree): Lions, Seahawks, Rams.

No pick (both), 7 games:
- 49ers at Giants: Brock Purdy (mid-ankle sprain) missed Week 12 and is "not
  guaranteed" to play (Adam Schefter via NBC Sports, Nov 29); return to practice
  decided Wednesday; starter not confirmed.
- Bengals at Browns: Deshaun Watson (left knee) out for the season (Yahoo, Nov
  30); Shedeur Sanders starts (Todd Monken via DraftKings Network, Dec 1).
- Chargers at Buccaneers: Justin Herbert (concussion) still in the protocol as of
  Monday, status uncertain (Jim Harbaugh via RotoWire, Nov 30); DJ Uiagalelei
  starts if he isn't cleared.
- Packers at Saints: Tyler Shough (right shoulder) hurt in Week 12, left briefly
  and returned; "we should know in the next day or so" (Kellen Moore via
  DraftKings Network, Dec 1); starter not confirmed.
- Dolphins at Broncos: Malik Willis (groin) on IR, Jeff Hafley "not sure" he's
  ready to come off IR after this game (Heavy, Nov 30); Kyle McCord starts.
- Eagles at Cardinals: Jalen Hurts out for the season (Joe Milton starts); also
  Carson Beck (back spasms) starts only "if healthy", else Kedon Slovis (Mike
  LaFleur via CBS Sports, Nov 30).
- Bills at Patriots: Drake Maye (fractured right fibula) out, likely for the
  season; Tommy DeVito starts.

Off the record: engine 49ers 71.3%, Bengals 62.3%, Buccaneers 74.4%, Saints
51.0%, Broncos 76.3%, Cardinals 56.6%, Bills 54.6%.

QB check (news Nov 29-Dec 1; Wednesday reports aren't out yet):
- Bears: Caleb Williams (abdomen) had a precautionary X-ray after a fall vs the
  Lions and said he's "fine"; likely a bruise (Chicago Sun-Times via DraftKings
  Network, Dec 1). Not in doubt by the news; pick stands, re-check Wednesday.
- Steelers (CHANGE): Mason Rudolph the starter after Aaron Rodgers was benched
  and released (coaching decision, see Week 12); he's the last starter. Vikings
  (CHANGE): Kirk Cousins the starter by coaching decision (see Week 12). Picks
  stand.
- SPLIT with the last starter playing and no injury news, picks stand: Falcons
  (Penix), Commanders (Daniels), Seahawks (Darnold, back from injury in Week 12).
- Other picked teams, no QB injury news found (Yahoo and DraftKings Network
  Week 13 injury roundups, Nov 30-Dec 1): Mahomes, Stafford, Lawrence, Ward,
  Goff, Young, Stroud, Prescott.

**For the next check-ins:** Wednesday (B): Chiefs-Rams statuses; Williams,
Purdy, Herbert, Shough and Beck practice reports. Thursday (B): Chiefs-Rams
inactives. Friday lock (C): a no-pick comes back only if the regular starter is
confirmed (Purdy, Herbert, Shough; the Cardinals game stays a no-pick while Hurts
is out). Browns, Dolphins, Eagles and Patriots stay no-picks while their regular
starters are out. Monday's statuses come Saturday (final word at check-in G).

**Midweek check (B), Wednesday 2026-12-02, about 3:50 PM Pacific.** No pick changes.
- NFL Thursday night, Chiefs at Rams (Thu 6:15 PM Phoenix): Wednesday's final
  reports give neither QB a game designation. Matthew Stafford (right elbow) and
  Patrick Mahomes (knee/right elbow) are listed with no status (therams.com Week
  13 injury report, Dec 2). Out for the Chiefs: Jaylon Moore, Trey Smith, Jalen
  Royals, Omarr Norman-Lott; Rams: Coleman Shelton. Rams pick stands (engine
  61.8%, framework 54.7%); inactives at Thursday's check.
- No college games today (the next are Friday's title games).
- Sunday QBs, Wednesday practice (for the Friday lock; no changes now): Caleb
  Williams (finger) full practice (CBS Sports, Dec 2), so the Jaguars pick
  stands; Brock Purdy (ankle) limited (NBC Sports, Dec 2) and Justin Herbert
  (concussion) limited (RotoWire, Dec 2), so those games stay no-picks; Tyler
  Shough did not practice (Yahoo/Canal Street Chronicles, Dec 2), so the Packers
  at Saints game stays a no-pick.

**Midweek check (B), Thursday 2026-12-03, about 3:50 PM Pacific.** No pick changes.
- NFL Thursday night, Chiefs at Rams (Thu 6:15 PM Phoenix): both starting QBs
  cleared. Patrick Mahomes (knee/elbow) and Matthew Stafford (elbow) carry no game
  designation on the final reports (SportsBettingDime; Heavy, Dec 3: Mahomes
  practiced without limitation). Chiefs inactives posted so far (FantasyPros): Jalen
  Royals, Omarr Norman-Lott; neither QB inactive. Rams pick stands (engine 61.8%,
  framework 54.7%).
- No college games today (the next are Friday's title games).

**Friday lock (C), 2026-12-04, about 1:40-2:40 PM Pacific: Week 13 picks
locked Friday.** Both models re-run into `/tmp/rerun` with the current no-picks
(engine for 12-06 and 12-07; framework with `--refresh` and `--starter
"SF=Brock Purdy"`) and merged with `merge_rerun.py` (13 games refreshed in each
file; the Thursday game was final and left as logged). Engine backtest 966-556
(70%+ 273-95); 2026 out of sample 83-46. Framework backtest 561-332 (Brier
0.2229); 2026 out of sample 86-45.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Chiefs at Rams (Thu, final) | Rams 61.8% | Rams 54.7% (24-22) |
| 49ers at Giants (Sun 11:00 AM) | 49ers 71.3% | 49ers 77.2% (29-20) |
| Jaguars at Bears (11:00 AM) | Jaguars 59.6% | Jaguars 59.5% (25-22) |
| Commanders at Titans (11:00 AM) | Commanders 57.2% | Commanders 62.0% (26-22) |
| Panthers at Vikings (2:25 PM) | Vikings 54.7% | Vikings 69.1% (25-19) |
| Texans at Steelers (6:20 PM) | **Texans 63.2%** | **Steelers 53.4% (23-22)** |
| Cowboys at Seahawks (Mon 6:15 PM) | Seahawks 62.4% | Seahawks 58.1% (26-23) |

Changes:
- **49ers at Giants: pick back in both models (49ers).** Brock Purdy (ankle) has
  no injury designation and is "good to go" (Kyle Shanahan via ESPN, Dec 4).
  Giants: J.J. McCarthy the starter going forward; no Giants QB on the Friday
  report (Giants.com, Dec 4). Framework re-run with `--starter "SF=Brock Purdy"`
  (its default was the last starter, Mac Jones). Engine 49ers 71.3% (act on),
  framework 77.2%.
- **Lions at Falcons: now a no-pick in both models** (was Lions, engine 67.5%,
  framework 63.3%). Michael Penix Jr. (back) questionable after missing
  Friday's practice, MRI Friday afternoon; Andy Dalton starts if he can't (Kevin
  Stefanski via NBC Sports/PFT, Dec 4); starter not confirmed.
- Win chances moved slightly with the refreshed data; no other pick changed
  side. Still split on Texans at Steelers.

No pick (both), 7 games, reasons updated where the Friday reports added news:
- Lions at Falcons: as above.
- Bengals at Browns: Deshaun Watson (left knee) out for the season; Shedeur
  Sanders starts. Also Joe Burrow (ankle) questionable, Zac Taylor expects him to
  play (NFL.com, Dec 4).
- Packers at Saints: Tyler Shough (right shoulder) ruled out; Spencer Rattler
  starts (Kellen Moore via NFL.com, Dec 4).
- Chargers at Buccaneers: Justin Herbert (concussion) questionable, full
  practice Friday but still awaiting final clearance from the protocol (NBC
  Sports/PFT, Dec 4); DJ Uiagalelei starts if he isn't cleared.
- Dolphins at Broncos: Malik Willis (groin) on IR; Kyle McCord starts.
- Eagles at Cardinals: Jalen Hurts out for the season (Joe Milton starts);
  Carson Beck (back) ruled out, Kedon Slovis starts (Mike LaFleur via NFL.com,
  Dec 4).
- Bills at Patriots: Drake Maye (fractured right fibula) ruled out; Tommy DeVito
  starts.

Off the record: engine Lions 67.5%, Bengals 62.5%, Saints 51.3%, Buccaneers
74.5%, Broncos 76.6%, Cardinals 56.5%, Bills 55.0%; framework Lions 64%,
Bengals 67%, Packers 56%, Buccaneers 76%, Broncos 77%, Eagles 55%, Bills 70%.
PDF: `results/report_2026-12-04_C.pdf`.

QB check, final Friday reports (Dec 4): no designation for Caleb Williams (full
all week, Bears report via Yahoo), C.J. Stroud (ankle, full; Texans report via
Steelers Depot), Bryce Young (off the report, Yahoo), Jayden Daniels (elbow,
full; Commanders.com game status); no QB on the Jaguars, Titans, Vikings or
Steelers reports (Yahoo, TeamRankings, Steelers Depot). Steelers (CHANGE): Mason
Rudolph and Vikings (CHANGE): Kirk Cousins remain the starters by coaching
decision. Monday (statuses Saturday, final word at G): Sam Darnold stays the
starter, "Sam gives us the best chance to win" (Mike Macdonald via TSN, Nov 30;
Drew Lock to have season-ending elbow surgery, NFL.com, Dec 4); no Dak Prescott
injury news found.

**For the next check-ins:** Sunday (F): Penix after his MRI (a pick comes back
only if he's confirmed) and Herbert's protocol clearance (same), plus early
inactives for every picked team. Monday (G): Prescott and Darnold.

**Sunday check (F), 2026-12-06, about 8:40-9:00 AM Pacific. Two picks back.**
Both models re-run into `/tmp/rerun` without the Falcons and Chargers no-picks
(engine for 12-06 and 12-07; framework with `--refresh`, `--starter "SF=Brock
Purdy"` and `--starter "LAC=Justin Herbert"`, its default for the Chargers being
the last starter, DJ Uiagalelei) and merged with `merge_rerun.py` (13 games
refreshed in each file; only these two changed). Pushed before the 10:00 AM
Pacific kickoffs.

- **Lions at Falcons: pick back in both models (Lions).** Michael Penix Jr. is
  active: not on the Falcons' inactive list (atlantafalcons.com Week 13
  inactives, Dec 6; Jack Strand the inactive third QB) and expected to start, his
  Friday MRI "apparently showed no concerning damage" (Ian Rapoport via NFL.com,
  Dec 6). Engine Lions 67.5% (lean), framework Lions 63.7%.
- **Chargers at Buccaneers: pick back in both models (Buccaneers).** Justin
  Herbert cleared the concussion protocol and will start (Ian Rapoport and Adam
  Schefter via NFL.com, Dec 5); not on the Chargers' inactive list (Jake
  Browning the inactive third QB; buccaneers.com inactives, Dec 6). Engine
  Buccaneers 74.5% (act on), framework 77.4%.
- 49ers at Giants, pick stands: Brock Purdy was listed questionable Friday
  evening for a non-injury reason (did not travel with the team, personal
  reasons), flew out a day later and the designation was removed; he starts
  (Yahoo, Dec 5-6). Not on the 49ers' inactive list (Kurtis Rourke the inactive
  QB; 49ersWebzone, Dec 6).
- Bengals at Browns stays a no-pick (Watson out); Joe Burrow still listed
  questionable on game day (CBS Sports, Dec 6), which doesn't change it.
- No other QB news found for the picked teams (Lawrence, Williams, Daniels,
  Ward, Goff, McCarthy, Mayfield; late games Young, Cousins, Stroud, Rudolph;
  Monday Darnold "will start", Prescott no news).

Week 13 engine picks now: Rams (final), 49ers 71.3%, Buccaneers 74.5%, Lions
67.5%, Jaguars 59.6%, Commanders 57.2%, Vikings 54.7%, Texans 63.2% (framework
Steelers, split), Seahawks 62.4%. No pick (both), 5 games: Bengals at Browns,
Packers at Saints, Dolphins at Broncos, Eagles at Cardinals, Bills at Patriots
(reasons as at the Friday lock). PDF: `results/report_2026-12-06_F.pdf`.

**Monday night check (G), 2026-12-07: no change** (per its commit: Dak Prescott
and Sam Darnold confirmed; Seahawks pick stood).

### 2026 Week 13 final (Tuesday run, 2026-12-08)

All 14 games final. Graded with `nfl_cfbmethod/grade.py --season 2026 --week 13`
(engine) and `results/grade_picks.py` (framework). **Engine (official) 5-4,
framework 6-3** (5 no-picks; no ties). Wins in both: Buccaneers (20-12 over the
Chargers), 49ers (33-23 at the Giants), Lions (20-12 at Atlanta), Vikings (30-17
over the Panthers), Seahawks (36-10 over the Cowboys). Losses in both: Rams
(10-17 vs the Chiefs), Jaguars (9-27 at Chicago), Commanders (20-27 at
Tennessee). The one split went to the framework: Steelers 13-10 over the
Texans. Season (logged picks): engine 55-38-1, framework 64-29-1.
- Closing-line check (Week 13, 9 games): closing-line favorite 6-3; Brier engine
  0.2294, close 0.1707; engine picked the market underdog once (0-1); 5+ points
  more confident than the close 0-3 (-3.00 units). All graded weeks (94 games):
  engine 55-38-1, closing-line favorite 66-27-1; Brier 0.2361 vs 0.1960; market
  underdog 2-13; 5+ points more confident than the close 10-21 (-14.82 units).
- Off the record (no picks): engine 2-3 (Broncos, Cardinals won; Bengals,
  Saints, Bills lost); framework 2-3 (Broncos, Packers won; Bills, Bengals,
  Eagles lost). Running NFL total (`nopick_leans.py`): engine 23-11, framework
  21-13.

### 2026 Week 14 (Tuesday run, 2026-12-08)

Both models' first run of the week, straight into `results/`, about 7:15-8:00 AM
Pacific: engine for 2026-12-10, 12-13 and 12-14; framework with the engine's
`_qbs.csv` (no `--refresh`; the Friday lock refreshes). No-picks applied to both
with `set_nopick.py`. No `--starter` needed: every picked team's expected starter
is its last starter. Engine backtest with today's data: 960-562 (70%+ 273-96,
60-70% 303-160, under 60% 384-306); 2026 out of sample 89-54. Framework backtest
561-332 (Brier 0.2230); 2026 out of sample 94-50. Bye: Cowboys, Cardinals.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Chiefs at Bengals (Sun 11:00 AM) | Chiefs 62.4% | Chiefs 59.7% (26-23) |
| Titans at Lions (11:00 AM) | Lions 84.8% | Lions 78.2% (30-20) |
| Broncos at Jets (11:00 AM) | Broncos 61.4% | Broncos 59.0% (25-22) |
| Chargers at Raiders (2:05 PM) | **Chargers 56.2%** | **Raiders 57.4% (24-22)** |
| Rams at 49ers (2:25 PM) | 49ers 50.8% | 49ers 61.8% (26-22) |
| Giants at Seahawks (2:25 PM) | Seahawks 77.0% | Seahawks 70.5% (26-19) |
| Bills at Packers (6:20 PM) | Bills 62.3% | Bills 68.2% (27-21) |
| Steelers at Jaguars (Mon 6:15 PM) | Jaguars 76.4% | Jaguars 64.2% (24-20) |

The models agree on 7 of 8 picks; split on Chargers at Raiders. Act on (70%+):
Lions, Seahawks, Jaguars. Leans (60-70%, both agree): Chiefs, Bills, Broncos.

No pick (both), 7 games:
- Vikings at Patriots (Thu): Drake Maye (fractured right fibula) on injured
  reserve, likely out for the season (Adam Schefter via DraftKings Network, Dec
  8); Tommy DeVito starts.
- Falcons at Browns: Michael Penix Jr. (left throwing shoulder) hurt on the first
  series in Week 13; MRI Monday, team getting more opinions before a timeline;
  Andy Dalton in line to start (DraftKings Network, Dec 8). Also Deshaun Watson
  (left knee) out for the season; Shedeur Sanders starts.
- Bears at Dolphins: Malik Willis (groin/core) on injured reserve; practice
  window expected to open Wednesday as a limited participant, return not
  confirmed; Kyle McCord starts if he isn't activated (Jeff Hafley via
  DraftKings Network, Dec 8).
- Colts at Eagles: Jalen Hurts (calf; blood clots) on injured reserve, out for
  the season; Joe Milton starts. (Colts: Anthony Richardson named the starter
  for the rest of the season, Shane Steichen via Yahoo, Dec 7.)
- Texans at Commanders: Jayden Daniels (left ankle sprain) left Week 13 after
  nine snaps; X-rays normal, expected to practice Wednesday with a chance to play
  (Dan Quinn via Yahoo, Dec 7); starter not confirmed, Marcus Mariota next.
- Saints at Panthers: Tyler Shough (right shoulder, AC joint sprain) inactive in
  Week 13, out "a few weeks, at least" (Mike Garafolo via DraftKings Network,
  Dec 8); Spencer Rattler starts.
- Buccaneers at Ravens: Lamar Jackson (right thumb, surgery) on injured reserve,
  "a chance" he returns in Week 16 (Dan Graziano via DraftKings Network, Dec 8);
  Jacoby Brissett starts.

Off the record: engine Patriots 60.1%, Browns 61.3%, Bears 77.3%, Colts 52.8%,
Texans 61.2%, Panthers 54.0%, Ravens 52.0%.

QB check (news Dec 6-8; statuses aren't out yet):
- Rams: Matthew Stafford (right shoulder) took a hard hit in Week 13 but didn't
  miss a snap, no tests done, expects to play (Sarah Barshop via DraftKings
  Network, Dec 8). Not in doubt by the news; pick stands, re-check Friday.
- Bears: Caleb Williams (finger) practiced fully and played without limits in
  Week 13 (DraftKings Network, Dec 8). Game is a no-pick anyway (Dolphins).
- Steelers (CHANGE): Mason Rudolph the starter by coaching decision. Raiders
  (CHANGE): Fernando Mendoza the starter going forward (bye in Week 13; no
  injury news). Picks stand.
- SPLIT with the last starter playing and no injury news, picks stand: Chargers
  (Herbert), 49ers (Purdy), Giants (McCarthy), Seahawks (Darnold, LOW ATTEMPTS;
  Drew Lock out for the season, Jalen Milroe the backup).
- Other picked teams, no QB injury news found: Mahomes, Burrow (active and
  started Week 13 on the sprained ankle, NBC Sports, Dec 6), Goff, Ward, Nix,
  Geno Smith, Allen, Love, Lawrence.

College: no FBS games Tuesday-Friday this week. Next: Army-Navy on Saturday
12-12 (check-in D). Bowl games start Tuesday 12-15: postseason isn't set up yet,
so the owner is asked before the first postseason run.

**For the next check-ins:** Wednesday (B): Vikings-Patriots statuses (the game
stays a no-pick while Maye is out); Daniels, Penix and Willis practice reports.
Thursday (B): Thursday inactives. Friday lock (C): the Commanders game comes back
only if Daniels is confirmed, the Dolphins game only if Willis is activated and
confirmed, the Falcons game stays a no-pick while Watson is out. Monday's
statuses (Steelers-Jaguars) come Saturday (final word at G).

**Friday lock (C), 2026-12-11, about 1:40-2:40 PM Pacific: Week 14 picks
locked Friday.** Both models re-run into `/tmp/rerun` with the current no-picks
(engine for 12-13 and 12-14; framework with `--refresh` and `--starter
"WAS=Jayden Daniels"`) and merged with `merge_rerun.py` (14 games refreshed in
each file; the Thursday game, Vikings at Patriots, was final and left as logged
as a no-pick). Engine backtest 966-556 (70%+ 274-92); 2026 out of sample 89-54.
Framework backtest 561-332 (Brier 0.2230); 2026 out of sample 95-50. No
college games today (Friday).

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Chiefs at Bengals (Sun 11:00 AM) | Chiefs 62.5% | Chiefs 59.7% (26-23) |
| Titans at Lions (11:00 AM) | Lions 84.5% | Lions 78.2% (30-20) |
| Broncos at Jets (11:00 AM) | Broncos 61.2% | Broncos 59.0% (25-22) |
| Texans at Commanders (11:00 AM) | Texans 61.0% | Texans 59.5% (25-22) |
| Chargers at Raiders (2:05 PM) | **Chargers 56.3%** | **Raiders 57.4% (24-22)** |
| Rams at 49ers (2:25 PM) | 49ers 50.5% | 49ers 61.8% (26-22) |
| Giants at Seahawks (2:25 PM) | Seahawks 76.8% | Seahawks 70.8% (26-19) |
| Bills at Packers (6:20 PM) | Bills 62.4% | Bills 68.2% (27-21) |
| Steelers at Jaguars (Mon 6:15 PM) | Jaguars 75.9% | Jaguars 64.2% (24-20) |

Changes:
- **Texans at Commanders: pick back in both models (Texans).** Jayden Daniels
  (ankle) full practice Thursday and Friday, no game designation (Commanders.com
  game status, Dec 11; "will operate without limitation", Yahoo, Dec 11). C.J.
  Stroud isn't on the Texans report (Texans report, Dec 10). Framework re-run
  with `--starter "WAS=Jayden Daniels"` (its default was the last starter, Marcus
  Mariota). Engine Texans 61.0%, framework 59.5%: models agree.
- Win chances moved slightly with the refreshed data; no other pick changed
  side. Still split on Chargers at Raiders.

No pick (both), 6 games (5 still to play), reasons updated where the Friday
reports added news:
- Vikings at Patriots (Thu, final): Drake Maye on injured reserve; Tommy DeVito
  started. Left as logged.
- Falcons at Browns: Michael Penix Jr. (left throwing shoulder, AC joint) placed
  on injured reserve (Dec 10); Andy Dalton starts. Also Deshaun Watson (left
  knee) out for the season; Shedeur Sanders starts.
- Bears at Dolphins: Malik Willis (groin) still on injured reserve, listed
  questionable on Friday's report and not yet activated (Dolphins injury report,
  NBC Sports, Dec 11); Kyle McCord starts if he isn't activated.
- Colts at Eagles: Jalen Hurts on injured reserve, out for the season; Joe Milton
  starts.
- Saints at Panthers: Tyler Shough (right shoulder) ruled out, did not practice
  all week (Saints injury report, Dec 11); Spencer Rattler starts.
- Buccaneers at Ravens: Lamar Jackson (right thumb) on injured reserve; Jacoby
  Brissett starts.

Off the record: engine Browns 61.1%, Bears 77.4%, Colts 52.3%, Panthers 54.2%,
Ravens 52.0%; framework Browns 61%, Bears 83%, Colts 51%, Panthers 60%, Ravens
51%. PDF: `results/report_2026-12-11_C.pdf`.

QB check, Friday reports (Dec 11): Joe Burrow (ankle, ribs) full Thursday and
Friday, no game designation (Yahoo, Dec 11); Patrick Mahomes (knee, elbow) full
Wednesday and Thursday (Chiefs report, Dec 10); Matthew Stafford (right elbow)
full Wednesday and Thursday with no designation posted (Rams report; "full
participant for the second straight day", Yahoo, Dec 11); Bryce Young full all
week, no designation (Saints report, Dec 11); no QB on the Packers or Bills
reports (Packers.com, Dec 11); no QB injury news for Herbert, Mendoza, McCarthy,
Darnold, Purdy (Mac Jones, ankle, is the only 49ers QB on the report), Goff,
Ward, Nix, Geno Smith or Allen. Steelers (CHANGE): Mason Rudolph remains the
starter by coaching decision. Monday (statuses Saturday, final word at G): no
injury news for Rudolph or Trevor Lawrence.

**Sunday check (F), 2026-12-13, about 8:40-9:10 AM Pacific: no pick changes.**
Nothing re-run; no PDF.
- Early games (10:00 AM Pacific): Jayden Daniels and Joe Burrow listed active
  (theScore Week 14 inactives, Dec 13). Patrick Mahomes: no game designation,
  full practice all week (Yahoo, Dec 13, 7:30 AM ET); Bengals and Chiefs
  inactives name no QB (AtoZ Sports, Dec 13, 11:36 AM ET). Goff, Ward, Nix, Geno
  Smith, Stroud: no QB on the Lions, Titans, Broncos, Jets or Texans final
  reports (the only QB with a game designation league-wide was Malik Willis,
  questionable; Fantasy Six Pack final injury report, Dec 12; ESPN injuries,
  Dec 12) and no Sunday news of a change. The full official inactive lists for
  Lions-Titans, Broncos-Jets and Texans-Commanders weren't reachable at this
  check (Mile High Report blocked; other pages were from earlier seasons); no
  page lists any of those QBs as out or inactive. Picks stand: Chiefs, Lions,
  Broncos, Texans.
- No-picks stay in both models with their logged reasons; none was a
  questionable-only no-pick. Bears at Dolphins: Malik Willis (groin) not
  activated from injured reserve; Kyle McCord starts (Yahoo; FantasyPros, Dec
  12-13). Falcons (Penix on IR, Dalton starts), Eagles (Hurts IR, Milton starts),
  Saints (Shough inactive/out, Rattler starts; FantasyPros inactives), Ravens
  (Jackson IR, Brissett starts) unchanged.
- Late and night games: Matthew Stafford "set to play" after practicing all
  week (Yahoo, Dec 12); no designation or Sunday news for Herbert, Mendoza,
  Purdy, McCarthy (Jaxson Dart still on IR), Darnold, Allen or Love. Picks stand.
- Monday (Steelers at Jaguars): no news for Rudolph or Lawrence; final word at G.

### 2026 Week 14 final (Tuesday run, 2026-12-15)

All 15 games final. Graded with `nfl_cfbmethod/grade.py --season 2026 --week 14`
(engine) and `results/grade_picks.py` (framework). **Engine (official) 7-2,
framework 6-3** (6 no-picks; no ties). Wins in both: Lions (31-24 over the
Titans), Seahawks (38-10 over the Giants), Jaguars (27-9 over the Steelers),
Bills (40-37 at Green Bay), Broncos (24-22 at the Jets), 49ers (27-12 over the
Rams). Losses in both: Chiefs (20-30 at Cincinnati), Texans (19-22 at
Washington). The one split went to the engine: Chargers 41-18 over the Raiders.
Season (logged picks): engine 62-40-1, framework 70-32-1.
- Closing-line check (Week 14, 9 games): closing-line favorite 6-3; Brier engine
  0.1808, close 0.1784; engine picked the market underdog once (1-0); 5+ points
  more confident than the close 2-1 (+0.78 units). All graded weeks (103 games):
  engine 62-40-1, closing-line favorite 72-30-1; Brier 0.2312 vs 0.1945; market
  underdog 3-13; 5+ points more confident than the close 12-22 (-14.04 units).
- Off the record (no picks): engine 4-2 (Browns, Bears, Colts, Panthers won;
  Patriots, Ravens lost); framework 5-1 (Browns, Bears, Colts, Panthers, Vikings
  won; Ravens lost). Running NFL total (`nopick_leans.py`): engine 27-13,
  framework 26-14.

### 2026 Week 15 (Tuesday run, 2026-12-15)

Both models' first run of the week, about 7:15-8:00 AM Pacific: engine for
2026-12-17, 12-19, 12-20 and 12-21; framework with the engine's `_qbs.csv` (no
`--refresh`; the Friday lock refreshes). A trial run went to a scratch folder for
the QB check; the logged run has the no-picks applied to both. No `--starter`
needed: every picked team's expected starter is its last starter. Engine backtest
with today's data: 964-558 (70%+ 277-92, 60-70% 297-166, under 60% 390-300); 2026
out of sample 100-58. Framework backtest 561-332 (Brier 0.2230); 2026 out of
sample 105-54. No byes.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| 49ers at Chargers (Thu 6:15 PM) | 49ers 80.6% | 49ers 86.3% (31-17) |
| Bears at Bills (Sat 6:20 PM) | Bills 56.3% | Bills 54.8% (25-23) |
| Colts at Titans (Sun 11:00 AM) | Colts 60.8% | Colts 52.7% (24-23) |
| Bengals at Panthers (11:00 AM) | Bengals 54.9% | Bengals 57.9% (26-24) |
| Broncos at Raiders (2:25 PM) | Broncos 80.6% | Broncos 76.7% (28-19) |
| Cowboys at Rams (2:25 PM) | Rams 73.7% | Rams 67.7% (28-22) |
| Lions at Vikings (6:20 PM) | **Lions 58.7%** | **Vikings 56.3% (24-22)** |

The models agree on 6 of 7 picks; split on Lions at Vikings. Act on (70%+):
49ers, Broncos, Rams. Lean (60-70%, both agree): Colts.

No pick (both), 9 games:
- Seahawks at Eagles (Sat): Jalen Hurts (calf; blood clots) on injured reserve,
  out for the season; Joe Milton starts.
- Dolphins at Packers: Malik Willis (groin) still on injured reserve, not
  activated; "see how he feels the next couple days" (Jeff Hafley via Yahoo, Dec
  14); Kyle McCord starts if he isn't activated.
- Browns at Giants: Deshaun Watson (knee) out for the season; Shedeur Sanders
  starts.
- Ravens at Steelers: Lamar Jackson (right thumb, surgery) on injured reserve,
  earliest return Week 16 (NBC Sports, Dec 12); Jacoby Brissett starts.
- Saints at Buccaneers: Tyler Shough (AC joint sprain) ruled out for Week 15
  (Kellen Moore via NBC Sports, Dec 14); Spencer Rattler starts.
- Falcons at Commanders: Michael Penix Jr. (shoulder, AC joint) on injured
  reserve; Andy Dalton starts.
- Jaguars at Texans: Trevor Lawrence (concussion) placed in the concussion
  protocol after Monday's game, not cleared (SI, Dec 15); Quinn Ewers starts if
  he isn't cleared.
- Jets at Cardinals: starter not named; Mike LaFleur hasn't chosen between Kedon
  Slovis and Carson Beck (back, questionable) (Athlon, Dec 8 and 14). Gardner
  Minshew on injured reserve.
- Patriots at Chiefs (Mon): Drake Maye (fractured right fibula) ruled out (CBS
  Sports, Dec 14); fill-in Tommy DeVito (ribs) also in doubt (Yahoo, Dec 13).
  Also Patrick Mahomes (left hamstring): listed questionable by CBS, expects to
  play (Yahoo, Dec 15).

Off the record: engine Seahawks 78.4%, Packers 75.9%, Browns 58.3%, Ravens 52.1%,
Buccaneers 66.0%, Commanders 69.4%, Jaguars 63.5%, Cardinals 52.9%, Chiefs 74.4%;
framework Seahawks 76.7%, Packers 72.4%, Browns 58.2%, Steelers 63.9%, Buccaneers
72.3%, Commanders 57.9%, Jaguars 60.0%, Jets 56.7%, Chiefs 78.7%.

QB check for the picked games (news Dec 9-15; game statuses aren't out yet):
- Rams: Matthew Stafford is playing through a UCL sprain in his right elbow (Ian
  Rapoport); Sean McVay: "Hasn't missed a rep" (Yahoo, Dec 14). Played Week 14;
  not in doubt by the news. Pick stands, re-check Friday.
- Bears: Caleb Williams (mallet finger, right hand) will play through it for the
  rest of the season (Total Pro Sports, Dec 9; Yahoo, Dec 15). Pick stands.
- Broncos: Bo Nix had the wind knocked out of him in Week 14 and stayed in
  (Yahoo, Dec 14). Pick stands.
- Colts (CHANGE): Anthony Richardson the starter for the rest of the season by
  coaching decision (Shane Steichen via The Ringer, Dec 14). Raiders (CHANGE):
  Fernando Mendoza the starter going forward. Vikings (SPLIT): Kirk Cousins the
  starter by coaching decision. Picks stand.
- 49ers and Chargers (SPLIT): no QB on the Chargers' Monday report (Chargers.com,
  Dec 14) and no Purdy injury news in the 49ers' first-report coverage (the 49ers'
  full table wasn't readable). Final statuses come Wednesday.
- No injury news found, and not on CBS Sports' injury list (Dec 14): Allen, Ward,
  Burrow, Young, Prescott, Goff.
- DraftKings Network's Week 15 injury page failed to load.

College: bowl games start today (2 today, 1 Wednesday, 3 Friday, 3 Saturday, 2
Monday, 3 next Tuesday, per `whats_next.py`). Postseason isn't set up and needs
the owner's go-ahead, so **no bowl picks were run or logged**; the owner was
asked again at this check-in. No college games left to grade.

PDF: `results/report_2026-12-15_A.pdf`.

**For the next check-ins:** Wednesday (B): 49ers-Chargers statuses (Purdy,
Herbert); practice reports for Lawrence, Willis, Mahomes, DeVito and the
Cardinals' choice. Thursday (B): Thursday inactives; statuses for Saturday's
games. Friday lock (C): Jaguars-Texans comes back only if Lawrence is cleared,
Dolphins-Packers only if Willis is activated and confirmed, Jets-Cardinals only
if LaFleur names a starter going forward (not an injury fill-in). Patriots-Chiefs
stays a no-pick while Maye is out. Bears-Bills plays Saturday, so its
QBs are settled at the Friday lock.

## College football midweek, 2026-10-13 to 10-16 (engine and framework)

Engine files: `cfb_2026-10-13_picks.csv` through `cfb_2026-10-16_picks.csv`.
Framework files: `prompt_cfb_2026-10-13_picks.csv` through
`prompt_cfb_2026-10-16_picks.csv`. Logged Sunday night 2026-10-11; QBs get
rechecked before each kickoff. Disagreements in bold.

| Game | Engine | Framework |
|---|---|---|
| Florida International at Jacksonville State (Tue) | Jacksonville State 63% | Jacksonville State 51% |
| Kennesaw State at Missouri State (Wed) | Missouri State 54% | Missouri State 60% |
| East Carolina at UAB (Thu) | East Carolina 59% | East Carolina 77% |
| Georgia Southern at Old Dominion (Thu) | Georgia Southern 75% | Georgia Southern 85% |
| Colorado State at Texas State (Thu) | Texas State 83% | Texas State 70% |
| Memphis at Tulane (Fri) | Memphis 73% | Memphis 86% |
| App State at Coastal Carolina (Fri) | Coastal Carolina 58% | **App State 65%** |

No pick (both), starter not yet named after a QB change in the last game:
Delaware at Middle Tennessee (Tue), Western Kentucky at Sam Houston (Wed),
Washington at Purdue (Fri). Rule used: a team whose last starter isn't its season leader
in attempts (the CHANGE flag) is a no-pick until the news names the starter. A
team whose last starter also leads it in attempts keeps its pick (East Carolina,
Colorado State and Old Dominion here).

**Catch-up, Thursday 2026-10-15 morning.** The owner ran out of usage this week,
so the Tuesday run and Wednesday's check didn't happen. Tuesday's and Wednesday's
games were graded late, and the QB check for Thursday and Friday was done now.

Results (both models, graded files `*_2026-10-13_graded.csv` and
`*_2026-10-14_graded.csv`): **engine 2-0, framework 2-0**.
- Tue: Jacksonville State 27, Florida International 24. Both right.
- Wed: Missouri State 24, Kennesaw State 21. Both right, but Missouri State
  started Henry Belin, who had replaced Skyler Locklear during its Oct 8 game.
  The Wednesday QB check that would have looked at this was missed, so the pick
  stood as logged; noted here rather than changed after the result.
- No picks: Middle Tennessee 33, Delaware 30 (Delaware started Tyler Bell);
  Western Kentucky 16, Sam Houston 3 (Brock Glenn started).

QB check for the rest of the week (news through Thursday morning):
- East Carolina at UAB: Emory Williams (named starter since Sep 26) and Ryder
  Burton, no injury news. Picks stand.
- Georgia Southern at Old Dominion: Max Johnson and Quinn Henicle (back from his
  Week 4 injury, started the last two), no injury news. Picks stand.
- Colorado State at Texas State: K'saan Farrar expected to start (ESPN's Pete
  Thamel, Oct 13), his third straight start with Hauss Hejny (hamstring) still
  out; Brad Jackson for Texas State. Picks stand under the rule above (Farrar
  is the last starter and leads in attempts), the same call as Sunday night.
- Memphis at Tulane, App State at Coastal Carolina: Marcus Stokes, Kadin Semonza,
  Malachi Singleton and Deuce Bailey, no injury news. Picks stand.
- Washington at Purdue: still no pick. Reason updated in both files: Demond
  Williams Jr. hurt in last game, unlikely to play (coach Jedd Fisch, Oct 12);
  Elijah Brown expected to start.

**Thursday 2026-10-15 graded** (Thursday night, 9 PM Phoenix, at the owner's
request; graded files `cfb_2026-10-15_graded.csv` and
`prompt_cfb_2026-10-15_graded.csv`): **engine 2-1, framework 2-1**. Report:
`report_2026-10-15_cfb-graded.pdf` (made by `make_2026-10-15_cfb_report.py`).
The Friday check-in doesn't need to grade Thursday again.
- Georgia Southern 23, Old Dominion 15. Both right (engine 75%, framework 85%).
- Texas State 66, Colorado State 27. Both right (engine 83%, framework 70%).
- UAB 30, East Carolina 17 (overtime). Both wrong (engine East Carolina 59%,
  framework 77%).
- QBs (ESPN play-by-play): every expected starter started (Emory Williams, Ryder
  Burton, Max Johnson, Quinn Henicle, K'saan Farrar, Brad Jackson). Two were
  replaced during the game: Turner Helton took over for Georgia Southern in the
  2nd quarter (30 of its 41 passes) and Ryan Huff played the 2nd half for Old
  Dominion (14 of its 24). Both teams' next QB checks need to settle who starts.

Midweek so far (Tue-Thu): **engine 4-1, framework 4-1**; they haven't split on a
graded game yet. Live record since the first logged picks: engine 15-9 since
2026-10-10 (70%+ picks 8-1, 60-70% 4-5, under 60% 3-3); framework 4-1 since
2026-10-13 (70%+ 1-1, 60-70% 1-0, under 60% 2-0).

**Friday 2026-10-16 QB check (Friday lock, 1:45 PM Pacific): all three games are
now no picks (both models, `set_nopick.py`).**
- Memphis at Tulane (was engine and framework Memphis): QB change, Trace
  Johnson to start per sources (Fox 8 New Orleans, Oct 16), not confirmed by
  Tulane; Kadin Semonza started the last 4 and coach Will Hall called the job
  open (Oct 13). Memphis's Marcus Stokes has no injury news.
- App State at Coastal Carolina (was engine Coastal Carolina, framework App
  State): Malachi Singleton (ankle) is a game-time decision (questionable since
  Oct 13, hurt vs Old Dominion); Henry Hasselbeck starts if he can't. Thursday's
  check missed the Oct 13 questionable note. Deuce Bailey has no injury news.
- Washington at Purdue (already a no pick): Demond Williams Jr. (rib) out;
  Elijah Brown starts (ESPN sources, CBS, Oct 16). Ryan Browne isn't on Purdue's
  availability report.

**Re-checked at the owner's request, 3:50 PM Phoenix: no change, all three stay
no picks.** PDF: `report_2026-10-16_cfb-friday.pdf`.
- Tulane: still sources only (Fox 8, 9:01 AM CDT), no word from Tulane. Trace
  Johnson has 5 pass attempts this season (in relief vs Southern Miss, Sep 26,
  ESPN box scores), so even a confirmed start is a first start with very little
  playing time (METHOD.md section 6). Reason updated in both files to say so.
- App State: Singleton still a game-time decision (RotoWire, Oct 16).
- Washington: nothing newer than Williams Jr. out.
- Both models were re-run into a scratch folder without the App State no-pick;
  that re-run gets merged only if Singleton is confirmed before kickoff.
- 4:40 PM Phoenix, 20 minutes before kickoff: Singleton still a game-time
  decision (RotoWire, Oct 16) and no starter named, so the re-run wasn't merged.
  All three Friday games stay no picks.

## College football Saturday 2026-10-17 (engine and framework)

Run Friday 2026-10-16 afternoon at the owner's request (approved Thursday),
instead of waiting for Saturday's 6:40 AM check-in. Engine file
`cfb_2026-10-17_picks.csv` (official), framework file
`prompt_cfb_2026-10-17_picks.csv`. QB checks use the news through Friday
afternoon; no-picks were applied to both files with `set_nopick.py`. PDF:
`report_2026-10-16_cfb-saturday.pdf`.

**For Saturday's 6:40 AM check-in (D):** this slate is already logged. Re-check
the QBs (above all the no-picks below, several of which may be settled by
morning) and send any re-run through `/tmp/rerun` and `merge_rerun.py` rather
than starting over. Thursday's college games were graded Thursday night (engine
2-1, framework 2-1, in the midweek section); Friday's three games are all no
picks.

52 games: 35 picks in both models, 17 no picks. The models disagree on 7 (in
bold). The engine has 14 picks at 70% or more.

| Game (Phoenix kickoff) | Engine (official) | Framework (score) |
|---|---|---|
| Cincinnati at West Virginia (9:00 AM) | Cincinnati 51% | Cincinnati 56% (33-31) |
| Kansas at Kansas State (9:00 AM) | **Kansas 52%** | **Kansas State 63%** (33-27) |
| Virginia at SMU (9:00 AM) | SMU 75% | SMU 66% (32-25) |
| Ohio State at Indiana (9:00 AM) | Indiana 51% | Indiana 64% (33-27) |
| Northwestern at Michigan State (9:00 AM) | Northwestern 71% | Northwestern 85% (38-21) |
| Florida Atlantic at Army (9:00 AM) | **Army 63%** | **Florida Atlantic 51%** (33-32) |
| Ball State at Bowling Green (9:00 AM) | **Ball State 50%** | **Bowling Green 66%** (29-23) |
| Georgia State at James Madison (9:00 AM) | **James Madison 70%** | **Georgia State 56%** (30-27) |
| Western Michigan at Central Michigan (10:30 AM) | Western Michigan 52% | Western Michigan 59% (28-24) |
| Auburn at Georgia (12:30 PM) | Georgia 92% | Georgia 88% (37-18) |
| Missouri at Ole Miss (12:30 PM) | **Ole Miss 55%** | **Missouri 62%** (30-25) |
| Arizona State at Texas Tech (12:30 PM) | Texas Tech 81% | Texas Tech 61% (28-24) |
| Georgia Tech at Virginia Tech (12:30 PM) | Virginia Tech 83% | Virginia Tech 85% (37-20) |
| North Carolina at Duke (12:30 PM) | **North Carolina 58%** | **Duke 66%** (31-25) |
| Penn State at Michigan (12:30 PM) | Michigan 65% | Michigan 64% (29-24) |
| Northern Illinois at Wyoming (12:30 PM) | Wyoming 56% | Wyoming 70% (32-23) |
| Toledo at Eastern Michigan (12:30 PM) | Toledo 67% | Toledo 75% (32-21) |
| Tulsa at Rice (1:30 PM) | Tulsa 53% | Tulsa 71% (30-21) |
| Troy at Louisiana (2:00 PM) | Troy 51% | Troy 50% (28-27) |
| Washington State at Oregon State (3:00 PM) | Oregon State 91% | Oregon State 90% (37-16) |
| Arkansas at Vanderbilt (4:00 PM) | Vanderbilt 64% | Vanderbilt 69% (31-24) |
| TCU at Baylor (4:00 PM) | Baylor 64% | Baylor 75% (30-19) |
| Florida State at Miami (4:00 PM) | Miami 91% | Miami 92% (44-20) |
| Kent State at South Florida (4:00 PM) | South Florida 86% | South Florida 70% (32-24) |
| Arkansas State at Southern Miss (4:00 PM) | **Arkansas State 53%** | **Southern Miss 53%** (30-29) |
| Kentucky at Oklahoma (4:30 PM) | Oklahoma 65% | Oklahoma 56% (25-23) |
| Notre Dame at BYU (4:30 PM) | Notre Dame 60% | Notre Dame 52% (28-27) |
| Oklahoma State at Houston (4:30 PM) | Houston 81% | Houston 68% (33-26) |
| Wisconsin at UCLA (4:30 PM) | UCLA 71% | UCLA 66% (27-21) |
| Navy at UTSA (5:00 PM) | UTSA 64% | UTSA 67% (33-26) |
| Louisiana Tech at UL Monroe (5:00 PM) | Louisiana Tech 73% | Louisiana Tech 76% (36-25) |
| Ohio at Sacramento State (7:00 PM) | Ohio 63% | Ohio 71% (31-22) |
| Utah at Colorado (7:15 PM) | Utah 78% | Utah 84% (35-18) |
| Fresno State at San Diego State (7:30 PM) | Fresno State 59% | Fresno State 79% (32-19) |
| New Mexico at Hawai'i (7:30 PM) | New Mexico 88% | New Mexico 86% (33-15) |

No pick (both):
- Not enough play-by-play this season for the FCS team: Charleston Southern at
  Clemson, The Citadel at Texas A&M, Elon at Stanford.
- Florida at Texas: Aaron Philo (shoulder) status in question, limited in
  practice all week; Tramell Jones would make his first start.
- Mississippi State at LSU: Kamario Taylor (foot) questionable, decision not
  announced; Parker Puckett would start.
- Pittsburgh at Boston College: Mason Heintschel (torn ACL) out for the season;
  Holden Geriner makes his 2nd start.
- Rutgers at Maryland: Dylan Lonergan (head injury Oct 3 vs Indiana) status
  unconfirmed after the bye; AJ Surace would start.
- Charlotte at Temple: QB changed last game (Conner Harrell started; Cole
  Gonzales started the first 5); starter vs Temple not announced.
- Massachusetts at Buffalo: William Watson III (ankle) questionable, missed last
  game; Aedan McCarthy started it.
- Alabama at Tennessee: Faizon Brandon (shoulder) questionable; George MacIntyre
  named to start a 2nd straight game while Brandon is hurt.
- UNLV at Air Force: Liam Szarka (leg) out for the season; Kemper Hodges has 1
  start.
- Akron at Miami (OH): David McComb (upper body) out for the season (MAC
  availability report); Caleb Heavner has 2 starts.
- Nevada at North Dakota State: Carter Jones (undisclosed) questionable (Oct 15).
- Louisville at Syracuse: starter not named; Amari Odom out, Steve Angeli and
  Malachi Nelson questionable (ACC report, Oct 15).
- San José State at UTEP: EJ Colson Jr. (concussion) questionable; Raymond Moore
  III started the last game.
- Wake Forest at California: Jaron-Keawe Sagapolutele (concussion) questionable;
  Jackson Brousseau started the last 2.
- Nebraska at Oregon: Dante Moore (concussion) out again; Dylan Raiola was
  benched vs UCLA and Dan Lanning calls it a competition; starter not named.

How the QB rule was applied: a regular starter who is out or questionable for
any injury means no pick, even when the coach names the replacement (Tennessee,
Pittsburgh, Air Force, Miami (OH)). A coach's choice with the old starter
healthy keeps the pick: Utah at Colorado stands, since Deion Sanders named Isaac
Wilson after benching Julian Lewis at Baylor. Ohio at Sacramento State stands:
Nick Poulos, the opening-day starter, is back from a concussion, started last
week and has no injury news. Army, Rice and Navy (low pass attempts) run option
offenses with the same starters and no injury news. The other flagged teams
still playing a picked game (Ball State, James Madison, Central Michigan, Tulsa,
Vanderbilt, Baylor, Southern Miss, UL Monroe, Louisiana Tech, Sacramento State,
New Mexico) are SPLIT only: the last starter also leads the team in attempts,
and there's no injury news. Vanderbilt's Jared Curtis starts with Blaze
Berlowitz (collarbone) out about a month.

**Saturday 6:40 AM check-in (D), 2026-10-17: QBs re-checked, both models
re-run into `/tmp/rerun` and merged (`merge_rerun.py`).** News through
Saturday morning (Friday-night SEC/Big Ten/ACC/Big 12 availability reports where
found). PDF: `report_2026-10-17_cfb-saturday-run.pdf` (midweek graded + today's
picks). Now **33 picks, 19 no picks; the models disagree on 7.**

Midweek graded (Friday's three games graded this morning, all no picks: Tulane
31-17 over Memphis, App State 35-32 at Coastal Carolina, Washington 38-26 at
Purdue). **Midweek Tue-Fri final: engine 4-1, framework 4-1.**

Changes:
- **Pick back: Rutgers at Maryland** (engine Maryland 78%, framework Maryland
  67%). Greg Schiano: Dylan Lonergan is "full go and he'll be the starter"
  (NJ.com, Oct 13). Lonergan is Rutgers' regular starter (season leader), so the
  pick stands; framework re-run with `--starter "Rutgers=Dylan Lonergan"`. The
  Friday Big Ten availability report itself wasn't found.
- **New no pick: Wisconsin at UCLA** (was UCLA in both): Nico Iamaleava
  (season-ending injury, Oct 12) out; Ty Dieffenbach makes his first start
  (3 of 6 passing in relief vs Oregon). Friday's check missed this.
- **New no pick: Washington State at Oregon State** (was Oregon State in both):
  Caden Pinnick benched; redshirt freshman Owen Eshelman makes his first career
  start (Spokesman-Review, Oct 16) with no plays in this season's play-by-play
  (METHOD.md section 6).
- **New no pick: Fresno State at San Diego State** (was Fresno State in both):
  SDSU starter not named; Jayden Denegal benched Oct 10, coach Sean Lewis says
  "everything's on the table" (East Village Times, Oct 17).
- Small number moves from the re-run's fresh data: engine Ball State at Bowling
  Green now Bowling Green 51% (was Ball State 50%), so the models now agree;
  framework Troy at Louisiana now Louisiana 51% (was Troy 50%), now a split.
- Reasons updated (still no picks): Florida (Philo questionable on Friday
  night's SEC report, game-time decision), Mississippi State (Taylor
  downgraded to doubtful), Massachusetts (Watson ruled out, McCarthy also out,
  Logan Inagawa first career start), Alabama at Tennessee (Brandon off the
  report but MacIntyre starts per ESPN sources, not confirmed by Heupel),
  Louisville at Syracuse (Angeli, Achilles, not starting; Nelson starts),
  Charlotte (still not announced), Nevada and San José State at UTEP
  (questionable, no update), Wake Forest at California (Sagapolutele probable,
  not confirmed), Nebraska at Oregon (Moore out, starter not named).
- Every other picked team: no QB injury or change news found (checks at
  Friday's/Thursday's availability reports or game previews; the MAC, Sun Belt,
  C-USA, Mountain West and independents don't post league reports).
- For check-in E: Wake Forest at California (Sagapolutele probable), Charlotte,
  Nevada, UTEP, SDSU and Oregon starters could settle before kickoff.

Splits (engine official vs framework): Kansas at Kansas State (Kansas 51% /
Kansas State 64%), Florida Atlantic at Army (Army 63% / FAU 52%), Georgia State
at James Madison (JMU 70% / Georgia State 55%), Missouri at Ole Miss (Ole Miss
54% / Missouri 62%), North Carolina at Duke (UNC 57% / Duke 66%), Troy at
Louisiana (Troy 52% / Louisiana 51%), Arkansas State at Southern Miss (Arkansas
State 52% / Southern Miss 53%).

**Saturday 11:50 AM check-in (E), 2026-10-17: QB news for the 35 games from
12:30 PM Phoenix on.** No pick changed: still **33 picks, 19 no picks** (both
models carry the same no-picks). Two reasons updated with `set_nopick.py`:
- Alabama at Tennessee (still no pick): Faizon Brandon is off the SEC report
  and "ready to go," but he first threw in practice Tuesday since the shoulder
  injury, and Heupel said last week he was there "for emergency use only";
  George MacIntyre starts ("this is George's football game," Heupel, Knox
  News, Oct 17). The regular starter isn't back as the starter for an injury
  reason, so it stays a no pick under the rule. (A re-run without the no-pick
  was made in `/tmp/rerun` while this was checked; it was not merged.)
- Nebraska at Oregon (still no pick): Dante Moore (concussion) out; Brock
  Thomas expected to start (Pete Thamel, College GameDay, Oct 17), not
  announced by Oregon.
- Still unsettled at this check (no picks stand): Nevada (Carter Jones
  questionable, "warmups will be more telling," Rotowire Oct 17), UTEP (EJ
  Colson Jr. questionable, no update), California (Sagapolutele, no
  confirmation found), San Diego State (no starter named).
- Picked games checked with no QB news: final or game-day reports for Penn
  State-Michigan, Missouri-Ole Miss (Austin Simmons cleared), North
  Carolina-Duke, Georgia Tech-Virginia Tech, Arizona State-Texas Tech,
  Florida State-Miami, Kentucky-Oklahoma; previews and news for the rest (the
  MAC, Sun Belt, C-USA, Mountain West and independents post no league
  reports).

**Saturday 2026-10-17 graded, Saturday night 8:30 PM Pacific (at the owner's
request; 29 of 33 picks final, 4 still playing).** Graded files
`cfb_2026-10-17_graded.csv` and `prompt_cfb_2026-10-17_graded.csv`; PDF
`report_2026-10-17_cfb-graded.pdf`. **Engine (official) 18-11, framework 15-14.**
- By win chance: engine 70%+ 8-2, 60-70% 4-3, under 60% 6-6; framework 70%+
  8-2, 60-70% 5-6, under 60% 2-6.
- The 7 splits: engine 5-2 (Army, James Madison, Ole Miss, North Carolina,
  Arkansas State right; Kansas, Troy wrong).
- Biggest misses (both models): Auburn 27, Georgia 24 (engine Georgia 92%,
  framework 87%); Rutgers 37, Maryland 30 (engine Maryland 78%).
- Not final at grading: Navy at UTSA, Ohio at Sacramento State, Utah at Colorado,
  New Mexico at Hawai'i. Sunday's check (F) re-runs `grade_picks.py` to finish
  them.

**Saturday 2026-10-17 final, Sunday check-in (F), 2026-10-18 8:45 AM Pacific.**
All 33 picks final; the 4 late games went right for both models (UTSA 38-34
over Navy, Ohio 48-7 at Sacramento State, Utah 27-24 at Colorado, New Mexico
21-10 at Hawai'i). **Final: engine (official) 22-11, framework 19-14.**
- By win chance: engine 70%+ 10-2, 60-70% 6-3, under 60% 6-6; framework 70%+
  11-2, 60-70% 6-6, under 60% 2-6.
- Off the record (no-pick games, never in either record; `nopick_leans.py`
  running total through 10-17): college engine 10-11, college framework 12-9.

**Proposal backtest, returning starter (2026-10-17, owner's request; nothing
changed in the engine).** `results/proposals/returning_starter_backtest.py`,
output `returning_starter_backtest.txt` and `_games.csv`. Question: when a
team's regular QB plays, does it help to stop its backup's earlier games from
dragging its offense rating down? Graded on the games the engine would actually
pick (both regular starters playing), 2023-2025 weeks 4-15 and 2026 weeks 4-7,
1,207 games, each week fit only on earlier plays:
- Locked engine 843-364 (69.8%), Brier 0.194. Dropping backup games' offensive
  plays: 838-369 (69.4%). A league-wide backup-QB term in the fit: 839-368
  (69.5%).
- On the 642 games where a team's backup had started earlier: engine 70.2%,
  drop 70.1%, term 69.8%. Backups do play worse (about -0.08 EPA per play), but
  correcting for it picks no more winners: the 70% prior and opponent adjustment
  already absorb most of it.
- Saturday 10-17: engine 20-12 on these games, drop 18-14, term 20-12. Rutgers at
  Maryland stays Maryland under both (77% engine, 75% drop, 77% term).
Recommendation: no change to the locked method.

## College football midweek, 2026-10-20 to 10-23 (Tuesday run, 2026-10-20)

ESPN became reachable from the session at about 3:02 PM Phoenix (the owner
allowed it in the account's network settings), so both college models ran.
Engine file `cfb_2026-10-20_picks.csv`, framework file
`prompt_cfb_2026-10-20_picks.csv` (Wednesday to Friday follow below). No-picks
applied to both with `set_nopick.py`.

**Tuesday 10-20 (logged before the 4:00 PM kickoffs):**

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Middle Tennessee at Florida International (4:00 PM) | FIU 78% | FIU 69% (29-22) |

No pick (both):
- Missouri State at Delaware: Delaware's starter unconfirmed: Nick Minicucci
  (season leader) is sidelined and true freshman Tyler Bell, who made his first
  start Oct 13, isn't confirmed for Tuesday (CBS, Oct 20). Missouri State also
  changed QBs last game (Henry Belin IV started Oct 14; Skyler Locklear started
  the first 5).
- South Alabama at Marshall: Marshall's starter unconfirmed: Zion Turner replaced
  Carlos Del Rio-Wilson (started every game) in the last game and Marshall is
  considering a change (WV MetroNews, Oct 20).

QB check: FIU's JJ Kohl and Middle Tennessee's Roman Gagliano have started every
game, with no injury news. South Alabama's Jared Hollins (LOW ATTEMPTS: 10 passes
in his last game) has no injury news; that game is a no-pick for Marshall anyway.

**Wednesday to Friday, 10-21 to 10-23** (engine `cfb_2026-10-21_picks.csv`
through `cfb_2026-10-23_picks.csv`, framework `prompt_cfb_2026-10-21_picks.csv`
through `prompt_cfb_2026-10-23_picks.csv`; logged Tuesday about 3:15 PM Phoenix).
Splits in bold.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| New Mexico State at Sam Houston (Wed 5:00 PM) | **Sam Houston 63%** | **New Mexico State 54%** (23-22) |
| Liberty at Kennesaw State (Thu 4:00 PM) | Liberty 71% | Liberty 68% (31-23) |
| East Carolina at Memphis (Thu 4:30 PM) | Memphis 73% | Memphis 51% (27-26) |
| Duke at Virginia (Fri 4:00 PM) | **Virginia 61%** | **Duke 57%** (30-27) |
| Army at Tulsa (Fri 5:30 PM) | Tulsa 58% | Tulsa 60% (33-29) |
| NC State at Stanford (Fri 7:30 PM) | NC State 57% | NC State 63% (34-28) |

No pick (both):
- James Madison at App State (Thu): Malachi Singleton (ankle) questionable for
  Thursday (Rotowire, Oct 19): hurt again in the Oct 17 win over Coastal
  Carolina, where Henry Hasselbeck played the 2nd half.
- Massachusetts at UConn (Fri): William "Pop" Watson III (ankle) a game-time
  decision: missed the last 2 games, practiced Monday, status to be decided
  Friday afternoon and in pregame warmups (Minuteman Command, Oct 19); Logan
  Inagawa made his first career start Oct 17.
- Air Force at Wyoming (Fri): Liam Szarka (leg) out for the season (KRDO, Oct 5);
  sophomore Evan Medders has started in his place since Oct 10.

Midweek totals: 7 picks in both models, 5 no-picks; they split on 2 (Sam Houston
/ New Mexico State, Virginia / Duke).

QB check (flags from the engine's QB report, news through Tuesday afternoon):
- New Mexico State (CHANGE SPLIT): Trey Hedden was pulled for performance, not
  injury, in the Sep 26 loss to New Mexico, Tony Sanchez opened the job (KFOX,
  Sep 28), and Adam Damante has started the 3 games since. That's a coach's
  choice with no injury news, so the pick stands.
- Liberty (LOW ATTEMPTS, 14 passes): Deshawn Purdie is the named starter; Ethan
  Vasko takes the short-yardage snaps (Liberty Champion, Oct 11). No injury
  news, so the pick stands.
- East Carolina (SPLIT): Emory Williams has started the last 3 and leads in
  attempts; no injury news (AP preview, Oct 18). James Madison (SPLIT): Camden
  Coleman has started 6 straight. Tulsa (SPLIT): Baylor Hayes is back from his
  September knee injury and has started the last 3. Army (LOW ATTEMPTS): option
  offense, Cale Hellums has started every game.
- No injury news found for Landyn Locke (Sam Houston), Rickie Collins (Kennesaw
  State), Marcus Stokes (Memphis), Beau Pribula (Virginia, listed starter Oct
  20), Walker Eget (Duke), CJ Bailey (NC State) or Davis Warren (Stanford).
- To recheck before kickoff: Singleton (App State, Thursday) and Watson (UMass,
  Friday warmups). A pick comes back only by re-running both models without the
  no-pick (into `/tmp/rerun`, then `merge_rerun.py`).

**Midweek graded Saturday 2026-10-24 (with the Saturday run).** No midweek
check-in was logged, so the no-picks above stood as logged. All 7 picks final;
graded files `cfb_2026-10-20_graded.csv` through `cfb_2026-10-23_graded.csv`
and the matching `prompt_cfb_*_graded.csv`. **Engine (official) 2-5, framework
4-3.**
- By win chance: engine 70%+ 2-1 (Liberty and Memphis right, FIU wrong), 60-70%
  0-2, under 60% 0-2; framework 60-70% 1-2, under 60% 3-1.
- Both splits went to the framework: New Mexico State won 30-24 at Sam Houston,
  Duke won 19-16 at Virginia.
- Missed by both: Middle Tennessee 26-23 at FIU (engine 78%), Army 38-35 at Tulsa,
  Stanford 31-28 over NC State.
- Off the record (no-pick games): engine 3-2, framework 1-4. Running total
  (`nopick_leans.py`): college engine 13-13, college framework 13-13.

## College football Saturday 2026-10-24 (engine and framework)

Saturday college run (check-in D), started about 4:10 AM Phoenix at the owner's
request. The engine ran first into `results/` (all 44 FBS games, none started),
then the QB check; the engine was re-run with the no-picks into `/tmp/rerun` and
merged (`merge_rerun.py`, all 44 refreshed), and the framework's first run went
straight into `results/` with the same no-picks. Files `cfb_2026-10-24_picks.csv`
(official) and `prompt_cfb_2026-10-24_picks.csv`. Engine: 2025 backtest weeks 4-8
70%+ 102-22, 60-70% 25-24, under 60% 31-26; 2026 so far out of sample 134-67.
Framework: 2022-2025 replay 1525-718 (68.0%); 2026 weeks 4-7 129-72. PDF:
`report_2026-10-24_cfb-saturday-nfl-sunday.pdf`.

44 games: **28 picks in both models, 16 no picks.** The models disagree on 4 (in
bold). The engine has 14 picks at 70% or more.

| Game (Phoenix kickoff) | Engine (official) | Framework (score) |
|---|---|---|
| LSU at Auburn (9:00 AM) | LSU 77% | LSU 83% (33-18) |
| Rice at Florida Atlantic (9:00 AM) | Florida Atlantic 67% | Florida Atlantic 79% (36-22) |
| Rutgers at Northwestern (9:00 AM) | Northwestern 88% | Northwestern 79% (36-23) |
| Texas Tech at Cincinnati (9:00 AM) | Texas Tech 66% | Texas Tech 51% (31-30) |
| West Virginia at TCU (9:00 AM) | TCU 85% | TCU 60% (31-27) |
| Western Michigan at Toledo (9:00 AM) | Toledo 73% | Toledo 76% (32-21) |
| Akron at Kent State (10:00 AM) | Kent State 64% | Kent State 67% (28-21) |
| Baylor at Kansas (10:00 AM) | **Kansas 64%** | **Baylor 55%** (27-25) |
| BYU at UCF (12:30 PM) | BYU 80% | BYU 80% (32-19) |
| Boston College at Georgia Tech (12:30 PM) | Georgia Tech 67% | Georgia Tech 52% (28-27) |
| Bowling Green at Buffalo (12:30 PM) | **Buffalo 62%** | **Bowling Green 52%** (24-23) |
| Iowa at Minnesota (12:30 PM) | Iowa 71% | Iowa 65% (30-24) |
| North Texas at Navy (12:30 PM) | **Navy 57%** | **North Texas 63%** (35-29) |
| Sacramento State at Ball State (12:30 PM) | Ball State 77% | Ball State 75% (32-21) |
| Texas A&M at Alabama (12:30 PM) | Alabama 85% | Alabama 77% (33-21) |
| Eastern Michigan at Ohio (1:00 PM) | Ohio 83% | Ohio 71% (33-24) |
| Louisiana at Southern Miss (2:00 PM) | Louisiana 55% | Louisiana 58% (28-25) |
| Boise State at Washington State (3:00 PM) | Boise State 70% | Boise State 80% (35-21) |
| Colorado at Oklahoma State (4:00 PM) | Oklahoma State 67% | Oklahoma State 63% (29-24) |
| Georgia State at Arkansas State (4:00 PM) | Georgia State 58% | Georgia State 77% (36-24) |
| Virginia Tech at Clemson (4:00 PM) | Virginia Tech 58% | Virginia Tech 83% (32-17) |
| Iowa State at Arizona (4:30 PM) | Arizona 81% | Arizona 78% (35-22) |
| Ole Miss at Texas (4:30 PM) | **Texas 64%** | **Ole Miss 52%** (27-26) |
| USC at Wisconsin (4:30 PM) | Wisconsin 63% | Wisconsin 51% (29-28) |
| Utah State at Texas State (4:30 PM) | Texas State 76% | Texas State 77% (33-21) |
| Vanderbilt at Kentucky (4:30 PM) | Kentucky 81% | Kentucky 67% (32-25) |
| North Dakota State at New Mexico (7:00 PM) | New Mexico 71% | New Mexico 65% (25-19) |
| Houston at Utah (7:15 PM) | Utah 73% | Utah 66% (35-28) |

No pick (both):
- Regular starter out: Pittsburgh at Miami (Mason Heintschel, torn ACL, out for
  the season; Holden Geriner expected to start), Miami (OH) at Central Michigan
  (David McComb out for the season), Oregon at Illinois (Dante Moore,
  concussion, out a 3rd straight game; Illinois' Katin Houser, broken hand, out),
  Michigan State at UCLA (Nico Iamaleava out for the season; Michigan State's
  Alessio Milivojevic questionable), Old Dominion at Louisiana Tech (Quinn
  Henicle out on the Sun Belt report).
- Starter questionable or doubtful: Oklahoma at Mississippi State (Kamario
  Taylor, toe, questionable), Hawai'i at Northern Illinois (Taron Dickens
  questionable), Kansas State at Arizona State (Avery Johnson doubtful on the Big
  12 report), UL Monroe at Troy (Goose Crowder, shoulder, questionable), San José
  State at Nevada (Carter Jones and AJ Bianco both questionable), San Diego State
  at Colorado State (Jayden Denegal, lower leg, questionable, no starter named),
  Syracuse at North Carolina (Steve Angeli, Achilles, questionable Oct 21;
  expected back as the starter but not confirmed; Amari Odom and Malachi Nelson
  out).
- Starter not named: Indiana at Michigan (Kyle Whittingham won't say; Bryce
  Underwood benched, Tommy Carr would make his first career start), California at
  SMU (Jaron-Keawe Sagapolutele expected back from a concussion, Tosh Lupoi hasn't
  named a starter), Tennessee at South Carolina (Josh Heupel declined to name one;
  CBS reports George MacIntyre while Faizon Brandon returns from a shoulder
  injury), UTSA at Tulane (QB changed last game, Trace Johnson for Kadin Semonza;
  Johnson expected again, no announcement or reason).
- The full reasons, with sources and dates, are in both picks files and the PDF.

How the QB rule was applied (news through Saturday about 4:30 AM Phoenix:
Rotowire's QB notes from the conference availability reports Oct 21-23, team and
local reports):
- Coach's choice with the old starter healthy keeps the pick: Iowa (Kirk Ferentz
  named Jeremy Hecklinski, who won at Washington, over a now-healthy Hank Brown,
  Oct 20), Washington State (Owen Eshelman named the starter after Caden Pinnick
  was benched; now his 2nd start, so no longer a first start), Colorado (Isaac
  Wilson; no change news since Deion Sanders named him over Julian Lewis), Texas
  (Steve Sarkisian sticking with Arch Manning, AP).
- SPLIT teams whose last starter also leads in attempts keep their picks, as on
  10-17: Clemson (Tait Reynolds starts; Christopher Vizzina, elbow, is the backup,
  SI Oct 20), UCF (Keyone Jenkins' 5th straight start; Alonza Barnett III,
  hamstring, questionable), Southern Miss (Landry Lyddy; Ethan Hampton, hand,
  out), Akron (Brayden Roggow; Cibastian Broughton, knee, questionable), Buffalo
  (Jason Wright; Elijah Holmes out for the season), Rutgers, Baylor, Ball State,
  Sacramento State, Vanderbilt, Utah State: no injury news.
- LOW ATTEMPTS: Rice and Navy run option offenses with the same starters; Western
  Michigan's Broc Lowry threw 8 times in a 21-14 win, Texas A&M's Marcel Reed 13
  in a blowout of The Citadel, Ohio's Nick Poulos 14 in a 48-7 win; New Mexico's
  Toa Fa'avae is "our guy moving forward" (Jason Eck). No injury news for any.
- Every other picked team: no QB injury or change news found.

Splits (engine official vs framework): Baylor at Kansas (Kansas 64% / Baylor
55%), Bowling Green at Buffalo (Buffalo 62% / Bowling Green 52%), North Texas at
Navy (Navy 57% / North Texas 63%), Ole Miss at Texas (Texas 64% / Ole Miss 52%).

**For the Saturday afternoon check (E):** Mississippi State's Taylor (the SEC's
final report at 11 AM Phoenix), Syracuse's Angeli, Troy's Crowder, Northern
Illinois' Dickens, Nevada's and San Diego State's starters and Tulane's could
all settle before kickoff; a pick comes back only by re-running both models
without that no-pick (into `/tmp/rerun`, then `merge_rerun.py`). The 9 AM games
(California, Michigan) start before that check.

**Troy pick not logged in time (Saturday ~9:33 AM Phoenix).** Goose Crowder was
cleared on the Sun Belt availability report ("will play," Rotowire, Oct 24), and
both models were re-run with Troy's no-pick removed before the 1:00 PM kickoff
(engine merged locally, framework re-run into `/tmp/rerun`), but the session
stopped before anything was committed or pushed, and the framework file was
never updated. Under the log-before-kickoff rule, Troy stays an official no-pick
in both files as pushed. It lost (UL Monroe 21, Troy 14; engine 81%, framework
74%), so counting it would make Saturday engine 20-9 and framework 18-11. It is
in the off-the-record count below. Old Dominion stays a no-pick (Ryan Huff was
also ruled out Saturday).

**Saturday 2026-10-24 graded, Sunday 2026-10-25 about 2:45 AM Phoenix (owner's
request).** All 44 games final. Graded files `cfb_2026-10-24_graded.csv` and
`prompt_cfb_2026-10-24_graded.csv`; PDF
`report_2026-10-25_cfb-graded-nfl-weekend.pdf`. **Engine (official) 20-8,
framework 18-10.**
- By win chance: engine 70%+ 11-3, 60-70% 8-2, under 60% 1-3; framework 70%+
  11-2, 60-70% 6-2, under 60% 1-6.
- The 4 splits: engine 3-1 (Kansas 25-24 over Baylor, Buffalo 31-24 over
  Bowling Green, Texas 34-27 over Ole Miss right; Navy wrong, North Texas won
  49-39).
- Biggest misses: West Virginia 24-20 at TCU (engine TCU 85%), UCF 39-31 over
  BYU (engine 80%), Minnesota 13-10 over Iowa (engine 71%).
- Off the record (no-pick games): engine 9-7, framework 10-6. Running total
  (`nopick_leans.py`): college engine 22-20, college framework 23-19.

## College football midweek, 2026-10-27 to 10-30 (Tuesday run, 2026-10-27)

Both models' first runs, straight into `results/`, about 7:30 AM Pacific (before
Tuesday's 4:00 PM kickoffs). Engine `cfb_2026-10-27_picks.csv` through
`cfb_2026-10-30_picks.csv`, framework `prompt_cfb_2026-10-27_picks.csv` through
`prompt_cfb_2026-10-30_picks.csv`. No no-picks. Splits in bold.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Delaware at Western Kentucky (Tue 4:00 PM) | **Western Kentucky 55%** | **Delaware 60%** (29-26) |
| Sam Houston at Missouri State (Tue 5:00 PM) | Missouri State 54% | Missouri State 57% (27-24) |
| Kennesaw State at Middle Tennessee (Wed 4:00 PM) | **Kennesaw State 50%** | **Middle Tennessee 66%** (33-26) |
| Jacksonville State at New Mexico State (Wed 5:00 PM) | New Mexico State 52% | New Mexico State 56% (27-25) |
| Florida Atlantic at North Texas (Thu 4:30 PM) | North Texas 88% | North Texas 70% (38-30) |
| Troy at James Madison (Thu 4:30 PM) | James Madison 84% | James Madison 77% (32-20) |
| Tulane at Charlotte (Fri 4:00 PM) | Tulane 67% | Tulane 62% (30-25) |
| Baylor at UCF (Fri 4:30 PM) | **UCF 63%** | **Baylor 50%** (25-24) |
| Kent State at Sacramento State (Fri 7:30 PM) | **Sacramento State 52%** | **Kent State 69%** (28-20) |

The models agree on 5 of 9. Engine 70%+: North Texas, James Madison.

QB check (flags from the engine's QB report, news through Tuesday morning):
- Western Kentucky (SPLIT): the coach benched Rodney Tisdale Jr. for Brock
  Glenn, who started the last 2 wins and leads in attempts (Yahoo,
  Oct 27; "Brock Glenn is likely to start", The Towel Rack, Oct 27). Coach's
  choice, no injury: pick stands.
- Delaware (SPLIT): Nick Minicucci back from his leg injury for a 2nd straight
  start (Yahoo and The Towel Rack, Oct 27).
- Missouri State (SPLIT): Henry Belin IV replaced Skyler Locklear as the starter
  (March2ThePod preview, Oct 26); no injury news.
- New Mexico State (CHANGE SPLIT): Adam Damante, 4 straight starts since Trey
  Hedden was pulled for performance (as on 10-20); no injury news.
- James Madison (SPLIT): Camden Coleman, 7 straight starts. Troy (LOW ATTEMPTS):
  Goose Crowder (shoulder) probable on the Sun Belt availability report
  (RotoWire, Oct 26); he played last game.
- Tulane (CHANGE SPLIT): Trace Johnson has started the last 2 in place of Kadin
  Semonza, a coach's choice ("the quarterback we think gives us the best chance
  to win", Will Hall); no injury; Hall backed him after the UTSA loss ("I
  thought Trace played tough", Oct 25). Pick stands.
- Charlotte (CHANGE SPLIT): Conner Harrell has started the last 2 after Cole
  Gonzales was benched (RotoWire, Oct 12: "appears set to stay under center");
  no injury. Pick stands; the Friday lock re-checks.
- UCF (SPLIT): Scott Frost confirmed Keyone Jenkins starts ("Keyone's going to
  start again"); evaluated after the BYU game and cleared ("He's fine. The
  trainers cleared him", 247Sports/On3, Oct 26). Baylor (SPLIT): DJ Lagway, 4
  straight starts, no injury news (interim coach Joe Klanderman after Dave
  Aranda's firing).
- No injury news found for Landyn Locke (Sam Houston), Rickie Collins (Kennesaw
  State), Roman Gagliano (Middle Tennessee), Caden Creel (Jacksonville State),
  Tayven Jackson (North Texas), Caden Veltkamp (Florida Atlantic), Dru DeShields
  (Kent State) or Jackson Sharman (Sacramento State).

**Tuesday 10-27 graded, Wednesday 2026-10-28 about 10:20 AM Phoenix (owner's
request).** Both games final. Graded files `cfb_2026-10-27_graded.csv` and
`prompt_cfb_2026-10-27_graded.csv`. **Engine (official) 1-1, framework 2-0.**
- Missouri State 24-3 over Sam Houston: both right (engine 54%, framework 57%).
- Delaware 35-21 at Western Kentucky: the split went to the framework (engine
  Western Kentucky 55%, framework Delaware 60%).
- Sam Houston's Landyn Locke was ruled out Tuesday (Rotowire, Oct 27) after the
  picks were logged; DJ Bailey started. No check-in runs Tuesday afternoon, so
  the pick stood as logged and counts in both records (log-before-kickoff rule).
- Wednesday 10-28 QB recheck (news through about 10:30 AM Phoenix): Rotowire's
  college injury feed (Oct 27) and searches on Wednesday's four starters showed
  no new injury or change news for the Wednesday to Friday starters above, so the
  picks stand as logged. Rotowire lists UCF's Alonza Barnett questionable for
  Friday; he's the backup (Keyone Jenkins starts). Check-ins B and C recheck
  each day's games.

**Friday 10-30 QB check (Friday lock, about 1:45 PM Pacific).** No change; the
three Friday picks stand as logged.
- Tulane at Charlotte: Trace Johnson starts again for Tulane (first road start;
  Will Hall: "now we're with Trace Johnson", SI, Oct 28; Crescent City Sports and
  DraftKings Network previews, Oct 29-30); no QB injury reported. Conner Harrell
  starts for Charlotte (3rd straight, DraftKings Network, Oct 30).
- Baylor at UCF: DJ Lagway (Baylor) and Keyone Jenkins (UCF) named as the QBs in
  Friday previews (SI, RotoWire, Oct 30); no injury news on either.
- Kent State at Sacramento State: Dru DeShields and Jackson Sharman, every start
  this season for both; no injury news (AP preview).

**Wednesday to Friday 10-28 to 10-30 graded, Saturday run (D), 2026-10-31 about
6:45 AM Pacific.** All 7 games final. Graded files `cfb_2026-10-28_graded.csv`
to `cfb_2026-10-30_graded.csv` and the `prompt_cfb_` versions. **Engine
(official) 4-3, framework 3-4.**
- Kennesaw State 44-28 at Middle Tennessee: the split went to the engine
  (Kennesaw State 50%; framework Middle Tennessee 66%).
- Jacksonville State 24-0 at New Mexico State: both wrong (engine 52%, framework
  56%).
- North Texas 48-41 over Florida Atlantic: both right (88%, 70%).
- Troy 24-21 at James Madison: both wrong (engine 84%, framework 77%).
- Tulane 38-31 at Charlotte: both right (67%, 62%).
- Baylor 41-9 at UCF: the split went to the framework (engine UCF 63%,
  framework Baylor 50%). UCF benched Keyone Jenkins for Alonza Barnett III during
  the game.
- Sacramento State 31-10 over Kent State: the split went to the engine
  (Sacramento State 52%; framework Kent State 69%).
- **Midweek 10-27 to 10-30 total: engine 5-4, framework 5-4.**

## College football Saturday 2026-10-31 (engine and framework)

Owner's request, Wednesday 2026-10-28: an early first run of Saturday's 47-game
slate. Engine first run straight into `results/` (about 10:20 AM Phoenix), then
re-run with the no-picks into a scratch folder and merged with
`merge_rerun.py`; framework first run with the same no-picks and `--starter
"Iowa State=Jaylen Raynor"` straight into `results/`. Files
`cfb_2026-10-31_picks.csv` and `_qbs.csv` (engine),
`prompt_cfb_2026-10-31_picks.csv` (framework). The models use plays through
Tuesday's games; the Saturday run (check-in D) re-runs both with Wednesday to
Friday's games and the latest QB news. Engine: 2025 backtest weeks 4-8, 70%+
102-23; 2026 out of sample 169-88. Framework: replay 1524-719 (67.9%); 2026
weeks 4-8 162-95. Splits in bold.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Arizona at Texas Tech (9:00 AM) | **Texas Tech 53%** | **Arizona 60%** (29-25) |
| Boston College at Duke (9:00 AM) | Duke 60% | Duke 72% (31-22) |
| Bowling Green at Western Michigan (9:00 AM) | Western Michigan 81% | Western Michigan 67% (29-22) |
| California at NC State (9:00 AM) | NC State 70% | NC State 67% (32-25) |
| Notre Dame at Navy (9:00 AM) | Notre Dame 93% | Notre Dame 83% (37-21) |
| SMU at Syracuse (9:00 AM) | SMU 68% | SMU 74% (33-23) |
| UAB at South Florida (9:00 AM) | South Florida 72% | South Florida 77% (32-20) |
| Wisconsin at Iowa (9:00 AM) | Iowa 56% | Iowa 59% (27-24) |
| Auburn at Ole Miss (9:45 AM) | Ole Miss 77% | Ole Miss 75% (33-22) |
| Louisiana Tech at South Alabama (12:00 PM) | Louisiana Tech 79% | Louisiana Tech 64% (33-28) |
| Stanford at Louisville (12:15 PM) | Louisville 94% | Louisville 81% (40-25) |
| Colorado State at Utah State (12:30 PM) | Utah State 67% | Utah State 52% (32-31) |
| Florida International at Liberty (12:30 PM) | Liberty 89% | Liberty 69% (27-20) |
| Kansas at TCU (12:30 PM) | TCU 59% | TCU 57% (27-24) |
| Minnesota at Indiana (12:30 PM) | Indiana 93% | Indiana 85% (34-17) |
| Southern Miss at UL Monroe (12:30 PM) | **UL Monroe 58%** | **Southern Miss 54%** (27-26) |
| Utah at Cincinnati (12:45 PM) | Utah 85% | Utah 67% (33-26) |
| Virginia at Wake Forest (12:45 PM) | Wake Forest 83% | Wake Forest 76% (34-23) |
| Purdue at Penn State (1:15 PM) | Penn State 68% | Penn State 70% (34-26) |
| South Carolina at Oklahoma (1:15 PM) | Oklahoma 72% | Oklahoma 55% (25-24) |
| Clemson at Florida State (4:00 PM) | Florida State 68% | Florida State 61% (29-25) |
| Oklahoma State at Iowa State (4:00 PM) | Oklahoma State 64% | Oklahoma State 66% (33-26) |
| Miami at North Carolina (4:30 PM) | Miami 77% | Miami 81% (35-20) |
| Missouri at Arkansas (4:45 PM) | Missouri 65% | Missouri 76% (31-20) |
| Army at Memphis (5:00 PM) | Memphis 74% | Memphis 73% (37-27) |
| Texas State at Boise State (7:00 PM) | Boise State 74% | Boise State 75% (35-24) |
| Northern Illinois at UNLV (7:30 PM) | UNLV 91% | UNLV 87% (38-19) |
| Oregon State at Fresno State (8:00 PM) | Oregon State 67% | Oregon State 58% (31-28) |

28 picks in both models, 19 no-picks; they agree on 26 of 28. Engine 70%+ (16):
Louisville, Indiana, Notre Dame, UNLV, Liberty, Utah, Wake Forest, Western
Michigan, Louisiana Tech, Ole Miss, Miami, Boise State, Memphis, South Florida,
Oklahoma, NC State.

No pick (both; news through Wednesday about 10:30 AM Phoenix, before the
conference availability reports):
- Regular starter out: Illinois at Maryland (Katin Houser, broken throwing hand,
  out 3-5 more weeks per AP Oct 28; Michael Clayton II starts), Northwestern at
  Oregon (Dante Moore, concussion, out for the season), Nevada at UCLA (UCLA's
  Nico Iamaleava out with a knee injury, Ty Dieffenbach starts; Nevada's starter
  also unknown), Ohio State at USC (Julian Sayin, throwing arm, out; Ryan Day
  planning to be without him through the postseason; Luke Fahey or Tavien St.
  Clair not decided), Mississippi State at Texas (Kamario Taylor out for the
  season, toe surgery), Georgia Tech at Pittsburgh (Mason Heintschel, torn ACL,
  out for the season), Washington State at San Diego State (Jayden Denegal,
  ankle, day-to-day; Sean Lewis says Stone Saunders starts), UConn at Air Force
  (Liam Szarka out for the season, Evan Medders off the depth chart; Josh
  Johnson or Howard Fisher IV not named).
- Starter questionable or day-to-day: Kansas State at Colorado (Avery Johnson
  day-to-day, Collin Klein doesn't know his starter), Arizona State at BYU (Mikey
  Keene "honestly questionable", Jake Fette if not), UTEP at North Dakota State
  (EJ Colson Jr., hand, day-to-day), App State at Georgia Southern (Max Johnson,
  throwing shoulder, questionable after the bye).
- Starter not named: Michigan at Rutgers (Whittingham "to be determined" though
  On3 reports Tommy Carr; Rutgers' Dylan Lonergan also hurt), Marshall at Old
  Dominion (Gibson expects all three QBs to play; Old Dominion's Quinn Henicle
  missed the last game), Coastal Carolina at Georgia State (Ayden Pereira or
  Cameran Brown), Temple at East Carolina (Emory Williams benched for Mitch
  Griffis last game; no report naming the starter), Florida at Georgia (Jon
  Sumrall won't name Aaron Philo or Tramell Jones Jr.), New Mexico at San José
  State (Weaver, Rolovich or McDaniel; unsettled), Washington at Nebraska (Jedd
  Fisch waits until game time; Demond Williams Jr. back from a fractured rib or
  Elijah Brown).
- The full reasons, with sources and dates, are in both picks files and the PDF.

Off the record (no-pick games): engine Maryland, Michigan, Marshall, Georgia
State, Colorado, East Carolina, Air Force, BYU, Georgia, Oregon, North Dakota
State, New Mexico, UCLA, Georgia Southern, Washington State, Pittsburgh, Texas,
Ohio State, Nebraska; the framework leans the same way except Kansas State,
Northwestern and San Diego State.

How the QB rule was applied:
- Coach named the starter, pick stands: Iowa (Kirk Ferentz: "right now, we plan
  to start Hank Brown", the season leader, over Jeremy Hecklinski, Oct 27), Iowa
  State (Jimmy Rogers: "We're going to go with Jaylen" Raynor, benched in the 2nd
  half last game for a fumble; the framework re-run with `--starter`).
- Regular starter back and healthy, pick stands: Colorado State (Hauss Hejny
  returned from his early-season injury last game), Syracuse (Steve Angeli back
  from the Achilles injury, 34 passes last game), California (Jaron-Keawe
  Sagapolutele back from the concussion), Duke (Walker Eget's finger: "nothing
  structurally wrong", he returned in the 2nd half Oct 23).
- SPLIT or LOW ATTEMPTS with the season leader starting and no injury news, pick
  stands: Navy (Jackson Gutierrez, option offense, 6 straight starts), Wisconsin
  (Colton Joseph), South Alabama (Jared Hollins), Louisiana Tech (Blake Baker),
  Utah State (Grady Brosterhous), UL Monroe (Aidan Armenta), Southern Miss
  (Landry Lyddy), Clemson (Tait Reynolds), Army (Cale Hellums, option).
- Every other picked team: no QB injury or change news found (team searches,
  Rotowire's injury feed, Covers' Oct 28 injury list). Georgia's Gunner Stockton
  had a shoulder stinger Oct 17 and returned in that game; Georgia's game is a
  no-pick for Florida anyway.
- Data note: ESPN's box scores for 3 games this season have no passing stats
  (Bethune-Cookman at UCF Sep 3, Missouri at Ole Miss Oct 17, North Dakota State
  at New Mexico Oct 24), so the QB report skips them (Missouri and New Mexico show
  an older "last game"). Their play-by-play is complete, so the ratings include
  them; the play text shows the usual starters (Austin Simmons, Trinidad
  Chambliss, Toa Fa'avae with 14 passes, Nathan Hayes).

**For the next check-ins:** the conference availability reports (Wednesday to
Friday evenings) and Saturday's 2-hour reports can settle Kansas State, Arizona
State, UTEP, Georgia Southern, Florida, Michigan, Georgia State, Washington and
the others. A pick comes back only by re-running both models without that
no-pick (into a scratch folder, then `merge_rerun.py`); the Saturday run
re-runs everything anyway.

**Saturday run (D), 2026-10-31, about 6:45-7:15 AM Pacific: QBs re-checked, both
models re-run with Wednesday to Friday's games and merged.** Engine re-run into
`/tmp/rerun`, merged with `merge_rerun.py` (all 47 games still "pre"); framework
the same, with `--starter "Iowa State=Jaylen Raynor"`. News checked: Friday's
Big Ten/ACC/SEC/Big 12/Sun Belt availability reports as reported by On3,
247Sports, RotoWire and SI's Week 9 QB injury tracker (Oct 31), DraftEdge's
injury list (Oct 30, 9 PM), team previews. Win chances moved by 0-2 points; no
pick flipped.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Arizona at Texas Tech (9:00 AM) | **Texas Tech 52%** | **Arizona 59%** (29-25) |
| Boston College at Duke (9:00 AM) | Duke 59% | Duke 71% (31-22) |
| Bowling Green at Western Michigan (9:00 AM) | Western Michigan 81% | Western Michigan 68% (29-22) |
| California at NC State (9:00 AM) | NC State 71% | NC State 67% (33-26) |
| Notre Dame at Navy (9:00 AM) | Notre Dame 94% | Notre Dame 82% (36-21) |
| SMU at Syracuse (9:00 AM) | SMU 68% | SMU 73% (33-23) |
| UAB at South Florida (9:00 AM) | South Florida 72% | South Florida 76% (32-20) |
| Wisconsin at Iowa (9:00 AM) | Iowa 56% | Iowa 60% (27-23) |
| Auburn at Ole Miss (9:45 AM) | Ole Miss 76% | Ole Miss 75% (33-22) |
| Louisiana Tech at South Alabama (12:00 PM) | Louisiana Tech 79% | Louisiana Tech 65% (33-27) |
| Stanford at Louisville (12:15 PM) | Louisville 95% | Louisville 82% (40-25) |
| Colorado State at Utah State (12:30 PM) | Utah State 68% | Utah State 52% (32-31) |
| Florida International at Liberty (12:30 PM) | Liberty 88% | Liberty 69% (27-20) |
| Minnesota at Indiana (12:30 PM) | Indiana 93% | Indiana 85% (34-17) |
| Southern Miss at UL Monroe (12:30 PM) | **UL Monroe 59%** | **Southern Miss 54%** (27-26) |
| Utah at Cincinnati (12:45 PM) | Utah 85% | Utah 67% (33-26) |
| Virginia at Wake Forest (12:45 PM) | Wake Forest 82% | Wake Forest 76% (34-23) |
| Purdue at Penn State (1:15 PM) | Penn State 69% | Penn State 68% (33-26) |
| South Carolina at Oklahoma (1:15 PM) | Oklahoma 72% | Oklahoma 55% (25-23) |
| Clemson at Florida State (4:00 PM) | Florida State 68% | Florida State 60% (29-25) |
| Oklahoma State at Iowa State (4:00 PM) | Oklahoma State 63% | Oklahoma State 65% (32-26) |
| Miami at North Carolina (4:30 PM) | Miami 77% | Miami 81% (35-20) |
| Missouri at Arkansas (4:45 PM) | Missouri 67% | Missouri 75% (31-20) |
| Army at Memphis (5:00 PM) | Memphis 72% | Memphis 73% (37-27) |
| Texas State at Boise State (7:00 PM) | Boise State 75% | Boise State 76% (35-24) |
| Northern Illinois at UNLV (7:30 PM) | UNLV 91% | UNLV 87% (38-19) |
| Oregon State at Fresno State (8:00 PM) | Oregon State 65% | Oregon State 58% (32-29) |

27 picks in both models, 20 no-picks; they agree on 25 of 27. Engine 70%+ (16):
Louisville, Notre Dame, Indiana, UNLV, Liberty, Utah, Wake Forest, Western
Michigan, Louisiana Tech, Miami, Ole Miss, Boise State, South Florida, Memphis,
Oklahoma, NC State.

Changes since Wednesday:
- **Kansas at TCU: now a no-pick (both models).** Kansas' Isaiah Marshall was
  downgraded from probable to questionable on Thursday's Big 12 report, a
  game-time decision (On3 via RotoWire, Oct 30); Cole Ballard would start. Was
  TCU 59% (engine) / 57% (framework).
- Reasons updated, still no picks: Illinois at Maryland (Houser upgraded to
  questionable, not confirmed), Michigan at Rutgers (Lonergan ruled out on
  Friday's report; Michigan's starter still not confirmed by the team), Marshall
  at Old Dominion (Henicle doubtful, Huff in line; Marshall unnamed), Kansas State
  at Colorado (Avery Johnson ruled out, Knuth doubtful, starter not named),
  Coastal Carolina at Georgia State (Cameran Brown doubtful, Pereira expected),
  Temple at East Carolina (no on-record starter; Temple's Sheppard listed
  questionable), Florida at Georgia (ESPN sources say Philo starts; not
  confirmed by Sumrall), Arizona State at BYU (Keene a game-time decision), UTEP
  at North Dakota State (Colson questionable), New Mexico at San José State (ESPN
  sources say Luke Weaver starts; not announced), Nevada at UCLA, App State at
  Georgia Southern (Max Johnson probable, not confirmed), Washington State at San
  Diego State, Ohio State at USC (Fahey expected to start; Sayin out), Washington
  at Nebraska (Williams probable, no word on role). Unchanged: Air Force,
  Oregon, Texas, Pittsburgh.

How the QB rule was applied to picked teams with news:
- Syracuse (SMU at Syracuse): Steve Angeli was questionable on Wednesday's ACC
  report; on Friday's report his status improved and he's expected to play
  (RotoWire, Oct 30); he isn't on DraftEdge's Oct 30 night list and he played
  last game. Pick stands (same as Troy's Crowder on 10-29). SI's Saturday tracker
  still says questionable (from the earlier report).
- Duke: Walker Eget (finger) carries no designation on the final ACC report (SI,
  Oct 31). Pick stands.
- Indiana: Josh Hoover probable and expected to start (SI tracker; Cignetti
  expects him "to be fine"); he played last game. Pick stands. Minnesota's
  Michael Merdinger (out for the year) is the backup.
- Iowa State: Jaylen Raynor expected to start, Connor Moberly questionable;
  framework uses Raynor.
- Southern Miss: Ethan Hampton (hand) probable but in an emergency role; Landry
  Lyddy starts again (SI, Oct 29). Pick stands.
- Every other picked team: no QB injury or change news found. Check-in E
  (11:50 AM) re-checks the noon-and-later games, including Kansas at TCU,
  Florida at Georgia, San José State and Georgia Southern.

**Saturday afternoon check (E), 2026-10-31, from 11:50 AM Pacific: QB news for
the noon-and-later games.** Both models re-run into `/tmp/rerun` with the
remaining no-picks (framework also `--starter "Iowa State=Jaylen Raynor"
--starter "UTEP=EJ Colson Jr."`) and merged with `merge_rerun.py`.

Changes:
- **UTEP at North Dakota State: pick back (both models).** EJ Colson Jr. (hand),
  UTEP's season starter, is listed to play on the Mountain West availability
  report and set to start (RotoWire, Oct 31). Engine North Dakota State 94%,
  framework North Dakota State 95% (39-10).
- Checked, still no picks: Florida at Georgia (RotoWire, Oct 31: the SEC
  availability report clears Aaron Philo to play; his start still rests on
  sources (ESPN, GatorsOnline, a team source to TV20), no announcement from Jon
  Sumrall or the team), Kansas at TCU (Isaiah Marshall still a game-time
  decision; no game-day update found), Arizona State at BYU (Mikey Keene limited
  in pregame warmups, game-time decision, Jake Fette expected to start;
  RotoWire via 247Sports, Oct 31), Washington at Nebraska (game-time decision,
  CBS Sports), New Mexico at San José State (Luke Weaver's start still only per
  ESPN sources), App State at Georgia Southern (Max Johnson still probable, not
  confirmed), Nevada at UCLA, Ohio State at USC, Washington State at San Diego
  State, Air Force, East Carolina, Oregon, Texas, Pittsburgh.
- Picked teams: no new QB injury or change news found (SI Week 9 tracker,
  RotoWire, team news searches).

**Graded Saturday night, 2026-10-31 about 8:35 PM Phoenix (owner's request), 25 of
28 picks final.** Graded files `cfb_2026-10-31_graded.csv` and
`prompt_cfb_2026-10-31_graded.csv`. **Engine (official) 20-5, framework 20-5**;
Texas State at Boise State, Northern Illinois at UNLV and Oregon State at Fresno
State not final (check-in F finishes the grading).
- Engine 70%+: 14-1 (Oklahoma 72% lost 42-25 to South Carolina); Boise State
  and UNLV pending.
- Missed by both: SMU 27-30 at Syracuse, South Carolina 42-25 at Oklahoma,
  Oklahoma State 49-51 at Iowa State, Clemson 36-24 at Florida State.
- The 2 splits went 1-1: Texas Tech 34-26 over Arizona (engine), Southern Miss
  35-21 at UL Monroe (framework).
- Off the record (19 no-pick games): engine leans 14-5, framework 13-6. Running
  totals (`nopick_leans.py`): college engine 36-25, framework 36-25.
- Midweek plus Saturday (10-27 to 10-31) so far: engine 25-9, framework 25-9.

**Final grade, Sunday check (F), 2026-11-01 about 8:45 AM Pacific: all 28 picks
final.** `grade_picks.py` re-run on both files. **Engine (official) 22-6,
framework 22-6.** The 3 late games: Boise State 46-45 over Texas State (engine
75%: W), UNLV 31-24 over Northern Illinois (engine 91%: W), Fresno State 38-22
over Oregon State (both picked Oregon State: L).
- Engine 70%+: 16-1. Framework 70%+: 13-1 (SMU 73% lost).
- Missed by both: SMU, Oklahoma, Oklahoma State, Florida State, Oregon State.
- Midweek plus Saturday (10-27 to 10-31): engine 27-10, framework 27-10.

## College football midweek, 2026-11-03 to 11-06 (owner's request, Saturday night 2026-10-31)

Owner's request, Saturday 2026-10-31 about 7:20 PM Phoenix: run both engines and
make a PDF of results so far and upcoming picks. Both models' first runs of next
week's midweek games, straight into `results/`: Tuesday to Thursday about 7:25 PM
(engine 2026 out of sample 203-98; framework 2026 weeks 4-9 195-106), Friday
after Washington at Nebraska went final, about 8:30 PM (engine 210-100;
framework 202-108), since Nebraska plays Friday. The models use every game final
when they ran (Tuesday to Thursday: before the 4 PM and later Saturday games
ended); the Tuesday run (check-in A) re-runs all of them through `/tmp/rerun` and
`merge_rerun.py` with complete data and Tuesday's news. Files
`cfb_2026-11-03_picks.csv` to `cfb_2026-11-06_picks.csv` (engine) and the
`prompt_cfb_` versions. They agree on all 7 picks.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Ohio at Akron (Tue 5:00 PM) | Ohio 75% | Ohio 77% (34-22) |
| Ball State at Massachusetts (Wed 5:00 PM) | Massachusetts 57% | Massachusetts 79% (33-20) |
| Toledo at Sacramento State (Wed 5:00 PM) | Toledo 84% | Toledo 89% (34-14) |
| UTSA at Florida Atlantic (Thu 5:30 PM) | UTSA 64% | UTSA 53% (33-32) |
| James Madison at Southern Miss (Thu 6:00 PM) | James Madison 82% | James Madison 70% (30-22) |
| Virginia Tech at SMU (Fri 5:00 PM) | SMU 71% | SMU 59% (30-26) |
| TCU at Arizona (Fri 8:15 PM) | Arizona 67% | Arizona 68% (30-22) |

Engine 70%+: Toledo, James Madison, Ohio, SMU.

**Data gap found:** ESPN's summary for Washington at Nebraska (10-31, final
17-10) had no play-by-play and no player stats when the Friday run downloaded it
(re-checked about 8:35 PM: still none), so neither model's ratings include that
game. It's the only 2026 game in the cache without plays. The engine caches
finished games for good, so a later re-run in the same session must delete
`cfb/cache/summary/401858504.json` first; fresh sessions download it again.

No pick (both):
- Nebraska at Illinois (Fri): ESPN has no play-by-play yet for Nebraska's 10-31
  game vs Washington (box score only), so neither model's ratings include it.
  Katin Houser (Illinois) returned from his hand surgery and started 10-31 (On3).
- South Florida at East Carolina (Fri): South Florida's Michael Van Buren Jr. left
  the 10-31 game vs UAB in the 1st quarter after a hit near the head, status
  unknown; Luke Kromenhoek finished (WUSF, RotoWire, Oct 31). East Carolina's
  starter is also unsettled: Emory Williams (hurt Oct 22) didn't play 10-31
  despite being listed ready on the AAC availability report; Mitch Griffis
  started.
- New Mexico at Nevada (Fri): Nevada's starter not settled: Carter Jones (season
  leader) and AJ Bianco were questionable for 10-31 with no starter named by Jeff
  Choate; Bianco, Luke Duncan and Reeve Slone all threw passes in the 27-0 loss
  at UCLA (ESPN box score). New Mexico's Toa Fa'avae (LOW ATTEMPTS, option-style)
  started again.
- Buffalo at Miami (OH): David McComb out for the season (injured vs UConn in
  Week 4; The Miami Student, Oct 11); Caleb Heavner makes his 5th straight
  start (as on 10-17 and 10-24).
- Central Michigan at Eastern Michigan: Central Michigan's Angel Flores out for
  the season, Jadyn Glasser starts (Mitten Football, Oct 30); Eastern Michigan's
  Noah Kim (undisclosed injury) status for Nov 4 unclear, Brogan McCaughey
  started the last game (Mitten Football, Oct 28).

Off the record: engine Miami (OH) 78%, Eastern Michigan 52%, East Carolina 60%,
Nebraska 79%, New Mexico 70%; framework Miami (OH) 65%, Central Michigan 50%,
East Carolina 58%, Nebraska 78%, New Mexico 72%.

QB check (news through Saturday night; the MAC and Sun Belt availability reports
come out the day before each game):
- Ohio (SPLIT): Nick Poulos, the named starter, back from his early-October
  concussion for 3 straight starts (RotoWire, Oct 25). Akron (SPLIT): Brayden
  Roggow, 6 straight starts, no injury news (Akron Zipped Up, Oct 25).
- Massachusetts (SPLIT): William Watson III back from his ankle injury and
  started Oct 23 at UConn (RotoWire; 38 attempts); no news since. Ball State
  (SPLIT): Keldric Luster, no injury news since Oct 18.
- Sacramento State (SPLIT): Jackson Sharman started again Oct 30. Toledo (John
  Alan Richter), UTSA (Owen McCown), Florida Atlantic (Caden Veltkamp): not
  flagged, no injury news found.
- James Madison (SPLIT): Camden Coleman, 8 straight starts; JC Evans also plays
  in the team's two-quarterback system (Daily News-Record, Oct 30). Southern
  Miss (SPLIT): Landry Lyddy started and threw a TD in the 35-21 win at UL
  Monroe on 10-31 (WLBT); no injury reported.
- Friday's picked teams: SMU (Kevin Jennings), Virginia Tech (Ethan
  Grunkemeyer, idle 10-31), Arizona (Noah Fifita), TCU (Jaden Craig): not
  flagged, every start this season, no injury news found.

PDF: `report_2026-10-31_results-and-picks.pdf`, with a new "Season so far" page
(`make_report.py --season-summary 2026`, owner's request): every graded pick
this season for both sports and models, by week and by win-chance tier next to
the multi-season backtests, plus the off-the-record, closing-line and live-call
tallies. Read-only; nothing in the engines or frameworks changed.

**Tuesday run (check-in A), 2026-11-03, about 8:45 AM Pacific.** Both models
re-run for 11-03 to 11-06 with complete data through the weekend and Tuesday's
news (engine one date at a time, framework all four dates; fresh session, so
the full cache was downloaded) into `/tmp/rerun` and merged with
`merge_rerun.py` (12 games refreshed, none started). Engine 2026 out of sample
211-102; framework 2026 weeks 4-9 200-113.

**Pick back: Nebraska at Illinois** (engine Nebraska 76%, framework Nebraska
76%, 34-23). ESPN now has the play-by-play for Washington at Nebraska (10-31;
23 drives, 187 plays), so both models include it. QBs: Katin Houser started
and finished Illinois' 20-17 win over Maryland after being cleared early from
his hand surgery (CSOM Sports, Nov 2); Anthony Colandrea has started every
Nebraska game, no injury news.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Ohio at Akron (Tue 5:00 PM) | Ohio 76% | Ohio 77% (34-22) |
| Ball State at Massachusetts (Wed 5:00 PM) | Massachusetts 60% | Massachusetts 79% (33-20) |
| Toledo at Sacramento State (Wed 5:00 PM) | Toledo 84% | Toledo 89% (34-14) |
| UTSA at Florida Atlantic (Thu 5:30 PM) | UTSA 66% | UTSA 52% (33-32) |
| James Madison at Southern Miss (Thu 6:00 PM) | James Madison 83% | James Madison 69% (29-21) |
| Virginia Tech at SMU (Fri 5:00 PM) | SMU 72% | SMU 60% (30-26) |
| Nebraska at Illinois (Fri 6:00 PM) | Nebraska 76% | Nebraska 76% (34-23) |
| TCU at Arizona (Fri 8:15 PM) | Arizona 68% | Arizona 68% (30-22) |

The models agree on all 8 picks. Engine 70%+: Toledo, James Madison, Ohio,
Nebraska, SMU.

Still no pick (both; reasons refreshed):
- Buffalo at Miami (OH) (Tue): David McComb out for the season; Caleb Heavner
  makes his 6th straight start.
- Central Michigan at Eastern Michigan (Wed): Noah Kim (undisclosed injury)
  status uncertain, Brogan McCaughey started the last game (CM Life, Nov 2);
  Central Michigan's Angel Flores out for the season, Jadyn Glasser starts.
- South Florida at East Carolina (Fri): Michael Van Buren Jr.'s injury
  (left 10-31 early) undisclosed, availability unknown (Tampa Bay Times via
  Yahoo, Nov 1); East Carolina's starter also unsettled.
- New Mexico at Nevada (Fri): Nevada's starter not named; no announcement found
  since 10-31.

Off the record: engine Miami (OH) 78%, Eastern Michigan 51%, East Carolina 59%,
New Mexico 70%; framework Miami (OH) 66%, Eastern Michigan 51%, East Carolina
58%, New Mexico 72%.

QB check (news through Tuesday morning): no new injury or change news for
Ohio (Nick Poulos), Akron (Brayden Roggow), Massachusetts, Ball State,
Sacramento State, Toledo, UTSA, Florida Atlantic, James Madison, Southern Miss,
SMU, Virginia Tech, TCU or Arizona. The MAC, Sun Belt and Big Ten availability
reports come the day before or the day of each game: check-in B (Wed, Thu) and
C (Fri) check them.

**Midweek check (check-in B), Wednesday 2026-11-04, about 3:50 PM Pacific.**
No pick changed. Reason refreshed in both models (`set_nopick.py`):
- Central Michigan at Eastern Michigan (Wed): Noah Kim (undisclosed injury)
  ruled out (MAC availability report, Nov 4, via RotoWire; Mitten Football
  live blog); Brogan McCaughey starts; Central Michigan's Angel Flores out for
  the season, Jadyn Glasser starts. Still no pick: Eastern Michigan's regular
  starter is out.

Picks stand: Ball State at Massachusetts (Keldric Luster, William Watson III)
and Toledo at Sacramento State (John Alan Richter, Jackson Sharman): no QB
injury or change news found (ESPN preview Nov 1, game previews Nov 4).

**Midweek check (check-in B), Thursday 2026-11-05, about 3:50 PM Pacific.**
- **New no pick: James Madison at Southern Miss** (was James Madison in both,
  engine 83%, framework 69%): Landry Lyddy (last 6 starts) benched; John White
  makes his first start of the season with 2 passes this season (SI, Nov 5;
  RotoWire via PineBelt Sports, Nov 5). First start with very little playing
  time (METHOD.md section 6). Applied to both models with `set_nopick.py`.
  Off the record: engine James Madison 83%, framework James Madison 69%.
- Pick stands: UTSA at Florida Atlantic (Owen McCown, Caden Veltkamp): no QB
  injury or change news found (CBS12 preview Nov 5, game previews Nov 5).
- NFL Thursday, Jaguars at Ravens: still no pick (Lamar Jackson out, IR; Joe
  Fagnano starts; Tyler Huntley out). Inactives not yet posted at check time;
  no news against Trevor Lawrence starting.

**Friday lock (check-in C), 2026-11-06, about 1:50 PM Pacific: Friday's
college QB check.** No pick changed.
- Picks stand: Virginia Tech at SMU (Ethan Grunkemeyer, Kevin Jennings: neither
  on the ACC availability report, Nov 6), Nebraska at Illinois (Anthony
  Colandrea, no injury news; Katin Houser no designation, Huskers Today preview
  Nov 6; final Big Ten report due before kickoff), TCU at Arizona (Jaden Craig,
  Noah Fifita: neither on the injury lists, Nov 6).
- Still no pick, reason refreshed (`set_nopick.py`): South Florida at East
  Carolina: Michael Van Buren Jr. unconfirmed, no official word as of midday
  Friday, AAC availability report pending, Luke Kromenhoek the likely
  alternative (Heavy, Nov 6); East Carolina's starter also unsettled.
- Still no pick: New Mexico at Nevada: no Nevada starter named in any news found
  through Friday.

**Friday lock, second session (same check-in, about 2:30 PM Pacific).** A
duplicate run of check-in C reached the same picks and no-picks independently
(NFL: Rams pick back; Seahawks and Browns no-picks; college: no change). Two
no-pick reasons corrected with `set_nopick.py` (no pick changed):
- Giants at Eagles: Jalen Hurts (blood clots) on season-ending IR; Joe Milton
  named the starter over Tanner McKee (NFL Network/ESPN, Nov 4; NFL.com, CBS,
  Inquirer). The earlier reason said McKee starts.
- New Mexico at Nevada: Carter Jones (season leader, 4 starts) out with injury;
  AJ Bianco (ankle) gets his 2nd start (Nevada Sports Net pre-game, Nov 6;
  Albuquerque Journal depth chart lists Bianco first). Still no pick: the
  regular starter is out.
Stafford: the Rams' own Friday report page couldn't be read from this session
either; NFL.com shows him a full participant with no game status. Check-in F
confirms with the inactives (8:30 AM Pacific, before the 10 AM kickoff).
PDF re-made with the corrected reasons.

**Midweek graded (Saturday run, check-in D, 2026-11-07 about 7:00 AM Pacific).**
Graded files `cfb_2026-11-03_graded.csv` to `cfb_2026-11-06_graded.csv` and the
`prompt_cfb_` versions. **Engine (official) 5-2, framework 5-2** (no splits).
- Wins (both): Ohio 28-20 at Akron, Massachusetts 31-30 over Ball State, Toledo
  20-17 at Sacramento State, SMU 51-28 over Virginia Tech, Arizona 29-28 over TCU.
- Losses (both): UTSA (lost 60-29 at Florida Atlantic), Nebraska (lost 24-13 at
  Illinois).
- Engine 70%+: 3-1 (Ohio, Toledo, SMU won; Nebraska 76% lost).
- Off the record (5 no-pick games): engine 3-2, framework 3-2 (Miami (OH) and
  Eastern Michigan wrong; James Madison, East Carolina, New Mexico right).
  Running totals (`nopick_leans.py`): college engine 39-27, framework 39-27.
## College football Saturday 2026-11-07 (engine and framework)

Saturday run (check-in D), about 6:45-7:55 AM Pacific. Engine first run straight
into `results/`, then re-run with the no-picks into `/tmp/rerun` and merged with
`merge_rerun.py` (51 games refreshed, none started); framework first run with the
same no-picks and `--starter "Marshall=Zion Turner"` straight into `results/`.
Files `cfb_2026-11-07_picks.csv` and `_qbs.csv` (engine),
`prompt_cfb_2026-11-07_picks.csv` (framework). Engine: 2025 backtest weeks 4-8,
70%+ 103-22; 2026 out of sample 209-104. Framework: 2026 weeks 4-9 202-111.
Splits in bold.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| BYU at Utah (10:00 AM) | Utah 77% | Utah 62% (30-25) |
| Texas at Missouri (10:00 AM) | **Texas 62%** | **Missouri 62%** (25-20) |
| Iowa State at Baylor (10:00 AM) | Baylor 79% | Baylor 83% (34-19) |
| Florida State at Boston College (10:00 AM) | **Florida State 56%** | **Boston College 61%** (31-27) |
| North Carolina at UConn (10:00 AM) | **North Carolina 74%** | **UConn 52%** (29-28) |
| Tulsa at Tulane (10:00 AM) | Tulsa 72% | Tulsa 68% (30-23) |
| Duke at NC State (10:30 AM) | **NC State 52%** | **Duke 64%** (32-26) |
| Maryland at Purdue (10:30 AM) | Purdue 67% | Purdue 51% (29-28) |
| Arkansas at Auburn (10:45 AM) | Auburn 67% | Auburn 59% (28-24) |
| Texas A&M at South Carolina (1:00 PM) | South Carolina 60% | South Carolina 71% (31-22) |
| UL Monroe at Arkansas State (1:00 PM) | Arkansas State 70% | Arkansas State 57% (30-27) |
| Delaware at Kennesaw State (1:00 PM) | **Kennesaw State 60%** | **Delaware 55%** (29-27) |
| Alabama at LSU (1:30 PM) | LSU 74% | LSU 79% (33-20) |
| Cincinnati at Houston (1:30 PM) | Houston 84% | Houston 65% (35-29) |
| Charlotte at UAB (1:30 PM) | UAB 80% | UAB 63% (30-25) |
| Temple at Navy (1:30 PM) | Navy 84% | Navy 62% (34-29) |
| Marshall at Georgia Southern (1:30 PM) | Georgia Southern 83% | Georgia Southern 86% (36-18) |
| Western Kentucky at Middle Tennessee (1:30 PM) | Middle Tennessee 54% | Middle Tennessee 67% (31-24) |
| Missouri State at Florida International (2:00 PM) | Florida International 60% | Florida International 64% (28-23) |
| South Alabama at Louisiana (3:00 PM) | Louisiana 70% | Louisiana 63% (32-27) |
| Kentucky at Tennessee (4:15 PM) | Tennessee 63% | Tennessee 72% (30-20) |
| Miami at Notre Dame (5:30 PM) | **Notre Dame 66%** | **Miami 53%** (30-28) |
| Georgia at Ole Miss (5:30 PM) | Georgia 62% | Georgia 66% (30-24) |
| Colorado at Arizona State (5:30 PM) | Arizona State 58% | Arizona State 55% (27-25) |
| Louisville at Georgia Tech (5:30 PM) | Louisville 85% | Louisville 78% (38-25) |
| Hawai'i at UTEP (7:30 PM) | Hawai'i 63% | Hawai'i 72% (31-22) |
| Texas State at Oregon State (8:30 PM) | Oregon State 66% | Oregon State 64% (33-28) |
| Wyoming at UNLV (8:30 PM) | UNLV 69% | UNLV 63% (30-25) |

28 picks in both models, 23 no-picks; they agree on 22 of 28. Engine 70%+ (12):
Louisville, Navy, Houston, Georgia Southern, UAB, Baylor, Utah, North Carolina,
LSU, Tulsa, Louisiana, Arkansas State. Splits (6): Texas/Missouri, Florida
State/Boston College, NC State/Duke, Kennesaw State/Delaware, Notre Dame/Miami
(engine first), and North Carolina 74% (framework UConn 52%).

No pick (both; full reasons with sources in both picks files and the PDF):
- Regular starter out: UCLA at Minnesota (Iamaleava out for the season),
  Oklahoma State at Kansas State (Avery Johnson out, Knuth unavailable), Georgia
  State at App State (Cameran Brown out), Oregon at Ohio State (Sayin out
  indefinitely), UCF at Kansas (Keyone Jenkins out; Kansas' Marshall also not
  confirmed), Vanderbilt at Mississippi State (Kamario Taylor out for the season;
  AJ Swann hurt Oct 31, not confirmed), Rutgers at Wisconsin (Lonergan out;
  Wisconsin's true freshman Ryan Hopkins reported to make his first start over
  Colton Joseph), Boise State at Colorado State (Madsen, knee, won't play;
  Cutforth starts), Iowa at Northwestern (Chiles out per ESPN; Marchiol starts),
  Air Force at Army (Szarka out for the season; no starter named), Fresno State
  at Utah State (Brosterhous hurt Oct 31, no update; Hillstead not named).
- Starter questionable: Clemson at Syracuse (Angeli questionable on the ACC
  report), Michigan State at Michigan (Milivojevic questionable), Merrimack at
  Wake Forest (also no Merrimack data; Gio Lopez day-to-day).
- Starter not named or confirmed: Old Dominion at Coastal Carolina (Henicle
  probable or Potter), Penn State at Washington (Demond Williams Jr. expected
  back, not confirmed), Rice at North Texas (Brown or Ochoa), Northern Illinois
  at San José State (Rolovich over Weaver per ESPN sources only), Louisiana Tech
  at Troy (Kilcrease reported over Crowder), Sam Houston at Jacksonville State
  (Locke's status unknown), Oklahoma at Florida (Jones Jr. per CBS, no
  announcement), Liberty at New Mexico State (open competition), West Virginia at
  Texas Tech (Castellanos expected, McGuire undecided).

Off the record (no-pick games; never in either record): UCLA at Minnesota: engine UCLA 73%, framework UCLA 79%; Clemson at Syracuse: engine Syracuse 52%, framework Syracuse 60%; Oklahoma State at Kansas State: engine Oklahoma State 55%, framework Kansas State 51%; Old Dominion at Coastal Carolina: engine Coastal Carolina 68%, framework Coastal Carolina 71%; Georgia State at App State: engine Georgia State 55%, framework Georgia State 60%; Oregon at Ohio State: engine Ohio State 81%, framework Ohio State 61%; Merrimack at Wake Forest: engine none, framework none; Penn State at Washington: engine Penn State 51%, framework Washington 52%; UCF at Kansas: engine Kansas 66%, framework Kansas 55%; Rice at North Texas: engine North Texas 85%, framework North Texas 85%; Northern Illinois at San José State: engine San José State 81%, framework San José State 82%; Louisiana Tech at Troy: engine Louisiana Tech 66%, framework Louisiana Tech 66%; Vanderbilt at Mississippi State: engine Mississippi State 71%, framework Vanderbilt 51%; Rutgers at Wisconsin: engine Wisconsin 86%, framework Wisconsin 81%; Boise State at Colorado State: engine Boise State 87%, framework Boise State 82%; Sam Houston at Jacksonville State: engine Jacksonville State 74%, framework Jacksonville State 74%; Iowa at Northwestern: engine Northwestern 65%, framework Northwestern 58%; Michigan State at Michigan: engine Michigan 78%, framework Michigan 87%; Air Force at Army: engine Army 61%, framework Air Force 54%; Oklahoma at Florida: engine Florida 58%, framework Oklahoma 50%; Liberty at New Mexico State: engine Liberty 87%, framework Liberty 72%; West Virginia at Texas Tech: engine Texas Tech 87%, framework Texas Tech 73%; Fresno State at Utah State: engine Utah State 51%, framework Fresno State 60%.

How the QB rule was applied to picked teams (news through Saturday morning:
SEC, ACC, Big 12, Sun Belt availability reports via Hook 'Em Headlines, SI,
Yahoo, On3, RotoWire, Fox Sports game pages; SI's Week 10 QB tracker):
- Coach named the starter, pick stands: Michigan (Kyle Whittingham named Tommy
  Carr "for the foreseeable future", Nov 2; Underwood benched, not hurt; game is
  a no-pick anyway for Michigan State), Arizona State (Kenny Dillingham named
  Jake Fette; Cutter Boley healthy, benched), Marshall (Tony Gibson named Zion
  Turner Tuesday, his 3rd straight start, WV MetroNews Nov 4; framework re-run
  with `--starter`).
- Settled QB change, pick stands: Tulane (Trace Johnson won the reopened
  competition, 4th straight start; Semonza not hurt), Charlotte (Conner Harrell,
  starter since Week 6).
- Regular starter back or cleared, pick stands: Houston (Conner Weigman, ankle,
  no designation, "full-go" after the bye), Iowa State (Jaylen Raynor), Georgia
  Southern (Max Johnson started last game).
- SPLIT or LOW ATTEMPTS with the season leader starting and no injury news, pick
  stands: Baylor (DJ Lagway), Clemson (Tait Reynolds, not on the report), Tulsa
  (Baylor Hayes), UL Monroe, Delaware, Navy, Temple, Western Kentucky, Missouri
  State (Henry Belin IV), Louisiana Tech, South Alabama, Tennessee (George
  MacIntyre), Iowa, Colorado (Isaac Wilson), Army, UTEP (EJ Colson Jr.).
- Every other picked team: no QB injury or change news found.
- Data notes: news says Marshall's Oct 31 starter was Zion Turner (play-by-play
  shows Carlos Del Rio-Wilson), Michigan State's Oct 24 starter was Kayd Coffman
  (play-by-play shows Leo Hannan) and Florida's Oct 31 starter was Aaron Philo
  (play-by-play shows Tramell Jones Jr.). ESPN has 1 Merrimack game this season.

PDF: `report_2026-11-07_saturday.pdf` (midweek graded, today's picks). Check-in
E (11:50 AM) re-checks the noon-and-later games (Big Ten 2-hour reports:
Washington, Michigan State, Northwestern, Wisconsin; also Kansas, Texas Tech,
Florida, Utah State, San José State, Troy, Sam Houston).

**Saturday run, second session (same check-in D, about 6:45-7:58 AM Pacific).**
A duplicate run of check-in D graded the midweek games the same (engine 5-2,
framework 5-2) and did its own QB check of all 51 games. It agreed on 46 games.
Two picks became no-picks in both models (`set_nopick.py`; both games kick off
at 5:30 PM Phoenix):
- **Louisville at Georgia Tech: now a no-pick** (was Louisville in both, engine
  85%). Georgia Tech's starter isn't announced: Alberto Mendoza (benched in the
  4th quarter Oct 31 after 4 fumbles) or Grady Adamson. Brent Key's staff
  decision isn't public (SI Nov 4 and its game-day preview Nov 7; AJC Nov 6).
- **Colorado at Arizona State: now a no-pick** (was Arizona State in both).
  Mikey Keene (right knee, hurt Oct 24) started the 2 games before and is still
  rehabbing. Jake Fette starts in his place (Arizona Sports, "ASU starts Jake
  Fette with Mikey Keene injured"). He is an injury fill-in, the same call as
  Keene/Fette on 10-31.
Left as logged (the stricter call stands): Clemson at Syracuse (the second check
found RotoWire's Nov 6 note that the ACC report upgraded Steve Angeli to
probable, but SI/Yahoo still list him questionable), Northern Illinois at San
José State and West Virginia at Texas Tech. Now 26 picks, 25 no-picks. PDF
re-made.

**Saturday afternoon check (check-in E, about 11:50 AM Pacific).** QB news for
the 37 games kicking off at noon Pacific or later. Two picks became no-picks in
both models (`set_nopick.py`, pushed before their 12:30 PM Pacific kickoffs):
- **Temple at Navy: now a no-pick** (was Navy). Temple's Ajani Sheppard
  (undisclosed) questionable on the American availability report, likely a
  game-time decision (RotoWire, Nov 7); Jaxon Smolik starts if he can't.
- **Marshall at Georgia Southern: now a no-pick** (was Georgia Southern).
  Marshall's Carlos Del Rio-Wilson (undisclosed) a game-time decision on the
  Sun Belt availability report (RotoWire, Nov 7); Marshall used three QBs last
  game.
Picks stand: Alabama at LSU (game-day availability report: Keelon Russell and
Sam Leavitt not listed; backup Jett Thomalla a game-time decision), Kentucky at
Tennessee (no new Tennessee injuries on the SEC report), and every other picked
game (no QB injury news found). No pick came back (no earlier no-pick's QB was
confirmed in this check). Now 24 picks, 27 no-picks.

**Final grade, Sunday check (F), 2026-11-08 about 8:45 AM Pacific: all 51
games final.** `grade_picks.py` on both files. **Engine (official) 18-6,
framework 14-10** (27 no-picks in both).
- Engine 70%+: 7-2 (missed Arkansas State 70%, 17-19 to UL Monroe; LSU 74%,
  13-31 to Alabama). Framework 70%+: 4-1 (LSU 79% lost).
- Missed by both: Purdue (29-34 to Maryland), Arkansas State, LSU, Oregon State
  (21-42 to Texas State), UNLV (35-41 to Wyoming).
- The 6 splits went 5-1 for the engine: engine won Texas 34-20 at Missouri,
  Florida State 31-24 at Boston College, North Carolina 38-21 at UConn,
  Kennesaw State 42-40 over Delaware and Notre Dame 31-24 over Miami; framework
  won Duke 41-3 at NC State.
- Off the record (27 no-pick games): engine leans 17-9, framework 17-9 (1 game
  without a number). Running totals (`nopick_leans.py`): college engine 56-36,
  framework 56-36.
- Midweek plus Saturday (11-03 to 11-07): engine 23-8, framework 19-12.

## College football midweek, 2026-11-10 to 11-13 (Tuesday run, 2026-11-10)

Both models' first runs, straight into `results/`, about 7:25-7:35 AM Pacific
(fresh session, full cache downloaded): engine one date at a time, framework all
four dates. No-picks applied to both with `set_nopick.py`. Engine 2026 out of
sample 253-122 (70%+ 151-46); framework backtest 1526-717 (Brier 0.2055).
Files `cfb_2026-11-10_picks.csv` to `cfb_2026-11-13_picks.csv` (engine) and the
`prompt_cfb_` versions. They agree on all 7 picks.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Western Michigan at Akron (Tue 5:00 PM) | Western Michigan 67% | Western Michigan 69% (30-22) |
| Kent State at Bowling Green (Tue 5:00 PM) | Bowling Green 63% | Bowling Green 54% (24-22) |
| Buffalo at Ball State (Wed 5:30 PM) | Ball State 74% | Ball State 63% (30-25) |
| Massachusetts at Toledo (Wed 5:30 PM) | Toledo 73% | Toledo 65% (28-21) |
| Louisiana at UL Monroe (Thu 7:00 PM) | Louisiana 61% | Louisiana 64% (30-24) |
| Houston at Colorado (Fri 8:15 PM) | Houston 64% | Houston 65% (32-26) |

Engine 70%+: Ball State, Toledo.

No pick (both):
- Ohio at Miami (OH) (Tue): David McComb out for the season; Caleb Heavner
  starts (Miami athletics, Nov 6).
- Sacramento State at Central Michigan (Wed): Jackson Sharman (upper body, hurt
  Nov 4 vs Toledo) not confirmed: listed starter (State Hornet, Nov 9), no
  clearance found; Brian Salazar Jr. finished Nov 4. Central Michigan's Angel
  Flores out (CMU athletics, Nov 8), Jadyn Glasser starts.
- Memphis at South Florida (Thu): Michael Van Buren Jr. (undisclosed injury Oct
  31, ruled out Nov 6) status for Thursday not announced; Luke Kromenhoek
  started Nov 6 (RotoWire Nov 6, USF Oracle Nov 8).
- Florida State at Pittsburgh (Fri): Mason Heintschel (torn ACL) out for the
  season; Holden Geriner expected to start (247Sports preview).
- Illinois at UCLA (Fri): Nico Iamaleava (knee) out for the season; Ty
  Dieffenbach starts (UCLA athletics, Nov 9).

Off the record: engine Ohio 57%, Central Michigan 70%, Memphis 61%, Pittsburgh
63%, UCLA 77%; framework Ohio 66%, Central Michigan 74%, Memphis 60%, Pittsburgh
71%, UCLA 83%.

QB check (news through Tuesday morning):
- Akron (CHANGE): Cibastian Broughton is the regular starter, back from his
  Sept 19 leg injury; Brayden Roggow was the fill-in. Broughton started Nov 3 vs
  Ohio (RotoWire citing On3, Nov 3) and is named in every Week 11 preview (PFN,
  Nov 9). Regular starter back, pick stands.
- SPLIT with the last starter playing and no injury news, picks stand: Ball
  State (Keldric Luster), Buffalo (Jason Wright), Massachusetts (William Watson
  III, both ankles wrapped Nov 4 but finished the game, no new injury), UL
  Monroe (Aidan Armenta), Colorado (Isaac Wilson).
- Louisiana (LOW ATTEMPTS): Lunch Winfield, every start, run-heavy; started
  Nov 7.
- Other picked teams, no QB injury or change news found: Western Michigan (Broc
  Lowry), Kent State (Dru DeShields), Bowling Green (Jay Kastantin; Oct 31
  starter not confirmed in a recap), Toledo (John Alan Richter), Houston (Conner
  Weigman, "full go" since Nov 2).

**For the next check-ins:** the MAC availability reports come the day before
each game; check-in B (Wed, Thu) checks Wednesday's and Thursday's games
(Sharman's status, Van Buren's status), and C (Fri) the Friday games (ACC and
Big Ten reports). Today's Tuesday games kick off at 4:00 PM Pacific, before the
next check-in.

**Midweek check (B), Wednesday 2026-11-11 (games kick off 4:30 PM Pacific).**
No changes. Sacramento State at Central Michigan stays a no-pick: Jackson
Sharman's availability "remains uncertain" (Yahoo preview, Nov 11), no clearance
found; Brian Salazar Jr. would start if he can't (Carson Conklin, throwing arm,
also out); Angel Flores still out for Central Michigan, Jadyn Glasser starts.
Picks stand, no QB injury news in Nov 11 previews: Ball State (Keldric Luster),
Buffalo (Jason Wright), Toledo (John Alan Richter), Massachusetts (William
"Pop" Watson III, MAC weekly honor Nov 9, no injury reported). No MAC
availability report found online.


**Midweek check (B), Thursday 2026-11-12 (games kick off 5:00 and 6:00 PM
Pacific).** No pick changed. Memphis at South Florida stays a no-pick; reason
updated in both files with `set_nopick.py`: Michael Van Buren Jr. (undisclosed
injury) ruled out for Thursday on the American availability report (RotoWire,
Nov 12); Luke Kromenhoek starts. Louisiana at UL Monroe: Louisiana pick stands
(engine 61%, framework 64%); no QB injury news found for Lunch Winfield or
Aidan Armenta in Nov 12 previews.

**Friday lock (C), 2026-11-13 (Friday games kick off 4:00 to 7:15 PM
Pacific).** No pick changed.
- Houston at Colorado: Houston pick stands (engine 64%, framework 65%). No
  quarterback on either team's injury list (SI game preview, Nov 13); Conner
  Weigman starts for Houston; Isaac Wilson (SPLIT; named over Julian Lewis in
  October, 6 straight starts) for Colorado, no injury news.
- Florida State at Pittsburgh stays a no-pick; reason updated in both files
  with `set_nopick.py`: Mason Heintschel (torn ACL) out for the season; Holden
  Geriner, his fill-in, questionable on Thursday's ACC availability report
  (247Sports). Florida State lists no quarterback.
- Illinois at UCLA stays a no-pick (Nico Iamaleava out for the season).

**Midweek graded, Friday night 2026-11-13 about 8:30 PM Phoenix (owner's
request).** `grade_picks.py` on both files for 11-10, 11-11 and 11-12. **Engine
(official) 4-1, framework 4-1** (3 no-picks). 11-10: Western Michigan and Bowling
Green won in both. 11-11: Toledo won; Ball State (engine 74%, framework 63%) lost
7-28 to Buffalo. 11-12: Louisiana won 42-21 at UL Monroe. Friday's 11-13 games
were not final yet; they are graded at the Saturday run.

## College football Saturday 2026-11-14 (engine and framework)

Friday night run, 2026-11-13 about 8:30-10:00 PM Phoenix, at the owner's request
(ahead of check-in D). Engine first run straight into `results/`
(`cfb_2026-11-14_picks.csv`, `_qbs.csv`); framework first run straight into
`results/` (`prompt_cfb_2026-11-14_picks.csv`; the framework used each team's
last starter, which matches every picked team below). No-picks then applied to
both with `set_nopick.py`. Engine: 2025 backtest weeks 4-8, 70%+ 103-22; 2026
out of sample 253-122. Splits in bold.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Duke at Miami (10:00 AM) | Miami 87% | Miami 61% (Miami 31 - Duke 27) |
| Cincinnati at Iowa State (10:00 AM) | **Iowa State 61%** | **Cincinnati 57% (Cincinnati 33 - Iowa State 30)** |
| Syracuse at NC State (10:00 AM) | NC State 58% | NC State 63% (NC State 32 - Syracuse 27) |
| Georgia Tech at Clemson (10:30 AM) | Clemson 72% | Clemson 69% (Clemson 28 - Georgia Tech 20) |
| Alabama at Vanderbilt (10:45 AM) | Alabama 86% | Alabama 75% (Alabama 33 - Vanderbilt 23) |
| East Carolina at Charlotte (11:00 AM) | East Carolina 85% | East Carolina 83% (East Carolina 34 - Charlotte 18) |
| Arkansas State at Coastal Carolina (11:00 AM) | Coastal Carolina 52% | Coastal Carolina 54% (Coastal Carolina 29 - Arkansas State 27) |
| Tennessee at Texas A&M (1:00 PM) | Tennessee 56% | Tennessee 75% (Tennessee 31 - Texas A&M 20) |
| New Mexico State at Missouri State (1:00 PM) | **Missouri State 52%** | **New Mexico State 60% (New Mexico State 26 - Missouri State 22)** |
| Florida International at Delaware (1:00 PM) | Delaware 59% | Delaware 52% (Delaware 26 - Florida International 25) |
| Missouri at Georgia (1:30 PM) | Georgia 89% | Georgia 79% (Georgia 31 - Missouri 18) |
| Boston College at Notre Dame (1:30 PM) | Notre Dame 95% | Notre Dame 85% (Notre Dame 35 - Boston College 18) |
| USC at Indiana (1:30 PM) | Indiana 72% | Indiana 74% (Indiana 34 - USC 24) |
| Baylor at BYU (1:30 PM) | BYU 80% | BYU 67% (BYU 29 - Baylor 22) |
| Michigan at Oregon (1:30 PM) | **Oregon 69%** | **Michigan 51% (Michigan 25 - Oregon 24)** |
| California at Virginia (1:30 PM) | Virginia 76% | Virginia 67% (Virginia 29 - California 23) |
| Florida Atlantic at Tulsa (1:30 PM) | Tulsa 76% | Tulsa 72% (Tulsa 35 - Florida Atlantic 26) |
| Nevada at Northern Illinois (1:30 PM) | Nevada 72% | Nevada 69% (Nevada 31 - Northern Illinois 23) |
| Jacksonville State at Western Kentucky (1:30 PM) | Jacksonville State 66% | Jacksonville State 71% (Jacksonville State 34 - Western Kentucky 25) |
| Middle Tennessee at Liberty (1:30 PM) | Liberty 93% | Liberty 83% (Liberty 36 - Middle Tennessee 20) |
| Fresno State at Texas State (2:00 PM) | Texas State 75% | Texas State 53% (Texas State 29 - Fresno State 27) |
| Ole Miss at Oklahoma (2:15 PM) | **Ole Miss 55%** | **Oklahoma 50% (Oklahoma 25 - Ole Miss 24)** |
| Washington at Michigan State (2:15 PM) | **Michigan State 51%** | **Washington 66% (Washington 29 - Michigan State 22)** |
| Southern Miss at Louisiana Tech (3:00 PM) | Louisiana Tech 90% | Louisiana Tech 79% (Louisiana Tech 32 - Southern Miss 19) |
| Kansas at West Virginia (3:30 PM) | Kansas 67% | Kansas 54% (Kansas 30 - West Virginia 28) |
| Louisville at North Carolina (5:00 PM) | Louisville 65% | Louisville 62% (Louisville 33 - North Carolina 28) |
| Minnesota at Penn State (5:00 PM) | Penn State 75% | Penn State 67% (Penn State 29 - Minnesota 22) |
| Utah at Arizona (5:30 PM) | Utah 80% | Utah 65% (Utah 32 - Arizona 25) |
| Texas at LSU (5:30 PM) | LSU 73% | LSU 80% (LSU 29 - Texas 16) |
| Purdue at Iowa (5:30 PM) | Iowa 89% | Iowa 88% (Iowa 38 - Purdue 19) |
| Stanford at Virginia Tech (5:30 PM) | Virginia Tech 85% | Virginia Tech 86% (Virginia Tech 38 - Stanford 20) |
| UNLV at New Mexico (5:30 PM) | New Mexico 87% | New Mexico 80% (New Mexico 29 - UNLV 16) |
| South Carolina at Arkansas (5:45 PM) | South Carolina 53% | South Carolina 69% (South Carolina 29 - Arkansas 22) |
| North Texas at UTSA (7:00 PM) | North Texas 55% | North Texas 61% (North Texas 35 - UTSA 31) |
| Texas Tech at Oklahoma State (7:30 PM) | Oklahoma State 64% | Oklahoma State 56% (Oklahoma State 30 - Texas Tech 28) |
| Colorado State at Washington State (8:30 PM) | Washington State 71% | Washington State 53% (Washington State 34 - Colorado State 33) |
| North Dakota State at Hawai'i (9:00 PM) | North Dakota State 76% | North Dakota State 78% (North Dakota State 31 - Hawai'i 18) |

37 picks in both models, 19 no-picks; they agree on 32 of 37. Splits (5): Iowa
State/Cincinnati, Missouri State/New Mexico State, Oregon/Michigan,
Ole Miss/Oklahoma, Michigan State/Washington (engine first).

No pick (both; full reasons with sources in both picks files and the PDF):
- Regular starter out: Northwestern at Ohio State (Sayin), Kansas State at TCU
  (Avery Johnson), Auburn at Mississippi State (Kamario Taylor, season),
  Georgia Southern at Georgia State (Cameran Brown), Arizona State at UCF
  (Keene; Fette is the fill-in; UCF's Jenkins), San Jose State at Air Force
  (Szarka, season; no starter named), Wisconsin at Maryland (Colton Joseph hurt;
  Hopkins not confirmed as the starter).
- Starter not confirmed: Wake Forest at SMU (Gio Lopez "optimistic"), Oregon
  State at Boise State (Madsen expected back, not confirmed), Florida at Kentucky
  (Jones Jr. not named), App State at Marshall, Nebraska at Rutgers (Lonergan),
  UAB at Temple (Sheppard questionable last week).
- QB changed last game, starter and reason not found: James Madison at UConn
  (Coleman to JC Evans, unexplained), Tulane at Rice (Brown to Ochoa), Kennesaw
  State at Sam Houston (Collins to Varnes), Troy at South Alabama (both teams),
  Utah State at San Diego State (both teams), Wyoming at UTEP (UTEP Colson to
  Moore; Wyoming's Hughes threw 9 passes).

How the QB rule was applied to picked teams (news through Friday night):
- Coach's decision, settled, pick stands: Texas Tech (Thomas Castellanos replaced
  Will Hammond as the starter; CBS Sports preview), Southern Miss (Blake Anderson
  named John White the starter; Lyddy not hurt), Michigan (Tommy Carr named "for
  the foreseeable future"), Washington State (Owen Eshelman named starter in
  October over Caden Pinnick).
- SPLIT or LOW ATTEMPTS with the season leader starting last game and no injury
  news found, pick stands: Iowa State, Syracuse (Angeli played last game),
  Clemson, Vanderbilt, Charlotte, East Carolina, Tennessee (MacIntyre), Missouri
  State, New Mexico State, Delaware, Baylor, Oregon, California, Tulsa, Nevada,
  Georgia Southern, Western Kentucky, Michigan State, Washington, Louisiana
  Tech, Kansas (Marshall back Nov 7), Iowa, New Mexico, Colorado State.
- Every other picked team: no QB injury or change news found.
- Not found Friday night: the Friday conference availability reports. Check-in D
  (Sat 6:40 AM) re-checks every game; a pick comes back only by re-running both
  models into `/tmp/rerun` and merging.

PDF: `report_2026-11-13_friday-night.pdf` (season so far, NFL Week 9 graded,
college 11-05 to 11-12 graded, NFL Week 10 picks as locked Friday, college
Saturday picks). NFL Week 10 note: Thursday's Commanders at Giants went final,
Commanders 24-21 (both models had the Giants); the week is graded at Tuesday's
check-in.

**Check-in D, Saturday 2026-11-14 about 7:00-8:00 AM Phoenix.**

Midweek graded: Friday 11-13 (`grade_picks.py`, both files): **engine 0-1,
framework 0-1** (2 no-picks). Houston (engine 64%, framework 65%) lost 32-42 at
Colorado. Week's midweek college total (11-10 to 11-13): **engine 4-2,
framework 4-2** (5 no-picks). No-pick games: Florida State won 16-10 at Pittsburgh
and UCLA beat Illinois 22-14.

Ole Miss at Oklahoma moved to **Sunday 11-15, 1:00 PM ET** (FAA ground stop
kept Ole Miss in Oxford Friday night; SEC decision, KOCO/KTUL Nov 14). Its row
was taken out of the 11-14 files and both models were run fresh for 11-15
(`cfb_2026-11-15_picks.csv`, `prompt_cfb_2026-11-15_picks.csv`), so the game is
graded once. Chambliss was taken off the SEC report (cleared); Mateer not listed.

Morning QB check, then both models re-run into `/tmp/rerun` with every no-pick
and merged (framework with `--starter "Wake Forest=Gio Lopez"`). Friday's 11-13
results moved every win chance a little; no pick flipped.

Changes from Friday night:
- **Pick back: Wake Forest at SMU** (Wake Forest, engine 54%, framework 55%).
  Gio Lopez "will be available" per Friday's ACC availability report
  (RotoWire, Nov 13; probable on Thursday's).
- **New no-pick: Alabama at Vanderbilt.** Keelon Russell (ankle) expected to be
  held out, Austin Mack expected to start (ESPN, Nov 13).
- **New no-pick: USC at Indiana.** Curt Cignetti would not say whether Josh
  Hoover (throwing arm, hurt Oct 24) or Grant Wilson starts.
- **New no-pick: Purdue at Iowa.** Depth chart lists Hank Brown OR Jeremy
  Hecklinski; no starter named. (Check-in E can bring it back if Brown is
  confirmed.)
- No-pick reasons updated with this week's news (Rutgers: Lonergan out, Surace
  questionable; UTEP: Colson out, Wyoming's Hughes out; Rice: Brown hurt, Ochoa
  QB1; Kennesaw State: Collins questionable; Oregon State/Boise State: Atkinson
  out, Madsen questionable; Kansas State: Johnson and Knuth out, starter open;
  Florida: Philo reported, not confirmed; Marshall: starter not settled; others
  in the files).

Picks now (Phoenix kickoffs as ESPN lists them this morning; several moved). Splits in bold.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Duke at Miami (Sat 10:00 AM) | Miami 88% | Miami 62% (Miami 31 - Duke 27) |
| Wake Forest at SMU (Sat 10:00 AM) | Wake Forest 54% | Wake Forest 55% (Wake Forest 31 - SMU 29) |
| Cincinnati at Iowa State (Sat 10:00 AM) | **Iowa State 62%** | **Cincinnati 56% (Cincinnati 33 - Iowa State 30)** |
| Syracuse at NC State (Sat 10:00 AM) | NC State 59% | NC State 64% (NC State 32 - Syracuse 27) |
| Georgia Tech at Clemson (Sat 10:30 AM) | Clemson 72% | Clemson 69% (Clemson 28 - Georgia Tech 20) |
| Arkansas State at Coastal Carolina (Sat 11:00 AM) | Coastal Carolina 52% | Coastal Carolina 55% (Coastal Carolina 29 - Arkansas State 27) |
| East Carolina at Charlotte (Sat 11:00 AM) | East Carolina 85% | East Carolina 82% (East Carolina 34 - Charlotte 19) |
| Tennessee at Texas A&M (Sat 1:00 PM) | Tennessee 56% | Tennessee 75% (Tennessee 31 - Texas A&M 20) |
| New Mexico State at Missouri State (Sat 1:00 PM) | **Missouri State 52%** | **New Mexico State 59% (New Mexico State 26 - Missouri State 23)** |
| Florida International at Delaware (Sat 1:00 PM) | Delaware 61% | Delaware 52% (Delaware 25 - Florida International 24) |
| Kansas at West Virginia (Sat 1:30 PM) | Kansas 66% | Kansas 55% (Kansas 30 - West Virginia 28) |
| Middle Tennessee at Liberty (Sat 1:30 PM) | Liberty 93% | Liberty 83% (Liberty 35 - Middle Tennessee 20) |
| Jacksonville State at Western Kentucky (Sat 1:30 PM) | Jacksonville State 65% | Jacksonville State 71% (Jacksonville State 34 - Western Kentucky 25) |
| California at Virginia (Sat 1:30 PM) | Virginia 76% | Virginia 67% (Virginia 30 - California 23) |
| Nevada at Northern Illinois (Sat 1:30 PM) | Nevada 71% | Nevada 68% (Nevada 31 - Northern Illinois 23) |
| Boston College at Notre Dame (Sat 1:30 PM) | Notre Dame 95% | Notre Dame 85% (Notre Dame 35 - Boston College 18) |
| Missouri at Georgia (Sat 1:30 PM) | Georgia 89% | Georgia 79% (Georgia 31 - Missouri 18) |
| Michigan at Oregon (Sat 1:30 PM) | **Oregon 69%** | **Michigan 51% (Michigan 25 - Oregon 24)** |
| Fresno State at Texas State (Sat 2:00 PM) | Texas State 75% | Texas State 55% (Texas State 29 - Fresno State 27) |
| Southern Miss at Louisiana Tech (Sat 3:00 PM) | Louisiana Tech 90% | Louisiana Tech 79% (Louisiana Tech 32 - Southern Miss 19) |
| Washington at Michigan State (Sat 3:30 PM) | **Michigan State 52%** | **Washington 64% (Washington 28 - Michigan State 23)** |
| Minnesota at Penn State (Sat 5:00 PM) | Penn State 75% | Penn State 68% (Penn State 29 - Minnesota 22) |
| Louisville at North Carolina (Sat 5:00 PM) | Louisville 66% | Louisville 62% (Louisville 33 - North Carolina 28) |
| Baylor at BYU (Sat 5:00 PM) | BYU 80% | BYU 67% (BYU 29 - Baylor 22) |
| Florida Atlantic at Tulsa (Sat 5:15 PM) | Tulsa 77% | Tulsa 72% (Tulsa 35 - Florida Atlantic 26) |
| Texas at LSU (Sat 5:30 PM) | LSU 74% | LSU 79% (LSU 29 - Texas 16) |
| Stanford at Virginia Tech (Sat 5:30 PM) | Virginia Tech 84% | Virginia Tech 86% (Virginia Tech 38 - Stanford 20) |
| UNLV at New Mexico (Sat 5:30 PM) | New Mexico 86% | New Mexico 80% (New Mexico 29 - UNLV 16) |
| South Carolina at Arkansas (Sat 5:45 PM) | South Carolina 52% | South Carolina 68% (South Carolina 29 - Arkansas 22) |
| North Texas at UTSA (Sat 7:00 PM) | North Texas 55% | North Texas 61% (North Texas 35 - UTSA 31) |
| Texas Tech at Oklahoma State (Sat 7:30 PM) | Oklahoma State 64% | Oklahoma State 56% (Oklahoma State 30 - Texas Tech 28) |
| Utah at Arizona (Sat 8:30 PM) | Utah 80% | Utah 65% (Utah 32 - Arizona 25) |
| Colorado State at Washington State (Sat 8:30 PM) | Washington State 71% | Washington State 52% (Washington State 34 - Colorado State 33) |
| North Dakota State at Hawai'i (Sat 9:00 PM) | North Dakota State 75% | North Dakota State 78% (North Dakota State 31 - Hawai'i 18) |
| Ole Miss at Oklahoma (Sun 11:00 AM) | Ole Miss 55% | Ole Miss 50% (Ole Miss 26 - Oklahoma 25) |

35 picks in both models (34 Saturday, 1 Sunday), 21 no-picks; they agree on 31
of 35. Splits (4): Iowa State/Cincinnati, Missouri State/New Mexico State,
Oregon/Michigan, Michigan State/Washington (engine first). Ole Miss/Oklahoma is
no longer a split (framework now Ole Miss 50%).

No pick (both models):
- Northwestern at Ohio State (Sat 10:00 AM): Aidan Chiles (upper body) ruled out (Big Ten availability report, Nov 12); Nicco Marchiol starts. Ohio State: Julian Sayin (throwing arm) out; Luke Fahey starts
- Wisconsin at Maryland (Sat 10:00 AM): Ryan Hopkins starts again; Luke Fickell said Colton Joseph was 'banged up' (Field Level Media, Nov 13); Hopkins named for this week only, not as the starter going forward
- James Madison at UConn (Sat 10:00 AM): JC Evans started last game after Camden Coleman started 8; JMU has rotated the two and has not named a starter for UConn (Daily Campus, Nov 13)
- Nebraska at Rutgers (Sat 10:30 AM): Dylan Lonergan (head) out per the Big Ten availability report; AJ Surace expected to start but listed questionable (Nebraska On SI, Nov 12)
- Alabama at Vanderbilt (Sat 10:45 AM): Keelon Russell (ankle) expected to be held out; Austin Mack expected to start (ESPN, Nov 13); Russell listed probable on Friday's SEC report
- UAB at Temple (Sat 11:00 AM): Ajani Sheppard (ankle/foot) missed last game; Keeler says he may return; no starter announced, Jaxon Smolik started last game (The Temple News, Nov 14)
- Kansas State at TCU (Sat 12:00 PM): Avery Johnson and Jacob Knuth out; Blake Barnett and Dillon Duff competing, no starter named (Collin Klein via Field Level Media, Nov 13)
- Kennesaw State at Sam Houston (Sat 12:00 PM): Rickie Collins (undisclosed) injured last game, day-to-day and questionable (RotoWire, Nov 10); Landon Varnes finished the game; starter not confirmed
- Georgia Southern at Georgia State (Sat 1:30 PM): Cameran Brown (undisclosed) doubtful (Sun Belt availability report via RotoWire, Nov 11); Ayden Pereira expected to start
- USC at Indiana (Sat 1:30 PM): Josh Hoover hurt his throwing arm Oct 24; Curt Cignetti would not say whether Hoover or Grant Wilson starts (Yahoo / Inside the Hall, Nov 13); starter not confirmed
- Auburn at Mississippi State (Sat 2:15 PM): Mississippi State: Kamario Taylor (leg) out for the season; AJ Swann starts (AP via National Football Post, Nov 13)
- Tulane at Rice (Sat 2:30 PM): Jacurri Brown (ankle) lost the job while hurt; Gael Ochoa confirmed QB1 by Scott Abell (Crescent City Sports, Nov 12); regular starter out
- Arizona State at UCF (Sat 3:30 PM): Mikey Keene (right knee) out of the last 2 games; Jake Fette the fill-in (AP, Nov 13). UCF: Keyone Jenkins (ankle) out indefinitely; Alonza Barnett III starts
- Oregon State at Boise State (Sat 4:00 PM): Boise State: Maddux Madsen (knee) questionable, no final status found; Oregon State: Braden Atkinson (hand) ruled out, Maalik Murphy likely but not confirmed (OregonLive, Nov 14)
- App State at Marshall (Sat 4:00 PM): Coach Gibson had not settled on a starter between Zion Turner and Carlos Del Rio-Wilson, who is cleared to play (WMUL, Nov 13)
- Florida at Kentucky (Sat 4:15 PM): Aaron Philo reported to start over Tramell Jones Jr., who started the last 2 (Saturday Down South / WRUF, Nov 12); Jon Sumrall has not confirmed it
- Troy at South Alabama (Sat 5:00 PM): Tucker Kilcrease started the last 2 over Goose Crowder (available) with no reason given; South Alabama: Bishop Davenport back after 6 missed games vs Jared Hollins; neither starter confirmed
- San José State at Air Force (Sat 5:00 PM): Liam Szarka out; Air Force rotates Kemper Hodges and Evan Medders, no starter named (Colorado Springs Gazette, Nov 11). San Jose State: Daniel Rolovich implied, not announced
- Purdue at Iowa (Sat 5:30 PM): Iowa's depth chart lists Hank Brown OR Jeremy Hecklinski at QB (Nov 9); no starter named for this game; starter not confirmed
- Utah State at San Diego State (Sat 7:30 PM): McCae Hillstead back as starter over season leader Grady Brosterhous, reason not found (Deseret News, Nov 13); San Diego State: Stone Saunders starts after Jayden Denegal's injury ('as of right now')
- Wyoming at UTEP (Sat 8:00 PM): EJ Colson (injury) out per the Mountain West availability report; Raymond Moore III fills in. Wyoming: Tyler Hughes (forearm fracture) out, starter not named

Picked teams with flags or news, pick stands: Syracuse (Malachi Nelson cleared,
Angeli not benched), Georgia Tech (Mendoza starts, Adamson rotates), South
Carolina (Sellers probable, Friday SEC report), Washington (Williams probable
Thursday, Fisch expects him to play), Northern Illinois (Dickens tagged
undisclosed on a CBS injury table Nov 11 with no status; no other report).
Not found: the Saturday 2-hour Big Ten reports (check-in E).

PDF: `report_2026-11-14_saturday.pdf`.

**Check-in E, Saturday 2026-11-14 about 12:50 PM Phoenix.** QB news for the 40
games kicking off at noon Pacific or later. No pick changed in either model.
- Reason updated (`set_nopick.py`, both files), still no pick: Oregon State at
  Boise State. Madsen will start per ESPN College GameDay (RotoWire, Nov 14);
  Oregon State's Atkinson still out.
- Still no pick, nothing settled: USC at Indiana (Cignetti "played it coy" on
  Hoover or Wilson, IndyStar Nov 14; Hoover off the availability report), Florida
  at Kentucky (Philo reported by team sources, Sumrall has not confirmed), Purdue
  at Iowa (no announcement found; Brown "projected"), and the rest as logged.
- Picks stand, checked: Washington (Williams "likely to play" per the Big Ten
  report, nothing newer found), Northern Illinois (Dickens: no designation for
  this game found), Louisiana Tech (Baker "will play", Sun Belt report),
  Southern Miss (John White "the starter going forward", Anderson, SI Nov 6),
  Michigan (Carr), Tennessee (MacIntyre expected, Elko via KBTX Nov 10),
  South Carolina (Sellers, nothing new). No QB news found for the other picked
  teams.
- Not found: the Saturday 2-hour Big Ten reports.

**Check-in F, Sunday 2026-11-15 about 8:40-9:00 AM Pacific.**

Saturday 11-14 graded (`grade_picks.py`, both files; all 55 games final;
Ole Miss at Oklahoma moved to the 11-15 files): **engine 24-10, framework
22-12** (21 no-picks). 70%+ picks: engine 15-4, framework 8-4. Splits (4):
engine 3-1, framework 1-3 (engine right on Iowa State, Missouri State, Oregon;
framework right on Washington). Losses in both models: NC State, Clemson
(Georgia Tech won 20-6), Jacksonville State, LSU (Texas 22-21), Virginia Tech
(Stanford 40-22), New Mexico (UNLV 21-17), South Carolina, North Texas,
Oklahoma State. Off the record (no-pick games): engine 12-9, framework 16-5.

NFL Week 10, QB check: no pick changed in either model.
- Early games (inactives, Browns Wire Nov 15 and FantasyPros): no starting QB
  inactive for the picked teams (Chiefs, Falcons, Texans, Browns, Jaguars,
  Titans, Panthers, Saints, Bills, Jets). Browns inactives include QBs Dillon
  Gabriel and Taylen Green, not Deshaun Watson (a PFT "Watson is inactive"
  piece is from Nov 8, Week 9). Kyler Murray inactive (MIN, already a no-pick).
- Late and night games: no QB on the 49ers or Cowboys final reports (Nov 13);
  no news against Brock Purdy, Dak Prescott, Aaron Rodgers or Joe Burrow (a
  CBS "Purdy inactive again in Week 10" item is from Nov 9, 2025 and was not
  used). Sam Darnold inactive (SEA, already a no-pick). Picks stand.
- Munich game (Patriots at Lions) was under way: Drake Maye was hurt during
  the game; picks were settled at the Friday lock and stay as logged.
- The 5 Week 10 no-picks stand (Ravens' Monday game: final word at check-in G).

College Sunday 11-15, Ole Miss at Oklahoma (11:00 AM Phoenix): Trinidad
Chambliss taken off Ole Miss's report (HottyToddy, Nov 13); John Mateer not on
Oklahoma's report; no newer news after the move to Sunday. Pick stands (Ole
Miss in both models).

Sunday 11-15, noon Phoenix (owner's request): 11-14 college grade re-run and
confirmed (engine 24-10, framework 22-12). Both NFL models re-run into
`/tmp/rerun` for the games not yet started (Seahawks at Raiders, Rams at
Cardinals, 49ers at Cowboys, Steelers at Bengals, Chargers at Ravens): same
picks and no-picks as logged (engine win chances moved 0.1 points at most), so
nothing was merged. No new QB news for the afternoon games. PDF:
`results/report_2026-11-15_nfl-sunday.pdf`.

## College football midweek, 2026-11-17 to 11-20 (Tuesday run, 2026-11-17)

Both models' first runs, straight into `results/`, about 7:20-8:00 AM Pacific
(fresh session, full cache downloaded): engine one date at a time, framework all
four dates. No-picks applied to both with `set_nopick.py`. Engine 2026 out of
sample 298-144 (70%+ 178-51); framework 2026 out of sample 289-153.

Also graded: Sunday 11-15 (Ole Miss at Oklahoma, moved from Saturday):
**engine 0-1, framework 0-1**. Ole Miss (engine 55%) lost 17-24.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Ball State at Ohio (Tue 5:00 PM) | Ohio 76% | Ohio 69% (33-25) |
| Central Michigan at Buffalo (Wed 5:30 PM) | Central Michigan 55% | Central Michigan 58% (27-24) |

The models agree on both picks. Engine 70%+: Ohio.

No pick (both), 10 games:
- Eastern Michigan at Western Michigan (Tue 4:00 PM): Noah Kim (undisclosed
  injury) missed the last two games; no starter named for Tuesday, Kim or "some
  combination of Brogan McCaughey and Jace Stuckey" (Mitten Football, Nov 16).
- Miami (OH) at Kent State (Tue 5:00 PM): David McComb out for the season; Drew
  Bellisari started the last game after Caleb Heavner started 5; starter not
  confirmed.
- Akron at Massachusetts (Wed 5:00 PM): William Watson III (ankle) left hurt vs
  Toledo, status not announced; Logan Inagawa starts if he can't go (VSiN, Nov
  16).
- Rice at Temple (Thu 5:30 PM): Jacurri Brown (ankle) lost the job while hurt;
  Gael Ochoa confirmed QB1 (Crescent City Sports, Nov 12); regular starter out.
- Iowa State at UCF (Fri 4:00 PM): Keyone Jenkins (ankle) out indefinitely (AP,
  Nov 13); Alonza Barnett III started the last 2; no newer update found.
- Bowling Green at Toledo (Fri 5:30 PM): Jay Kastantin (injury) missed the last
  game (MAC availability report via RotoWire, Nov 10); status for Toledo not
  announced; Austin Novosad started.
- Clemson at Duke (Fri 5:30 PM): Tait Reynolds (torn meniscus) out for the
  season (AP, Nov 15); Christopher Vizzina (concussion) out ("so he's out," Dabo
  Swinney, Nov 16); Trent Pearman makes his first start (The State, Nov 16).
- Oregon at Michigan State (Fri 6:00 PM): Alessio Milivojevic (left arm) status
  uncertain, "no update on Les" (Pat Fitzgerald, Nov 16); Cam Fancher
  (aggravated right knee) status also unknown (Detroit News, Nov 16).
- UTEP at Air Force (Fri 6:00 PM): Liam Szarka out; Air Force rotates Kemper
  Hodges and Evan Medders, no starter named (Colorado Springs Gazette, Nov 11);
  UTEP's EJ Colson was out last game. No newer news found.
- New Mexico at Wyoming (Fri 7:00 PM): Tyler Hughes (forearm fracture) out;
  Landon Sims started the last game; no starter named going forward.

Off the record: engine Western Michigan 80%, Miami (OH) 67%, Massachusetts
78%, Rice 57%, UCF 54%, Toledo 87%, Duke 76%, Oregon 77%, Air Force 92%, New
Mexico 73%; framework Western Michigan 74%, Miami (OH) 57%, Massachusetts 84%,
Temple 56%, Iowa State 51%, Toledo 86%, Duke 81%, Oregon 75%, Air Force 92%,
New Mexico 63%.

QB check (news through Tuesday morning):
- Central Michigan (SPLIT): Jadyn Glasser is the season leader in attempts and
  started the last 3; Angel Flores out for the season (earlier reports). SPLIT
  alone keeps the pick.
- Buffalo (LOW ATTEMPTS): Jason Wright, 9 straight starts, no injury news.
- SPLIT with the last starter playing and no injury news: Ohio (Nick Poulos),
  Ball State (Keldric Luster).

**For the next check-ins:** the MAC and Big Ten availability reports come the
day before each game. Today's games kick off at 3:00 and 4:00 PM Pacific, before
the next check-in. Check-in B (Wed): Watson for Massachusetts, Glasser and
Wright; (Thu): Rice and Temple. Check-in C (Fri): Milivojevic/Fancher,
Kastantin, Jenkins, Air Force and Wyoming. A pick comes back only when the
regular starter is confirmed, by re-running both models into `/tmp/rerun` and
merging.

**Tuesday run, second session (same check-in A, about 7:15-8:00 AM Pacific).**
A duplicate run of check-in A graded and ran everything on its own before the
first session's push landed. It got the same grades (Week 10 engine 7-2,
framework 7-2; 11-15 0-1), identical win chances and the same 7 NFL no-picks,
so the files pushed by the first session stand. Differences:
- **Central Michigan at Buffalo (Wed):** the second session would have made it
  a no-pick: Angel Flores, who started 5 of Central Michigan's first 7 games,
  is out for the season (broken bone, surgery; coach Drinkall via Flying C,
  Oct 24; CMU athletics notes, Nov 15), the same situation as Illinois at UCLA
  and Florida State at Pittsburgh (regular starter out for the season). The
  first session kept the pick because Jadyn Glasser, who has started the last
  3, leads the team in attempts (SPLIT alone). Left as logged (Central
  Michigan, engine 55%, a pass on the "What to act on" page); **owner's call**
  which reading of the rule to use going forward.
- Rice at Temple reason extended in both files (`set_nopick.py`): Temple also
  changed QBs: Ajani Sheppard (ankle) did not practice Monday and KC Keeler
  named Jaxon Smolik to start against Rice, not going forward (Philadelphia
  Inquirer, Nov 16). Still a no-pick.

**Midweek check (B), Wednesday 2026-11-18, about 3:50 PM Pacific (games kick
off 4:00 and 4:30 PM).** No pick changes.
- Akron at Massachusetts stays a no-pick; reason updated in both files
  (`set_nopick.py`): William Watson III (undisclosed injury) ruled out on the
  MAC availability report (RotoWire, Nov 18); regular starter out, Logan
  Inagawa expected to start.
- Central Michigan at Buffalo: pick stands (Central Michigan, engine 55%, a
  pass). Jadyn Glasser starts, Jason Wright for Buffalo; no injury news for
  either (TheSpread preview, Nov 18). The Angel Flores question from the
  Tuesday run is still the owner's call.
- NFL Thursday, Colts at Texans: the Week 11 injury report (NFL.com) gives no
  designation to Daniel Jones or C.J. Stroud; Colts "sticking with Daniel
  Jones" (NBC Sports, Nov 16). Texans pick stands (engine 65%, framework 75%).
  Inactives checked Thursday.

**Midweek check (B), Thursday 2026-11-19, about 3:55 PM Pacific.** No pick changes.
- NFL Thursday, Colts at Texans: Daniel Jones and C.J. Stroud listed as the
  starters with no injury designation (Bolavip QB depth charts, Nov 19, 6:15 PM
  ET; NFL.com Week 11 preview). The official inactive lists (due 6:45 PM ET)
  weren't found in any source reached; neither QB was in any injury news. Texans
  pick stands (engine 65%, framework 75%).
- Rice at Temple stays a no-pick in both models with its logged reason (Temple:
  Ajani Sheppard replaced by Jaxon Smolik for this game; Rice: Jacurri Brown out
  of the job). No news changes either part.

**Friday lock (C), 2026-11-20, about 1:40-2:00 PM Pacific: QB check for
today's 6 games.** All 6 stay no-picks in both models; reasons updated with
`set_nopick.py` where Friday news added detail. No pick came back.
- Iowa State at UCF: Keyone Jenkins (ankle) status not announced; UCF goes with
  Alonza Barnett III tonight (247Sports, Nov 20). Regular starter out.
- Bowling Green at Toledo: Jay Kastantin's status for Toledo has not been
  publicly reported (TheSpread, Nov 20); Austin Novosad started the last game.
- Clemson at Duke: unchanged (Reynolds out for the season, Vizzina out; Trent
  Pearman starts).
- Oregon at Michigan State: Alessio Milivojevic (left arm) ruled out (Lansing
  State Journal via Yahoo, Nov 18); Cam Fancher (knee) questionable; starter
  not named.
- UTEP at Air Force: Liam Szarka out for the season; Evan Medders questionable
  (Athlon, Nov 20), Kemper Hodges next; UTEP's EJ Colson Jr. still out, Raymond
  Moore III starts.
- New Mexico at Wyoming: Tyler Hughes (forearm fracture) out; Landon Sims
  starts again (PokesNews, Nov 20). Regular starter out.

## College football Saturday 2026-11-21 (check-in D, engine and framework)

Check-in D, Saturday 2026-11-21, about 6:40-7:30 AM Pacific (fresh session,
full cache downloaded). Engine first run straight into `results/`
(`cfb_2026-11-21_picks.csv`, `_qbs.csv`); framework first run straight into
`results/` (`prompt_cfb_2026-11-21_picks.csv`; it used each team's last
starter, which matches every picked team below). QB check: all 61 flagged teams
plus injury news for every team in the 54 FBS-vs-FBS games, news through
Saturday morning. No-picks applied to both with `set_nopick.py`. Splits in bold.

**Midweek graded (11-17 to 11-20): engine 1-1, framework 1-1** (same picks).
Ohio over Ball State (Tue, 76%) won 35-28; Central Michigan at Buffalo (Wed,
55%) lost 21-40. Thursday's and Friday's 7 games were all no-picks (off the
record in the PDF).

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| BYU at Kansas (10:00 AM) | BYU 65% | BYU 66% (BYU 29 - Kansas 22) |
| Wake Forest at Georgia Tech (10:00 AM) | Wake Forest 88% | Wake Forest 90% (Wake Forest 40 - Georgia Tech 18) |
| Vanderbilt at Florida (10:00 AM) | Florida 74% | Florida 68% (Florida 31 - Vanderbilt 24) |
| Colorado at Cincinnati (10:00 AM) | **Colorado 52%** | **Cincinnati 55% (Cincinnati 30 - Colorado 28)** |
| Syracuse at Boston College (10:00 AM) | Boston College 57% | Boston College 53% (Boston College 27 - Syracuse 26) |
| East Carolina at Army (10:00 AM) | **Army 56%** | **East Carolina 73% (East Carolina 34 - Army 24)** |
| Memphis at Navy (10:00 AM) | **Navy 51%** | **Memphis 76% (Memphis 37 - Navy 26)** |
| Charlotte at Tulsa (12:00 PM) | Tulsa 95% | Tulsa 90% (Tulsa 36 - Charlotte 15) |
| Missouri State at Jacksonville State (12:00 PM) | Jacksonville State 74% | Jacksonville State 68% (Jacksonville State 31 - Missouri State 24) |
| UL Monroe at App State (12:30 PM) | App State 70% | App State 63% (App State 29 - UL Monroe 24) |
| Coastal Carolina at Louisiana (1:00 PM) | Louisiana 78% | Louisiana 74% (Louisiana 31 - Coastal Carolina 21) |
| Delaware at New Mexico State (1:00 PM) | **Delaware 51%** | **New Mexico State 58% (New Mexico State 27 - Delaware 23)** |
| Arkansas at Texas (1:30 PM) | Texas 86% | Texas 76% (Texas 27 - Arkansas 16) |
| Texas Tech at Baylor (1:30 PM) | Texas Tech 55% | Texas Tech 50% (Texas Tech 26 - Baylor 25) |
| NC State at Florida State (1:30 PM) | Florida State 72% | Florida State 52% (Florida State 32 - NC State 31) |
| Northern Illinois at North Dakota State (2:00 PM) | North Dakota State 93% | North Dakota State 94% (North Dakota State 39 - Northern Illinois 12) |
| Georgia Southern at Troy (2:00 PM) | Georgia Southern 76% | Georgia Southern 80% (Georgia Southern 31 - Troy 18) |
| Washington State at Texas State (4:00 PM) | Texas State 81% | Texas State 79% (Texas State 35 - Washington State 22) |
| Virginia Tech at Miami (5:00 PM) | Miami 91% | Miami 75% (Miami 34 - Virginia Tech 24) |
| Arkansas State at Louisiana Tech (5:00 PM) | Louisiana Tech 88% | Louisiana Tech 87% (Louisiana Tech 37 - Arkansas State 18) |
| SMU at Notre Dame (5:30 PM) | Notre Dame 90% | Notre Dame 78% (Notre Dame 35 - SMU 22) |
| Kentucky at Missouri (5:30 PM) | Missouri 61% | Missouri 71% (Missouri 30 - Kentucky 21) |
| Stanford at California (5:30 PM) | **California 51%** | **Stanford 50% (Stanford 27 - California 26)** |
| Colorado State at Fresno State (5:30 PM) | Fresno State 82% | Fresno State 80% (Fresno State 41 - Colorado State 28) |
| UTSA at UAB (6:00 PM) | UTSA 67% | UTSA 60% (UTSA 28 - UAB 24) |
| Hawai'i at Nevada (8:30 PM) | Nevada 73% | Nevada 70% (Nevada 29 - Hawai'i 20) |

26 picks in both models, 32 no-picks. Splits (5): Colorado/Cincinnati,
Army/East Carolina, Navy/Memphis, Delaware/New Mexico State, California/Stanford
(engine first). All splits are engine picks under 60% (pass).

No pick (both; full reasons with sources in both picks files and the PDF):
- Ohio State at Nebraska (10:00 AM): Julian Sayin (injury suffered Oct 17 at Indiana) out for the season per Ryan Day (Fox Sports, Oct 20); Luke Fahey, the fill-in, has started the last 3; regular starter out
- Wofford at Ole Miss (10:00 AM): not enough play-by-play this season: Wofford
- Northwestern at Minnesota (10:00 AM): Aidan Chiles (upper body) out for a 3rd straight week (Pete Thamel/ESPN via ClutchPoints, Nov 18); Nicco Marchiol expected to fill in, not officially named; regular starter out
- Wisconsin at Purdue (10:00 AM): Ryan Hopkins listed questionable on the initial availability report (SI, Nov 19); Colton Joseph (started the first 8, 'banged up' Nov 13) starts if Hopkins can't; starter not confirmed
- North Texas at Tulane (10:00 AM): Tayven Jackson (upper-body injury, Nov 14 at UTSA) out for the rest of the regular season (Dallas Sports Journal, Nov 17); Chris Jimerson Jr. makes his first start (Yahoo Sports, Nov 20); regular starter out
- North Carolina at Virginia (10:30 AM): Billy Edwards Jr. (injury, left the Nov 14 game) questionable on the ACC availability report (Nov 18); true freshman Travis Burgess could start (SI All Tar Heels, Nov 19); starter not confirmed
- Houston at West Virginia (11:00 AM): Conner Weigman (undisclosed injury from the Colorado game) questionable, final report due 90 minutes before kickoff (Houston Chronicle via Yahoo, Nov 21); starter not confirmed
- Tennessee Tech at Mississippi State (11:00 AM): not enough play-by-play this season: Tennessee Tech
- Western Kentucky at Liberty (11:00 AM): QB job split: Rodney Tisdale Jr. started Nov 14 and was replaced by Brock Glenn in the 3rd quarter (BG Daily News, Nov 14); Tyson Helton: 'It's going to take both these guys' (WKU Herald); no starter named
- Chattanooga at Alabama (12:00 PM): not enough play-by-play this season: Chattanooga
- Middle Tennessee at Sam Houston (12:00 PM): Landyn Locke aggravated a lower-leg injury vs Kennesaw State Nov 14, availability 'once again uncertain' (Athlon); projected but not confirmed (MTSU Sidelines, Nov 20); starter not confirmed
- Iowa at Illinois (12:30 PM): Katin Houser (broken nose, surgery) 'not likely to play Saturday' per Bret Bielema (Field Level Media, Nov 21); Carson Boyd likely makes his first start; regular starter out
- South Florida at Florida Atlantic (12:30 PM): Michael Van Buren Jr. (undisclosed) ruled out the last 2 games on the American availability report (RotoWire, Nov 6, Nov 12), still listed questionable (RotoWire); Luke Kromenhoek the fill-in; regular starter out or not confirmed
- Florida International at Kennesaw State (1:00 PM): Rickie Collins (undisclosed) did not play last game (RotoWire, Nov 15), questionable (Athlon, Nov 21); Landon Varnes the fill-in; starter not named
- UCLA at Michigan (1:30 PM): Whittingham called an open competition (Nov 16); Bryce Underwood reported to start over Tommy Carr, who started the last 4 (Matt Zenitz via RotoWire, Nov 21), not announced by the team. UCLA: Nico Iamaleava (knee) out for the season (247Sports, Nov 20); Ty Dieffenbach starts
- Indiana at Washington (1:30 PM): Josh Hoover (upper body) still recovering ('looking better every day', Cignetti); Grant Wilson started last game but has not been named the starter (Hoosiers On SI, Nov 20); starter not confirmed
- LSU at Tennessee (1:30 PM): George MacIntyre (right knee/ankle, hurt Nov 14) a game-time decision vs Faizon Brandon (On3's Pete Nakos via Saturday Down South, Nov 20); starter not confirmed
- Samford at Auburn (1:30 PM): not enough play-by-play this season: Samford
- Rutgers at Penn State (1:30 PM): Dylan Lonergan (head) doubtful on the Big Ten availability report (RotoWire, Nov 20); fill-in AJ Surace questionable with three broken ribs (Onward State, Nov 20); starter not confirmed
- Old Dominion at UConn (1:30 PM): Ricky Rahne would not name a starter between Jaxon Potter (started the last 3) and Quinn Henicle (WTKR, Nov 17); starter not confirmed
- Texas A&M at Oklahoma (1:45 PM): Marcel Reed (not injured) expected to be benched for Brady Hart's first start, per sources (ESPN, Nov 21); not announced by the team; starter not confirmed
- Georgia State at Marshall (2:00 PM): Cameran Brown (undisclosed) doubtful; Ayden Pereira likely starts (Last Word on Sports, Nov 20); regular starter out. Marshall: Khalil Wilkins (ankle) status unannounced, Carlos Del Rio-Wilson and Zion Turner available, no starter named (WV MetroNews, Nov 18)
- South Alabama at Southern Miss (2:00 PM): QB changed (Bishop Davenport started the last 2 after Jared Hollins started the 6 before); no starter named, job unsettled (RotoWire, Nov 15)
- Maryland at USC (4:15 PM): Malik Washington (left knee) questionable on the Big Ten availability report (RotoWire Nov 18; Yahoo Nov 20); Cardell Williams starts if he can't; starter not confirmed
- Arizona at Kansas State (5:00 PM): Avery Johnson out long-term ('outside chance' he returns this season, Collin Klein, KCTV5 Nov 3), Jacob Knuth also hurt; Dillon Duff the fill-in for a 3rd start (Field Level Media, Nov 18); regular starter out
- UNLV at San José State (5:00 PM): Daniel Rolovich, who had taken the job, re-aggravated an undisclosed injury vs Air Force (Mercury News via RotoWire, Nov 17); Luke Weaver fills in; regular starter out
- Georgia at South Carolina (5:30 PM): QB changed last game (Cutter Woods started; LaNorris Sellers (ankle) started the 9 before); Sellers off the SEC availability reports but sat last week while listed available; Shane Beamer has not named him the starter (Yahoo, Nov 20)
- Pittsburgh at Louisville (5:30 PM): Mason Heintschel (torn ACL) out for the season (247Sports, Nov 12); Corey Dailey the fill-in, no starter announced for Louisville; regular starter out
- Utah at TCU (7:00 PM): Jaden Craig (ankle) doubtful on Friday's Big 12 availability report; Adam Schobel expected to make his first start (Pete Thamel/ESPN via ClutchPoints, Nov 21); regular starter out
- San Diego State at Boise State (7:30 PM): QB changed (Stone Saunders has started the last 4 after Jayden Denegal's injury); Denegal now cleared and Saunders reported to keep the job (Idaho Press, Nov 18), not announced by the team; starter not confirmed
- Oklahoma State at Arizona State (8:15 PM): Drew Mestemaker (right shoulder) questionable on the Big 12 availability report (Arizona Sports, Nov 20); starter not confirmed. Arizona State: Mikey Keene (knee) out, Jake Fette the fill-in for a 4th start; regular starter out
- Utah State at Oregon State (8:30 PM): Braden Atkinson (throwing hand) ruled out on the availability report; Maalik Murphy expected, not named (Cache Valley Daily, Nov 20). Utah State: McCae Hillstead has started the last 3 over season leader Grady Brosterhous, reason not found (Deseret News, Nov 13)

Judgment calls for the owner:
- San Diego State at Boise State: no pick. Jayden Denegal (season leader) is
  cleared and Stone Saunders reportedly kept the job (Idaho Press), but the team
  hasn't announced it.
- San Jose State: no pick, treating Daniel Rolovich (who took the job from Luke
  Weaver, then got hurt) as the regular starter. Weaver leads in attempts; on the
  other reading the pick (UNLV 60%) would stand.
- UCLA: Nico Iamaleava out for the season with Ty Dieffenbach now 5 straight
  starts (the same question as Central Michigan / Angel Flores on 11-17). The
  game is a no-pick on Michigan's QB change regardless.
- Picks kept: Nevada (Jeff Choate named AJ Bianco the starter with Carter Jones
  healthy, "not ready to take over"); Texas Tech (Thomas Castellanos made QB1
  over a healthy Will Hammond, Oct 31); Washington State (Owen Eshelman named
  starter Oct 12, coaching decision); Georgia Tech (LOW ATTEMPTS: Alberto
  Mendoza has started every game, rotating with Grady Adamson); East Carolina
  (SPLIT, Emory Williams started the last 2, no news of a change).

**For check-in E (11:50 AM):** Houston (Weigman, final report 90 minutes
before kickoff), Tennessee (MacIntyre game-time decision), Maryland (Malik
Washington), Oklahoma State (Mestemaker), Indiana (Hoover), South Carolina
(Sellers), Rutgers, Michigan, Texas A&M, TCU, plus the Big Ten 2-hour reports.
A pick comes back only when the regular starter is confirmed (re-run both into
`/tmp/rerun`, then `merge_rerun.py`).

### Check-in E, Saturday 2026-11-21 (about 11:55 AM-12:20 PM Pacific)

QB news checked for both teams in the 35 games kicking off at noon Pacific or
later. **No pick changed in either model**: no new no-picks (every picked team's
assumed starter has no injury or status news) and no pick came back (no
no-pick team's regular starter was confirmed). The noon Pacific games (Coastal
Carolina at Louisiana, Delaware at New Mexico State) kicked off as the check
started; nothing new was found for them.

No-pick reasons corrected or updated in both files with `set_nopick.py`
(several morning reasons named the wrong team):
- Texas A&M at Oklahoma: the Marcel Reed / Brady Hart news is Texas A&M's (Oklahoma's John Mateer has no news).
- Rutgers at Penn State: Lonergan and Surace are Rutgers QBs; both listed available on the game-day Big Ten report, Surace reported to start, not announced.
- Old Dominion at UConn: the unnamed starter (Potter / Henicle) is Old Dominion's.
- Georgia State at Marshall: Cameran Brown now ruled out; Marshall's Khalil Wilkins out for the season, no starter named.
- Maryland at USC: Malik Washington is Maryland's QB; still questionable, the 2-hour report comes after this check.
- Pittsburgh at Louisville: Mason Heintschel is Pitt's QB (out for the season); Holden Geriner questionable, Corey Dailey if not.
- San Diego State at Boise State: the Saunders / Denegal question is San Diego State's (Boise's Maddux Madsen is off the report).

Still open after this check (no pick stands; final reports come later):
Maryland (Big Ten 2-hour report), Oklahoma State (Mestemaker, 90-minute
report), Pitt (Geriner), Tennessee (MacIntyre game-time decision), Indiana
(Hoover), South Carolina (Sellers available but not named), Michigan
(Underwood reported, not announced), TCU (Schobel expected, Craig doubtful).

### Saturday 2026-11-21 graded (check-in F, Sunday 2026-11-22)

All 58 games final (`grade_picks.py`, both files): **engine 22-4, framework
23-3** (32 no-picks). 70%+ picks: engine 15-1, framework 14-1. Splits (5):
engine 2-3, framework 3-2 (engine right on Navy and Delaware; framework right
on Cincinnati, East Carolina and Stanford). Lost in both models: Florida State
(NC State won 28-10). Off the record (no-pick games with a number): engine
17-11, framework 20-8.

## College football midweek, 2026-11-24 to 11-27 (Tuesday run, 2026-11-24)

Both models' first runs, straight into `results/`, about 7:40-9:00 AM Pacific:
engine one date at a time (11-24, 11-26, 11-27), framework all three dates.
No-picks applied to both with `set_nopick.py`. Thanksgiving week: Friday 11-27
is a full slate (13 games); it gets its QB check again at the Friday lock (C).

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Nebraska at Iowa (Fri 10:00 AM) | **Iowa 53%** | **Nebraska 50%** |
| Tulsa at UTSA (Fri 10:00 AM) | **UTSA 57%** | **Tulsa 58%** |
| Buffalo at Akron (Fri 10:00 AM) | **Akron 57%** | **Buffalo 58%** |
| Toledo at Ohio (Fri 10:00 AM) | Toledo 51% | Toledo 67% |
| Florida at Florida State (Fri 1:30 PM) | Florida 63% | Florida 60% |

The models agree on 2 of 5 picks (Toledo, Florida); split on Iowa/Nebraska,
UTSA/Tulsa and Akron/Buffalo. No engine pick reaches 70%.

No pick (both), 11 games:
- Kent State at Eastern Michigan (Tue 5:00 PM): Noah Kim (undisclosed injury)
  has missed 3 straight games, status uncertain (CBS Sports, Nov 24); starter
  not named (Brogan McCaughey expected, VSiN, Nov 23; a Nov 17 report had Jace
  Stuckey starting).
- Miami (OH) at Western Michigan (Tue 5:00 PM): Caleb Heavner (hurt Nov 10) was
  "targeting a return" for this game (RotoWire, Nov 17), no status since; Drew
  Bellisari started the last 2; starter not confirmed (David McComb out for the
  season).
- TCU at Texas Tech (Thu 6:00 PM): Jaden Craig (ankle) ruled out; Adam Schobel
  starts (Yahoo Sports, Nov 24).
- Mississippi State at Ole Miss (Fri 10:00 AM): Kamario Taylor (foot surgery)
  out for the season; starter not named, Parker Puckett or AJ Swann (foot,
  day-to-day), "still kind of being decided" (Jeff Lebby; Yahoo, Nov 24).
- App State at South Alabama (1:00 PM): job unsettled, Bishop Davenport started
  the last 3 and Jared Hollins (6 starts before) is still competing (RotoWire);
  no starter named.
- Temple at Memphis (1:30 PM): starter undecided; Ajani Sheppard (ankle) still
  nursing the injury, Jaxon Smolik started the last game (Inquirer, Nov 23).
- North Dakota State at San José State (1:30 PM): Daniel Rolovich
  (re-aggravated injury) missed the last game; Luke Weaver started; starter not
  confirmed (RotoWire, Nov 23).
- Air Force at New Mexico (2:30 PM): Liam Szarka out for the season; Kemper
  Hodges (foot) "out for a while" (Denver Gazette, Nov 20); starter not named
  (Evan Medders or Howard Fisher IV).
- Texas at Texas A&M (5:30 PM): Marcel Reed (not injured) benched for Brady Hart
  last game; starter not decided, "No, not sure yet" (Mike Elko; Yahoo, Nov 24).
- Minnesota at Wisconsin (5:30 PM): starter not declared; Colton Joseph started
  last game, Ryan Hopkins back from the concussion protocol, "We're not gonna
  make any declarations right this minute" (Luke Fickell; Yahoo, Nov 23).
- West Virginia at Utah (7:00 PM): Michael Hawkins Jr. (ankle, deep bone
  bruise) uncertain, "I don't know if Mike can go this weekend or not" (Rich
  Rodriguez; SI, Nov 24); Scotty Fox Jr. next.

Off the record: engine Eastern Michigan 66%, Western Michigan 60%, Texas Tech
72%, Ole Miss 85%, South Alabama 52%, Memphis 91%, North Dakota State 74%, New
Mexico 69%, Texas 79%, Wisconsin 75%, Utah 95%.

QB check (news through Tuesday morning):
- Akron (CHANGE): Cibastian Broughton, the Week 1 starter, was named the
  starter after returning from his knee injury (Brett McMurphy via RotoWire, Nov
  3) and has started 3 straight; Brayden Roggow not injured. A named starter
  going forward: pick stands.
- Buffalo (LOW ATTEMPTS): Jason Wright, healthy (6 completions for 152 yards in
  a 40-21 win); Elijah Holmes out for the season. Pick stands.
- Ohio (LOW ATTEMPTS): Nick Poulos left for one drive vs Ball State and came
  back to finish; no injury reported (The Post, Athens). Pick stands; recheck
  Friday.
- Iowa (SPLIT): Hank Brown, healthy, 9 of 11 starts (Iowa notes, Nov 23).
- Florida (SPLIT): Aaron Philo, "full health" (Beatline, Nov 22); Florida State's
  Ashton Daniels named the starter by interim coach Rick Stockstill.
- Tulsa (SPLIT): Baylor Hayes, no injury news. UTSA, Toledo, Nebraska: no QB
  injury news.
- New Mexico (CHANGE): Luke Moga replaced Toa Fa'avae on a coaching decision and
  "should start again" (RotoWire, Nov 23); the game is a no-pick on Air Force
  anyway.
- Texas Tech: Thomas Castellanos cleared after a Nov 14 scare and played the
  full Baylor game; the game is a no-pick on TCU.

**For the next check-ins:** Thursday (B): TCU-Texas Tech (Craig out; a pick
comes back only if he's cleared). Friday lock (C): all 13 Friday games, above
all Wisconsin (Fickell's call), Texas A&M, Mississippi State, Temple, San José
State, West Virginia, Air Force and South Alabama; Big Ten availability reports
for Nebraska-Iowa and Minnesota-Wisconsin. The Friday games kick off at 10 AM
Phoenix, before the Friday lock: their final check falls to whichever check-in
runs Friday morning, or the owner can ask for one.

## College football Saturday 2026-11-28 (check-in D, engine and framework)

Check-in D, Saturday 2026-11-28, about 6:40-7:10 AM Pacific (fresh session,
full cache downloaded). Engine first run straight into `results/`
(`cfb_2026-11-28_picks.csv`, `_qbs.csv`); framework first run straight into
`results/` (`prompt_cfb_2026-11-28_picks.csv`; it used each team's last
starter, which matches every picked team below). QB check: all 68 flagged teams
plus injury news for every team in the 53 games, news through Saturday morning.
No-picks applied to both with `set_nopick.py`. Splits in bold.

**Midweek graded (11-24 to 11-27): engine 4-1, framework 3-2.** Tuesday and
Thursday (3 games) were all no-picks. Friday: Iowa 31-7 over Nebraska (engine
W, framework L), UTSA 28-22 over Tulsa (engine W, framework L), Buffalo 17-9 at
Akron (engine L, framework W), Toledo 34-31 at Ohio (both W), Florida 26-10 at
Florida State (both W). The 8 Friday no-picks are off the record in the PDF.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Boston College at Miami (10:00 AM) | Miami 93% | Miami 87% (Miami 38 - Boston College 19) |
| Louisville at Kentucky (10:00 AM) | Louisville 65% | Louisville 76% (Louisville 35 - Kentucky 23) |
| Navy at Charlotte (10:00 AM) | Navy 90% | Navy 68% (Navy 33 - Charlotte 26) |
| Central Michigan at Ball State (10:00 AM) | **Ball State 50%** | **Central Michigan 51% (Central Michigan 29 - Ball State 28)** |
| Louisiana Tech at Georgia Southern (10:00 AM) | Georgia Southern 56% | Georgia Southern 57% (Georgia Southern 27 - Louisiana Tech 24) |
| LSU at Arkansas (10:45 AM) | LSU 87% | LSU 88% (LSU 33 - Arkansas 13) |
| UCF at Colorado (12:00 PM) | Colorado 61% | Colorado 58% (Colorado 27 - UCF 24) |
| Army at Rice (12:00 PM) | **Rice 50%** | **Army 52% (Army 32 - Rice 31)** |
| Coastal Carolina at James Madison (12:00 PM) | James Madison 87% | James Madison 83% (James Madison 34 - Coastal Carolina 18) |
| Liberty at Missouri State (12:00 PM) | Liberty 86% | Liberty 80% (Liberty 33 - Missouri State 19) |
| New Mexico State at Middle Tennessee (12:00 PM) | **Middle Tennessee 51%** | **New Mexico State 58% (New Mexico State 28 - Middle Tennessee 25)** |
| Virginia at Virginia Tech (1:00 PM) | Virginia Tech 53% | Virginia Tech 56% (Virginia Tech 28 - Virginia 26) |
| Troy at Arkansas State (1:00 PM) | **Arkansas State 54%** | **Troy 52% (Troy 27 - Arkansas State 26)** |
| Duke at Wake Forest (1:30 PM) | Wake Forest 89% | Wake Forest 80% (Wake Forest 36 - Duke 22) |
| Cincinnati at BYU (1:30 PM) | BYU 87% | BYU 81% (BYU 36 - Cincinnati 22) |
| SMU at Stanford (1:30 PM) | SMU 73% | SMU 68% (SMU 33 - Stanford 25) |
| Penn State at Maryland (1:30 PM) | Penn State 54% | Penn State 57% (Penn State 28 - Maryland 25) |
| Jacksonville State at Delaware (1:30 PM) | **Delaware 55%** | **Jacksonville State 52% (Jacksonville State 30 - Delaware 29)** |
| Oklahoma at Missouri (2:15 PM) | Missouri 50% | Missouri 58% (Missouri 25 - Oklahoma 22) |
| Boise State at Colorado State (4:00 PM) | Boise State 87% | Boise State 84% (Boise State 44 - Colorado State 28) |
| Kansas at Oklahoma State (4:15 PM) | Oklahoma State 67% | Oklahoma State 62% (Oklahoma State 30 - Kansas 25) |
| Washington at Oregon (5:30 PM) | Oregon 77% | Oregon 63% (Oregon 28 - Washington 23) |
| Nevada at UNLV (7:00 PM) | UNLV 58% | UNLV 61% (UNLV 26 - Nevada 22) |
| Texas State at Utah State (7:30 PM) | Texas State 70% | Texas State 64% (Texas State 30 - Utah State 24) |

24 picks in both models, 29 no-picks. Splits (5): Ball State/Central
Michigan, Rice/Army, Middle Tennessee/New Mexico State, Arkansas State/Troy,
Delaware/Jacksonville State (engine first); all are engine picks under 60%
(pass). Engine 70%+ (act on): Miami 93%, Navy 90%, Wake Forest 89%, LSU 87%,
James Madison 87%, BYU 87%, Boise State 87%, Liberty 86%, Oregon 77%, SMU 73%.

No pick (both; full reasons in both picks files and the PDF):
- Notre Dame at Syracuse (10:00 AM): Steve Angeli (shoulder) ruled out vs Notre Dame by Fran Brown; Malachi Nelson makes his 3rd start as the fill-in (Yahoo Sports, Nov 23; Daily Orange); regular starter out
- Michigan at Ohio State (10:00 AM): Julian Sayin (fractured throwing elbow, Oct 17) listed out, 5th straight missed game (Eleven Warriors availability report, Nov 25); Luke Fahey the fill-in; regular starter out. Michigan: Bryce Underwood (hamstring) questionable, expected to play 'barring a setback' (Thamel via ClickOnDetroit, Nov 26); not confirmed
- NC State at North Carolina (10:00 AM): Billy Edwards Jr. (injury, Nov 14) questionable on the ACC availability report (RotoWire, Nov 26); Belichick left the starter open (Chatham Journal, Nov 25); Travis Burgess starts if he can't; starter not confirmed
- UConn at Wyoming (10:00 AM): Tyler Hughes (fractured right forearm) missed 2 straight, doubtful vs UConn; Landon Sims the fill-in (Athlon; Samuel Burkett, Nov 26); regular starter out
- Illinois at Northwestern (10:30 AM): Katin Houser (throwing hand, Nov 21) ruled out on the Big Ten availability report; Carson Boyd expected to start (News-Gazette, Nov 27); regular starter out. Northwestern: Aidan Chiles (upper body) out a 4th straight game, Nicco Marchiol the fill-in (Yahoo, Nov 26); regular starter out
- Florida Atlantic at East Carolina (11:00 AM): Mitch Griffis (concussion, out since Nov 14) questionable this week (RotoWire, Nov 23); Emory Williams expected to start as the fill-in; starter not confirmed
- Kennesaw State at Western Kentucky (11:00 AM): Rickie Collins (undisclosed, hurt Nov 7) has missed 3 games and is questionable again; Landon Varnes the expected fill-in (RotoWire, Nov 21; cfbanalytics tracker); regular starter out or not confirmed
- Marshall at UL Monroe (11:00 AM): QB changed last game (Austin Carlisle started over Aidan Armenta, who started the 7 before; Armenta not injured); no coach statement naming a starter, split expected to continue (RotoWire; WV MetroNews, Nov 28); starter not named
- Southern Miss at Old Dominion (11:00 AM): Ricky Rahne has not named a starter between Jaxon Potter (last 4 starts) and Quinn Henicle (WTKR, Nov 17); they split snaps vs UConn; Henicle probable on the Sun Belt report (RotoWire, Nov 25); starter not confirmed
- Kansas State at Iowa State (12:00 PM): Avery Johnson (lower leg, Oct 17) still out; fill-in Dillon Duff questionable on the Big 12 availability report (RotoWire, Nov 25), 'day-to-day' per Collin Klein (Nov 27); regular starter out, fill-in not confirmed
- Louisiana at Georgia State (12:00 PM): Cameran Brown (undisclosed, Oct 24) has missed 4 straight, questionable on the Sun Belt availability report (RotoWire, Nov 25); Ayden Pereira the fill-in; regular starter out or not confirmed
- Sam Houston at Florida International (12:00 PM): Landyn Locke (leg injury) off the depth chart; Mason Holtzclaw named to start vs FIU (Fobbs Talks Ball, Nov 27); regular starter out
- South Carolina at Clemson (1:00 PM): Tait Reynolds (knee, Nov 14) out for the season and Christopher Vizzina (concussion) out (Swinney; Yahoo, Nov 23); Trent Pearman the fill-in; regular starter out
- Georgia Tech at Georgia (1:30 PM): Alberto Mendoza a game-time decision per Brent Key; Grady Adamson (collarbone) out; Graham Knowles the alternative (SI; AP, Nov 24); starter not confirmed
- USC at UCLA (1:30 PM): Ty Dieffenbach (hip) questionable on the Big Ten availability report (Yahoo, Nov 27); Madden Iamaleava took first-team reps; Nico Iamaleava out for the season; starter not confirmed
- Tulane at South Florida (1:30 PM): Michael Van Buren Jr. (undisclosed, Oct 31) ruled out Nov 6 and 12, no news of a return (RotoWire); Luke Kromenhoek 'probably' starts as the fill-in (Yahoo, Nov 25); regular starter out or not confirmed
- UTEP at Northern Illinois (1:30 PM): EJ Colson Jr. (opening starter, undisclosed injury) out on the Mountain West availability report (RotoWire, Nov 26); Raymond Moore III starts while Colson is hurt (RotoWire, Nov 17); regular starter out
- Massachusetts at Bowling Green (1:30 PM): Pop Watson III (ankle) won't play, 'We'll obviously start Logan' (Joe Harasymiak; Daily Hampshire Gazette, Nov 25); regular starter out. Bowling Green: Jay Kastantin (undisclosed) out the last 2 games (RotoWire, Nov 20), status 'still unclear' (Athlon); Austin Novosad the fill-in; not confirmed
- UAB at North Texas (2:00 PM): Tayven Jackson (shoulder fractures, Nov 14) out or doubtful; fill-in Chris Jimerson Jr. (knee) out for the year; no starter named, WR James Tyre expected at QB (Denton Record-Chronicle, Nov 26); regular starter out
- Michigan State at Rutgers (2:15 PM): Alessio Milivojevic (left arm) out a 2nd straight game, Cam Fancher questionable; Kayd Coffman in line to start (MLive/Lansing State Journal via ByteWire, Nov 28); regular starter out. Rutgers: Dylan Lonergan probable, AJ Surace questionable, starter not confirmed (RotoWire, Nov 25)
- San Diego State at Washington State (4:30 PM): QB changed: Stone Saunders has started since Jayden Denegal's ankle injury (Oct 17); Lewis called it day-to-day (SI, Nov 10); Saunders reported to keep the job (Idaho Press, Nov 18), not announced by the team; starter not confirmed
- Tennessee at Vanderbilt (5:00 PM): QB changed last game (Faizon Brandon started vs LSU for the injured George MacIntyre); MacIntyre off the SEC availability report and reported to start (On3 via Saturday Down South, Nov 27), not announced by the team; starter not confirmed
- Purdue at Indiana (5:00 PM): QB changed (Grant Wilson started the last 2); Josh Hoover, off the injury report, reported to start by ESPN's Pete Thamel (Athlon, Nov 28), Cignetti has not named a starter publicly; starter not confirmed
- Auburn at Alabama (5:30 PM): Byrum Brown (undisclosed, missed last game) upgraded to probable and expected to start (On3's Pete Nakos; Yahoo, Nov 28); final SEC report due by 5 PM CT; Tristan Ti'a started last game; starter not confirmed
- Pittsburgh at California (5:30 PM): Mason Heintschel (torn ACL) out for the season (247Sports, Nov 12); Holden Geriner starts 'if healthy', else Corey Dailey (SI; TribLive, Nov 27); regular starter out
- Arizona State at Arizona (7:00 PM): Mikey Keene (knee) out; Jake Fette starts in his place for a 5th straight game (Arizona Daily Star, Nov 24); regular starter out
- Baylor at Houston (7:30 PM): Conner Weigman (throwing shoulder, missed the West Virginia game) upgraded to probable; final availability report 90 minutes before kickoff (Houston Chronicle via Yahoo, Nov 28); Keisean Henderson started last game; starter not confirmed
- Oregon State at Fresno State (8:00 PM): Braden Atkinson (right hand) out a 3rd straight game (RotoWire, Nov 23; GV Wire, Nov 27); Maalik Murphy the fill-in; regular starter out
- Sacramento State at Hawai'i (9:00 PM): Micah Alejado (knee) out for the finale; Bjorn Jurgensen makes his first start (KHON2; West Hawaii Today, Nov 25-26); regular starter out. Sacramento State: Jackson Sharman (hurt Nov 4) likely out again (WagerTalk, Nov 28); Brian Salazar Jr. the fill-in; regular starter out

Judgment calls for the owner:
- Indiana and Tennessee: no pick. Both regular starters (Josh Hoover, George
  MacIntyre) are off the availability reports and reported to start (Thamel;
  On3), but neither team has announced it, the same standard as Michigan /
  Underwood and Rutgers / Surace last week. Check-in E can bring them back if
  the teams confirm (both kick off 4:00-5:00 PM Phoenix).
- East Carolina: no pick. Emory Williams leads in attempts (SPLIT only), but
  his last 3 starts filled in for Mitch Griffis (concussion), now questionable.
- UTEP: no pick. Raymond Moore III leads in attempts (SPLIT only) but starts
  while EJ Colson Jr. (the opening starter) is hurt. On the other reading the
  engine pick (Northern Illinois 69%) would stand.
- Picks kept: Rice (CHANGE: Jacurri Brown, healthy, moved to receiver; Gael
  Ochoa the starter, a coaching decision); James Madison (CHANGE: Billy Napier
  went back to JC Evans, the camp winner, on merit; Camden Coleman not
  injured; no explicit "going forward" quote); UCF (Alonza Barnett III, the
  named starter, back from his hamstring and starting since Nov 7); Utah State
  (McCae Hillstead, named starter preseason, back from injury); Southern Miss
  (John White named starter going forward, Nov 6); Oregon (Dylan Raiola, 7 of
  11 starts, Dante Moore out for the season); Navy (LOW ATTEMPTS, option
  offense, Gutierrez 9 straight starts); Western Kentucky (SPLIT, Brock Glenn).
- Agents noted the play-by-play lists MacIntyre as Tennessee's last starter
  while news says Faizon Brandon started vs LSU; the game is a no-pick either way.

**For check-in E (11:50 AM):** Indiana (Hoover), Tennessee (MacIntyre), Auburn
(Byrum Brown, SEC final report by 5 PM CT), Houston (Weigman, 90-minute
report), plus the Big Ten 2-hour reports for Penn State-Maryland and
Purdue-Indiana, and new injury news for every picked team. A pick comes back only when
the regular starter is confirmed (re-run both into `/tmp/rerun`, then
`merge_rerun.py`).

**Check-in D, second session (same check-in, Saturday 2026-11-28, about
6:40-7:00 AM Pacific).** A second scheduled session ran the same check-in
independently (fresh QB check of all 53 games) and found 5b21f02 already
pushed. Its files are kept as logged; nothing changed. The two checks agreed on
50 of 53 games. Where they differed (for the owner and check-in E):
- Purdue at Indiana: this session found Josh Hoover named the starter over
  Grant Wilson by Curt Cignetti, with Indiana's announcement reported Saturday
  morning (Heavy, Nov 28; Pete Thamel via ClutchPoints, Nov 28). Not verified
  from a team source; check-in E should confirm, and if confirmed bring the pick
  back (re-run both with `--starter "Indiana=Josh Hoover"` into `/tmp/rerun`,
  then `merge_rerun.py`; this session's run had Indiana 89% engine, 92%
  framework).
- UTEP at Northern Illinois: this session would have kept the pick (Raymond
  Moore III leads in attempts and has started the last 3, SPLIT only, named
  starter by interim coach Kyle Beyer Nov 17). The logged no-pick (Colson the
  opening starter, hurt) is the stricter reading; same open question as
  Central Michigan / Angel Flores on 11-17.
- Coastal Carolina at James Madison: this session would have made it a no-pick
  (CHANGE: JC Evans "appears to have reclaimed" the job, Last Word on Sports,
  Nov 26; no coach quote found). The logged pick rests on the first session's
  finding that Napier went back to Evans on merit with Coleman not injured;
  kept.

### Check-in E, Saturday 2026-11-28 (about 11:50 AM-12:25 PM Pacific)

QB news checked for the 30 games kicking off at noon Pacific or later. **No
picks changed; no new no-picks; files unchanged.**
- Picks kept: no QB news for any picked team. Penn State-Maryland: Big Ten
  pregame report (StateCollege.com, Nov 28, 1:43 PM ET) lists no Penn State QB;
  Maryland's backup Cardell Williams Jr. is a game-time decision, starter Malik
  Washington not listed. SMU: Kevin Jennings available (conference report).
  Virginia Tech (RB Marcellous Hawkins out) and Arkansas State (WR Hunter
  Summers out): no QB listed. Boise State: no new Madsen news (the "out vs.
  Colorado State" stories are from Nov 6-7).
- No-picks kept (same standard as check-in D, media reports are not team
  confirmation): Indiana (Hoover start reported by ESPN's Pete Thamel, SI Nov 28;
  no Cignetti or team statement found), Tennessee (MacIntyre start reported by
  On3 and Thamel; off the injury report; no Heupel or team statement), UCLA
  (Dieffenbach "likely available" per ESPN sources; still questionable),
  Georgia Tech (Mendoza game-time decision, no update), Auburn (Byrum Brown
  probable; final SEC report not out yet), Houston (Weigman probable; final
  report 90 minutes before kickoff, after this check).

### Results, graded at the Sunday check (F), 2026-11-29 about 8:45 AM Pacific

All 53 games final. `results/grade_picks.py` -> `cfb_2026-11-28_graded.csv`,
`prompt_cfb_2026-11-28_graded.csv`. 29 no-picks in both models, kept off the
record.

| Model | Record | 70%+ | 60-70% | Under 60% |
|---|---|---|---|---|
| Engine (official) | **15-9** | 8-2 | 2-2 | 5-5 |
| Framework | 16-8 | 7-1 | 3-3 | 6-4 |

- Engine losses: Oregon (76.7%, lost 27-33), SMU (72.7%, lost 35-34), Texas
  State (69.8%), Louisville (64.8%), and five under 60% (Ball State, Rice,
  Virginia Tech, Delaware, Missouri).
- Where the models split: framework right on Army, Jacksonville State and
  Central Michigan (engine Rice, Delaware, Ball State); engine right on Middle
  Tennessee and Arkansas State (framework New Mexico State, Troy).
- Off the record (no-pick leans, `nopick_leans.py`): engine 20-9, framework
  17-12.

## College football Friday 2026-12-04, conference title games (Tuesday run, 2026-12-01)

Both models' first runs, straight into `results/`, about 8:00-8:20 AM Pacific
(`cfb/run.py --date 2026-12-04`, `prompt_football/cfb.py --date 2026-12-04`).
No college games Tuesday-Thursday. These are conference championship games
(not bowls or playoff), run as regular-season games with the locked method.
No-picks applied to both with `set_nopick.py`. Saturday 12-05 (5 games) is
check-in D's.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Jacksonville State at Liberty (CUSA, 4:00 PM) | Liberty 84% | Liberty 75% (33-22) |
| Louisiana Tech at Georgia Southern (Sun Belt, 5:00 PM) | Georgia Southern 65% | Georgia Southern 72% (30-21) |
| Texas Tech at Utah (Big 12, 6:00 PM) | Utah 75% | Utah 67% (32-25) |

The models agree on all 3. Engine 70%+: Liberty, Utah.

No pick (both), 2 games:
- San Diego State at Boise State (Pac-12, 6:00 PM): QB changed: Stone Saunders
  has started since Jayden Denegal's ankle injury (Oct 17); Denegal cleared and
  Saunders reported to keep the job (Idaho Press, Nov 18), not announced by the
  team; starter not confirmed. Off record: engine Boise State 87%.
- North Dakota State at New Mexico (Mountain West, 7:00 PM): Nathan Hayes
  (regular starter, injury) missed the last game and Preston Brown made his first
  start; Tim Polasek "optimistic" Hayes is ready (ByteWire citing InForum, Nov
  28), not confirmed. Also New Mexico changed QBs (Luke Moga started the last 2
  after Toa Fa'avae started 9), reason not given, starter not named (golobos.com,
  Nov 21 and 30). Off record: engine New Mexico 75%.

QB check, picked teams: Texas Tech (CHANGE): Thomas Castellanos has started
since Will Hammond was benched before the Oct 31 game (Yahoo, Oct 31), a
coaching decision, no injury news; pick stands. Louisiana Tech (LOW ATTEMPTS,
13 passes in a 41-3 loss): Blake Baker is the season leader and started; no
injury news (Shreveport-Bossier Journal, Nov 30). Georgia Southern (SPLIT): Max
Johnson the last starter, no injury news. Liberty: Deshawn Purdie threw for 361
yards Nov 28 (libertyflames.com, Nov 30). No injury news for Jacksonville
State's Caden Creel or Utah's Devon Dampier. Re-checked at the Friday lock (C).

**Friday lock (C), 2026-12-04, about 1:45 PM Pacific: QB re-check, no changes.**
- Picks stand: Deshawn Purdie (Liberty) and Caden Creel (Jacksonville State),
  no injury news (A Sea of Red preview, Dec 3); Blake Baker (Louisiana Tech) and
  Max Johnson (Georgia Southern), no injury news (SportsBettingDime, Dec 4);
  Devon Dampier "healthy now" (Morgan Scalley) and Thomas Castellanos the
  starter, no injury news (AP, Dec 3).
- San Diego State at Boise State stays a no-pick: Stone Saunders expected to
  start but Jayden Denegal "could also" play; still not announced by the team
  (Bronco Breakdown, Dec 3).
- North Dakota State at New Mexico stays a no-pick: Nathan Hayes questionable
  on the Mountain West availability report (RotoWire, Dec 2), says he's "ready
  to go," NDSU to check him in warmups (Heavy, Dec 4), not confirmed; New
  Mexico's starter still not named in the sources reached.

### Results, graded at check-in D, 2026-12-05 about 6:45 AM Pacific

All 5 games final. `results/grade_picks.py` -> `cfb_2026-12-04_graded.csv`,
`prompt_cfb_2026-12-04_graded.csv`. 2 no-picks in both models, kept off the
record.

| Model | Record | 70%+ | 60-70% | Under 60% |
|---|---|---|---|---|
| Engine (official) | **2-1** | 1-1 | 1-0 | 0-0 |
| Framework | 2-1 | 1-1 | 1-0 | 0-0 |

- Utah 34-33 over Texas Tech and Georgia Southern 41-17 over Louisiana Tech
  (both models W); Jacksonville State 20-17 at Liberty (both models L, engine
  84%).
- Off the record (no-pick leans): engine Boise State (87%, won 28-17) and New
  Mexico (75%, won 30-27).

## College football Saturday 2026-12-05, conference title games (check-in D, engine and framework)

Engine first run straight into `results/` (`cfb/run.py --date 2026-12-05`), QB
check, then the engine re-run with the no-picks into `/tmp/rerun` and merged
(`merge_rerun.py`); framework first run with the no-picks straight into
`results/`. About 6:40-7:05 AM Pacific. Conference championship games (not
bowls or playoff), run as regular-season games with the locked method, as on
12-04.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Wake Forest vs Miami (ACC, Charlotte, 10:00 AM) | Wake Forest 51% | Wake Forest 58% (32-28) |
| Toledo vs Buffalo (MAC, Detroit, 10:00 AM) | Toledo 80% | Toledo 84% (33-17) |
| Texas vs Georgia (SEC, Atlanta, 2:00 PM) | Georgia 73% | Georgia 84% (31-15) |

The models agree on all 3. Engine 70%+ (act on): Toledo, Georgia. Wake Forest
is a coin flip (pass).

No pick (both), 2 games:
- UCLA vs Indiana (Big Ten, Indianapolis, 6:00 PM): Nico Iamaleava (torn ACL,
  regular starter) out for the season, listed out on the Big Ten availability
  report (247Sports, Dec 3); Ty Dieffenbach, the fill-in, starts (8th straight,
  off the report); regular starter out. Off record: engine Indiana 64%,
  framework Indiana 62%.
- North Texas at UTSA (American, 6:00 PM): Tayven Jackson (broken collarbone,
  regular starter) not cleared, a game-time decision (ESPN's Pete Thamel via
  RotoWire, Dec 4); WR James Tyre expected to start again; starter not
  confirmed. Off record: engine UTSA 57%, framework UTSA 51%.

QB check:
- UCLA is kept a no-pick as it has been every game since Iamaleava's injury
  (Illinois, Minnesota, Michigan, USC). Dieffenbach now leads UCLA in attempts
  (the models flag SPLIT only), so this is the same open question as Central
  Michigan / Angel Flores on 11-17 (Buffalo and Clemson kept picks on the other
  reading). **Owner's call**; on the other reading the pick would be Indiana
  (engine 64%, framework 62%), and Josh Hoover is confirmed below.
- Picks stand: Indiana (SPLIT): Josh Hoover started vs Purdue, "close to 100
  percent" (Cignetti, Nov 29; ClutchPoints), expected to start (AP via TSN, Dec
  1), no Indiana QB on the Big Ten availability report (247Sports, Dec 3). Wake
  Forest (SPLIT): Gio Lopez (undisclosed) probable on the first ACC report (SI,
  Dec 3), then off the injury report and "will be in uniform" (RotoWire, Dec 4).
  Buffalo (SPLIT): Jason Wright, 11 straight starts, season leader (Elijah
  Holmes out for the season since September, as on 11-17); no injury news
  (TheSpread, Dec 5). Miami's Darian Mensah, Toledo's John Alan Richter: no
  injury news. Georgia's Gunner Stockton and Texas's Arch Manning: no QB on
  either SEC availability report (Yahoo, Dec 4).

**For check-in E (11:50 AM):** Indiana-UCLA (Big Ten 2-hour report) and
North Texas-UTSA (Tayven Jackson game-time call; stays a no-pick unless he is
confirmed as the starter), plus late QB news for Georgia and Texas.

Check-in E (11:50 AM PT), no changes:
- Georgia-Texas (1 PM PT): no QB on the SEC reports (Yahoo, Dec 4; AJC/DawgNation
  Friday report); no QB news on game day (Athlon via Yahoo, Dec 5). The
  90-minute report wasn't found yet. Georgia pick stands.
- North Texas-UTSA (5 PM PT): Tayven Jackson still not cleared, decision "up to
  game-time" (Thamel via Yahoo, Dec 5 16:21 UTC). Stays a no-pick.
- Indiana-UCLA (5 PM PT): stays a no-pick (Iamaleava out). The Big Ten 2-hour
  report comes after this check (about 3 PM PT); no new Hoover news.

### Results, graded at the Sunday check (F), 2026-12-06 about 8:45 AM Pacific

All 5 games final. `results/grade_picks.py` -> `cfb_2026-12-05_graded.csv`,
`prompt_cfb_2026-12-05_graded.csv`. 2 no-picks in both models, kept off the
record.

| Model | Record | 70%+ | 60-70% | Under 60% |
|---|---|---|---|---|
| Engine (official) | **3-0** | 2-0 | 0-0 | 1-0 |
| Framework | 3-0 | 2-0 | 0-0 | 1-0 |

- Wake Forest 34-31 over Miami, Toledo 17-16 over Buffalo, Georgia 34-17 over
  Texas (both models W).
- Off the record (no-pick leans): Indiana 31-21 over UCLA (engine 64%, framework
  62%, both W); UTSA 39-38 over North Texas (engine 57%, framework 51%, both W).

## College football Saturday 2026-12-12, Army-Navy (check-in D, engine and framework)

Engine first run straight into `results/` (`cfb/run.py --date 2026-12-12`), QB
check, framework first run straight into `results/`. No no-picks, so no engine
re-run was needed. About 6:40-7:10 AM Pacific. Army-Navy is a regular-season
game (not a bowl), run with the locked method. No midweek college games this
week, so nothing to grade at this check.

| Game (Phoenix kickoff) | Engine (official) | Framework |
|---|---|---|
| Navy vs Army (MetLife Stadium, neutral, 1:00 PM) | **Navy 62%** | **Army 51%** (34-33) |

The models split. Engine Navy 62% is a lean only if both models agree, so with
the split it's a pass on the "What to act on" page. No 70%+ picks today.

No pick: none.

QB check (both teams flagged LOW ATTEMPTS, option offenses; Navy also SPLIT):
- Army: Cale Hellums has started all 11 games and is the season leader; no
  injury news (CBS Sports and We Are The Mighty previews, Dec 11; WXSM, Dec 9:
  the only Army player listed out is DB Stephen Nnadozie). Pick stands.
- Navy (SPLIT): Jackson Gutierrez took over after Braxton Woodson's early-season
  injury at Florida Atlantic, has started every game since and leads the team in
  attempts; Navy's own site says he is "about to make his ninth start" against
  Army and "has avoided a serious injury this season" (navysports.com, Dec 10).
  SPLIT alone with the season leader starting: pick stands, as at every check
  since October.

**For check-in E (11:50 AM):** late QB news for Hellums and Gutierrez (noon PT
kickoff). Bowl games start Tuesday 12-15: postseason isn't set up, so the owner
is asked before the first postseason run.

Saturday afternoon check (E), about 11:50 AM Pacific: Army-Navy QBs re-checked.
No late scratch or injury news for Cale Hellums (Army) or Jackson Gutierrez
(Navy); a live page at 12:00 PM ET said neither team had anyone on the injury
report before kickoff (VAVEL live updates, Dec 12). Picks stand (engine Navy
62%, framework Army 51%); no new no-picks, nothing re-run.

### Results, graded at the Sunday check (F), 2026-12-13 about 8:45 AM Pacific

Final: Army 27, Navy 24. `results/grade_picks.py` -> `cfb_2026-12-12_graded.csv`,
`prompt_cfb_2026-12-12_graded.csv`. No no-picks.

| Model | Record | 70%+ | 60-70% | Under 60% |
|---|---|---|---|---|
| Engine (official) | **0-1** | 0-0 | 0-1 | 0-0 |
| Framework | 1-0 | 0-0 | 0-0 | 1-0 |

- The split went the framework's way (Army 51%); the engine's Navy 62% lost.
  It was a pass on the "What to act on" page (models split).
- This was the last regular-season college game. Bowl games start Tuesday
  12-15: postseason isn't set up, so the owner is asked before any bowl run.

## College Prompt Football framework (built 2026-10-11)

`prompt_football/cfb.py`: the owner's five criteria and weights, built the same
way as `prompt_football/nfl.py` but with the college play-by-play (the
differences the college data forces are listed at the top of the file). Replay
of 2022-2025, weeks 4-15, each season calibrated on the others: 1523-720
(67.9%). Home field is worth 2.45 points (conference games 2019, 2021-25).

Same games as the college engine (`cfb_engine_vs_framework_same_games.csv`, made
by `compare_cfb_engine_vs_framework.py`):

| Games both rated | Engine | Framework |
|---|---|---|
| 2025 weeks 4-15 (580) | 411-169 (70.9%) | 394-186 (67.9%) |
| 2026 so far (142) | 96-46 (67.6%) | 93-49 (65.5%) |

The engine's picks stay the official ones.

## Live winner calls (separate tool, started 2026-10-17)

The owner's goal: know who wins a game as early as possible before it ends.
`live/backtest_calls.py` replayed college 2025 weeks 4-15 (580 games, plays
2023-2024 for training) and compared three ways of calling a game the first time
one team's live win chance reaches a threshold (`live/backtest_calls_cfb.txt`):

| Source | Call at | Right | Median time left at the call | Called before the 4th quarter |
|---|---|---|---|---|
| ESPN's live win probability | 98% | 97.2% | 12 min | 42% of games |
| ESPN's live win probability | 95% | 94.7% | 20 min | 57% |
| ESPN's live win probability | 90% | 91.7% | 31 min | 71% |
| Our own tracker (engine pregame + score, clock, field position) | 98% | 94.5% | 26 min | 54% |
| Score only: 8+ point lead after the 3rd quarter | | 95.3% | 15 min | 63% of games |

ESPN's number (read from the same free feed the engines use) was the most
accurate at every point of the game, so `live/calls.py` uses it, calling at 98%.
Our tracker was overconfident (its 90% calls were right 81%). No betting lines
are read. This tool is separate from the engines and feeds nothing into them;
calls are logged in `results/live_calls_<date>.csv` and graded with
`python3 live/calls.py --grade --date <date>`.

NFL check (`live/backtest_espn_nfl.py`, `live/backtest_calls_nfl.txt`), ESPN's live
win probability on every regular-season game 2023-2025 (816):

| Call at | Right | Median time left | Called before the 4th quarter |
|---|---|---|---|
| 98% | 98.5% | 4 min | 23% of games |
| 95% | 96.8% | 8 min | 35% |
| 90% | 92.9% | 16 min | 53% |

NFL games stay closer longer than college games, so 98% calls come later (4 min
left vs 12 in college). Real-time delivery: `live/worker/` (Cloudflare Worker,
every minute, posts to Discord), replacing the hourly scheduled checks once it's
deployed.

Our own "history says" live model (`live/backtest_situation.py`,
`live/backtest_situation.txt`): the live score margin, time left, possession,
field position, down and distance compared with every past game (college
2023-2024, NFL 2018-2024), tested on 2025, which it never saw. College also tried
with the engine's pregame win chance added. Calls at 98%:

| | Right | Median time left | Games called |
|---|---|---|---|
| College, history + team strength | 98.5% | 14 min | 480 of 580 |
| College, history only | 96.8% | 13 min | 495 of 580 |
| College, ESPN | 97.2% | 12 min | 566 of 580 |
| NFL, history only | 96.4% | 10 min | 223 of 271 |
| NFL, ESPN | 98.1% | 5 min | 261 of 271 |

Our model is about as good as ESPN's: slightly more accurate in college when it
calls, but it holds back on more games (it never gets to 98% in some games ESPN
does). In the NFL ours calls earlier but is wrong more often.

## Off-the-record no-pick leans (owner's request, 2026-10-18)

No-pick rules are unchanged: no official pick and nothing in either record. The
reports now list, separately and in italics, the team each model would have
taken in each no-pick game (from the win chance both models already save). Graded
pages add a separate off-the-record box. `results/nopick_leans.py` keeps the
running total. As of 2026-10-18 (graded no-pick games so far): college engine
8-9, college framework 10-7, NFL engine 0-2, NFL framework 0-2; 18-20 overall at
an average stated win chance of about 70%, versus 22-12 / 19-15 (college) and
6-6 / 10-2 (NFL) on official picks. Small sample, but holding these games back
has been the right call so far.

## Watch my bets (live/worker, owner's request 2026-10-18)

The Discord worker also watches the owner's own team-to-win bets, added on its
`/bets` page (team + full payout). Alerts when that team's ESPN live win chance
crosses 75/50/25/10%, each with the fair value of the payout (win chance x
payout) to compare with a cash-out offer. No sportsbook odds are read; the
payout is typed in by the owner. Separate from the engines. Offline test:
`node live/worker/test_bets.mjs`.

NFL Week 10, Monday-night check (check-in G, Nov 16), Chargers at Ravens: no
change. Lamar Jackson (right thumb) still on injured reserve; Jacoby Brissett
starts (Fox Baltimore and Bolavip, Nov 16). Ravens no-pick stands in both
models with its logged reason. Justin Herbert has no injury designation and is
listed as the Chargers' starter. The official 2026 inactive lists weren't
reachable (the one inactives page found was blocked; others were from 2024),
but the no-pick doesn't depend on them.

NFL Week 11, Monday-night check (check-in G, Nov 23), Bengals at Commanders: no
change; the pick stands in both models (engine Bengals 66.4%, framework Bengals
67.0%). Joe Burrow (illness) and Jayden Daniels (left elbow) practiced fully
Thursday-Saturday and carry no game designation on the final report (Bengals.com
injury report, last updated Nov 23; Athlon, Nov 23: Burrow "off the injury report
after he was cleared to play"). Both are the expected starters (Bolavip, Nov 23:
backups Joe Flacco and Marcus Mariota). Commanders' SPLIT flag: Daniels is the
regular starter and the last starter. The official inactive lists weren't
reachable before this check (Bleacher Nation's inactives page failed to load; no
other page had them); no page lists either QB as out or inactive.

NFL Week 13, Monday-night check (check-in G, Dec 7, about 3:50 PM Pacific),
Cowboys at Seahawks: no change; the pick stands in both models (engine Seahawks
62.4%, framework Seahawks 58.1%). Cowboys inactives (WR Mingo, WR Turpin, TE
Ferguson, OL Klein, CB Moore, LB Barham; AtoZ Sports, Dec 7, 6:47 PM ET) don't
include Dak Prescott, who carries no game designation on the final report
(Seahawks.com Week 13 injury report, Dec 5; NFL.com injuries). Seahawks: Sam
Darnold stays the starter (Mike Macdonald, ESPN, Nov 30; reaffirmed after Drew
Lock's season-ending elbow surgery, Yahoo, Dec 7), no QB on the final report,
and the Seahawks' inactives post lists Nick Mullens as the emergency third QB
(AtoZ Sports, Dec 7), with Jalen Milroe the backup. Seahawks' SPLIT flag:
Darnold is the season leader and last starter. The Seahawks' full inactive list
itself wasn't reachable (Legion Report blocked, Seattle Times failed to load);
no page lists Darnold as out or inactive.

NFL Week 14, Monday-night check (check-in G, Dec 14, about 3:50 PM Pacific),
Steelers at Jaguars: no change; the pick stands in both models (engine Jaguars
75.9%, framework Jaguars 64.2%). Neither Mason Rudolph nor Trevor Lawrence is
on the final injury report (Statz injury page, updated Dec 13: Steelers out
Kent, Sawyer, Echols, Wilson; Jaguars out Parker Washington, Silmon-Craig).
Lawrence: expected to play after the birth of his son on Tuesday (Sporting
News via Yahoo, Dec 13); a Dec 14 inactives headline reads "Lawrence is
active" (MSN; page itself blocked). Steelers (CHANGE): Rudolph remains the
starter by coaching decision, first on the Week 14 depth chart ahead of Will
Howard and Drew Allar (Steelers Now gameday page via Yahoo, Dec 14). The full
official inactive lists weren't reachable (Legion Report blocked; Black and
Teal's page still "to be updated"); no page lists either QB as out or inactive.

**Midweek check (B), Wednesday 2026-11-25, about 3:50 PM Pacific.** No pick changes.
No college games today (Thursday's one game is checked tomorrow).
- NFL Wednesday, Packers at Rams (5:00 PM Pacific): Jordan Love isn't on the
  Packers' injury report (eight questionable, Love not among them; Predictem
  injury check Nov 25, 9:40 AM CT; ESPN game page). Matthew Stafford (elbow)
  practiced fully and has no game designation (Predictem, Nov 25; FTN, Nov 25).
  The official inactive lists weren't reachable (Packers.com inactives page
  failed to load; Yahoo's "who's in, who's out" still "updating"); no page lists
  either QB as out or inactive. Rams pick stands (engine 81.4%, framework 77.0%).
- NFL Thursday, final Wednesday reports: Patrick Mahomes (knee/right elbow) full
  practice Mon-Wed, no game designation (Chiefs final report via atozsports, Nov
  25); Josh Allen not on the Bills' report (Buffalobills.com, Nov 25: five
  questionable, Allen not among them; one AI-written summary calling him
  questionable is contradicted by the official report); Dak Prescott (left hand)
  off the report Wednesday (FantasyPros, Nov 25); Jared Goff and Caleb Williams
  not on the Lions or Bears final reports (Yahoo/SB Nation, Nov 25; Bears.com,
  Nov 25). Bears' SPLIT flag: Williams is the season leader and last starter.
  Picks stand: Lions (engine 66.6%, framework 50.4%), Chiefs (engine 58.8%,
  framework 50.7%). Eagles at Cowboys stays a no-pick in both models with its
  logged reason (Hurts out for the season; Joe Milton starts). Inactives are
  checked Thursday.

**Midweek check, second session (same check-in B, Wednesday 2026-11-25, 3:50-4:55
PM Pacific).** Ran alongside the entry above and found one more item: the
Steelers benched Aaron Rodgers (inactive Friday; reported released Nov 25) and
named Mason Rudolph Friday's starter. The framework was re-run with `--starter
"PIT=Mason Rudolph"` and merged: Broncos at Steelers is now a split (engine
Broncos 61.6%, framework Steelers 51.1%). Details and sources under Week 12 above
("Midweek check (B), Wednesday 2026-11-25"); PDF `report_2026-11-25_B.pdf`.

**Midweek check (B), Thursday 2026-11-26, about 3:50 PM Pacific.** No pick changes.
- NFL Thursday night, Chiefs at Bills (5:20 PM Pacific): the inactive lists
  weren't posted at this check (NFL.com Thanksgiving inactives page showed
  empty Chiefs and Bills sections). Neither Patrick Mahomes nor Josh Allen
  carried a game designation on Wednesday's final reports, and no page today
  lists either as out or inactive (KMBC live updates, Nov 26, 3:15 PM CST: only
  RB Kenneth Walker III ruled out). Chiefs pick stands (engine 58.8%, framework
  50.7%).
- College, TCU at Texas Tech (Thu 6:00 PM Phoenix): no-pick stands in both
  models. Jaden Craig (ankle) out on the Big 12 availability report; Adam
  Schobel makes his second straight start (Heartland College Sports and KCBD,
  Nov 26). Texas Tech's Thomas Castellanos has no injury designation (KCBD, Nov
  26: 4-0 since replacing Will Hammond).
