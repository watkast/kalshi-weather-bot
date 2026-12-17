# Range-Scalp Bot

*Updated Thu Dec 17 19:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88743 | 77395 | 11348 (229) | 4 | $-23947.19 | -4.3% |
| **+10¢** | 65837 | 52571 | 13266 (285) | 5 | $-22506.63 | -5.4% |
| **+15¢** | 55111 | 40834 | 14277 (362) | 6 | $-20229.05 | -5.9% |
| **+20¢** | 49050 | 34037 | 15013 (443) | 5 | $-18204.20 | -5.9% |
| **+10¢ (15¢ stop)** | 107436 | 107132 | 304 (185) | 2 | $-39112.42 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 19:10 | +10 stop | ETH | UP | 0.61 | open |  |
| 12-17 19:09 | +10 stop | SOL | DOWN | 0.65 | 0.77 | 0.91 |
| 12-17 19:09 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-17 19:09 | +10 | SOL | DOWN | 0.65 | 0.77 | 0.91 |
| 12-17 19:09 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-17 19:08 | +10 stop | BTC | UP | 0.55 | open |  |
| 12-17 19:07 | +5 | SOL | DOWN | 0.61 | 0.69 | 0.48 |
| 12-17 19:07 | +10 stop | NEAR | DOWN | 0.70 | 0.87 | 1.46 |
| 12-17 19:07 | +10 | NEAR | DOWN | 0.70 | 0.87 | 1.46 |
| 12-17 19:07 | +5 | NEAR | DOWN | 0.70 | 0.79 | 0.62 |
| 12-17 19:07 | +10 stop | BTC | DOWN | 0.55 | 0.40 | -1.85 |
| 12-17 19:07 | +10 stop | XRP | UP | 0.58 | 0.71 | 0.97 |
| 12-17 19:07 | +5 | XRP | UP | 0.62 | 0.71 | 0.58 |
| 12-17 19:07 | +10 stop | SOL | DOWN | 0.58 | 0.69 | 0.77 |
| 12-17 19:07 | +10 | SOL | DOWN | 0.58 | 0.69 | 0.77 |
| 12-17 19:07 | +5 | SOL | DOWN | 0.57 | 0.63 | 0.25 |
| 12-17 19:06 | +10 stop | ETH | DOWN | 0.63 | 0.46 | -2.05 |
| 12-17 19:06 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-17 19:06 | +15 | ETH | DOWN | 0.62 | open |  |
| 12-17 19:06 | +10 | ETH | DOWN | 0.62 | open |  |
| 12-17 19:06 | +5 | ETH | DOWN | 0.62 | open |  |
| 12-17 19:06 | +10 stop | SOL | DOWN | 0.54 | 0.67 | 0.96 |
| 12-17 19:06 | +20 | SOL | DOWN | 0.54 | 0.77 | 1.99 |
| 12-17 19:06 | +15 | SOL | DOWN | 0.54 | 0.69 | 1.17 |
| 12-17 19:06 | +10 | SOL | DOWN | 0.54 | 0.67 | 0.96 |
| 12-17 19:06 | +5 | SOL | DOWN | 0.54 | 0.67 | 0.96 |
| 12-17 19:06 | +5 | BTC | DOWN | 0.70 | open |  |
| 12-17 19:05 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-17 19:03 | +5 | DOGE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-17 19:03 | +10 stop | ZEC | UP | 0.66 | 0.78 | 0.91 |
| 12-17 19:02 | +10 stop | XRP | DOWN | 0.71 | 0.51 | -2.33 |
| 12-17 19:02 | +20 | XRP | DOWN | 0.71 | open |  |
| 12-17 19:02 | +15 | XRP | DOWN | 0.71 | open |  |
| 12-17 19:02 | +10 | XRP | DOWN | 0.71 | open |  |
| 12-17 19:02 | +5 | XRP | DOWN | 0.71 | 0.78 | 0.42 |
| 12-17 19:02 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-17 19:02 | +20 | NEAR | DOWN | 0.70 | 0.90 | 1.78 |
| 12-17 19:02 | +15 | NEAR | DOWN | 0.70 | 0.87 | 1.43 |
| 12-17 19:02 | +10 | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-17 19:02 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
