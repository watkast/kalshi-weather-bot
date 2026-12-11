# Kalshi Paper Bots — Results

*Updated Fri Dec 11, 4:43 PM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1302 | 1276 | 36% | -$521.17 | -10.3% | 26 | Losing |
| **Rain** | 371 | 368 | 30% | -$146.67 | -11.9% | 3 | Losing |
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
| 2026-12-12 | PHIL 48-49 | NO | 42¢ | 74% | Open | — |
| 2026-12-12 | PHIL 50-51 | NO | 65¢ | 81% | Open | — |
| 2026-12-12 | LAX 69-70 | NO | 42¢ | 77% | Open | — |
| 2026-12-12 | LAX 71-72 | YES | 5¢ | 14% | Open | — |
| 2026-12-12 | DEN 36-37 | NO | 36¢ | 91% | Open | — |
| 2026-12-12 | AUS 78-79 | NO | 42¢ | 74% | Open | — |
| 2026-12-12 | MIA 77-78 | NO | 42¢ | 74% | Open | — |
| 2026-12-12 | MIA 79-80 | NO | 60¢ | 77% | Open | — |
| 2026-12-12 | CHI 55-56 | NO | 44¢ | 74% | Open | — |
| 2026-12-12 | CHI 57-58 | NO | 61¢ | 77% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-12 | MIN | NO | 20¢ | 57% | Open | — |
| 2026-12-12 | DEN | YES | 26¢ | 53% | Open | — |
| 2026-12-12 | CLL | YES | 16¢ | 32% | Open | — |
| 2026-12-10 | TTN | YES | 24¢ | 51% | NO | -$2.53 |
| 2026-12-10 | PIT | YES | 25¢ | 40% | NO | -$2.64 |
| 2026-12-10 | NYC | YES | 13¢ | 26% | NO | -$1.38 |
| 2026-12-10 | EWR | YES | 14¢ | 25% | NO | -$1.49 |
| 2026-12-10 | ATL | NO | 62¢ | 83% | NO | $3.63 |
| 2026-12-09 | SATX | YES | 17¢ | 32% | NO | -$1.80 |
| 2026-12-09 | NOLA | NO | 26¢ | 67% | YES | -$2.74 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
