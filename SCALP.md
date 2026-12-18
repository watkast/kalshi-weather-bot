# Range-Scalp Bot

*Updated Fri Dec 18 11:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89887 | 78397 | 11490 (230) | 1 | $-24246.42 | -4.3% |
| **+10¢** | 66677 | 53246 | 13431 (286) | 1 | $-22772.49 | -5.4% |
| **+15¢** | 55823 | 41375 | 14448 (363) | 3 | $-20419.39 | -5.8% |
| **+20¢** | 49671 | 34477 | 15194 (446) | 4 | $-18359.60 | -5.9% |
| **+10¢ (15¢ stop)** | 108774 | 108469 | 305 (185) | 0 | $-39512.11 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 11:26 | +5 | HYPE | UP | 0.67 | open |  |
| 12-18 11:25 | +10 stop | DOGE | DOWN | 0.61 | 0.76 | 1.20 |
| 12-18 11:25 | +10 stop | HYPE | UP | 0.54 | 0.68 | 1.06 |
| 12-18 11:25 | +15 | HYPE | UP | 0.54 | 0.69 | 1.17 |
| 12-18 11:25 | +10 | HYPE | UP | 0.54 | 0.68 | 1.06 |
| 12-18 11:25 | +5 | HYPE | UP | 0.55 | 0.60 | 0.15 |
| 12-18 11:24 | +10 stop | DOGE | UP | 0.66 | 0.34 | -3.52 |
| 12-18 11:23 | +10 stop | BTC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-18 11:23 | +5 | BTC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-18 11:22 | +10 stop | ETH | UP | 0.65 | 0.34 | -3.42 |
| 12-18 11:22 | +10 stop | BNB | UP | 0.66 | 0.47 | -2.24 |
| 12-18 11:22 | +5 | HYPE | UP | 0.64 | 0.71 | 0.38 |
| 12-18 11:21 | +10 stop | DOGE | DOWN | 0.57 | 0.33 | -2.74 |
| 12-18 11:21 | +10 stop | SOL | DOWN | 0.65 | 0.49 | -1.94 |
| 12-18 11:21 | +10 stop | HYPE | UP | 0.66 | 0.79 | 1.02 |
| 12-18 11:21 | +20 | HYPE | UP | 0.66 | open |  |
| 12-18 11:21 | +15 | HYPE | UP | 0.66 | 0.81 | 1.23 |
| 12-18 11:21 | +10 | HYPE | UP | 0.66 | 0.79 | 1.02 |
| 12-18 11:21 | +5 | HYPE | UP | 0.66 | 0.71 | 0.19 |
| 12-18 11:21 | +10 stop | BNB | DOWN | 0.48 | 0.66 | 1.46 |
| 12-18 11:21 | +10 stop | BTC | DOWN | 0.57 | 0.36 | -2.45 |
| 12-18 11:21 | +10 stop | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-18 11:21 | +10 stop | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-18 11:21 | +15 | ZEC | UP | 0.67 | 0.83 | 1.34 |
| 12-18 11:21 | +10 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-18 11:21 | +5 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-18 11:20 | +5 | BTC | UP | 0.57 | 0.63 | 0.25 |
| 12-18 11:20 | +10 stop | DOGE | UP | 0.49 | 0.62 | 0.95 |
| 12-18 11:20 | +10 stop | BNB | UP | 0.62 | 0.38 | -2.74 |
| 12-18 11:19 | +10 stop | ETH | UP | 0.61 | 0.71 | 0.68 |
| 12-18 11:19 | +10 stop | SOL | UP | 0.57 | 0.37 | -2.35 |
| 12-18 11:18 | +10 stop | BTC | UP | 0.63 | 0.41 | -2.54 |
| 12-18 11:18 | +20 | BTC | UP | 0.63 | open |  |
| 12-18 11:18 | +15 | BTC | UP | 0.63 | open |  |
| 12-18 11:18 | +10 | BTC | UP | 0.63 | open |  |
| 12-18 11:18 | +5 | BTC | UP | 0.63 | 0.72 | 0.58 |
| 12-18 11:18 | +10 | ZEC | UP | 0.68 | 0.79 | 0.82 |
| 12-18 11:18 | +5 | ZEC | UP | 0.68 | 0.79 | 0.82 |
| 12-18 11:18 | +5 | BNB | DOWN | 0.69 | 0.82 | 1.04 |
| 12-18 11:18 | +10 stop | ZEC | UP | 0.68 | 0.79 | 0.82 |
