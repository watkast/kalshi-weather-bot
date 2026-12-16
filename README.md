# Kalshi Paper Bots — Results

*Updated Tue Dec 15, 11:04 PM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1323 | 1317 | 36% | -$551.23 | -10.5% | 6 | Losing |
| **Rain** | 382 | 380 | 30% | -$145.00 | -11.4% | 2 | Losing |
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
| 2026-12-16 | LAX 73-74 | YES | 9¢ | 23% | Open | — |
| 2026-12-16 | LAX 75-76 | NO | 45¢ | 74% | Open | — |
| 2026-12-16 | LAX 77-78 | NO | 70¢ | 81% | Open | — |
| 2026-12-16 | DEN 39-40 | NO | 30¢ | 74% | Open | — |
| 2026-12-16 | DEN <39 | YES | 19¢ | 43% | Open | — |
| 2026-12-14 | PHIL 64-65 | NO | 43¢ | 74% | Open | — |
| 2026-12-14 | LAX 72-73 | NO | 38¢ | 74% | YES | -$3.97 |
| 2026-12-14 | DEN 36-37 | NO | 37¢ | 77% | NO | $6.13 |
| 2026-12-14 | AUS 54-55 | NO | 60¢ | 74% | YES | -$6.17 |
| 2026-12-14 | AUS 56-57 | NO | 47¢ | 81% | NO | $5.12 |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-16 | PHIL | NO | 28¢ | 50% | Open | — |
| 2026-12-16 | LEX | YES | 44¢ | 63% | Open | — |
| 2026-12-14 | NOLA | YES | 62¢ | 78% | YES | $3.63 |
| 2026-12-14 | DAL | NO | 39¢ | 74% | YES | -$4.07 |
| 2026-12-14 | CHI | NO | 46¢ | 60% | YES | -$4.78 |
| 2026-12-13 | SATX | NO | 66¢ | 79% | NO | $3.24 |
| 2026-12-13 | PIT | NO | 5¢ | 21% | YES | -$0.54 |
| 2026-12-13 | MIA | NO | 35¢ | 49% | NO | $6.34 |
| 2026-12-13 | DAL | NO | 8¢ | 21% | YES | -$0.86 |
| 2026-12-13 | CLL | NO | 8¢ | 31% | YES | -$0.86 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
