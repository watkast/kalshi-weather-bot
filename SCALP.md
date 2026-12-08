# Range-Scalp Bot

*Updated Tue Dec 08 21:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82676 | 72091 | 10585 (197) | 4 | $-22545.62 | -4.3% |
| **+10¢** | 61428 | 49033 | 12395 (245) | 4 | $-21411.69 | -5.5% |
| **+15¢** | 51445 | 38107 | 13338 (310) | 4 | $-19328.72 | -6.0% |
| **+20¢** | 45797 | 31767 | 14030 (385) | 4 | $-17494.90 | -6.1% |
| **+10¢ (15¢ stop)** | 100425 | 100162 | 263 (157) | 1 | $-37169.63 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 21:12 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 12-08 21:12 | +10 stop | DOGE | UP | 0.62 | 0.81 | 1.57 |
| 12-08 21:12 | +10 stop | SOL | DOWN | 0.62 | 0.44 | -2.15 |
| 12-08 21:10 | +5 | ETH | DOWN | 0.68 | 0.75 | 0.40 |
| 12-08 21:10 | +10 stop | SOL | UP | 0.48 | 0.33 | -1.84 |
| 12-08 21:10 | +10 stop | BTC | DOWN | 0.68 | 0.82 | 1.13 |
| 12-08 21:10 | +10 stop | DOGE | DOWN | 0.67 | 0.48 | -2.24 |
| 12-08 21:09 | +10 stop | NEAR | UP | 0.61 | 0.79 | 1.51 |
| 12-08 21:09 | +15 | NEAR | UP | 0.61 | 0.79 | 1.51 |
| 12-08 21:09 | +10 | NEAR | UP | 0.61 | 0.79 | 1.51 |
| 12-08 21:09 | +5 | NEAR | UP | 0.61 | 0.79 | 1.51 |
| 12-08 21:09 | +10 stop | ETH | UP | 0.66 | 0.32 | -3.72 |
| 12-08 21:08 | +10 stop | XRP | DOWN | 0.60 | 0.72 | 0.88 |
| 12-08 21:08 | +10 stop | DOGE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-08 21:08 | +10 stop | BNB | UP | 0.67 | 0.47 | -2.34 |
| 12-08 21:08 | +10 stop | SOL | UP | 0.70 | 0.55 | -1.83 |
| 12-08 21:08 | +10 stop | BTC | UP | 0.55 | 0.65 | 0.66 |
| 12-08 21:07 | +10 stop | DOGE | DOWN | 0.57 | 0.40 | -2.05 |
| 12-08 21:06 | +10 stop | ZEC | UP | 0.68 | 0.82 | 1.13 |
| 12-08 21:06 | +10 | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-08 21:06 | +5 | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-08 21:06 | +10 stop | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-08 21:06 | +10 stop | SOL | UP | 0.58 | 0.73 | 1.18 |
| 12-08 21:06 | +10 stop | BTC | DOWN | 0.56 | 0.39 | -2.05 |
| 12-08 21:05 | +10 stop | SOL | UP | 0.57 | 0.68 | 0.76 |
| 12-08 21:05 | +10 stop | XRP | UP | 0.62 | 0.45 | -2.08 |
| 12-08 21:04 | +10 stop | BNB | DOWN | 0.57 | 0.29 | -3.13 |
| 12-08 21:04 | +10 stop | DOGE | UP | 0.56 | 0.36 | -2.35 |
| 12-08 21:04 | +10 stop | SOL | UP | 0.55 | 0.69 | 1.07 |
| 12-08 21:04 | +10 stop | ETH | DOWN | 0.56 | 0.26 | -3.32 |
| 12-08 21:04 | +20 | ETH | DOWN | 0.56 | 0.77 | 1.79 |
| 12-08 21:04 | +15 | ETH | DOWN | 0.56 | 0.71 | 1.17 |
| 12-08 21:04 | +10 | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-08 21:04 | +5 | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-08 21:04 | +5 | HYPE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-08 21:03 | +10 stop | NEAR | UP | 0.65 | 0.75 | 0.70 |
| 12-08 21:03 | +20 | NEAR | UP | 0.65 | 0.86 | 1.85 |
| 12-08 21:03 | +15 | NEAR | UP | 0.65 | 0.83 | 1.54 |
| 12-08 21:03 | +10 | NEAR | UP | 0.65 | 0.75 | 0.70 |
| 12-08 21:03 | +5 | NEAR | UP | 0.67 | 0.73 | 0.30 |
