# Range-Scalp Bot

*Updated Mon Dec 07 03:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81262 | 70879 | 10383 (187) | 8 | $-22041.47 | -4.3% |
| **+10¢** | 60414 | 48257 | 12157 (233) | 7 | $-20893.17 | -5.5% |
| **+15¢** | 50616 | 37530 | 13086 (295) | 8 | $-18823.54 | -5.9% |
| **+20¢** | 45052 | 31285 | 13767 (369) | 8 | $-17023.38 | -6.0% |
| **+10¢ (15¢ stop)** | 98727 | 98478 | 249 (149) | 0 | $-36388.92 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 03:09 | +5 | SOL | UP | 0.54 | open |  |
| 12-07 03:07 | +10 stop | ETH | DOWN | 0.70 | 0.91 | 1.93 |
| 12-07 03:07 | +10 stop | ZEC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-07 03:07 | +10 stop | SOL | UP | 0.63 | 0.40 | -2.64 |
| 12-07 03:07 | +20 | SOL | UP | 0.62 | open |  |
| 12-07 03:07 | +15 | SOL | UP | 0.63 | open |  |
| 12-07 03:07 | +10 | SOL | UP | 0.63 | open |  |
| 12-07 03:07 | +5 | SOL | UP | 0.62 | 0.67 | 0.17 |
| 12-07 03:06 | +5 | DOGE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-07 03:06 | +10 stop | ETH | DOWN | 0.57 | 0.68 | 0.76 |
| 12-07 03:05 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-07 03:05 | +10 stop | DOGE | DOWN | 0.64 | 0.81 | 1.42 |
| 12-07 03:05 | +10 | DOGE | DOWN | 0.64 | 0.81 | 1.42 |
| 12-07 03:05 | +5 | DOGE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-07 03:05 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-07 03:05 | +10 stop | XRP | UP | 0.56 | 0.38 | -2.15 |
| 12-07 03:05 | +10 | XRP | UP | 0.57 | open |  |
| 12-07 03:05 | +5 | XRP | UP | 0.57 | open |  |
| 12-07 03:05 | +10 stop | ZEC | UP | 0.57 | 0.34 | -2.64 |
| 12-07 03:05 | +15 | ZEC | UP | 0.57 | open |  |
| 12-07 03:05 | +10 | ZEC | UP | 0.57 | open |  |
| 12-07 03:05 | +5 | ZEC | UP | 0.57 | open |  |
| 12-07 03:04 | +10 stop | HYPE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-07 03:04 | +10 stop | NEAR | DOWN | 0.63 | 0.75 | 0.87 |
| 12-07 03:04 | +10 stop | ETH | UP | 0.64 | 0.46 | -2.15 |
| 12-07 03:04 | +10 stop | BNB | UP | 0.67 | 0.44 | -2.64 |
| 12-07 03:04 | +20 | BNB | UP | 0.66 | open |  |
| 12-07 03:04 | +15 | BNB | UP | 0.66 | open |  |
| 12-07 03:04 | +10 | BNB | UP | 0.66 | open |  |
| 12-07 03:04 | +5 | BNB | UP | 0.66 | open |  |
| 12-07 03:03 | +5 | XRP | UP | 0.65 | 0.75 | 0.70 |
| 12-07 03:02 | +10 stop | ETH | UP | 0.67 | 0.52 | -1.84 |
| 12-07 03:02 | +10 | ETH | UP | 0.67 | open |  |
| 12-07 03:02 | +5 | HYPE | UP | 0.64 | open |  |
| 12-07 03:02 | +10 stop | NEAR | UP | 0.65 | 0.49 | -1.94 |
| 12-07 03:02 | +20 | NEAR | UP | 0.65 | open |  |
| 12-07 03:02 | +15 | NEAR | UP | 0.65 | open |  |
| 12-07 03:02 | +10 | NEAR | UP | 0.64 | open |  |
| 12-07 03:02 | +5 | NEAR | UP | 0.65 | open |  |
| 12-07 03:02 | +5 | ETH | UP | 0.68 | open |  |
