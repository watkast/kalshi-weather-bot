# Range-Scalp Bot

*Updated Sat Dec 19 23:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92297 | 80513 | 11784 (238) | 5 | $-24779.31 | -4.3% |
| **+10¢** | 68429 | 54640 | 13789 (294) | 6 | $-23406.23 | -5.4% |
| **+15¢** | 57281 | 42441 | 14840 (376) | 6 | $-21011.76 | -5.8% |
| **+20¢** | 50957 | 35353 | 15604 (460) | 7 | $-18921.71 | -5.9% |
| **+10¢ (15¢ stop)** | 111597 | 111278 | 319 (192) | 0 | $-40468.46 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 23:10 | +10 stop | DOGE | UP | 0.41 | 0.60 | 1.56 |
| 12-19 23:09 | +10 stop | HYPE | UP | 0.54 | 0.66 | 0.86 |
| 12-19 23:09 | +10 stop | ETH | UP | 0.71 | 0.41 | -3.32 |
| 12-19 23:09 | +10 stop | HYPE | DOWN | 0.52 | 0.35 | -2.04 |
| 12-19 23:08 | +5 | BTC | UP | 0.60 | open |  |
| 12-19 23:08 | +5 | ETH | UP | 0.69 | 0.74 | 0.21 |
| 12-19 23:08 | +10 stop | BTC | UP | 0.58 | 0.39 | -2.25 |
| 12-19 23:08 | +10 | BTC | UP | 0.57 | open |  |
| 12-19 23:07 | +5 | ETH | UP | 0.55 | 0.60 | 0.15 |
| 12-19 23:07 | +10 stop | BNB | UP | 0.67 | 0.81 | 1.13 |
| 12-19 23:07 | +10 stop | NEAR | UP | 0.66 | 0.78 | 0.91 |
| 12-19 23:07 | +10 stop | DOGE | DOWN | 0.62 | 0.46 | -1.95 |
| 12-19 23:07 | +15 | DOGE | DOWN | 0.62 | open |  |
| 12-19 23:07 | +10 | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-19 23:07 | +5 | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-19 23:07 | +10 stop | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-19 23:07 | +5 | ETH | UP | 0.59 | 0.64 | 0.16 |
| 12-19 23:06 | +10 stop | ETH | DOWN | 0.31 | 0.54 | 1.97 |
| 12-19 23:06 | +5 | ETH | DOWN | 0.31 | 0.54 | 1.97 |
| 12-19 23:05 | +10 stop | HYPE | DOWN | 0.66 | 0.48 | -2.14 |
| 12-19 23:05 | +5 | HYPE | DOWN | 0.66 | open |  |
| 12-19 23:05 | +20 | XRP | DOWN | 0.71 | 0.95 | 2.21 |
| 12-19 23:04 | +10 stop | ETH | DOWN | 0.53 | 0.66 | 0.96 |
| 12-19 23:04 | +10 stop | NEAR | DOWN | 0.59 | 0.35 | -2.73 |
| 12-19 23:04 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-19 23:03 | +15 | XRP | DOWN | 0.71 | 0.95 | 2.21 |
| 12-19 23:03 | +10 | XRP | DOWN | 0.71 | 0.83 | 0.95 |
| 12-19 23:03 | +5 | XRP | DOWN | 0.71 | 0.83 | 0.95 |
| 12-19 23:03 | +10 stop | DOGE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-19 23:03 | +5 | DOGE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-19 23:03 | +10 stop | XRP | DOWN | 0.71 | 0.83 | 0.95 |
| 12-19 23:03 | +10 stop | BTC | UP | 0.52 | 0.36 | -1.95 |
| 12-19 23:03 | +5 | BTC | UP | 0.52 | 0.57 | 0.14 |
| 12-19 23:03 | +10 stop | HYPE | UP | 0.59 | 0.43 | -1.95 |
| 12-19 23:02 | +10 stop | NEAR | UP | 0.61 | 0.45 | -1.95 |
| 12-19 23:02 | +10 stop | BNB | UP | 0.65 | 0.50 | -1.84 |
| 12-19 23:02 | +10 stop | SOL | UP | 0.62 | 0.75 | 0.99 |
| 12-19 23:02 | +5 | DOGE | DOWN | 0.42 | 0.56 | 1.04 |
| 12-19 23:02 | +5 | BTC | DOWN | 0.37 | 0.59 | 1.86 |
| 12-19 23:02 | +10 stop | SOL | UP | 0.70 | 0.54 | -1.93 |
