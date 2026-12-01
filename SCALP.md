# Range-Scalp Bot

*Updated Tue Dec 01 08:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77230 | 67346 | 9884 (172) | 0 | $-21071.13 | -4.3% |
| **+10¢** | 57489 | 45935 | 11554 (219) | 0 | $-19780.46 | -5.5% |
| **+15¢** | 48148 | 35707 | 12441 (279) | 0 | $-17814.98 | -5.9% |
| **+20¢** | 42840 | 29749 | 13091 (349) | 0 | $-16155.01 | -6.0% |
| **+10¢ (15¢ stop)** | 94050 | 93821 | 229 (138) | 0 | $-34945.45 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 08:28 | +10 stop | ZEC | DOWN | 0.38 | 0.65 | 2.37 |
| 12-01 08:28 | +5 | ZEC | DOWN | 0.38 | 0.65 | 2.37 |
| 12-01 08:27 | +10 stop | BNB | DOWN | 0.69 | 0.44 | -2.83 |
| 12-01 08:27 | +20 | BNB | DOWN | 0.69 | 0.96 | 2.49 |
| 12-01 08:27 | +15 | BNB | DOWN | 0.69 | 0.96 | 2.49 |
| 12-01 08:27 | +10 | BNB | DOWN | 0.69 | 0.81 | 0.94 |
| 12-01 08:27 | +5 | BNB | DOWN | 0.69 | 0.81 | 0.94 |
| 12-01 08:25 | +10 stop | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-01 08:25 | +10 stop | BNB | DOWN | 0.70 | 0.81 | 0.84 |
| 12-01 08:25 | +10 | BNB | DOWN | 0.70 | 0.81 | 0.79 |
| 12-01 08:25 | +5 | BNB | DOWN | 0.70 | 0.81 | 0.79 |
| 12-01 08:25 | +5 | ZEC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-01 08:24 | +5 | BTC | UP | 0.56 | 0.64 | 0.45 |
| 12-01 08:23 | +10 stop | ZEC | UP | 0.50 | 0.31 | -2.23 |
| 12-01 08:23 | +15 | ZEC | UP | 0.50 | no | -5.18 |
| 12-01 08:23 | +10 | ZEC | UP | 0.50 | no | -5.18 |
| 12-01 08:23 | +5 | ZEC | UP | 0.50 | 0.58 | 0.44 |
| 12-01 08:22 | +10 stop | ETH | DOWN | 0.60 | 0.73 | 1.03 |
| 12-01 08:22 | +15 | ETH | DOWN | 0.60 | 0.77 | 1.44 |
| 12-01 08:22 | +10 stop | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-01 08:22 | +5 | SOL | DOWN | 0.67 | 0.79 | 0.92 |
| 12-01 08:22 | +10 stop | XRP | DOWN | 0.59 | 0.72 | 0.98 |
| 12-01 08:22 | +10 | ETH | DOWN | 0.64 | 0.77 | 1.00 |
| 12-01 08:22 | +10 stop | BTC | UP | 0.65 | 0.41 | -2.73 |
| 12-01 08:22 | +20 | BTC | UP | 0.65 | 0.89 | 2.17 |
| 12-01 08:22 | +10 | BTC | UP | 0.65 | 0.89 | 2.17 |
| 12-01 08:22 | +5 | BTC | UP | 0.65 | 0.74 | 0.60 |
| 12-01 08:22 | +10 stop | BNB | DOWN | 0.53 | 0.68 | 1.16 |
| 12-01 08:22 | +10 stop | ZEC | UP | 0.56 | 0.71 | 1.13 |
| 12-01 08:22 | +10 | ZEC | UP | 0.56 | 0.71 | 1.13 |
| 12-01 08:21 | +10 stop | ETH | DOWN | 0.54 | 0.66 | 0.86 |
| 12-01 08:21 | +10 stop | XRP | UP | 0.60 | 0.38 | -2.54 |
| 12-01 08:20 | +10 stop | HYPE | DOWN | 0.61 | 0.73 | 0.89 |
| 12-01 08:20 | +10 stop | SOL | DOWN | 0.54 | 0.70 | 1.27 |
| 12-01 08:20 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-01 08:19 | +5 | HYPE | DOWN | 0.65 | 0.73 | 0.50 |
| 12-01 08:19 | +10 stop | BTC | UP | 0.70 | 0.80 | 0.73 |
| 12-01 08:19 | +15 | BTC | UP | 0.70 | 0.89 | 1.68 |
| 12-01 08:19 | +10 | BTC | UP | 0.70 | 0.80 | 0.73 |
| 12-01 08:19 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
