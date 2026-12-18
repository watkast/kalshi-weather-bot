# Range-Scalp Bot

*Updated Fri Dec 18 21:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90525 | 78974 | 11551 (233) | 1 | $-24271.75 | -4.3% |
| **+10¢** | 67120 | 53607 | 13513 (290) | 3 | $-22846.16 | -5.4% |
| **+15¢** | 56198 | 41658 | 14540 (368) | 4 | $-20492.27 | -5.8% |
| **+20¢** | 50003 | 34720 | 15283 (451) | 4 | $-18351.48 | -5.9% |
| **+10¢ (15¢ stop)** | 109502 | 109195 | 307 (187) | 0 | $-39720.99 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 21:28 | +10 stop | NEAR | UP | 0.53 | 0.69 | 1.27 |
| 12-18 21:28 | +5 | NEAR | UP | 0.68 | 0.79 | 0.82 |
| 12-18 21:28 | +10 stop | NEAR | UP | 0.46 | 0.58 | 0.84 |
| 12-18 21:28 | +5 | NEAR | UP | 0.47 | 0.55 | 0.44 |
| 12-18 21:27 | +10 stop | XRP | UP | 0.57 | 0.03 | -5.59 |
| 12-18 21:27 | +10 stop | XRP | DOWN | 0.38 | 0.64 | 2.26 |
| 12-18 21:27 | +10 stop | BTC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-18 21:27 | +10 stop | ETH | UP | 0.64 | 0.74 | 0.69 |
| 12-18 21:26 | +10 stop | BTC | DOWN | 0.67 | 0.46 | -2.44 |
| 12-18 21:25 | +10 stop | NEAR | DOWN | 0.67 | 0.52 | -1.84 |
| 12-18 21:25 | +10 stop | XRP | UP | 0.66 | 0.38 | -3.13 |
| 12-18 21:25 | +20 | XRP | UP | 0.66 | open |  |
| 12-18 21:25 | +15 | XRP | UP | 0.66 | open |  |
| 12-18 21:25 | +10 | XRP | UP | 0.66 | open |  |
| 12-18 21:25 | +5 | XRP | UP | 0.66 | open |  |
| 12-18 21:25 | +5 | ETH | UP | 0.65 | 0.72 | 0.39 |
| 12-18 21:25 | +5 | BTC | UP | 0.58 | 0.70 | 0.87 |
| 12-18 21:24 | +10 stop | BTC | UP | 0.58 | 0.42 | -1.96 |
| 12-18 21:24 | +20 | BTC | UP | 0.59 | open |  |
| 12-18 21:24 | +15 | BTC | UP | 0.60 | open |  |
| 12-18 21:24 | +10 | BTC | UP | 0.60 | 0.70 | 0.68 |
| 12-18 21:24 | +5 | BTC | UP | 0.60 | 0.67 | 0.37 |
| 12-18 21:24 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-18 21:24 | +10 stop | DOGE | UP | 0.67 | 0.79 | 0.92 |
| 12-18 21:24 | +20 | DOGE | UP | 0.67 | 0.91 | 2.18 |
| 12-18 21:24 | +15 | DOGE | UP | 0.67 | 0.91 | 2.18 |
| 12-18 21:24 | +10 | DOGE | UP | 0.67 | 0.79 | 0.92 |
| 12-18 21:24 | +5 | DOGE | UP | 0.67 | 0.73 | 0.30 |
| 12-18 21:23 | +10 stop | ETH | UP | 0.70 | 0.52 | -2.13 |
| 12-18 21:23 | +5 | ETH | UP | 0.66 | 0.75 | 0.60 |
| 12-18 21:22 | +10 stop | NEAR | UP | 0.55 | 0.37 | -2.15 |
| 12-18 21:22 | +5 | NEAR | UP | 0.56 | 0.61 | 0.15 |
| 12-18 21:22 | +10 stop | BNB | UP | 0.63 | 0.37 | -2.94 |
| 12-18 21:22 | +10 stop | HYPE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-18 21:22 | +20 | HYPE | DOWN | 0.66 | 0.94 | 2.57 |
| 12-18 21:22 | +15 | HYPE | DOWN | 0.68 | 0.94 | 2.37 |
| 12-18 21:22 | +10 | HYPE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-18 21:22 | +5 | HYPE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-18 21:21 | +10 stop | XRP | UP | 0.66 | 0.80 | 1.12 |
| 12-18 21:20 | +10 stop | ETH | DOWN | 0.57 | 0.30 | -3.03 |
