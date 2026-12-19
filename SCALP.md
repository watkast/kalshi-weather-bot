# Range-Scalp Bot

*Updated Sat Dec 19 21:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92148 | 80375 | 11773 (237) | 3 | $-24801.31 | -4.3% |
| **+10¢** | 68325 | 54552 | 13773 (294) | 3 | $-23398.35 | -5.4% |
| **+15¢** | 57196 | 42373 | 14823 (375) | 4 | $-21027.56 | -5.9% |
| **+20¢** | 50891 | 35304 | 15587 (459) | 4 | $-18937.09 | -5.9% |
| **+10¢ (15¢ stop)** | 111430 | 111111 | 319 (192) | 0 | $-40399.51 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 21:27 | +10 stop | BTC | UP | 0.67 | 0.47 | -2.34 |
| 12-19 21:27 | +15 | BTC | UP | 0.67 | open |  |
| 12-19 21:27 | +10 | BTC | UP | 0.66 | open |  |
| 12-19 21:27 | +5 | BTC | UP | 0.66 | open |  |
| 12-19 21:27 | +10 stop | SOL | DOWN | 0.64 | 0.80 | 1.31 |
| 12-19 21:26 | +5 | DOGE | UP | 0.60 | open |  |
| 12-19 21:25 | +10 stop | ZEC | DOWN | 0.62 | 0.91 | 2.65 |
| 12-19 21:25 | +10 stop | DOGE | UP | 0.61 | 0.35 | -2.93 |
| 12-19 21:25 | +15 | DOGE | UP | 0.60 | open |  |
| 12-19 21:25 | +10 | DOGE | UP | 0.60 | open |  |
| 12-19 21:25 | +5 | DOGE | UP | 0.58 | 0.66 | 0.46 |
| 12-19 21:24 | +10 stop | ZEC | UP | 0.65 | 0.42 | -2.64 |
| 12-19 21:24 | +10 stop | SOL | UP | 0.70 | 0.53 | -2.02 |
| 12-19 21:23 | +10 stop | ZEC | DOWN | 0.64 | 0.30 | -3.67 |
| 12-19 21:23 | +20 | ZEC | DOWN | 0.64 | 0.91 | 2.52 |
| 12-19 21:23 | +15 | ZEC | DOWN | 0.64 | 0.91 | 2.52 |
| 12-19 21:23 | +10 | ZEC | DOWN | 0.62 | 0.91 | 2.70 |
| 12-19 21:23 | +5 | ZEC | DOWN | 0.62 | 0.91 | 2.70 |
| 12-19 21:21 | +10 stop | DOGE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-19 21:21 | +10 stop | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-19 21:21 | +5 | BTC | UP | 0.68 | 0.73 | 0.20 |
| 12-19 21:21 | +10 stop | XRP | DOWN | 0.59 | 0.71 | 0.88 |
| 12-19 21:21 | +10 stop | BNB | DOWN | 0.71 | 0.87 | 1.37 |
| 12-19 21:21 | +10 | BNB | DOWN | 0.71 | 0.87 | 1.37 |
| 12-19 21:21 | +5 | BNB | DOWN | 0.71 | 0.77 | 0.32 |
| 12-19 21:21 | +10 stop | ETH | UP | 0.65 | 0.78 | 1.01 |
| 12-19 21:21 | +20 | ETH | UP | 0.66 | 0.86 | 1.75 |
| 12-19 21:21 | +15 | ETH | UP | 0.66 | 0.82 | 1.33 |
| 12-19 21:21 | +10 | ETH | UP | 0.66 | 0.78 | 0.91 |
| 12-19 21:21 | +5 | ETH | UP | 0.66 | 0.78 | 0.91 |
| 12-19 21:20 | +10 stop | SOL | UP | 0.64 | 0.46 | -2.15 |
| 12-19 21:20 | +10 stop | DOGE | UP | 0.55 | 0.38 | -2.05 |
| 12-19 21:20 | +10 stop | HYPE | DOWN | 0.59 | 0.37 | -2.54 |
| 12-19 21:19 | +10 stop | ZEC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-19 21:19 | +10 | ZEC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-19 21:19 | +5 | SOL | DOWN | 0.62 | 0.68 | 0.27 |
| 12-19 21:19 | +5 | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-19 21:19 | +10 stop | XRP | DOWN | 0.61 | 0.43 | -2.15 |
| 12-19 21:17 | +10 stop | DOGE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-19 21:17 | +5 | ZEC | DOWN | 0.59 | 0.65 | 0.27 |
