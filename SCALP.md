# Range-Scalp Bot

*Updated Fri Jan 01 02:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109019 | 95105 | 13914 (291) | 8 | $-29261.31 | -4.3% |
| **+10¢** | 80583 | 64272 | 16311 (362) | 8 | $-27913.86 | -5.5% |
| **+15¢** | 67369 | 49831 | 17538 (457) | 8 | $-25090.49 | -5.9% |
| **+20¢** | 59938 | 41502 | 18436 (560) | 9 | $-22513.29 | -6.0% |
| **+10¢ (15¢ stop)** | 131061 | 130665 | 396 (239) | 4 | $-46339.20 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 02:23 | +10 stop | ZEC | DOWN | 0.62 | open |  |
| 01-01 02:23 | +15 | XRP | UP | 0.65 | open |  |
| 01-01 02:23 | +10 | XRP | UP | 0.65 | open |  |
| 01-01 02:23 | +5 | XRP | UP | 0.65 | open |  |
| 01-01 02:23 | +10 stop | DOGE | DOWN | 0.58 | open |  |
| 01-01 02:22 | +10 stop | DOGE | DOWN | 0.49 | 0.62 | 0.95 |
| 01-01 02:22 | +10 stop | NEAR | UP | 0.47 | open |  |
| 01-01 02:21 | +10 stop | XRP | UP | 0.68 | open |  |
| 01-01 02:21 | +10 | DOGE | DOWN | 0.66 | open |  |
| 01-01 02:20 | +10 stop | XRP | DOWN | 0.56 | 0.41 | -1.85 |
| 01-01 02:20 | +10 stop | ETH | UP | 0.63 | 0.76 | 1.00 |
| 01-01 02:20 | +10 | ETH | UP | 0.64 | 0.76 | 0.90 |
| 01-01 02:20 | +5 | ETH | UP | 0.64 | 0.72 | 0.48 |
| 01-01 02:20 | +10 stop | NEAR | DOWN | 0.64 | 0.43 | -2.45 |
| 01-01 02:20 | +10 | NEAR | DOWN | 0.65 | open |  |
| 01-01 02:20 | +5 | DOGE | DOWN | 0.66 | open |  |
| 01-01 02:20 | +10 stop | DOGE | DOWN | 0.66 | 0.49 | -2.04 |
| 01-01 02:20 | +10 stop | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 01-01 02:19 | +10 stop | NEAR | UP | 0.51 | 0.64 | 0.95 |
| 01-01 02:19 | +10 | NEAR | UP | 0.51 | 0.64 | 0.95 |
| 01-01 02:19 | +10 stop | SOL | UP | 0.61 | 0.73 | 0.89 |
| 01-01 02:19 | +10 stop | DOGE | UP | 0.63 | 0.47 | -1.95 |
| 01-01 02:19 | +5 | NEAR | UP | 0.71 | open |  |
| 01-01 02:19 | +5 | XRP | UP | 0.67 | 0.73 | 0.30 |
| 01-01 02:19 | +5 | ZEC | UP | 0.65 | open |  |
| 01-01 02:18 | +10 stop | BTC | UP | 0.59 | 0.75 | 1.29 |
| 01-01 02:18 | +10 stop | BNB | UP | 0.71 | 0.55 | -1.93 |
| 01-01 02:17 | +10 stop | NEAR | DOWN | 0.48 | 0.30 | -2.13 |
| 01-01 02:17 | +10 stop | SOL | UP | 0.65 | 0.75 | 0.70 |
| 01-01 02:17 | +10 stop | XRP | UP | 0.61 | 0.43 | -2.15 |
| 01-01 02:17 | +10 | XRP | UP | 0.61 | 0.73 | 0.89 |
| 01-01 02:17 | +5 | XRP | UP | 0.61 | 0.67 | 0.27 |
| 01-01 02:17 | +10 stop | ETH | UP | 0.64 | 0.78 | 1.10 |
| 01-01 02:17 | +20 | ETH | UP | 0.64 | open |  |
| 01-01 02:17 | +15 | ETH | UP | 0.64 | 0.81 | 1.42 |
| 01-01 02:17 | +10 | ETH | UP | 0.64 | 0.78 | 1.10 |
| 01-01 02:17 | +5 | ETH | UP | 0.64 | 0.78 | 1.10 |
| 01-01 02:17 | +10 stop | NEAR | UP | 0.57 | 0.42 | -1.86 |
| 01-01 02:17 | +20 | NEAR | UP | 0.57 | open |  |
| 01-01 02:17 | +15 | NEAR | UP | 0.57 | open |  |
