# Kalshi Paper Bots — Results

*Updated Sun Nov 29, 10:59 AM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1135 | 1099 | 36% | -$438.34 | -10.0% | 36 | Losing |
| **Rain** | 331 | 326 | 29% | -$111.39 | -10.5% | 5 | Losing |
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
| 2026-11-30 | PHIL 58-59 | YES | 8¢ | 19% | Open | — |
| 2026-11-30 | PHIL 62-63 | NO | 53¢ | 77% | Open | — |
| 2026-11-30 | LAX 67-68 | NO | 64¢ | 77% | Open | — |
| 2026-11-30 | LAX 69-70 | NO | 52¢ | 74% | Open | — |
| 2026-11-30 | LAX 71-72 | YES | 8¢ | 19% | Open | — |
| 2026-11-30 | DEN 59-60 | NO | 56¢ | 77% | Open | — |
| 2026-11-30 | DEN 61-62 | NO | 65¢ | 86% | Open | — |
| 2026-11-30 | AUS 62-63 | YES | 9¢ | 26% | Open | — |
| 2026-11-30 | AUS 64-65 | NO | 28¢ | 77% | Open | — |
| 2026-11-30 | MIA 81-82 | YES | 6¢ | 19% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-11-30 | LEX | NO | 46¢ | 71% | Open | — |
| 2026-11-29 | TTN | NO | 79¢ | 91% | Open | — |
| 2026-11-29 | PHIL | NO | 65¢ | 90% | Open | — |
| 2026-11-29 | OKC | NO | 69¢ | 98% | Open | — |
| 2026-11-29 | LAX | YES | 20¢ | 60% | Open | — |
| 2026-11-28 | CMH | YES | 6¢ | 26% | NO | -$0.64 |
| 2026-11-28 | PIT | YES | 63¢ | 85% | YES | $3.53 |
| 2026-11-27 | TTN | NO | 7¢ | 44% | YES | -$0.75 |
| 2026-11-27 | PHIL | NO | 16¢ | 53% | YES | -$1.70 |
| 2026-11-27 | NYC | NO | 7¢ | 20% | YES | -$0.75 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
