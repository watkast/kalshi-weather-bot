# Kalshi Paper Bots — Results

*Updated Thu Dec 24, 11:57 AM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1467 | 1429 | 36% | -$580.85 | -10.1% | 38 | Losing |
| **Rain** | 421 | 412 | 29% | -$155.08 | -11.4% | 9 | Losing |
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
| 2026-12-25 | PHIL 45-46 | NO | 81¢ | 97% | Open | — |
| 2026-12-25 | PHIL 47-48 | NO | 51¢ | 100% | Open | — |
| 2026-12-25 | PHIL 49-50 | NO | 83¢ | 100% | Open | — |
| 2026-12-25 | PHIL <45 | YES | 6¢ | 97% | Open | — |
| 2026-12-25 | LAX 67-68 | YES | 14¢ | 26% | Open | — |
| 2026-12-25 | LAX <67 | NO | 16¢ | 57% | Open | — |
| 2026-12-25 | DEN 54-55 | NO | 70¢ | 81% | Open | — |
| 2026-12-25 | AUS 63-64 | NO | 43¢ | 77% | Open | — |
| 2026-12-25 | MIA 67-68 | NO | 79¢ | 95% | Open | — |
| 2026-12-25 | MIA 69-70 | NO | 71¢ | 99% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-25 | PIT | YES | 16¢ | 33% | Open | — |
| 2026-12-25 | MIA | YES | 58¢ | 73% | Open | — |
| 2026-12-25 | LEX | YES | 10¢ | 36% | Open | — |
| 2026-12-25 | CMH | YES | 9¢ | 20% | Open | — |
| 2026-12-24 | MIA | YES | 75¢ | 95% | Open | — |
| 2026-12-24 | MKE | YES | 25¢ | 49% | Open | — |
| 2026-12-24 | LEX | YES | 34¢ | 57% | Open | — |
| 2026-12-24 | ATL | NO | 42¢ | 57% | Open | — |
| 2026-12-24 | CHI | YES | 21¢ | 61% | Open | — |
| 2026-12-23 | TTN | NO | 8¢ | 28% | YES | -$0.86 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
