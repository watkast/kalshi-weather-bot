# Range-Scalp Bot

*Updated Tue Dec 01 05:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76971 | 67121 | 9850 (172) | 2 | $-20987.13 | -4.3% |
| **+10¢** | 57306 | 45797 | 11509 (219) | 5 | $-19658.12 | -5.5% |
| **+15¢** | 47989 | 35599 | 12390 (279) | 5 | $-17671.63 | -5.9% |
| **+20¢** | 42701 | 29666 | 13035 (348) | 5 | $-15990.61 | -6.0% |
| **+10¢ (15¢ stop)** | 93766 | 93537 | 229 (138) | 0 | $-34865.76 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 05:26 | +10 stop | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-01 05:26 | +5 | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-01 05:26 | +10 stop | SOL | UP | 0.53 | 0.29 | -2.73 |
| 12-01 05:25 | +10 stop | XRP | UP | 0.61 | 0.35 | -2.93 |
| 12-01 05:25 | +10 stop | DOGE | DOWN | 0.61 | 0.73 | 0.89 |
| 12-01 05:24 | +10 stop | XRP | DOWN | 0.58 | 0.28 | -3.33 |
| 12-01 05:24 | +15 | XRP | DOWN | 0.58 | open |  |
| 12-01 05:24 | +10 | XRP | DOWN | 0.58 | open |  |
| 12-01 05:24 | +5 | XRP | DOWN | 0.58 | 0.64 | 0.25 |
| 12-01 05:24 | +10 stop | BTC | DOWN | 0.47 | 0.22 | -2.81 |
| 12-01 05:24 | +10 | BTC | DOWN | 0.47 | open |  |
| 12-01 05:24 | +5 | BTC | DOWN | 0.49 | 0.54 | 0.14 |
| 12-01 05:24 | +5 | BNB | UP | 0.62 | 0.85 | 2.04 |
| 12-01 05:24 | +10 stop | SOL | DOWN | 0.68 | 0.42 | -2.93 |
| 12-01 05:23 | +20 | ZEC | UP | 0.66 | 0.90 | 2.19 |
| 12-01 05:23 | +5 | ZEC | UP | 0.66 | 0.77 | 0.81 |
| 12-01 05:23 | +10 stop | DOGE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-01 05:22 | +10 stop | ETH | UP | 0.68 | 0.52 | -1.92 |
| 12-01 05:22 | +20 | ETH | UP | 0.67 | 0.91 | 2.15 |
| 12-01 05:22 | +15 | ETH | UP | 0.67 | 0.91 | 2.15 |
| 12-01 05:22 | +10 | ETH | UP | 0.68 | 0.91 | 2.05 |
| 12-01 05:22 | +5 | ETH | UP | 0.68 | 0.73 | 0.20 |
| 12-01 05:22 | +10 stop | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-01 05:22 | +20 | BTC | UP | 0.68 | open |  |
| 12-01 05:22 | +15 | BTC | UP | 0.68 | open |  |
| 12-01 05:22 | +10 | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-01 05:22 | +5 | BTC | UP | 0.67 | 0.77 | 0.71 |
| 12-01 05:22 | +10 stop | XRP | UP | 0.54 | 0.66 | 0.86 |
| 12-01 05:22 | +15 | XRP | UP | 0.54 | 0.71 | 1.37 |
| 12-01 05:22 | +10 | XRP | UP | 0.54 | 0.66 | 0.86 |
| 12-01 05:22 | +5 | XRP | UP | 0.54 | 0.66 | 0.86 |
| 12-01 05:22 | +5 | SOL | UP | 0.61 | open |  |
| 12-01 05:22 | +10 stop | BNB | UP | 0.67 | 0.85 | 1.55 |
| 12-01 05:22 | +15 | BNB | UP | 0.67 | 0.85 | 1.55 |
| 12-01 05:22 | +10 | BNB | UP | 0.67 | 0.85 | 1.55 |
| 12-01 05:22 | +5 | BNB | UP | 0.67 | 0.72 | 0.19 |
| 12-01 05:21 | +10 stop | SOL | UP | 0.64 | 0.44 | -2.35 |
| 12-01 05:21 | +10 | SOL | UP | 0.64 | open |  |
| 12-01 05:21 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 12-01 05:20 | +10 stop | DOGE | UP | 0.64 | 0.47 | -2.05 |
