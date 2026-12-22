# Range-Scalp Bot

*Updated Tue Dec 22 03:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95555 | 83364 | 12191 (250) | 4 | $-25579.67 | -4.3% |
| **+10¢** | 70773 | 56511 | 14262 (306) | 4 | $-24184.78 | -5.4% |
| **+15¢** | 59229 | 43886 | 15343 (390) | 4 | $-21665.00 | -5.8% |
| **+20¢** | 52670 | 36533 | 16137 (480) | 5 | $-19511.76 | -5.9% |
| **+10¢ (15¢ stop)** | 115372 | 115041 | 331 (199) | 0 | $-41661.63 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 03:42 | +10 stop | XRP | UP | 0.41 | 0.56 | 1.15 |
| 12-22 03:41 | +10 stop | ETH | UP | 0.66 | 0.50 | -1.94 |
| 12-22 03:40 | +5 | ETH | DOWN | 0.38 | 0.49 | 0.75 |
| 12-22 03:40 | +10 stop | XRP | DOWN | 0.67 | 0.47 | -2.34 |
| 12-22 03:40 | +10 stop | ETH | DOWN | 0.59 | 0.40 | -2.24 |
| 12-22 03:40 | +15 | ETH | DOWN | 0.59 | 0.75 | 1.29 |
| 12-22 03:40 | +10 | ETH | DOWN | 0.59 | 0.73 | 1.09 |
| 12-22 03:40 | +5 | ETH | DOWN | 0.59 | 0.68 | 0.57 |
| 12-22 03:40 | +10 stop | SOL | UP | 0.70 | 0.82 | 0.94 |
| 12-22 03:40 | +10 | SOL | UP | 0.70 | 0.82 | 0.94 |
| 12-22 03:40 | +5 | SOL | UP | 0.70 | 0.82 | 0.94 |
| 12-22 03:39 | +10 stop | ZEC | DOWN | 0.68 | 0.87 | 1.67 |
| 12-22 03:39 | +10 stop | XRP | UP | 0.66 | 0.38 | -3.13 |
| 12-22 03:39 | +10 | XRP | UP | 0.66 | open |  |
| 12-22 03:39 | +5 | XRP | UP | 0.66 | open |  |
| 12-22 03:38 | +10 stop | ZEC | UP | 0.63 | 0.42 | -2.45 |
| 12-22 03:37 | +10 stop | SOL | UP | 0.67 | 0.79 | 0.92 |
| 12-22 03:37 | +10 stop | HYPE | DOWN | 0.59 | 0.76 | 1.40 |
| 12-22 03:37 | +10 stop | NEAR | DOWN | 0.51 | 0.74 | 2.03 |
| 12-22 03:36 | +10 stop | SOL | DOWN | 0.69 | 0.44 | -2.83 |
| 12-22 03:36 | +10 stop | BTC | DOWN | 0.61 | 0.45 | -1.95 |
| 12-22 03:35 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-22 03:35 | +10 stop | DOGE | UP | 0.55 | 0.66 | 0.76 |
| 12-22 03:35 | +5 | ZEC | UP | 0.64 | open |  |
| 12-22 03:34 | +10 stop | ETH | DOWN | 0.58 | 0.37 | -2.44 |
| 12-22 03:34 | +10 stop | NEAR | DOWN | 0.66 | 0.48 | -2.14 |
| 12-22 03:34 | +5 | ZEC | UP | 0.56 | 0.61 | 0.15 |
| 12-22 03:33 | +10 stop | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-22 03:33 | +10 stop | SOL | DOWN | 0.59 | 0.71 | 0.88 |
| 12-22 03:33 | +10 stop | XRP | DOWN | 0.67 | 0.78 | 0.81 |
| 12-22 03:33 | +10 stop | BNB | UP | 0.62 | 0.81 | 1.62 |
| 12-22 03:33 | +20 | BNB | UP | 0.63 | 0.87 | 2.15 |
| 12-22 03:33 | +15 | BNB | UP | 0.63 | 0.81 | 1.52 |
| 12-22 03:33 | +10 | BNB | UP | 0.63 | 0.81 | 1.52 |
| 12-22 03:33 | +5 | BNB | UP | 0.62 | 0.68 | 0.27 |
| 12-22 03:33 | +5 | ZEC | UP | 0.56 | 0.62 | 0.25 |
| 12-22 03:32 | +10 stop | HYPE | DOWN | 0.65 | 0.78 | 1.03 |
| 12-22 03:32 | +10 stop | NEAR | UP | 0.52 | 0.33 | -2.24 |
| 12-22 03:32 | +10 stop | ZEC | UP | 0.64 | 0.48 | -1.95 |
| 12-22 03:32 | +20 | ZEC | UP | 0.64 | open |  |
