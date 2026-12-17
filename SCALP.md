# Range-Scalp Bot

*Updated Thu Dec 17 01:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87851 | 76600 | 11251 (224) | 0 | $-23844.90 | -4.3% |
| **+10¢** | 65206 | 52060 | 13146 (279) | 0 | $-22377.28 | -5.5% |
| **+15¢** | 54580 | 40430 | 14150 (353) | 0 | $-20177.94 | -5.9% |
| **+20¢** | 48575 | 33689 | 14886 (433) | 0 | $-18243.13 | -6.0% |
| **+10¢ (15¢ stop)** | 106376 | 106076 | 300 (182) | 0 | $-38776.49 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 00:56 | +10 stop | ZEC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-17 00:55 | +10 stop | SOL | DOWN | 0.69 | 0.87 | 1.57 |
| 12-17 00:55 | +20 | SOL | DOWN | 0.69 | 0.93 | 2.22 |
| 12-17 00:55 | +15 | SOL | DOWN | 0.69 | 0.87 | 1.57 |
| 12-17 00:55 | +10 | SOL | DOWN | 0.69 | 0.87 | 1.57 |
| 12-17 00:55 | +5 | SOL | DOWN | 0.69 | 0.76 | 0.42 |
| 12-17 00:53 | +10 stop | ZEC | UP | 0.59 | 0.44 | -1.85 |
| 12-17 00:53 | +5 | ZEC | UP | 0.59 | no | -6.07 |
| 12-17 00:52 | +20 | ZEC | DOWN | 0.53 | 0.78 | 2.19 |
| 12-17 00:52 | +5 | ZEC | DOWN | 0.53 | 0.58 | 0.14 |
| 12-17 00:50 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-17 00:50 | +5 | SOL | DOWN | 0.65 | 0.74 | 0.60 |
| 12-17 00:50 | +10 stop | BNB | DOWN | 0.69 | 0.86 | 1.48 |
| 12-17 00:49 | +15 | ZEC | DOWN | 0.69 | 0.97 | 2.67 |
| 12-17 00:49 | +10 stop | ZEC | DOWN | 0.67 | 0.51 | -1.93 |
| 12-17 00:48 | +10 stop | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 12-17 00:48 | +10 | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 12-17 00:48 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
| 12-17 00:48 | +10 stop | BNB | DOWN | 0.53 | 0.65 | 0.86 |
| 12-17 00:48 | +15 | ZEC | DOWN | 0.50 | 0.65 | 1.16 |
| 12-17 00:47 | +5 | BTC | DOWN | 0.59 | 0.68 | 0.57 |
| 12-17 00:47 | +10 stop | ETH | DOWN | 0.64 | 0.77 | 1.02 |
| 12-17 00:47 | +10 stop | ZEC | DOWN | 0.67 | 0.50 | -2.04 |
| 12-17 00:47 | +10 | ZEC | DOWN | 0.66 | 0.78 | 0.91 |
| 12-17 00:47 | +10 stop | SOL | DOWN | 0.61 | 0.74 | 1.01 |
| 12-17 00:47 | +20 | SOL | DOWN | 0.61 | 0.82 | 1.84 |
| 12-17 00:47 | +15 | SOL | DOWN | 0.61 | 0.82 | 1.84 |
| 12-17 00:47 | +10 | SOL | DOWN | 0.61 | 0.74 | 1.01 |
| 12-17 00:47 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.19 |
| 12-17 00:47 | +10 stop | XRP | DOWN | 0.68 | 0.86 | 1.55 |
| 12-17 00:47 | +20 | XRP | DOWN | 0.67 | 0.88 | 1.86 |
| 12-17 00:47 | +15 | XRP | DOWN | 0.67 | 0.86 | 1.65 |
| 12-17 00:47 | +10 | XRP | DOWN | 0.67 | 0.86 | 1.65 |
| 12-17 00:47 | +5 | XRP | DOWN | 0.67 | 0.73 | 0.30 |
| 12-17 00:47 | +10 stop | DOGE | DOWN | 0.69 | 0.82 | 1.05 |
| 12-17 00:47 | +20 | DOGE | DOWN | 0.69 | 0.91 | 1.97 |
| 12-17 00:47 | +15 | DOGE | DOWN | 0.69 | 0.88 | 1.68 |
| 12-17 00:47 | +10 | DOGE | DOWN | 0.69 | 0.82 | 1.05 |
| 12-17 00:47 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-17 00:47 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.21 |
