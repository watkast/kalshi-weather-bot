# Range-Scalp Bot

*Updated Sun Dec 27 23:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103894 | 90678 | 13216 (270) | 7 | $-27663.82 | -4.2% |
| **+10¢** | 76780 | 61284 | 15496 (329) | 9 | $-26432.09 | -5.5% |
| **+15¢** | 64214 | 47566 | 16648 (413) | 9 | $-23586.37 | -5.9% |
| **+20¢** | 57136 | 39618 | 17518 (513) | 9 | $-21228.24 | -5.9% |
| **+10¢ (15¢ stop)** | 124990 | 124623 | 367 (219) | 0 | $-44364.21 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 23:10 | +10 stop | HYPE | UP | 0.32 | 0.54 | 1.86 |
| 12-27 23:10 | +5 | HYPE | UP | 0.34 | 0.54 | 1.66 |
| 12-27 23:08 | +10 stop | HYPE | UP | 0.57 | 0.25 | -3.52 |
| 12-27 23:06 | +10 stop | HYPE | DOWN | 0.59 | 0.72 | 0.98 |
| 12-27 23:05 | +10 stop | DOGE | DOWN | 0.68 | 0.80 | 0.92 |
| 12-27 23:05 | +10 stop | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-27 23:05 | +10 stop | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-27 23:05 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.77 |
| 12-27 23:04 | +10 stop | NEAR | DOWN | 0.71 | 0.88 | 1.47 |
| 12-27 23:04 | +10 stop | BNB | UP | 0.60 | 0.42 | -2.15 |
| 12-27 23:04 | +20 | BNB | UP | 0.60 | open |  |
| 12-27 23:04 | +15 | BNB | UP | 0.60 | open |  |
| 12-27 23:04 | +10 | BNB | UP | 0.60 | open |  |
| 12-27 23:04 | +5 | BNB | UP | 0.61 | 0.67 | 0.27 |
| 12-27 23:04 | +10 stop | XRP | UP | 0.48 | 0.32 | -1.94 |
| 12-27 23:04 | +10 stop | DOGE | UP | 0.69 | 0.52 | -2.03 |
| 12-27 23:04 | +20 | DOGE | UP | 0.69 | open |  |
| 12-27 23:04 | +15 | DOGE | UP | 0.69 | open |  |
| 12-27 23:04 | +10 | DOGE | UP | 0.69 | open |  |
| 12-27 23:04 | +5 | DOGE | UP | 0.68 | open |  |
| 12-27 23:04 | +10 stop | HYPE | UP | 0.63 | 0.30 | -3.62 |
| 12-27 23:04 | +20 | HYPE | UP | 0.63 | open |  |
| 12-27 23:04 | +15 | HYPE | UP | 0.63 | open |  |
| 12-27 23:04 | +10 | HYPE | UP | 0.63 | open |  |
| 12-27 23:04 | +5 | HYPE | UP | 0.63 | 0.71 | 0.48 |
| 12-27 23:04 | +5 | SOL | UP | 0.67 | open |  |
| 12-27 23:03 | +10 stop | SOL | UP | 0.61 | 0.39 | -2.54 |
| 12-27 23:03 | +20 | SOL | UP | 0.61 | open |  |
| 12-27 23:03 | +15 | SOL | UP | 0.61 | open |  |
| 12-27 23:03 | +10 | SOL | UP | 0.61 | open |  |
| 12-27 23:03 | +5 | SOL | UP | 0.61 | 0.68 | 0.37 |
| 12-27 23:03 | +5 | ETH | UP | 0.51 | open |  |
| 12-27 23:03 | +10 stop | ETH | UP | 0.51 | 0.33 | -2.14 |
| 12-27 23:03 | +20 | ETH | UP | 0.51 | open |  |
| 12-27 23:03 | +15 | ETH | UP | 0.51 | open |  |
| 12-27 23:03 | +10 | ETH | UP | 0.51 | open |  |
| 12-27 23:03 | +5 | ETH | UP | 0.51 | 0.56 | 0.14 |
| 12-27 23:02 | +5 | NEAR | UP | 0.67 | open |  |
| 12-27 23:02 | +10 stop | XRP | UP | 0.68 | 0.52 | -1.94 |
| 12-27 23:02 | +20 | XRP | UP | 0.68 | open |  |
