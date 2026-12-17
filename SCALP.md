# Range-Scalp Bot

*Updated Thu Dec 17 11:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88307 | 77007 | 11300 (229) | 1 | $-23867.87 | -4.3% |
| **+10¢** | 65537 | 52334 | 13203 (284) | 1 | $-22394.29 | -5.4% |
| **+15¢** | 54854 | 40642 | 14212 (360) | 1 | $-20162.78 | -5.9% |
| **+20¢** | 48812 | 33861 | 14951 (441) | 3 | $-18210.57 | -5.9% |
| **+10¢ (15¢ stop)** | 106905 | 106602 | 303 (185) | 2 | $-38872.53 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 11:27 | +10 stop | DOGE | DOWN | 0.54 | open |  |
| 12-17 11:27 | +10 | DOGE | DOWN | 0.52 | open |  |
| 12-17 11:27 | +5 | DOGE | DOWN | 0.52 | 0.57 | 0.14 |
| 12-17 11:27 | +15 | HYPE | UP | 0.60 | 0.76 | 1.30 |
| 12-17 11:27 | +10 | HYPE | UP | 0.60 | 0.76 | 1.30 |
| 12-17 11:26 | +10 stop | DOGE | UP | 0.62 | 0.38 | -2.72 |
| 12-17 11:26 | +10 stop | HYPE | UP | 0.68 | open |  |
| 12-17 11:25 | +10 stop | BTC | UP | 0.51 | 0.15 | -3.87 |
| 12-17 11:25 | +15 | SOL | DOWN | 0.67 | 0.92 | 2.28 |
| 12-17 11:25 | +5 | SOL | DOWN | 0.66 | 0.72 | 0.29 |
| 12-17 11:25 | +10 stop | ETH | DOWN | 0.56 | 0.75 | 1.58 |
| 12-17 11:24 | +10 stop | HYPE | DOWN | 0.58 | 0.40 | -2.15 |
| 12-17 11:24 | +5 | HYPE | DOWN | 0.58 | open |  |
| 12-17 11:23 | +10 stop | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-17 11:23 | +10 | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-17 11:23 | +10 stop | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-17 11:23 | +10 stop | BTC | DOWN | 0.57 | 0.37 | -2.35 |
| 12-17 11:23 | +10 stop | ETH | UP | 0.65 | 0.47 | -2.14 |
| 12-17 11:23 | +5 | SOL | DOWN | 0.63 | 0.69 | 0.28 |
| 12-17 11:22 | +10 stop | HYPE | DOWN | 0.71 | 0.46 | -2.83 |
| 12-17 11:22 | +5 | HYPE | DOWN | 0.62 | 0.70 | 0.48 |
| 12-17 11:22 | +10 stop | NEAR | DOWN | 0.63 | 0.75 | 0.87 |
| 12-17 11:22 | +10 stop | DOGE | UP | 0.56 | 0.67 | 0.76 |
| 12-17 11:21 | +5 | HYPE | UP | 0.42 | 0.58 | 1.24 |
| 12-17 11:21 | +10 stop | DOGE | UP | 0.56 | 0.66 | 0.69 |
| 12-17 11:21 | +10 stop | XRP | UP | 0.50 | 0.33 | -2.04 |
| 12-17 11:21 | +10 stop | BNB | UP | 0.57 | 0.35 | -2.54 |
| 12-17 11:21 | +10 stop | BTC | UP | 0.66 | 0.49 | -2.04 |
| 12-17 11:20 | +10 stop | HYPE | UP | 0.54 | 0.39 | -1.85 |
| 12-17 11:20 | +5 | NEAR | DOWN | 0.66 | 0.71 | 0.20 |
| 12-17 11:20 | +10 stop | BNB | DOWN | 0.57 | 0.68 | 0.76 |
| 12-17 11:20 | +10 stop | BTC | DOWN | 0.52 | 0.63 | 0.75 |
| 12-17 11:20 | +10 stop | ZEC | DOWN | 0.66 | 0.45 | -2.44 |
| 12-17 11:20 | +10 | ZEC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-17 11:20 | +5 | ZEC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-17 11:20 | +10 stop | XRP | DOWN | 0.60 | 0.40 | -2.34 |
| 12-17 11:19 | +5 | SOL | UP | 0.52 | 0.58 | 0.24 |
| 12-17 11:19 | +10 stop | DOGE | UP | 0.55 | 0.69 | 1.07 |
| 12-17 11:19 | +10 stop | BNB | DOWN | 0.56 | 0.67 | 0.76 |
| 12-17 11:18 | +10 stop | ETH | UP | 0.60 | 0.81 | 1.82 |
