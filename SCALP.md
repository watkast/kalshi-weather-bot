# Range-Scalp Bot

*Updated Sun Dec 27 14:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103279 | 90148 | 13131 (270) | 1 | $-27416.59 | -4.2% |
| **+10¢** | 76332 | 60932 | 15400 (329) | 4 | $-26210.27 | -5.5% |
| **+15¢** | 63846 | 47299 | 16547 (413) | 6 | $-23397.29 | -5.8% |
| **+20¢** | 56802 | 39386 | 17416 (513) | 8 | $-21077.02 | -5.9% |
| **+10¢ (15¢ stop)** | 124250 | 123884 | 366 (219) | 3 | $-44141.62 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 14:18 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-27 14:17 | +10 stop | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-27 14:17 | +20 | DOGE | DOWN | 0.62 | open |  |
| 12-27 14:17 | +15 | DOGE | DOWN | 0.62 | open |  |
| 12-27 14:17 | +10 | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-27 14:17 | +5 | DOGE | DOWN | 0.62 | 0.68 | 0.27 |
| 12-27 14:17 | +10 stop | NEAR | DOWN | 0.64 | 0.75 | 0.79 |
| 12-27 14:17 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-27 14:17 | +15 | NEAR | DOWN | 0.64 | 0.79 | 1.21 |
| 12-27 14:17 | +10 | NEAR | DOWN | 0.64 | 0.75 | 0.79 |
| 12-27 14:17 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 14:17 | +10 stop | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 14:17 | +20 | SOL | DOWN | 0.69 | open |  |
| 12-27 14:17 | +15 | SOL | DOWN | 0.69 | open |  |
| 12-27 14:17 | +10 | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 14:17 | +5 | SOL | DOWN | 0.69 | 0.76 | 0.42 |
| 12-27 14:17 | +10 stop | BTC | DOWN | 0.65 | open |  |
| 12-27 14:17 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-27 14:17 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-27 14:17 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-27 14:17 | +5 | BTC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-27 14:17 | +10 stop | XRP | DOWN | 0.65 | open |  |
| 12-27 14:17 | +20 | XRP | DOWN | 0.65 | open |  |
| 12-27 14:17 | +15 | XRP | DOWN | 0.65 | open |  |
| 12-27 14:17 | +10 | XRP | DOWN | 0.65 | open |  |
| 12-27 14:17 | +5 | XRP | DOWN | 0.65 | 0.72 | 0.39 |
| 12-27 14:16 | +10 stop | BNB | UP | 0.51 | 0.36 | -1.85 |
| 12-27 14:16 | +20 | BNB | UP | 0.51 | open |  |
| 12-27 14:16 | +15 | BNB | UP | 0.51 | open |  |
| 12-27 14:16 | +10 | BNB | UP | 0.50 | open |  |
| 12-27 14:16 | +5 | BNB | UP | 0.50 | 0.55 | 0.14 |
| 12-27 14:16 | +10 stop | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-27 14:16 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-27 14:16 | +15 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-27 14:16 | +10 | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-27 14:16 | +5 | ETH | DOWN | 0.62 | 0.68 | 0.27 |
| 12-27 14:16 | +10 stop | HYPE | UP | 0.68 | open |  |
| 12-27 14:16 | +20 | HYPE | UP | 0.68 | open |  |
| 12-27 14:16 | +15 | HYPE | UP | 0.68 | open |  |
| 12-27 14:16 | +10 | HYPE | UP | 0.68 | open |  |
