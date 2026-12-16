# Range-Scalp Bot

*Updated Wed Dec 16 05:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86978 | 75847 | 11131 (218) | 3 | $-23598.52 | -4.3% |
| **+10¢** | 64566 | 51546 | 13020 (272) | 3 | $-22242.58 | -5.5% |
| **+15¢** | 54050 | 40032 | 14018 (346) | 3 | $-20094.65 | -5.9% |
| **+20¢** | 48101 | 33356 | 14745 (426) | 3 | $-18155.15 | -6.0% |
| **+10¢ (15¢ stop)** | 105414 | 105122 | 292 (177) | 0 | $-38553.46 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 05:41 | +10 stop | BTC | UP | 0.70 | 0.48 | -2.53 |
| 12-16 05:39 | +10 stop | DOGE | UP | 0.70 | 0.51 | -2.23 |
| 12-16 05:39 | +20 | DOGE | UP | 0.70 | open |  |
| 12-16 05:39 | +15 | DOGE | UP | 0.70 | open |  |
| 12-16 05:39 | +10 | DOGE | UP | 0.70 | open |  |
| 12-16 05:39 | +5 | DOGE | UP | 0.69 | open |  |
| 12-16 05:39 | +10 stop | BTC | UP | 0.65 | 0.46 | -2.24 |
| 12-16 05:39 | +20 | BTC | UP | 0.65 | open |  |
| 12-16 05:39 | +10 | BTC | UP | 0.65 | open |  |
| 12-16 05:39 | +5 | BTC | UP | 0.64 | open |  |
| 12-16 05:39 | +10 stop | SOL | UP | 0.59 | 0.34 | -2.83 |
| 12-16 05:39 | +20 | SOL | UP | 0.59 | open |  |
| 12-16 05:39 | +15 | SOL | UP | 0.59 | open |  |
| 12-16 05:39 | +10 | SOL | UP | 0.59 | open |  |
| 12-16 05:39 | +5 | SOL | UP | 0.59 | open |  |
| 12-16 05:39 | +10 stop | BNB | UP | 0.53 | 0.34 | -2.24 |
| 12-16 05:38 | +10 stop | XRP | UP | 0.70 | 0.52 | -2.13 |
| 12-16 05:38 | +15 | BTC | UP | 0.68 | open |  |
| 12-16 05:38 | +10 | BTC | UP | 0.68 | 0.82 | 1.13 |
| 12-16 05:38 | +10 stop | BNB | UP | 0.63 | 0.74 | 0.79 |
| 12-16 05:37 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-16 05:37 | +5 | BTC | UP | 0.70 | 0.82 | 0.94 |
| 12-16 05:37 | +5 | NEAR | DOWN | 0.68 | 0.74 | 0.26 |
| 12-16 05:36 | +10 stop | DOGE | DOWN | 0.55 | 0.32 | -2.64 |
| 12-16 05:36 | +10 stop | XRP | DOWN | 0.62 | 0.27 | -3.81 |
| 12-16 05:35 | +10 stop | XRP | DOWN | 0.54 | 0.65 | 0.76 |
| 12-16 05:34 | +10 stop | BTC | DOWN | 0.55 | 0.70 | 1.17 |
| 12-16 05:34 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-16 05:34 | +10 stop | BNB | DOWN | 0.65 | 0.26 | -4.20 |
| 12-16 05:34 | +20 | BNB | DOWN | 0.65 | 0.91 | 2.39 |
| 12-16 05:34 | +15 | BNB | DOWN | 0.65 | 0.91 | 2.39 |
| 12-16 05:34 | +10 | BNB | DOWN | 0.65 | 0.76 | 0.81 |
| 12-16 05:34 | +5 | BNB | DOWN | 0.65 | 0.73 | 0.50 |
| 12-16 05:33 | +5 | NEAR | DOWN | 0.63 | 0.71 | 0.48 |
| 12-16 05:33 | +10 stop | ZEC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-16 05:33 | +20 | ZEC | DOWN | 0.60 | 0.85 | 2.24 |
| 12-16 05:33 | +15 | ZEC | DOWN | 0.60 | 0.85 | 2.24 |
| 12-16 05:33 | +10 | ZEC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-16 05:33 | +5 | ZEC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-16 05:33 | +10 stop | XRP | DOWN | 0.70 | 0.55 | -1.83 |
