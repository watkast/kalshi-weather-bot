# Range-Scalp Bot

*Updated Sat Dec 19 04:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90996 | 79392 | 11604 (235) | 5 | $-24330.89 | -4.3% |
| **+10¢** | 67476 | 53901 | 13575 (292) | 5 | $-22876.57 | -5.4% |
| **+15¢** | 56486 | 41871 | 14615 (373) | 7 | $-20544.96 | -5.8% |
| **+20¢** | 50261 | 34899 | 15362 (457) | 7 | $-18395.66 | -5.8% |
| **+10¢ (15¢ stop)** | 110029 | 109720 | 309 (188) | 4 | $-39856.13 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 04:06 | +20 | XRP | UP | 0.67 | open |  |
| 12-19 04:06 | +15 | XRP | UP | 0.67 | open |  |
| 12-19 04:06 | +5 | XRP | UP | 0.68 | open |  |
| 12-19 04:05 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 12-19 04:05 | +5 | NEAR | DOWN | 0.65 | open |  |
| 12-19 04:05 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-19 04:05 | +5 | BTC | UP | 0.70 | open |  |
| 12-19 04:05 | +5 | ZEC | UP | 0.57 | 0.62 | 0.15 |
| 12-19 04:04 | +10 stop | XRP | UP | 0.69 | open |  |
| 12-19 04:04 | +10 | XRP | UP | 0.69 | open |  |
| 12-19 04:04 | +5 | XRP | UP | 0.68 | 0.76 | 0.51 |
| 12-19 04:03 | +10 stop | NEAR | UP | 0.50 | 0.61 | 0.75 |
| 12-19 04:03 | +5 | NEAR | UP | 0.50 | 0.61 | 0.75 |
| 12-19 04:03 | +5 | SOL | DOWN | 0.69 | open |  |
| 12-19 04:03 | +10 stop | DOGE | DOWN | 0.48 | 0.59 | 0.75 |
| 12-19 04:03 | +20 | DOGE | DOWN | 0.48 | open |  |
| 12-19 04:03 | +15 | DOGE | DOWN | 0.48 | open |  |
| 12-19 04:03 | +10 | DOGE | DOWN | 0.48 | 0.59 | 0.75 |
| 12-19 04:03 | +5 | DOGE | DOWN | 0.48 | 0.59 | 0.75 |
| 12-19 04:02 | +10 stop | ETH | DOWN | 0.69 | open |  |
| 12-19 04:02 | +10 stop | XRP | UP | 0.54 | 0.64 | 0.65 |
| 12-19 04:02 | +20 | XRP | UP | 0.54 | 0.76 | 1.89 |
| 12-19 04:02 | +15 | XRP | UP | 0.54 | 0.76 | 1.89 |
| 12-19 04:02 | +10 | XRP | UP | 0.54 | 0.64 | 0.65 |
| 12-19 04:02 | +5 | XRP | UP | 0.54 | 0.61 | 0.35 |
| 12-19 04:02 | +10 stop | NEAR | UP | 0.59 | 0.71 | 0.88 |
| 12-19 04:02 | +10 stop | ZEC | UP | 0.64 | 0.49 | -1.85 |
| 12-19 04:02 | +20 | ZEC | UP | 0.64 | open |  |
| 12-19 04:02 | +15 | ZEC | UP | 0.64 | open |  |
| 12-19 04:02 | +10 | ZEC | UP | 0.64 | open |  |
| 12-19 04:02 | +5 | ZEC | UP | 0.64 | 0.69 | 0.18 |
| 12-19 04:02 | +10 stop | HYPE | DOWN | 0.63 | 0.89 | 2.32 |
| 12-19 04:02 | +20 | HYPE | DOWN | 0.63 | 0.89 | 2.36 |
| 12-19 04:02 | +15 | HYPE | DOWN | 0.63 | 0.89 | 2.36 |
| 12-19 04:02 | +10 | HYPE | DOWN | 0.63 | 0.89 | 2.36 |
| 12-19 04:02 | +5 | HYPE | DOWN | 0.63 | 0.69 | 0.28 |
| 12-19 04:02 | +10 stop | SOL | DOWN | 0.64 | 0.48 | -1.92 |
| 12-19 04:02 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-19 04:02 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-19 04:02 | +10 | SOL | DOWN | 0.62 | open |  |
