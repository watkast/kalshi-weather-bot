# Range-Scalp Bot

*Updated Sun Dec 13 11:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85763 | 74784 | 10979 (215) | 0 | $-23293.81 | -4.3% |
| **+10¢** | 63679 | 50836 | 12843 (268) | 1 | $-21993.72 | -5.5% |
| **+15¢** | 53294 | 39466 | 13828 (337) | 3 | $-19923.25 | -6.0% |
| **+20¢** | 47423 | 32879 | 14544 (412) | 3 | $-18049.73 | -6.1% |
| **+10¢ (15¢ stop)** | 104055 | 103769 | 286 (174) | 0 | $-38271.01 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 11:58 | +10 stop | ETH | DOWN | 0.51 | 0.69 | 1.47 |
| 12-13 11:58 | +10 | ETH | DOWN | 0.52 | 0.69 | 1.37 |
| 12-13 11:58 | +5 | ETH | DOWN | 0.53 | 0.69 | 1.27 |
| 12-13 11:57 | +10 stop | BTC | UP | 0.64 | 0.46 | -2.15 |
| 12-13 11:57 | +5 | ZEC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-13 11:55 | +10 stop | ZEC | DOWN | 0.60 | 0.79 | 1.62 |
| 12-13 11:55 | +5 | ZEC | DOWN | 0.60 | 0.67 | 0.38 |
| 12-13 11:55 | +10 stop | ETH | UP | 0.58 | 0.68 | 0.68 |
| 12-13 11:55 | +10 stop | ZEC | UP | 0.27 | 0.56 | 2.58 |
| 12-13 11:55 | +5 | ZEC | UP | 0.27 | 0.56 | 2.58 |
| 12-13 11:54 | +10 stop | BNB | UP | 0.65 | 0.08 | -5.96 |
| 12-13 11:54 | +5 | ZEC | DOWN | 0.47 | 0.55 | 0.44 |
| 12-13 11:53 | +10 stop | NEAR | DOWN | 0.69 | 0.80 | 0.83 |
| 12-13 11:53 | +5 | NEAR | DOWN | 0.69 | 0.74 | 0.21 |
| 12-13 11:53 | +10 stop | ETH | UP | 0.66 | 0.41 | -2.79 |
| 12-13 11:52 | +10 stop | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-13 11:52 | +10 stop | BTC | UP | 0.66 | 0.77 | 0.81 |
| 12-13 11:50 | +10 stop | ZEC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-13 11:50 | +10 | ZEC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-13 11:50 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-13 11:50 | +5 | DOGE | DOWN | 0.69 | 0.75 | 0.34 |
| 12-13 11:49 | +10 stop | ETH | UP | 0.55 | 0.76 | 1.79 |
| 12-13 11:48 | +10 stop | XRP | DOWN | 0.66 | 0.81 | 1.23 |
| 12-13 11:48 | +10 stop | NEAR | UP | 0.53 | 0.32 | -2.44 |
| 12-13 11:48 | +10 stop | BNB | UP | 0.58 | 0.70 | 0.87 |
| 12-13 11:48 | +10 stop | HYPE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-13 11:48 | +20 | HYPE | DOWN | 0.69 | 0.90 | 1.89 |
| 12-13 11:48 | +15 | HYPE | DOWN | 0.69 | 0.86 | 1.46 |
| 12-13 11:48 | +10 | HYPE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-13 11:48 | +5 | HYPE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-13 11:48 | +10 stop | BTC | DOWN | 0.47 | 0.30 | -2.03 |
| 12-13 11:48 | +10 stop | ETH | UP | 0.63 | 0.47 | -1.95 |
| 12-13 11:47 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-13 11:47 | +20 | SOL | DOWN | 0.64 | 0.86 | 1.94 |
| 12-13 11:47 | +15 | SOL | DOWN | 0.64 | 0.79 | 1.21 |
| 12-13 11:47 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-13 11:47 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-13 11:46 | +10 stop | BNB | DOWN | 0.70 | 0.49 | -2.43 |
| 12-13 11:46 | +20 | BNB | DOWN | 0.70 | 0.91 | 1.92 |
| 12-13 11:46 | +15 | BNB | DOWN | 0.70 | 0.91 | 1.92 |
