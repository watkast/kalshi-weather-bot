# Range-Scalp Bot

*Updated Tue Dec 22 01:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95444 | 83263 | 12181 (250) | 2 | $-25573.92 | -4.3% |
| **+10¢** | 70694 | 56448 | 14246 (306) | 2 | $-24156.32 | -5.4% |
| **+15¢** | 59156 | 43831 | 15325 (390) | 2 | $-21635.42 | -5.8% |
| **+20¢** | 52607 | 36492 | 16115 (480) | 2 | $-19461.17 | -5.9% |
| **+10¢ (15¢ stop)** | 115238 | 114907 | 331 (199) | 0 | $-41624.81 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 01:48 | +5 | NEAR | UP | 0.67 | 0.74 | 0.40 |
| 12-22 01:47 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-22 01:47 | +20 | DOGE | UP | 0.69 | 0.94 | 2.28 |
| 12-22 01:47 | +15 | DOGE | UP | 0.69 | 0.84 | 1.25 |
| 12-22 01:47 | +10 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-22 01:47 | +5 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-22 01:47 | +10 stop | HYPE | UP | 0.67 | 0.79 | 0.92 |
| 12-22 01:47 | +20 | HYPE | UP | 0.68 | 0.92 | 2.16 |
| 12-22 01:47 | +15 | HYPE | UP | 0.68 | 0.83 | 1.24 |
| 12-22 01:47 | +10 | HYPE | UP | 0.68 | 0.79 | 0.82 |
| 12-22 01:47 | +5 | HYPE | UP | 0.68 | 0.79 | 0.82 |
| 12-22 01:47 | +10 stop | BTC | UP | 0.60 | 0.79 | 1.61 |
| 12-22 01:47 | +10 stop | BNB | UP | 0.56 | 0.73 | 1.37 |
| 12-22 01:47 | +10 stop | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-22 01:47 | +20 | NEAR | UP | 0.51 | 0.74 | 1.98 |
| 12-22 01:47 | +15 | NEAR | UP | 0.51 | 0.74 | 1.98 |
| 12-22 01:47 | +10 | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-22 01:47 | +5 | NEAR | UP | 0.51 | 0.60 | 0.55 |
| 12-22 01:46 | +5 | ZEC | UP | 0.71 | 0.78 | 0.42 |
| 12-22 01:46 | +10 stop | BTC | DOWN | 0.57 | 0.38 | -2.25 |
| 12-22 01:46 | +20 | BTC | DOWN | 0.57 | open |  |
| 12-22 01:46 | +15 | BTC | DOWN | 0.57 | open |  |
| 12-22 01:46 | +10 | BTC | DOWN | 0.57 | open |  |
| 12-22 01:46 | +5 | BTC | DOWN | 0.57 | open |  |
| 12-22 01:46 | +10 stop | BNB | DOWN | 0.61 | 0.36 | -2.84 |
| 12-22 01:46 | +20 | BNB | DOWN | 0.61 | open |  |
| 12-22 01:46 | +15 | BNB | DOWN | 0.61 | open |  |
| 12-22 01:46 | +10 | BNB | DOWN | 0.61 | open |  |
| 12-22 01:46 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-22 01:43 | +10 stop | ETH | UP | 0.48 | 0.68 | 1.66 |
| 12-22 01:41 | +5 | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-22 01:41 | +10 stop | BTC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-22 01:41 | +10 stop | BNB | DOWN | 0.70 | 0.82 | 0.95 |
| 12-22 01:41 | +5 | BNB | DOWN | 0.70 | 0.82 | 0.95 |
| 12-22 01:40 | +10 stop | BTC | UP | 0.38 | 0.60 | 1.86 |
| 12-22 01:39 | +10 stop | BTC | DOWN | 0.59 | 0.38 | -2.44 |
| 12-22 01:39 | +5 | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-22 01:39 | +10 stop | ETH | UP | 0.65 | 0.47 | -2.14 |
| 12-22 01:39 | +10 stop | XRP | DOWN | 0.64 | 0.86 | 1.94 |
| 12-22 01:39 | +20 | XRP | DOWN | 0.64 | 0.86 | 1.94 |
