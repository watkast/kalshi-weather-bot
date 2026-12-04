# Range-Scalp Bot

*Updated Fri Dec 04 15:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78784 | 68728 | 10056 (177) | 0 | $-21321.04 | -4.3% |
| **+10¢** | 58594 | 46828 | 11766 (223) | 0 | $-20097.16 | -5.5% |
| **+15¢** | 49086 | 36418 | 12668 (284) | 0 | $-18063.34 | -5.9% |
| **+20¢** | 43680 | 30348 | 13332 (355) | 0 | $-16382.26 | -6.0% |
| **+10¢ (15¢ stop)** | 95816 | 95580 | 236 (139) | 0 | $-35604.89 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 15:22 | +10 stop | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-04 15:22 | +10 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-04 15:22 | +5 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-04 15:22 | +5 | NEAR | DOWN | 0.69 | 0.78 | 0.62 |
| 12-04 15:22 | +10 stop | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-04 15:22 | +10 stop | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-04 15:22 | +10 stop | ZEC | DOWN | 0.59 | 0.78 | 1.60 |
| 12-04 15:22 | +10 | ZEC | DOWN | 0.58 | 0.78 | 1.69 |
| 12-04 15:22 | +5 | ZEC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-04 15:21 | +10 stop | DOGE | UP | 0.50 | 0.21 | -3.20 |
| 12-04 15:21 | +5 | XRP | DOWN | 0.62 | 0.71 | 0.58 |
| 12-04 15:21 | +10 stop | BNB | DOWN | 0.56 | 0.67 | 0.76 |
| 12-04 15:21 | +10 stop | ETH | DOWN | 0.54 | 0.73 | 1.58 |
| 12-04 15:21 | +10 stop | BTC | DOWN | 0.48 | 0.68 | 1.66 |
| 12-04 15:20 | +10 stop | HYPE | DOWN | 0.43 | 0.57 | 1.04 |
| 12-04 15:19 | +10 stop | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 15:19 | +10 stop | SOL | UP | 0.57 | 0.30 | -3.03 |
| 12-04 15:19 | +10 stop | BNB | UP | 0.53 | 0.35 | -2.14 |
| 12-04 15:18 | +10 stop | DOGE | UP | 0.60 | 0.44 | -1.95 |
| 12-04 15:18 | +10 stop | BTC | UP | 0.62 | 0.46 | -1.95 |
| 12-04 15:17 | +10 stop | ETH | UP | 0.58 | 0.42 | -1.96 |
| 12-04 15:17 | +10 stop | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-04 15:17 | +20 | NEAR | DOWN | 0.67 | 0.87 | 1.76 |
| 12-04 15:17 | +15 | NEAR | DOWN | 0.67 | 0.87 | 1.76 |
| 12-04 15:17 | +10 | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-04 15:17 | +5 | NEAR | DOWN | 0.67 | 0.76 | 0.61 |
| 12-04 15:17 | +10 stop | ZEC | UP | 0.62 | 0.33 | -3.23 |
| 12-04 15:16 | +10 stop | BNB | DOWN | 0.59 | 0.43 | -1.95 |
| 12-04 15:16 | +20 | BNB | DOWN | 0.58 | 0.80 | 1.90 |
| 12-04 15:16 | +15 | BNB | DOWN | 0.58 | 0.74 | 1.28 |
| 12-04 15:16 | +10 | BNB | DOWN | 0.58 | 0.74 | 1.28 |
| 12-04 15:16 | +5 | BNB | DOWN | 0.60 | 0.67 | 0.37 |
| 12-04 15:16 | +10 stop | BTC | DOWN | 0.65 | 0.50 | -1.84 |
| 12-04 15:16 | +20 | BTC | DOWN | 0.64 | 0.87 | 2.05 |
| 12-04 15:16 | +15 | BTC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-04 15:16 | +10 | BTC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-04 15:16 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-04 15:16 | +5 | HYPE | DOWN | 0.53 | 0.65 | 0.86 |
| 12-04 15:16 | +10 stop | ZEC | DOWN | 0.55 | 0.39 | -1.95 |
| 12-04 15:16 | +20 | ZEC | DOWN | 0.55 | 0.78 | 1.99 |
