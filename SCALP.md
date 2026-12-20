# Range-Scalp Bot

*Updated Sun Dec 20 21:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93826 | 81842 | 11984 (246) | 2 | $-25183.20 | -4.3% |
| **+10¢** | 69542 | 55514 | 14028 (303) | 2 | $-23849.63 | -5.5% |
| **+15¢** | 58203 | 43117 | 15086 (385) | 1 | $-21359.75 | -5.9% |
| **+20¢** | 51760 | 35901 | 15859 (470) | 2 | $-19235.59 | -5.9% |
| **+10¢ (15¢ stop)** | 113394 | 113066 | 328 (198) | 0 | $-41071.07 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 21:58 | +10 stop | DOGE | UP | 0.50 | 0.68 | 1.46 |
| 12-20 21:57 | +10 stop | SOL | UP | 0.66 | 0.86 | 1.75 |
| 12-20 21:56 | +10 stop | DOGE | DOWN | 0.56 | 0.41 | -1.85 |
| 12-20 21:56 | +10 stop | SOL | DOWN | 0.53 | 0.31 | -2.53 |
| 12-20 21:55 | +10 stop | ETH | DOWN | 0.68 | 0.48 | -2.34 |
| 12-20 21:55 | +10 stop | DOGE | UP | 0.49 | 0.34 | -1.84 |
| 12-20 21:54 | +10 stop | SOL | UP | 0.65 | 0.41 | -2.73 |
| 12-20 21:53 | +10 stop | ETH | DOWN | 0.66 | 0.50 | -1.94 |
| 12-20 21:53 | +10 | ETH | DOWN | 0.66 | open |  |
| 12-20 21:53 | +5 | ETH | DOWN | 0.66 | open |  |
| 12-20 21:53 | +5 | BTC | UP | 0.61 | 0.71 | 0.68 |
| 12-20 21:53 | +10 stop | BTC | UP | 0.61 | 0.71 | 0.68 |
| 12-20 21:53 | +10 | BTC | UP | 0.61 | 0.71 | 0.68 |
| 12-20 21:52 | +10 stop | DOGE | DOWN | 0.64 | 0.46 | -2.15 |
| 12-20 21:52 | +5 | BTC | UP | 0.57 | 0.66 | 0.56 |
| 12-20 21:52 | +10 stop | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-20 21:52 | +15 | BNB | UP | 0.70 | 0.86 | 1.36 |
| 12-20 21:52 | +10 | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-20 21:52 | +5 | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-20 21:52 | +10 stop | XRP | DOWN | 0.67 | 0.81 | 1.13 |
| 12-20 21:52 | +10 stop | ZEC | UP | 0.46 | 0.56 | 0.64 |
| 12-20 21:52 | +15 | ZEC | UP | 0.46 | 0.69 | 1.97 |
| 12-20 21:52 | +10 | ZEC | UP | 0.46 | 0.56 | 0.64 |
| 12-20 21:52 | +5 | ZEC | UP | 0.46 | 0.56 | 0.64 |
| 12-20 21:52 | +10 stop | BTC | UP | 0.56 | 0.66 | 0.66 |
| 12-20 21:52 | +10 | BTC | UP | 0.56 | 0.66 | 0.66 |
| 12-20 21:52 | +5 | BTC | UP | 0.56 | 0.62 | 0.25 |
| 12-20 21:51 | +10 stop | SOL | UP | 0.69 | 0.52 | -2.03 |
| 12-20 21:51 | +10 | SOL | UP | 0.69 | 0.86 | 1.46 |
| 12-20 21:51 | +5 | SOL | UP | 0.69 | 0.75 | 0.31 |
| 12-20 21:51 | +10 stop | DOGE | UP | 0.62 | 0.39 | -2.64 |
| 12-20 21:51 | +10 | DOGE | UP | 0.63 | 0.77 | 1.10 |
| 12-20 21:50 | +5 | DOGE | UP | 0.70 | 0.77 | 0.42 |
| 12-20 21:48 | +10 stop | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-20 21:48 | +10 | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-20 21:48 | +5 | NEAR | UP | 0.71 | 0.76 | 0.22 |
| 12-20 21:46 | +5 | ZEC | UP | 0.65 | 0.72 | 0.39 |
| 12-20 21:46 | +10 stop | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-20 21:46 | +20 | DOGE | UP | 0.61 | open |  |
| 12-20 21:46 | +15 | DOGE | UP | 0.61 | 0.77 | 1.30 |
