# Range-Scalp Bot

*Updated Sun Dec 27 10:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102992 | 89889 | 13103 (270) | 6 | $-27379.97 | -4.2% |
| **+10¢** | 76124 | 60758 | 15366 (329) | 7 | $-26186.20 | -5.5% |
| **+15¢** | 63668 | 47159 | 16509 (413) | 7 | $-23391.32 | -5.9% |
| **+20¢** | 56640 | 39264 | 17376 (513) | 7 | $-21079.18 | -5.9% |
| **+10¢ (15¢ stop)** | 123924 | 123558 | 366 (219) | 0 | $-44071.97 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 10:10 | +10 stop | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-27 10:07 | +10 | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-27 10:07 | +5 | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-27 10:07 | +10 stop | HYPE | DOWN | 0.43 | 0.67 | 2.06 |
| 12-27 10:07 | +10 | HYPE | DOWN | 0.43 | 0.67 | 2.06 |
| 12-27 10:07 | +5 | HYPE | DOWN | 0.44 | 0.67 | 1.96 |
| 12-27 10:06 | +10 stop | HYPE | UP | 0.43 | 0.55 | 0.84 |
| 12-27 10:06 | +20 | HYPE | UP | 0.43 | 0.69 | 2.27 |
| 12-27 10:06 | +15 | HYPE | UP | 0.44 | 0.61 | 1.35 |
| 12-27 10:06 | +10 | HYPE | UP | 0.44 | 0.55 | 0.74 |
| 12-27 10:06 | +5 | HYPE | UP | 0.44 | 0.55 | 0.74 |
| 12-27 10:05 | +10 stop | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-27 10:05 | +10 stop | DOGE | UP | 0.20 | 0.05 | -1.66 |
| 12-27 10:04 | +5 | ZEC | DOWN | 0.68 | 0.74 | 0.30 |
| 12-27 10:04 | +5 | ETH | DOWN | 0.52 | 0.57 | 0.14 |
| 12-27 10:03 | +10 stop | NEAR | DOWN | 0.55 | 0.66 | 0.76 |
| 12-27 10:03 | +10 stop | BNB | DOWN | 0.68 | 0.85 | 1.45 |
| 12-27 10:02 | +10 stop | BTC | UP | 0.66 | 0.34 | -3.52 |
| 12-27 10:02 | +20 | BTC | UP | 0.66 | open |  |
| 12-27 10:02 | +15 | BTC | UP | 0.66 | open |  |
| 12-27 10:02 | +10 | BTC | UP | 0.66 | open |  |
| 12-27 10:02 | +5 | BTC | UP | 0.66 | open |  |
| 12-27 10:02 | +5 | SOL | UP | 0.57 | open |  |
| 12-27 10:02 | +10 stop | ZEC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-27 10:02 | +20 | ZEC | DOWN | 0.61 | 0.82 | 1.82 |
| 12-27 10:02 | +15 | ZEC | DOWN | 0.61 | 0.82 | 1.82 |
| 12-27 10:02 | +10 | ZEC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-27 10:02 | +5 | ZEC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-27 10:01 | +10 stop | ETH | UP | 0.52 | 0.26 | -2.92 |
| 12-27 10:01 | +20 | ETH | UP | 0.52 | open |  |
| 12-27 10:01 | +15 | ETH | UP | 0.52 | open |  |
| 12-27 10:01 | +10 | ETH | UP | 0.52 | open |  |
| 12-27 10:01 | +5 | ETH | UP | 0.52 | 0.60 | 0.45 |
| 12-27 10:01 | +10 stop | SOL | UP | 0.55 | 0.40 | -1.85 |
| 12-27 10:01 | +20 | SOL | UP | 0.55 | open |  |
| 12-27 10:01 | +15 | SOL | UP | 0.55 | open |  |
| 12-27 10:01 | +10 | SOL | UP | 0.55 | open |  |
| 12-27 10:01 | +5 | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-27 10:01 | +10 stop | BNB | UP | 0.63 | 0.47 | -1.95 |
| 12-27 10:01 | +20 | BNB | UP | 0.63 | open |  |
