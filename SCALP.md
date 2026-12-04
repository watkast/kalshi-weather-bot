# Range-Scalp Bot

*Updated Fri Dec 04 12:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78585 | 68547 | 10038 (177) | 0 | $-21303.80 | -4.3% |
| **+10¢** | 58454 | 46708 | 11746 (223) | 0 | $-20104.42 | -5.5% |
| **+15¢** | 48964 | 36316 | 12648 (284) | 0 | $-18099.26 | -5.9% |
| **+20¢** | 43575 | 30264 | 13311 (355) | 0 | $-16421.45 | -6.0% |
| **+10¢ (15¢ stop)** | 95599 | 95363 | 236 (139) | 0 | $-35518.39 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 12:34 | +5 | ZEC | DOWN | 0.67 | 0.79 | 0.93 |
| 12-04 12:34 | +5 | ZEC | DOWN | 0.62 | 0.69 | 0.33 |
| 12-04 12:33 | +10 stop | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-04 12:33 | +15 | ZEC | DOWN | 0.66 | 0.84 | 1.54 |
| 12-04 12:33 | +10 | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-04 12:33 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-04 12:33 | +5 | BNB | DOWN | 0.70 | 0.76 | 0.32 |
| 12-04 12:32 | +5 | NEAR | DOWN | 0.71 | 0.77 | 0.32 |
| 12-04 12:32 | +10 stop | HYPE | DOWN | 0.59 | 0.73 | 1.06 |
| 12-04 12:32 | +20 | HYPE | DOWN | 0.59 | 0.81 | 1.92 |
| 12-04 12:32 | +15 | HYPE | DOWN | 0.59 | 0.75 | 1.26 |
| 12-04 12:32 | +10 | HYPE | DOWN | 0.59 | 0.73 | 1.06 |
| 12-04 12:32 | +5 | HYPE | DOWN | 0.59 | 0.69 | 0.65 |
| 12-04 12:31 | +10 stop | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-04 12:31 | +20 | BTC | DOWN | 0.64 | 0.84 | 1.73 |
| 12-04 12:31 | +15 | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-04 12:31 | +10 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-04 12:31 | +5 | BTC | DOWN | 0.65 | 0.74 | 0.60 |
| 12-04 12:31 | +10 stop | ZEC | DOWN | 0.57 | 0.76 | 1.54 |
| 12-04 12:31 | +20 | ZEC | DOWN | 0.57 | 0.79 | 1.85 |
| 12-04 12:31 | +15 | ZEC | DOWN | 0.57 | 0.76 | 1.54 |
| 12-04 12:31 | +10 | ZEC | DOWN | 0.57 | 0.76 | 1.59 |
| 12-04 12:31 | +5 | ZEC | DOWN | 0.57 | 0.65 | 0.46 |
| 12-04 12:31 | +10 stop | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-04 12:31 | +20 | ETH | DOWN | 0.70 | 0.92 | 1.97 |
| 12-04 12:31 | +15 | ETH | DOWN | 0.70 | 0.87 | 1.47 |
| 12-04 12:31 | +10 | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-04 12:31 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-04 12:31 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-04 12:31 | +20 | SOL | DOWN | 0.66 | 0.89 | 2.07 |
| 12-04 12:31 | +15 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-04 12:31 | +10 | SOL | DOWN | 0.65 | 0.77 | 0.91 |
| 12-04 12:31 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-04 12:31 | +10 stop | DOGE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-04 12:31 | +20 | DOGE | DOWN | 0.65 | 0.85 | 1.75 |
| 12-04 12:31 | +15 | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-04 12:31 | +10 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-04 12:31 | +5 | DOGE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-04 12:31 | +10 stop | NEAR | DOWN | 0.55 | 0.67 | 0.89 |
| 12-04 12:31 | +20 | NEAR | DOWN | 0.55 | 0.77 | 1.92 |
