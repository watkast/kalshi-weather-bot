# Kalshi Paper Bots — Results

*Updated Sun Dec 6, 11:01 AM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1243 | 1208 | 36% | -$497.65 | -10.4% | 35 | Losing |
| **Rain** | 356 | 350 | 30% | -$117.49 | -10.0% | 6 | Losing |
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
| 2026-12-07 | PHIL 66-67 | NO | 54¢ | 77% | Open | — |
| 2026-12-07 | LAX 67-68 | YES | 5¢ | 26% | Open | — |
| 2026-12-07 | LAX 69-70 | NO | 45¢ | 77% | Open | — |
| 2026-12-07 | LAX 71-72 | NO | 60¢ | 86% | Open | — |
| 2026-12-07 | DEN 39-40 | YES | 11¢ | 23% | Open | — |
| 2026-12-07 | DEN 43-44 | NO | 65¢ | 81% | Open | — |
| 2026-12-07 | AUS 60-61 | NO | 37¢ | 74% | Open | — |
| 2026-12-07 | MIA 84-85 | NO | 65¢ | 77% | Open | — |
| 2026-12-07 | MIA 86-87 | NO | 45¢ | 74% | Open | — |
| 2026-12-07 | CHI 41-42 | NO | 61¢ | 74% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-07 | SEA | YES | 83¢ | 94% | Open | — |
| 2026-12-07 | ATL | YES | 45¢ | 73% | Open | — |
| 2026-12-06 | SEA | YES | 14¢ | 36% | Open | — |
| 2026-12-06 | NYC | NO | 8¢ | 29% | Open | — |
| 2026-12-06 | MIN | NO | 34¢ | 78% | Open | — |
| 2026-12-06 | EWR | NO | 11¢ | 23% | Open | — |
| 2026-12-05 | PIT | NO | 55¢ | 74% | YES | -$5.68 |
| 2026-12-05 | DC | YES | 72¢ | 100% | YES | $2.65 |
| 2026-12-05 | DAL | YES | 88¢ | 100% | YES | $1.12 |
| 2026-12-05 | MKE | NO | 19¢ | 56% | YES | -$2.01 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
