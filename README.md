# Kalshi Paper Bots — Results

*Updated Fri Dec 18, 2:50 AM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1354 | 1323 | 36% | -$563.66 | -10.7% | 31 | Losing |
| **Rain** | 385 | 382 | 30% | -$142.53 | -11.1% | 3 | Losing |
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
| 2026-12-18 | PHIL 49-50 | NO | 58¢ | 77% | Open | — |
| 2026-12-18 | AUS 64-65 | YES | 11¢ | 26% | Open | — |
| 2026-12-18 | PHIL 47-48 | NO | 33¢ | 74% | Open | — |
| 2026-12-18 | LAX 77-78 | NO | 45¢ | 74% | Open | — |
| 2026-12-18 | DEN 50-51 | NO | 60¢ | 77% | Open | — |
| 2026-12-18 | DEN 52-53 | NO | 74¢ | 86% | Open | — |
| 2026-12-18 | AUS 66-67 | NO | 55¢ | 81% | Open | — |
| 2026-12-18 | AUS 68-69 | NO | 77¢ | 91% | Open | — |
| 2026-12-18 | MIA 75-76 | NO | 65¢ | 77% | Open | — |
| 2026-12-18 | MIA 77-78 | NO | 51¢ | 74% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-18 | MIA | NO | 30¢ | 42% | Open | — |
| 2026-12-18 | PIT | NO | 34¢ | 46% | Open | — |
| 2026-12-17 | PIT | YES | 32¢ | 55% | Open | — |
| 2026-12-16 | PHIL | NO | 28¢ | 50% | YES | -$2.95 |
| 2026-12-16 | LEX | YES | 44¢ | 63% | YES | $5.42 |
| 2026-12-14 | NOLA | YES | 62¢ | 78% | YES | $3.63 |
| 2026-12-14 | DAL | NO | 39¢ | 74% | YES | -$4.07 |
| 2026-12-14 | CHI | NO | 46¢ | 60% | YES | -$4.78 |
| 2026-12-13 | SATX | NO | 66¢ | 79% | NO | $3.24 |
| 2026-12-13 | PIT | NO | 5¢ | 21% | YES | -$0.54 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
