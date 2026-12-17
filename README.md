# Sleeper Moneyball

Weekly lineup and waiver-wire advice for [Sleeper](https://sleeper.com) fantasy football leagues. It projects every player from what they actually do on the field (usage, snaps, team volume, matchup), never from Sleeper's own projections, and scores them with your league's scoring settings.

Everything runs in the browser from a single page, `index.html`, covering both offense (QB / RB / WR / TE) and IDP (DL / LB / DB).

## Using it

Open `index.html`, enter a Sleeper username and press Evaluate. You get these results for every league that user is in:

- **Best lineup** for the coming week, with players whose games have kicked off locked in place.
- **Recommended moves**: free-agent adds, each with the drop that pays for it. Waiver players are marked **W**.
- **Position tables**: the top 10 projected players you could start (free agents plus your own) and every other player on your roster at that position. Your players are marked ★.
- **A legend** under each table explaining every column.

Serving the page over HTTP rather than opening it as a file lets it cache downloads between runs. The player list alone is about 15 MB.

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

There's no build step and nothing to install. The page only calls public APIs that allow cross-origin requests.

## How players are projected

### Offense

- **Opportunity**: the player's share of his team's targets, air yards, carries, red-zone looks and pass attempts. Recent games count more than early ones, and RBs use a shorter window because their roles change faster.
- **Team volume**: the team's pass and rush attempts per game, adjusted for the opponent's pace and the game script implied by the betting spread.
- **xFP (expected points)**: what that workload is worth under your scoring, fitted by regression on every player-game this season.
- **Efficiency**: actual points ÷ xFP, regressed heavily towards 1.0, because touchdowns and yards per carry are noisy and volume is sticky.
- **Matchup and touchdown environment**: the opponent's yards allowed per attempt and per carry, plus the implied team total from the betting line.
- **Returns**: kick and punt return yards, for leagues that score them.

### IDP

- **Opportunity**: recent defensive snap share × expected plays (own defense plus the opponent's pace).
- **Per-snap rates**: tackles, TFLs, QB hits, pass deflections and so on per snap, shrunk towards the position average. Last season's stats count as extra evidence at half weight.
- **Luck regression**: sacks are mostly predicted from QB-hit volume and interceptions from pass deflections, not from the player's own sack or INT totals.
- **Matchup**: the opponent's tackles faced per play, sack and pressure rates allowed, pass attempts, incompletions, interceptions and fumbles.

### Small samples and season value

- Players with fewer than 4 games have their usage shares shrunk towards zero, so one or two big games can't make them look like starters. These players get a ⚠ in the tables.
- Return-heavy players are discounted the same way.
- **Value** is a player's season-long expected points per game, ignoring this week's matchup or bye. Drops are ranked by Value, not by this week's projection. Players ruled out short-term (O, D, SUS) are kept if they're worth more than the player you'd add.

Every model change was backtested against past 2026 weeks before it was kept. The tuning constants are in the `MODEL` block in `index.html`.

## Backtest notes

How the backtests work: each week is projected using only the weeks before it, then compared with what actually happened. **r** is the correlation between projected and actual points (higher is better). **MAE** is the average miss in points (lower is better).

### Offense

| Test | Result |
|---|---|
| Baseline model vs points-per-game-to-date (weeks 4–9, players averaging 5+ pts, closing lines from ESPN) | r 0.518 / MAE 6.35 vs 0.477 / 6.49 |
| After the revisions below (weeks 4–11) | r 0.536 / MAE 6.26 |

Revisions kept, each tested on past weeks:

- Vacated shares go only to the same position. One starting QB per team. A team's available players' shares are capped at 100% in total.
- 5-game recency window (weights 1:1:1:1.5:2, blended 70/30 with the season). Implied team totals are not shrunk.
- Teams are tracked per week, so a traded player's old games count for his old team. Before this, a trade left a team with its receivers' targets but not its QB's pass attempts. A traded player with no games for his new team keeps half his old shares.
- RBs use a steeper 3-game window (weights 1:2:4, blended 80/20), because their roles change faster.
- A released player's past stats still count for his old team.
- Vacated opportunity: only 20% is added on top of teammates' shares, split by recent share and snap share. Giving 100% to the teammate with the biggest share over-projected that player by 4.3 pts.
- A single recent game where a player had under half his usual snap share (he left injured) is left out of his shares.

Tested and rejected: position-specific fantasy points allowed, opponent TDs allowed, an efficiency adjustment when a team changes QB, median instead of mean, capping outlier games, weighting recent points scored.

### IDP

- Leaving out a single early-exit game (under half his usual snap share) from the last 3: r 0.344 → 0.351 (weeks 4–11).
- Sacks are predicted 65% from QB-hit volume and INTs 70% from pass-deflection volume, using league-wide conversion ratios. Only the rest comes from the player's own totals.

### Small samples (weeks 5–12)

Players who didn't play count as 0 in this test, because losing the role is the risk with a small sample.

| | Before | After |
|---|---|---|
| Offense r / MAE | 0.506 / 6.61 | 0.526 / 6.38 |
| Offense, players with under 4 games: over-projection | 3.3 pts | 0.1 pts |
| Offense, return-heavy players: over-projection | 2.5 pts | −0.5 pts |
| IDP r / MAE | 0.346 / 4.47 | 0.363 / 4.43 |
| IDP, players with under 4 games: over-projection | 2.6 pts | 0.1 pts |

- Settings: usage shares × n/(n+2) for players with n < 4 games; return points per game = return points / (games + 3); last season's IDP stats count at half weight.
- Shrinking every player's shares, not just those with under 4 games, lowered accuracy.

### Season value (compared with each player's average over the next 4 weeks)

- Weighting efficiency by each workload type's share of xFP, instead of a plain average of efficiencies: r 0.577 → 0.587 (weeks 5–9).
- **Rejected:** assuming an IDP player's reduced snap share recovers towards last season's level, by blending in last season's share (K = 4 games' weight). It over-valued those players: bias 0.5 → 1.5 pts.
- **Not enabled:** blending in last season's share only for players whose share rose: r 0.436 → 0.449. It would change some drop decisions, so it's left as an option (`VALUE_PREV_K`).

### Team stats

Team stats calculated from Sleeper's weekly stats were checked against the statrankings.com figures the model was originally built on. Projections correlated at r 0.9996 (offense) and 0.9993 (IDP).

## Data sources

- **Sleeper API**: users, leagues, rosters, players, this season's weekly stats, last season's totals and the schedule.
- **ESPN scoreboard**: kickoff times and betting lines.
- **Team stats** (pace, yards and sacks allowed, and so on) are calculated from Sleeper's weekly stats. Pressure rate allowed is approximated by QB hits per dropback.
