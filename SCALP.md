# Range-Scalp Bot

*Updated Fri Dec 04 01:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78349 | 68334 | 10015 (176) | 1 | $-21294.28 | -4.3% |
| **+10¢** | 58287 | 46575 | 11712 (223) | 1 | $-20035.93 | -5.5% |
| **+15¢** | 48825 | 36214 | 12611 (284) | 1 | $-18020.01 | -5.9% |
| **+20¢** | 43447 | 30171 | 13276 (355) | 1 | $-16380.29 | -6.0% |
| **+10¢ (15¢ stop)** | 95368 | 95135 | 233 (138) | 0 | $-35467.43 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 01:56 | +10 stop | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-04 01:56 | +10 stop | ETH | DOWN | 0.69 | 0.91 | 1.99 |
| 12-04 01:56 | +20 | ETH | DOWN | 0.69 | 0.91 | 1.99 |
| 12-04 01:56 | +15 | ETH | DOWN | 0.65 | 0.91 | 2.38 |
| 12-04 01:56 | +10 | ETH | DOWN | 0.65 | 0.91 | 2.38 |
| 12-04 01:56 | +5 | ETH | DOWN | 0.65 | 0.71 | 0.29 |
| 12-04 01:55 | +10 stop | ZEC | UP | 0.68 | 0.25 | -4.60 |
| 12-04 01:54 | +5 | DOGE | DOWN | 0.69 | 0.86 | 1.46 |
| 12-04 01:54 | +10 stop | ZEC | DOWN | 0.63 | 0.47 | -1.95 |
| 12-04 01:54 | +20 | ZEC | DOWN | 0.63 | 0.85 | 1.94 |
| 12-04 01:54 | +15 | ZEC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-04 01:54 | +10 | ZEC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-04 01:54 | +5 | ZEC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-04 01:52 | +10 stop | DOGE | DOWN | 0.66 | 0.51 | -1.84 |
| 12-04 01:52 | +20 | DOGE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-04 01:52 | +15 | DOGE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-04 01:52 | +10 | DOGE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-04 01:52 | +5 | DOGE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-04 01:52 | +10 stop | NEAR | UP | 0.64 | 0.75 | 0.79 |
| 12-04 01:49 | +10 stop | NEAR | DOWN | 0.65 | 0.42 | -2.64 |
| 12-04 01:49 | +10 | NEAR | DOWN | 0.67 | open |  |
| 12-04 01:49 | +5 | NEAR | DOWN | 0.67 | open |  |
| 12-04 01:49 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 01:49 | +5 | ZEC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-04 01:47 | +10 stop | ZEC | DOWN | 0.67 | 0.77 | 0.72 |
| 12-04 01:47 | +10 stop | NEAR | DOWN | 0.56 | 0.70 | 1.07 |
| 12-04 01:47 | +20 | NEAR | DOWN | 0.56 | open |  |
| 12-04 01:47 | +15 | NEAR | DOWN | 0.56 | open |  |
| 12-04 01:47 | +10 | NEAR | DOWN | 0.56 | 0.70 | 1.07 |
| 12-04 01:47 | +5 | NEAR | DOWN | 0.56 | 0.70 | 1.07 |
| 12-04 01:47 | +5 | ZEC | DOWN | 0.65 | 0.72 | 0.39 |
| 12-04 01:47 | +5 | DOGE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-04 01:47 | +10 stop | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-04 01:47 | +20 | ZEC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-04 01:47 | +15 | ZEC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-04 01:47 | +10 | ZEC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-04 01:47 | +5 | ZEC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-04 01:46 | +10 stop | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-04 01:46 | +20 | DOGE | DOWN | 0.59 | 0.79 | 1.71 |
| 12-04 01:46 | +15 | DOGE | DOWN | 0.59 | 0.75 | 1.29 |
