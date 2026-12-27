# Range-Scalp Bot

*Updated Sun Dec 27 21:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103783 | 90600 | 13183 (270) | 7 | $-27489.41 | -4.2% |
| **+10¢** | 76698 | 61236 | 15462 (329) | 8 | $-26256.96 | -5.4% |
| **+15¢** | 64140 | 47529 | 16611 (413) | 9 | $-23404.38 | -5.8% |
| **+20¢** | 57064 | 39584 | 17480 (513) | 9 | $-21048.67 | -5.9% |
| **+10¢ (15¢ stop)** | 124832 | 124465 | 367 (219) | 1 | $-44296.41 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 21:08 | +10 stop | BTC | DOWN | 0.54 | open |  |
| 12-27 21:07 | +10 stop | BNB | DOWN | 0.67 | 0.82 | 1.23 |
| 12-27 21:07 | +10 stop | HYPE | UP | 0.70 | 0.55 | -1.83 |
| 12-27 21:07 | +10 stop | DOGE | UP | 0.64 | 0.21 | -4.59 |
| 12-27 21:07 | +10 stop | SOL | UP | 0.65 | 0.47 | -2.14 |
| 12-27 21:05 | +10 stop | HYPE | UP | 0.50 | 0.62 | 0.85 |
| 12-27 21:04 | +10 stop | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-27 21:04 | +10 stop | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 12-27 21:03 | +10 stop | ZEC | DOWN | 0.61 | 0.75 | 1.09 |
| 12-27 21:03 | +10 stop | ETH | UP | 0.66 | 0.41 | -2.83 |
| 12-27 21:03 | +20 | ETH | UP | 0.66 | open |  |
| 12-27 21:03 | +15 | ETH | UP | 0.66 | open |  |
| 12-27 21:03 | +10 | ETH | UP | 0.66 | open |  |
| 12-27 21:03 | +5 | ETH | UP | 0.66 | 0.72 | 0.29 |
| 12-27 21:03 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-27 21:03 | +20 | XRP | UP | 0.67 | open |  |
| 12-27 21:03 | +15 | XRP | UP | 0.67 | open |  |
| 12-27 21:03 | +10 | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-27 21:03 | +5 | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-27 21:03 | +10 stop | HYPE | UP | 0.68 | 0.52 | -1.94 |
| 12-27 21:03 | +20 | HYPE | UP | 0.68 | open |  |
| 12-27 21:03 | +15 | HYPE | UP | 0.68 | open |  |
| 12-27 21:03 | +10 | HYPE | UP | 0.69 | open |  |
| 12-27 21:03 | +5 | HYPE | UP | 0.69 | open |  |
| 12-27 21:02 | +10 stop | DOGE | UP | 0.69 | 0.47 | -2.53 |
| 12-27 21:02 | +20 | DOGE | UP | 0.69 | open |  |
| 12-27 21:02 | +15 | DOGE | UP | 0.69 | open |  |
| 12-27 21:02 | +10 | DOGE | UP | 0.69 | open |  |
| 12-27 21:02 | +5 | DOGE | UP | 0.69 | open |  |
| 12-27 21:01 | +10 stop | NEAR | UP | 0.71 | 0.46 | -2.83 |
| 12-27 21:01 | +20 | NEAR | UP | 0.70 | open |  |
| 12-27 21:01 | +15 | NEAR | UP | 0.70 | open |  |
| 12-27 21:01 | +10 | NEAR | UP | 0.70 | open |  |
| 12-27 21:01 | +5 | NEAR | UP | 0.70 | open |  |
| 12-27 21:01 | +10 stop | BNB | UP | 0.71 | 0.45 | -2.93 |
| 12-27 21:01 | +20 | BNB | UP | 0.71 | open |  |
| 12-27 21:01 | +15 | BNB | UP | 0.71 | open |  |
| 12-27 21:01 | +10 | BNB | UP | 0.71 | open |  |
| 12-27 21:01 | +5 | BNB | UP | 0.71 | open |  |
| 12-27 21:01 | +10 stop | BTC | UP | 0.68 | 0.34 | -3.72 |
