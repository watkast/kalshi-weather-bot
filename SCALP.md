# Range-Scalp Bot

*Updated Fri Dec 25 22:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100659 | 87836 | 12823 (263) | 2 | $-26860.12 | -4.2% |
| **+10¢** | 74442 | 59419 | 15023 (321) | 4 | $-25588.13 | -5.5% |
| **+15¢** | 62287 | 46141 | 16146 (405) | 5 | $-22853.65 | -5.9% |
| **+20¢** | 55396 | 38397 | 16999 (504) | 6 | $-20638.37 | -5.9% |
| **+10¢ (15¢ stop)** | 121205 | 120845 | 360 (214) | 1 | $-43294.24 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 22:42 | +10 stop | HYPE | UP | 0.54 | open |  |
| 12-25 22:42 | +10 stop | XRP | UP | 0.61 | 0.75 | 1.09 |
| 12-25 22:42 | +5 | XRP | UP | 0.61 | 0.68 | 0.38 |
| 12-25 22:41 | +10 stop | DOGE | UP | 0.63 | 0.73 | 0.69 |
| 12-25 22:41 | +5 | DOGE | UP | 0.63 | 0.73 | 0.69 |
| 12-25 22:40 | +10 stop | HYPE | DOWN | 0.70 | 0.47 | -2.61 |
| 12-25 22:39 | +10 stop | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-25 22:39 | +5 | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-25 22:39 | +10 stop | ETH | UP | 0.69 | 0.50 | -2.23 |
| 12-25 22:39 | +5 | ETH | UP | 0.69 | 0.77 | 0.52 |
| 12-25 22:37 | +5 | DOGE | UP | 0.60 | 0.68 | 0.47 |
| 12-25 22:37 | +5 | BTC | UP | 0.69 | 0.75 | 0.31 |
| 12-25 22:36 | +10 stop | DOGE | UP | 0.56 | 0.41 | -1.85 |
| 12-25 22:36 | +5 | DOGE | UP | 0.56 | 0.62 | 0.25 |
| 12-25 22:36 | +10 stop | ETH | UP | 0.67 | 0.77 | 0.71 |
| 12-25 22:36 | +5 | BTC | UP | 0.61 | 0.68 | 0.37 |
| 12-25 22:36 | +10 stop | HYPE | DOWN | 0.49 | 0.69 | 1.69 |
| 12-25 22:35 | +10 stop | XRP | UP | 0.59 | 0.75 | 1.29 |
| 12-25 22:35 | +10 stop | BNB | UP | 0.67 | 0.79 | 0.92 |
| 12-25 22:35 | +10 stop | BTC | UP | 0.63 | 0.75 | 0.89 |
| 12-25 22:34 | +5 | NEAR | DOWN | 0.59 | 0.73 | 1.09 |
| 12-25 22:33 | +10 stop | HYPE | UP | 0.56 | 0.36 | -2.35 |
| 12-25 22:33 | +10 stop | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-25 22:33 | +5 | BNB | UP | 0.68 | 0.76 | 0.51 |
| 12-25 22:33 | +5 | BTC | UP | 0.62 | 0.68 | 0.27 |
| 12-25 22:33 | +10 stop | DOGE | UP | 0.70 | 0.50 | -2.33 |
| 12-25 22:33 | +10 | DOGE | UP | 0.70 | open |  |
| 12-25 22:33 | +5 | DOGE | UP | 0.70 | 0.75 | 0.21 |
| 12-25 22:33 | +10 stop | ETH | UP | 0.70 | 0.53 | -2.03 |
| 12-25 22:33 | +20 | ETH | UP | 0.70 | open |  |
| 12-25 22:33 | +15 | ETH | UP | 0.70 | open |  |
| 12-25 22:33 | +10 | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-25 22:33 | +5 | ETH | UP | 0.70 | 0.77 | 0.42 |
| 12-25 22:33 | +10 stop | NEAR | DOWN | 0.55 | 0.73 | 1.48 |
| 12-25 22:33 | +20 | NEAR | DOWN | 0.55 | 0.79 | 2.10 |
| 12-25 22:33 | +15 | NEAR | DOWN | 0.55 | 0.73 | 1.48 |
| 12-25 22:33 | +10 | NEAR | DOWN | 0.55 | 0.73 | 1.48 |
| 12-25 22:33 | +5 | NEAR | DOWN | 0.55 | 0.60 | 0.15 |
| 12-25 22:33 | +5 | SOL | UP | 0.68 | 0.74 | 0.30 |
| 12-25 22:32 | +10 stop | ZEC | UP | 0.56 | 0.37 | -2.25 |
