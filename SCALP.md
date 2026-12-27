# Range-Scalp Bot

*Updated Sun Dec 27 22:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103858 | 90651 | 13207 (270) | 8 | $-27619.04 | -4.2% |
| **+10¢** | 76755 | 61268 | 15487 (329) | 8 | $-26387.08 | -5.5% |
| **+15¢** | 64189 | 47550 | 16639 (413) | 8 | $-23549.88 | -5.9% |
| **+20¢** | 57111 | 39602 | 17509 (513) | 8 | $-21198.12 | -5.9% |
| **+10¢ (15¢ stop)** | 124951 | 124584 | 367 (219) | 0 | $-44351.34 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 22:23 | +10 stop | ETH | UP | 0.60 | 0.08 | -5.45 |
| 12-27 22:23 | +20 | ETH | UP | 0.60 | open |  |
| 12-27 22:23 | +15 | ETH | UP | 0.60 | open |  |
| 12-27 22:23 | +10 | ETH | UP | 0.60 | open |  |
| 12-27 22:23 | +5 | ETH | UP | 0.60 | open |  |
| 12-27 22:23 | +10 stop | DOGE | DOWN | 0.70 | 0.94 | 2.19 |
| 12-27 22:23 | +10 stop | XRP | DOWN | 0.69 | 0.80 | 0.83 |
| 12-27 22:23 | +10 stop | ZEC | UP | 0.68 | 0.52 | -1.94 |
| 12-27 22:23 | +20 | ZEC | UP | 0.68 | open |  |
| 12-27 22:23 | +15 | ZEC | UP | 0.68 | open |  |
| 12-27 22:23 | +10 | ZEC | UP | 0.68 | open |  |
| 12-27 22:23 | +5 | ZEC | UP | 0.68 | open |  |
| 12-27 22:22 | +10 stop | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 22:22 | +10 stop | BNB | UP | 0.66 | 0.50 | -1.94 |
| 12-27 22:22 | +10 | BNB | UP | 0.66 | open |  |
| 12-27 22:22 | +5 | BNB | UP | 0.66 | open |  |
| 12-27 22:22 | +5 | BTC | UP | 0.66 | open |  |
| 12-27 22:22 | +10 stop | SOL | DOWN | 0.60 | 0.74 | 1.09 |
| 12-27 22:21 | +5 | HYPE | UP | 0.56 | open |  |
| 12-27 22:21 | +10 stop | DOGE | UP | 0.60 | 0.37 | -2.64 |
| 12-27 22:21 | +10 stop | HYPE | UP | 0.60 | 0.37 | -2.64 |
| 12-27 22:20 | +10 stop | HYPE | DOWN | 0.44 | 0.54 | 0.64 |
| 12-27 22:20 | +10 stop | BNB | UP | 0.65 | 0.77 | 0.91 |
| 12-27 22:20 | +20 | BNB | UP | 0.66 | open |  |
| 12-27 22:20 | +15 | BNB | UP | 0.66 | open |  |
| 12-27 22:20 | +10 | BNB | UP | 0.66 | 0.77 | 0.81 |
| 12-27 22:20 | +5 | BNB | UP | 0.66 | 0.73 | 0.40 |
| 12-27 22:20 | +5 | BTC | UP | 0.69 | 0.75 | 0.31 |
| 12-27 22:19 | +5 | HYPE | UP | 0.51 | 0.56 | 0.14 |
| 12-27 22:19 | +5 | HYPE | UP | 0.56 | 0.61 | 0.15 |
| 12-27 22:18 | +5 | NEAR | DOWN | 0.56 | 0.62 | 0.25 |
| 12-27 22:17 | +10 stop | DOGE | UP | 0.66 | 0.50 | -1.94 |
| 12-27 22:17 | +20 | DOGE | UP | 0.66 | open |  |
| 12-27 22:17 | +15 | DOGE | UP | 0.66 | open |  |
| 12-27 22:17 | +10 | DOGE | UP | 0.66 | open |  |
| 12-27 22:17 | +5 | DOGE | UP | 0.66 | open |  |
| 12-27 22:17 | +10 stop | NEAR | DOWN | 0.51 | 0.62 | 0.75 |
| 12-27 22:17 | +20 | NEAR | DOWN | 0.51 | 0.73 | 1.88 |
| 12-27 22:17 | +15 | NEAR | DOWN | 0.50 | 0.66 | 1.26 |
| 12-27 22:17 | +10 | NEAR | DOWN | 0.50 | 0.62 | 0.85 |
