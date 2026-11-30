# Range-Scalp Bot

*Updated Mon Nov 30 15:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76582 | 66773 | 9809 (172) | 2 | $-20934.46 | -4.3% |
| **+10¢** | 57027 | 45572 | 11455 (219) | 2 | $-19582.19 | -5.5% |
| **+15¢** | 47760 | 35432 | 12328 (279) | 2 | $-17564.59 | -5.9% |
| **+20¢** | 42500 | 29531 | 12969 (348) | 2 | $-15884.47 | -6.0% |
| **+10¢ (15¢ stop)** | 93288 | 93059 | 229 (138) | 0 | $-34630.82 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 15:24 | +10 stop | ETH | DOWN | 0.55 | 0.65 | 0.66 |
| 11-30 15:24 | +10 | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 11-30 15:24 | +10 stop | SOL | DOWN | 0.60 | 0.79 | 1.61 |
| 11-30 15:24 | +10 stop | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 11-30 15:24 | +10 stop | BNB | DOWN | 0.68 | 0.82 | 1.13 |
| 11-30 15:24 | +10 stop | SOL | UP | 0.43 | 0.64 | 1.75 |
| 11-30 15:24 | +10 stop | NEAR | UP | 0.44 | 0.60 | 1.25 |
| 11-30 15:24 | +5 | NEAR | UP | 0.43 | 0.60 | 1.35 |
| 11-30 15:24 | +10 stop | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 11-30 15:24 | +10 stop | HYPE | DOWN | 0.68 | 0.83 | 1.24 |
| 11-30 15:23 | +10 stop | DOGE | DOWN | 0.65 | 0.83 | 1.56 |
| 11-30 15:22 | +10 stop | ETH | UP | 0.66 | 0.38 | -3.13 |
| 11-30 15:22 | +10 stop | XRP | UP | 0.57 | 0.42 | -1.86 |
| 11-30 15:21 | +10 stop | BTC | UP | 0.65 | 0.42 | -2.64 |
| 11-30 15:21 | +10 stop | HYPE | UP | 0.53 | 0.65 | 0.85 |
| 11-30 15:21 | +10 stop | DOGE | UP | 0.64 | 0.47 | -2.05 |
| 11-30 15:20 | +10 stop | BNB | UP | 0.70 | 0.48 | -2.53 |
| 11-30 15:20 | +10 stop | HYPE | DOWN | 0.52 | 0.65 | 0.96 |
| 11-30 15:20 | +10 stop | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 11-30 15:20 | +10 stop | XRP | UP | 0.68 | 0.80 | 0.92 |
| 11-30 15:19 | +10 stop | BTC | UP | 0.58 | 0.68 | 0.66 |
| 11-30 15:19 | +10 stop | DOGE | UP | 0.47 | 0.65 | 1.46 |
| 11-30 15:19 | +10 stop | XRP | UP | 0.57 | 0.71 | 1.07 |
| 11-30 15:18 | +10 stop | ZEC | UP | 0.62 | 0.73 | 0.79 |
| 11-30 15:18 | +10 stop | SOL | UP | 0.59 | 0.76 | 1.40 |
| 11-30 15:18 | +10 stop | NEAR | DOWN | 0.52 | 0.37 | -1.85 |
| 11-30 15:18 | +10 stop | DOGE | DOWN | 0.65 | 0.45 | -2.34 |
| 11-30 15:18 | +5 | DOGE | DOWN | 0.65 | 0.83 | 1.54 |
| 11-30 15:18 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
| 11-30 15:17 | +10 stop | ETH | UP | 0.58 | 0.73 | 1.18 |
| 11-30 15:17 | +10 stop | NEAR | UP | 0.57 | 0.40 | -2.05 |
| 11-30 15:17 | +5 | NEAR | UP | 0.57 | 0.62 | 0.15 |
| 11-30 15:17 | +10 stop | BNB | UP | 0.54 | 0.66 | 0.86 |
| 11-30 15:17 | +10 stop | XRP | UP | 0.63 | 0.47 | -1.95 |
| 11-30 15:17 | +10 stop | DOGE | UP | 0.56 | 0.36 | -2.35 |
| 11-30 15:17 | +10 stop | HYPE | UP | 0.64 | 0.41 | -2.64 |
| 11-30 15:17 | +20 | HYPE | UP | 0.64 | open |  |
| 11-30 15:17 | +15 | HYPE | UP | 0.64 | open |  |
| 11-30 15:17 | +10 | HYPE | UP | 0.64 | open |  |
| 11-30 15:17 | +5 | HYPE | UP | 0.64 | open |  |
