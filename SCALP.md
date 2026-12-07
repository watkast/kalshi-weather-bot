# Range-Scalp Bot

*Updated Mon Dec 07 20:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82038 | 71537 | 10501 (194) | 5 | $-22366.32 | -4.3% |
| **+10¢** | 60974 | 48687 | 12287 (242) | 4 | $-21154.02 | -5.5% |
| **+15¢** | 51061 | 37842 | 13219 (306) | 5 | $-19050.66 | -5.9% |
| **+20¢** | 45440 | 31531 | 13909 (381) | 5 | $-17276.99 | -6.1% |
| **+10¢ (15¢ stop)** | 99655 | 99393 | 262 (156) | 0 | $-36801.04 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 20:26 | +10 stop | BNB | DOWN | 0.67 | 0.81 | 1.13 |
| 12-07 20:26 | +15 | BNB | DOWN | 0.67 | 0.86 | 1.65 |
| 12-07 20:26 | +10 | BNB | DOWN | 0.67 | 0.81 | 1.13 |
| 12-07 20:26 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 12-07 20:26 | +10 stop | SOL | DOWN | 0.62 | 0.82 | 1.69 |
| 12-07 20:25 | +10 stop | ZEC | DOWN | 0.58 | 0.37 | -2.45 |
| 12-07 20:25 | +10 stop | ETH | UP | 0.69 | 0.80 | 0.83 |
| 12-07 20:24 | +5 | BNB | DOWN | 0.61 | 0.73 | 0.89 |
| 12-07 20:24 | +10 stop | ZEC | DOWN | 0.52 | 0.68 | 1.26 |
| 12-07 20:24 | +10 stop | BTC | UP | 0.61 | 0.82 | 1.82 |
| 12-07 20:24 | +10 stop | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-07 20:24 | +10 | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-07 20:24 | +5 | DOGE | DOWN | 0.62 | 0.71 | 0.58 |
| 12-07 20:24 | +10 stop | SOL | UP | 0.66 | 0.44 | -2.54 |
| 12-07 20:24 | +10 stop | BNB | DOWN | 0.52 | 0.65 | 0.96 |
| 12-07 20:24 | +15 | BNB | DOWN | 0.52 | 0.73 | 1.78 |
| 12-07 20:24 | +10 | BNB | DOWN | 0.52 | 0.65 | 0.96 |
| 12-07 20:24 | +5 | BNB | DOWN | 0.52 | 0.57 | 0.14 |
| 12-07 20:23 | +10 stop | HYPE | UP | 0.70 | 0.16 | -5.65 |
| 12-07 20:23 | +5 | XRP | DOWN | 0.65 | open |  |
| 12-07 20:23 | +10 stop | NEAR | DOWN | 0.29 | 0.62 | 2.98 |
| 12-07 20:22 | +10 stop | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-07 20:22 | +10 | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 12-07 20:22 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-07 20:22 | +10 | HYPE | DOWN | 0.63 | 0.81 | 1.52 |
| 12-07 20:22 | +10 stop | ZEC | DOWN | 0.69 | 0.47 | -2.53 |
| 12-07 20:22 | +10 | ZEC | DOWN | 0.69 | 0.87 | 1.57 |
| 12-07 20:21 | +10 stop | BTC | DOWN | 0.63 | 0.42 | -2.45 |
| 12-07 20:20 | +10 stop | NEAR | DOWN | 0.51 | 0.63 | 0.85 |
| 12-07 20:20 | +10 stop | ETH | DOWN | 0.63 | 0.41 | -2.54 |
| 12-07 20:20 | +10 stop | SOL | DOWN | 0.63 | 0.27 | -3.91 |
| 12-07 20:20 | +5 | SOL | DOWN | 0.63 | 0.69 | 0.28 |
| 12-07 20:20 | +10 stop | ZEC | DOWN | 0.52 | 0.67 | 1.16 |
| 12-07 20:20 | +10 | ZEC | DOWN | 0.51 | 0.67 | 1.26 |
| 12-07 20:20 | +10 stop | XRP | DOWN | 0.71 | 0.49 | -2.53 |
| 12-07 20:19 | +10 stop | ETH | UP | 0.60 | 0.43 | -2.05 |
| 12-07 20:19 | +10 stop | NEAR | UP | 0.66 | 0.49 | -2.04 |
| 12-07 20:18 | +10 stop | BTC | DOWN | 0.52 | 0.68 | 1.26 |
| 12-07 20:18 | +5 | ZEC | UP | 0.63 | open |  |
| 12-07 20:18 | +10 stop | BNB | DOWN | 0.60 | 0.77 | 1.40 |
