# Range-Scalp Bot

*Updated Fri Dec 25 22:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100625 | 87802 | 12823 (263) | 5 | $-26879.62 | -4.2% |
| **+10¢** | 74430 | 59410 | 15020 (321) | 5 | $-25579.51 | -5.5% |
| **+15¢** | 62276 | 46134 | 16142 (405) | 6 | $-22838.69 | -5.8% |
| **+20¢** | 55386 | 38390 | 16996 (504) | 6 | $-20631.66 | -5.9% |
| **+10¢ (15¢ stop)** | 121171 | 120811 | 360 (214) | 3 | $-43282.42 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 22:22 | +10 stop | BNB | DOWN | 0.55 | open |  |
| 12-25 22:22 | +5 | BNB | DOWN | 0.53 | open |  |
| 12-25 22:22 | +5 | SOL | UP | 0.62 | open |  |
| 12-25 22:21 | +10 stop | BTC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-25 22:21 | +10 stop | XRP | DOWN | 0.67 | open |  |
| 12-25 22:21 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-25 22:21 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-25 22:21 | +10 stop | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-25 22:21 | +20 | SOL | UP | 0.55 | open |  |
| 12-25 22:21 | +15 | SOL | UP | 0.55 | open |  |
| 12-25 22:21 | +10 | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-25 22:21 | +5 | SOL | UP | 0.55 | 0.64 | 0.55 |
| 12-25 22:21 | +10 stop | BNB | UP | 0.63 | 0.42 | -2.45 |
| 12-25 22:21 | +15 | BNB | UP | 0.63 | open |  |
| 12-25 22:21 | +10 | BNB | UP | 0.63 | open |  |
| 12-25 22:21 | +5 | BNB | UP | 0.63 | 0.68 | 0.17 |
| 12-25 22:21 | +10 stop | DOGE | UP | 0.66 | open |  |
| 12-25 22:21 | +10 | DOGE | UP | 0.66 | open |  |
| 12-25 22:21 | +5 | DOGE | UP | 0.66 | open |  |
| 12-25 22:20 | +5 | BTC | UP | 0.57 | open |  |
| 12-25 22:20 | +10 stop | ZEC | UP | 0.66 | 0.30 | -3.91 |
| 12-25 22:19 | +10 stop | ETH | DOWN | 0.60 | 0.78 | 1.50 |
| 12-25 22:19 | +5 | HYPE | UP | 0.63 | 0.69 | 0.28 |
| 12-25 22:19 | +5 | DOGE | UP | 0.68 | 0.73 | 0.21 |
| 12-25 22:19 | +5 | ETH | DOWN | 0.65 | 0.78 | 1.01 |
| 12-25 22:19 | +10 stop | BNB | UP | 0.61 | 0.75 | 1.09 |
| 12-25 22:19 | +20 | BNB | UP | 0.61 | open |  |
| 12-25 22:19 | +15 | BNB | UP | 0.63 | 0.79 | 1.31 |
| 12-25 22:19 | +10 | BNB | UP | 0.64 | 0.75 | 0.79 |
| 12-25 22:19 | +5 | BNB | UP | 0.64 | 0.69 | 0.18 |
| 12-25 22:19 | +10 stop | HYPE | UP | 0.61 | 0.75 | 1.09 |
| 12-25 22:19 | +20 | HYPE | UP | 0.61 | 0.82 | 1.82 |
| 12-25 22:19 | +15 | HYPE | UP | 0.61 | 0.82 | 1.82 |
| 12-25 22:19 | +10 | HYPE | UP | 0.61 | 0.75 | 1.09 |
| 12-25 22:19 | +5 | HYPE | UP | 0.59 | 0.65 | 0.27 |
| 12-25 22:19 | +10 | XRP | UP | 0.65 | 0.78 | 1.01 |
| 12-25 22:19 | +5 | XRP | UP | 0.65 | 0.78 | 1.01 |
| 12-25 22:18 | +5 | ETH | DOWN | 0.53 | 0.61 | 0.45 |
| 12-25 22:18 | +20 | ETH | DOWN | 0.59 | 0.87 | 2.55 |
| 12-25 22:17 | +10 stop | XRP | UP | 0.70 | 0.52 | -2.13 |
