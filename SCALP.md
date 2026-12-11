# Range-Scalp Bot

*Updated Fri Dec 11 07:17 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84263 | 73492 | 10771 (208) | 0 | $-22811.36 | -4.3% |
| **+10¢** | 62568 | 49955 | 12613 (261) | 0 | $-21604.91 | -5.5% |
| **+15¢** | 52376 | 38792 | 13584 (327) | 2 | $-19595.16 | -6.0% |
| **+20¢** | 46614 | 32330 | 14284 (404) | 6 | $-17677.61 | -6.0% |
| **+10¢ (15¢ stop)** | 102247 | 101970 | 277 (168) | 0 | $-37724.80 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 07:16 | +10 stop | NEAR | DOWN | 0.64 | 0.81 | 1.42 |
| 12-11 07:16 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-11 07:16 | +15 | NEAR | DOWN | 0.64 | 0.81 | 1.42 |
| 12-11 07:16 | +10 | NEAR | DOWN | 0.64 | 0.81 | 1.42 |
| 12-11 07:16 | +5 | NEAR | DOWN | 0.64 | 0.81 | 1.42 |
| 12-11 07:16 | +10 stop | BTC | DOWN | 0.63 | 0.76 | 1.00 |
| 12-11 07:16 | +20 | BTC | DOWN | 0.63 | open |  |
| 12-11 07:16 | +15 | BTC | DOWN | 0.63 | open |  |
| 12-11 07:16 | +10 | BTC | DOWN | 0.63 | 0.76 | 1.00 |
| 12-11 07:16 | +5 | BTC | DOWN | 0.63 | 0.76 | 1.00 |
| 12-11 07:16 | +10 stop | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-11 07:16 | +20 | SOL | DOWN | 0.61 | open |  |
| 12-11 07:16 | +15 | SOL | DOWN | 0.61 | open |  |
| 12-11 07:16 | +10 | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-11 07:16 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.17 |
| 12-11 07:15 | +10 stop | DOGE | DOWN | 0.59 | 0.76 | 1.40 |
| 12-11 07:15 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-11 07:15 | +15 | DOGE | DOWN | 0.59 | 0.76 | 1.40 |
| 12-11 07:15 | +10 | DOGE | DOWN | 0.59 | 0.76 | 1.40 |
| 12-11 07:15 | +5 | DOGE | DOWN | 0.59 | 0.67 | 0.47 |
| 12-11 07:15 | +10 stop | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-11 07:15 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-11 07:15 | +15 | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-11 07:15 | +10 | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-11 07:15 | +5 | BNB | DOWN | 0.60 | 0.67 | 0.37 |
| 12-11 07:15 | +10 stop | ZEC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-11 07:15 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-11 07:15 | +15 | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-11 07:15 | +10 | ZEC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-11 07:15 | +5 | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-11 07:12 | +10 stop | BNB | UP | 0.45 | 0.55 | 0.64 |
| 12-11 07:12 | +10 | BNB | UP | 0.45 | 0.55 | 0.64 |
| 12-11 07:10 | +10 stop | SOL | DOWN | 0.70 | 0.86 | 1.36 |
| 12-11 07:10 | +20 | SOL | DOWN | 0.70 | 0.93 | 2.06 |
| 12-11 07:10 | +15 | SOL | DOWN | 0.70 | 0.86 | 1.36 |
| 12-11 07:10 | +10 | SOL | DOWN | 0.70 | 0.86 | 1.36 |
| 12-11 07:10 | +5 | SOL | DOWN | 0.70 | 0.78 | 0.52 |
| 12-11 07:09 | +10 stop | ZEC | DOWN | 0.60 | 0.71 | 0.78 |
| 12-11 07:09 | +20 | ZEC | DOWN | 0.60 | 0.82 | 1.92 |
| 12-11 07:09 | +15 | ZEC | DOWN | 0.60 | 0.82 | 1.92 |
