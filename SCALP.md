# Range-Scalp Bot

*Updated Wed Dec 23 03:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96823 | 84467 | 12356 (251) | 1 | $-26009.52 | -4.3% |
| **+10¢** | 71681 | 57226 | 14455 (307) | 3 | $-24603.62 | -5.5% |
| **+15¢** | 60005 | 44451 | 15554 (391) | 3 | $-22073.72 | -5.9% |
| **+20¢** | 53351 | 36990 | 16361 (481) | 4 | $-19934.93 | -6.0% |
| **+10¢ (15¢ stop)** | 116835 | 116493 | 342 (203) | 2 | $-42114.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 03:08 | +5 | NEAR | DOWN | 0.46 | 0.57 | 0.74 |
| 12-23 03:08 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 12-23 03:08 | +10 stop | NEAR | DOWN | 0.54 | open |  |
| 12-23 03:07 | +10 stop | XRP | DOWN | 0.57 | 0.67 | 0.66 |
| 12-23 03:06 | +5 | ETH | DOWN | 0.66 | 0.72 | 0.30 |
| 12-23 03:06 | +10 stop | HYPE | UP | 0.59 | 0.34 | -2.83 |
| 12-23 03:06 | +10 stop | ETH | DOWN | 0.63 | 0.78 | 1.20 |
| 12-23 03:06 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-23 03:05 | +10 stop | BTC | DOWN | 0.50 | 0.66 | 1.26 |
| 12-23 03:05 | +10 stop | NEAR | UP | 0.63 | 0.44 | -2.25 |
| 12-23 03:05 | +10 stop | SOL | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 03:05 | +10 | SOL | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 03:05 | +5 | SOL | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 03:05 | +10 stop | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-23 03:05 | +10 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-23 03:05 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 12-23 03:05 | +10 stop | HYPE | DOWN | 0.65 | 0.45 | -2.34 |
| 12-23 03:05 | +10 | HYPE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-23 03:05 | +5 | HYPE | DOWN | 0.65 | 0.71 | 0.29 |
| 12-23 03:05 | +10 stop | DOGE | UP | 0.55 | 0.36 | -2.25 |
| 12-23 03:05 | +10 | DOGE | UP | 0.55 | open |  |
| 12-23 03:05 | +5 | DOGE | UP | 0.55 | 0.61 | 0.25 |
| 12-23 03:04 | +10 stop | BTC | UP | 0.62 | 0.42 | -2.35 |
| 12-23 03:04 | +10 stop | XRP | UP | 0.66 | 0.49 | -2.07 |
| 12-23 03:04 | +20 | ZEC | DOWN | 0.50 | 0.74 | 2.08 |
| 12-23 03:04 | +15 | ZEC | DOWN | 0.50 | 0.74 | 2.08 |
| 12-23 03:04 | +5 | ZEC | DOWN | 0.50 | 0.61 | 0.75 |
| 12-23 03:04 | +10 stop | ETH | DOWN | 0.61 | 0.71 | 0.68 |
| 12-23 03:04 | +10 | ETH | DOWN | 0.62 | 0.72 | 0.68 |
| 12-23 03:04 | +5 | ETH | DOWN | 0.62 | 0.69 | 0.38 |
| 12-23 03:03 | +10 stop | DOGE | DOWN | 0.46 | 0.58 | 0.84 |
| 12-23 03:03 | +20 | DOGE | DOWN | 0.46 | 0.68 | 1.86 |
| 12-23 03:03 | +15 | DOGE | DOWN | 0.46 | 0.63 | 1.35 |
| 12-23 03:03 | +10 | DOGE | DOWN | 0.46 | 0.58 | 0.84 |
| 12-23 03:03 | +5 | DOGE | DOWN | 0.46 | 0.58 | 0.84 |
| 12-23 03:03 | +10 stop | XRP | DOWN | 0.61 | 0.38 | -2.64 |
| 12-23 03:03 | +20 | XRP | DOWN | 0.61 | open |  |
| 12-23 03:03 | +15 | XRP | DOWN | 0.61 | open |  |
| 12-23 03:03 | +10 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-23 03:03 | +5 | XRP | DOWN | 0.61 | 0.67 | 0.27 |
