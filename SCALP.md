# Range-Scalp Bot

*Updated Sat Dec 19 22:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92231 | 80454 | 11777 (237) | 2 | $-24784.17 | -4.3% |
| **+10¢** | 68382 | 54599 | 13783 (294) | 2 | $-23411.38 | -5.4% |
| **+15¢** | 57245 | 42410 | 14835 (375) | 1 | $-21044.36 | -5.9% |
| **+20¢** | 50932 | 35333 | 15599 (459) | 1 | $-18948.93 | -5.9% |
| **+10¢ (15¢ stop)** | 111509 | 111190 | 319 (192) | 0 | $-40417.56 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 22:27 | +10 stop | NEAR | DOWN | 0.70 | 0.85 | 1.26 |
| 12-19 22:26 | +5 | HYPE | DOWN | 0.70 | 0.79 | 0.63 |
| 12-19 22:25 | +10 | NEAR | UP | 0.68 | open |  |
| 12-19 22:25 | +10 stop | NEAR | UP | 0.69 | 0.35 | -3.71 |
| 12-19 22:25 | +5 | NEAR | UP | 0.70 | open |  |
| 12-19 22:24 | +5 | NEAR | DOWN | 0.52 | 0.57 | 0.14 |
| 12-19 22:24 | +10 stop | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-19 22:24 | +20 | HYPE | DOWN | 0.60 | 0.99 | 3.76 |
| 12-19 22:24 | +15 | HYPE | DOWN | 0.60 | 0.79 | 1.61 |
| 12-19 22:24 | +10 | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-19 22:24 | +5 | HYPE | DOWN | 0.61 | 0.68 | 0.37 |
| 12-19 22:22 | +5 | NEAR | DOWN | 0.60 | 0.67 | 0.37 |
| 12-19 22:22 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-19 22:21 | +10 stop | NEAR | DOWN | 0.63 | 0.42 | -2.45 |
| 12-19 22:21 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.19 |
| 12-19 22:20 | +10 stop | SOL | UP | 0.62 | 0.74 | 0.89 |
| 12-19 22:20 | +10 stop | XRP | UP | 0.71 | 0.85 | 1.16 |
| 12-19 22:19 | +5 | BTC | UP | 0.63 | 0.71 | 0.48 |
| 12-19 22:19 | +10 stop | HYPE | DOWN | 0.58 | 0.33 | -2.84 |
| 12-19 22:19 | +5 | BTC | UP | 0.62 | 0.67 | 0.17 |
| 12-19 22:19 | +5 | ETH | UP | 0.68 | 0.73 | 0.20 |
| 12-19 22:19 | +10 | SOL | UP | 0.63 | 0.74 | 0.79 |
| 12-19 22:18 | +10 stop | NEAR | DOWN | 0.70 | 0.80 | 0.73 |
| 12-19 22:18 | +20 | NEAR | DOWN | 0.70 | 0.99 | 2.77 |
| 12-19 22:18 | +15 | NEAR | DOWN | 0.70 | 0.85 | 1.26 |
| 12-19 22:18 | +5 | NEAR | DOWN | 0.68 | 0.75 | 0.40 |
| 12-19 22:18 | +10 stop | SOL | UP | 0.69 | 0.53 | -1.93 |
| 12-19 22:17 | +5 | ZEC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-19 22:17 | +5 | SOL | UP | 0.67 | 0.74 | 0.42 |
| 12-19 22:17 | +10 stop | NEAR | UP | 0.52 | 0.33 | -2.24 |
| 12-19 22:17 | +10 | NEAR | UP | 0.51 | 0.62 | 0.75 |
| 12-19 22:17 | +5 | NEAR | UP | 0.51 | 0.58 | 0.34 |
| 12-19 22:17 | +10 stop | BTC | UP | 0.68 | 0.88 | 1.76 |
| 12-19 22:17 | +20 | BTC | UP | 0.68 | 0.88 | 1.76 |
| 12-19 22:17 | +15 | BTC | UP | 0.68 | 0.88 | 1.76 |
| 12-19 22:17 | +10 | BTC | UP | 0.68 | 0.88 | 1.76 |
| 12-19 22:17 | +5 | BTC | UP | 0.68 | 0.73 | 0.20 |
| 12-19 22:17 | +10 stop | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-19 22:17 | +20 | DOGE | UP | 0.69 | 0.92 | 2.09 |
| 12-19 22:17 | +15 | DOGE | UP | 0.68 | 0.85 | 1.45 |
