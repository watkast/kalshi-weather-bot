# Range-Scalp Bot

*Updated Sat Dec 05 00:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79113 | 69016 | 10097 (177) | 1 | $-21414.63 | -4.3% |
| **+10¢** | 58839 | 47024 | 11815 (223) | 1 | $-20206.50 | -5.5% |
| **+15¢** | 49286 | 36566 | 12720 (284) | 1 | $-18154.81 | -5.9% |
| **+20¢** | 43862 | 30474 | 13388 (357) | 1 | $-16447.70 | -6.0% |
| **+10¢ (15¢ stop)** | 96210 | 95974 | 236 (139) | 1 | $-35652.95 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 00:40 | +10 stop | BNB | DOWN | 0.61 | open |  |
| 12-05 00:39 | +10 stop | BNB | UP | 0.57 | 0.37 | -2.40 |
| 12-05 00:37 | +10 stop | BNB | DOWN | 0.59 | 0.38 | -2.43 |
| 12-05 00:36 | +10 stop | BNB | UP | 0.46 | 0.56 | 0.64 |
| 12-05 00:34 | +5 | DOGE | DOWN | 0.67 | 0.72 | 0.19 |
| 12-05 00:33 | +15 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-05 00:33 | +15 | BNB | DOWN | 0.67 | open |  |
| 12-05 00:33 | +10 stop | BNB | DOWN | 0.68 | 0.44 | -2.74 |
| 12-05 00:33 | +10 | BNB | DOWN | 0.69 | open |  |
| 12-05 00:33 | +10 stop | DOGE | DOWN | 0.68 | 0.79 | 0.85 |
| 12-05 00:33 | +10 | DOGE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-05 00:33 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-05 00:33 | +5 | DOGE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-05 00:32 | +5 | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-05 00:32 | +5 | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-05 00:32 | +10 stop | ETH | DOWN | 0.55 | 0.70 | 1.17 |
| 12-05 00:32 | +20 | ETH | DOWN | 0.55 | 0.81 | 2.31 |
| 12-05 00:32 | +15 | ETH | DOWN | 0.56 | 0.72 | 1.27 |
| 12-05 00:32 | +10 | ETH | DOWN | 0.55 | 0.70 | 1.17 |
| 12-05 00:32 | +5 | ETH | DOWN | 0.55 | 0.62 | 0.35 |
| 12-05 00:32 | +10 stop | ZEC | DOWN | 0.68 | 0.82 | 1.13 |
| 12-05 00:32 | +20 | ZEC | DOWN | 0.70 | 0.92 | 1.95 |
| 12-05 00:32 | +15 | ZEC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-05 00:32 | +10 | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-05 00:32 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-05 00:32 | +10 stop | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-05 00:32 | +20 | XRP | DOWN | 0.70 | 0.91 | 1.90 |
| 12-05 00:32 | +15 | XRP | DOWN | 0.70 | 0.87 | 1.47 |
| 12-05 00:32 | +10 | XRP | DOWN | 0.71 | 0.84 | 1.05 |
| 12-05 00:32 | +5 | XRP | DOWN | 0.71 | 0.76 | 0.22 |
| 12-05 00:31 | +5 | BTC | DOWN | 0.55 | 0.61 | 0.25 |
| 12-05 00:31 | +10 stop | HYPE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-05 00:31 | +20 | HYPE | DOWN | 0.61 | 0.84 | 2.03 |
| 12-05 00:31 | +15 | HYPE | DOWN | 0.60 | 0.84 | 2.13 |
| 12-05 00:31 | +10 | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-05 00:31 | +5 | HYPE | DOWN | 0.60 | 0.68 | 0.47 |
| 12-05 00:31 | +10 stop | BTC | DOWN | 0.54 | 0.66 | 0.86 |
| 12-05 00:31 | +20 | BTC | DOWN | 0.54 | 0.74 | 1.68 |
| 12-05 00:31 | +15 | BTC | DOWN | 0.54 | 0.73 | 1.58 |
| 12-05 00:31 | +10 | BTC | DOWN | 0.53 | 0.66 | 0.96 |
