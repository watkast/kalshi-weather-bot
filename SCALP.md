# Range-Scalp Bot

*Updated Mon Dec 28 02:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104062 | 90810 | 13252 (270) | 5 | $-27818.61 | -4.3% |
| **+10¢** | 76913 | 61377 | 15536 (329) | 5 | $-26583.71 | -5.5% |
| **+15¢** | 64332 | 47644 | 16688 (413) | 7 | $-23717.22 | -5.9% |
| **+20¢** | 57244 | 39685 | 17559 (513) | 8 | $-21348.67 | -6.0% |
| **+10¢ (15¢ stop)** | 125215 | 124848 | 367 (219) | 3 | $-44434.79 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 02:03 | +10 stop | BTC | DOWN | 0.59 | open |  |
| 12-28 02:03 | +10 stop | XRP | UP | 0.60 | 0.72 | 0.88 |
| 12-28 02:03 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-28 02:03 | +10 stop | ZEC | DOWN | 0.58 | 0.38 | -2.35 |
| 12-28 02:03 | +20 | ZEC | DOWN | 0.58 | open |  |
| 12-28 02:03 | +15 | ZEC | DOWN | 0.58 | open |  |
| 12-28 02:03 | +10 | ZEC | DOWN | 0.58 | open |  |
| 12-28 02:03 | +5 | ZEC | DOWN | 0.58 | open |  |
| 12-28 02:02 | +10 stop | NEAR | UP | 0.64 | 0.81 | 1.42 |
| 12-28 02:02 | +20 | NEAR | UP | 0.64 | open |  |
| 12-28 02:02 | +15 | NEAR | UP | 0.65 | 0.81 | 1.33 |
| 12-28 02:02 | +10 | NEAR | UP | 0.65 | 0.81 | 1.33 |
| 12-28 02:02 | +5 | NEAR | UP | 0.65 | 0.72 | 0.39 |
| 12-28 02:02 | +10 stop | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-28 02:02 | +20 | SOL | UP | 0.67 | open |  |
| 12-28 02:02 | +15 | SOL | UP | 0.67 | open |  |
| 12-28 02:02 | +10 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-28 02:02 | +5 | SOL | UP | 0.67 | 0.75 | 0.50 |
| 12-28 02:02 | +10 stop | XRP | UP | 0.71 | 0.55 | -1.93 |
| 12-28 02:02 | +20 | XRP | UP | 0.71 | open |  |
| 12-28 02:02 | +15 | XRP | UP | 0.71 | open |  |
| 12-28 02:02 | +10 | XRP | UP | 0.71 | open |  |
| 12-28 02:02 | +5 | XRP | UP | 0.70 | open |  |
| 12-28 02:01 | +5 | BNB | UP | 0.64 | open |  |
| 12-28 02:01 | +5 | DOGE | UP | 0.62 | 0.67 | 0.17 |
| 12-28 02:00 | +10 stop | BNB | UP | 0.61 | open |  |
| 12-28 02:00 | +20 | BNB | UP | 0.58 | open |  |
| 12-28 02:00 | +15 | BNB | UP | 0.58 | open |  |
| 12-28 02:00 | +10 | BNB | UP | 0.58 | open |  |
| 12-28 02:00 | +5 | BNB | UP | 0.58 | 0.63 | 0.15 |
| 12-28 02:00 | +10 stop | BTC | UP | 0.53 | 0.37 | -1.95 |
| 12-28 02:00 | +20 | BTC | UP | 0.53 | open |  |
| 12-28 02:00 | +15 | BTC | UP | 0.53 | open |  |
| 12-28 02:00 | +10 | BTC | UP | 0.53 | open |  |
| 12-28 02:00 | +5 | BTC | UP | 0.53 | 0.59 | 0.25 |
| 12-28 02:00 | +10 stop | DOGE | UP | 0.55 | 0.67 | 0.86 |
| 12-28 02:00 | +20 | DOGE | UP | 0.55 | open |  |
| 12-28 02:00 | +15 | DOGE | UP | 0.56 | open |  |
| 12-28 02:00 | +10 | DOGE | UP | 0.55 | 0.67 | 0.86 |
| 12-28 02:00 | +5 | DOGE | UP | 0.55 | 0.64 | 0.57 |
