# Range-Scalp Bot

*Updated Mon Dec 07 06:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81536 | 71105 | 10431 (192) | 0 | $-22176.26 | -4.3% |
| **+10¢** | 60604 | 48399 | 12205 (240) | 0 | $-20978.16 | -5.5% |
| **+15¢** | 50774 | 37638 | 13136 (302) | 0 | $-18893.96 | -5.9% |
| **+20¢** | 45192 | 31371 | 13821 (376) | 0 | $-17107.42 | -6.0% |
| **+10¢ (15¢ stop)** | 99049 | 98794 | 255 (151) | 0 | $-36537.44 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 06:42 | +10 stop | ZEC | DOWN | 0.62 | 0.38 | -2.74 |
| 12-07 06:42 | +5 | ZEC | DOWN | 0.62 | yes | -6.35 |
| 12-07 06:39 | +10 | SOL | UP | 0.68 | 0.83 | 1.24 |
| 12-07 06:39 | +10 stop | DOGE | UP | 0.65 | 0.76 | 0.81 |
| 12-07 06:39 | +5 | SOL | UP | 0.60 | 0.66 | 0.27 |
| 12-07 06:39 | +10 stop | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-07 06:39 | +10 | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-07 06:39 | +10 stop | SOL | UP | 0.67 | 0.83 | 1.34 |
| 12-07 06:39 | +10 stop | ETH | UP | 0.65 | 0.75 | 0.70 |
| 12-07 06:38 | +10 stop | ZEC | UP | 0.51 | 0.23 | -3.11 |
| 12-07 06:38 | +10 stop | BTC | UP | 0.54 | 0.64 | 0.65 |
| 12-07 06:38 | +10 stop | DOGE | DOWN | 0.58 | 0.43 | -1.86 |
| 12-07 06:38 | +20 | DOGE | DOWN | 0.58 | yes | -5.98 |
| 12-07 06:38 | +15 | DOGE | DOWN | 0.58 | yes | -5.98 |
| 12-07 06:38 | +10 | DOGE | DOWN | 0.58 | yes | -5.98 |
| 12-07 06:38 | +5 | DOGE | DOWN | 0.58 | yes | -5.98 |
| 12-07 06:38 | +10 stop | BNB | UP | 0.69 | 0.81 | 0.94 |
| 12-07 06:37 | +10 stop | XRP | UP | 0.57 | 0.69 | 0.87 |
| 12-07 06:37 | +10 stop | SOL | DOWN | 0.63 | 0.45 | -2.15 |
| 12-07 06:37 | +10 stop | ETH | DOWN | 0.69 | 0.53 | -1.93 |
| 12-07 06:36 | +10 stop | XRP | DOWN | 0.65 | 0.40 | -2.83 |
| 12-07 06:36 | +10 stop | NEAR | DOWN | 0.52 | 0.21 | -3.40 |
| 12-07 06:36 | +10 stop | BTC | DOWN | 0.71 | 0.54 | -2.03 |
| 12-07 06:35 | +10 stop | ZEC | DOWN | 0.65 | 0.43 | -2.54 |
| 12-07 06:35 | +5 | ZEC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-07 06:35 | +10 stop | XRP | UP | 0.63 | 0.44 | -2.25 |
| 12-07 06:35 | +20 | XRP | UP | 0.63 | 0.84 | 1.83 |
| 12-07 06:35 | +15 | XRP | UP | 0.63 | 0.81 | 1.52 |
| 12-07 06:35 | +10 | XRP | UP | 0.63 | 0.75 | 0.89 |
| 12-07 06:35 | +5 | XRP | UP | 0.63 | 0.69 | 0.28 |
| 12-07 06:34 | +10 stop | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-07 06:34 | +15 | DOGE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-07 06:34 | +10 | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-07 06:34 | +10 stop | HYPE | DOWN | 0.50 | 0.29 | -2.43 |
| 12-07 06:34 | +10 stop | BTC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-07 06:33 | +10 stop | BNB | DOWN | 0.57 | 0.73 | 1.28 |
| 12-07 06:33 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-07 06:33 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-07 06:33 | +10 stop | SOL | DOWN | 0.62 | 0.75 | 0.96 |
| 12-07 06:33 | +5 | NEAR | DOWN | 0.57 | yes | -5.87 |
