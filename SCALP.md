# Range-Scalp Bot

*Updated Sun Dec 20 15:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93326 | 81388 | 11938 (246) | 1 | $-25169.95 | -4.3% |
| **+10¢** | 69183 | 55216 | 13967 (303) | 1 | $-23809.97 | -5.5% |
| **+15¢** | 57902 | 42872 | 15030 (385) | 3 | $-21409.18 | -5.9% |
| **+20¢** | 51508 | 35709 | 15799 (470) | 4 | $-19286.59 | -6.0% |
| **+10¢ (15¢ stop)** | 112815 | 112488 | 327 (197) | 1 | $-40824.42 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 15:19 | +10 stop | ZEC | UP | 0.51 | open |  |
| 12-20 15:17 | +10 stop | NEAR | UP | 0.59 | 0.70 | 0.78 |
| 12-20 15:17 | +20 | NEAR | UP | 0.59 | open |  |
| 12-20 15:17 | +15 | NEAR | UP | 0.59 | open |  |
| 12-20 15:17 | +10 | NEAR | UP | 0.59 | 0.70 | 0.78 |
| 12-20 15:17 | +5 | NEAR | UP | 0.59 | 0.66 | 0.37 |
| 12-20 15:16 | +10 stop | XRP | UP | 0.66 | 0.78 | 0.90 |
| 12-20 15:16 | +20 | XRP | UP | 0.66 | 0.87 | 1.85 |
| 12-20 15:16 | +15 | XRP | UP | 0.66 | 0.82 | 1.32 |
| 12-20 15:16 | +10 | XRP | UP | 0.66 | 0.78 | 0.91 |
| 12-20 15:16 | +5 | XRP | UP | 0.66 | 0.73 | 0.40 |
| 12-20 15:16 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-20 15:16 | +20 | SOL | UP | 0.68 | open |  |
| 12-20 15:16 | +15 | SOL | UP | 0.68 | 0.83 | 1.24 |
| 12-20 15:16 | +10 | SOL | UP | 0.68 | 0.78 | 0.71 |
| 12-20 15:16 | +5 | SOL | UP | 0.68 | 0.73 | 0.20 |
| 12-20 15:16 | +10 stop | ZEC | UP | 0.67 | 0.48 | -2.24 |
| 12-20 15:16 | +20 | ZEC | UP | 0.67 | open |  |
| 12-20 15:16 | +15 | ZEC | UP | 0.67 | open |  |
| 12-20 15:16 | +10 | ZEC | UP | 0.67 | open |  |
| 12-20 15:16 | +5 | ZEC | UP | 0.67 | open |  |
| 12-20 15:16 | +10 stop | HYPE | UP | 0.68 | 0.80 | 0.92 |
| 12-20 15:16 | +20 | HYPE | UP | 0.69 | open |  |
| 12-20 15:16 | +15 | HYPE | UP | 0.69 | open |  |
| 12-20 15:16 | +10 | HYPE | UP | 0.69 | 0.80 | 0.83 |
| 12-20 15:16 | +5 | HYPE | UP | 0.69 | 0.74 | 0.21 |
| 12-20 15:16 | +10 stop | DOGE | UP | 0.62 | 0.73 | 0.79 |
| 12-20 15:16 | +20 | DOGE | UP | 0.62 | 0.83 | 1.83 |
| 12-20 15:16 | +15 | DOGE | UP | 0.62 | 0.80 | 1.51 |
| 12-20 15:16 | +10 | DOGE | UP | 0.62 | 0.73 | 0.79 |
| 12-20 15:16 | +5 | DOGE | UP | 0.62 | 0.71 | 0.58 |
| 12-20 15:16 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-20 15:16 | +20 | ETH | UP | 0.68 | 0.88 | 1.76 |
| 12-20 15:16 | +15 | ETH | UP | 0.68 | 0.88 | 1.76 |
| 12-20 15:16 | +10 | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-20 15:16 | +5 | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-20 15:11 | +10 stop | BNB | DOWN | 0.50 | 0.61 | 0.75 |
| 12-20 15:11 | +10 stop | ETH | UP | 0.58 | 0.71 | 0.97 |
| 12-20 15:11 | +15 | ETH | UP | 0.58 | 0.84 | 2.32 |
| 12-20 15:11 | +10 | ETH | UP | 0.58 | 0.71 | 0.97 |
