# Range-Scalp Bot

*Updated Sat Dec 19 19:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92048 | 80290 | 11758 (237) | 2 | $-24762.70 | -4.3% |
| **+10¢** | 68250 | 54495 | 13755 (294) | 2 | $-23345.90 | -5.4% |
| **+15¢** | 57134 | 42330 | 14804 (375) | 2 | $-20971.24 | -5.9% |
| **+20¢** | 50836 | 35270 | 15566 (459) | 3 | $-18873.46 | -5.9% |
| **+10¢ (15¢ stop)** | 111301 | 110982 | 319 (192) | 2 | $-40335.54 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 19:55 | +10 stop | ZEC | UP | 0.57 | open |  |
| 12-19 19:54 | +5 | SOL | DOWN | 0.69 | 0.78 | 0.62 |
| 12-19 19:53 | +10 stop | SOL | DOWN | 0.71 | 0.83 | 0.95 |
| 12-19 19:53 | +10 stop | ZEC | DOWN | 0.60 | 0.41 | -2.24 |
| 12-19 19:53 | +10 stop | BTC | DOWN | 0.70 | 0.87 | 1.47 |
| 12-19 19:52 | +10 stop | BNB | DOWN | 0.63 | 0.77 | 1.10 |
| 12-19 19:52 | +10 | BNB | DOWN | 0.63 | 0.77 | 1.10 |
| 12-19 19:52 | +5 | BNB | DOWN | 0.67 | 0.77 | 0.71 |
| 12-19 19:52 | +5 | DOGE | UP | 0.64 | open |  |
| 12-19 19:52 | +10 stop | SOL | DOWN | 0.60 | 0.71 | 0.78 |
| 12-19 19:51 | +10 stop | ZEC | DOWN | 0.50 | 0.62 | 0.85 |
| 12-19 19:51 | +10 stop | DOGE | UP | 0.62 | open |  |
| 12-19 19:51 | +15 | DOGE | UP | 0.61 | open |  |
| 12-19 19:51 | +10 | DOGE | UP | 0.61 | open |  |
| 12-19 19:51 | +5 | DOGE | UP | 0.61 | 0.70 | 0.58 |
| 12-19 19:51 | +10 stop | ZEC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-19 19:51 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-19 19:51 | +5 | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-19 19:50 | +5 | ETH | DOWN | 0.63 | 0.79 | 1.31 |
| 12-19 19:49 | +10 stop | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-19 19:49 | +5 | ETH | DOWN | 0.55 | 0.64 | 0.55 |
| 12-19 19:49 | +10 stop | XRP | DOWN | 0.50 | 0.65 | 1.16 |
| 12-19 19:49 | +10 stop | BTC | DOWN | 0.64 | 0.40 | -2.74 |
| 12-19 19:48 | +10 stop | DOGE | UP | 0.64 | 0.74 | 0.69 |
| 12-19 19:48 | +10 | DOGE | UP | 0.64 | 0.74 | 0.69 |
| 12-19 19:48 | +10 stop | SOL | UP | 0.58 | 0.43 | -1.86 |
| 12-19 19:48 | +5 | DOGE | UP | 0.69 | 0.74 | 0.21 |
| 12-19 19:47 | +10 stop | ZEC | UP | 0.65 | 0.39 | -2.93 |
| 12-19 19:47 | +20 | ZEC | UP | 0.65 | open |  |
| 12-19 19:47 | +15 | ZEC | UP | 0.65 | open |  |
| 12-19 19:47 | +10 | ZEC | UP | 0.65 | open |  |
| 12-19 19:47 | +5 | ZEC | UP | 0.65 | open |  |
| 12-19 19:46 | +10 stop | ETH | DOWN | 0.57 | 0.79 | 1.90 |
| 12-19 19:46 | +20 | ETH | DOWN | 0.57 | 0.79 | 1.90 |
| 12-19 19:46 | +15 | ETH | DOWN | 0.57 | 0.79 | 1.90 |
| 12-19 19:46 | +10 | ETH | DOWN | 0.56 | 0.79 | 2.00 |
| 12-19 19:46 | +5 | ETH | DOWN | 0.56 | 0.61 | 0.15 |
| 12-19 19:46 | +10 stop | NEAR | DOWN | 0.63 | 0.48 | -1.85 |
| 12-19 19:46 | +20 | NEAR | DOWN | 0.63 | 0.83 | 1.73 |
| 12-19 19:46 | +15 | NEAR | DOWN | 0.63 | 0.78 | 1.20 |
