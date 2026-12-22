# Range-Scalp Bot

*Updated Tue Dec 22 19:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96299 | 83998 | 12301 (251) | 1 | $-25915.66 | -4.3% |
| **+10¢** | 71301 | 56911 | 14390 (307) | 1 | $-24546.56 | -5.5% |
| **+15¢** | 59684 | 44202 | 15482 (391) | 1 | $-22037.81 | -5.9% |
| **+20¢** | 53062 | 36777 | 16285 (481) | 1 | $-19923.16 | -6.0% |
| **+10¢ (15¢ stop)** | 116245 | 115903 | 342 (203) | 0 | $-41979.84 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 19:23 | +10 stop | HYPE | UP | 0.56 | 0.72 | 1.27 |
| 12-22 19:21 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.77 |
| 12-22 19:20 | +15 | NEAR | UP | 0.71 | 0.88 | 1.47 |
| 12-22 19:20 | +5 | NEAR | UP | 0.71 | 0.85 | 1.16 |
| 12-22 19:20 | +10 stop | ETH | UP | 0.62 | 0.76 | 1.10 |
| 12-22 19:20 | +10 stop | HYPE | DOWN | 0.63 | 0.48 | -1.85 |
| 12-22 19:19 | +10 stop | BTC | DOWN | 0.57 | 0.35 | -2.54 |
| 12-22 19:19 | +10 stop | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 12-22 19:19 | +5 | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 12-22 19:19 | +10 stop | SOL | DOWN | 0.67 | 0.51 | -1.94 |
| 12-22 19:19 | +10 stop | DOGE | DOWN | 0.57 | 0.30 | -3.03 |
| 12-22 19:18 | +10 stop | NEAR | UP | 0.64 | 0.75 | 0.79 |
| 12-22 19:18 | +10 | NEAR | UP | 0.64 | 0.75 | 0.79 |
| 12-22 19:18 | +5 | NEAR | UP | 0.64 | 0.69 | 0.18 |
| 12-22 19:18 | +10 stop | BTC | DOWN | 0.54 | 0.64 | 0.65 |
| 12-22 19:17 | +10 stop | BNB | DOWN | 0.66 | 0.37 | -3.23 |
| 12-22 19:17 | +10 stop | DOGE | DOWN | 0.61 | 0.45 | -1.95 |
| 12-22 19:17 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-22 19:17 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-22 19:17 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-22 19:17 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-22 19:17 | +10 stop | HYPE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-22 19:16 | +10 stop | XRP | DOWN | 0.57 | 0.68 | 0.76 |
| 12-22 19:16 | +20 | XRP | DOWN | 0.57 | 0.78 | 1.79 |
| 12-22 19:16 | +15 | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 12-22 19:16 | +10 | XRP | DOWN | 0.57 | 0.68 | 0.76 |
| 12-22 19:16 | +5 | XRP | DOWN | 0.57 | 0.68 | 0.76 |
| 12-22 19:16 | +10 stop | NEAR | UP | 0.53 | 0.65 | 0.86 |
| 12-22 19:16 | +20 | NEAR | UP | 0.53 | 0.75 | 1.88 |
| 12-22 19:16 | +15 | NEAR | UP | 0.53 | 0.69 | 1.27 |
| 12-22 19:16 | +10 | NEAR | UP | 0.53 | 0.65 | 0.86 |
| 12-22 19:16 | +5 | NEAR | UP | 0.53 | 0.65 | 0.86 |
| 12-22 19:16 | +10 stop | ZEC | UP | 0.68 | 0.47 | -2.44 |
| 12-22 19:16 | +20 | ZEC | UP | 0.68 | 0.90 | 2.00 |
| 12-22 19:16 | +15 | ZEC | UP | 0.68 | 0.86 | 1.55 |
| 12-22 19:16 | +10 | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-22 19:16 | +5 | ZEC | UP | 0.68 | 0.73 | 0.20 |
| 12-22 19:16 | +10 stop | SOL | UP | 0.65 | 0.49 | -1.94 |
| 12-22 19:16 | +20 | SOL | UP | 0.65 | 0.86 | 1.85 |
| 12-22 19:16 | +15 | SOL | UP | 0.65 | 0.81 | 1.33 |
