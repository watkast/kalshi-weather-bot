# Range-Scalp Bot

*Updated Tue Dec 29 23:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106123 | 92591 | 13532 (281) | 5 | $-28423.28 | -4.3% |
| **+10¢** | 78450 | 62587 | 15863 (350) | 4 | $-27089.99 | -5.5% |
| **+15¢** | 65604 | 48551 | 17053 (438) | 4 | $-24301.80 | -5.9% |
| **+20¢** | 58395 | 40459 | 17936 (539) | 5 | $-21831.56 | -6.0% |
| **+10¢ (15¢ stop)** | 127704 | 127323 | 381 (229) | 0 | $-45233.12 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 23:21 | +10 | XRP | DOWN | 0.67 | 0.80 | 1.02 |
| 12-29 23:21 | +10 stop | DOGE | DOWN | 0.58 | 0.72 | 1.07 |
| 12-29 23:21 | +10 stop | SOL | DOWN | 0.59 | 0.75 | 1.29 |
| 12-29 23:21 | +15 | SOL | DOWN | 0.59 | 0.75 | 1.29 |
| 12-29 23:21 | +10 | SOL | DOWN | 0.59 | 0.75 | 1.29 |
| 12-29 23:21 | +10 stop | XRP | DOWN | 0.63 | 0.80 | 1.41 |
| 12-29 23:21 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 12-29 23:21 | +10 stop | HYPE | UP | 0.66 | 0.34 | -3.52 |
| 12-29 23:21 | +20 | HYPE | UP | 0.66 | open |  |
| 12-29 23:21 | +15 | HYPE | UP | 0.66 | open |  |
| 12-29 23:21 | +10 | HYPE | UP | 0.65 | open |  |
| 12-29 23:21 | +5 | HYPE | UP | 0.65 | open |  |
| 12-29 23:20 | +10 | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-29 23:19 | +5 | ETH | UP | 0.57 | open |  |
| 12-29 23:18 | +10 stop | XRP | UP | 0.64 | 0.35 | -3.23 |
| 12-29 23:18 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-29 23:17 | +10 stop | SOL | UP | 0.62 | 0.35 | -3.03 |
| 12-29 23:17 | +10 stop | DOGE | UP | 0.57 | 0.34 | -2.63 |
| 12-29 23:17 | +20 | DOGE | UP | 0.57 | open |  |
| 12-29 23:17 | +15 | DOGE | UP | 0.57 | open |  |
| 12-29 23:17 | +10 | DOGE | UP | 0.56 | open |  |
| 12-29 23:17 | +5 | DOGE | UP | 0.56 | open |  |
| 12-29 23:17 | +10 stop | ETH | UP | 0.56 | 0.24 | -3.51 |
| 12-29 23:17 | +20 | ETH | UP | 0.56 | open |  |
| 12-29 23:17 | +15 | ETH | UP | 0.56 | open |  |
| 12-29 23:17 | +10 | ETH | UP | 0.56 | open |  |
| 12-29 23:17 | +5 | ETH | UP | 0.56 | 0.61 | 0.15 |
| 12-29 23:17 | +5 | HYPE | UP | 0.61 | 0.71 | 0.68 |
| 12-29 23:17 | +10 stop | BTC | UP | 0.65 | 0.49 | -1.94 |
| 12-29 23:17 | +20 | BTC | UP | 0.65 | open |  |
| 12-29 23:17 | +15 | BTC | UP | 0.65 | open |  |
| 12-29 23:17 | +10 | BTC | UP | 0.65 | open |  |
| 12-29 23:17 | +5 | BTC | UP | 0.65 | open |  |
| 12-29 23:17 | +5 | SOL | UP | 0.67 | open |  |
| 12-29 23:17 | +10 stop | ZEC | DOWN | 0.58 | 0.76 | 1.49 |
| 12-29 23:17 | +20 | ZEC | DOWN | 0.58 | 0.78 | 1.69 |
| 12-29 23:17 | +15 | ZEC | DOWN | 0.58 | 0.76 | 1.49 |
| 12-29 23:17 | +10 | ZEC | DOWN | 0.58 | 0.76 | 1.49 |
| 12-29 23:17 | +5 | ZEC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-29 23:16 | +5 | BNB | DOWN | 0.57 | 0.63 | 0.25 |
