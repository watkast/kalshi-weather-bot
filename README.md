# Kalshi Paper Bots — Results

*Updated Thu Dec 3, 9:30 PM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1192 | 1166 | 36% | -$478.75 | -10.4% | 26 | Losing |
| **Rain** | 344 | 338 | 30% | -$122.76 | -10.9% | 6 | Losing |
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
| 2026-12-04 | PHIL 60-61 | NO | 50¢ | 74% | Open | — |
| 2026-12-04 | LAX 65-66 | NO | 35¢ | 74% | Open | — |
| 2026-12-04 | DEN >51 | NO | 61¢ | 80% | Open | — |
| 2026-12-04 | AUS 80-81 | YES | 5¢ | 23% | Open | — |
| 2026-12-04 | AUS 82-83 | NO | 62¢ | 74% | Open | — |
| 2026-12-04 | AUS 84-85 | NO | 55¢ | 81% | Open | — |
| 2026-12-04 | MIA 84-85 | NO | 38¢ | 74% | Open | — |
| 2026-12-04 | MIA 86-87 | NO | 67¢ | 77% | Open | — |
| 2026-12-04 | CHI 58-59 | NO | 44¢ | 74% | Open | — |
| 2026-12-04 | CHI <58 | YES | 21¢ | 31% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-04 | TTN | NO | 8¢ | 60% | Open | — |
| 2026-12-04 | SFO | NO | 57¢ | 73% | Open | — |
| 2026-12-04 | NOLA | YES | 61¢ | 78% | Open | — |
| 2026-12-04 | ATL | NO | 8¢ | 25% | Open | — |
| 2026-12-03 | LV | YES | 16¢ | 30% | Open | — |
| 2026-12-03 | LAX | NO | 48¢ | 66% | Open | — |
| 2026-12-02 | SEA | YES | 20¢ | 38% | NO | -$2.12 |
| 2026-12-02 | LAX | YES | 63¢ | 82% | NO | -$6.47 |
| 2026-12-02 | DEN | YES | 46¢ | 84% | YES | $5.22 |
| 2026-12-01 | SFO | NO | 33¢ | 50% | YES | -$3.46 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
