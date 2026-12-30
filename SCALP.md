# Range-Scalp Bot

*Updated Wed Dec 30 22:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107359 | 93672 | 13687 (283) | 7 | $-28765.78 | -4.3% |
| **+10¢** | 79360 | 63314 | 16046 (352) | 7 | $-27407.27 | -5.5% |
| **+15¢** | 66371 | 49121 | 17250 (443) | 7 | $-24561.39 | -5.9% |
| **+20¢** | 59064 | 40925 | 18139 (545) | 7 | $-22055.76 | -6.0% |
| **+10¢ (15¢ stop)** | 129122 | 128734 | 388 (233) | 0 | $-45681.43 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 22:07 | +10 stop | ZEC | DOWN | 0.67 | 0.36 | -3.43 |
| 12-30 22:07 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-30 22:07 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-30 22:07 | +10 | ZEC | DOWN | 0.67 | open |  |
| 12-30 22:07 | +5 | ZEC | DOWN | 0.67 | open |  |
| 12-30 22:06 | +10 stop | NEAR | UP | 0.60 | 0.78 | 1.50 |
| 12-30 22:04 | +10 stop | HYPE | UP | 0.66 | 0.81 | 1.23 |
| 12-30 22:04 | +10 stop | NEAR | DOWN | 0.65 | 0.44 | -2.44 |
| 12-30 22:04 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-30 22:04 | +5 | NEAR | DOWN | 0.71 | open |  |
| 12-30 22:03 | +5 | BNB | UP | 0.71 | 0.78 | 0.42 |
| 12-30 22:03 | +10 stop | BTC | UP | 0.64 | 0.79 | 1.21 |
| 12-30 22:03 | +10 stop | DOGE | UP | 0.64 | 0.76 | 0.90 |
| 12-30 22:02 | +10 stop | ETH | UP | 0.61 | 0.72 | 0.78 |
| 12-30 22:02 | +10 stop | HYPE | DOWN | 0.60 | 0.41 | -2.24 |
| 12-30 22:02 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-30 22:02 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-30 22:02 | +10 | HYPE | DOWN | 0.60 | open |  |
| 12-30 22:02 | +5 | HYPE | DOWN | 0.60 | open |  |
| 12-30 22:02 | +10 stop | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-30 22:02 | +20 | NEAR | DOWN | 0.57 | open |  |
| 12-30 22:02 | +15 | NEAR | DOWN | 0.57 | open |  |
| 12-30 22:02 | +10 | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-30 22:02 | +5 | NEAR | DOWN | 0.57 | 0.66 | 0.56 |
| 12-30 22:02 | +10 stop | SOL | UP | 0.58 | 0.70 | 0.87 |
| 12-30 22:02 | +20 | SOL | UP | 0.58 | 0.80 | 1.90 |
| 12-30 22:02 | +15 | SOL | UP | 0.58 | 0.80 | 1.90 |
| 12-30 22:02 | +10 | SOL | UP | 0.58 | 0.70 | 0.87 |
| 12-30 22:02 | +5 | SOL | UP | 0.58 | 0.70 | 0.87 |
| 12-30 22:01 | +10 stop | BNB | UP | 0.64 | 0.78 | 1.12 |
| 12-30 22:01 | +20 | BNB | UP | 0.63 | 0.84 | 1.83 |
| 12-30 22:01 | +15 | BNB | UP | 0.63 | 0.78 | 1.20 |
| 12-30 22:01 | +10 | BNB | UP | 0.63 | 0.78 | 1.20 |
| 12-30 22:01 | +5 | BNB | UP | 0.63 | 0.69 | 0.28 |
| 12-30 22:01 | +10 stop | BTC | DOWN | 0.57 | 0.41 | -1.95 |
| 12-30 22:01 | +20 | BTC | DOWN | 0.57 | open |  |
| 12-30 22:01 | +15 | BTC | DOWN | 0.57 | open |  |
| 12-30 22:01 | +10 | BTC | DOWN | 0.57 | open |  |
| 12-30 22:01 | +5 | BTC | DOWN | 0.57 | open |  |
| 12-30 22:01 | +10 stop | DOGE | DOWN | 0.57 | 0.38 | -2.25 |
