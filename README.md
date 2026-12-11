# Kalshi Paper Bots — Results

*Updated Thu Dec 10, 11:00 PM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1289 | 1268 | 36% | -$521.50 | -10.3% | 21 | Losing |
| **Rain** | 368 | 363 | 30% | -$142.26 | -11.6% | 5 | Losing |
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
| 2026-12-11 | LAX 69-70 | NO | 62¢ | 77% | Open | — |
| 2026-12-11 | LAX 71-72 | NO | 60¢ | 74% | Open | — |
| 2026-12-11 | LAX <69 | YES | 5¢ | 20% | Open | — |
| 2026-12-11 | DEN 57-58 | YES | 10¢ | 23% | Open | — |
| 2026-12-11 | DEN 61-62 | NO | 66¢ | 81% | Open | — |
| 2026-12-11 | DEN >62 | NO | 72¢ | 88% | Open | — |
| 2026-12-10 | PHIL 52-53 | NO | 59¢ | 77% | Open | — |
| 2026-12-10 | PHIL 54-55 | NO | 62¢ | 74% | Open | — |
| 2026-12-10 | LAX 75-76 | YES | 10¢ | 26% | Open | — |
| 2026-12-10 | LAX 77-78 | NO | 64¢ | 81% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-10 | TTN | YES | 24¢ | 51% | Open | — |
| 2026-12-10 | PIT | YES | 25¢ | 40% | Open | — |
| 2026-12-10 | NYC | YES | 13¢ | 26% | Open | — |
| 2026-12-10 | EWR | YES | 14¢ | 25% | Open | — |
| 2026-12-10 | ATL | NO | 62¢ | 83% | Open | — |
| 2026-12-09 | SATX | YES | 17¢ | 32% | NO | -$1.80 |
| 2026-12-09 | NOLA | NO | 26¢ | 67% | YES | -$2.74 |
| 2026-12-09 | CLL | NO | 50¢ | 66% | NO | $4.82 |
| 2026-12-09 | MIN | YES | 21¢ | 70% | NO | -$2.22 |
| 2026-12-08 | CLL | NO | 72¢ | 89% | YES | -$7.35 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
