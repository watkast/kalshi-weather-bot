# Kalshi Paper Bots — Results

*Updated Fri Dec 25, 11:51 AM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1483 | 1442 | 36% | -$577.20 | -10.0% | 41 | Losing |
| **Rain** | 422 | 417 | 29% | -$175.52 | -12.8% | 5 | Losing |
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
| 2026-12-26 | PHIL 48-49 | NO | 65¢ | 77% | Open | — |
| 2026-12-26 | PHIL 50-51 | NO | 46¢ | 86% | Open | — |
| 2026-12-26 | LAX 67-68 | YES | 12¢ | 23% | Open | — |
| 2026-12-26 | LAX 69-70 | NO | 54¢ | 74% | Open | — |
| 2026-12-26 | LAX 71-72 | NO | 62¢ | 81% | Open | — |
| 2026-12-26 | DEN 44-45 | NO | 59¢ | 74% | Open | — |
| 2026-12-26 | DEN <44 | NO | 53¢ | 69% | Open | — |
| 2026-12-26 | AUS 75-76 | NO | 38¢ | 81% | Open | — |
| 2026-12-26 | MIA 75-76 | NO | 41¢ | 74% | Open | — |
| 2026-12-26 | CHI 45-46 | NO | 55¢ | 77% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-26 | NOLA | YES | 14¢ | 32% | Open | — |
| 2026-12-25 | PIT | YES | 16¢ | 33% | Open | — |
| 2026-12-25 | MIA | YES | 58¢ | 73% | Open | — |
| 2026-12-25 | LEX | YES | 10¢ | 36% | Open | — |
| 2026-12-25 | CMH | YES | 9¢ | 20% | Open | — |
| 2026-12-24 | MIA | YES | 75¢ | 95% | NO | -$7.64 |
| 2026-12-24 | MKE | YES | 25¢ | 49% | NO | -$2.64 |
| 2026-12-24 | LEX | YES | 34¢ | 57% | NO | -$3.56 |
| 2026-12-24 | ATL | NO | 42¢ | 57% | YES | -$4.38 |
| 2026-12-24 | CHI | YES | 21¢ | 61% | NO | -$2.22 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
