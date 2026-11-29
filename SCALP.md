# Range-Scalp Bot

*Updated Sun Nov 29 00:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75192 | 65613 | 9579 (172) | 3 | $-20121.70 | -4.3% |
| **+10¢** | 56010 | 44829 | 11181 (218) | 2 | $-18690.65 | -5.3% |
| **+15¢** | 46894 | 34852 | 12042 (276) | 2 | $-16732.25 | -5.7% |
| **+20¢** | 41721 | 29049 | 12672 (344) | 2 | $-15067.82 | -5.8% |
| **+10¢ (15¢ stop)** | 91505 | 91285 | 220 (136) | 0 | $-33784.96 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 00:57 | +10 stop | XRP | DOWN | 0.20 | 0.56 | 3.30 |
| 11-29 00:56 | +5 | SOL | UP | 0.65 | 0.75 | 0.70 |
| 11-29 00:56 | +10 stop | ZEC | DOWN | 0.58 | 0.72 | 1.07 |
| 11-29 00:55 | +10 stop | SOL | UP | 0.64 | 0.75 | 0.79 |
| 11-29 00:55 | +5 | SOL | UP | 0.64 | 0.72 | 0.48 |
| 11-29 00:54 | +10 stop | XRP | UP | 0.59 | 0.42 | -2.05 |
| 11-29 00:54 | +10 stop | HYPE | DOWN | 0.70 | 0.83 | 1.06 |
| 11-29 00:53 | +10 stop | NEAR | UP | 0.56 | 0.26 | -3.32 |
| 11-29 00:53 | +10 stop | ZEC | UP | 0.69 | 0.50 | -2.23 |
| 11-29 00:53 | +10 stop | HYPE | DOWN | 0.67 | 0.52 | -1.84 |
| 11-29 00:52 | +5 | ETH | UP | 0.64 | 0.69 | 0.18 |
| 11-29 00:51 | +10 stop | SOL | DOWN | 0.54 | 0.37 | -2.05 |
| 11-29 00:50 | +5 | ETH | UP | 0.59 | 0.69 | 0.68 |
| 11-29 00:50 | +10 stop | ZEC | DOWN | 0.66 | 0.48 | -2.14 |
| 11-29 00:50 | +10 stop | XRP | DOWN | 0.68 | 0.53 | -1.84 |
| 11-29 00:50 | +5 | XRP | DOWN | 0.68 | open |  |
| 11-29 00:50 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 11-29 00:50 | +20 | BNB | UP | 0.66 | 0.87 | 1.86 |
| 11-29 00:50 | +15 | BNB | UP | 0.66 | 0.87 | 1.86 |
| 11-29 00:50 | +10 | BNB | UP | 0.66 | 0.76 | 0.71 |
| 11-29 00:50 | +5 | BNB | UP | 0.66 | 0.71 | 0.19 |
| 11-29 00:49 | +10 stop | BTC | UP | 0.57 | 0.67 | 0.66 |
| 11-29 00:49 | +20 | BTC | UP | 0.57 | 0.79 | 1.90 |
| 11-29 00:49 | +15 | BTC | UP | 0.57 | 0.74 | 1.38 |
| 11-29 00:49 | +10 | BTC | UP | 0.57 | 0.67 | 0.66 |
| 11-29 00:49 | +5 | BTC | UP | 0.57 | 0.67 | 0.66 |
| 11-29 00:49 | +10 stop | ETH | UP | 0.63 | 0.73 | 0.69 |
| 11-29 00:49 | +10 | ETH | UP | 0.63 | 0.73 | 0.69 |
| 11-29 00:49 | +5 | ETH | UP | 0.63 | 0.68 | 0.17 |
| 11-29 00:49 | +10 stop | ZEC | UP | 0.52 | 0.37 | -1.85 |
| 11-29 00:49 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 11-29 00:49 | +10 stop | DOGE | DOWN | 0.70 | 0.80 | 0.78 |
| 11-29 00:49 | +20 | DOGE | DOWN | 0.70 | 0.94 | 2.23 |
| 11-29 00:49 | +15 | DOGE | DOWN | 0.70 | 0.86 | 1.40 |
| 11-29 00:49 | +10 | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 11-29 00:49 | +5 | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 11-29 00:49 | +10 stop | SOL | UP | 0.64 | 0.46 | -2.15 |
| 11-29 00:49 | +20 | SOL | UP | 0.64 | 0.88 | 2.15 |
| 11-29 00:49 | +15 | SOL | UP | 0.64 | 0.88 | 2.15 |
| 11-29 00:49 | +10 | SOL | UP | 0.64 | 0.75 | 0.79 |
