# Range-Scalp Bot

*Updated Tue Dec 15 10:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86706 | 75623 | 11083 (217) | 2 | $-23446.26 | -4.3% |
| **+10¢** | 64374 | 51409 | 12965 (271) | 2 | $-22078.87 | -5.5% |
| **+15¢** | 53886 | 39923 | 13963 (343) | 2 | $-19966.04 | -5.9% |
| **+20¢** | 47949 | 33260 | 14689 (422) | 3 | $-18055.40 | -6.0% |
| **+10¢ (15¢ stop)** | 105079 | 104791 | 288 (175) | 0 | $-38378.29 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 10:56 | +10 stop | NEAR | UP | 0.56 | 0.71 | 1.17 |
| 12-15 10:56 | +20 | NEAR | UP | 0.56 | 0.86 | 2.73 |
| 12-15 10:56 | +15 | NEAR | UP | 0.56 | 0.71 | 1.17 |
| 12-15 10:55 | +10 stop | BTC | UP | 0.62 | 0.35 | -3.03 |
| 12-15 10:55 | +5 | SOL | UP | 0.63 | 0.68 | 0.18 |
| 12-15 10:55 | +15 | NEAR | UP | 0.46 | 0.62 | 1.25 |
| 12-15 10:54 | +10 stop | SOL | UP | 0.55 | 0.68 | 0.96 |
| 12-15 10:54 | +20 | SOL | UP | 0.55 | open |  |
| 12-15 10:54 | +15 | SOL | UP | 0.55 | 0.72 | 1.37 |
| 12-15 10:54 | +10 | SOL | UP | 0.55 | 0.68 | 0.96 |
| 12-15 10:54 | +5 | SOL | UP | 0.55 | 0.60 | 0.15 |
| 12-15 10:54 | +10 stop | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-15 10:54 | +20 | HYPE | DOWN | 0.59 | 0.91 | 2.94 |
| 12-15 10:54 | +15 | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-15 10:54 | +10 | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-15 10:54 | +5 | HYPE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-15 10:54 | +10 stop | BTC | UP | 0.55 | 0.65 | 0.66 |
| 12-15 10:54 | +10 stop | NEAR | DOWN | 0.54 | 0.36 | -2.15 |
| 12-15 10:54 | +10 | NEAR | DOWN | 0.54 | open |  |
| 12-15 10:54 | +5 | NEAR | DOWN | 0.55 | open |  |
| 12-15 10:54 | +10 stop | ZEC | DOWN | 0.67 | 0.79 | 0.93 |
| 12-15 10:54 | +15 | ZEC | DOWN | 0.66 | 0.86 | 1.75 |
| 12-15 10:54 | +10 | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-15 10:54 | +5 | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-15 10:53 | +10 stop | XRP | UP | 0.55 | 0.72 | 1.37 |
| 12-15 10:52 | +10 stop | BTC | DOWN | 0.62 | 0.39 | -2.64 |
| 12-15 10:52 | +5 | BTC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-15 10:52 | +20 | BNB | UP | 0.66 | 0.86 | 1.75 |
| 12-15 10:52 | +5 | BNB | UP | 0.66 | 0.74 | 0.50 |
| 12-15 10:52 | +10 stop | XRP | UP | 0.58 | 0.69 | 0.77 |
| 12-15 10:51 | +15 | BNB | UP | 0.68 | 0.85 | 1.45 |
| 12-15 10:51 | +10 stop | BNB | UP | 0.68 | 0.85 | 1.45 |
| 12-15 10:51 | +10 | BNB | UP | 0.68 | 0.85 | 1.45 |
| 12-15 10:51 | +5 | BNB | UP | 0.68 | 0.73 | 0.20 |
| 12-15 10:51 | +5 | NEAR | DOWN | 0.66 | 0.73 | 0.41 |
| 12-15 10:51 | +10 stop | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-15 10:51 | +10 | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-15 10:51 | +5 | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-15 10:51 | +5 | BTC | DOWN | 0.47 | 0.61 | 1.05 |
| 12-15 10:50 | +10 stop | XRP | DOWN | 0.58 | 0.43 | -1.86 |
