# Range-Scalp Bot

*Updated Thu Dec 31 05:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107851 | 94098 | 13753 (283) | 5 | $-28927.65 | -4.3% |
| **+10¢** | 79729 | 63606 | 16123 (352) | 7 | $-27583.18 | -5.5% |
| **+15¢** | 66678 | 49347 | 17331 (443) | 7 | $-24716.93 | -5.9% |
| **+20¢** | 59334 | 41105 | 18229 (545) | 7 | $-22235.63 | -6.0% |
| **+10¢ (15¢ stop)** | 129670 | 129282 | 388 (233) | 0 | $-45801.24 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 05:41 | +10 stop | HYPE | UP | 0.56 | 0.66 | 0.66 |
| 12-31 05:39 | +10 stop | BNB | UP | 0.67 | 0.80 | 1.02 |
| 12-31 05:36 | +5 | ZEC | DOWN | 0.60 | 0.79 | 1.61 |
| 12-31 05:35 | +10 stop | BNB | UP | 0.64 | 0.74 | 0.69 |
| 12-31 05:35 | +10 stop | BTC | UP | 0.71 | 0.86 | 1.26 |
| 12-31 05:35 | +10 stop | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-31 05:35 | +5 | BTC | UP | 0.70 | 0.77 | 0.42 |
| 12-31 05:35 | +5 | ZEC | DOWN | 0.60 | 0.67 | 0.37 |
| 12-31 05:35 | +10 stop | ZEC | DOWN | 0.59 | 0.79 | 1.72 |
| 12-31 05:35 | +10 | ZEC | DOWN | 0.59 | 0.79 | 1.72 |
| 12-31 05:35 | +5 | ZEC | DOWN | 0.59 | 0.65 | 0.28 |
| 12-31 05:35 | +10 stop | SOL | UP | 0.61 | 0.71 | 0.68 |
| 12-31 05:35 | +5 | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-31 05:34 | +10 stop | BNB | DOWN | 0.56 | 0.36 | -2.35 |
| 12-31 05:34 | +5 | BNB | DOWN | 0.56 | open |  |
| 12-31 05:34 | +5 | BTC | DOWN | 0.49 | 0.54 | 0.14 |
| 12-31 05:34 | +10 stop | HYPE | DOWN | 0.53 | 0.32 | -2.44 |
| 12-31 05:33 | +10 stop | SOL | UP | 0.51 | 0.62 | 0.75 |
| 12-31 05:33 | +10 stop | XRP | UP | 0.55 | 0.68 | 0.96 |
| 12-31 05:33 | +5 | SOL | UP | 0.52 | 0.60 | 0.45 |
| 12-31 05:33 | +10 stop | DOGE | UP | 0.63 | 0.75 | 0.89 |
| 12-31 05:33 | +5 | SOL | DOWN | 0.45 | 0.54 | 0.54 |
| 12-31 05:33 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-31 05:33 | +10 | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-31 05:32 | +10 stop | BTC | DOWN | 0.60 | 0.33 | -3.03 |
| 12-31 05:32 | +10 | BTC | DOWN | 0.62 | open |  |
| 12-31 05:32 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-31 05:32 | +5 | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-31 05:32 | +10 stop | DOGE | DOWN | 0.57 | 0.39 | -2.15 |
| 12-31 05:32 | +10 stop | SOL | DOWN | 0.61 | 0.44 | -2.05 |
| 12-31 05:32 | +10 stop | XRP | DOWN | 0.61 | 0.38 | -2.64 |
| 12-31 05:31 | +10 stop | BNB | DOWN | 0.66 | 0.49 | -2.03 |
| 12-31 05:31 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-31 05:31 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-31 05:31 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-31 05:31 | +5 | BNB | DOWN | 0.65 | 0.74 | 0.60 |
| 12-31 05:31 | +10 stop | BTC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-31 05:31 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-31 05:31 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-31 05:31 | +10 | BTC | DOWN | 0.59 | 0.71 | 0.88 |
