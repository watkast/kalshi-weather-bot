# Range-Scalp Bot

*Updated Sun Dec 27 21:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103835 | 90635 | 13200 (270) | 3 | $-27581.76 | -4.2% |
| **+10¢** | 76738 | 61259 | 15479 (329) | 4 | $-26345.12 | -5.5% |
| **+15¢** | 64172 | 47543 | 16629 (413) | 6 | $-23498.46 | -5.8% |
| **+20¢** | 57093 | 39595 | 17498 (513) | 7 | $-21142.84 | -5.9% |
| **+10¢ (15¢ stop)** | 124918 | 124551 | 367 (219) | 0 | $-44332.60 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 21:57 | +5 | HYPE | UP | 0.55 | 0.66 | 0.76 |
| 12-27 21:57 | +10 stop | DOGE | UP | 0.67 | 0.78 | 0.81 |
| 12-27 21:56 | +10 stop | XRP | UP | 0.70 | 0.87 | 1.47 |
| 12-27 21:56 | +5 | HYPE | UP | 0.61 | 0.67 | 0.22 |
| 12-27 21:56 | +10 stop | SOL | UP | 0.57 | 0.69 | 0.87 |
| 12-27 21:56 | +15 | SOL | UP | 0.57 | 0.82 | 2.21 |
| 12-27 21:56 | +10 | SOL | UP | 0.57 | 0.69 | 0.87 |
| 12-27 21:55 | +10 stop | DOGE | DOWN | 0.65 | 0.49 | -1.94 |
| 12-27 21:55 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-27 21:55 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-27 21:55 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-27 21:55 | +10 stop | HYPE | DOWN | 0.45 | 0.20 | -2.80 |
| 12-27 21:55 | +5 | HYPE | DOWN | 0.46 | 0.54 | 0.44 |
| 12-27 21:55 | +10 stop | XRP | DOWN | 0.57 | 0.69 | 0.87 |
| 12-27 21:54 | +5 | ZEC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-27 21:53 | +5 | BNB | DOWN | 0.71 | 0.76 | 0.22 |
| 12-27 21:53 | +10 stop | HYPE | DOWN | 0.59 | 0.71 | 0.88 |
| 12-27 21:52 | +10 stop | BNB | DOWN | 0.56 | 0.69 | 0.97 |
| 12-27 21:52 | +5 | BNB | DOWN | 0.55 | 0.62 | 0.35 |
| 12-27 21:52 | +10 stop | ETH | UP | 0.65 | 0.45 | -2.33 |
| 12-27 21:52 | +10 stop | ZEC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-27 21:52 | +10 | ZEC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-27 21:52 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-27 21:52 | +10 stop | SOL | DOWN | 0.65 | 0.79 | 1.12 |
| 12-27 21:52 | +10 stop | XRP | DOWN | 0.61 | 0.72 | 0.78 |
| 12-27 21:50 | +10 stop | SOL | UP | 0.61 | 0.37 | -2.74 |
| 12-27 21:50 | +5 | SOL | UP | 0.61 | 0.69 | 0.48 |
| 12-27 21:50 | +10 stop | XRP | UP | 0.61 | 0.41 | -2.34 |
| 12-27 21:50 | +10 | XRP | UP | 0.60 | 0.75 | 1.19 |
| 12-27 21:50 | +5 | XRP | UP | 0.60 | 0.75 | 1.19 |
| 12-27 21:50 | +10 stop | ZEC | DOWN | 0.55 | 0.73 | 1.48 |
| 12-27 21:49 | +10 stop | DOGE | DOWN | 0.53 | 0.68 | 1.16 |
| 12-27 21:49 | +10 | DOGE | DOWN | 0.53 | 0.68 | 1.16 |
| 12-27 21:49 | +5 | DOGE | DOWN | 0.54 | 0.68 | 1.06 |
| 12-27 21:49 | +10 stop | BTC | UP | 0.59 | 0.75 | 1.29 |
| 12-27 21:49 | +10 stop | BNB | UP | 0.58 | 0.29 | -3.23 |
| 12-27 21:49 | +10 stop | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-27 21:49 | +10 stop | HYPE | DOWN | 0.64 | 0.44 | -2.35 |
| 12-27 21:49 | +10 | HYPE | DOWN | 0.63 | open |  |
| 12-27 21:49 | +5 | HYPE | DOWN | 0.63 | 0.71 | 0.48 |
