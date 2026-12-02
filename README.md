# Kalshi Paper Bots — Results

*Updated Tue Dec 1, 7:53 PM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1166 | 1141 | 36% | -$462.41 | -10.2% | 25 | Losing |
| **Rain** | 338 | 332 | 30% | -$114.09 | -10.4% | 6 | Losing |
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
| 2026-12-02 | PHIL 49-50 | YES | 5¢ | 19% | Open | — |
| 2026-12-02 | PHIL 51-52 | NO | 31¢ | 74% | Open | — |
| 2026-12-02 | LAX 67-68 | NO | 54¢ | 77% | Open | — |
| 2026-12-02 | LAX 69-70 | NO | 55¢ | 74% | Open | — |
| 2026-12-02 | LAX 71-72 | YES | 6¢ | 19% | Open | — |
| 2026-12-02 | LAX <67 | YES | 7¢ | 20% | Open | — |
| 2026-12-02 | AUS 77-78 | NO | 45¢ | 74% | Open | — |
| 2026-12-02 | MIA 82-83 | YES | 8¢ | 19% | Open | — |
| 2026-12-02 | MIA 84-85 | NO | 46¢ | 74% | Open | — |
| 2026-12-02 | MIA 86-87 | NO | 62¢ | 77% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-02 | SEA | YES | 20¢ | 38% | Open | — |
| 2026-12-02 | LAX | YES | 63¢ | 82% | Open | — |
| 2026-12-02 | DEN | YES | 46¢ | 84% | Open | — |
| 2026-12-01 | SFO | NO | 33¢ | 50% | Open | — |
| 2026-12-01 | SEA | YES | 66¢ | 85% | Open | — |
| 2026-12-01 | MIA | NO | 49¢ | 67% | Open | — |
| 2026-11-30 | MIA | NO | 39¢ | 53% | NO | $5.93 |
| 2026-11-30 | LEX | NO | 46¢ | 71% | YES | -$4.78 |
| 2026-11-29 | TTN | NO | 79¢ | 91% | NO | $1.98 |
| 2026-11-29 | PHIL | NO | 65¢ | 90% | NO | $3.34 |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
