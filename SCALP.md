# Range-Scalp Bot

*Updated Sun Dec 27 01:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102373 | 89340 | 13033 (268) | 5 | $-27283.33 | -4.2% |
| **+10¢** | 75693 | 60421 | 15272 (327) | 6 | $-26000.63 | -5.5% |
| **+15¢** | 63309 | 46901 | 16408 (410) | 7 | $-23223.29 | -5.9% |
| **+20¢** | 56321 | 39048 | 17273 (509) | 8 | $-20941.82 | -5.9% |
| **+10¢ (15¢ stop)** | 123224 | 122858 | 366 (219) | 3 | $-43825.38 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 01:55 | +5 | DOGE | DOWN | 0.63 | open |  |
| 12-27 01:55 | +10 stop | BTC | DOWN | 0.65 | open |  |
| 12-27 01:55 | +5 | BTC | DOWN | 0.65 | open |  |
| 12-27 01:54 | +10 stop | ETH | UP | 0.69 | open |  |
| 12-27 01:54 | +10 | ETH | UP | 0.69 | open |  |
| 12-27 01:54 | +5 | ETH | UP | 0.68 | open |  |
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
| 12-27 01:52 | +10 stop | HYPE | DOWN | 0.69 | open |  |
| 12-27 01:52 | +10 stop | SOL | UP | 0.53 | 0.65 | 0.86 |
| 12-27 01:51 | +10 stop | HYPE | UP | 0.59 | 0.44 | -1.85 |
| 12-27 01:51 | +10 stop | ETH | UP | 0.63 | 0.48 | -1.85 |
| 12-27 01:50 | +10 stop | ZEC | UP | 0.69 | 0.40 | -3.22 |
| 12-27 01:49 | +10 stop | XRP | UP | 0.71 | 0.89 | 1.58 |
| 12-27 01:49 | +10 stop | BTC | UP | 0.58 | 0.39 | -2.25 |
| 12-27 01:49 | +10 stop | ETH | UP | 0.64 | 0.78 | 1.10 |
| 12-27 01:49 | +10 stop | BNB | UP | 0.64 | 0.36 | -3.14 |
| 12-27 01:49 | +10 stop | DOGE | UP | 0.64 | 0.81 | 1.38 |
| 12-27 01:49 | +5 | XRP | UP | 0.70 | 0.77 | 0.42 |
| 12-27 01:48 | +5 | DOGE | UP | 0.63 | 0.69 | 0.28 |
| 12-27 01:48 | +10 stop | XRP | UP | 0.56 | 0.68 | 0.86 |
| 12-27 01:48 | +10 stop | SOL | UP | 0.59 | 0.69 | 0.68 |
| 12-27 01:48 | +5 | XRP | UP | 0.56 | 0.63 | 0.35 |
| 12-27 01:47 | +10 stop | NEAR | UP | 0.67 | 0.78 | 0.81 |
| 12-27 01:47 | +5 | ETH | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 01:47 | +5 | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-27 01:47 | +10 | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-27 01:47 | +5 | BNB | DOWN | 0.64 | 0.72 | 0.48 |
| 12-27 01:47 | +10 stop | BTC | DOWN | 0.64 | 0.45 | -2.25 |
| 12-27 01:47 | +10 | BTC | DOWN | 0.63 | open |  |
| 12-27 01:47 | +5 | BTC | DOWN | 0.63 | 0.71 | 0.48 |
