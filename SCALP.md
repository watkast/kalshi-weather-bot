# Range-Scalp Bot

*Updated Tue Dec 22 21:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96478 | 84156 | 12322 (251) | 2 | $-25963.89 | -4.3% |
| **+10¢** | 71425 | 57004 | 14421 (307) | 5 | $-24627.30 | -5.5% |
| **+15¢** | 59783 | 44266 | 15517 (391) | 7 | $-22142.61 | -5.9% |
| **+20¢** | 53144 | 36821 | 16323 (481) | 9 | $-20055.00 | -6.0% |
| **+10¢ (15¢ stop)** | 116441 | 116099 | 342 (203) | 5 | $-42061.79 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 21:33 | +5 | XRP | UP | 0.57 | 0.68 | 0.76 |
| 12-22 21:31 | +10 stop | BTC | UP | 0.64 | 0.75 | 0.79 |
| 12-22 21:31 | +20 | BTC | UP | 0.64 | open |  |
| 12-22 21:31 | +15 | BTC | UP | 0.64 | open |  |
| 12-22 21:31 | +10 | BTC | UP | 0.64 | 0.75 | 0.79 |
| 12-22 21:31 | +5 | BTC | UP | 0.64 | 0.70 | 0.28 |
| 12-22 21:31 | +10 stop | DOGE | UP | 0.61 | open |  |
| 12-22 21:31 | +20 | DOGE | UP | 0.61 | open |  |
| 12-22 21:31 | +15 | DOGE | UP | 0.61 | open |  |
| 12-22 21:31 | +10 | DOGE | UP | 0.61 | open |  |
| 12-22 21:31 | +5 | DOGE | UP | 0.61 | 0.66 | 0.17 |
| 12-22 21:31 | +10 stop | XRP | UP | 0.64 | open |  |
| 12-22 21:31 | +20 | XRP | UP | 0.64 | open |  |
| 12-22 21:31 | +15 | XRP | UP | 0.64 | open |  |
| 12-22 21:31 | +10 | XRP | UP | 0.64 | open |  |
| 12-22 21:31 | +5 | XRP | UP | 0.64 | 0.69 | 0.18 |
| 12-22 21:31 | +10 stop | SOL | UP | 0.62 | open |  |
| 12-22 21:31 | +20 | SOL | UP | 0.62 | open |  |
| 12-22 21:31 | +15 | SOL | UP | 0.62 | open |  |
| 12-22 21:31 | +10 | SOL | UP | 0.62 | open |  |
| 12-22 21:31 | +5 | SOL | UP | 0.62 | open |  |
| 12-22 21:31 | +10 stop | ZEC | UP | 0.68 | open |  |
| 12-22 21:31 | +20 | ZEC | UP | 0.68 | open |  |
| 12-22 21:31 | +15 | ZEC | UP | 0.71 | open |  |
| 12-22 21:31 | +10 | ZEC | UP | 0.71 | open |  |
| 12-22 21:31 | +5 | ZEC | UP | 0.71 | open |  |
| 12-22 21:30 | +10 stop | NEAR | UP | 0.70 | open |  |
| 12-22 21:30 | +20 | NEAR | UP | 0.70 | open |  |
| 12-22 21:30 | +15 | NEAR | UP | 0.69 | open |  |
| 12-22 21:30 | +10 | NEAR | UP | 0.70 | open |  |
| 12-22 21:30 | +5 | NEAR | UP | 0.71 | 0.76 | 0.22 |
| 12-22 21:30 | +10 stop | BNB | UP | 0.68 | 0.80 | 0.92 |
| 12-22 21:30 | +20 | BNB | UP | 0.68 | open |  |
| 12-22 21:30 | +15 | BNB | UP | 0.68 | open |  |
| 12-22 21:30 | +10 | BNB | UP | 0.68 | 0.80 | 0.92 |
| 12-22 21:30 | +5 | BNB | UP | 0.68 | 0.74 | 0.30 |
| 12-22 21:30 | +10 stop | ETH | UP | 0.71 | 0.82 | 0.84 |
| 12-22 21:30 | +20 | ETH | UP | 0.70 | open |  |
| 12-22 21:30 | +15 | ETH | UP | 0.70 | 0.85 | 1.26 |
| 12-22 21:30 | +10 | ETH | UP | 0.70 | 0.82 | 0.94 |
