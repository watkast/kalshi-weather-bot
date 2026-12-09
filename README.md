# Kalshi Paper Bots — Results

*Updated Tue Dec 8, 10:40 PM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1269 | 1245 | 36% | -$519.57 | -10.5% | 24 | Losing |
| **Rain** | 360 | 358 | 30% | -$132.97 | -11.1% | 2 | Losing |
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
| 2026-12-09 | PHIL 50-51 | YES | 15¢ | 26% | Open | — |
| 2026-12-09 | PHIL 52-53 | NO | 47¢ | 81% | Open | — |
| 2026-12-09 | PHIL 54-55 | NO | 73¢ | 91% | Open | — |
| 2026-12-09 | LAX 76-77 | NO | 48¢ | 81% | Open | — |
| 2026-12-09 | DEN 47-48 | NO | 52¢ | 74% | Open | — |
| 2026-12-09 | AUS 63-64 | YES | 6¢ | 26% | Open | — |
| 2026-12-09 | AUS 67-68 | NO | 61¢ | 91% | Open | — |
| 2026-12-09 | AUS >68 | NO | 79¢ | 97% | Open | — |
| 2026-12-09 | MIA 83-84 | NO | 64¢ | 77% | Open | — |
| 2026-12-09 | MIA 85-86 | NO | 40¢ | 74% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-09 | MIN | YES | 21¢ | 70% | Open | — |
| 2026-12-08 | CLL | NO | 72¢ | 89% | Open | — |
| 2026-12-07 | LEX | YES | 46¢ | 60% | NO | -$4.78 |
| 2026-12-07 | CMH | NO | 5¢ | 27% | YES | -$0.54 |
| 2026-12-07 | SEA | YES | 83¢ | 94% | NO | -$8.40 |
| 2026-12-07 | ATL | YES | 45¢ | 73% | NO | -$4.68 |
| 2026-12-06 | SEA | YES | 14¢ | 36% | YES | $8.51 |
| 2026-12-06 | NYC | NO | 8¢ | 29% | YES | -$0.86 |
| 2026-12-06 | MIN | NO | 34¢ | 78% | YES | -$3.56 |
| 2026-12-06 | EWR | NO | 11¢ | 23% | YES | -$1.17 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
