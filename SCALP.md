# Range-Scalp Bot

*Updated Sun Dec 20 07:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92834 | 80976 | 11858 (241) | 1 | $-24956.60 | -4.3% |
| **+10¢** | 68833 | 54960 | 13873 (298) | 3 | $-23556.67 | -5.4% |
| **+15¢** | 57613 | 42683 | 14930 (381) | 3 | $-21131.29 | -5.8% |
| **+20¢** | 51246 | 35549 | 15697 (465) | 3 | $-19039.81 | -5.9% |
| **+10¢ (15¢ stop)** | 112248 | 111925 | 323 (194) | 3 | $-40626.07 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 07:07 | +5 | NEAR | DOWN | 0.66 | open |  |
| 12-20 07:04 | +10 stop | NEAR | DOWN | 0.63 | open |  |
| 12-20 07:04 | +10 | NEAR | DOWN | 0.63 | open |  |
| 12-20 07:04 | +5 | NEAR | DOWN | 0.63 | 0.70 | 0.38 |
| 12-20 07:03 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-20 07:02 | +5 | NEAR | DOWN | 0.59 | 0.66 | 0.37 |
| 12-20 07:02 | +10 stop | SOL | DOWN | 0.67 | open |  |
| 12-20 07:02 | +20 | SOL | DOWN | 0.67 | open |  |
| 12-20 07:02 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-20 07:02 | +10 | SOL | DOWN | 0.67 | open |  |
| 12-20 07:02 | +5 | SOL | DOWN | 0.67 | 0.72 | 0.19 |
| 12-20 07:02 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-20 07:01 | +10 stop | DOGE | DOWN | 0.64 | open |  |
| 12-20 07:01 | +20 | DOGE | DOWN | 0.64 | open |  |
| 12-20 07:01 | +15 | DOGE | DOWN | 0.64 | open |  |
| 12-20 07:01 | +10 | DOGE | DOWN | 0.64 | open |  |
| 12-20 07:01 | +5 | DOGE | DOWN | 0.64 | 0.70 | 0.28 |
| 12-20 07:01 | +10 stop | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-20 07:01 | +20 | HYPE | DOWN | 0.64 | 0.85 | 1.84 |
| 12-20 07:01 | +15 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-20 07:01 | +10 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-20 07:01 | +5 | HYPE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-20 07:01 | +10 stop | NEAR | DOWN | 0.60 | 0.73 | 0.99 |
| 12-20 07:01 | +20 | NEAR | DOWN | 0.60 | open |  |
| 12-20 07:01 | +15 | NEAR | DOWN | 0.60 | open |  |
| 12-20 07:01 | +10 | NEAR | DOWN | 0.60 | 0.73 | 0.99 |
| 12-20 07:01 | +5 | NEAR | DOWN | 0.60 | 0.69 | 0.58 |
| 12-20 06:55 | +10 stop | NEAR | UP | 0.38 | 0.57 | 1.55 |
| 12-20 06:51 | +10 stop | SOL | DOWN | 0.71 | 0.84 | 1.05 |
| 12-20 06:50 | +10 stop | BTC | DOWN | 0.62 | 0.79 | 1.41 |
| 12-20 06:50 | +10 stop | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 12-20 06:50 | +10 stop | XRP | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 06:50 | +5 | XRP | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 06:50 | +10 stop | NEAR | UP | 0.61 | 0.41 | -2.34 |
| 12-20 06:50 | +5 | BNB | DOWN | 0.68 | 0.74 | 0.30 |
| 12-20 06:49 | +10 stop | ZEC | UP | 0.60 | 0.40 | -2.34 |
| 12-20 06:49 | +15 | ZEC | UP | 0.60 | no | -6.17 |
| 12-20 06:49 | +10 | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 12-20 06:49 | +5 | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 12-20 06:49 | +10 stop | SOL | UP | 0.69 | 0.43 | -2.93 |
