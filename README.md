# Kalshi Paper Bots — Results

*Updated Sat Jan 2, 9:27 AM MT. Paper money only — no real trades. Study pages refresh about every 10 minutes; this page every few hours.*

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
| **Temperature** | 1601 | 1568 | 36% | -$695.54 | -11.0% | 33 | Losing |
| **Rain** | 462 | 450 | 29% | -$168.79 | -11.3% | 12 | Losing |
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
| 2027-01-03 | PHIL 42-43 | NO | 29¢ | 74% | Open | — |
| 2027-01-03 | PHIL 44-45 | YES | 8¢ | 19% | Open | — |
| 2027-01-03 | LAX 60-61 | NO | 46¢ | 74% | Open | — |
| 2027-01-03 | DEN 48-49 | NO | 45¢ | 74% | Open | — |
| 2027-01-03 | DEN <48 | YES | 15¢ | 31% | Open | — |
| 2027-01-03 | AUS 77-78 | NO | 60¢ | 74% | Open | — |
| 2027-01-03 | MIA 76-77 | NO | 35¢ | 86% | Open | — |
| 2027-01-03 | CHI 42-43 | NO | 38¢ | 77% | Open | — |
| 2027-01-03 | CHI <42 | YES | 8¢ | 20% | Open | — |
| 2027-01-03 | NY 39-40 | NO | 29¢ | 74% | Open | — |

## Latest rain bets

| Day | Market | Bet | Paid | Bot's odds | Outcome | P&L |
|---|---|---|---|---|---|---|
| 2027-01-03 | MIA | YES | 23¢ | 38% | Open | — |
| 2027-01-03 | HOU | YES | 60¢ | 83% | Open | — |
| 2027-01-02 | PHIL | NO | 11¢ | 22% | Open | — |
| 2027-01-02 | EWR | YES | 44¢ | 72% | Open | — |
| 2027-01-02 | DC | YES | 37¢ | 51% | Open | — |
| 2027-01-02 | SFO | YES | 80¢ | 98% | Open | — |
| 2027-01-02 | SEA | NO | 37¢ | 74% | Open | — |
| 2027-01-02 | PVD | YES | 8¢ | 33% | Open | — |
| 2027-01-02 | NYC | YES | 54¢ | 68% | Open | — |
| 2027-01-02 | LV | YES | 59¢ | 72% | Open | — |

## The bots

| Bot | What it does | Full log |
|---|---|---|
| Temperature | NWS forecast high vs Kalshi daily high brackets (7 cities) | [trades.csv](trades.csv) |
| Rain | NWS hourly rain chance vs Kalshi "Will it rain?" (28 cities) | [rain_trades.csv](rain_trades.csv) |
| Longshot fade | Bets NO on liquid long shots (YES ≤ 10¢) closing within a week (NFL dropped Sep 27) | [longshot_trades.csv](longshot_trades.csv) |

Retired: the first MLB / NFL / NHL 1¢ bots (replaced by the 1¢ Study) — [mlb_trades.csv](mlb_trades.csv), [nfl_trades.csv](nfl_trades.csv), [nhl_trades.csv](nhl_trades.csv).

Run everything now: **Actions → paper-trade → Run workflow**.
