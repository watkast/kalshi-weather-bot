# Range-Scalp Bot

*Updated Wed Dec 30 06:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106604 | 93012 | 13592 (281) | 2 | $-28554.06 | -4.3% |
| **+10¢** | 78812 | 62878 | 15934 (350) | 2 | $-27209.61 | -5.5% |
| **+15¢** | 65907 | 48779 | 17128 (440) | 2 | $-24395.85 | -5.9% |
| **+20¢** | 58652 | 40636 | 18016 (542) | 2 | $-21943.64 | -6.0% |
| **+10¢ (15¢ stop)** | 128238 | 127857 | 381 (229) | 2 | $-45305.70 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 06:22 | +10 stop | NEAR | UP | 0.67 | open |  |
| 12-30 06:22 | +5 | NEAR | UP | 0.71 | open |  |
| 12-30 06:20 | +10 stop | NEAR | UP | 0.63 | 0.73 | 0.69 |
| 12-30 06:20 | +10 | NEAR | UP | 0.64 | open |  |
| 12-30 06:19 | +5 | NEAR | UP | 0.68 | 0.73 | 0.20 |
| 12-30 06:18 | +10 stop | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-30 06:18 | +20 | DOGE | UP | 0.69 | 0.92 | 2.08 |
| 12-30 06:18 | +15 | DOGE | UP | 0.69 | 0.85 | 1.36 |
| 12-30 06:18 | +10 | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-30 06:18 | +5 | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-30 06:18 | +10 stop | BNB | UP | 0.60 | 0.79 | 1.57 |
| 12-30 06:18 | +20 | BNB | UP | 0.61 | 0.83 | 1.94 |
| 12-30 06:18 | +15 | BNB | UP | 0.61 | 0.79 | 1.52 |
| 12-30 06:18 | +10 | BNB | UP | 0.61 | 0.79 | 1.52 |
| 12-30 06:18 | +5 | BNB | UP | 0.60 | 0.69 | 0.54 |
| 12-30 06:17 | +10 stop | BTC | UP | 0.69 | 0.79 | 0.73 |
| 12-30 06:17 | +20 | BTC | UP | 0.69 | 0.92 | 2.05 |
| 12-30 06:17 | +15 | BTC | UP | 0.69 | 0.84 | 1.25 |
| 12-30 06:17 | +10 | BTC | UP | 0.69 | 0.79 | 0.73 |
| 12-30 06:17 | +5 | BTC | UP | 0.69 | 0.79 | 0.73 |
| 12-30 06:17 | +5 | ETH | UP | 0.68 | 0.84 | 1.34 |
| 12-30 06:17 | +10 stop | XRP | UP | 0.66 | 0.79 | 1.02 |
| 12-30 06:17 | +10 | XRP | UP | 0.66 | 0.79 | 1.02 |
| 12-30 06:17 | +5 | XRP | UP | 0.66 | 0.73 | 0.40 |
| 12-30 06:17 | +5 | ZEC | UP | 0.67 | open |  |
| 12-30 06:17 | +10 stop | NEAR | UP | 0.59 | 0.71 | 0.88 |
| 12-30 06:17 | +20 | NEAR | UP | 0.59 | open |  |
| 12-30 06:17 | +15 | NEAR | UP | 0.60 | open |  |
| 12-30 06:17 | +10 | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-30 06:17 | +5 | NEAR | UP | 0.60 | 0.68 | 0.47 |
| 12-30 06:17 | +10 stop | ZEC | UP | 0.60 | open |  |
| 12-30 06:17 | +20 | ZEC | UP | 0.59 | open |  |
| 12-30 06:17 | +15 | ZEC | UP | 0.59 | open |  |
| 12-30 06:17 | +10 | ZEC | UP | 0.60 | open |  |
| 12-30 06:17 | +5 | ZEC | UP | 0.60 | 0.66 | 0.28 |
| 12-30 06:15 | +10 stop | ETH | UP | 0.69 | 0.84 | 1.25 |
| 12-30 06:15 | +20 | ETH | UP | 0.69 | 0.89 | 1.78 |
| 12-30 06:15 | +15 | ETH | UP | 0.69 | 0.84 | 1.25 |
| 12-30 06:15 | +10 | ETH | UP | 0.69 | 0.84 | 1.25 |
| 12-30 06:15 | +5 | ETH | UP | 0.69 | 0.78 | 0.62 |
