# Range-Scalp Bot

*Updated Wed Dec 23 23:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97935 | 85432 | 12503 (251) | 2 | $-26390.68 | -4.3% |
| **+10¢** | 72487 | 57854 | 14633 (307) | 2 | $-25034.54 | -5.5% |
| **+15¢** | 60684 | 44947 | 15737 (391) | 2 | $-22411.93 | -5.9% |
| **+20¢** | 53961 | 37410 | 16551 (483) | 3 | $-20200.58 | -6.0% |
| **+10¢ (15¢ stop)** | 118135 | 117793 | 342 (203) | 0 | $-42506.65 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 23:28 | +10 stop | SOL | DOWN | 0.35 | 0.62 | 2.37 |
| 12-23 23:28 | +15 | SOL | DOWN | 0.35 | 0.62 | 2.37 |
| 12-23 23:28 | +10 | SOL | DOWN | 0.35 | 0.62 | 2.37 |
| 12-23 23:28 | +5 | SOL | DOWN | 0.35 | 0.62 | 2.37 |
| 12-23 23:28 | +10 stop | ETH | DOWN | 0.23 | 0.56 | 2.99 |
| 12-23 23:28 | +5 | ETH | DOWN | 0.23 | 0.56 | 2.99 |
| 12-23 23:27 | +10 stop | BNB | UP | 0.65 | 0.93 | 2.59 |
| 12-23 23:27 | +15 | BNB | UP | 0.65 | 0.93 | 2.59 |
| 12-23 23:27 | +10 | BNB | UP | 0.65 | 0.93 | 2.59 |
| 12-23 23:27 | +5 | BNB | UP | 0.69 | 0.74 | 0.21 |
| 12-23 23:26 | +5 | HYPE | UP | 0.53 | open |  |
| 12-23 23:26 | +10 stop | HYPE | UP | 0.56 | 0.22 | -3.71 |
| 12-23 23:26 | +20 | HYPE | UP | 0.56 | open |  |
| 12-23 23:26 | +15 | HYPE | UP | 0.56 | open |  |
| 12-23 23:26 | +10 | HYPE | UP | 0.56 | open |  |
| 12-23 23:26 | +5 | HYPE | UP | 0.56 | 0.62 | 0.25 |
| 12-23 23:26 | +10 stop | ETH | DOWN | 0.60 | 0.77 | 1.40 |
| 12-23 23:25 | +20 | ZEC | DOWN | 0.69 | 0.91 | 1.94 |
| 12-23 23:25 | +15 | ZEC | DOWN | 0.69 | 0.86 | 1.47 |
| 12-23 23:25 | +5 | ZEC | DOWN | 0.69 | 0.86 | 1.47 |
| 12-23 23:24 | +10 stop | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-23 23:24 | +15 | NEAR | UP | 0.71 | 0.86 | 1.26 |
| 12-23 23:24 | +10 | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-23 23:24 | +5 | NEAR | UP | 0.71 | 0.79 | 0.53 |
| 12-23 23:24 | +10 stop | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-23 23:24 | +10 stop | SOL | DOWN | 0.53 | 0.74 | 1.78 |
| 12-23 23:24 | +15 | SOL | DOWN | 0.53 | 0.74 | 1.78 |
| 12-23 23:24 | +10 | SOL | DOWN | 0.53 | 0.74 | 1.78 |
| 12-23 23:24 | +5 | SOL | DOWN | 0.53 | 0.58 | 0.14 |
| 12-23 23:24 | +10 stop | XRP | UP | 0.70 | 0.93 | 2.05 |
| 12-23 23:24 | +10 | XRP | UP | 0.70 | 0.93 | 2.05 |
| 12-23 23:24 | +5 | XRP | UP | 0.70 | 0.77 | 0.42 |
| 12-23 23:23 | +10 stop | BNB | UP | 0.50 | 0.68 | 1.46 |
| 12-23 23:23 | +15 | BNB | UP | 0.51 | 0.68 | 1.36 |
| 12-23 23:23 | +10 | BNB | UP | 0.51 | 0.68 | 1.36 |
| 12-23 23:23 | +5 | BNB | UP | 0.51 | 0.57 | 0.24 |
| 12-23 23:23 | +10 stop | ETH | UP | 0.55 | 0.40 | -1.85 |
| 12-23 23:23 | +20 | ETH | UP | 0.55 | 0.87 | 2.94 |
| 12-23 23:23 | +15 | ETH | UP | 0.55 | 0.87 | 2.94 |
| 12-23 23:23 | +10 | ETH | UP | 0.56 | 0.87 | 2.84 |
