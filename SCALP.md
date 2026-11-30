# Range-Scalp Bot

*Updated Mon Nov 30 16:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76665 | 66845 | 9820 (172) | 4 | $-20961.67 | -4.3% |
| **+10¢** | 57078 | 45606 | 11472 (219) | 5 | $-19647.98 | -5.5% |
| **+15¢** | 47800 | 35454 | 12346 (279) | 5 | $-17631.24 | -5.9% |
| **+20¢** | 42536 | 29549 | 12987 (348) | 5 | $-15947.30 | -6.0% |
| **+10¢ (15¢ stop)** | 93399 | 93170 | 229 (138) | 0 | $-34746.36 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 16:27 | +10 stop | DOGE | DOWN | 0.60 | 0.76 | 1.33 |
| 11-30 16:27 | +5 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 11-30 16:26 | +10 stop | ETH | DOWN | 0.66 | 0.83 | 1.44 |
| 11-30 16:25 | +5 | SOL | UP | 0.61 | open |  |
| 11-30 16:25 | +10 | XRP | UP | 0.64 | open |  |
| 11-30 16:24 | +10 stop | ETH | UP | 0.68 | 0.45 | -2.59 |
| 11-30 16:24 | +10 stop | SOL | UP | 0.69 | 0.49 | -2.33 |
| 11-30 16:24 | +5 | XRP | UP | 0.69 | open |  |
| 11-30 16:24 | +10 stop | XRP | UP | 0.71 | 0.53 | -2.13 |
| 11-30 16:24 | +10 stop | BTC | UP | 0.57 | 0.41 | -1.95 |
| 11-30 16:23 | +10 | ETH | DOWN | 0.65 | 0.83 | 1.54 |
| 11-30 16:23 | +10 stop | XRP | DOWN | 0.48 | 0.62 | 1.05 |
| 11-30 16:23 | +10 | ETH | DOWN | 0.55 | 0.66 | 0.78 |
| 11-30 16:23 | +10 stop | SOL | DOWN | 0.50 | 0.35 | -1.84 |
| 11-30 16:22 | +5 | ETH | DOWN | 0.65 | 0.83 | 1.54 |
| 11-30 16:22 | +10 stop | ETH | DOWN | 0.65 | 0.47 | -2.14 |
| 11-30 16:22 | +10 stop | DOGE | DOWN | 0.62 | 0.47 | -1.85 |
| 11-30 16:22 | +10 stop | BTC | DOWN | 0.60 | 0.45 | -1.85 |
| 11-30 16:21 | +10 stop | BNB | UP | 0.68 | 0.83 | 1.24 |
| 11-30 16:21 | +5 | DOGE | UP | 0.52 | 0.68 | 1.26 |
| 11-30 16:21 | +10 stop | SOL | UP | 0.63 | 0.46 | -2.05 |
| 11-30 16:21 | +20 | SOL | UP | 0.63 | open |  |
| 11-30 16:21 | +15 | SOL | UP | 0.63 | open |  |
| 11-30 16:21 | +10 | SOL | UP | 0.63 | open |  |
| 11-30 16:21 | +5 | SOL | UP | 0.63 | 0.71 | 0.48 |
| 11-30 16:21 | +10 stop | XRP | UP | 0.57 | 0.42 | -1.86 |
| 11-30 16:21 | +20 | XRP | UP | 0.58 | open |  |
| 11-30 16:21 | +15 | XRP | UP | 0.58 | open |  |
| 11-30 16:21 | +10 | XRP | UP | 0.57 | 0.69 | 0.87 |
| 11-30 16:21 | +5 | XRP | UP | 0.57 | 0.62 | 0.15 |
| 11-30 16:21 | +10 stop | NEAR | UP | 0.57 | 0.71 | 1.07 |
| 11-30 16:20 | +10 stop | DOGE | UP | 0.69 | 0.51 | -2.13 |
| 11-30 16:20 | +20 | DOGE | UP | 0.69 | open |  |
| 11-30 16:20 | +15 | DOGE | UP | 0.68 | open |  |
| 11-30 16:20 | +10 | DOGE | UP | 0.68 | open |  |
| 11-30 16:20 | +5 | DOGE | UP | 0.68 | 0.77 | 0.61 |
| 11-30 16:19 | +10 stop | ETH | UP | 0.65 | 0.42 | -2.60 |
| 11-30 16:19 | +10 stop | BTC | UP | 0.67 | 0.51 | -1.94 |
| 11-30 16:17 | +5 | BTC | DOWN | 0.62 | 0.75 | 0.99 |
| 11-30 16:17 | +10 stop | ETH | DOWN | 0.53 | 0.22 | -3.41 |
