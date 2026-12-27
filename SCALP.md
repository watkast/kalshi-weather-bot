# Range-Scalp Bot

*Updated Sun Dec 27 19:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103683 | 90509 | 13174 (270) | 1 | $-27478.94 | -4.2% |
| **+10¢** | 76626 | 61176 | 15450 (329) | 1 | $-26241.33 | -5.5% |
| **+15¢** | 64089 | 47490 | 16599 (413) | 1 | $-23397.86 | -5.8% |
| **+20¢** | 57015 | 39545 | 17470 (513) | 1 | $-21071.05 | -5.9% |
| **+10¢ (15¢ stop)** | 124722 | 124355 | 367 (219) | 0 | $-44276.88 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 19:22 | +10 stop | ETH | DOWN | 0.38 | 0.55 | 1.35 |
| 12-27 19:22 | +10 stop | SOL | DOWN | 0.49 | 0.68 | 1.56 |
| 12-27 19:22 | +10 stop | BTC | DOWN | 0.51 | 0.25 | -2.92 |
| 12-27 19:22 | +10 stop | BNB | DOWN | 0.63 | 0.43 | -2.35 |
| 12-27 19:22 | +5 | DOGE | UP | 0.53 | 0.64 | 0.75 |
| 12-27 19:22 | +10 stop | NEAR | UP | 0.62 | 0.82 | 1.72 |
| 12-27 19:22 | +10 | NEAR | UP | 0.62 | 0.82 | 1.72 |
| 12-27 19:22 | +5 | NEAR | UP | 0.62 | 0.82 | 1.72 |
| 12-27 19:20 | +5 | DOGE | UP | 0.63 | 0.68 | 0.17 |
| 12-27 19:20 | +5 | ETH | UP | 0.54 | 0.62 | 0.45 |
| 12-27 19:20 | +5 | NEAR | UP | 0.64 | 0.69 | 0.18 |
| 12-27 19:20 | +10 stop | BTC | UP | 0.55 | 0.34 | -2.44 |
| 12-27 19:19 | +10 stop | BNB | UP | 0.60 | 0.38 | -2.54 |
| 12-27 19:19 | +5 | DOGE | UP | 0.63 | 0.68 | 0.17 |
| 12-27 19:19 | +5 | XRP | UP | 0.64 | 0.70 | 0.28 |
| 12-27 19:18 | +10 stop | HYPE | UP | 0.64 | 0.77 | 1.00 |
| 12-27 19:18 | +5 | HYPE | UP | 0.65 | 0.70 | 0.19 |
| 12-27 19:18 | +10 stop | HYPE | DOWN | 0.54 | 0.64 | 0.65 |
| 12-27 19:18 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-27 19:18 | +10 stop | BNB | DOWN | 0.58 | 0.43 | -1.86 |
| 12-27 19:18 | +10 stop | BTC | DOWN | 0.61 | 0.42 | -2.25 |
| 12-27 19:18 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-27 19:18 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-27 19:18 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-27 19:18 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-27 19:18 | +5 | HYPE | DOWN | 0.53 | 0.64 | 0.75 |
| 12-27 19:18 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-27 19:18 | +20 | ZEC | DOWN | 0.71 | 0.92 | 1.88 |
| 12-27 19:18 | +15 | ZEC | DOWN | 0.71 | 0.88 | 1.47 |
| 12-27 19:18 | +10 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-27 19:18 | +5 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-27 19:17 | +5 | DOGE | UP | 0.57 | 0.64 | 0.35 |
| 12-27 19:17 | +5 | XRP | UP | 0.60 | 0.67 | 0.37 |
| 12-27 19:17 | +10 stop | NEAR | UP | 0.59 | 0.69 | 0.68 |
| 12-27 19:17 | +20 | NEAR | UP | 0.59 | 0.82 | 2.02 |
| 12-27 19:17 | +15 | NEAR | UP | 0.59 | 0.82 | 2.02 |
| 12-27 19:17 | +10 | NEAR | UP | 0.58 | 0.69 | 0.77 |
| 12-27 19:17 | +5 | NEAR | UP | 0.58 | 0.67 | 0.56 |
| 12-27 19:16 | +5 | DOGE | UP | 0.60 | 0.66 | 0.30 |
| 12-27 19:16 | +10 stop | XRP | UP | 0.60 | 0.70 | 0.68 |
