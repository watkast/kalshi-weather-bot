# Range-Scalp Bot

*Updated Fri Dec 25 19:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100402 | 87599 | 12803 (263) | 2 | $-26880.31 | -4.3% |
| **+10¢** | 74277 | 59286 | 14991 (321) | 4 | $-25546.83 | -5.5% |
| **+15¢** | 62153 | 46045 | 16108 (404) | 4 | $-22794.94 | -5.8% |
| **+20¢** | 55278 | 38322 | 16956 (503) | 4 | $-20560.77 | -5.9% |
| **+10¢ (15¢ stop)** | 120928 | 120568 | 360 (214) | 3 | $-43250.12 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 19:38 | +5 | BNB | UP | 0.66 | open |  |
| 12-25 19:37 | +10 stop | BNB | UP | 0.62 | open |  |
| 12-25 19:37 | +15 | BNB | UP | 0.62 | open |  |
| 12-25 19:37 | +10 | BNB | UP | 0.61 | open |  |
| 12-25 19:37 | +5 | BNB | UP | 0.61 | 0.66 | 0.17 |
| 12-25 19:36 | +5 | HYPE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-25 19:36 | +10 stop | HYPE | DOWN | 0.71 | open |  |
| 12-25 19:36 | +10 stop | ZEC | UP | 0.71 | 0.54 | -2.03 |
| 12-25 19:36 | +15 | ZEC | UP | 0.71 | open |  |
| 12-25 19:36 | +10 | ZEC | UP | 0.71 | open |  |
| 12-25 19:36 | +5 | ZEC | UP | 0.71 | open |  |
| 12-25 19:35 | +5 | HYPE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-25 19:34 | +10 stop | XRP | UP | 0.71 | open |  |
| 12-25 19:34 | +20 | XRP | UP | 0.71 | open |  |
| 12-25 19:34 | +15 | XRP | UP | 0.71 | open |  |
| 12-25 19:34 | +10 | XRP | UP | 0.71 | open |  |
| 12-25 19:34 | +5 | XRP | UP | 0.71 | 0.79 | 0.53 |
| 12-25 19:33 | +10 stop | BNB | UP | 0.67 | 0.82 | 1.23 |
| 12-25 19:33 | +20 | BNB | UP | 0.67 | open |  |
| 12-25 19:33 | +15 | BNB | UP | 0.67 | 0.82 | 1.23 |
| 12-25 19:33 | +10 | BNB | UP | 0.67 | 0.82 | 1.23 |
| 12-25 19:33 | +5 | BNB | UP | 0.67 | 0.82 | 1.23 |
| 12-25 19:33 | +10 stop | NEAR | UP | 0.68 | 0.81 | 1.03 |
| 12-25 19:33 | +15 | NEAR | UP | 0.68 | 0.85 | 1.45 |
| 12-25 19:33 | +10 | NEAR | UP | 0.68 | 0.81 | 1.03 |
| 12-25 19:33 | +5 | NEAR | UP | 0.68 | 0.74 | 0.30 |
| 12-25 19:33 | +5 | ZEC | UP | 0.59 | 0.66 | 0.37 |
| 12-25 19:33 | +5 | SOL | UP | 0.64 | 0.69 | 0.18 |
| 12-25 19:32 | +5 | HYPE | DOWN | 0.55 | 0.61 | 0.25 |
| 12-25 19:32 | +10 stop | NEAR | UP | 0.62 | 0.74 | 0.89 |
| 12-25 19:32 | +10 | NEAR | UP | 0.62 | 0.74 | 0.89 |
| 12-25 19:32 | +5 | NEAR | UP | 0.62 | 0.71 | 0.58 |
| 12-25 19:31 | +10 stop | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-25 19:31 | +20 | ETH | UP | 0.69 | 0.89 | 1.78 |
| 12-25 19:31 | +15 | ETH | UP | 0.69 | 0.86 | 1.46 |
| 12-25 19:31 | +10 | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-25 19:31 | +5 | ETH | UP | 0.69 | 0.76 | 0.42 |
| 12-25 19:31 | +10 stop | SOL | UP | 0.61 | 0.71 | 0.68 |
| 12-25 19:31 | +20 | SOL | UP | 0.61 | 0.81 | 1.72 |
| 12-25 19:31 | +15 | SOL | UP | 0.61 | 0.78 | 1.40 |
