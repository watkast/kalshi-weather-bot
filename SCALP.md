# Range-Scalp Bot

*Updated Mon Nov 30 17:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76742 | 66914 | 9828 (172) | 0 | $-20963.65 | -4.3% |
| **+10¢** | 57138 | 45655 | 11483 (219) | 0 | $-19654.53 | -5.5% |
| **+15¢** | 47847 | 35486 | 12361 (279) | 1 | $-17671.63 | -5.9% |
| **+20¢** | 42576 | 29574 | 13002 (348) | 2 | $-15983.18 | -6.0% |
| **+10¢ (15¢ stop)** | 93493 | 93264 | 229 (138) | 0 | $-34793.90 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 17:18 | +10 stop | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 11-30 17:18 | +15 | NEAR | UP | 0.61 | open |  |
| 11-30 17:18 | +10 | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 11-30 17:18 | +5 | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 11-30 17:16 | +10 stop | DOGE | UP | 0.69 | 0.88 | 1.67 |
| 11-30 17:16 | +20 | DOGE | UP | 0.69 | open |  |
| 11-30 17:16 | +15 | DOGE | UP | 0.69 | 0.88 | 1.67 |
| 11-30 17:16 | +10 | DOGE | UP | 0.69 | 0.88 | 1.67 |
| 11-30 17:16 | +5 | DOGE | UP | 0.69 | 0.88 | 1.67 |
| 11-30 17:16 | +5 | HYPE | UP | 0.59 | 0.74 | 1.19 |
| 11-30 17:16 | +10 stop | NEAR | UP | 0.55 | 0.66 | 0.76 |
| 11-30 17:16 | +20 | NEAR | UP | 0.55 | open |  |
| 11-30 17:16 | +15 | NEAR | UP | 0.55 | 0.74 | 1.58 |
| 11-30 17:16 | +10 | NEAR | UP | 0.55 | 0.66 | 0.76 |
| 11-30 17:16 | +5 | NEAR | UP | 0.55 | 0.60 | 0.15 |
| 11-30 17:16 | +10 stop | HYPE | UP | 0.56 | 0.74 | 1.48 |
| 11-30 17:16 | +20 | HYPE | UP | 0.56 | 0.78 | 1.89 |
| 11-30 17:16 | +15 | HYPE | UP | 0.56 | 0.74 | 1.48 |
| 11-30 17:16 | +10 | HYPE | UP | 0.56 | 0.74 | 1.48 |
| 11-30 17:16 | +5 | HYPE | UP | 0.56 | 0.64 | 0.45 |
| 11-30 17:13 | +10 stop | XRP | DOWN | 0.25 | 0.60 | 3.19 |
| 11-30 17:13 | +10 | XRP | DOWN | 0.30 | 0.60 | 2.68 |
| 11-30 17:13 | +5 | XRP | DOWN | 0.30 | 0.60 | 2.68 |
| 11-30 17:13 | +10 stop | XRP | DOWN | 0.54 | 0.65 | 0.76 |
| 11-30 17:13 | +20 | XRP | DOWN | 0.55 | yes | -5.68 |
| 11-30 17:13 | +15 | XRP | DOWN | 0.55 | yes | -5.68 |
| 11-30 17:13 | +10 | XRP | DOWN | 0.52 | 0.65 | 0.96 |
| 11-30 17:13 | +5 | XRP | DOWN | 0.52 | 0.65 | 0.98 |
| 11-30 17:12 | +10 stop | SOL | UP | 0.68 | 0.95 | 2.49 |
| 11-30 17:11 | +10 stop | BTC | UP | 0.58 | 0.43 | -1.86 |
| 11-30 17:11 | +10 | BTC | UP | 0.58 | 0.88 | 2.74 |
| 11-30 17:11 | +5 | BTC | UP | 0.56 | 0.88 | 2.94 |
| 11-30 17:11 | +10 stop | ZEC | DOWN | 0.44 | 0.58 | 1.04 |
| 11-30 17:11 | +20 | ZEC | DOWN | 0.44 | 0.89 | 4.25 |
| 11-30 17:11 | +15 | ZEC | DOWN | 0.44 | 0.59 | 1.15 |
| 11-30 17:11 | +5 | ZEC | DOWN | 0.46 | 0.58 | 0.84 |
| 11-30 17:10 | +10 | ZEC | DOWN | 0.71 | 0.89 | 1.58 |
| 11-30 17:10 | +10 stop | BTC | UP | 0.69 | 0.80 | 0.83 |
| 11-30 17:09 | +15 | BTC | UP | 0.69 | 0.88 | 1.67 |
| 11-30 17:09 | +10 | BTC | UP | 0.69 | 0.80 | 0.83 |
