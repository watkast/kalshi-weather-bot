# Range-Scalp Bot

*Updated Thu Dec 17 17:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88628 | 77292 | 11336 (229) | 4 | $-23933.47 | -4.3% |
| **+10¢** | 65756 | 52507 | 13249 (284) | 7 | $-22490.57 | -5.4% |
| **+15¢** | 55045 | 40787 | 14258 (361) | 7 | $-20207.04 | -5.9% |
| **+20¢** | 48987 | 33993 | 14994 (442) | 7 | $-18195.34 | -5.9% |
| **+10¢ (15¢ stop)** | 107295 | 106991 | 304 (185) | 3 | $-39056.70 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 17:38 | +10 stop | ETH | DOWN | 0.62 | open |  |
| 12-17 17:37 | +10 stop | NEAR | UP | 0.69 | open |  |
| 12-17 17:37 | +20 | NEAR | UP | 0.69 | open |  |
| 12-17 17:37 | +15 | NEAR | UP | 0.69 | open |  |
| 12-17 17:37 | +10 | NEAR | UP | 0.69 | open |  |
| 12-17 17:37 | +5 | NEAR | UP | 0.69 | 0.76 | 0.42 |
| 12-17 17:37 | +10 stop | BTC | DOWN | 0.59 | 0.34 | -2.83 |
| 12-17 17:37 | +10 stop | DOGE | DOWN | 0.63 | 0.42 | -2.41 |
| 12-17 17:37 | +5 | DOGE | DOWN | 0.63 | open |  |
| 12-17 17:37 | +5 | ETH | DOWN | 0.63 | 0.71 | 0.48 |
| 12-17 17:37 | +20 | SOL | UP | 0.71 | open |  |
| 12-17 17:37 | +5 | SOL | UP | 0.71 | 0.79 | 0.53 |
| 12-17 17:35 | +5 | XRP | UP | 0.69 | 0.79 | 0.73 |
| 12-17 17:35 | +10 | BTC | UP | 0.70 | open |  |
| 12-17 17:35 | +5 | BTC | UP | 0.70 | open |  |
| 12-17 17:35 | +5 | DOGE | DOWN | 0.55 | 0.63 | 0.45 |
| 12-17 17:34 | +10 stop | HYPE | DOWN | 0.53 | 0.71 | 1.47 |
| 12-17 17:34 | +10 stop | SOL | UP | 0.71 | open |  |
| 12-17 17:34 | +15 | SOL | UP | 0.71 | open |  |
| 12-17 17:34 | +10 | SOL | UP | 0.71 | open |  |
| 12-17 17:34 | +5 | SOL | UP | 0.71 | 0.79 | 0.53 |
| 12-17 17:33 | +10 stop | XRP | UP | 0.64 | 0.79 | 1.19 |
| 12-17 17:33 | +15 | XRP | UP | 0.64 | 0.80 | 1.29 |
| 12-17 17:33 | +10 | XRP | UP | 0.64 | 0.79 | 1.19 |
| 12-17 17:33 | +5 | XRP | UP | 0.64 | 0.74 | 0.67 |
| 12-17 17:33 | +10 stop | NEAR | UP | 0.67 | 0.78 | 0.81 |
| 12-17 17:33 | +15 | NEAR | UP | 0.67 | 0.82 | 1.23 |
| 12-17 17:33 | +10 | NEAR | UP | 0.67 | 0.78 | 0.81 |
| 12-17 17:33 | +5 | NEAR | UP | 0.67 | 0.78 | 0.81 |
| 12-17 17:33 | +10 stop | BTC | UP | 0.63 | 0.42 | -2.45 |
| 12-17 17:33 | +10 stop | BNB | UP | 0.60 | 0.45 | -1.85 |
| 12-17 17:33 | +10 | BNB | UP | 0.59 | open |  |
| 12-17 17:33 | +5 | BNB | UP | 0.63 | open |  |
| 12-17 17:33 | +5 | DOGE | UP | 0.57 | 0.62 | 0.15 |
| 12-17 17:32 | +10 stop | HYPE | UP | 0.67 | 0.44 | -2.64 |
| 12-17 17:32 | +20 | HYPE | UP | 0.68 | open |  |
| 12-17 17:32 | +15 | HYPE | UP | 0.68 | open |  |
| 12-17 17:32 | +10 | HYPE | UP | 0.68 | open |  |
| 12-17 17:32 | +5 | HYPE | UP | 0.68 | open |  |
| 12-17 17:32 | +5 | XRP | UP | 0.61 | 0.69 | 0.48 |
