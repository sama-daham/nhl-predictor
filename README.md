# 🏒 NHL Win Probability Predictor

A real-time win probability model for live NHL games, built and live-tested during the 2026 Stanley Cup Playoffs.

**Result:** across 35 moments in a Stanley Cup Final game, the model averaged within 4 percentage points of FanDuel's implied odds.
![Model vs. FanDuel win probability in Stanley Cup Final Game 6](nhl-chart-navy-gold.png)
## What

Given a live NHL game, this model estimates the probability that each team wins, based on the current score and the time remaining. It also pulls live FanDuel odds through The Odds API, so you can compare the model with the betting market as the game goes on.

## Why

As a longtime hockey fan, I wanted to apply the probability theory I was learning to something I actually care about. This was also a fun way to stay engaged with the Stanley Cup Playoffs even after my team was knocked out (go Avs!). Hockey is a low-scoring sport, so goals fit a Poisson process well, and that makes in-game win probability a tractable math problem. This project is my attempt to build that from scratch and test it against real playoff games.

## How It Works

1. **Get the game state.** The NHL Stats API provides the score and time remaining.
2. **Estimate scoring rates (λ).** Each team's rate is the average of its own goals for per game (GF) and its opponent's goals against per game (GA).
3. **Model the rest of the game.** Goals arrive as a Poisson process, so each team's remaining goals follow a Poisson distribution with mean λ × (minutes left / 60).
4. **Add up the outcomes.** The model checks every combination of remaining goals and sums the probability of those where each team finishes ahead.
5. **Compare with the market.** FanDuel moneyline odds are converted to implied probabilities.

While a game is live, this repeats every three minutes. The scoring rates stay fixed during the game; only the score and clock change.

## Live Tests

### CAR @ VGK: June 14, 2026 (Stanley Cup Final)

Carolina won. The model opened with CAR at about 46%, jumped to 62% after an early CAR goal, and followed FanDuel's movement for the rest of the game. The chart above shows 54% and 69% at those points because it splits the chance of a tie evenly between the teams.

| | |
|---|---|
| In-game snapshots compared | 35 |
| Average gap from FanDuel | 3.9 percentage points |
| Snapshots within 5 points | 32 of 35 |

For this comparison I removed FanDuel's margin, so its two probabilities add up to 100%, and split the model's tie probability evenly between the teams. This is one game, and it measures agreement with the market, not accuracy.

A snapshot after that early goal:

```
2026-06-14 19:29:48
Time remaining: 55.7
CAR win probability: 62.0%
VGK win probability: 23.3%
FanDuel data:
CAR: 69.9%
VGK: 35.7%
```

The model's numbers don't add up to 100% because the rest is the chance of a tie after regulation. FanDuel's add up to more than 100% because of the bookmaker's margin.

### CAR @ MTL: May 25, 2026 (Eastern Conference Final)

Carolina won 3-2 in overtime, and the model got this one wrong. With about 12 minutes left in a tied game, it had MTL at 68–70%, while FanDuel favored CAR.

The cause was a bug: MTL's probability was calculated as 1 minus CAR's, so every possible tie counted as a Montreal win. This game is how I found it, and it was fixed before the Final. The full logs from both games are in `game_data/`.

## Setup

```bash
git clone https://github.com/sama-daham/nhl-predictor
cd nhl-predictor
pip install requests
```

Create a file called `config.py` with your key from [The Odds API](https://the-odds-api.com):

```python
ODDS_API_KEY = "your_key_here"
```

Then, while a game is live:

```bash
python3 examples.py
```

The FanDuel comparison is currently set up for CAR and VGK only. For other teams, add them to `TEAM_NAMES` in `predictor.py` and change the teams in `examples.py`.

## Future Improvements

- **Backtesting:** test accuracy and calibration on a full season of finished games
- **Overtime model:** assign the tie probability to each team, with true sudden-death dynamics
- **Bayesian scoring rates:** start from season averages and update each team's rate as the game unfolds
- **Playoff-adjusted scoring rates:** season-long averages can underestimate hot playoff teams, so blend in postseason rates
- **Goalie adjustment:** isolate goalie performance with save % or GSAx instead of relying on team GA
- **Score-state effects:** account for trailing teams pulling the goalie and leading teams playing defensively

## Built With

Python · NHL Stats API · The Odds API (FanDuel)
