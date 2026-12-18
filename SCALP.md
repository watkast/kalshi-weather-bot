# Range-Scalp Bot

*Updated Fri Dec 18 15:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90058 | 78553 | 11505 (233) | 1 | $-24221.66 | -4.3% |
| **+10¢** | 66804 | 53352 | 13452 (289) | 2 | $-22750.20 | -5.4% |
| **+15¢** | 55927 | 41456 | 14471 (366) | 2 | $-20401.44 | -5.8% |
| **+20¢** | 49763 | 34547 | 15216 (449) | 2 | $-18318.37 | -5.9% |
| **+10¢ (15¢ stop)** | 108975 | 108668 | 307 (187) | 1 | $-39559.28 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 15:10 | +10 stop | XRP | UP | 0.60 | 0.87 | 2.45 |
| 12-18 15:10 | +20 | XRP | UP | 0.61 | 0.87 | 2.35 |
| 12-18 15:10 | +15 | XRP | UP | 0.61 | 0.87 | 2.35 |
| 12-18 15:10 | +10 | XRP | UP | 0.61 | 0.87 | 2.35 |
| 12-18 15:10 | +5 | XRP | UP | 0.61 | 0.87 | 2.35 |
| 12-18 15:10 | +10 | ZEC | DOWN | 0.71 | open |  |
| 12-18 15:10 | +5 | ZEC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-18 15:10 | +10 stop | SOL | UP | 0.51 | 0.63 | 0.85 |
| 12-18 15:10 | +10 stop | ZEC | DOWN | 0.71 | open |  |
| 12-18 15:09 | +10 stop | ETH | UP | 0.70 | 0.86 | 1.36 |
| 12-18 15:09 | +15 | ETH | UP | 0.70 | 0.86 | 1.36 |
| 12-18 15:09 | +10 | ETH | UP | 0.71 | 0.86 | 1.26 |
| 12-18 15:09 | +5 | ETH | UP | 0.71 | 0.86 | 1.26 |
| 12-18 15:09 | +10 stop | XRP | UP | 0.55 | 0.72 | 1.37 |
| 12-18 15:09 | +10 | XRP | UP | 0.55 | 0.72 | 1.37 |
| 12-18 15:09 | +5 | XRP | UP | 0.55 | 0.60 | 0.15 |
| 12-18 15:08 | +10 stop | SOL | UP | 0.55 | 0.68 | 0.96 |
| 12-18 15:07 | +10 stop | SOL | UP | 0.65 | 0.47 | -2.14 |
| 12-18 15:07 | +10 stop | ZEC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-18 15:07 | +10 | ZEC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-18 15:07 | +5 | ZEC | DOWN | 0.62 | 0.69 | 0.38 |
| 12-18 15:06 | +10 stop | DOGE | UP | 0.66 | 0.80 | 1.12 |
| 12-18 15:06 | +10 stop | ETH | DOWN | 0.59 | 0.22 | -4.00 |
| 12-18 15:05 | +5 | SOL | DOWN | 0.63 | open |  |
| 12-18 15:05 | +10 stop | XRP | DOWN | 0.62 | 0.21 | -4.39 |
| 12-18 15:05 | +10 stop | NEAR | DOWN | 0.59 | 0.30 | -3.22 |
| 12-18 15:04 | +10 stop | ZEC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-18 15:04 | +10 | ZEC | DOWN | 0.63 | 0.74 | 0.80 |
| 12-18 15:04 | +5 | ZEC | DOWN | 0.63 | 0.70 | 0.39 |
| 12-18 15:03 | +5 | ETH | UP | 0.68 | 0.77 | 0.61 |
| 12-18 15:03 | +10 stop | SOL | DOWN | 0.60 | 0.38 | -2.53 |
| 12-18 15:03 | +20 | SOL | DOWN | 0.60 | open |  |
| 12-18 15:03 | +15 | SOL | DOWN | 0.59 | open |  |
| 12-18 15:03 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-18 15:03 | +5 | SOL | DOWN | 0.59 | 0.64 | 0.16 |
| 12-18 15:02 | +5 | BNB | UP | 0.61 | 0.80 | 1.61 |
| 12-18 15:02 | +10 stop | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-18 15:02 | +10 | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-18 15:02 | +5 | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-18 15:01 | +10 stop | DOGE | UP | 0.66 | 0.50 | -1.94 |
