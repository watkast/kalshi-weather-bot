# Range-Scalp Bot

*Updated Tue Dec 08 06:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82212 | 71688 | 10524 (195) | 4 | $-22410.28 | -4.3% |
| **+10¢** | 61105 | 48790 | 12315 (243) | 4 | $-21201.49 | -5.5% |
| **+15¢** | 51173 | 37923 | 13250 (307) | 5 | $-19101.77 | -5.9% |
| **+20¢** | 45544 | 31602 | 13942 (382) | 5 | $-17315.26 | -6.1% |
| **+10¢ (15¢ stop)** | 99855 | 99593 | 262 (156) | 1 | $-36880.51 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 06:20 | +10 stop | DOGE | UP | 0.68 | 0.50 | -2.14 |
| 12-08 06:20 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-08 06:20 | +20 | SOL | UP | 0.69 | open |  |
| 12-08 06:20 | +15 | SOL | UP | 0.69 | open |  |
| 12-08 06:20 | +10 | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-08 06:20 | +5 | SOL | UP | 0.69 | 0.75 | 0.31 |
| 12-08 06:20 | +10 stop | BTC | UP | 0.60 | open |  |
| 12-08 06:18 | +10 stop | BNB | UP | 0.63 | 0.73 | 0.69 |
| 12-08 06:18 | +10 stop | DOGE | UP | 0.69 | 0.53 | -1.93 |
| 12-08 06:17 | +10 stop | BTC | DOWN | 0.61 | 0.42 | -2.25 |
| 12-08 06:17 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-08 06:17 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-08 06:17 | +10 | BTC | DOWN | 0.62 | open |  |
| 12-08 06:17 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-08 06:16 | +10 stop | XRP | UP | 0.65 | 0.79 | 1.12 |
| 12-08 06:16 | +20 | XRP | UP | 0.65 | 0.87 | 1.96 |
| 12-08 06:16 | +15 | XRP | UP | 0.65 | 0.87 | 1.96 |
| 12-08 06:16 | +10 | XRP | UP | 0.65 | 0.79 | 1.12 |
| 12-08 06:16 | +5 | XRP | UP | 0.65 | 0.71 | 0.29 |
| 12-08 06:16 | +10 stop | DOGE | DOWN | 0.60 | 0.41 | -2.24 |
| 12-08 06:16 | +20 | DOGE | DOWN | 0.60 | open |  |
| 12-08 06:16 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-08 06:16 | +10 | DOGE | DOWN | 0.60 | open |  |
| 12-08 06:16 | +5 | DOGE | DOWN | 0.60 | open |  |
| 12-08 06:16 | +10 stop | HYPE | UP | 0.65 | 0.75 | 0.70 |
| 12-08 06:16 | +20 | HYPE | UP | 0.65 | 0.85 | 1.75 |
| 12-08 06:16 | +15 | HYPE | UP | 0.65 | 0.80 | 1.22 |
| 12-08 06:16 | +10 | HYPE | UP | 0.66 | 0.80 | 1.12 |
| 12-08 06:16 | +5 | HYPE | UP | 0.66 | 0.71 | 0.19 |
| 12-08 06:16 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-08 06:16 | +20 | NEAR | UP | 0.70 | 0.91 | 1.87 |
| 12-08 06:16 | +15 | NEAR | UP | 0.71 | 0.86 | 1.26 |
| 12-08 06:16 | +10 | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-08 06:16 | +5 | NEAR | UP | 0.70 | 0.79 | 0.63 |
| 12-08 06:16 | +10 stop | BNB | DOWN | 0.58 | 0.38 | -2.35 |
| 12-08 06:16 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-08 06:16 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-08 06:16 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-08 06:16 | +5 | BNB | DOWN | 0.58 | open |  |
| 12-08 06:16 | +10 stop | ZEC | UP | 0.71 | 0.82 | 0.84 |
