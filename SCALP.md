# Range-Scalp Bot

*Updated Sun Dec 27 09:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102966 | 89870 | 13096 (270) | 0 | $-27346.57 | -4.2% |
| **+10¢** | 76109 | 60751 | 15358 (329) | 0 | $-26142.88 | -5.5% |
| **+15¢** | 63656 | 47155 | 16501 (413) | 0 | $-23346.69 | -5.8% |
| **+20¢** | 56628 | 39260 | 17368 (513) | 0 | $-21035.45 | -5.9% |
| **+10¢ (15¢ stop)** | 123889 | 123523 | 366 (219) | 0 | $-44053.07 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 09:40 | +10 stop | NEAR | DOWN | 0.71 | 0.55 | -1.92 |
| 12-27 09:40 | +20 | NEAR | DOWN | 0.71 | 0.92 | 1.89 |
| 12-27 09:40 | +15 | NEAR | DOWN | 0.71 | 0.86 | 1.27 |
| 12-27 09:40 | +10 | NEAR | DOWN | 0.70 | 0.86 | 1.36 |
| 12-27 09:40 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.32 |
| 12-27 09:33 | +10 stop | NEAR | DOWN | 0.64 | 0.77 | 1.00 |
| 12-27 09:33 | +20 | NEAR | DOWN | 0.64 | 0.86 | 1.94 |
| 12-27 09:33 | +15 | NEAR | DOWN | 0.64 | 0.79 | 1.21 |
| 12-27 09:33 | +10 | NEAR | DOWN | 0.64 | 0.77 | 1.00 |
| 12-27 09:33 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 09:24 | +10 stop | ZEC | DOWN | 0.70 | 0.45 | -2.83 |
| 12-27 09:24 | +5 | ZEC | DOWN | 0.70 | 0.78 | 0.52 |
| 12-27 09:23 | +10 stop | NEAR | UP | 0.54 | 0.70 | 1.27 |
| 12-27 09:23 | +10 stop | BNB | UP | 0.71 | 0.83 | 0.95 |
| 12-27 09:23 | +10 stop | ZEC | UP | 0.55 | 0.34 | -2.40 |
| 12-27 09:22 | +10 | NEAR | DOWN | 0.54 | yes | -5.58 |
| 12-27 09:22 | +5 | NEAR | DOWN | 0.54 | yes | -5.58 |
| 12-27 09:22 | +5 | ETH | UP | 0.66 | 0.72 | 0.29 |
| 12-27 09:21 | +10 stop | SOL | UP | 0.65 | 0.75 | 0.70 |
| 12-27 09:21 | +10 stop | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-27 09:21 | +10 | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-27 09:20 | +5 | ETH | UP | 0.59 | 0.64 | 0.16 |
| 12-27 09:20 | +10 stop | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-27 09:20 | +10 stop | NEAR | DOWN | 0.67 | 0.52 | -1.84 |
| 12-27 09:20 | +5 | NEAR | DOWN | 0.67 | 0.76 | 0.61 |
| 12-27 09:20 | +5 | ZEC | DOWN | 0.57 | 0.65 | 0.46 |
| 12-27 09:20 | +10 stop | ETH | DOWN | 0.49 | 0.33 | -1.94 |
| 12-27 09:20 | +20 | ETH | DOWN | 0.49 | yes | -5.08 |
| 12-27 09:20 | +15 | ETH | DOWN | 0.49 | yes | -5.08 |
| 12-27 09:20 | +10 | ETH | DOWN | 0.49 | yes | -5.08 |
| 12-27 09:20 | +5 | ETH | DOWN | 0.49 | 0.58 | 0.54 |
| 12-27 09:20 | +10 stop | SOL | DOWN | 0.46 | 0.56 | 0.64 |
| 12-27 09:20 | +10 stop | BNB | DOWN | 0.64 | 0.48 | -1.95 |
| 12-27 09:20 | +10 | BNB | DOWN | 0.64 | yes | -6.57 |
| 12-27 09:19 | +5 | BNB | DOWN | 0.65 | yes | -6.66 |
| 12-27 09:18 | +10 stop | XRP | UP | 0.61 | 0.75 | 1.09 |
| 12-27 09:18 | +5 | BTC | UP | 0.67 | 0.75 | 0.50 |
| 12-27 09:18 | +10 stop | DOGE | UP | 0.68 | 0.83 | 1.24 |
| 12-27 09:18 | +10 stop | HYPE | UP | 0.61 | 0.77 | 1.30 |
| 12-27 09:18 | +10 stop | NEAR | DOWN | 0.59 | 0.70 | 0.78 |
