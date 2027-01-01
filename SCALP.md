# Range-Scalp Bot

*Updated Fri Jan 01 00:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108880 | 94986 | 13894 (289) | 4 | $-29230.57 | -4.3% |
| **+10¢** | 80477 | 64184 | 16293 (361) | 4 | $-27912.77 | -5.5% |
| **+15¢** | 67283 | 49765 | 17518 (456) | 8 | $-25088.07 | -5.9% |
| **+20¢** | 59863 | 41447 | 18416 (559) | 8 | $-22519.70 | -6.0% |
| **+10¢ (15¢ stop)** | 130873 | 130477 | 396 (239) | 5 | $-46287.17 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 00:21 | +10 stop | HYPE | DOWN | 0.54 | open |  |
| 01-01 00:21 | +5 | HYPE | DOWN | 0.58 | open |  |
| 01-01 00:20 | +10 stop | SOL | UP | 0.49 | open |  |
| 01-01 00:19 | +5 | DOGE | UP | 0.60 | 0.67 | 0.37 |
| 01-01 00:19 | +10 stop | NEAR | UP | 0.40 | open |  |
| 01-01 00:19 | +10 | NEAR | UP | 0.40 | open |  |
| 01-01 00:18 | +10 stop | ZEC | DOWN | 0.68 | open |  |
| 01-01 00:18 | +5 | ZEC | DOWN | 0.68 | 0.74 | 0.30 |
| 01-01 00:18 | +5 | ETH | DOWN | 0.64 | open |  |
| 01-01 00:18 | +20 | ZEC | DOWN | 0.66 | open |  |
| 01-01 00:18 | +15 | ZEC | DOWN | 0.66 | open |  |
| 01-01 00:18 | +10 | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 01-01 00:18 | +10 stop | ZEC | DOWN | 0.58 | 0.69 | 0.77 |
| 01-01 00:18 | +5 | ZEC | DOWN | 0.58 | 0.69 | 0.77 |
| 01-01 00:18 | +10 stop | SOL | DOWN | 0.62 | 0.41 | -2.44 |
| 01-01 00:18 | +5 | BNB | UP | 0.61 | 0.74 | 0.99 |
| 01-01 00:17 | +5 | DOGE | UP | 0.58 | 0.63 | 0.15 |
| 01-01 00:17 | +10 stop | NEAR | UP | 0.51 | 0.64 | 0.95 |
| 01-01 00:17 | +10 | NEAR | UP | 0.51 | 0.64 | 0.95 |
| 01-01 00:17 | +10 stop | BTC | UP | 0.61 | 0.71 | 0.68 |
| 01-01 00:17 | +20 | BTC | UP | 0.61 | open |  |
| 01-01 00:17 | +15 | BTC | UP | 0.61 | open |  |
| 01-01 00:17 | +10 | BTC | UP | 0.61 | 0.71 | 0.68 |
| 01-01 00:17 | +5 | BTC | UP | 0.61 | 0.69 | 0.48 |
| 01-01 00:17 | +10 stop | SOL | UP | 0.63 | 0.45 | -2.15 |
| 01-01 00:17 | +20 | SOL | UP | 0.63 | open |  |
| 01-01 00:17 | +15 | SOL | UP | 0.63 | open |  |
| 01-01 00:17 | +10 | SOL | UP | 0.63 | open |  |
| 01-01 00:17 | +5 | SOL | UP | 0.63 | open |  |
| 01-01 00:16 | +5 | NEAR | UP | 0.64 | open |  |
| 01-01 00:16 | +10 stop | BNB | UP | 0.63 | 0.74 | 0.79 |
| 01-01 00:16 | +10 | BNB | UP | 0.63 | 0.74 | 0.79 |
| 01-01 00:16 | +5 | BNB | UP | 0.63 | 0.68 | 0.17 |
| 01-01 00:16 | +5 | HYPE | DOWN | 0.58 | 0.65 | 0.36 |
| 01-01 00:16 | +10 stop | DOGE | UP | 0.63 | 0.73 | 0.69 |
| 01-01 00:16 | +20 | DOGE | UP | 0.63 | open |  |
| 01-01 00:16 | +15 | DOGE | UP | 0.63 | open |  |
| 01-01 00:16 | +10 | DOGE | UP | 0.62 | 0.73 | 0.79 |
| 01-01 00:16 | +5 | DOGE | UP | 0.63 | 0.68 | 0.17 |
| 01-01 00:16 | +10 stop | ZEC | DOWN | 0.49 | 0.28 | -2.43 |
