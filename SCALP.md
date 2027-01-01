# Range-Scalp Bot

*Updated Fri Jan 01 02:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109042 | 95124 | 13918 (291) | 3 | $-29273.53 | -4.3% |
| **+10¢** | 80602 | 64288 | 16314 (362) | 3 | $-27911.20 | -5.5% |
| **+15¢** | 67386 | 49843 | 17543 (457) | 3 | $-25097.72 | -5.9% |
| **+20¢** | 59955 | 41514 | 18441 (560) | 3 | $-22516.51 | -6.0% |
| **+10¢ (15¢ stop)** | 131086 | 130690 | 396 (239) | 0 | $-46331.32 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 02:38 | +10 stop | NEAR | UP | 0.71 | 0.81 | 0.74 |
| 01-01 02:38 | +10 stop | HYPE | DOWN | 0.68 | 0.52 | -1.94 |
| 01-01 02:35 | +10 stop | BNB | UP | 0.68 | 0.80 | 0.92 |
| 01-01 02:35 | +15 | BTC | UP | 0.65 | 0.85 | 1.75 |
| 01-01 02:35 | +10 stop | BTC | UP | 0.62 | 0.85 | 2.04 |
| 01-01 02:35 | +10 | BTC | UP | 0.63 | 0.85 | 1.94 |
| 01-01 02:35 | +5 | BTC | UP | 0.62 | 0.68 | 0.27 |
| 01-01 02:34 | +10 stop | HYPE | DOWN | 0.66 | 0.39 | -3.03 |
| 01-01 02:34 | +20 | HYPE | DOWN | 0.66 | open |  |
| 01-01 02:34 | +15 | HYPE | DOWN | 0.66 | open |  |
| 01-01 02:34 | +10 | HYPE | DOWN | 0.66 | open |  |
| 01-01 02:34 | +5 | HYPE | DOWN | 0.66 | open |  |
| 01-01 02:34 | +10 stop | DOGE | UP | 0.70 | 0.53 | -2.03 |
| 01-01 02:33 | +10 stop | NEAR | UP | 0.55 | 0.69 | 1.07 |
| 01-01 02:33 | +5 | BNB | DOWN | 0.58 | open |  |
| 01-01 02:33 | +10 stop | ZEC | UP | 0.60 | 0.74 | 1.09 |
| 01-01 02:33 | +20 | ZEC | UP | 0.60 | 0.81 | 1.82 |
| 01-01 02:33 | +15 | ZEC | UP | 0.60 | 0.79 | 1.61 |
| 01-01 02:33 | +10 | ZEC | UP | 0.60 | 0.74 | 1.09 |
| 01-01 02:33 | +5 | ZEC | UP | 0.60 | 0.66 | 0.27 |
| 01-01 02:33 | +5 | XRP | UP | 0.59 | 0.73 | 1.09 |
| 01-01 02:32 | +5 | NEAR | DOWN | 0.60 | open |  |
| 01-01 02:32 | +10 stop | XRP | UP | 0.56 | 0.73 | 1.38 |
| 01-01 02:32 | +10 | XRP | UP | 0.56 | 0.73 | 1.38 |
| 01-01 02:32 | +5 | XRP | UP | 0.56 | 0.61 | 0.15 |
| 01-01 02:32 | +5 | BTC | UP | 0.54 | 0.59 | 0.15 |
| 01-01 02:31 | +10 stop | BTC | UP | 0.51 | 0.63 | 0.85 |
| 01-01 02:31 | +20 | BTC | UP | 0.51 | 0.71 | 1.67 |
| 01-01 02:31 | +15 | BTC | UP | 0.51 | 0.66 | 1.16 |
| 01-01 02:31 | +10 | BTC | UP | 0.51 | 0.63 | 0.85 |
| 01-01 02:31 | +5 | BTC | UP | 0.51 | 0.57 | 0.24 |
| 01-01 02:31 | +10 stop | XRP | UP | 0.53 | 0.66 | 0.96 |
| 01-01 02:31 | +20 | XRP | UP | 0.53 | 0.73 | 1.68 |
| 01-01 02:31 | +15 | XRP | UP | 0.53 | 0.73 | 1.68 |
| 01-01 02:31 | +10 | XRP | UP | 0.53 | 0.66 | 0.96 |
| 01-01 02:31 | +5 | XRP | UP | 0.53 | 0.66 | 0.96 |
| 01-01 02:31 | +10 stop | DOGE | UP | 0.64 | 0.47 | -2.05 |
| 01-01 02:31 | +20 | DOGE | UP | 0.64 | 0.87 | 2.05 |
| 01-01 02:31 | +15 | DOGE | UP | 0.64 | 0.79 | 1.21 |
| 01-01 02:31 | +10 | DOGE | UP | 0.64 | 0.74 | 0.69 |
