# Kalshi Paper Bots — Results

*Updated Sat Dec 19, 10:16 PM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

### → [1¢ Study dashboard](STUDY.md) — every 1¢ moment across all sports, tracked to the final whistle

### → [15-Minute 1¢ Study](FIFTEEN.md) — every 1¢ moment in Kalshi's 15-minute up/down markets

### → [Fair-Value Bot](FAIRVALUE.md) — buys 15-minute crypto markets when a model says the price is wrong

### → [Gold & Silver Fair-Value Bot](METALS.md) — the same idea on 15-minute gold and silver markets

### → [Range-Scalp Bot](SCALP.md) — buys 15-minute crypto sides holding at 55–70¢, sells at +20¢, repeats

### → [Momentum Bot](MOMENTUM.md) — buys a 15-minute crypto side after a 20¢+ price jump, sells at +5¢ or more

### → [Lag Tracker](LAG.md) — times how fast Kalshi's 15-minute crypto prices follow live Coinbase/Kraken moves, and paper-trades the gap

## Scoreboard

| Bot | Bets | Settled | Win rate | Paper P&L | Return | Open | Verdict |
|---|---|---|---|---|---|---|---|
| **Temperature** | 1385 | 1354 | 36% | -$561.52 | -10.4% | 31 | Losing |
| **Rain** | 394 | 385 | 30% | -$142.60 | -11.0% | 9 | Losing |
| **Longshot fade** | 953 | 951 | 93% | -$167.12 | -1.9% | 2 | Break-even |

*Return = profit ÷ money risked on settled bets. Verdicts need at least 20 settled bets.*

## Longshot fade by category

| Category | Bets | Settled | Win rate | Paper P&L | Return |
|---|---|---|---|---|---|
| Other | 448 | 448 | 94% | -$40.32 | -1.0% |
| NFL | 211 | 209 | 89% | -$114.59 | -5.8% |
| Weather | 89 | 89 | 97% | $16.09 | +1.9% |
| MLB | 68 | 68 | 96% | $7.20 | +1.1% |
| College football | 68 | 68 | 96% | $7.27 | +1.1% |
| Crypto | 39 | 39 | 95% | $0.19 | +0.1% |
| Soccer | 27 | 27 | 78% | -$44.77 | -17.6% |
| NBA / WNBA | 2 | 2 | 100% | $1.07 | +5.7% |
| NHL | 1 | 1 | 100% | $0.74 | +8.0% |

## Latest temperature bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-20 | LAX 72-73 | YES | 14¢ | 26% | Open | — |
| 2026-12-20 | LAX <70 | NO | 77¢ | 88% | Open | — |
| 2026-12-20 | AUS 68-69 | NO | 68¢ | 86% | Open | — |
| 2026-12-20 | CHI 45-46 | NO | 62¢ | 74% | Open | — |
| 2026-12-20 | AUS 66-67 | NO | 67¢ | 77% | Open | — |
| 2026-12-20 | MIA 72-73 | NO | 61¢ | 74% | Open | — |
| 2026-12-20 | PHIL 47-48 | NO | 43¢ | 77% | Open | — |
| 2026-12-20 | LAX 70-71 | NO | 41¢ | 81% | Open | — |
| 2026-12-20 | DEN >63 | NO | 24¢ | 80% | Open | — |
| 2026-12-20 | AUS <64 | YES | 21¢ | 31% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-20 | SATX | YES | 20¢ | 31% | Open | — |
| 2026-12-20 | MIN | NO | 52¢ | 80% | Open | — |
| 2026-12-20 | LAX | YES | 15¢ | 72% | Open | — |
| 2026-12-20 | HOU | NO | 14¢ | 35% | Open | — |
| 2026-12-20 | BOS | YES | 8¢ | 55% | Open | — |
| 2026-12-19 | SEA | NO | 7¢ | 21% | Open | — |
| 2026-12-19 | PIT | YES | 5¢ | 15% | Open | — |
| 2026-12-19 | CHI | YES | 5¢ | 19% | Open | — |
| 2026-12-19 | MKE | YES | 5¢ | 33% | Open | — |
| 2026-12-18 | MIA | NO | 30¢ | 42% | YES | -$3.15 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
