# Range-Scalp Bot

*Updated Sun Dec 27 20:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103771 | 90591 | 13180 (270) | 3 | $-27476.47 | -4.2% |
| **+10¢** | 76685 | 61228 | 15457 (329) | 5 | $-26235.59 | -5.4% |
| **+15¢** | 64129 | 47523 | 16606 (413) | 5 | $-23386.36 | -5.8% |
| **+20¢** | 57053 | 39578 | 17475 (513) | 5 | $-21033.76 | -5.9% |
| **+10¢ (15¢ stop)** | 124808 | 124441 | 367 (219) | 0 | $-44279.79 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 20:36 | +10 stop | XRP | DOWN | 0.60 | 0.73 | 0.99 |
| 12-27 20:36 | +20 | XRP | DOWN | 0.60 | 0.81 | 1.82 |
| 12-27 20:36 | +15 | XRP | DOWN | 0.60 | 0.81 | 1.82 |
| 12-27 20:36 | +10 | XRP | DOWN | 0.60 | 0.73 | 0.99 |
| 12-27 20:36 | +5 | XRP | DOWN | 0.60 | 0.66 | 0.27 |
| 12-27 20:36 | +10 stop | ZEC | UP | 0.48 | 0.31 | -2.03 |
| 12-27 20:35 | +5 | DOGE | UP | 0.65 | open |  |
| 12-27 20:35 | +10 stop | NEAR | UP | 0.59 | 0.32 | -3.03 |
| 12-27 20:35 | +10 stop | BTC | UP | 0.58 | 0.43 | -1.86 |
| 12-27 20:35 | +10 | BTC | UP | 0.63 | open |  |
| 12-27 20:35 | +5 | BTC | UP | 0.63 | open |  |
| 12-27 20:35 | +10 stop | ETH | UP | 0.59 | 0.42 | -2.05 |
| 12-27 20:35 | +10 | ETH | UP | 0.59 | open |  |
| 12-27 20:35 | +5 | ETH | UP | 0.59 | open |  |
| 12-27 20:34 | +10 stop | BNB | UP | 0.55 | 0.30 | -2.83 |
| 12-27 20:34 | +10 stop | ZEC | DOWN | 0.67 | 0.48 | -2.24 |
| 12-27 20:34 | +5 | ZEC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-27 20:34 | +10 stop | DOGE | DOWN | 0.49 | 0.74 | 2.18 |
| 12-27 20:33 | +5 | XRP | UP | 0.70 | 0.75 | 0.21 |
| 12-27 20:33 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-27 20:33 | +10 | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-27 20:33 | +5 | SOL | UP | 0.67 | 0.73 | 0.30 |
| 12-27 20:33 | +5 | ETH | UP | 0.57 | 0.65 | 0.46 |
| 12-27 20:33 | +10 stop | NEAR | DOWN | 0.56 | 0.41 | -1.85 |
| 12-27 20:33 | +5 | ZEC | DOWN | 0.66 | 0.75 | 0.60 |
| 12-27 20:32 | +5 | SOL | UP | 0.62 | 0.67 | 0.17 |
| 12-27 20:32 | +5 | NEAR | DOWN | 0.68 | 0.77 | 0.61 |
| 12-27 20:32 | +10 stop | BTC | UP | 0.53 | 0.65 | 0.86 |
| 12-27 20:32 | +20 | BTC | UP | 0.53 | open |  |
| 12-27 20:32 | +15 | BTC | UP | 0.53 | open |  |
| 12-27 20:32 | +10 | BTC | UP | 0.53 | 0.65 | 0.86 |
| 12-27 20:32 | +5 | BTC | UP | 0.53 | 0.65 | 0.86 |
| 12-27 20:32 | +5 | DOGE | UP | 0.51 | 0.63 | 0.85 |
| 12-27 20:32 | +10 stop | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-27 20:32 | +10 | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-27 20:32 | +5 | SOL | UP | 0.56 | 0.61 | 0.15 |
| 12-27 20:31 | +10 stop | NEAR | DOWN | 0.52 | 0.69 | 1.37 |
| 12-27 20:31 | +5 | NEAR | DOWN | 0.52 | 0.61 | 0.55 |
| 12-27 20:31 | +10 stop | BNB | DOWN | 0.61 | 0.46 | -1.85 |
| 12-27 20:31 | +20 | BNB | DOWN | 0.61 | 0.83 | 1.93 |
