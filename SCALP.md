# Range-Scalp Bot

*Updated Wed Dec 16 07:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87096 | 75957 | 11139 (219) | 3 | $-23568.23 | -4.3% |
| **+10¢** | 64653 | 51624 | 13029 (273) | 3 | $-22199.98 | -5.5% |
| **+15¢** | 54118 | 40089 | 14029 (347) | 3 | $-20058.34 | -5.9% |
| **+20¢** | 48166 | 33410 | 14756 (427) | 3 | $-18100.85 | -6.0% |
| **+10¢ (15¢ stop)** | 105531 | 105239 | 292 (177) | 3 | $-38597.29 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 07:05 | +5 | ZEC | DOWN | 0.62 | open |  |
| 12-16 07:05 | +10 stop | NEAR | UP | 0.53 | open |  |
| 12-16 07:05 | +10 stop | HYPE | UP | 0.52 | open |  |
| 12-16 07:05 | +10 stop | ZEC | DOWN | 0.57 | open |  |
| 12-16 07:05 | +10 | ZEC | DOWN | 0.57 | open |  |
| 12-16 07:05 | +5 | ZEC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-16 07:04 | +10 stop | NEAR | DOWN | 0.53 | 0.38 | -1.85 |
| 12-16 07:03 | +10 stop | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-16 07:03 | +20 | ZEC | DOWN | 0.63 | open |  |
| 12-16 07:03 | +15 | ZEC | DOWN | 0.63 | open |  |
| 12-16 07:03 | +10 | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-16 07:03 | +5 | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-16 07:02 | +10 stop | XRP | DOWN | 0.69 | 0.84 | 1.25 |
| 12-16 07:02 | +20 | XRP | DOWN | 0.69 | 0.89 | 1.78 |
| 12-16 07:02 | +15 | XRP | DOWN | 0.69 | 0.84 | 1.25 |
| 12-16 07:02 | +10 | XRP | DOWN | 0.69 | 0.84 | 1.25 |
| 12-16 07:02 | +5 | XRP | DOWN | 0.69 | 0.77 | 0.52 |
| 12-16 07:02 | +10 stop | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-16 07:02 | +10 | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-16 07:02 | +5 | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-16 07:02 | +10 stop | HYPE | DOWN | 0.62 | 0.44 | -2.15 |
| 12-16 07:02 | +20 | HYPE | DOWN | 0.62 | open |  |
| 12-16 07:02 | +15 | HYPE | DOWN | 0.62 | open |  |
| 12-16 07:02 | +10 | HYPE | DOWN | 0.62 | open |  |
| 12-16 07:02 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-16 07:01 | +10 stop | BTC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-16 07:01 | +20 | BTC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-16 07:01 | +15 | BTC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-16 07:01 | +10 | BTC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-16 07:01 | +5 | BTC | DOWN | 0.69 | 0.75 | 0.31 |
| 12-16 07:01 | +10 stop | BNB | DOWN | 0.70 | 0.84 | 1.12 |
| 12-16 07:01 | +20 | BNB | DOWN | 0.70 | 0.94 | 2.16 |
| 12-16 07:01 | +15 | BNB | DOWN | 0.70 | 0.88 | 1.54 |
| 12-16 07:01 | +10 | BNB | DOWN | 0.70 | 0.84 | 1.15 |
| 12-16 07:01 | +5 | BNB | DOWN | 0.70 | 0.84 | 1.15 |
| 12-16 07:01 | +10 stop | DOGE | DOWN | 0.63 | 0.81 | 1.54 |
| 12-16 07:01 | +20 | DOGE | DOWN | 0.63 | 0.88 | 2.27 |
| 12-16 07:01 | +15 | DOGE | DOWN | 0.63 | 0.81 | 1.54 |
| 12-16 07:01 | +10 | DOGE | DOWN | 0.63 | 0.81 | 1.54 |
| 12-16 07:01 | +5 | DOGE | DOWN | 0.63 | 0.69 | 0.30 |
