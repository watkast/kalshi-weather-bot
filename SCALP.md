# Range-Scalp Bot

*Updated Fri Dec 25 20:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100448 | 87645 | 12803 (263) | 5 | $-26856.22 | -4.3% |
| **+10¢** | 74306 | 59314 | 14992 (321) | 7 | $-25520.29 | -5.5% |
| **+15¢** | 62175 | 46065 | 16110 (404) | 8 | $-22776.45 | -5.8% |
| **+20¢** | 55294 | 38334 | 16960 (503) | 9 | $-20559.44 | -5.9% |
| **+10¢ (15¢ stop)** | 120979 | 120619 | 360 (214) | 7 | $-43250.84 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 20:08 | +10 stop | NEAR | UP | 0.63 | open |  |
| 12-25 20:08 | +20 | NEAR | UP | 0.63 | open |  |
| 12-25 20:08 | +15 | NEAR | UP | 0.63 | open |  |
| 12-25 20:08 | +10 | NEAR | UP | 0.63 | open |  |
| 12-25 20:08 | +5 | NEAR | UP | 0.63 | open |  |
| 12-25 20:08 | +5 | ETH | UP | 0.59 | open |  |
| 12-25 20:08 | +10 stop | HYPE | DOWN | 0.67 | open |  |
| 12-25 20:07 | +10 stop | ETH | UP | 0.61 | open |  |
| 12-25 20:07 | +15 | ETH | UP | 0.61 | open |  |
| 12-25 20:07 | +10 | ETH | UP | 0.61 | open |  |
| 12-25 20:07 | +5 | ETH | UP | 0.61 | 0.67 | 0.27 |
| 12-25 20:07 | +10 stop | ZEC | UP | 0.57 | open |  |
| 12-25 20:07 | +10 | ZEC | UP | 0.57 | open |  |
| 12-25 20:07 | +5 | ZEC | UP | 0.56 | open |  |
| 12-25 20:07 | +5 | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-25 20:07 | +10 stop | BTC | UP | 0.62 | open |  |
| 12-25 20:07 | +5 | BTC | UP | 0.62 | open |  |
| 12-25 20:05 | +10 stop | DOGE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-25 20:05 | +10 | DOGE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-25 20:05 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-25 20:05 | +5 | ZEC | UP | 0.63 | 0.70 | 0.38 |
| 12-25 20:04 | +10 stop | ETH | UP | 0.62 | 0.72 | 0.68 |
| 12-25 20:04 | +10 | ETH | UP | 0.62 | 0.72 | 0.68 |
| 12-25 20:04 | +5 | ETH | UP | 0.62 | 0.67 | 0.17 |
| 12-25 20:04 | +10 stop | XRP | UP | 0.55 | open |  |
| 12-25 20:04 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-25 20:04 | +10 stop | BTC | UP | 0.61 | 0.72 | 0.78 |
| 12-25 20:04 | +5 | DOGE | DOWN | 0.60 | 0.67 | 0.37 |
| 12-25 20:03 | +10 stop | XRP | DOWN | 0.57 | 0.42 | -1.86 |
| 12-25 20:03 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 12-25 20:03 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-25 20:03 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-25 20:03 | +5 | BNB | DOWN | 0.65 | 0.72 | 0.39 |
| 12-25 20:03 | +10 stop | DOGE | DOWN | 0.61 | 0.73 | 0.89 |
| 12-25 20:03 | +15 | DOGE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-25 20:03 | +10 | DOGE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-25 20:03 | +5 | DOGE | DOWN | 0.60 | 0.68 | 0.47 |
| 12-25 20:03 | +5 | SOL | DOWN | 0.52 | 0.59 | 0.35 |
| 12-25 20:03 | +10 stop | DOGE | UP | 0.40 | 0.57 | 1.31 |
| 12-25 20:03 | +20 | DOGE | UP | 0.40 | open |  |
