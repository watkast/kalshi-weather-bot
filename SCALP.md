# Range-Scalp Bot

*Updated Fri Dec 04 16:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78850 | 68781 | 10069 (177) | 0 | $-21370.95 | -4.3% |
| **+10¢** | 58643 | 46862 | 11781 (223) | 1 | $-20158.31 | -5.5% |
| **+15¢** | 49124 | 36441 | 12683 (284) | 1 | $-18118.99 | -5.9% |
| **+20¢** | 43714 | 30367 | 13347 (355) | 1 | $-16427.60 | -6.0% |
| **+10¢ (15¢ stop)** | 95917 | 95681 | 236 (139) | 0 | $-35659.44 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 16:23 | +10 stop | BNB | DOWN | 0.56 | 0.69 | 0.97 |
| 12-04 16:23 | +5 | BNB | DOWN | 0.56 | 0.69 | 0.97 |
| 12-04 16:22 | +10 stop | DOGE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-04 16:22 | +15 | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-04 16:22 | +10 | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-04 16:22 | +5 | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-04 16:22 | +10 stop | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-04 16:21 | +10 | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-04 16:21 | +10 stop | BNB | DOWN | 0.50 | 0.66 | 1.26 |
| 12-04 16:21 | +5 | BNB | DOWN | 0.56 | 0.66 | 0.66 |
| 12-04 16:21 | +10 stop | ETH | DOWN | 0.66 | 0.47 | -2.23 |
| 12-04 16:21 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.24 |
| 12-04 16:21 | +10 stop | DOGE | DOWN | 0.63 | 0.74 | 0.76 |
| 12-04 16:21 | +5 | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-04 16:20 | +10 stop | SOL | DOWN | 0.61 | 0.75 | 1.09 |
| 12-04 16:20 | +10 stop | XRP | DOWN | 0.61 | 0.73 | 0.89 |
| 12-04 16:20 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-04 16:20 | +10 stop | HYPE | DOWN | 0.67 | 0.84 | 1.44 |
| 12-04 16:20 | +10 stop | NEAR | DOWN | 0.65 | 0.79 | 1.09 |
| 12-04 16:19 | +10 stop | DOGE | UP | 0.57 | 0.36 | -2.45 |
| 12-04 16:19 | +5 | BNB | UP | 0.64 | 0.70 | 0.28 |
| 12-04 16:19 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-04 16:18 | +10 stop | SOL | UP | 0.65 | 0.47 | -2.14 |
| 12-04 16:18 | +10 stop | NEAR | UP | 0.63 | 0.45 | -2.11 |
| 12-04 16:17 | +10 stop | ZEC | UP | 0.67 | 0.50 | -2.04 |
| 12-04 16:17 | +10 stop | ETH | UP | 0.63 | 0.41 | -2.54 |
| 12-04 16:17 | +10 stop | XRP | UP | 0.62 | 0.42 | -2.35 |
| 12-04 16:17 | +10 stop | DOGE | UP | 0.69 | 0.52 | -2.03 |
| 12-04 16:17 | +10 stop | HYPE | UP | 0.64 | 0.49 | -1.85 |
| 12-04 16:17 | +10 stop | BNB | UP | 0.67 | 0.39 | -3.08 |
| 12-04 16:17 | +20 | BNB | UP | 0.67 | open |  |
| 12-04 16:17 | +15 | BNB | UP | 0.67 | open |  |
| 12-04 16:17 | +10 | BNB | UP | 0.67 | open |  |
| 12-04 16:17 | +5 | BNB | UP | 0.67 | 0.74 | 0.40 |
| 12-04 16:16 | +5 | XRP | DOWN | 0.58 | 0.65 | 0.36 |
| 12-04 16:16 | +10 stop | BTC | DOWN | 0.65 | 0.49 | -1.94 |
| 12-04 16:16 | +20 | BTC | DOWN | 0.65 | 0.91 | 2.34 |
| 12-04 16:16 | +15 | BTC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-04 16:16 | +10 | BTC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-04 16:16 | +5 | BTC | DOWN | 0.65 | 0.80 | 1.22 |
