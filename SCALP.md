# Range-Scalp Bot

*Updated Fri Jan 01 12:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109599 | 95609 | 13990 (291) | 0 | $-29453.31 | -4.3% |
| **+10¢** | 81024 | 64626 | 16398 (362) | 0 | $-28075.23 | -5.5% |
| **+15¢** | 67730 | 50102 | 17628 (457) | 0 | $-25226.77 | -5.9% |
| **+20¢** | 60269 | 41742 | 18527 (560) | 0 | $-22585.40 | -6.0% |
| **+10¢ (15¢ stop)** | 131746 | 131350 | 396 (239) | 0 | $-46429.11 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 12:47 | +10 stop | DOGE | DOWN | 0.64 | 0.86 | 1.94 |
| 01-01 12:47 | +10 | DOGE | DOWN | 0.64 | 0.86 | 1.94 |
| 01-01 12:47 | +5 | XRP | DOWN | 0.60 | 0.89 | 2.66 |
| 01-01 12:46 | +5 | DOGE | DOWN | 0.67 | 0.86 | 1.65 |
| 01-01 12:46 | +5 | NEAR | DOWN | 0.63 | 0.69 | 0.28 |
| 01-01 12:46 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.93 |
| 01-01 12:46 | +20 | HYPE | DOWN | 0.67 | 0.91 | 2.20 |
| 01-01 12:46 | +15 | HYPE | DOWN | 0.67 | 0.83 | 1.35 |
| 01-01 12:46 | +10 | HYPE | DOWN | 0.67 | 0.79 | 0.93 |
| 01-01 12:46 | +5 | HYPE | DOWN | 0.67 | 0.79 | 0.93 |
| 01-01 12:46 | +10 stop | XRP | DOWN | 0.51 | 0.89 | 3.55 |
| 01-01 12:46 | +20 | XRP | DOWN | 0.51 | 0.89 | 3.55 |
| 01-01 12:46 | +15 | XRP | DOWN | 0.51 | 0.89 | 3.55 |
| 01-01 12:46 | +10 | XRP | DOWN | 0.51 | 0.89 | 3.55 |
| 01-01 12:46 | +5 | XRP | DOWN | 0.51 | 0.57 | 0.24 |
| 01-01 12:46 | +10 stop | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 01-01 12:46 | +20 | ZEC | DOWN | 0.65 | 0.85 | 1.75 |
| 01-01 12:46 | +15 | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 01-01 12:46 | +10 | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 01-01 12:46 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.19 |
| 01-01 12:46 | +10 stop | BTC | DOWN | 0.62 | 0.74 | 0.89 |
| 01-01 12:46 | +20 | BTC | DOWN | 0.62 | 0.94 | 3.04 |
| 01-01 12:46 | +15 | BTC | DOWN | 0.62 | 0.94 | 3.04 |
| 01-01 12:46 | +10 | BTC | DOWN | 0.62 | 0.74 | 0.89 |
| 01-01 12:46 | +5 | BTC | DOWN | 0.62 | 0.74 | 0.89 |
| 01-01 12:46 | +10 stop | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 01-01 12:46 | +20 | DOGE | DOWN | 0.56 | 0.86 | 2.73 |
| 01-01 12:46 | +15 | DOGE | DOWN | 0.56 | 0.86 | 2.73 |
| 01-01 12:46 | +10 | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 01-01 12:46 | +5 | DOGE | DOWN | 0.56 | 0.61 | 0.15 |
| 01-01 12:46 | +10 stop | ETH | DOWN | 0.66 | 0.89 | 2.07 |
| 01-01 12:46 | +20 | ETH | DOWN | 0.66 | 0.89 | 2.07 |
| 01-01 12:46 | +15 | ETH | DOWN | 0.66 | 0.89 | 2.07 |
| 01-01 12:46 | +10 | ETH | DOWN | 0.65 | 0.89 | 2.17 |
| 01-01 12:46 | +5 | ETH | DOWN | 0.65 | 0.71 | 0.29 |
| 01-01 12:46 | +10 stop | NEAR | DOWN | 0.58 | 0.69 | 0.77 |
| 01-01 12:46 | +20 | NEAR | DOWN | 0.58 | 0.83 | 2.22 |
| 01-01 12:46 | +15 | NEAR | DOWN | 0.58 | 0.76 | 1.49 |
| 01-01 12:46 | +10 | NEAR | DOWN | 0.58 | 0.69 | 0.77 |
| 01-01 12:46 | +5 | NEAR | DOWN | 0.58 | 0.66 | 0.46 |
