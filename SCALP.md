# Range-Scalp Bot

*Updated Mon Dec 21 01:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94045 | 82035 | 12010 (246) | 3 | $-25230.56 | -4.3% |
| **+10¢** | 69689 | 55631 | 14058 (303) | 4 | $-23902.96 | -5.5% |
| **+15¢** | 58320 | 43206 | 15114 (385) | 4 | $-21380.84 | -5.8% |
| **+20¢** | 51868 | 35979 | 15889 (470) | 5 | $-19251.76 | -5.9% |
| **+10¢ (15¢ stop)** | 113627 | 113299 | 328 (198) | 1 | $-41127.66 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 01:10 | +10 stop | DOGE | DOWN | 0.55 | open |  |
| 12-21 01:08 | +10 stop | HYPE | UP | 0.59 | 0.73 | 1.09 |
| 12-21 01:08 | +5 | HYPE | UP | 0.59 | 0.73 | 1.09 |
| 12-21 01:07 | +5 | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-21 01:06 | +10 stop | ZEC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-21 01:06 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-21 01:06 | +15 | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-21 01:06 | +10 | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-21 01:06 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-21 01:06 | +10 stop | NEAR | DOWN | 0.56 | 0.33 | -2.62 |
| 12-21 01:06 | +10 stop | SOL | DOWN | 0.65 | 0.49 | -1.94 |
| 12-21 01:06 | +10 stop | HYPE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-21 01:06 | +5 | HYPE | DOWN | 0.51 | 0.59 | 0.45 |
| 12-21 01:03 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-21 01:03 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.30 |
| 12-21 01:03 | +5 | ZEC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-21 01:03 | +10 stop | BNB | DOWN | 0.65 | 0.89 | 2.17 |
| 12-21 01:03 | +20 | BNB | DOWN | 0.65 | 0.89 | 2.17 |
| 12-21 01:03 | +15 | BNB | DOWN | 0.65 | 0.89 | 2.17 |
| 12-21 01:03 | +10 | BNB | DOWN | 0.65 | 0.89 | 2.17 |
| 12-21 01:03 | +5 | BNB | DOWN | 0.65 | 0.71 | 0.29 |
| 12-21 01:02 | +10 stop | HYPE | DOWN | 0.70 | 0.86 | 1.31 |
| 12-21 01:02 | +5 | HYPE | DOWN | 0.70 | 0.79 | 0.63 |
| 12-21 01:02 | +10 stop | ZEC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-21 01:02 | +20 | ZEC | DOWN | 0.53 | 0.76 | 1.99 |
| 12-21 01:02 | +15 | ZEC | DOWN | 0.55 | 0.76 | 1.79 |
| 12-21 01:02 | +10 | ZEC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-21 01:02 | +5 | ZEC | DOWN | 0.55 | 0.62 | 0.35 |
| 12-21 01:02 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-21 01:01 | +10 stop | BTC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-21 01:01 | +20 | BTC | DOWN | 0.56 | 0.85 | 2.63 |
| 12-21 01:01 | +15 | BTC | DOWN | 0.56 | 0.74 | 1.48 |
| 12-21 01:01 | +10 | BTC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-21 01:01 | +5 | BTC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-21 01:01 | +10 stop | XRP | UP | 0.56 | 0.41 | -1.85 |
| 12-21 01:01 | +20 | XRP | UP | 0.56 | open |  |
| 12-21 01:01 | +15 | XRP | UP | 0.56 | open |  |
| 12-21 01:01 | +10 | XRP | UP | 0.56 | open |  |
| 12-21 01:01 | +5 | XRP | UP | 0.56 | 0.61 | 0.15 |
| 12-21 01:01 | +10 stop | NEAR | UP | 0.61 | 0.44 | -2.05 |
