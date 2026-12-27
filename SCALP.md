# Range-Scalp Bot

*Updated Sun Dec 27 12:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103166 | 90043 | 13123 (270) | 5 | $-27419.94 | -4.2% |
| **+10¢** | 76247 | 60858 | 15389 (329) | 5 | $-26219.93 | -5.5% |
| **+15¢** | 63772 | 47238 | 16534 (413) | 6 | $-23416.68 | -5.9% |
| **+20¢** | 56734 | 39331 | 17403 (513) | 8 | $-21107.58 | -5.9% |
| **+10¢ (15¢ stop)** | 124119 | 123753 | 366 (219) | 4 | $-44139.43 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 12:36 | +10 stop | ZEC | UP | 0.60 | 0.70 | 0.70 |
| 12-27 12:36 | +5 | ZEC | UP | 0.60 | 0.70 | 0.69 |
| 12-27 12:35 | +10 stop | HYPE | UP | 0.66 | 0.76 | 0.71 |
| 12-27 12:35 | +10 | HYPE | UP | 0.67 | 0.81 | 1.13 |
| 12-27 12:35 | +5 | HYPE | UP | 0.67 | 0.76 | 0.61 |
| 12-27 12:35 | +5 | NEAR | DOWN | 0.64 | open |  |
| 12-27 12:35 | +10 | BTC | UP | 0.59 | 0.69 | 0.68 |
| 12-27 12:35 | +10 stop | ETH | UP | 0.58 | 0.70 | 0.87 |
| 12-27 12:35 | +10 stop | BNB | UP | 0.56 | open |  |
| 12-27 12:35 | +10 stop | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-27 12:35 | +5 | BTC | UP | 0.62 | 0.69 | 0.38 |
| 12-27 12:35 | +10 stop | DOGE | UP | 0.59 | open |  |
| 12-27 12:35 | +10 stop | SOL | UP | 0.54 | 0.69 | 1.17 |
| 12-27 12:35 | +10 stop | XRP | UP | 0.66 | open |  |
| 12-27 12:35 | +5 | XRP | UP | 0.66 | open |  |
| 12-27 12:34 | +5 | NEAR | DOWN | 0.58 | 0.64 | 0.25 |
| 12-27 12:33 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-27 12:33 | +20 | HYPE | UP | 0.62 | open |  |
| 12-27 12:33 | +15 | HYPE | UP | 0.62 | 0.81 | 1.62 |
| 12-27 12:33 | +10 | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-27 12:33 | +5 | HYPE | UP | 0.62 | 0.68 | 0.27 |
| 12-27 12:32 | +10 stop | SOL | DOWN | 0.57 | 0.42 | -1.86 |
| 12-27 12:32 | +10 stop | DOGE | DOWN | 0.61 | 0.44 | -2.05 |
| 12-27 12:32 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-27 12:32 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-27 12:32 | +10 | DOGE | DOWN | 0.62 | open |  |
| 12-27 12:32 | +5 | DOGE | DOWN | 0.62 | open |  |
| 12-27 12:32 | +10 stop | BNB | DOWN | 0.61 | 0.44 | -2.08 |
| 12-27 12:32 | +10 stop | BTC | DOWN | 0.58 | 0.37 | -2.45 |
| 12-27 12:32 | +10 stop | ETH | DOWN | 0.54 | 0.39 | -1.85 |
| 12-27 12:32 | +10 stop | XRP | DOWN | 0.52 | 0.34 | -2.14 |
| 12-27 12:32 | +10 stop | ZEC | DOWN | 0.51 | 0.29 | -2.53 |
| 12-27 12:32 | +5 | NEAR | DOWN | 0.57 | 0.63 | 0.22 |
| 12-27 12:32 | +5 | SOL | DOWN | 0.58 | open |  |
| 12-27 12:31 | +10 stop | ZEC | UP | 0.67 | 0.35 | -3.52 |
| 12-27 12:31 | +20 | ZEC | UP | 0.67 | open |  |
| 12-27 12:31 | +15 | ZEC | UP | 0.67 | open |  |
| 12-27 12:31 | +10 | ZEC | UP | 0.67 | open |  |
| 12-27 12:31 | +5 | ZEC | UP | 0.67 | 0.73 | 0.30 |
| 12-27 12:31 | +10 stop | XRP | UP | 0.60 | 0.42 | -2.15 |
