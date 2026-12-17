# Range-Scalp Bot

*Updated Thu Dec 17 03:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88049 | 76782 | 11267 (224) | 2 | $-23827.63 | -4.3% |
| **+10¢** | 65355 | 52190 | 13165 (279) | 3 | $-22350.32 | -5.4% |
| **+15¢** | 54699 | 40528 | 14171 (353) | 3 | $-20148.54 | -5.9% |
| **+20¢** | 48678 | 33771 | 14907 (433) | 4 | $-18194.21 | -6.0% |
| **+10¢ (15¢ stop)** | 106603 | 106303 | 300 (182) | 0 | $-38811.21 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 03:54 | +5 | BTC | UP | 0.59 | 0.69 | 0.68 |
| 12-17 03:54 | +10 stop | BTC | UP | 0.68 | 0.49 | -2.24 |
| 12-17 03:54 | +10 stop | DOGE | DOWN | 0.68 | 0.87 | 1.66 |
| 12-17 03:54 | +10 | DOGE | DOWN | 0.68 | 0.87 | 1.66 |
| 12-17 03:54 | +5 | DOGE | DOWN | 0.68 | 0.87 | 1.66 |
| 12-17 03:54 | +10 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-17 03:54 | +5 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-17 03:53 | +10 stop | ETH | DOWN | 0.63 | 0.74 | 0.80 |
| 12-17 03:53 | +10 | ETH | DOWN | 0.62 | 0.72 | 0.68 |
| 12-17 03:53 | +5 | ETH | DOWN | 0.62 | 0.72 | 0.68 |
| 12-17 03:52 | +10 stop | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-17 03:52 | +10 | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-17 03:52 | +5 | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-17 03:52 | +10 stop | HYPE | UP | 0.52 | 0.74 | 1.88 |
| 12-17 03:52 | +10 stop | XRP | DOWN | 0.69 | 0.83 | 1.15 |
| 12-17 03:52 | +10 stop | NEAR | UP | 0.67 | 0.11 | -5.83 |
| 12-17 03:52 | +10 stop | BTC | DOWN | 0.71 | 0.49 | -2.53 |
| 12-17 03:52 | +10 stop | ZEC | DOWN | 0.56 | 0.67 | 0.77 |
| 12-17 03:52 | +15 | ZEC | DOWN | 0.56 | 0.72 | 1.28 |
| 12-17 03:52 | +10 | ZEC | DOWN | 0.56 | 0.67 | 0.77 |
| 12-17 03:52 | +5 | ZEC | DOWN | 0.56 | 0.67 | 0.77 |
| 12-17 03:51 | +10 stop | HYPE | DOWN | 0.60 | 0.39 | -2.44 |
| 12-17 03:51 | +10 | HYPE | DOWN | 0.60 | open |  |
| 12-17 03:51 | +5 | HYPE | DOWN | 0.60 | open |  |
| 12-17 03:51 | +10 stop | BNB | UP | 0.67 | 0.77 | 0.71 |
| 12-17 03:50 | +5 | NEAR | DOWN | 0.66 | 0.88 | 1.97 |
| 12-17 03:48 | +10 stop | BNB | UP | 0.60 | 0.43 | -2.05 |
| 12-17 03:47 | +5 | ZEC | DOWN | 0.61 | 0.69 | 0.48 |
| 12-17 03:47 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-17 03:47 | +20 | DOGE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-17 03:47 | +15 | DOGE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-17 03:47 | +10 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-17 03:47 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-17 03:47 | +10 stop | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-17 03:47 | +10 stop | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 12-17 03:47 | +10 stop | BNB | DOWN | 0.62 | 0.46 | -1.93 |
| 12-17 03:47 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-17 03:47 | +20 | ETH | DOWN | 0.66 | 0.88 | 1.96 |
| 12-17 03:47 | +15 | ETH | DOWN | 0.66 | 0.83 | 1.44 |
| 12-17 03:47 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
