# Range-Scalp Bot

*Updated Thu Dec 17 21:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88943 | 77568 | 11375 (229) | 1 | $-24015.36 | -4.3% |
| **+10¢** | 65986 | 52685 | 13301 (285) | 1 | $-22589.90 | -5.4% |
| **+15¢** | 55239 | 40928 | 14311 (362) | 2 | $-20293.25 | -5.9% |
| **+20¢** | 49158 | 34109 | 15049 (443) | 3 | $-18271.58 | -5.9% |
| **+10¢ (15¢ stop)** | 107664 | 107360 | 304 (185) | 1 | $-39165.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 21:50 | +10 stop | ZEC | DOWN | 0.65 | open |  |
| 12-17 21:47 | +10 stop | ZEC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-17 21:47 | +10 stop | DOGE | UP | 0.63 | 0.74 | 0.79 |
| 12-17 21:47 | +10 | DOGE | UP | 0.63 | 0.74 | 0.79 |
| 12-17 21:47 | +5 | DOGE | UP | 0.63 | 0.68 | 0.17 |
| 12-17 21:46 | +10 stop | SOL | UP | 0.67 | 0.79 | 0.92 |
| 12-17 21:46 | +20 | SOL | UP | 0.67 | open |  |
| 12-17 21:46 | +15 | SOL | UP | 0.67 | open |  |
| 12-17 21:46 | +10 | SOL | UP | 0.67 | 0.79 | 0.92 |
| 12-17 21:46 | +5 | SOL | UP | 0.67 | 0.75 | 0.50 |
| 12-17 21:46 | +10 stop | XRP | UP | 0.64 | 0.75 | 0.79 |
| 12-17 21:46 | +20 | XRP | UP | 0.64 | open |  |
| 12-17 21:46 | +15 | XRP | UP | 0.64 | 0.79 | 1.21 |
| 12-17 21:46 | +10 | XRP | UP | 0.64 | 0.75 | 0.79 |
| 12-17 21:46 | +5 | XRP | UP | 0.64 | 0.70 | 0.28 |
| 12-17 21:46 | +5 | DOGE | UP | 0.61 | 0.68 | 0.37 |
| 12-17 21:46 | +10 stop | ZEC | UP | 0.65 | 0.42 | -2.64 |
| 12-17 21:46 | +20 | ZEC | UP | 0.67 | open |  |
| 12-17 21:46 | +15 | ZEC | UP | 0.68 | open |  |
| 12-17 21:46 | +10 | ZEC | UP | 0.68 | open |  |
| 12-17 21:46 | +5 | ZEC | UP | 0.68 | open |  |
| 12-17 21:46 | +10 stop | NEAR | UP | 0.66 | 0.81 | 1.23 |
| 12-17 21:46 | +20 | NEAR | UP | 0.66 | 0.89 | 2.07 |
| 12-17 21:46 | +15 | NEAR | UP | 0.66 | 0.81 | 1.25 |
| 12-17 21:46 | +10 | NEAR | UP | 0.66 | 0.81 | 1.25 |
| 12-17 21:46 | +5 | NEAR | UP | 0.66 | 0.71 | 0.22 |
| 12-17 21:45 | +10 stop | BNB | UP | 0.64 | 0.74 | 0.69 |
| 12-17 21:45 | +20 | BNB | UP | 0.64 | 0.84 | 1.73 |
| 12-17 21:45 | +15 | BNB | UP | 0.64 | 0.80 | 1.31 |
| 12-17 21:45 | +10 | BNB | UP | 0.64 | 0.74 | 0.69 |
| 12-17 21:45 | +5 | BNB | UP | 0.64 | 0.72 | 0.48 |
| 12-17 21:45 | +10 stop | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-17 21:45 | +20 | BTC | UP | 0.69 | 0.91 | 1.99 |
| 12-17 21:45 | +15 | BTC | UP | 0.69 | 0.84 | 1.25 |
| 12-17 21:45 | +10 | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-17 21:45 | +5 | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-17 21:45 | +10 stop | DOGE | UP | 0.55 | 0.68 | 0.96 |
| 12-17 21:45 | +20 | DOGE | UP | 0.55 | 0.75 | 1.68 |
| 12-17 21:45 | +15 | DOGE | UP | 0.55 | 0.74 | 1.58 |
| 12-17 21:45 | +10 | DOGE | UP | 0.55 | 0.68 | 0.96 |
