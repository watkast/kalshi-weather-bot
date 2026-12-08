# Range-Scalp Bot

*Updated Tue Dec 08 23:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82833 | 72230 | 10603 (197) | 4 | $-22575.36 | -4.3% |
| **+10¢** | 61549 | 49131 | 12418 (245) | 3 | $-21443.77 | -5.5% |
| **+15¢** | 51546 | 38183 | 13363 (310) | 3 | $-19363.22 | -6.0% |
| **+20¢** | 45889 | 31832 | 14057 (385) | 3 | $-17522.68 | -6.1% |
| **+10¢ (15¢ stop)** | 100611 | 100348 | 263 (157) | 0 | $-37262.41 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 23:24 | +10 stop | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 12-08 23:24 | +5 | NEAR | DOWN | 0.68 | 0.75 | 0.41 |
| 12-08 23:23 | +10 stop | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 12-08 23:22 | +20 | SOL | DOWN | 0.70 | 0.94 | 2.23 |
| 12-08 23:22 | +15 | SOL | DOWN | 0.70 | 0.87 | 1.47 |
| 12-08 23:22 | +10 | SOL | DOWN | 0.70 | 0.83 | 1.00 |
| 12-08 23:22 | +5 | SOL | DOWN | 0.70 | 0.83 | 1.00 |
| 12-08 23:22 | +10 stop | SOL | DOWN | 0.71 | 0.83 | 0.95 |
| 12-08 23:22 | +10 | DOGE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-08 23:22 | +10 stop | XRP | DOWN | 0.50 | 0.63 | 0.96 |
| 12-08 23:21 | +10 stop | NEAR | UP | 0.62 | 0.43 | -2.25 |
| 12-08 23:21 | +10 stop | XRP | UP | 0.58 | 0.43 | -1.86 |
| 12-08 23:21 | +20 | XRP | UP | 0.58 | open |  |
| 12-08 23:21 | +15 | XRP | UP | 0.58 | open |  |
| 12-08 23:21 | +10 | XRP | UP | 0.58 | open |  |
| 12-08 23:21 | +5 | XRP | UP | 0.58 | open |  |
| 12-08 23:21 | +10 stop | DOGE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-08 23:20 | +10 stop | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-08 23:19 | +10 stop | DOGE | UP | 0.65 | 0.42 | -2.64 |
| 12-08 23:19 | +5 | DOGE | UP | 0.65 | open |  |
| 12-08 23:19 | +5 | BTC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-08 23:19 | +10 stop | HYPE | UP | 0.65 | 0.50 | -1.84 |
| 12-08 23:18 | +10 stop | SOL | UP | 0.61 | 0.44 | -2.05 |
| 12-08 23:18 | +10 stop | NEAR | UP | 0.64 | 0.49 | -1.85 |
| 12-08 23:18 | +10 stop | BNB | UP | 0.61 | 0.45 | -1.95 |
| 12-08 23:18 | +15 | BNB | UP | 0.61 | open |  |
| 12-08 23:18 | +10 | BNB | UP | 0.61 | open |  |
| 12-08 23:18 | +5 | BNB | UP | 0.62 | open |  |
| 12-08 23:18 | +10 stop | XRP | UP | 0.66 | 0.77 | 0.81 |
| 12-08 23:18 | +10 | XRP | UP | 0.66 | 0.77 | 0.81 |
| 12-08 23:18 | +10 stop | BTC | DOWN | 0.54 | 0.69 | 1.17 |
| 12-08 23:18 | +20 | BTC | DOWN | 0.54 | 0.85 | 2.83 |
| 12-08 23:18 | +15 | BTC | DOWN | 0.54 | 0.69 | 1.17 |
| 12-08 23:18 | +10 | BTC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-08 23:18 | +5 | BTC | DOWN | 0.56 | 0.62 | 0.25 |
| 12-08 23:18 | +5 | XRP | UP | 0.65 | 0.71 | 0.29 |
| 12-08 23:18 | +5 | DOGE | UP | 0.63 | 0.68 | 0.17 |
| 12-08 23:18 | +10 stop | ETH | UP | 0.64 | 0.49 | -1.85 |
| 12-08 23:18 | +20 | ETH | UP | 0.64 | open |  |
| 12-08 23:18 | +15 | ETH | UP | 0.64 | open |  |
