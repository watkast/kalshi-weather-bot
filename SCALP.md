# Range-Scalp Bot

*Updated Tue Dec 22 17:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96143 | 83867 | 12276 (251) | 3 | $-25837.57 | -4.3% |
| **+10¢** | 71175 | 56813 | 14362 (307) | 3 | $-24479.08 | -5.5% |
| **+15¢** | 59572 | 44122 | 15450 (391) | 3 | $-21953.01 | -5.9% |
| **+20¢** | 52966 | 36715 | 16251 (481) | 4 | $-19829.39 | -6.0% |
| **+10¢ (15¢ stop)** | 116039 | 115697 | 342 (203) | 4 | $-41897.88 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 17:05 | +10 stop | BNB | DOWN | 0.68 | open |  |
| 12-22 17:05 | +10 | BNB | DOWN | 0.68 | open |  |
| 12-22 17:05 | +5 | BNB | DOWN | 0.68 | open |  |
| 12-22 17:05 | +5 | NEAR | DOWN | 0.68 | open |  |
| 12-22 17:04 | +10 stop | NEAR | DOWN | 0.60 | open |  |
| 12-22 17:04 | +20 | NEAR | DOWN | 0.60 | open |  |
| 12-22 17:04 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-22 17:04 | +10 | NEAR | DOWN | 0.61 | open |  |
| 12-22 17:04 | +5 | NEAR | DOWN | 0.61 | 0.68 | 0.37 |
| 12-22 17:04 | +10 stop | ZEC | DOWN | 0.71 | open |  |
| 12-22 17:04 | +5 | ZEC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-22 17:04 | +10 stop | HYPE | DOWN | 0.64 | open |  |
| 12-22 17:04 | +10 stop | DOGE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-22 17:04 | +15 | DOGE | DOWN | 0.67 | 0.83 | 1.34 |
| 12-22 17:04 | +10 | DOGE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-22 17:04 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-22 17:03 | +5 | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 12-22 17:03 | +5 | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-22 17:02 | +10 stop | HYPE | UP | 0.57 | 0.40 | -2.05 |
| 12-22 17:02 | +20 | HYPE | UP | 0.57 | open |  |
| 12-22 17:02 | +15 | HYPE | UP | 0.57 | open |  |
| 12-22 17:02 | +10 | HYPE | UP | 0.57 | open |  |
| 12-22 17:02 | +5 | HYPE | UP | 0.57 | open |  |
| 12-22 17:01 | +10 stop | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-22 17:01 | +20 | ZEC | DOWN | 0.61 | open |  |
| 12-22 17:01 | +15 | ZEC | DOWN | 0.61 | 0.79 | 1.51 |
| 12-22 17:01 | +10 | ZEC | DOWN | 0.61 | 0.79 | 1.47 |
| 12-22 17:01 | +5 | ZEC | DOWN | 0.61 | 0.69 | 0.44 |
| 12-22 17:01 | +10 stop | BNB | DOWN | 0.67 | 0.81 | 1.13 |
| 12-22 17:01 | +20 | BNB | DOWN | 0.67 | open |  |
| 12-22 17:01 | +15 | BNB | DOWN | 0.67 | open |  |
| 12-22 17:01 | +10 | BNB | DOWN | 0.67 | 0.81 | 1.13 |
| 12-22 17:01 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-22 17:01 | +10 stop | DOGE | DOWN | 0.55 | 0.72 | 1.40 |
| 12-22 17:01 | +20 | DOGE | DOWN | 0.55 | 0.76 | 1.82 |
| 12-22 17:01 | +15 | DOGE | DOWN | 0.55 | 0.72 | 1.40 |
| 12-22 17:01 | +10 | DOGE | DOWN | 0.55 | 0.72 | 1.40 |
| 12-22 17:01 | +5 | DOGE | DOWN | 0.55 | 0.72 | 1.38 |
| 12-22 17:01 | +10 stop | SOL | DOWN | 0.59 | 0.78 | 1.60 |
| 12-22 17:01 | +20 | SOL | DOWN | 0.59 | 0.80 | 1.81 |
