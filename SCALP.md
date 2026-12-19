# Range-Scalp Bot

*Updated Sat Dec 19 04:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91025 | 79419 | 11606 (235) | 6 | $-24328.49 | -4.2% |
| **+10¢** | 67492 | 53916 | 13576 (292) | 7 | $-22863.19 | -5.4% |
| **+15¢** | 56500 | 41884 | 14616 (373) | 6 | $-20528.69 | -5.8% |
| **+20¢** | 50273 | 34910 | 15363 (457) | 7 | $-18377.16 | -5.8% |
| **+10¢ (15¢ stop)** | 110072 | 109763 | 309 (188) | 0 | $-39884.30 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 04:25 | +10 stop | NEAR | UP | 0.52 | 0.29 | -2.63 |
| 12-19 04:25 | +10 stop | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-19 04:24 | +10 stop | SOL | UP | 0.51 | 0.64 | 0.95 |
| 12-19 04:23 | +10 stop | BTC | DOWN | 0.50 | 0.67 | 1.36 |
| 12-19 04:23 | +10 stop | HYPE | UP | 0.67 | 0.85 | 1.55 |
| 12-19 04:23 | +15 | HYPE | UP | 0.69 | 0.85 | 1.36 |
| 12-19 04:23 | +10 | HYPE | UP | 0.69 | 0.85 | 1.36 |
| 12-19 04:23 | +5 | HYPE | UP | 0.69 | 0.85 | 1.36 |
| 12-19 04:22 | +5 | NEAR | UP | 0.70 | open |  |
| 12-19 04:22 | +10 stop | HYPE | DOWN | 0.62 | 0.25 | -4.01 |
| 12-19 04:22 | +5 | NEAR | UP | 0.52 | 0.60 | 0.45 |
| 12-19 04:22 | +10 stop | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-19 04:22 | +10 stop | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-19 04:22 | +10 stop | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-19 04:21 | +5 | NEAR | UP | 0.60 | 0.68 | 0.47 |
| 12-19 04:21 | +10 stop | BTC | UP | 0.60 | 0.43 | -2.05 |
| 12-19 04:21 | +10 stop | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 12-19 04:21 | +10 stop | SOL | UP | 0.63 | 0.46 | -2.05 |
| 12-19 04:20 | +10 stop | ETH | DOWN | 0.58 | 0.68 | 0.66 |
| 12-19 04:20 | +10 stop | DOGE | UP | 0.67 | 0.42 | -2.84 |
| 12-19 04:20 | +20 | DOGE | UP | 0.67 | open |  |
| 12-19 04:20 | +15 | DOGE | UP | 0.67 | open |  |
| 12-19 04:20 | +10 | DOGE | UP | 0.68 | open |  |
| 12-19 04:20 | +5 | DOGE | UP | 0.68 | open |  |
| 12-19 04:20 | +5 | ETH | DOWN | 0.57 | 0.63 | 0.25 |
| 12-19 04:20 | +10 stop | XRP | UP | 0.63 | 0.37 | -2.94 |
| 12-19 04:20 | +20 | XRP | UP | 0.63 | open |  |
| 12-19 04:20 | +15 | XRP | UP | 0.63 | open |  |
| 12-19 04:20 | +10 | XRP | UP | 0.64 | open |  |
| 12-19 04:20 | +5 | XRP | UP | 0.64 | open |  |
| 12-19 04:20 | +5 | ETH | UP | 0.45 | 0.54 | 0.54 |
| 12-19 04:19 | +5 | BTC | UP | 0.68 | open |  |
| 12-19 04:19 | +10 stop | NEAR | UP | 0.64 | 0.45 | -2.23 |
| 12-19 04:19 | +10 | NEAR | UP | 0.64 | open |  |
| 12-19 04:19 | +5 | NEAR | UP | 0.64 | 0.69 | 0.19 |
| 12-19 04:19 | +5 | ETH | UP | 0.50 | 0.56 | 0.24 |
| 12-19 04:18 | +10 stop | BNB | UP | 0.64 | 0.43 | -2.40 |
| 12-19 04:18 | +20 | BNB | UP | 0.64 | open |  |
| 12-19 04:18 | +15 | BNB | UP | 0.64 | open |  |
| 12-19 04:18 | +5 | BNB | UP | 0.64 | open |  |
