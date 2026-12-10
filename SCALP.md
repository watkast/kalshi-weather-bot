# Range-Scalp Bot

*Updated Thu Dec 10 16:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84177 | 73414 | 10763 (207) | 3 | $-22821.34 | -4.3% |
| **+10¢** | 62496 | 49894 | 12602 (259) | 4 | $-21621.18 | -5.5% |
| **+15¢** | 52322 | 38751 | 13571 (324) | 5 | $-19605.40 | -6.0% |
| **+20¢** | 46573 | 32301 | 14272 (400) | 6 | $-17702.94 | -6.1% |
| **+10¢ (15¢ stop)** | 102151 | 101875 | 276 (167) | 1 | $-37725.12 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 16:21 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-10 16:21 | +20 | BTC | UP | 0.70 | open |  |
| 12-10 16:21 | +15 | BTC | UP | 0.70 | open |  |
| 12-10 16:21 | +10 | BTC | UP | 0.71 | open |  |
| 12-10 16:21 | +5 | BTC | UP | 0.71 | 0.77 | 0.32 |
| 12-10 16:20 | +10 stop | XRP | DOWN | 0.68 | 0.80 | 0.92 |
| 12-10 16:20 | +10 | XRP | DOWN | 0.68 | 0.80 | 0.92 |
| 12-10 16:20 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.20 |
| 12-10 16:19 | +10 stop | ETH | UP | 0.71 | 0.81 | 0.74 |
| 12-10 16:19 | +5 | ZEC | UP | 0.69 | 0.75 | 0.31 |
| 12-10 16:19 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-10 16:19 | +10 stop | SOL | UP | 0.58 | 0.73 | 1.20 |
| 12-10 16:19 | +5 | BTC | UP | 0.65 | 0.77 | 0.91 |
| 12-10 16:19 | +5 | NEAR | UP | 0.65 | 0.71 | 0.29 |
| 12-10 16:18 | +5 | XRP | DOWN | 0.66 | 0.74 | 0.50 |
| 12-10 16:17 | +10 stop | NEAR | UP | 0.66 | 0.78 | 0.91 |
| 12-10 16:17 | +10 | NEAR | UP | 0.67 | 0.78 | 0.81 |
| 12-10 16:17 | +5 | NEAR | UP | 0.66 | 0.71 | 0.19 |
| 12-10 16:17 | +10 stop | ZEC | UP | 0.61 | 0.75 | 1.10 |
| 12-10 16:17 | +20 | ZEC | UP | 0.61 | open |  |
| 12-10 16:17 | +15 | ZEC | UP | 0.61 | open |  |
| 12-10 16:17 | +10 | ZEC | UP | 0.61 | 0.75 | 1.09 |
| 12-10 16:17 | +5 | ZEC | UP | 0.61 | 0.66 | 0.17 |
| 12-10 16:17 | +10 stop | BTC | UP | 0.54 | 0.64 | 0.65 |
| 12-10 16:17 | +20 | BTC | UP | 0.54 | 0.77 | 1.99 |
| 12-10 16:17 | +15 | BTC | UP | 0.54 | 0.77 | 1.99 |
| 12-10 16:17 | +10 | BTC | UP | 0.54 | 0.64 | 0.65 |
| 12-10 16:17 | +5 | BTC | UP | 0.56 | 0.63 | 0.35 |
| 12-10 16:17 | +10 stop | ETH | UP | 0.54 | 0.65 | 0.76 |
| 12-10 16:17 | +5 | XRP | DOWN | 0.58 | 0.66 | 0.46 |
| 12-10 16:16 | +10 stop | BNB | UP | 0.64 | 0.78 | 1.10 |
| 12-10 16:16 | +20 | BNB | UP | 0.64 | 0.88 | 2.15 |
| 12-10 16:16 | +15 | BNB | UP | 0.64 | 0.82 | 1.52 |
| 12-10 16:16 | +10 | BNB | UP | 0.64 | 0.78 | 1.10 |
| 12-10 16:16 | +5 | BNB | UP | 0.64 | 0.69 | 0.18 |
| 12-10 16:16 | +10 stop | DOGE | DOWN | 0.54 | 0.37 | -2.05 |
| 12-10 16:16 | +20 | DOGE | DOWN | 0.54 | open |  |
| 12-10 16:16 | +15 | DOGE | DOWN | 0.54 | open |  |
| 12-10 16:16 | +10 | DOGE | DOWN | 0.54 | open |  |
| 12-10 16:16 | +5 | DOGE | DOWN | 0.54 | open |  |
