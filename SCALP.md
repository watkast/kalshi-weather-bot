# Range-Scalp Bot

*Updated Sat Dec 19 01:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90752 | 79171 | 11581 (235) | 3 | $-24324.30 | -4.3% |
| **+10¢** | 67292 | 53742 | 13550 (292) | 3 | $-22897.39 | -5.4% |
| **+15¢** | 56343 | 41761 | 14582 (372) | 3 | $-20533.94 | -5.8% |
| **+20¢** | 50131 | 34801 | 15330 (456) | 5 | $-18428.07 | -5.9% |
| **+10¢ (15¢ stop)** | 109752 | 109443 | 309 (188) | 0 | $-39810.91 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 01:11 | +10 stop | NEAR | UP | 0.68 | 0.85 | 1.45 |
| 12-19 01:11 | +10 stop | ETH | UP | 0.62 | 0.79 | 1.41 |
| 12-19 01:10 | +5 | BNB | UP | 0.56 | 0.64 | 0.45 |
| 12-19 01:10 | +10 stop | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-19 01:10 | +20 | XRP | DOWN | 0.59 | open |  |
| 12-19 01:10 | +15 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-19 01:10 | +10 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-19 01:10 | +5 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-19 01:10 | +10 stop | BTC | UP | 0.70 | 0.52 | -2.13 |
| 12-19 01:10 | +10 | BTC | UP | 0.71 | open |  |
| 12-19 01:10 | +5 | BTC | UP | 0.71 | open |  |
| 12-19 01:10 | +5 | ETH | UP | 0.61 | 0.79 | 1.51 |
| 12-19 01:10 | +10 stop | ETH | UP | 0.54 | 0.64 | 0.65 |
| 12-19 01:10 | +10 | ETH | UP | 0.55 | 0.79 | 2.10 |
| 12-19 01:10 | +10 stop | BNB | UP | 0.51 | 0.64 | 0.95 |
| 12-19 01:10 | +20 | BNB | UP | 0.51 | open |  |
| 12-19 01:10 | +15 | BNB | UP | 0.51 | 0.66 | 1.16 |
| 12-19 01:10 | +10 | BNB | UP | 0.51 | 0.64 | 0.95 |
| 12-19 01:10 | +5 | BNB | UP | 0.48 | 0.55 | 0.30 |
| 12-19 01:10 | +10 stop | NEAR | DOWN | 0.65 | 0.33 | -3.52 |
| 12-19 01:10 | +20 | NEAR | DOWN | 0.65 | open |  |
| 12-19 01:10 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-19 01:10 | +10 | NEAR | DOWN | 0.64 | open |  |
| 12-19 01:10 | +5 | NEAR | DOWN | 0.63 | open |  |
| 12-19 01:09 | +10 stop | DOGE | UP | 0.66 | 0.83 | 1.44 |
| 12-19 01:08 | +10 stop | BTC | DOWN | 0.65 | 0.42 | -2.64 |
| 12-19 01:08 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-19 01:07 | +10 stop | DOGE | DOWN | 0.58 | 0.41 | -2.05 |
| 12-19 01:07 | +5 | DOGE | DOWN | 0.58 | open |  |
| 12-19 01:06 | +10 stop | ETH | DOWN | 0.62 | 0.32 | -3.33 |
| 12-19 01:05 | +10 stop | BTC | UP | 0.62 | 0.43 | -2.25 |
| 12-19 01:05 | +10 | BTC | UP | 0.58 | 0.72 | 1.07 |
| 12-19 01:05 | +5 | BTC | UP | 0.58 | 0.72 | 1.07 |
| 12-19 01:04 | +5 | ETH | UP | 0.63 | 0.69 | 0.28 |
| 12-19 01:04 | +5 | ETH | UP | 0.53 | 0.59 | 0.25 |
| 12-19 01:04 | +10 stop | DOGE | UP | 0.55 | 0.71 | 1.27 |
| 12-19 01:04 | +5 | DOGE | UP | 0.57 | 0.71 | 1.07 |
| 12-19 01:03 | +5 | XRP | DOWN | 0.60 | 0.69 | 0.58 |
| 12-19 01:03 | +5 | NEAR | DOWN | 0.66 | 0.73 | 0.40 |
| 12-19 01:03 | +10 stop | NEAR | DOWN | 0.63 | 0.73 | 0.69 |
