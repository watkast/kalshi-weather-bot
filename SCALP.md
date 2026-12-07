# Range-Scalp Bot

*Updated Mon Dec 07 21:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82145 | 71632 | 10513 (195) | 2 | $-22375.73 | -4.3% |
| **+10¢** | 61059 | 48757 | 12302 (243) | 2 | $-21161.96 | -5.5% |
| **+15¢** | 51131 | 37894 | 13237 (307) | 3 | $-19070.56 | -5.9% |
| **+20¢** | 45504 | 31576 | 13928 (382) | 4 | $-17287.93 | -6.1% |
| **+10¢ (15¢ stop)** | 99780 | 99518 | 262 (156) | 0 | $-36862.97 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 21:49 | +10 stop | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-07 21:49 | +15 | DOGE | UP | 0.66 | open |  |
| 12-07 21:49 | +10 | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-07 21:49 | +5 | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-07 21:49 | +10 stop | SOL | UP | 0.61 | 0.71 | 0.68 |
| 12-07 21:49 | +5 | BNB | UP | 0.69 | 0.74 | 0.21 |
| 12-07 21:48 | +5 | NEAR | DOWN | 0.63 | open |  |
| 12-07 21:48 | +5 | XRP | DOWN | 0.61 | open |  |
| 12-07 21:47 | +10 stop | DOGE | UP | 0.53 | 0.67 | 1.06 |
| 12-07 21:47 | +20 | DOGE | UP | 0.53 | 0.78 | 2.19 |
| 12-07 21:47 | +15 | DOGE | UP | 0.52 | 0.67 | 1.16 |
| 12-07 21:47 | +10 | DOGE | UP | 0.52 | 0.67 | 1.16 |
| 12-07 21:47 | +5 | DOGE | UP | 0.53 | 0.67 | 1.06 |
| 12-07 21:47 | +10 stop | ETH | UP | 0.58 | 0.71 | 0.97 |
| 12-07 21:47 | +20 | ETH | UP | 0.58 | open |  |
| 12-07 21:47 | +15 | ETH | UP | 0.58 | 0.73 | 1.18 |
| 12-07 21:47 | +10 | ETH | UP | 0.58 | 0.71 | 0.98 |
| 12-07 21:47 | +5 | ETH | UP | 0.58 | 0.71 | 0.97 |
| 12-07 21:46 | +10 stop | NEAR | DOWN | 0.62 | 0.29 | -3.62 |
| 12-07 21:46 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-07 21:46 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-07 21:46 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-07 21:46 | +5 | NEAR | DOWN | 0.62 | 0.69 | 0.38 |
| 12-07 21:46 | +5 | BTC | UP | 0.62 | 0.69 | 0.38 |
| 12-07 21:46 | +10 stop | BNB | UP | 0.54 | 0.65 | 0.76 |
| 12-07 21:46 | +20 | BNB | UP | 0.54 | 0.74 | 1.68 |
| 12-07 21:46 | +15 | BNB | UP | 0.54 | 0.71 | 1.37 |
| 12-07 21:46 | +10 | BNB | UP | 0.54 | 0.65 | 0.76 |
| 12-07 21:46 | +5 | BNB | UP | 0.54 | 0.60 | 0.25 |
| 12-07 21:46 | +10 stop | BTC | UP | 0.61 | 0.76 | 1.20 |
| 12-07 21:46 | +20 | BTC | UP | 0.61 | 0.83 | 1.93 |
| 12-07 21:46 | +15 | BTC | UP | 0.61 | 0.76 | 1.20 |
| 12-07 21:46 | +10 | BTC | UP | 0.61 | 0.76 | 1.20 |
| 12-07 21:46 | +5 | BTC | UP | 0.61 | 0.67 | 0.27 |
| 12-07 21:46 | +10 stop | SOL | UP | 0.62 | 0.46 | -1.95 |
| 12-07 21:46 | +20 | SOL | UP | 0.62 | open |  |
| 12-07 21:46 | +15 | SOL | UP | 0.62 | 0.81 | 1.62 |
| 12-07 21:46 | +10 | SOL | UP | 0.62 | 0.81 | 1.62 |
| 12-07 21:46 | +5 | SOL | UP | 0.62 | 0.71 | 0.58 |
| 12-07 21:46 | +10 stop | XRP | DOWN | 0.51 | 0.35 | -1.93 |
