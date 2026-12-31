# Range-Scalp Bot

*Updated Thu Dec 31 21:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108666 | 94809 | 13857 (285) | 3 | $-29136.30 | -4.3% |
| **+10¢** | 80324 | 64077 | 16247 (356) | 3 | $-27783.82 | -5.5% |
| **+15¢** | 67159 | 49694 | 17465 (448) | 5 | $-24953.70 | -5.9% |
| **+20¢** | 59753 | 41391 | 18362 (551) | 6 | $-22383.57 | -6.0% |
| **+10¢ (15¢ stop)** | 130608 | 130218 | 390 (235) | 4 | $-46178.82 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 21:32 | +5 | ZEC | UP | 0.67 | 0.72 | 0.19 |
| 12-31 21:31 | +10 stop | DOGE | DOWN | 0.53 | open |  |
| 12-31 21:31 | +20 | DOGE | DOWN | 0.53 | open |  |
| 12-31 21:31 | +15 | DOGE | DOWN | 0.53 | open |  |
| 12-31 21:31 | +10 | DOGE | DOWN | 0.53 | open |  |
| 12-31 21:31 | +5 | DOGE | DOWN | 0.51 | open |  |
| 12-31 21:31 | +10 stop | HYPE | DOWN | 0.58 | open |  |
| 12-31 21:31 | +20 | HYPE | DOWN | 0.58 | open |  |
| 12-31 21:31 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-31 21:31 | +10 | HYPE | DOWN | 0.58 | open |  |
| 12-31 21:31 | +5 | HYPE | DOWN | 0.57 | open |  |
| 12-31 21:31 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-31 21:31 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-31 21:31 | +15 | SOL | DOWN | 0.63 | open |  |
| 12-31 21:31 | +10 | SOL | DOWN | 0.63 | open |  |
| 12-31 21:31 | +5 | SOL | DOWN | 0.63 | open |  |
| 12-31 21:30 | +10 stop | BNB | UP | 0.61 | 0.74 | 0.99 |
| 12-31 21:30 | +20 | BNB | UP | 0.61 | open |  |
| 12-31 21:30 | +15 | BNB | UP | 0.61 | open |  |
| 12-31 21:30 | +10 | BNB | UP | 0.61 | 0.74 | 0.99 |
| 12-31 21:30 | +5 | BNB | UP | 0.61 | 0.70 | 0.58 |
| 12-31 21:30 | +10 stop | NEAR | UP | 0.55 | open |  |
| 12-31 21:30 | +20 | NEAR | UP | 0.55 | open |  |
| 12-31 21:30 | +15 | NEAR | UP | 0.55 | open |  |
| 12-31 21:30 | +10 | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-31 21:30 | +5 | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-31 21:30 | +10 stop | ZEC | UP | 0.57 | 0.72 | 1.17 |
| 12-31 21:30 | +20 | ZEC | UP | 0.57 | open |  |
| 12-31 21:30 | +15 | ZEC | UP | 0.57 | 0.72 | 1.17 |
| 12-31 21:30 | +10 | ZEC | UP | 0.57 | 0.72 | 1.17 |
| 12-31 21:30 | +5 | ZEC | UP | 0.57 | 0.62 | 0.15 |
| 12-31 21:19 | +10 stop | NEAR | UP | 0.60 | 0.70 | 0.68 |
| 12-31 21:19 | +10 stop | BTC | UP | 0.67 | 0.77 | 0.71 |
| 12-31 21:19 | +15 | BTC | UP | 0.67 | 0.87 | 1.76 |
| 12-31 21:19 | +10 | BTC | UP | 0.69 | 0.87 | 1.57 |
| 12-31 21:19 | +5 | BTC | UP | 0.69 | 0.77 | 0.52 |
| 12-31 21:18 | +5 | HYPE | UP | 0.56 | 0.70 | 1.07 |
| 12-31 21:18 | +10 stop | NEAR | DOWN | 0.56 | 0.38 | -2.15 |
| 12-31 21:18 | +20 | NEAR | DOWN | 0.57 | yes | -5.88 |
| 12-31 21:18 | +15 | NEAR | DOWN | 0.58 | yes | -5.98 |
