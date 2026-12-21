# Range-Scalp Bot

*Updated Mon Dec 21 02:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94129 | 82107 | 12022 (246) | 1 | $-25260.21 | -4.3% |
| **+10¢** | 69757 | 55689 | 14068 (303) | 1 | $-23905.61 | -5.5% |
| **+15¢** | 58374 | 43246 | 15128 (385) | 2 | $-21403.38 | -5.8% |
| **+20¢** | 51917 | 36014 | 15903 (470) | 3 | $-19261.88 | -5.9% |
| **+10¢ (15¢ stop)** | 113747 | 113419 | 328 (198) | 0 | $-41212.30 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 02:10 | +10 stop | XRP | DOWN | 0.27 | 0.62 | 3.19 |
| 12-21 02:10 | +5 | XRP | DOWN | 0.28 | 0.62 | 3.08 |
| 12-21 02:09 | +10 stop | SOL | DOWN | 0.68 | 0.41 | -3.03 |
| 12-21 02:09 | +10 stop | XRP | DOWN | 0.51 | 0.61 | 0.65 |
| 12-21 02:09 | +20 | XRP | DOWN | 0.51 | open |  |
| 12-21 02:09 | +15 | XRP | DOWN | 0.51 | open |  |
| 12-21 02:09 | +10 | XRP | DOWN | 0.52 | 0.62 | 0.65 |
| 12-21 02:09 | +5 | XRP | DOWN | 0.52 | 0.61 | 0.55 |
| 12-21 02:08 | +10 stop | ZEC | DOWN | 0.55 | 0.65 | 0.67 |
| 12-21 02:06 | +10 stop | ZEC | DOWN | 0.63 | 0.76 | 1.00 |
| 12-21 02:05 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-21 02:05 | +20 | XRP | DOWN | 0.67 | 0.87 | 1.76 |
| 12-21 02:05 | +15 | XRP | DOWN | 0.67 | 0.87 | 1.76 |
| 12-21 02:05 | +10 | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-21 02:05 | +5 | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-21 02:05 | +10 stop | HYPE | DOWN | 0.58 | 0.31 | -3.02 |
| 12-21 02:04 | +5 | BTC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-21 02:04 | +10 stop | SOL | UP | 0.57 | 0.35 | -2.54 |
| 12-21 02:04 | +20 | SOL | UP | 0.57 | open |  |
| 12-21 02:04 | +15 | SOL | UP | 0.57 | 0.72 | 1.17 |
| 12-21 02:04 | +10 | SOL | UP | 0.57 | 0.72 | 1.17 |
| 12-21 02:04 | +5 | SOL | UP | 0.57 | 0.72 | 1.17 |
| 12-21 02:04 | +10 stop | HYPE | UP | 0.67 | 0.49 | -2.14 |
| 12-21 02:03 | +10 stop | ZEC | UP | 0.56 | 0.35 | -2.44 |
| 12-21 02:03 | +20 | ZEC | UP | 0.57 | 0.80 | 2.00 |
| 12-21 02:03 | +15 | ZEC | UP | 0.57 | 0.80 | 2.00 |
| 12-21 02:03 | +10 | ZEC | UP | 0.57 | 0.80 | 2.00 |
| 12-21 02:03 | +5 | ZEC | UP | 0.57 | 0.80 | 2.00 |
| 12-21 02:03 | +10 stop | BTC | DOWN | 0.63 | 0.83 | 1.73 |
| 12-21 02:03 | +20 | BTC | DOWN | 0.63 | 0.83 | 1.73 |
| 12-21 02:03 | +15 | BTC | DOWN | 0.62 | 0.83 | 1.83 |
| 12-21 02:03 | +10 | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-21 02:03 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-21 02:02 | +10 stop | HYPE | DOWN | 0.59 | 0.34 | -2.83 |
| 12-21 02:02 | +20 | HYPE | DOWN | 0.58 | open |  |
| 12-21 02:02 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-21 02:02 | +10 | HYPE | DOWN | 0.59 | open |  |
| 12-21 02:02 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-21 02:02 | +10 stop | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-21 02:02 | +20 | ETH | DOWN | 0.60 | 0.86 | 2.34 |
