# Range-Scalp Bot

*Updated Sat Dec 26 23:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102207 | 89197 | 13010 (268) | 3 | $-27211.05 | -4.2% |
| **+10¢** | 75582 | 60335 | 15247 (327) | 3 | $-25931.46 | -5.5% |
| **+15¢** | 63225 | 46846 | 16379 (410) | 4 | $-23135.42 | -5.8% |
| **+20¢** | 56243 | 39000 | 17243 (509) | 6 | $-20860.17 | -5.9% |
| **+10¢ (15¢ stop)** | 123025 | 122659 | 366 (219) | 0 | $-43757.93 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 23:51 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-26 23:51 | +20 | BTC | DOWN | 0.66 | open |  |
| 12-26 23:51 | +15 | BTC | DOWN | 0.66 | open |  |
| 12-26 23:51 | +10 | BTC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-26 23:51 | +5 | BTC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-26 23:51 | +5 | XRP | DOWN | 0.63 | 0.71 | 0.48 |
| 12-26 23:51 | +5 | XRP | DOWN | 0.49 | 0.58 | 0.54 |
| 12-26 23:50 | +10 stop | XRP | DOWN | 0.58 | 0.71 | 0.97 |
| 12-26 23:50 | +15 | XRP | DOWN | 0.58 | 0.73 | 1.18 |
| 12-26 23:50 | +10 | XRP | DOWN | 0.58 | 0.71 | 0.97 |
| 12-26 23:50 | +5 | XRP | DOWN | 0.58 | 0.63 | 0.15 |
| 12-26 23:49 | +10 stop | BNB | DOWN | 0.69 | 0.81 | 0.94 |
| 12-26 23:48 | +5 | XRP | DOWN | 0.69 | 0.74 | 0.21 |
| 12-26 23:48 | +5 | HYPE | UP | 0.60 | 0.68 | 0.47 |
| 12-26 23:48 | +5 | HYPE | UP | 0.61 | 0.69 | 0.48 |
| 12-26 23:47 | +10 stop | ETH | UP | 0.53 | 0.24 | -3.21 |
| 12-26 23:47 | +10 | ETH | UP | 0.53 | open |  |
| 12-26 23:47 | +10 stop | BNB | UP | 0.54 | 0.36 | -2.15 |
| 12-26 23:47 | +20 | BNB | UP | 0.54 | open |  |
| 12-26 23:47 | +15 | BNB | UP | 0.54 | open |  |
| 12-26 23:47 | +10 | BNB | UP | 0.54 | open |  |
| 12-26 23:47 | +5 | BNB | UP | 0.54 | open |  |
| 12-26 23:47 | +5 | ETH | UP | 0.60 | open |  |
| 12-26 23:47 | +10 stop | ZEC | UP | 0.62 | 0.73 | 0.79 |
| 12-26 23:47 | +10 stop | ETH | UP | 0.46 | 0.56 | 0.64 |
| 12-26 23:47 | +20 | ETH | UP | 0.46 | open |  |
| 12-26 23:47 | +15 | ETH | UP | 0.46 | open |  |
| 12-26 23:47 | +10 | ETH | UP | 0.46 | 0.56 | 0.64 |
| 12-26 23:47 | +5 | ETH | UP | 0.46 | 0.55 | 0.54 |
| 12-26 23:46 | +10 stop | ZEC | DOWN | 0.56 | 0.30 | -2.93 |
| 12-26 23:46 | +20 | ZEC | DOWN | 0.56 | open |  |
| 12-26 23:46 | +15 | ZEC | DOWN | 0.56 | open |  |
| 12-26 23:46 | +10 | ZEC | DOWN | 0.56 | open |  |
| 12-26 23:46 | +5 | ZEC | DOWN | 0.56 | open |  |
| 12-26 23:46 | +10 stop | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-26 23:46 | +20 | DOGE | DOWN | 0.61 | 0.82 | 1.82 |
| 12-26 23:46 | +15 | DOGE | DOWN | 0.61 | 0.76 | 1.20 |
| 12-26 23:46 | +10 | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-26 23:46 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-26 23:46 | +10 stop | HYPE | UP | 0.62 | 0.74 | 0.89 |
