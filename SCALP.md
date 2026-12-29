# Range-Scalp Bot

*Updated Tue Dec 29 16:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105863 | 92357 | 13506 (280) | 4 | $-28408.43 | -4.3% |
| **+10¢** | 78251 | 62418 | 15833 (348) | 4 | $-27119.67 | -5.5% |
| **+15¢** | 65437 | 48417 | 17020 (435) | 4 | $-24348.49 | -5.9% |
| **+20¢** | 58249 | 40348 | 17901 (536) | 5 | $-21877.95 | -6.0% |
| **+10¢ (15¢ stop)** | 127381 | 127002 | 379 (227) | 1 | $-45100.57 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 16:57 | +10 stop | ETH | UP | 0.56 | 0.73 | 1.38 |
| 12-29 16:57 | +20 | ETH | UP | 0.58 | open |  |
| 12-29 16:57 | +15 | ETH | UP | 0.56 | 0.73 | 1.38 |
| 12-29 16:57 | +10 | ETH | UP | 0.57 | 0.73 | 1.28 |
| 12-29 16:57 | +5 | ETH | UP | 0.58 | 0.73 | 1.18 |
| 12-29 16:56 | +10 stop | SOL | DOWN | 0.69 | 0.80 | 0.83 |
| 12-29 16:56 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 12-29 16:56 | +10 stop | HYPE | DOWN | 0.55 | 0.73 | 1.48 |
| 12-29 16:55 | +10 stop | HYPE | UP | 0.41 | 0.58 | 1.35 |
| 12-29 16:53 | +10 stop | SOL | UP | 0.69 | 0.41 | -3.12 |
| 12-29 16:53 | +20 | SOL | UP | 0.69 | open |  |
| 12-29 16:53 | +10 | SOL | UP | 0.69 | open |  |
| 12-29 16:53 | +5 | SOL | UP | 0.71 | open |  |
| 12-29 16:52 | +10 stop | HYPE | DOWN | 0.58 | 0.39 | -2.25 |
| 12-29 16:51 | +10 stop | NEAR | UP | 0.63 | 0.40 | -2.64 |
| 12-29 16:51 | +5 | SOL | UP | 0.71 | 0.78 | 0.42 |
| 12-29 16:51 | +10 stop | HYPE | UP | 0.61 | 0.44 | -2.05 |
| 12-29 16:50 | +10 stop | DOGE | UP | 0.68 | 0.80 | 0.92 |
| 12-29 16:50 | +10 stop | NEAR | DOWN | 0.60 | 0.42 | -2.15 |
| 12-29 16:50 | +10 stop | XRP | UP | 0.65 | 0.78 | 1.01 |
| 12-29 16:50 | +10 | XRP | UP | 0.64 | 0.78 | 1.10 |
| 12-29 16:50 | +5 | XRP | UP | 0.66 | 0.78 | 0.91 |
| 12-29 16:49 | +10 stop | ZEC | UP | 0.67 | 0.46 | -2.44 |
| 12-29 16:49 | +20 | ZEC | UP | 0.67 | open |  |
| 12-29 16:49 | +15 | ZEC | UP | 0.67 | open |  |
| 12-29 16:49 | +10 | ZEC | UP | 0.67 | open |  |
| 12-29 16:49 | +5 | ZEC | UP | 0.67 | open |  |
| 12-29 16:49 | +10 stop | SOL | UP | 0.66 | 0.78 | 0.91 |
| 12-29 16:49 | +15 | SOL | UP | 0.66 | open |  |
| 12-29 16:49 | +10 | SOL | UP | 0.66 | 0.78 | 0.91 |
| 12-29 16:49 | +5 | SOL | UP | 0.66 | 0.71 | 0.19 |
| 12-29 16:48 | +10 stop | DOGE | UP | 0.67 | 0.51 | -1.94 |
| 12-29 16:48 | +10 | DOGE | UP | 0.67 | 0.80 | 1.02 |
| 12-29 16:48 | +5 | DOGE | UP | 0.67 | 0.73 | 0.30 |
| 12-29 16:47 | +10 stop | HYPE | UP | 0.69 | 0.53 | -1.93 |
| 12-29 16:47 | +10 | HYPE | UP | 0.69 | open |  |
| 12-29 16:47 | +5 | HYPE | UP | 0.69 | open |  |
| 12-29 16:47 | +10 stop | NEAR | UP | 0.71 | 0.39 | -3.52 |
| 12-29 16:47 | +20 | NEAR | UP | 0.71 | open |  |
| 12-29 16:47 | +15 | NEAR | UP | 0.71 | open |  |
