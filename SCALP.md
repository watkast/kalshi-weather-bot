# Range-Scalp Bot

*Updated Mon Dec 28 04:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104189 | 90932 | 13257 (270) | 1 | $-27769.83 | -4.2% |
| **+10¢** | 77016 | 61472 | 15544 (329) | 1 | $-26524.82 | -5.5% |
| **+15¢** | 64418 | 47720 | 16698 (413) | 2 | $-23652.61 | -5.9% |
| **+20¢** | 57323 | 39753 | 17570 (513) | 5 | $-21271.22 | -5.9% |
| **+10¢ (15¢ stop)** | 125378 | 125011 | 367 (219) | 1 | $-44442.20 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 04:06 | +5 | ZEC | DOWN | 0.69 | 0.75 | 0.31 |
| 12-28 04:05 | +10 stop | HYPE | DOWN | 0.62 | open |  |
| 12-28 04:05 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-28 04:05 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-28 04:05 | +10 | HYPE | DOWN | 0.63 | open |  |
| 12-28 04:05 | +5 | HYPE | DOWN | 0.65 | open |  |
| 12-28 04:04 | +5 | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-28 04:02 | +10 stop | ZEC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-28 04:02 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-28 04:02 | +15 | ZEC | DOWN | 0.69 | open |  |
| 12-28 04:02 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-28 04:02 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-28 04:01 | +10 stop | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-28 04:01 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-28 04:01 | +15 | BNB | DOWN | 0.66 | 0.81 | 1.23 |
| 12-28 04:01 | +10 | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-28 04:01 | +5 | BNB | DOWN | 0.66 | 0.71 | 0.19 |
| 12-28 04:01 | +10 stop | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-28 04:01 | +20 | BTC | DOWN | 0.71 | 0.93 | 1.97 |
| 12-28 04:01 | +15 | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-28 04:01 | +10 | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-28 04:01 | +5 | BTC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-28 04:01 | +10 stop | NEAR | DOWN | 0.62 | 0.77 | 1.20 |
| 12-28 04:01 | +20 | NEAR | DOWN | 0.62 | 0.82 | 1.72 |
| 12-28 04:01 | +15 | NEAR | DOWN | 0.62 | 0.77 | 1.20 |
| 12-28 04:01 | +10 | NEAR | DOWN | 0.62 | 0.77 | 1.20 |
| 12-28 04:01 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |
| 12-28 04:01 | +10 stop | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 12-28 04:01 | +20 | SOL | DOWN | 0.67 | open |  |
| 12-28 04:01 | +15 | SOL | DOWN | 0.67 | 0.83 | 1.34 |
| 12-28 04:01 | +10 | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 12-28 04:01 | +5 | SOL | DOWN | 0.66 | 0.73 | 0.40 |
| 12-28 04:01 | +10 stop | XRP | DOWN | 0.63 | 0.76 | 1.00 |
| 12-28 04:01 | +20 | XRP | DOWN | 0.63 | open |  |
| 12-28 04:01 | +15 | XRP | DOWN | 0.63 | 0.82 | 1.62 |
| 12-28 04:01 | +10 | XRP | DOWN | 0.63 | 0.76 | 1.00 |
| 12-28 04:01 | +5 | XRP | DOWN | 0.63 | 0.71 | 0.48 |
| 12-28 03:56 | +10 stop | HYPE | UP | 0.53 | 0.67 | 1.06 |
| 12-28 03:53 | +10 stop | HYPE | UP | 0.67 | 0.47 | -2.34 |
| 12-28 03:53 | +5 | HYPE | UP | 0.67 | 0.78 | 0.81 |
