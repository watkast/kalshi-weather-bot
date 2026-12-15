# Range-Scalp Bot

*Updated Tue Dec 15 12:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86779 | 75685 | 11094 (217) | 5 | $-23472.76 | -4.3% |
| **+10¢** | 64422 | 51445 | 12977 (271) | 5 | $-22112.61 | -5.5% |
| **+15¢** | 53923 | 39950 | 13973 (343) | 6 | $-19983.62 | -5.9% |
| **+20¢** | 47986 | 33287 | 14699 (423) | 6 | $-18048.96 | -6.0% |
| **+10¢ (15¢ stop)** | 105158 | 104870 | 288 (175) | 5 | $-38438.40 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 12:19 | +5 | BNB | UP | 0.60 | open |  |
| 12-15 12:19 | +5 | DOGE | UP | 0.67 | open |  |
| 12-15 12:18 | +10 stop | SOL | UP | 0.65 | open |  |
| 12-15 12:18 | +10 | SOL | UP | 0.65 | open |  |
| 12-15 12:18 | +5 | SOL | UP | 0.65 | open |  |
| 12-15 12:18 | +5 | XRP | DOWN | 0.61 | 0.66 | 0.17 |
| 12-15 12:17 | +10 stop | BNB | UP | 0.60 | open |  |
| 12-15 12:17 | +20 | BNB | UP | 0.60 | open |  |
| 12-15 12:17 | +15 | BNB | UP | 0.60 | open |  |
| 12-15 12:17 | +10 | BNB | UP | 0.60 | open |  |
| 12-15 12:17 | +5 | BNB | UP | 0.60 | 0.67 | 0.37 |
| 12-15 12:17 | +10 stop | DOGE | UP | 0.62 | open |  |
| 12-15 12:17 | +20 | DOGE | UP | 0.62 | open |  |
| 12-15 12:17 | +15 | DOGE | UP | 0.62 | open |  |
| 12-15 12:17 | +10 | DOGE | UP | 0.62 | open |  |
| 12-15 12:17 | +5 | DOGE | UP | 0.62 | 0.69 | 0.38 |
| 12-15 12:17 | +10 stop | SOL | UP | 0.52 | 0.62 | 0.65 |
| 12-15 12:17 | +20 | SOL | UP | 0.52 | open |  |
| 12-15 12:17 | +15 | SOL | UP | 0.52 | open |  |
| 12-15 12:17 | +10 | SOL | UP | 0.52 | 0.62 | 0.65 |
| 12-15 12:17 | +5 | SOL | UP | 0.52 | 0.62 | 0.65 |
| 12-15 12:17 | +5 | ZEC | UP | 0.55 | 0.61 | 0.25 |
| 12-15 12:17 | +10 stop | BTC | DOWN | 0.58 | open |  |
| 12-15 12:17 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-15 12:17 | +15 | BTC | DOWN | 0.60 | open |  |
| 12-15 12:17 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-15 12:17 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-15 12:16 | +10 stop | ZEC | UP | 0.49 | 0.61 | 0.85 |
| 12-15 12:16 | +20 | ZEC | UP | 0.49 | 0.71 | 1.87 |
| 12-15 12:16 | +15 | ZEC | UP | 0.48 | 0.65 | 1.36 |
| 12-15 12:16 | +10 | ZEC | UP | 0.48 | 0.61 | 0.95 |
| 12-15 12:16 | +5 | ZEC | UP | 0.48 | 0.56 | 0.44 |
| 12-15 12:16 | +10 stop | NEAR | UP | 0.59 | 0.73 | 1.09 |
| 12-15 12:16 | +20 | NEAR | UP | 0.59 | 0.81 | 1.92 |
| 12-15 12:16 | +15 | NEAR | UP | 0.58 | 0.74 | 1.24 |
| 12-15 12:16 | +10 | NEAR | UP | 0.58 | 0.73 | 1.18 |
| 12-15 12:16 | +5 | NEAR | UP | 0.58 | 0.73 | 1.18 |
| 12-15 12:16 | +10 stop | ETH | DOWN | 0.58 | open |  |
| 12-15 12:16 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-15 12:16 | +15 | ETH | DOWN | 0.60 | open |  |
