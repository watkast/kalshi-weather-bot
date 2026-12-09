# Range-Scalp Bot

*Updated Wed Dec 09 09:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83255 | 72599 | 10656 (197) | 6 | $-22696.00 | -4.3% |
| **+10¢** | 61840 | 49362 | 12478 (245) | 7 | $-21569.59 | -5.5% |
| **+15¢** | 51785 | 38354 | 13431 (311) | 7 | $-19496.09 | -6.0% |
| **+20¢** | 46101 | 31972 | 14129 (386) | 7 | $-17663.71 | -6.1% |
| **+10¢ (15¢ stop)** | 101125 | 100858 | 267 (161) | 0 | $-37453.71 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 09:41 | +10 stop | HYPE | DOWN | 0.69 | 0.88 | 1.67 |
| 12-09 09:41 | +10 stop | NEAR | DOWN | 0.66 | 0.81 | 1.23 |
| 12-09 09:41 | +10 stop | SOL | UP | 0.55 | 0.29 | -2.93 |
| 12-09 09:41 | +5 | SOL | UP | 0.55 | 0.64 | 0.55 |
| 12-09 09:41 | +5 | HYPE | UP | 0.54 | open |  |
| 12-09 09:40 | +10 stop | HYPE | UP | 0.61 | 0.38 | -2.64 |
| 12-09 09:40 | +20 | HYPE | UP | 0.61 | open |  |
| 12-09 09:40 | +15 | HYPE | UP | 0.61 | open |  |
| 12-09 09:40 | +10 | HYPE | UP | 0.61 | open |  |
| 12-09 09:40 | +5 | HYPE | UP | 0.61 | 0.68 | 0.37 |
| 12-09 09:40 | +10 stop | XRP | DOWN | 0.69 | 0.88 | 1.67 |
| 12-09 09:40 | +10 stop | NEAR | UP | 0.60 | 0.38 | -2.54 |
| 12-09 09:40 | +5 | NEAR | UP | 0.60 | 0.98 | 3.63 |
| 12-09 09:39 | +10 stop | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-09 09:39 | +10 stop | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-09 09:38 | +5 | SOL | UP | 0.60 | 0.69 | 0.58 |
| 12-09 09:37 | +10 stop | XRP | DOWN | 0.67 | 0.49 | -2.13 |
| 12-09 09:37 | +10 stop | NEAR | UP | 0.58 | 0.71 | 0.97 |
| 12-09 09:37 | +10 stop | SOL | UP | 0.57 | 0.69 | 0.87 |
| 12-09 09:37 | +5 | SOL | UP | 0.57 | 0.64 | 0.35 |
| 12-09 09:37 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-09 09:37 | +10 stop | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-09 09:37 | +10 stop | NEAR | UP | 0.70 | 0.53 | -2.03 |
| 12-09 09:37 | +15 | NEAR | UP | 0.70 | 0.98 | 2.65 |
| 12-09 09:37 | +10 | NEAR | UP | 0.70 | 0.98 | 2.65 |
| 12-09 09:37 | +5 | NEAR | UP | 0.70 | 0.78 | 0.52 |
| 12-09 09:37 | +10 stop | DOGE | DOWN | 0.57 | 0.75 | 1.48 |
| 12-09 09:36 | +10 stop | BTC | UP | 0.41 | 0.55 | 1.05 |
| 12-09 09:36 | +5 | HYPE | UP | 0.69 | 0.79 | 0.73 |
| 12-09 09:36 | +10 stop | HYPE | UP | 0.69 | 0.79 | 0.73 |
| 12-09 09:34 | +10 stop | BNB | DOWN | 0.65 | 0.50 | -1.84 |
| 12-09 09:33 | +5 | ZEC | UP | 0.65 | 0.78 | 1.01 |
| 12-09 09:33 | +10 stop | SOL | UP | 0.64 | 0.75 | 0.79 |
| 12-09 09:33 | +10 stop | BTC | DOWN | 0.60 | 0.41 | -2.24 |
| 12-09 09:33 | +5 | ZEC | UP | 0.49 | 0.57 | 0.44 |
| 12-09 09:33 | +10 stop | NEAR | UP | 0.60 | 0.80 | 1.71 |
| 12-09 09:32 | +10 stop | DOGE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-09 09:32 | +10 stop | XRP | UP | 0.59 | 0.41 | -2.17 |
| 12-09 09:32 | +10 stop | BNB | DOWN | 0.56 | 0.66 | 0.66 |
| 12-09 09:32 | +10 stop | ETH | DOWN | 0.57 | 0.67 | 0.66 |
