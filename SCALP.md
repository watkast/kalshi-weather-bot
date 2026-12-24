# Range-Scalp Bot

*Updated Thu Dec 24 20:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99066 | 86433 | 12633 (253) | 6 | $-26599.71 | -4.3% |
| **+10¢** | 73305 | 58504 | 14801 (309) | 7 | $-25337.52 | -5.5% |
| **+15¢** | 61358 | 45449 | 15909 (393) | 7 | $-22639.97 | -5.9% |
| **+20¢** | 54567 | 37827 | 16740 (489) | 7 | $-20431.35 | -6.0% |
| **+10¢ (15¢ stop)** | 119451 | 119108 | 343 (203) | 0 | $-42915.12 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 20:20 | +10 stop | DOGE | UP | 0.62 | 0.72 | 0.68 |
| 12-24 20:19 | +10 stop | SOL | UP | 0.71 | 0.88 | 1.47 |
| 12-24 20:19 | +10 stop | HYPE | UP | 0.61 | 0.78 | 1.40 |
| 12-24 20:19 | +10 stop | BTC | UP | 0.69 | 0.88 | 1.67 |
| 12-24 20:19 | +10 stop | BNB | UP | 0.64 | 0.85 | 1.84 |
| 12-24 20:18 | +10 stop | DOGE | DOWN | 0.56 | 0.32 | -2.74 |
| 12-24 20:18 | +10 | DOGE | DOWN | 0.56 | open |  |
| 12-24 20:18 | +5 | XRP | DOWN | 0.52 | 0.65 | 0.96 |
| 12-24 20:18 | +5 | DOGE | DOWN | 0.71 | open |  |
| 12-24 20:18 | +10 stop | NEAR | DOWN | 0.70 | 0.52 | -2.13 |
| 12-24 20:18 | +10 | NEAR | DOWN | 0.70 | open |  |
| 12-24 20:18 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-24 20:17 | +10 stop | HYPE | DOWN | 0.63 | 0.47 | -1.95 |
| 12-24 20:17 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-24 20:17 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-24 20:17 | +10 | HYPE | DOWN | 0.63 | open |  |
| 12-24 20:17 | +5 | HYPE | DOWN | 0.63 | open |  |
| 12-24 20:17 | +10 stop | SOL | DOWN | 0.62 | 0.47 | -1.85 |
| 12-24 20:17 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-24 20:17 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-24 20:17 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-24 20:17 | +5 | SOL | DOWN | 0.62 | open |  |
| 12-24 20:17 | +10 stop | BNB | DOWN | 0.63 | 0.46 | -2.05 |
| 12-24 20:17 | +20 | BNB | DOWN | 0.63 | open |  |
| 12-24 20:17 | +15 | BNB | DOWN | 0.63 | open |  |
| 12-24 20:17 | +10 | BNB | DOWN | 0.63 | open |  |
| 12-24 20:17 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-24 20:17 | +10 stop | NEAR | DOWN | 0.58 | 0.69 | 0.77 |
| 12-24 20:17 | +20 | NEAR | DOWN | 0.58 | open |  |
| 12-24 20:17 | +15 | NEAR | DOWN | 0.58 | open |  |
| 12-24 20:17 | +10 | NEAR | DOWN | 0.58 | 0.69 | 0.77 |
| 12-24 20:17 | +5 | NEAR | DOWN | 0.58 | 0.69 | 0.77 |
| 12-24 20:17 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-24 20:16 | +10 stop | BTC | DOWN | 0.65 | 0.45 | -2.34 |
| 12-24 20:16 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-24 20:16 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-24 20:16 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-24 20:16 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-24 20:16 | +10 stop | DOGE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-24 20:16 | +20 | DOGE | DOWN | 0.59 | open |  |
