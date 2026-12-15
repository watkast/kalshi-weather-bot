# Range-Scalp Bot

*Updated Tue Dec 15 09:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86608 | 75532 | 11076 (217) | 4 | $-23451.14 | -4.3% |
| **+10¢** | 64306 | 51350 | 12956 (271) | 5 | $-22089.91 | -5.5% |
| **+15¢** | 53831 | 39878 | 13953 (343) | 5 | $-19976.57 | -5.9% |
| **+20¢** | 47903 | 33222 | 14681 (422) | 4 | $-18085.27 | -6.0% |
| **+10¢ (15¢ stop)** | 104988 | 104700 | 288 (175) | 1 | $-38359.30 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 09:56 | +5 | ZEC | DOWN | 0.42 | open |  |
| 12-15 09:55 | +10 stop | ZEC | DOWN | 0.56 | open |  |
| 12-15 09:55 | +20 | ZEC | DOWN | 0.56 | open |  |
| 12-15 09:55 | +15 | ZEC | DOWN | 0.56 | open |  |
| 12-15 09:55 | +10 | ZEC | DOWN | 0.57 | open |  |
| 12-15 09:55 | +5 | ZEC | DOWN | 0.57 | 0.64 | 0.35 |
| 12-15 09:53 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-15 09:53 | +20 | HYPE | DOWN | 0.48 | 0.78 | 2.69 |
| 12-15 09:52 | +10 stop | HYPE | DOWN | 0.59 | 0.78 | 1.60 |
| 12-15 09:52 | +10 stop | NEAR | UP | 0.65 | 0.48 | -2.08 |
| 12-15 09:52 | +10 | NEAR | UP | 0.65 | open |  |
| 12-15 09:52 | +5 | NEAR | UP | 0.65 | 0.73 | 0.46 |
| 12-15 09:51 | +10 stop | DOGE | UP | 0.60 | 0.42 | -2.15 |
| 12-15 09:51 | +10 stop | HYPE | DOWN | 0.46 | 0.57 | 0.74 |
| 12-15 09:50 | +10 stop | DOGE | DOWN | 0.42 | 0.55 | 0.94 |
| 12-15 09:49 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-15 09:47 | +10 stop | DOGE | UP | 0.69 | 0.52 | -2.03 |
| 12-15 09:47 | +20 | DOGE | UP | 0.69 | open |  |
| 12-15 09:47 | +15 | DOGE | UP | 0.69 | open |  |
| 12-15 09:47 | +10 | DOGE | UP | 0.69 | open |  |
| 12-15 09:47 | +5 | DOGE | UP | 0.69 | open |  |
| 12-15 09:47 | +10 stop | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 12-15 09:47 | +20 | NEAR | UP | 0.61 | open |  |
| 12-15 09:47 | +15 | NEAR | UP | 0.61 | open |  |
| 12-15 09:47 | +10 | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 12-15 09:47 | +5 | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 12-15 09:47 | +10 stop | SOL | UP | 0.62 | 0.42 | -2.35 |
| 12-15 09:47 | +20 | SOL | UP | 0.62 | open |  |
| 12-15 09:47 | +15 | SOL | UP | 0.62 | open |  |
| 12-15 09:47 | +10 | SOL | UP | 0.62 | open |  |
| 12-15 09:47 | +5 | SOL | UP | 0.63 | open |  |
| 12-15 09:47 | +10 stop | HYPE | UP | 0.65 | 0.41 | -2.73 |
| 12-15 09:47 | +15 | HYPE | UP | 0.65 | open |  |
| 12-15 09:47 | +10 | HYPE | UP | 0.64 | open |  |
| 12-15 09:47 | +5 | HYPE | UP | 0.65 | open |  |
| 12-15 09:46 | +10 stop | HYPE | DOWN | 0.41 | 0.57 | 1.25 |
| 12-15 09:46 | +20 | HYPE | DOWN | 0.41 | 0.67 | 2.27 |
| 12-15 09:46 | +15 | HYPE | DOWN | 0.41 | 0.57 | 1.25 |
| 12-15 09:46 | +10 | HYPE | DOWN | 0.41 | 0.57 | 1.25 |
| 12-15 09:46 | +5 | HYPE | DOWN | 0.41 | 0.57 | 1.25 |
