# Range-Scalp Bot

*Updated Tue Dec 29 06:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105410 | 91963 | 13447 (277) | 2 | $-28313.81 | -4.3% |
| **+10¢** | 77915 | 62156 | 15759 (343) | 2 | $-27008.74 | -5.5% |
| **+15¢** | 65167 | 48233 | 16934 (427) | 3 | $-24186.61 | -5.9% |
| **+20¢** | 58002 | 40189 | 17813 (528) | 3 | $-21747.45 | -6.0% |
| **+10¢ (15¢ stop)** | 126846 | 126472 | 374 (222) | 0 | $-44889.00 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 06:43 | +10 stop | ETH | UP | 0.39 | 0.66 | 2.37 |
| 12-29 06:43 | +10 stop | NEAR | UP | 0.44 | 0.58 | 1.04 |
| 12-29 06:43 | +5 | NEAR | UP | 0.55 | open |  |
| 12-29 06:42 | +10 stop | ZEC | UP | 0.59 | 0.73 | 1.13 |
| 12-29 06:42 | +10 | ZEC | UP | 0.59 | 0.73 | 1.13 |
| 12-29 06:42 | +5 | ZEC | UP | 0.59 | 0.73 | 1.11 |
| 12-29 06:42 | +10 stop | ETH | DOWN | 0.63 | 0.35 | -3.13 |
| 12-29 06:41 | +10 stop | DOGE | DOWN | 0.61 | 0.37 | -2.74 |
| 12-29 06:41 | +10 stop | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-29 06:41 | +20 | BTC | UP | 0.70 | 0.95 | 2.27 |
| 12-29 06:41 | +15 | BTC | UP | 0.69 | 0.88 | 1.67 |
| 12-29 06:41 | +10 | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-29 06:41 | +5 | BTC | UP | 0.69 | 0.78 | 0.62 |
| 12-29 06:40 | +5 | NEAR | DOWN | 0.67 | 0.74 | 0.40 |
| 12-29 06:40 | +10 stop | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-29 06:40 | +10 stop | ETH | DOWN | 0.71 | 0.56 | -1.83 |
| 12-29 06:40 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-29 06:40 | +10 stop | NEAR | DOWN | 0.62 | 0.74 | 0.89 |
| 12-29 06:40 | +5 | NEAR | DOWN | 0.61 | 0.68 | 0.37 |
| 12-29 06:40 | +10 stop | ZEC | UP | 0.71 | 0.84 | 1.05 |
| 12-29 06:40 | +15 | ZEC | UP | 0.71 | open |  |
| 12-29 06:40 | +10 | ZEC | UP | 0.71 | 0.84 | 1.05 |
| 12-29 06:40 | +5 | ZEC | UP | 0.71 | 0.84 | 1.05 |
| 12-29 06:39 | +10 stop | DOGE | UP | 0.57 | 0.31 | -2.93 |
| 12-29 06:39 | +15 | DOGE | UP | 0.57 | 0.75 | 1.48 |
| 12-29 06:39 | +10 | DOGE | UP | 0.57 | 0.75 | 1.48 |
| 12-29 06:39 | +5 | DOGE | UP | 0.57 | 0.62 | 0.15 |
| 12-29 06:39 | +10 stop | SOL | UP | 0.63 | 0.48 | -1.85 |
| 12-29 06:39 | +20 | SOL | UP | 0.63 | 0.90 | 2.46 |
| 12-29 06:39 | +15 | SOL | UP | 0.63 | 0.78 | 1.20 |
| 12-29 06:39 | +10 | SOL | UP | 0.63 | 0.78 | 1.20 |
| 12-29 06:39 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-29 06:38 | +5 | ETH | UP | 0.60 | 0.65 | 0.17 |
| 12-29 06:37 | +5 | DOGE | UP | 0.68 | 0.75 | 0.40 |
| 12-29 06:37 | +10 stop | NEAR | UP | 0.52 | 0.64 | 0.85 |
| 12-29 06:36 | +10 stop | SOL | UP | 0.66 | 0.78 | 0.91 |
| 12-29 06:36 | +5 | ETH | UP | 0.61 | 0.69 | 0.48 |
| 12-29 06:35 | +10 stop | DOGE | UP | 0.63 | 0.75 | 0.89 |
| 12-29 06:35 | +10 | DOGE | UP | 0.63 | 0.75 | 0.89 |
| 12-29 06:35 | +5 | DOGE | UP | 0.62 | 0.69 | 0.38 |
