# Range-Scalp Bot

*Updated Fri Dec 18 07:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89589 | 78133 | 11456 (230) | 1 | $-24180.51 | -4.3% |
| **+10¢** | 66462 | 53068 | 13394 (286) | 1 | $-22736.43 | -5.4% |
| **+15¢** | 55641 | 41232 | 14409 (363) | 1 | $-20404.98 | -5.8% |
| **+20¢** | 49510 | 34362 | 15148 (445) | 2 | $-18328.58 | -5.9% |
| **+10¢ (15¢ stop)** | 108397 | 108092 | 305 (185) | 0 | $-39373.34 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 07:28 | +10 stop | BTC | UP | 0.40 | 0.56 | 1.25 |
| 12-18 07:28 | +15 | BTC | UP | 0.40 | 0.56 | 1.25 |
| 12-18 07:28 | +10 | BTC | UP | 0.40 | 0.56 | 1.25 |
| 12-18 07:28 | +5 | BTC | UP | 0.44 | 0.56 | 0.84 |
| 12-18 07:26 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-18 07:26 | +10 stop | HYPE | UP | 0.56 | 0.72 | 1.27 |
| 12-18 07:26 | +20 | HYPE | UP | 0.56 | 0.82 | 2.31 |
| 12-18 07:26 | +15 | HYPE | UP | 0.56 | 0.72 | 1.27 |
| 12-18 07:26 | +10 | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-18 07:26 | +5 | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-18 07:26 | +10 stop | BNB | UP | 0.56 | 0.30 | -2.93 |
| 12-18 07:26 | +20 | BNB | UP | 0.56 | open |  |
| 12-18 07:26 | +15 | BNB | UP | 0.56 | open |  |
| 12-18 07:26 | +10 | BNB | UP | 0.56 | open |  |
| 12-18 07:26 | +5 | BNB | UP | 0.56 | open |  |
| 12-18 07:24 | +10 stop | ETH | DOWN | 0.70 | 0.51 | -2.23 |
| 12-18 07:24 | +10 | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-18 07:24 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-18 07:22 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-18 07:22 | +15 | DOGE | DOWN | 0.64 | 0.88 | 2.15 |
| 12-18 07:22 | +10 | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-18 07:22 | +5 | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-18 07:22 | +10 stop | BNB | DOWN | 0.50 | 0.32 | -2.14 |
| 12-18 07:21 | +10 stop | BTC | DOWN | 0.52 | 0.28 | -2.73 |
| 12-18 07:20 | +10 stop | ZEC | DOWN | 0.61 | 0.73 | 0.89 |
| 12-18 07:19 | +5 | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-18 07:19 | +5 | BNB | UP | 0.65 | 0.76 | 0.81 |
| 12-18 07:18 | +10 stop | BTC | UP | 0.63 | 0.47 | -1.95 |
| 12-18 07:18 | +5 | BTC | UP | 0.63 | 0.71 | 0.48 |
| 12-18 07:17 | +5 | SOL | DOWN | 0.54 | 0.60 | 0.25 |
| 12-18 07:17 | +10 stop | BNB | DOWN | 0.44 | 0.54 | 0.64 |
| 12-18 07:17 | +10 stop | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-18 07:17 | +20 | SOL | DOWN | 0.55 | 0.75 | 1.68 |
| 12-18 07:17 | +15 | SOL | DOWN | 0.55 | 0.75 | 1.68 |
| 12-18 07:17 | +10 | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-18 07:17 | +5 | SOL | DOWN | 0.55 | 0.61 | 0.25 |
| 12-18 07:17 | +5 | BTC | DOWN | 0.50 | 0.58 | 0.44 |
| 12-18 07:17 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-18 07:17 | +20 | DOGE | DOWN | 0.64 | 0.88 | 2.15 |
| 12-18 07:17 | +15 | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
