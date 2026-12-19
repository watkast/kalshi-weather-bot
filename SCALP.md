# Range-Scalp Bot

*Updated Sat Dec 19 23:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92281 | 80497 | 11784 (238) | 0 | $-24789.83 | -4.3% |
| **+10¢** | 68423 | 54634 | 13789 (294) | 0 | $-23411.82 | -5.4% |
| **+15¢** | 57276 | 42436 | 14840 (376) | 0 | $-21020.44 | -5.9% |
| **+20¢** | 50954 | 35350 | 15604 (460) | 0 | $-18928.03 | -5.9% |
| **+10¢ (15¢ stop)** | 111567 | 111248 | 319 (192) | 0 | $-40442.14 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 22:58 | +10 stop | ETH | DOWN | 0.51 | 0.80 | 2.60 |
| 12-19 22:58 | +10 stop | DOGE | DOWN | 0.43 | 0.56 | 0.94 |
| 12-19 22:58 | +10 | DOGE | DOWN | 0.44 | 0.56 | 0.85 |
| 12-19 22:57 | +10 stop | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-19 22:56 | +10 stop | NEAR | UP | 0.53 | 0.87 | 3.14 |
| 12-19 22:56 | +5 | DOGE | UP | 0.68 | 0.88 | 1.76 |
| 12-19 22:56 | +10 stop | BNB | UP | 0.62 | 0.36 | -2.94 |
| 12-19 22:56 | +10 stop | DOGE | UP | 0.67 | 0.52 | -1.84 |
| 12-19 22:56 | +10 stop | XRP | DOWN | 0.66 | 0.76 | 0.71 |
| 12-19 22:56 | +15 | XRP | DOWN | 0.66 | 0.91 | 2.30 |
| 12-19 22:56 | +10 | XRP | DOWN | 0.66 | 0.76 | 0.71 |
| 12-19 22:56 | +5 | XRP | DOWN | 0.66 | 0.76 | 0.71 |
| 12-19 22:54 | +10 stop | NEAR | DOWN | 0.62 | 0.43 | -2.25 |
| 12-19 22:53 | +10 stop | BNB | DOWN | 0.67 | 0.51 | -1.94 |
| 12-19 22:53 | +10 stop | ZEC | DOWN | 0.70 | 0.54 | -1.90 |
| 12-19 22:53 | +10 stop | DOGE | DOWN | 0.62 | 0.46 | -1.95 |
| 12-19 22:53 | +5 | BTC | DOWN | 0.64 | 0.72 | 0.48 |
| 12-19 22:52 | +10 stop | BTC | DOWN | 0.51 | 0.63 | 0.85 |
| 12-19 22:52 | +10 | BTC | DOWN | 0.51 | 0.63 | 0.85 |
| 12-19 22:52 | +5 | BTC | DOWN | 0.51 | 0.57 | 0.24 |
| 12-19 22:52 | +10 stop | SOL | DOWN | 0.51 | 0.67 | 1.26 |
| 12-19 22:51 | +10 stop | HYPE | UP | 0.57 | 0.37 | -2.35 |
| 12-19 22:51 | +20 | HYPE | UP | 0.56 | no | -5.78 |
| 12-19 22:51 | +15 | HYPE | UP | 0.56 | no | -5.78 |
| 12-19 22:51 | +10 | HYPE | UP | 0.56 | no | -5.78 |
| 12-19 22:51 | +5 | HYPE | UP | 0.56 | no | -5.78 |
| 12-19 22:51 | +10 stop | DOGE | UP | 0.60 | 0.37 | -2.64 |
| 12-19 22:51 | +20 | DOGE | UP | 0.60 | 0.88 | 2.55 |
| 12-19 22:51 | +15 | DOGE | UP | 0.60 | 0.88 | 2.55 |
| 12-19 22:51 | +10 | DOGE | UP | 0.60 | 0.71 | 0.78 |
| 12-19 22:51 | +5 | DOGE | UP | 0.60 | 0.65 | 0.17 |
| 12-19 22:51 | +10 stop | NEAR | UP | 0.58 | 0.30 | -3.13 |
| 12-19 22:51 | +10 stop | BNB | UP | 0.58 | 0.30 | -3.17 |
| 12-19 22:50 | +10 stop | XRP | UP | 0.59 | 0.29 | -3.32 |
| 12-19 22:50 | +10 stop | ZEC | UP | 0.60 | 0.40 | -2.32 |
| 12-19 22:49 | +10 stop | DOGE | UP | 0.64 | 0.81 | 1.42 |
| 12-19 22:49 | +10 | DOGE | UP | 0.64 | 0.81 | 1.42 |
| 12-19 22:49 | +5 | DOGE | UP | 0.64 | 0.69 | 0.18 |
| 12-19 22:48 | +5 | NEAR | DOWN | 0.71 | no | 2.75 |
| 12-19 22:47 | +10 stop | DOGE | DOWN | 0.51 | 0.33 | -2.14 |
