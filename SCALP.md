# Range-Scalp Bot

*Updated Sat Dec 19 09:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91374 | 79718 | 11656 (235) | 7 | $-24482.87 | -4.3% |
| **+10¢** | 67747 | 54112 | 13635 (292) | 7 | $-23023.57 | -5.4% |
| **+15¢** | 56712 | 42034 | 14678 (373) | 7 | $-20681.95 | -5.8% |
| **+20¢** | 50456 | 35028 | 15428 (457) | 7 | $-18532.73 | -5.9% |
| **+10¢ (15¢ stop)** | 110489 | 110179 | 310 (188) | 1 | $-40078.19 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 09:10 | +10 stop | BTC | DOWN | 0.67 | open |  |
| 12-19 09:09 | +10 stop | SOL | UP | 0.56 | 0.38 | -2.15 |
| 12-19 09:09 | +5 | SOL | UP | 0.62 | open |  |
| 12-19 09:09 | +10 stop | BNB | DOWN | 0.64 | 0.78 | 1.10 |
| 12-19 09:08 | +10 stop | BTC | DOWN | 0.54 | 0.65 | 0.76 |
| 12-19 09:08 | +10 stop | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-19 09:08 | +10 stop | SOL | UP | 0.52 | 0.66 | 1.06 |
| 12-19 09:08 | +5 | SOL | UP | 0.52 | 0.57 | 0.14 |
| 12-19 09:07 | +5 | BTC | UP | 0.67 | open |  |
| 12-19 09:07 | +10 stop | BNB | DOWN | 0.55 | 0.65 | 0.66 |
| 12-19 09:07 | +10 stop | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-19 09:07 | +10 stop | BTC | UP | 0.63 | 0.42 | -2.45 |
| 12-19 09:07 | +10 | BTC | UP | 0.63 | open |  |
| 12-19 09:07 | +5 | BTC | UP | 0.63 | 0.68 | 0.17 |
| 12-19 09:06 | +10 stop | NEAR | UP | 0.58 | 0.43 | -1.86 |
| 12-19 09:06 | +10 stop | BNB | UP | 0.70 | 0.42 | -3.13 |
| 12-19 09:06 | +10 | BNB | UP | 0.70 | open |  |
| 12-19 09:06 | +5 | BNB | UP | 0.70 | open |  |
| 12-19 09:06 | +5 | DOGE | UP | 0.67 | 0.72 | 0.20 |
| 12-19 09:06 | +10 stop | BTC | UP | 0.66 | 0.76 | 0.71 |
| 12-19 09:04 | +10 stop | BTC | DOWN | 0.66 | 0.42 | -2.74 |
| 12-19 09:04 | +10 stop | ETH | DOWN | 0.67 | 0.47 | -2.34 |
| 12-19 09:04 | +10 stop | NEAR | DOWN | 0.61 | 0.39 | -2.52 |
| 12-19 09:04 | +10 stop | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-19 09:04 | +10 stop | HYPE | DOWN | 0.68 | 0.82 | 1.11 |
| 12-19 09:04 | +10 stop | BNB | UP | 0.61 | 0.72 | 0.78 |
| 12-19 09:04 | +20 | BNB | UP | 0.61 | open |  |
| 12-19 09:04 | +15 | BNB | UP | 0.61 | open |  |
| 12-19 09:04 | +10 | BNB | UP | 0.60 | 0.72 | 0.88 |
| 12-19 09:04 | +5 | BNB | UP | 0.61 | 0.72 | 0.78 |
| 12-19 09:03 | +5 | BTC | UP | 0.64 | 0.69 | 0.18 |
| 12-19 09:03 | +5 | SOL | UP | 0.69 | 0.74 | 0.21 |
| 12-19 09:01 | +10 stop | DOGE | UP | 0.58 | 0.69 | 0.77 |
| 12-19 09:01 | +20 | DOGE | UP | 0.58 | 0.78 | 1.69 |
| 12-19 09:01 | +15 | DOGE | UP | 0.58 | 0.73 | 1.18 |
| 12-19 09:01 | +10 | DOGE | UP | 0.58 | 0.69 | 0.77 |
| 12-19 09:01 | +5 | DOGE | UP | 0.58 | 0.64 | 0.25 |
| 12-19 09:01 | +10 stop | HYPE | UP | 0.62 | 0.43 | -2.25 |
| 12-19 09:01 | +20 | HYPE | UP | 0.63 | open |  |
| 12-19 09:01 | +15 | HYPE | UP | 0.63 | open |  |
