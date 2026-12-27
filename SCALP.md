# Range-Scalp Bot

*Updated Sun Dec 27 02:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102381 | 89346 | 13035 (268) | 0 | $-27293.28 | -4.2% |
| **+10¢** | 75701 | 60426 | 15275 (327) | 0 | $-26014.85 | -5.5% |
| **+15¢** | 63318 | 46908 | 16410 (410) | 0 | $-23224.50 | -5.8% |
| **+20¢** | 56330 | 39055 | 17275 (509) | 1 | $-20939.45 | -5.9% |
| **+10¢ (15¢ stop)** | 123231 | 122865 | 366 (219) | 0 | $-43822.44 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 02:04 | +5 | NEAR | UP | 0.69 | 0.80 | 0.84 |
| 12-27 02:03 | +10 stop | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 12-27 02:03 | +20 | HYPE | UP | 0.68 | open |  |
| 12-27 02:03 | +15 | HYPE | UP | 0.68 | 0.83 | 1.24 |
| 12-27 02:03 | +10 | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 12-27 02:03 | +5 | HYPE | UP | 0.68 | 0.75 | 0.40 |
| 12-27 02:03 | +10 stop | NEAR | UP | 0.57 | 0.67 | 0.66 |
| 12-27 02:03 | +20 | NEAR | UP | 0.57 | 0.80 | 2.00 |
| 12-27 02:03 | +15 | NEAR | UP | 0.57 | 0.72 | 1.17 |
| 12-27 02:03 | +10 | NEAR | UP | 0.57 | 0.68 | 0.74 |
| 12-27 02:03 | +5 | NEAR | UP | 0.57 | 0.66 | 0.54 |
| 12-27 01:56 | +10 stop | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-27 01:55 | +10 stop | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-27 01:55 | +5 | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-27 01:55 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-27 01:55 | +5 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-27 01:54 | +10 stop | ETH | UP | 0.69 | 0.45 | -2.73 |
| 12-27 01:54 | +10 | ETH | UP | 0.69 | no | -7.05 |
| 12-27 01:54 | +5 | ETH | UP | 0.68 | no | -6.96 |
| 12-27 01:54 | +10 stop | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 01:54 | +10 | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 01:54 | +5 | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 01:53 | +10 | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-27 01:53 | +5 | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-27 01:53 | +10 | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-27 01:53 | +10 stop | ETH | DOWN | 0.66 | 0.37 | -3.23 |
| 12-27 01:53 | +10 stop | BTC | DOWN | 0.70 | 0.53 | -2.03 |
| 12-27 01:53 | +5 | HYPE | DOWN | 0.70 | 0.76 | 0.32 |
| 12-27 01:52 | +10 stop | DOGE | UP | 0.53 | 0.34 | -2.24 |
| 12-27 01:52 | +5 | DOGE | UP | 0.53 | 0.58 | 0.14 |
| 12-27 01:52 | +10 stop | HYPE | DOWN | 0.69 | 0.85 | 1.36 |
| 12-27 01:52 | +10 stop | SOL | UP | 0.53 | 0.65 | 0.86 |
| 12-27 01:51 | +10 stop | HYPE | UP | 0.59 | 0.44 | -1.85 |
| 12-27 01:51 | +10 stop | ETH | UP | 0.63 | 0.48 | -1.85 |
| 12-27 01:50 | +10 stop | ZEC | UP | 0.69 | 0.40 | -3.22 |
| 12-27 01:49 | +10 stop | XRP | UP | 0.71 | 0.89 | 1.58 |
| 12-27 01:49 | +10 stop | BTC | UP | 0.58 | 0.39 | -2.25 |
| 12-27 01:49 | +10 stop | ETH | UP | 0.64 | 0.78 | 1.10 |
| 12-27 01:49 | +10 stop | BNB | UP | 0.64 | 0.36 | -3.14 |
| 12-27 01:49 | +10 stop | DOGE | UP | 0.64 | 0.81 | 1.38 |
