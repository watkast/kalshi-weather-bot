# Kalshi Paper Bots — Results

*Updated Tue Dec 22, 12:29 PM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1430 | 1396 | 36% | -$590.71 | -10.6% | 34 | Losing |
| **Rain** | 409 | 399 | 30% | -$135.90 | -10.3% | 10 | Losing |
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
| 2026-12-23 | PHIL 67-68 | NO | 49¢ | 77% | Open | — |
| 2026-12-23 | LAX 62-63 | NO | 36¢ | 74% | Open | — |
| 2026-12-23 | DEN 22-23 | NO | 56¢ | 77% | Open | — |
| 2026-12-23 | AUS 61-62 | NO | 65¢ | 97% | Open | — |
| 2026-12-23 | AUS 63-64 | NO | 60¢ | 100% | Open | — |
| 2026-12-23 | AUS 65-66 | NO | 87¢ | 100% | Open | — |
| 2026-12-23 | MIA 83-84 | NO | 29¢ | 74% | Open | — |
| 2026-12-23 | CHI 56-57 | NO | 65¢ | 77% | Open | — |
| 2026-12-23 | CHI 58-59 | NO | 53¢ | 74% | Open | — |
| 2026-12-23 | CHI 60-61 | YES | 7¢ | 19% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2026-12-23 | EWR | NO | 29¢ | 42% | Open | — |
| 2026-12-23 | DEN | YES | 10¢ | 21% | Open | — |
| 2026-12-22 | ATL | NO | 26¢ | 44% | Open | — |
| 2026-12-22 | SATX | NO | 55¢ | 67% | Open | — |
| 2026-12-22 | OKC | NO | 7¢ | 28% | Open | — |
| 2026-12-22 | MIN | YES | 42¢ | 57% | Open | — |
| 2026-12-22 | LEX | YES | 9¢ | 31% | Open | — |
| 2026-12-22 | DEN | YES | 59¢ | 74% | Open | — |
| 2026-12-22 | DAL | NO | 34¢ | 55% | Open | — |
| 2026-12-22 | AUS | NO | 40¢ | 56% | Open | — |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
