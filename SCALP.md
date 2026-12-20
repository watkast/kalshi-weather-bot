# Range-Scalp Bot

*Updated Sun Dec 20 00:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92359 | 80562 | 11797 (238) | 1 | $-24836.01 | -4.3% |
| **+10¢** | 68474 | 54673 | 13801 (294) | 1 | $-23445.04 | -5.4% |
| **+15¢** | 57321 | 42470 | 14851 (376) | 1 | $-21035.74 | -5.9% |
| **+20¢** | 50991 | 35376 | 15615 (460) | 2 | $-18941.51 | -5.9% |
| **+10¢ (15¢ stop)** | 111669 | 111350 | 319 (192) | 1 | $-40507.21 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 00:11 | +10 stop | HYPE | UP | 0.56 | open |  |
| 12-20 00:10 | +10 stop | HYPE | DOWN | 0.65 | 0.47 | -2.14 |
| 12-20 00:10 | +20 | HYPE | DOWN | 0.66 | open |  |
| 12-20 00:10 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-20 00:10 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-20 00:10 | +5 | HYPE | DOWN | 0.66 | open |  |
| 12-20 00:09 | +5 | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-20 00:08 | +10 stop | NEAR | DOWN | 0.63 | 0.78 | 1.20 |
| 12-20 00:08 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-20 00:08 | +15 | NEAR | DOWN | 0.61 | 0.78 | 1.40 |
| 12-20 00:08 | +10 | NEAR | DOWN | 0.61 | 0.78 | 1.40 |
| 12-20 00:08 | +5 | NEAR | DOWN | 0.61 | 0.69 | 0.48 |
| 12-19 23:57 | +10 stop | ZEC | UP | 0.66 | 0.77 | 0.81 |
| 12-19 23:56 | +10 stop | ETH | UP | 0.68 | 0.49 | -2.24 |
| 12-19 23:56 | +5 | ETH | UP | 0.68 | no | -6.96 |
| 12-19 23:55 | +10 stop | ZEC | DOWN | 0.52 | 0.36 | -1.95 |
| 12-19 23:55 | +10 stop | ZEC | UP | 0.63 | 0.42 | -2.45 |
| 12-19 23:53 | +5 | NEAR | DOWN | 0.70 | 0.79 | 0.63 |
| 12-19 23:53 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-19 23:53 | +15 | DOGE | DOWN | 0.65 | 0.83 | 1.54 |
| 12-19 23:53 | +10 | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-19 23:53 | +5 | DOGE | DOWN | 0.65 | 0.73 | 0.50 |
| 12-19 23:53 | +5 | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-19 23:52 | +10 stop | HYPE | UP | 0.71 | 0.82 | 0.84 |
| 12-19 23:52 | +5 | HYPE | UP | 0.71 | 0.82 | 0.84 |
| 12-19 23:52 | +10 stop | ZEC | UP | 0.66 | 0.79 | 1.02 |
| 12-19 23:51 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 12-19 23:51 | +10 | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 12-19 23:51 | +5 | NEAR | DOWN | 0.64 | 0.70 | 0.28 |
| 12-19 23:50 | +10 stop | BNB | UP | 0.57 | 0.71 | 1.07 |
| 12-19 23:50 | +5 | XRP | DOWN | 0.70 | 0.76 | 0.32 |
| 12-19 23:50 | +5 | BNB | UP | 0.70 | 0.76 | 0.32 |
| 12-19 23:48 | +10 stop | HYPE | UP | 0.63 | 0.73 | 0.69 |
| 12-19 23:48 | +5 | ETH | UP | 0.56 | 0.72 | 1.27 |
| 12-19 23:47 | +5 | ETH | DOWN | 0.52 | 0.57 | 0.14 |
| 12-19 23:46 | +10 stop | NEAR | DOWN | 0.65 | 0.76 | 0.84 |
| 12-19 23:46 | +20 | NEAR | DOWN | 0.65 | 0.86 | 1.88 |
| 12-19 23:46 | +15 | NEAR | DOWN | 0.64 | 0.79 | 1.21 |
| 12-19 23:46 | +10 | NEAR | DOWN | 0.64 | 0.76 | 0.90 |
| 12-19 23:46 | +5 | NEAR | DOWN | 0.64 | 0.71 | 0.38 |
