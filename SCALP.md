# Range-Scalp Bot

*Updated Sat Dec 19 20:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92115 | 80345 | 11770 (237) | 3 | $-24808.16 | -4.3% |
| **+10¢** | 68299 | 54530 | 13769 (294) | 4 | $-23400.53 | -5.5% |
| **+15¢** | 57176 | 42357 | 14819 (375) | 4 | $-21029.54 | -5.9% |
| **+20¢** | 50873 | 35291 | 15582 (459) | 4 | $-18932.59 | -5.9% |
| **+10¢ (15¢ stop)** | 111386 | 111067 | 319 (192) | 0 | $-40367.91 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 20:56 | +10 stop | BTC | DOWN | 0.66 | 0.41 | -2.83 |
| 12-19 20:56 | +10 stop | XRP | DOWN | 0.67 | 0.47 | -2.34 |
| 12-19 20:56 | +15 | XRP | DOWN | 0.67 | open |  |
| 12-19 20:56 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-19 20:56 | +5 | XRP | DOWN | 0.67 | 0.76 | 0.61 |
| 12-19 20:55 | +5 | SOL | UP | 0.64 | open |  |
| 12-19 20:55 | +10 stop | XRP | UP | 0.27 | 0.65 | 3.50 |
| 12-19 20:55 | +15 | XRP | UP | 0.27 | 0.65 | 3.50 |
| 12-19 20:55 | +10 | XRP | UP | 0.27 | 0.65 | 3.50 |
| 12-19 20:55 | +5 | XRP | UP | 0.27 | 0.65 | 3.50 |
| 12-19 20:54 | +10 stop | BTC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-19 20:51 | +20 | SOL | UP | 0.68 | open |  |
| 12-19 20:51 | +15 | SOL | UP | 0.68 | open |  |
| 12-19 20:51 | +5 | SOL | UP | 0.68 | 0.73 | 0.20 |
| 12-19 20:50 | +10 stop | BTC | UP | 0.68 | 0.52 | -1.94 |
| 12-19 20:49 | +10 stop | SOL | UP | 0.68 | 0.49 | -2.24 |
| 12-19 20:49 | +10 | SOL | UP | 0.68 | open |  |
| 12-19 20:49 | +5 | SOL | UP | 0.63 | 0.74 | 0.79 |
| 12-19 20:49 | +10 stop | ETH | UP | 0.60 | 0.71 | 0.78 |
| 12-19 20:48 | +10 | BNB | UP | 0.71 | 0.84 | 1.05 |
| 12-19 20:48 | +5 | BNB | UP | 0.71 | 0.76 | 0.22 |
| 12-19 20:48 | +10 stop | XRP | UP | 0.61 | 0.72 | 0.78 |
| 12-19 20:48 | +20 | XRP | UP | 0.61 | open |  |
| 12-19 20:48 | +15 | XRP | UP | 0.61 | 0.76 | 1.20 |
| 12-19 20:48 | +10 | XRP | UP | 0.61 | 0.72 | 0.78 |
| 12-19 20:48 | +5 | XRP | UP | 0.61 | 0.72 | 0.78 |
| 12-19 20:47 | +10 stop | ETH | DOWN | 0.58 | 0.42 | -1.96 |
| 12-19 20:47 | +20 | ETH | DOWN | 0.58 | open |  |
| 12-19 20:47 | +15 | ETH | DOWN | 0.58 | open |  |
| 12-19 20:47 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-19 20:47 | +5 | ETH | DOWN | 0.58 | open |  |
| 12-19 20:47 | +5 | DOGE | UP | 0.59 | 0.66 | 0.37 |
| 12-19 20:47 | +10 stop | BTC | DOWN | 0.67 | 0.47 | -2.34 |
| 12-19 20:47 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-19 20:47 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-19 20:47 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-19 20:47 | +5 | BTC | DOWN | 0.67 | open |  |
| 12-19 20:46 | +10 stop | ZEC | UP | 0.63 | 0.78 | 1.20 |
| 12-19 20:46 | +10 | ZEC | UP | 0.63 | 0.78 | 1.20 |
| 12-19 20:46 | +5 | ZEC | UP | 0.62 | 0.71 | 0.58 |
