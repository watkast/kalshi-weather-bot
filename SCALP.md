# Range-Scalp Bot

*Updated Fri Dec 04 11:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78525 | 68493 | 10032 (177) | 2 | $-21294.02 | -4.3% |
| **+10¢** | 58408 | 46672 | 11736 (223) | 2 | $-20083.29 | -5.5% |
| **+15¢** | 48920 | 36283 | 12637 (284) | 3 | $-18085.00 | -5.9% |
| **+20¢** | 43535 | 30234 | 13301 (355) | 3 | $-16420.82 | -6.0% |
| **+10¢ (15¢ stop)** | 95541 | 95305 | 236 (139) | 0 | $-35528.61 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 11:39 | +10 stop | HYPE | UP | 0.60 | 0.76 | 1.27 |
| 12-04 11:39 | +20 | HYPE | UP | 0.61 | 0.81 | 1.72 |
| 12-04 11:39 | +15 | HYPE | UP | 0.62 | 0.81 | 1.62 |
| 12-04 11:39 | +10 | HYPE | UP | 0.65 | 0.76 | 0.81 |
| 12-04 11:39 | +5 | HYPE | UP | 0.62 | 0.68 | 0.24 |
| 12-04 11:39 | +10 stop | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-04 11:39 | +20 | NEAR | UP | 0.51 | open |  |
| 12-04 11:39 | +15 | NEAR | UP | 0.51 | open |  |
| 12-04 11:39 | +10 | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-04 11:39 | +5 | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-04 11:38 | +10 stop | XRP | UP | 0.71 | 0.82 | 0.84 |
| 12-04 11:37 | +5 | NEAR | UP | 0.60 | 0.72 | 0.88 |
| 12-04 11:37 | +10 stop | HYPE | UP | 0.64 | 0.77 | 0.98 |
| 12-04 11:37 | +10 | HYPE | UP | 0.64 | 0.77 | 0.98 |
| 12-04 11:37 | +5 | HYPE | UP | 0.65 | 0.72 | 0.39 |
| 12-04 11:37 | +10 stop | NEAR | UP | 0.57 | 0.72 | 1.17 |
| 12-04 11:37 | +20 | NEAR | UP | 0.57 | 0.78 | 1.79 |
| 12-04 11:37 | +15 | NEAR | UP | 0.57 | 0.78 | 1.76 |
| 12-04 11:37 | +10 | NEAR | UP | 0.57 | 0.72 | 1.17 |
| 12-04 11:37 | +5 | NEAR | UP | 0.57 | 0.64 | 0.35 |
| 12-04 11:36 | +10 stop | XRP | UP | 0.62 | 0.73 | 0.79 |
| 12-04 11:36 | +10 stop | HYPE | UP | 0.51 | 0.64 | 0.95 |
| 12-04 11:36 | +20 | HYPE | UP | 0.51 | 0.72 | 1.77 |
| 12-04 11:36 | +15 | HYPE | UP | 0.51 | 0.72 | 1.77 |
| 12-04 11:36 | +10 | HYPE | UP | 0.51 | 0.64 | 0.95 |
| 12-04 11:36 | +5 | HYPE | UP | 0.52 | 0.57 | 0.14 |
| 12-04 11:35 | +10 stop | BTC | UP | 0.60 | 0.79 | 1.61 |
| 12-04 11:35 | +20 | BTC | UP | 0.60 | 0.81 | 1.82 |
| 12-04 11:35 | +15 | BTC | UP | 0.60 | 0.79 | 1.61 |
| 12-04 11:35 | +10 | BTC | UP | 0.60 | 0.79 | 1.61 |
| 12-04 11:35 | +5 | BTC | UP | 0.62 | 0.79 | 1.41 |
| 12-04 11:34 | +5 | BNB | UP | 0.69 | 0.82 | 1.04 |
| 12-04 11:33 | +10 stop | XRP | DOWN | 0.59 | 0.44 | -1.85 |
| 12-04 11:33 | +20 | XRP | DOWN | 0.59 | open |  |
| 12-04 11:33 | +15 | XRP | DOWN | 0.59 | open |  |
| 12-04 11:33 | +10 | XRP | DOWN | 0.59 | open |  |
| 12-04 11:33 | +5 | XRP | DOWN | 0.59 | open |  |
| 12-04 11:33 | +10 stop | SOL | DOWN | 0.52 | 0.34 | -2.14 |
| 12-04 11:33 | +20 | SOL | DOWN | 0.52 | open |  |
| 12-04 11:33 | +15 | SOL | DOWN | 0.52 | open |  |
