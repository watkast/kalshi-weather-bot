# Range-Scalp Bot

*Updated Tue Dec 08 06:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82237 | 71709 | 10528 (195) | 0 | $-22419.46 | -4.3% |
| **+10¢** | 61123 | 48804 | 12319 (243) | 0 | $-21211.50 | -5.5% |
| **+15¢** | 51185 | 37931 | 13254 (307) | 1 | $-19112.69 | -6.0% |
| **+20¢** | 45555 | 31609 | 13946 (382) | 2 | $-17325.89 | -6.1% |
| **+10¢ (15¢ stop)** | 99884 | 99622 | 262 (156) | 0 | $-36890.12 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 06:42 | +10 stop | XRP | DOWN | 0.23 | 0.56 | 2.99 |
| 12-08 06:42 | +10 stop | ETH | UP | 0.60 | 0.87 | 2.45 |
| 12-08 06:41 | +10 stop | BTC | DOWN | 0.56 | 0.14 | -4.47 |
| 12-08 06:41 | +10 stop | XRP | DOWN | 0.45 | 0.58 | 0.94 |
| 12-08 06:39 | +10 stop | ETH | UP | 0.47 | 0.58 | 0.74 |
| 12-08 06:38 | +10 stop | XRP | UP | 0.59 | 0.25 | -3.71 |
| 12-08 06:38 | +10 | XRP | UP | 0.59 | 0.77 | 1.50 |
| 12-08 06:38 | +10 stop | BTC | DOWN | 0.58 | 0.72 | 1.07 |
| 12-08 06:37 | +5 | XRP | UP | 0.71 | 0.77 | 0.32 |
| 12-08 06:37 | +10 stop | ETH | UP | 0.67 | 0.49 | -2.09 |
| 12-08 06:36 | +10 stop | BTC | DOWN | 0.60 | 0.43 | -2.05 |
| 12-08 06:35 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-08 06:35 | +10 | SOL | DOWN | 0.63 | 0.74 | 0.79 |
| 12-08 06:35 | +10 stop | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-08 06:35 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.88 |
| 12-08 06:35 | +5 | ZEC | DOWN | 0.69 | 0.79 | 0.68 |
| 12-08 06:35 | +10 stop | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-08 06:35 | +10 stop | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-08 06:35 | +10 | XRP | UP | 0.61 | 0.72 | 0.78 |
| 12-08 06:35 | +5 | XRP | UP | 0.61 | 0.68 | 0.37 |
| 12-08 06:35 | +10 stop | ETH | UP | 0.65 | 0.50 | -1.84 |
| 12-08 06:35 | +10 | ETH | UP | 0.65 | 0.87 | 1.96 |
| 12-08 06:35 | +5 | ETH | UP | 0.66 | 0.87 | 1.86 |
| 12-08 06:34 | +5 | HYPE | DOWN | 0.69 | 0.78 | 0.62 |
| 12-08 06:34 | +5 | BTC | UP | 0.65 | 0.85 | 1.75 |
| 12-08 06:34 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.89 |
| 12-08 06:34 | +5 | DOGE | DOWN | 0.65 | 0.77 | 0.89 |
| 12-08 06:33 | +10 stop | ZEC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-08 06:33 | +20 | ZEC | DOWN | 0.57 | 0.79 | 1.90 |
| 12-08 06:33 | +15 | ZEC | DOWN | 0.57 | 0.79 | 1.90 |
| 12-08 06:33 | +10 | ZEC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-08 06:33 | +5 | ZEC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-08 06:33 | +10 stop | BNB | UP | 0.60 | 0.40 | -2.34 |
| 12-08 06:33 | +10 stop | BTC | UP | 0.64 | 0.40 | -2.74 |
| 12-08 06:33 | +20 | BTC | UP | 0.64 | 0.85 | 1.84 |
| 12-08 06:33 | +15 | BTC | UP | 0.63 | 0.85 | 1.94 |
| 12-08 06:33 | +10 | BTC | UP | 0.63 | 0.85 | 1.94 |
| 12-08 06:33 | +5 | BTC | UP | 0.63 | 0.71 | 0.48 |
| 12-08 06:32 | +10 stop | XRP | UP | 0.67 | 0.78 | 0.81 |
| 12-08 06:32 | +20 | XRP | UP | 0.67 | open |  |
