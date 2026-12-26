# Range-Scalp Bot

*Updated Sat Dec 26 23:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102161 | 89154 | 13007 (268) | 3 | $-27214.19 | -4.2% |
| **+10¢** | 75551 | 60308 | 15243 (327) | 2 | $-25934.48 | -5.5% |
| **+15¢** | 63197 | 46822 | 16375 (410) | 3 | $-23148.12 | -5.8% |
| **+20¢** | 56220 | 38982 | 17238 (509) | 4 | $-20864.29 | -5.9% |
| **+10¢ (15¢ stop)** | 122967 | 122601 | 366 (219) | 1 | $-43734.26 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 23:11 | +10 stop | NEAR | DOWN | 0.51 | 0.64 | 0.95 |
| 12-26 23:11 | +10 stop | ZEC | DOWN | 0.71 | open |  |
| 12-26 23:10 | +10 stop | NEAR | DOWN | 0.49 | 0.60 | 0.75 |
| 12-26 23:10 | +10 stop | ZEC | UP | 0.47 | 0.64 | 1.35 |
| 12-26 23:09 | +10 stop | HYPE | DOWN | 0.50 | 0.65 | 1.16 |
| 12-26 23:09 | +5 | SOL | UP | 0.68 | 0.85 | 1.45 |
| 12-26 23:08 | +10 stop | ZEC | DOWN | 0.49 | 0.33 | -1.94 |
| 12-26 23:07 | +10 stop | ETH | UP | 0.62 | 0.85 | 2.04 |
| 12-26 23:07 | +5 | XRP | UP | 0.69 | 0.81 | 0.94 |
| 12-26 23:07 | +5 | XRP | UP | 0.59 | 0.67 | 0.47 |
| 12-26 23:06 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-26 23:06 | +10 stop | ETH | DOWN | 0.55 | 0.38 | -2.05 |
| 12-26 23:06 | +10 stop | ZEC | DOWN | 0.69 | 0.45 | -2.73 |
| 12-26 23:06 | +10 stop | ETH | UP | 0.41 | 0.55 | 1.05 |
| 12-26 23:06 | +10 stop | HYPE | DOWN | 0.71 | 0.47 | -2.73 |
| 12-26 23:06 | +10 stop | SOL | UP | 0.63 | 0.85 | 1.94 |
| 12-26 23:06 | +20 | SOL | UP | 0.63 | 0.85 | 1.94 |
| 12-26 23:06 | +15 | SOL | UP | 0.63 | 0.85 | 1.94 |
| 12-26 23:06 | +10 | SOL | UP | 0.63 | 0.85 | 1.94 |
| 12-26 23:06 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-26 23:06 | +10 stop | XRP | UP | 0.60 | 0.81 | 1.82 |
| 12-26 23:06 | +20 | XRP | UP | 0.60 | 0.81 | 1.82 |
| 12-26 23:06 | +15 | XRP | UP | 0.60 | 0.81 | 1.82 |
| 12-26 23:06 | +10 | XRP | UP | 0.60 | 0.81 | 1.82 |
| 12-26 23:06 | +5 | XRP | UP | 0.60 | 0.68 | 0.47 |
| 12-26 23:04 | +10 stop | HYPE | UP | 0.67 | 0.47 | -2.34 |
| 12-26 23:04 | +5 | NEAR | UP | 0.63 | open |  |
| 12-26 23:03 | +20 | ZEC | UP | 0.67 | open |  |
| 12-26 23:03 | +10 stop | NEAR | UP | 0.55 | 0.36 | -2.21 |
| 12-26 23:03 | +20 | NEAR | UP | 0.55 | open |  |
| 12-26 23:03 | +15 | NEAR | UP | 0.55 | open |  |
| 12-26 23:03 | +10 | NEAR | UP | 0.54 | 0.67 | 0.96 |
| 12-26 23:03 | +5 | NEAR | UP | 0.54 | 0.60 | 0.25 |
| 12-26 23:03 | +10 stop | ZEC | UP | 0.66 | 0.44 | -2.54 |
| 12-26 23:03 | +15 | ZEC | UP | 0.66 | open |  |
| 12-26 23:03 | +10 | ZEC | UP | 0.66 | open |  |
| 12-26 23:03 | +5 | ZEC | UP | 0.66 | open |  |
| 12-26 23:02 | +10 stop | ZEC | UP | 0.48 | 0.64 | 1.20 |
| 12-26 23:02 | +20 | ZEC | UP | 0.48 | 0.68 | 1.66 |
| 12-26 23:02 | +15 | ZEC | UP | 0.49 | 0.64 | 1.15 |
