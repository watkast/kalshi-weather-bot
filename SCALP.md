# Range-Scalp Bot

*Updated Thu Dec 17 10:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88235 | 76939 | 11296 (229) | 1 | $-23873.81 | -4.3% |
| **+10¢** | 65488 | 52288 | 13200 (284) | 1 | $-22422.77 | -5.4% |
| **+15¢** | 54815 | 40606 | 14209 (360) | 1 | $-20198.03 | -5.9% |
| **+20¢** | 48781 | 33833 | 14948 (441) | 1 | $-18251.08 | -6.0% |
| **+10¢ (15¢ stop)** | 106815 | 106512 | 303 (185) | 1 | $-38829.69 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 10:16 | +10 stop | XRP | UP | 0.66 | open |  |
| 12-17 10:16 | +20 | XRP | UP | 0.66 | open |  |
| 12-17 10:16 | +15 | XRP | UP | 0.66 | open |  |
| 12-17 10:16 | +10 | XRP | UP | 0.66 | open |  |
| 12-17 10:16 | +5 | XRP | UP | 0.66 | open |  |
| 12-17 10:10 | +10 stop | XRP | UP | 0.68 | 0.87 | 1.66 |
| 12-17 10:09 | +10 stop | DOGE | UP | 0.68 | 0.83 | 1.24 |
| 12-17 10:08 | +10 stop | HYPE | DOWN | 0.51 | 0.66 | 1.16 |
| 12-17 10:08 | +10 stop | ZEC | UP | 0.61 | 0.74 | 1.00 |
| 12-17 10:07 | +10 stop | DOGE | DOWN | 0.69 | 0.41 | -3.12 |
| 12-17 10:07 | +10 stop | NEAR | DOWN | 0.61 | 0.26 | -3.81 |
| 12-17 10:07 | +10 stop | XRP | UP | 0.66 | 0.77 | 0.78 |
| 12-17 10:06 | +10 stop | ZEC | DOWN | 0.60 | 0.45 | -1.85 |
| 12-17 10:05 | +10 stop | HYPE | UP | 0.64 | 0.48 | -1.95 |
| 12-17 10:05 | +10 stop | DOGE | DOWN | 0.70 | 0.54 | -1.93 |
| 12-17 10:05 | +15 | DOGE | DOWN | 0.70 | yes | -7.15 |
| 12-17 10:05 | +10 | DOGE | DOWN | 0.70 | yes | -7.15 |
| 12-17 10:05 | +5 | DOGE | DOWN | 0.70 | yes | -7.15 |
| 12-17 10:05 | +10 stop | NEAR | DOWN | 0.53 | 0.66 | 0.98 |
| 12-17 10:04 | +5 | DOGE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-17 10:04 | +10 stop | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-17 10:04 | +20 | BNB | UP | 0.61 | 0.84 | 2.03 |
| 12-17 10:04 | +15 | BNB | UP | 0.61 | 0.84 | 2.03 |
| 12-17 10:04 | +10 | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-17 10:04 | +5 | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-17 10:04 | +5 | SOL | UP | 0.53 | 0.59 | 0.25 |
| 12-17 10:03 | +10 stop | ZEC | DOWN | 0.64 | 0.47 | -2.02 |
| 12-17 10:03 | +10 | ZEC | DOWN | 0.64 | yes | -6.54 |
| 12-17 10:02 | +10 stop | DOGE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-17 10:02 | +20 | DOGE | DOWN | 0.57 | yes | -5.88 |
| 12-17 10:02 | +15 | DOGE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-17 10:02 | +10 | DOGE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-17 10:02 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 12-17 10:02 | +5 | ZEC | DOWN | 0.66 | yes | -6.76 |
| 12-17 10:02 | +10 stop | XRP | UP | 0.57 | 0.68 | 0.76 |
| 12-17 10:02 | +10 stop | NEAR | UP | 0.58 | 0.43 | -1.86 |
| 12-17 10:02 | +20 | NEAR | UP | 0.58 | 0.79 | 1.80 |
| 12-17 10:02 | +15 | NEAR | UP | 0.58 | 0.73 | 1.18 |
| 12-17 10:02 | +10 | NEAR | UP | 0.58 | 0.73 | 1.18 |
| 12-17 10:02 | +5 | NEAR | UP | 0.58 | 0.73 | 1.18 |
