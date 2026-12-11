# Range-Scalp Bot

*Updated Fri Dec 11 08:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84322 | 73546 | 10776 (208) | 2 | $-22811.14 | -4.3% |
| **+10¢** | 62611 | 49993 | 12618 (261) | 2 | $-21591.12 | -5.5% |
| **+15¢** | 52411 | 38822 | 13589 (327) | 3 | $-19577.20 | -6.0% |
| **+20¢** | 46645 | 32356 | 14289 (404) | 4 | $-17651.95 | -6.0% |
| **+10¢ (15¢ stop)** | 102311 | 102034 | 277 (168) | 0 | $-37712.94 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 08:07 | +10 stop | BNB | DOWN | 0.43 | 0.57 | 1.04 |
| 12-11 08:07 | +10 | BNB | DOWN | 0.43 | 0.57 | 1.04 |
| 12-11 08:07 | +5 | BNB | DOWN | 0.43 | 0.57 | 1.04 |
| 12-11 08:06 | +10 stop | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-11 08:06 | +10 stop | ZEC | UP | 0.69 | 0.85 | 1.36 |
| 12-11 08:06 | +5 | ZEC | UP | 0.69 | 0.85 | 1.36 |
| 12-11 08:06 | +5 | BTC | UP | 0.61 | 0.68 | 0.37 |
| 12-11 08:05 | +10 stop | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 12-11 08:05 | +10 stop | XRP | UP | 0.54 | 0.67 | 0.96 |
| 12-11 08:05 | +10 | XRP | UP | 0.54 | 0.67 | 0.96 |
| 12-11 08:05 | +10 stop | DOGE | UP | 0.60 | 0.78 | 1.50 |
| 12-11 08:05 | +10 stop | ETH | UP | 0.56 | 0.75 | 1.58 |
| 12-11 08:04 | +10 stop | ZEC | UP | 0.55 | 0.67 | 0.86 |
| 12-11 08:04 | +10 stop | SOL | UP | 0.52 | 0.63 | 0.75 |
| 12-11 08:04 | +5 | BNB | DOWN | 0.64 | 0.71 | 0.43 |
| 12-11 08:04 | +10 stop | BTC | UP | 0.68 | 0.86 | 1.55 |
| 12-11 08:04 | +10 stop | SOL | DOWN | 0.46 | 0.59 | 0.95 |
| 12-11 08:04 | +10 stop | ETH | DOWN | 0.58 | 0.42 | -1.96 |
| 12-11 08:03 | +10 stop | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 12-11 08:03 | +20 | BNB | DOWN | 0.62 | open |  |
| 12-11 08:03 | +15 | BNB | DOWN | 0.62 | open |  |
| 12-11 08:03 | +10 | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 12-11 08:03 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-11 08:03 | +10 stop | DOGE | DOWN | 0.62 | 0.44 | -2.15 |
| 12-11 08:03 | +20 | DOGE | DOWN | 0.62 | open |  |
| 12-11 08:03 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-11 08:03 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-11 08:03 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-11 08:03 | +5 | BTC | UP | 0.62 | 0.69 | 0.38 |
| 12-11 08:02 | +5 | XRP | UP | 0.67 | 0.73 | 0.30 |
| 12-11 08:02 | +10 stop | ZEC | UP | 0.61 | 0.37 | -2.74 |
| 12-11 08:02 | +20 | ZEC | UP | 0.61 | 0.85 | 2.14 |
| 12-11 08:02 | +15 | ZEC | UP | 0.61 | 0.85 | 2.14 |
| 12-11 08:02 | +10 | ZEC | UP | 0.61 | 0.72 | 0.78 |
| 12-11 08:02 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 12-11 08:02 | +5 | SOL | UP | 0.65 | 0.70 | 0.21 |
| 12-11 08:01 | +10 stop | ETH | UP | 0.67 | 0.48 | -2.24 |
| 12-11 08:01 | +20 | ETH | UP | 0.67 | open |  |
| 12-11 08:01 | +15 | ETH | UP | 0.67 | 0.83 | 1.34 |
| 12-11 08:01 | +10 | ETH | UP | 0.67 | 0.83 | 1.34 |
