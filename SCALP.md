# Range-Scalp Bot

*Updated Sun Dec 27 19:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103650 | 90478 | 13172 (270) | 7 | $-27482.64 | -4.2% |
| **+10¢** | 76605 | 61159 | 15446 (329) | 7 | $-26236.52 | -5.5% |
| **+15¢** | 64069 | 47474 | 16595 (413) | 8 | $-23400.29 | -5.8% |
| **+20¢** | 56997 | 39531 | 17466 (513) | 8 | $-21076.28 | -5.9% |
| **+10¢ (15¢ stop)** | 124685 | 124318 | 367 (219) | 7 | $-44256.63 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 19:05 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 12-27 19:05 | +10 | BTC | DOWN | 0.70 | open |  |
| 12-27 19:05 | +5 | BTC | DOWN | 0.70 | open |  |
| 12-27 19:04 | +20 | DOGE | DOWN | 0.68 | open |  |
| 12-27 19:04 | +10 | DOGE | DOWN | 0.68 | open |  |
| 12-27 19:04 | +10 stop | XRP | DOWN | 0.59 | open |  |
| 12-27 19:03 | +5 | BTC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-27 19:03 | +10 stop | HYPE | UP | 0.67 | open |  |
| 12-27 19:03 | +10 stop | SOL | DOWN | 0.57 | open |  |
| 12-27 19:03 | +20 | SOL | DOWN | 0.57 | open |  |
| 12-27 19:03 | +15 | SOL | DOWN | 0.57 | open |  |
| 12-27 19:03 | +10 | SOL | DOWN | 0.57 | open |  |
| 12-27 19:03 | +5 | SOL | DOWN | 0.57 | open |  |
| 12-27 19:03 | +10 stop | BNB | DOWN | 0.58 | open |  |
| 12-27 19:03 | +10 stop | DOGE | DOWN | 0.63 | open |  |
| 12-27 19:03 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-27 19:03 | +10 | DOGE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-27 19:03 | +10 stop | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 19:03 | +20 | BTC | DOWN | 0.57 | open |  |
| 12-27 19:03 | +15 | BTC | DOWN | 0.57 | open |  |
| 12-27 19:03 | +10 | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 19:03 | +5 | BTC | DOWN | 0.57 | 0.66 | 0.56 |
| 12-27 19:02 | +5 | DOGE | DOWN | 0.67 | open |  |
| 12-27 19:02 | +10 stop | BNB | UP | 0.56 | 0.41 | -1.85 |
| 12-27 19:02 | +20 | BNB | UP | 0.57 | open |  |
| 12-27 19:02 | +15 | BNB | UP | 0.57 | open |  |
| 12-27 19:02 | +10 | BNB | UP | 0.57 | open |  |
| 12-27 19:02 | +5 | BNB | UP | 0.57 | open |  |
| 12-27 19:02 | +10 stop | ETH | UP | 0.64 | open |  |
| 12-27 19:02 | +10 stop | XRP | UP | 0.61 | 0.46 | -1.85 |
| 12-27 19:02 | +20 | XRP | UP | 0.60 | open |  |
| 12-27 19:02 | +15 | XRP | UP | 0.60 | open |  |
| 12-27 19:02 | +10 | XRP | UP | 0.59 | open |  |
| 12-27 19:02 | +5 | XRP | UP | 0.62 | open |  |
| 12-27 19:01 | +10 stop | HYPE | DOWN | 0.64 | 0.42 | -2.55 |
| 12-27 19:01 | +20 | HYPE | DOWN | 0.64 | open |  |
| 12-27 19:01 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-27 19:01 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-27 19:01 | +5 | HYPE | DOWN | 0.64 | open |  |
| 12-27 19:01 | +10 stop | ZEC | UP | 0.70 | 0.84 | 1.15 |
