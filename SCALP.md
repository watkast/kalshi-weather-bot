# Range-Scalp Bot

*Updated Fri Dec 04 12:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78557 | 68523 | 10034 (177) | 2 | $-21288.72 | -4.3% |
| **+10¢** | 58429 | 46689 | 11740 (223) | 4 | $-20086.01 | -5.5% |
| **+15¢** | 48941 | 36300 | 12641 (284) | 3 | $-18079.95 | -5.9% |
| **+20¢** | 43552 | 30248 | 13304 (355) | 4 | $-16410.48 | -6.0% |
| **+10¢ (15¢ stop)** | 95576 | 95340 | 236 (139) | 0 | $-35531.94 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 12:11 | +10 stop | BTC | DOWN | 0.45 | 0.61 | 1.25 |
| 12-04 12:11 | +5 | BTC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-04 12:10 | +15 | XRP | DOWN | 0.71 | open |  |
| 12-04 12:10 | +10 | XRP | DOWN | 0.66 | open |  |
| 12-04 12:10 | +10 stop | ETH | UP | 0.50 | 0.68 | 1.46 |
| 12-04 12:10 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 12-04 12:10 | +10 stop | BTC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-04 12:10 | +5 | BTC | DOWN | 0.52 | 0.57 | 0.14 |
| 12-04 12:10 | +10 stop | XRP | DOWN | 0.60 | 0.72 | 0.88 |
| 12-04 12:10 | +10 stop | DOGE | UP | 0.48 | 0.72 | 2.07 |
| 12-04 12:10 | +15 | BTC | UP | 0.43 | 0.67 | 2.06 |
| 12-04 12:10 | +5 | BTC | UP | 0.43 | 0.55 | 0.84 |
| 12-04 12:07 | +10 stop | XRP | UP | 0.68 | 0.39 | -3.26 |
| 12-04 12:07 | +10 stop | BNB | UP | 0.51 | 0.34 | -2.04 |
| 12-04 12:06 | +10 stop | BTC | UP | 0.70 | 0.55 | -1.83 |
| 12-04 12:06 | +10 | BTC | UP | 0.70 | open |  |
| 12-04 12:06 | +5 | BTC | UP | 0.64 | 0.74 | 0.69 |
| 12-04 12:06 | +10 stop | ETH | UP | 0.64 | 0.75 | 0.79 |
| 12-04 12:05 | +5 | BTC | UP | 0.59 | 0.66 | 0.37 |
| 12-04 12:05 | +10 stop | XRP | UP | 0.60 | 0.72 | 0.88 |
| 12-04 12:05 | +5 | HYPE | UP | 0.68 | 0.74 | 0.30 |
| 12-04 12:05 | +10 stop | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 12-04 12:05 | +5 | ZEC | UP | 0.68 | 0.77 | 0.61 |
| 12-04 12:04 | +10 stop | BTC | UP | 0.57 | 0.68 | 0.76 |
| 12-04 12:04 | +20 | BTC | UP | 0.57 | open |  |
| 12-04 12:04 | +15 | BTC | UP | 0.57 | 0.74 | 1.38 |
| 12-04 12:04 | +10 | BTC | UP | 0.57 | 0.68 | 0.76 |
| 12-04 12:04 | +5 | BTC | UP | 0.57 | 0.62 | 0.15 |
| 12-04 12:03 | +10 stop | ZEC | UP | 0.63 | 0.77 | 1.10 |
| 12-04 12:03 | +10 | ZEC | UP | 0.63 | 0.77 | 1.10 |
| 12-04 12:03 | +5 | ZEC | UP | 0.63 | 0.68 | 0.17 |
| 12-04 12:02 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-04 12:02 | +10 | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-04 12:02 | +5 | NEAR | UP | 0.71 | 0.78 | 0.44 |
| 12-04 12:02 | +10 stop | ZEC | UP | 0.56 | 0.66 | 0.66 |
| 12-04 12:02 | +20 | ZEC | UP | 0.56 | 0.77 | 1.79 |
| 12-04 12:02 | +15 | ZEC | UP | 0.56 | 0.72 | 1.27 |
| 12-04 12:02 | +10 | ZEC | UP | 0.56 | 0.66 | 0.66 |
| 12-04 12:02 | +5 | ZEC | UP | 0.55 | 0.66 | 0.76 |
| 12-04 12:02 | +10 stop | ETH | DOWN | 0.60 | 0.40 | -2.34 |
