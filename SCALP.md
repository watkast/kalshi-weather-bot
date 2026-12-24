# Range-Scalp Bot

*Updated Thu Dec 24 12:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98696 | 86116 | 12580 (253) | 3 | $-26448.10 | -4.3% |
| **+10¢** | 73033 | 58297 | 14736 (309) | 4 | $-25153.13 | -5.5% |
| **+15¢** | 61141 | 45298 | 15843 (393) | 6 | $-22473.80 | -5.9% |
| **+20¢** | 54365 | 37696 | 16669 (487) | 6 | $-20289.18 | -6.0% |
| **+10¢ (15¢ stop)** | 119004 | 118661 | 343 (203) | 4 | $-42765.35 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 12:32 | +10 stop | BNB | UP | 0.51 | 0.62 | 0.75 |
| 12-24 12:32 | +20 | BNB | UP | 0.51 | open |  |
| 12-24 12:32 | +15 | BNB | UP | 0.51 | open |  |
| 12-24 12:32 | +10 | BNB | UP | 0.51 | 0.62 | 0.75 |
| 12-24 12:32 | +5 | BNB | UP | 0.51 | 0.62 | 0.75 |
| 12-24 12:31 | +10 stop | DOGE | UP | 0.61 | open |  |
| 12-24 12:31 | +20 | DOGE | UP | 0.61 | open |  |
| 12-24 12:31 | +15 | DOGE | UP | 0.61 | open |  |
| 12-24 12:31 | +10 | DOGE | UP | 0.61 | open |  |
| 12-24 12:31 | +5 | DOGE | UP | 0.61 | open |  |
| 12-24 12:31 | +10 stop | ZEC | DOWN | 0.69 | open |  |
| 12-24 12:31 | +20 | ZEC | DOWN | 0.69 | open |  |
| 12-24 12:31 | +15 | ZEC | DOWN | 0.69 | open |  |
| 12-24 12:31 | +10 | ZEC | DOWN | 0.69 | open |  |
| 12-24 12:31 | +5 | ZEC | DOWN | 0.69 | open |  |
| 12-24 12:31 | +10 stop | SOL | DOWN | 0.52 | open |  |
| 12-24 12:31 | +20 | SOL | DOWN | 0.52 | open |  |
| 12-24 12:31 | +15 | SOL | DOWN | 0.52 | open |  |
| 12-24 12:31 | +10 | SOL | DOWN | 0.52 | open |  |
| 12-24 12:31 | +5 | SOL | DOWN | 0.52 | 0.57 | 0.14 |
| 12-24 12:31 | +10 stop | XRP | DOWN | 0.47 | 0.58 | 0.74 |
| 12-24 12:31 | +20 | XRP | DOWN | 0.47 | open |  |
| 12-24 12:31 | +15 | XRP | DOWN | 0.47 | open |  |
| 12-24 12:31 | +10 | XRP | DOWN | 0.47 | 0.58 | 0.74 |
| 12-24 12:31 | +5 | XRP | DOWN | 0.47 | 0.58 | 0.74 |
| 12-24 12:31 | +10 stop | HYPE | DOWN | 0.57 | open |  |
| 12-24 12:31 | +20 | HYPE | DOWN | 0.58 | open |  |
| 12-24 12:31 | +15 | HYPE | DOWN | 0.57 | open |  |
| 12-24 12:31 | +10 | HYPE | DOWN | 0.57 | open |  |
| 12-24 12:31 | +5 | HYPE | DOWN | 0.57 | open |  |
| 12-24 12:29 | +5 | SOL | UP | 0.08 | 0.57 | 4.70 |
| 12-24 12:27 | +10 stop | NEAR | DOWN | 0.52 | 0.87 | 3.24 |
| 12-24 12:27 | +10 | NEAR | DOWN | 0.52 | 0.87 | 3.24 |
| 12-24 12:27 | +5 | SOL | UP | 0.64 | 0.72 | 0.48 |
| 12-24 12:27 | +10 stop | BNB | UP | 0.62 | 0.84 | 1.93 |
| 12-24 12:27 | +20 | BNB | UP | 0.63 | 0.84 | 1.83 |
| 12-24 12:27 | +15 | BNB | UP | 0.63 | 0.84 | 1.83 |
| 12-24 12:27 | +10 | BNB | UP | 0.63 | 0.84 | 1.83 |
| 12-24 12:27 | +5 | BNB | UP | 0.63 | 0.84 | 1.83 |
| 12-24 12:27 | +10 stop | SOL | UP | 0.71 | 0.03 | -6.94 |
