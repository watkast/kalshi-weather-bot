# Range-Scalp Bot

*Updated Fri Dec 04 12:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78603 | 68565 | 10038 (177) | 0 | $-21292.02 | -4.3% |
| **+10¢** | 58467 | 46721 | 11746 (223) | 1 | $-20089.71 | -5.5% |
| **+15¢** | 48976 | 36328 | 12648 (284) | 1 | $-18078.06 | -5.9% |
| **+20¢** | 43584 | 30273 | 13311 (355) | 2 | $-16401.73 | -6.0% |
| **+10¢ (15¢ stop)** | 95615 | 95379 | 236 (139) | 0 | $-35513.68 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 12:51 | +10 stop | NEAR | UP | 0.52 | 0.33 | -2.24 |
| 12-04 12:51 | +5 | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 12-04 12:51 | +10 stop | NEAR | UP | 0.49 | 0.59 | 0.65 |
| 12-04 12:50 | +10 stop | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-04 12:50 | +15 | XRP | DOWN | 0.63 | 0.78 | 1.20 |
| 12-04 12:50 | +10 | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 12-04 12:50 | +5 | XRP | DOWN | 0.66 | 0.71 | 0.19 |
| 12-04 12:50 | +10 stop | SOL | DOWN | 0.70 | 0.85 | 1.28 |
| 12-04 12:50 | +10 | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-04 12:50 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-04 12:50 | +5 | ZEC | DOWN | 0.68 | 0.82 | 1.13 |
| 12-04 12:49 | +10 stop | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-04 12:49 | +20 | ZEC | DOWN | 0.62 | 0.82 | 1.72 |
| 12-04 12:49 | +15 | ZEC | DOWN | 0.62 | 0.82 | 1.72 |
| 12-04 12:49 | +10 | ZEC | DOWN | 0.63 | 0.82 | 1.64 |
| 12-04 12:49 | +5 | ZEC | DOWN | 0.63 | 0.69 | 0.30 |
| 12-04 12:48 | +10 stop | NEAR | DOWN | 0.59 | 0.41 | -2.17 |
| 12-04 12:48 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-04 12:48 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-04 12:48 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-04 12:48 | +5 | NEAR | DOWN | 0.60 | 0.66 | 0.27 |
| 12-04 12:47 | +20 | ETH | DOWN | 0.70 | 0.90 | 1.82 |
| 12-04 12:47 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-04 12:47 | +5 | BNB | DOWN | 0.69 | 0.78 | 0.62 |
| 12-04 12:47 | +15 | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-04 12:47 | +10 stop | BTC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-04 12:47 | +15 | BTC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-04 12:47 | +10 | BTC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-04 12:47 | +5 | BTC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-04 12:46 | +10 stop | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-04 12:46 | +20 | SOL | DOWN | 0.65 | 0.85 | 1.75 |
| 12-04 12:46 | +15 | SOL | DOWN | 0.65 | 0.85 | 1.75 |
| 12-04 12:46 | +10 | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-04 12:46 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-04 12:46 | +10 stop | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-04 12:46 | +20 | DOGE | DOWN | 0.69 | 0.91 | 2.00 |
| 12-04 12:46 | +15 | DOGE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-04 12:46 | +10 | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-04 12:46 | +5 | DOGE | DOWN | 0.70 | 0.79 | 0.63 |
| 12-04 12:46 | +10 stop | XRP | DOWN | 0.62 | 0.75 | 0.99 |
