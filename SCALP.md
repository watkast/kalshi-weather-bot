# Range-Scalp Bot

*Updated Wed Dec 30 04:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106461 | 92888 | 13573 (281) | 2 | $-28504.38 | -4.3% |
| **+10¢** | 78702 | 62789 | 15913 (350) | 2 | $-27180.18 | -5.5% |
| **+15¢** | 65819 | 48712 | 17107 (440) | 3 | $-24372.45 | -5.9% |
| **+20¢** | 58577 | 40584 | 17993 (541) | 3 | $-21920.85 | -6.0% |
| **+10¢ (15¢ stop)** | 128078 | 127697 | 381 (229) | 0 | $-45291.04 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 04:07 | +10 stop | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-30 04:07 | +15 | DOGE | DOWN | 0.70 | open |  |
| 12-30 04:07 | +10 | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-30 04:07 | +5 | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-30 04:07 | +10 stop | NEAR | DOWN | 0.68 | 0.87 | 1.66 |
| 12-30 04:07 | +10 | NEAR | DOWN | 0.68 | 0.87 | 1.66 |
| 12-30 04:07 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-30 04:07 | +10 stop | ZEC | DOWN | 0.71 | 0.83 | 0.96 |
| 12-30 04:07 | +15 | ZEC | DOWN | 0.70 | 0.90 | 1.82 |
| 12-30 04:07 | +10 | ZEC | DOWN | 0.70 | 0.83 | 1.09 |
| 12-30 04:07 | +5 | ZEC | DOWN | 0.70 | 0.83 | 1.08 |
| 12-30 04:06 | +10 stop | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 12-30 04:06 | +20 | NEAR | DOWN | 0.57 | 0.87 | 2.74 |
| 12-30 04:06 | +15 | NEAR | DOWN | 0.57 | 0.73 | 1.28 |
| 12-30 04:06 | +10 | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 12-30 04:06 | +5 | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 12-30 04:05 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-30 04:04 | +5 | ZEC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-30 04:04 | +10 stop | ZEC | DOWN | 0.63 | 0.77 | 1.10 |
| 12-30 04:04 | +20 | ZEC | DOWN | 0.63 | 0.83 | 1.73 |
| 12-30 04:04 | +15 | ZEC | DOWN | 0.63 | 0.80 | 1.41 |
| 12-30 04:04 | +10 | ZEC | DOWN | 0.63 | 0.77 | 1.10 |
| 12-30 04:04 | +5 | ZEC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-30 04:03 | +10 stop | DOGE | DOWN | 0.69 | 0.82 | 1.05 |
| 12-30 04:03 | +20 | DOGE | DOWN | 0.69 | open |  |
| 12-30 04:03 | +15 | DOGE | DOWN | 0.69 | 0.84 | 1.26 |
| 12-30 04:03 | +10 | DOGE | DOWN | 0.69 | 0.82 | 1.05 |
| 12-30 04:03 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-30 04:03 | +10 stop | BNB | DOWN | 0.55 | 0.75 | 1.68 |
| 12-30 04:02 | +10 stop | NEAR | UP | 0.58 | 0.37 | -2.45 |
| 12-30 04:02 | +10 stop | XRP | DOWN | 0.59 | 0.74 | 1.19 |
| 12-30 04:02 | +20 | XRP | DOWN | 0.59 | 0.85 | 2.34 |
| 12-30 04:02 | +15 | XRP | DOWN | 0.59 | 0.74 | 1.19 |
| 12-30 04:02 | +10 | XRP | DOWN | 0.59 | 0.74 | 1.19 |
| 12-30 04:02 | +5 | XRP | DOWN | 0.59 | 0.66 | 0.37 |
| 12-30 04:02 | +10 stop | ETH | UP | 0.56 | 0.32 | -2.74 |
| 12-30 04:02 | +20 | ETH | UP | 0.56 | open |  |
| 12-30 04:02 | +15 | ETH | UP | 0.57 | open |  |
| 12-30 04:02 | +10 | ETH | UP | 0.56 | open |  |
| 12-30 04:02 | +5 | ETH | UP | 0.56 | open |  |
