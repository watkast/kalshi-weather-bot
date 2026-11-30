# Range-Scalp Bot

*Updated Mon Nov 30 03:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76164 | 66421 | 9743 (172) | 3 | $-20710.18 | -4.3% |
| **+10¢** | 56720 | 45346 | 11374 (219) | 5 | $-19316.21 | -5.4% |
| **+15¢** | 47500 | 35258 | 12242 (278) | 5 | $-17298.80 | -5.8% |
| **+20¢** | 42269 | 29389 | 12880 (347) | 6 | $-15618.54 | -5.9% |
| **+10¢ (15¢ stop)** | 92756 | 92532 | 224 (136) | 2 | $-34419.64 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 03:25 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 11-30 03:25 | +5 | XRP | UP | 0.47 | 0.56 | 0.54 |
| 11-30 03:24 | +10 stop | XRP | UP | 0.58 | 0.40 | -2.15 |
| 11-30 03:24 | +10 | XRP | UP | 0.58 | open |  |
| 11-30 03:24 | +5 | XRP | UP | 0.58 | 0.63 | 0.15 |
| 11-30 03:24 | +10 stop | BTC | UP | 0.58 | 0.42 | -1.96 |
| 11-30 03:22 | +10 stop | DOGE | UP | 0.65 | 0.34 | -3.42 |
| 11-30 03:22 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 11-30 03:21 | +10 stop | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 11-30 03:21 | +20 | ETH | DOWN | 0.67 | 0.88 | 1.86 |
| 11-30 03:21 | +15 | ETH | DOWN | 0.67 | 0.88 | 1.86 |
| 11-30 03:21 | +10 | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 11-30 03:21 | +5 | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 11-30 03:21 | +10 stop | BTC | DOWN | 0.56 | 0.41 | -1.85 |
| 11-30 03:21 | +10 | BTC | DOWN | 0.56 | open |  |
| 11-30 03:21 | +5 | BTC | DOWN | 0.56 | 0.65 | 0.56 |
| 11-30 03:21 | +10 stop | NEAR | UP | 0.69 | 0.79 | 0.73 |
| 11-30 03:20 | +10 stop | ZEC | DOWN | 0.62 | 0.40 | -2.54 |
| 11-30 03:19 | +5 | BTC | DOWN | 0.66 | 0.75 | 0.60 |
| 11-30 03:18 | +10 stop | XRP | DOWN | 0.58 | 0.41 | -2.05 |
| 11-30 03:18 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 11-30 03:18 | +10 stop | DOGE | DOWN | 0.62 | 0.38 | -2.74 |
| 11-30 03:18 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 11-30 03:18 | +20 | BTC | DOWN | 0.65 | open |  |
| 11-30 03:18 | +15 | BTC | DOWN | 0.65 | open |  |
| 11-30 03:18 | +10 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 11-30 03:18 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 11-30 03:18 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 11-30 03:17 | +10 stop | ZEC | UP | 0.53 | 0.63 | 0.65 |
| 11-30 03:17 | +10 stop | ETH | DOWN | 0.55 | 0.66 | 0.76 |
| 11-30 03:17 | +20 | ETH | DOWN | 0.55 | 0.77 | 1.89 |
| 11-30 03:17 | +15 | ETH | DOWN | 0.55 | 0.72 | 1.37 |
| 11-30 03:17 | +10 | ETH | DOWN | 0.55 | 0.66 | 0.76 |
| 11-30 03:17 | +5 | ETH | DOWN | 0.55 | 0.66 | 0.76 |
| 11-30 03:16 | +10 stop | SOL | UP | 0.65 | 0.50 | -1.84 |
| 11-30 03:16 | +20 | SOL | UP | 0.65 | open |  |
| 11-30 03:16 | +15 | SOL | UP | 0.65 | open |  |
| 11-30 03:16 | +10 | SOL | UP | 0.65 | open |  |
| 11-30 03:16 | +5 | SOL | UP | 0.65 | open |  |
| 11-30 03:16 | +10 stop | BNB | UP | 0.59 | 0.39 | -2.34 |
