# Range-Scalp Bot

*Updated Mon Dec 14 11:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86162 | 75142 | 11020 (215) | 4 | $-23363.23 | -4.3% |
| **+10¢** | 63977 | 51085 | 12892 (269) | 7 | $-22016.63 | -5.5% |
| **+15¢** | 53544 | 39659 | 13885 (338) | 7 | $-19963.81 | -5.9% |
| **+20¢** | 47648 | 33039 | 14609 (416) | 7 | $-18085.45 | -6.1% |
| **+10¢ (15¢ stop)** | 104514 | 104227 | 287 (174) | 0 | $-38333.36 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 10:57 | +10 stop | NEAR | DOWN | 0.69 | 0.91 | 1.99 |
| 12-14 10:57 | +5 | NEAR | DOWN | 0.69 | 0.91 | 1.99 |
| 12-14 10:57 | +20 | ZEC | DOWN | 0.62 | open |  |
| 12-14 10:57 | +15 | ZEC | DOWN | 0.62 | open |  |
| 12-14 10:56 | +10 | ZEC | DOWN | 0.66 | open |  |
| 12-14 10:55 | +10 stop | ZEC | DOWN | 0.63 | 0.36 | -3.04 |
| 12-14 10:54 | +5 | ZEC | UP | 0.67 | 0.74 | 0.40 |
| 12-14 10:54 | +10 stop | ZEC | UP | 0.58 | 0.43 | -1.86 |
| 12-14 10:54 | +5 | ZEC | UP | 0.58 | 0.64 | 0.25 |
| 12-14 10:53 | +10 stop | NEAR | DOWN | 0.70 | 0.84 | 1.15 |
| 12-14 10:53 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.32 |
| 12-14 10:53 | +10 stop | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-14 10:53 | +10 stop | XRP | UP | 0.50 | 0.26 | -2.72 |
| 12-14 10:53 | +10 stop | BTC | DOWN | 0.68 | 0.82 | 1.13 |
| 12-14 10:52 | +10 stop | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-14 10:52 | +5 | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-14 10:52 | +10 stop | ETH | DOWN | 0.71 | 0.56 | -1.83 |
| 12-14 10:51 | +10 stop | SOL | DOWN | 0.57 | 0.71 | 1.10 |
| 12-14 10:51 | +10 stop | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-14 10:51 | +10 stop | XRP | UP | 0.71 | 0.52 | -2.23 |
| 12-14 10:50 | +5 | ZEC | UP | 0.66 | 0.71 | 0.19 |
| 12-14 10:49 | +10 stop | ZEC | UP | 0.70 | 0.83 | 1.06 |
| 12-14 10:49 | +5 | HYPE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-14 10:49 | +10 stop | SOL | DOWN | 0.67 | 0.51 | -1.94 |
| 12-14 10:49 | +10 stop | NEAR | DOWN | 0.54 | 0.36 | -2.12 |
| 12-14 10:49 | +10 stop | DOGE | DOWN | 0.68 | 0.50 | -2.14 |
| 12-14 10:48 | +10 stop | XRP | DOWN | 0.58 | 0.43 | -1.86 |
| 12-14 10:48 | +5 | XRP | DOWN | 0.58 | 0.73 | 1.14 |
| 12-14 10:48 | +5 | ZEC | UP | 0.63 | 0.69 | 0.28 |
| 12-14 10:48 | +10 stop | ETH | DOWN | 0.65 | 0.49 | -1.94 |
| 12-14 10:48 | +5 | XRP | UP | 0.44 | 0.59 | 1.15 |
| 12-14 10:48 | +5 | ETH | DOWN | 0.65 | 0.74 | 0.61 |
| 12-14 10:48 | +5 | HYPE | DOWN | 0.57 | 0.62 | 0.15 |
| 12-14 10:47 | +10 stop | BNB | DOWN | 0.64 | 0.47 | -2.02 |
| 12-14 10:47 | +10 stop | BTC | DOWN | 0.60 | 0.42 | -2.15 |
| 12-14 10:47 | +10 stop | HYPE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-14 10:47 | +10 stop | SOL | DOWN | 0.57 | 0.71 | 1.07 |
| 12-14 10:47 | +10 stop | DOGE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-14 10:47 | +10 stop | ZEC | DOWN | 0.50 | 0.34 | -1.91 |
| 12-14 10:47 | +20 | ZEC | DOWN | 0.50 | 0.72 | 1.90 |
