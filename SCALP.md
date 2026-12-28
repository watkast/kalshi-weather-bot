# Range-Scalp Bot

*Updated Mon Dec 28 00:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103967 | 90733 | 13234 (270) | 1 | $-27746.74 | -4.2% |
| **+10¢** | 76848 | 61331 | 15517 (329) | 2 | $-26510.63 | -5.5% |
| **+15¢** | 64274 | 47605 | 16669 (413) | 4 | $-23655.81 | -5.9% |
| **+20¢** | 57192 | 39653 | 17539 (513) | 5 | $-21290.00 | -5.9% |
| **+10¢ (15¢ stop)** | 125078 | 124711 | 367 (219) | 2 | $-44398.29 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 00:32 | +10 | DOGE | DOWN | 0.69 | open |  |
| 12-28 00:32 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-28 00:31 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 12-28 00:31 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-28 00:31 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-28 00:31 | +10 | BTC | DOWN | 0.70 | open |  |
| 12-28 00:31 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-28 00:31 | +10 stop | DOGE | DOWN | 0.59 | open |  |
| 12-28 00:31 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-28 00:31 | +15 | DOGE | DOWN | 0.59 | open |  |
| 12-28 00:31 | +10 | DOGE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-28 00:31 | +5 | DOGE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-28 00:31 | +10 stop | HYPE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-28 00:31 | +20 | HYPE | DOWN | 0.70 | open |  |
| 12-28 00:31 | +15 | HYPE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-28 00:31 | +10 | HYPE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-28 00:31 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-28 00:31 | +10 stop | NEAR | DOWN | 0.60 | 0.71 | 0.78 |
| 12-28 00:31 | +20 | NEAR | DOWN | 0.60 | 0.82 | 1.92 |
| 12-28 00:31 | +15 | NEAR | DOWN | 0.61 | 0.82 | 1.82 |
| 12-28 00:31 | +10 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 00:31 | +5 | NEAR | DOWN | 0.61 | 0.66 | 0.17 |
| 12-28 00:31 | +10 stop | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-28 00:31 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-28 00:31 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-28 00:31 | +10 | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-28 00:31 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-28 00:31 | +10 stop | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 00:31 | +20 | XRP | DOWN | 0.61 | open |  |
| 12-28 00:31 | +15 | XRP | DOWN | 0.61 | open |  |
| 12-28 00:31 | +10 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 00:31 | +5 | XRP | DOWN | 0.61 | 0.66 | 0.17 |
| 12-28 00:16 | +10 stop | HYPE | UP | 0.64 | 0.76 | 0.90 |
| 12-28 00:16 | +20 | HYPE | UP | 0.64 | 0.88 | 2.15 |
| 12-28 00:16 | +15 | HYPE | UP | 0.64 | 0.79 | 1.21 |
| 12-28 00:16 | +10 | HYPE | UP | 0.64 | 0.76 | 0.90 |
| 12-28 00:16 | +5 | HYPE | UP | 0.64 | 0.72 | 0.48 |
| 12-28 00:16 | +10 stop | NEAR | UP | 0.71 | 0.85 | 1.16 |
| 12-28 00:16 | +20 | NEAR | UP | 0.71 | 0.93 | 2.00 |
| 12-28 00:16 | +10 | NEAR | UP | 0.71 | 0.85 | 1.16 |
