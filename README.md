# Kalshi Paper Bots — Results

*Updated Mon Dec 28, 3:41 PM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1532 | 1495 | 36% | -$607.86 | -10.1% | 37 | Losing |
| **Rain** | 438 | 432 | 29% | -$184.44 | -12.9% | 6 | Losing |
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
| 2026-12-29 | PHIL 48-49 | NO | 40¢ | 74% | Open | — |
| 2026-12-29 | LAX 62-63 | NO | 45¢ | 86% | Open | — |
| 2026-12-29 | LAX 64-65 | NO | 62¢ | 77% | Open | — |
| 2026-12-29 | DEN 42-43 | NO | 75¢ | 86% | Open | — |
| 2026-12-29 | DEN 44-45 | NO | 58¢ | 77% | Open | — |
| 2026-12-29 | AUS 60-61 | NO | 45¢ | 74% | Open | — |
| 2026-12-29 | MIA 68-69 | YES | 7¢ | 19% | Open | — |
| 2026-12-29 | MIA <66 | NO | 39¢ | 57% | Open | — |
| 2026-12-29 | CHI 40-41 | YES | 12¢ | 23% | Open | — |
| 2026-12-29 | CHI 42-43 | NO | 40¢ | 74% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-29 | NYC | NO | 32¢ | 68% | Open | — |
| 2026-12-29 | EWR | NO | 43¢ | 60% | Open | — |
| 2026-12-29 | TTN | NO | 45¢ | 58% | Open | — |
| 2026-12-29 | DC | NO | 39¢ | 56% | Open | — |
| 2026-12-28 | PIT | YES | 39¢ | 68% | Open | — |
| 2026-12-28 | MIN | YES | 31¢ | 49% | Open | — |
| 2026-12-27 | LEX | NO | 50¢ | 67% | YES | -$5.18 |
| 2026-12-27 | MIA | YES | 28¢ | 46% | NO | -$2.95 |
| 2026-12-27 | TTN | YES | 42¢ | 68% | NO | -$4.38 |
| 2026-12-27 | SEA | NO | 35¢ | 51% | YES | -$3.66 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
