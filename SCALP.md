# Range-Scalp Bot

*Updated Fri Dec 25 16:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100139 | 87362 | 12777 (263) | 7 | $-26857.50 | -4.3% |
| **+10¢** | 74096 | 59135 | 14961 (321) | 8 | $-25526.66 | -5.5% |
| **+15¢** | 62003 | 45924 | 16079 (404) | 8 | $-22811.91 | -5.9% |
| **+20¢** | 55147 | 38226 | 16921 (503) | 9 | $-20554.88 | -5.9% |
| **+10¢ (15¢ stop)** | 120607 | 120247 | 360 (214) | 6 | $-43145.29 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 16:23 | +10 stop | HYPE | UP | 0.66 | open |  |
| 12-25 16:23 | +10 | HYPE | UP | 0.66 | open |  |
| 12-25 16:23 | +5 | HYPE | UP | 0.66 | 0.72 | 0.29 |
| 12-25 16:23 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-25 16:23 | +15 | ETH | UP | 0.68 | open |  |
| 12-25 16:23 | +10 stop | ZEC | UP | 0.63 | open |  |
| 12-25 16:23 | +5 | ZEC | UP | 0.63 | open |  |
| 12-25 16:22 | +10 stop | ETH | UP | 0.70 | open |  |
| 12-25 16:22 | +10 | ETH | UP | 0.70 | open |  |
| 12-25 16:22 | +5 | ETH | UP | 0.67 | open |  |
| 12-25 16:22 | +10 stop | DOGE | DOWN | 0.60 | open |  |
| 12-25 16:22 | +10 stop | SOL | DOWN | 0.51 | 0.62 | 0.75 |
| 12-25 16:21 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-25 16:21 | +10 stop | NEAR | DOWN | 0.55 | open |  |
| 12-25 16:21 | +10 stop | HYPE | UP | 0.66 | 0.77 | 0.82 |
| 12-25 16:21 | +15 | HYPE | UP | 0.66 | open |  |
| 12-25 16:21 | +10 | HYPE | UP | 0.66 | 0.77 | 0.82 |
| 12-25 16:21 | +5 | HYPE | UP | 0.66 | 0.77 | 0.82 |
| 12-25 16:21 | +10 stop | XRP | DOWN | 0.67 | 0.50 | -2.04 |
| 12-25 16:21 | +10 stop | BTC | DOWN | 0.66 | 0.49 | -2.04 |
| 12-25 16:21 | +10 | BTC | DOWN | 0.66 | open |  |
| 12-25 16:21 | +10 stop | ETH | UP | 0.52 | 0.62 | 0.65 |
| 12-25 16:21 | +20 | ETH | UP | 0.52 | open |  |
| 12-25 16:21 | +15 | ETH | UP | 0.52 | 0.69 | 1.37 |
| 12-25 16:21 | +10 | ETH | UP | 0.52 | 0.62 | 0.65 |
| 12-25 16:21 | +5 | ETH | UP | 0.52 | 0.58 | 0.24 |
| 12-25 16:20 | +10 stop | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-25 16:20 | +10 stop | BNB | UP | 0.69 | 0.84 | 1.25 |
| 12-25 16:20 | +20 | BNB | UP | 0.69 | open |  |
| 12-25 16:20 | +15 | BNB | UP | 0.69 | 0.84 | 1.25 |
| 12-25 16:20 | +10 | BNB | UP | 0.69 | 0.84 | 1.25 |
| 12-25 16:20 | +5 | BNB | UP | 0.69 | 0.76 | 0.42 |
| 12-25 16:20 | +10 stop | DOGE | UP | 0.53 | 0.38 | -1.85 |
| 12-25 16:20 | +15 | DOGE | UP | 0.53 | open |  |
| 12-25 16:20 | +10 | DOGE | UP | 0.53 | open |  |
| 12-25 16:20 | +5 | DOGE | UP | 0.53 | 0.58 | 0.14 |
| 12-25 16:20 | +10 stop | NEAR | UP | 0.62 | 0.47 | -1.85 |
| 12-25 16:20 | +20 | NEAR | UP | 0.62 | open |  |
| 12-25 16:20 | +15 | NEAR | UP | 0.63 | open |  |
| 12-25 16:20 | +10 | NEAR | UP | 0.63 | open |  |
