# Range-Scalp Bot

*Updated Mon Dec 21 01:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94059 | 82047 | 12012 (246) | 8 | $-25234.56 | -4.3% |
| **+10¢** | 69703 | 55642 | 14061 (303) | 7 | $-23910.37 | -5.5% |
| **+15¢** | 58329 | 43212 | 15117 (385) | 8 | $-21388.51 | -5.8% |
| **+20¢** | 51877 | 35985 | 15892 (470) | 8 | $-19256.50 | -5.9% |
| **+10¢ (15¢ stop)** | 113653 | 113325 | 328 (198) | 0 | $-41157.56 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 01:19 | +10 stop | SOL | UP | 0.64 | 0.48 | -1.95 |
| 12-21 01:19 | +10 stop | BTC | UP | 0.66 | 0.49 | -2.04 |
| 12-21 01:19 | +15 | BTC | UP | 0.66 | open |  |
| 12-21 01:19 | +10 stop | BNB | UP | 0.56 | 0.35 | -2.44 |
| 12-21 01:19 | +10 stop | NEAR | UP | 0.69 | 0.47 | -2.53 |
| 12-21 01:19 | +10 stop | ETH | UP | 0.67 | 0.44 | -2.64 |
| 12-21 01:19 | +20 | ETH | UP | 0.65 | open |  |
| 12-21 01:19 | +15 | ETH | UP | 0.65 | open |  |
| 12-21 01:19 | +10 | ETH | UP | 0.65 | open |  |
| 12-21 01:19 | +5 | ETH | UP | 0.65 | open |  |
| 12-21 01:19 | +10 stop | XRP | UP | 0.66 | 0.42 | -2.74 |
| 12-21 01:19 | +10 stop | DOGE | UP | 0.70 | 0.49 | -2.43 |
| 12-21 01:19 | +10 stop | HYPE | UP | 0.71 | 0.46 | -2.83 |
| 12-21 01:19 | +10 | BTC | UP | 0.70 | open |  |
| 12-21 01:19 | +5 | BTC | UP | 0.70 | open |  |
| 12-21 01:19 | +10 | DOGE | UP | 0.70 | open |  |
| 12-21 01:18 | +10 stop | ZEC | UP | 0.70 | 0.43 | -3.03 |
| 12-21 01:18 | +10 stop | BNB | DOWN | 0.61 | 0.44 | -2.10 |
| 12-21 01:18 | +10 stop | HYPE | DOWN | 0.51 | 0.36 | -1.85 |
| 12-21 01:18 | +10 | HYPE | DOWN | 0.51 | open |  |
| 12-21 01:17 | +5 | XRP | DOWN | 0.64 | open |  |
| 12-21 01:17 | +10 stop | NEAR | DOWN | 0.62 | 0.46 | -1.95 |
| 12-21 01:17 | +10 | NEAR | DOWN | 0.62 | 0.79 | 1.41 |
| 12-21 01:17 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |
| 12-21 01:17 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-21 01:17 | +5 | DOGE | DOWN | 0.59 | open |  |
| 12-21 01:17 | +10 stop | ZEC | DOWN | 0.57 | 0.36 | -2.45 |
| 12-21 01:17 | +20 | ZEC | DOWN | 0.57 | open |  |
| 12-21 01:17 | +15 | ZEC | DOWN | 0.57 | open |  |
| 12-21 01:17 | +10 | ZEC | DOWN | 0.57 | open |  |
| 12-21 01:17 | +5 | ZEC | DOWN | 0.57 | open |  |
| 12-21 01:17 | +10 stop | SOL | DOWN | 0.56 | 0.40 | -1.95 |
| 12-21 01:17 | +20 | SOL | DOWN | 0.56 | open |  |
| 12-21 01:17 | +15 | SOL | DOWN | 0.56 | open |  |
| 12-21 01:17 | +10 | SOL | DOWN | 0.56 | open |  |
| 12-21 01:17 | +5 | SOL | DOWN | 0.56 | open |  |
| 12-21 01:17 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-21 01:17 | +10 stop | BTC | UP | 0.52 | 0.66 | 1.06 |
| 12-21 01:17 | +20 | BTC | UP | 0.50 | open |  |
| 12-21 01:17 | +15 | BTC | UP | 0.50 | 0.66 | 1.26 |
