# Range-Scalp Bot

*Updated Thu Dec 24 05:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98396 | 85857 | 12539 (252) | 1 | $-26354.69 | -4.3% |
| **+10¢** | 72812 | 58126 | 14686 (308) | 4 | $-25040.01 | -5.5% |
| **+15¢** | 60964 | 45172 | 15792 (392) | 4 | $-22374.20 | -5.9% |
| **+20¢** | 54206 | 37595 | 16611 (486) | 5 | $-20150.95 | -5.9% |
| **+10¢ (15¢ stop)** | 118661 | 118318 | 343 (203) | 0 | $-42646.70 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 05:12 | +10 stop | XRP | UP | 0.70 | 0.84 | 1.15 |
| 12-24 05:12 | +10 stop | HYPE | UP | 0.68 | 0.88 | 1.76 |
| 12-24 05:12 | +5 | HYPE | UP | 0.68 | 0.74 | 0.30 |
| 12-24 05:12 | +10 stop | DOGE | DOWN | 0.66 | 0.81 | 1.24 |
| 12-24 05:12 | +20 | DOGE | DOWN | 0.66 | 0.91 | 2.23 |
| 12-24 05:12 | +15 | DOGE | DOWN | 0.66 | 0.81 | 1.24 |
| 12-24 05:12 | +10 | DOGE | DOWN | 0.66 | 0.81 | 1.24 |
| 12-24 05:12 | +5 | DOGE | DOWN | 0.66 | 0.81 | 1.24 |
| 12-24 05:10 | +10 stop | XRP | DOWN | 0.69 | 0.50 | -2.23 |
| 12-24 05:10 | +20 | XRP | DOWN | 0.69 | open |  |
| 12-24 05:10 | +15 | XRP | DOWN | 0.69 | open |  |
| 12-24 05:10 | +5 | BTC | DOWN | 0.59 | open |  |
| 12-24 05:10 | +10 stop | SOL | UP | 0.65 | 0.79 | 1.12 |
| 12-24 05:09 | +5 | BTC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-24 05:09 | +10 stop | BTC | DOWN | 0.62 | 0.38 | -2.74 |
| 12-24 05:09 | +10 stop | SOL | UP | 0.62 | 0.47 | -1.85 |
| 12-24 05:08 | +10 stop | BTC | UP | 0.43 | 0.56 | 0.94 |
| 12-24 05:08 | +10 stop | XRP | UP | 0.48 | 0.25 | -2.62 |
| 12-24 05:08 | +10 stop | ETH | UP | 0.54 | 0.35 | -2.24 |
| 12-24 05:08 | +5 | SOL | UP | 0.71 | 0.79 | 0.53 |
| 12-24 05:08 | +10 stop | HYPE | DOWN | 0.67 | 0.47 | -2.34 |
| 12-24 05:08 | +10 | HYPE | DOWN | 0.67 | open |  |
| 12-24 05:08 | +5 | HYPE | DOWN | 0.67 | 0.76 | 0.61 |
| 12-24 05:07 | +10 stop | ETH | DOWN | 0.60 | 0.45 | -1.85 |
| 12-24 05:06 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-24 05:06 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-24 05:06 | +10 stop | HYPE | DOWN | 0.54 | 0.66 | 0.87 |
| 12-24 05:06 | +10 | HYPE | DOWN | 0.54 | 0.66 | 0.87 |
| 12-24 05:06 | +5 | HYPE | DOWN | 0.54 | 0.66 | 0.87 |
| 12-24 05:05 | +10 stop | XRP | DOWN | 0.66 | 0.49 | -2.04 |
| 12-24 05:05 | +10 stop | DOGE | DOWN | 0.66 | 0.76 | 0.72 |
| 12-24 05:05 | +10 stop | BTC | DOWN | 0.60 | 0.44 | -1.95 |
| 12-24 05:05 | +10 stop | SOL | UP | 0.58 | 0.69 | 0.77 |
| 12-24 05:05 | +5 | SOL | UP | 0.58 | 0.64 | 0.25 |
| 12-24 05:04 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-24 05:04 | +10 stop | XRP | UP | 0.54 | 0.38 | -1.95 |
| 12-24 05:04 | +10 stop | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 12-24 05:04 | +10 stop | DOGE | UP | 0.64 | 0.45 | -2.25 |
| 12-24 05:04 | +10 stop | NEAR | DOWN | 0.70 | 0.86 | 1.36 |
| 12-24 05:04 | +10 stop | ZEC | DOWN | 0.70 | 0.86 | 1.36 |
