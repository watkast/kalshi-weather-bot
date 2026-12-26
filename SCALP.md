# Range-Scalp Bot

*Updated Sat Dec 26 21:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102063 | 89071 | 12992 (268) | 3 | $-27171.47 | -4.2% |
| **+10¢** | 75471 | 60248 | 15223 (327) | 3 | $-25872.91 | -5.5% |
| **+15¢** | 63130 | 46774 | 16356 (410) | 4 | $-23104.02 | -5.8% |
| **+20¢** | 56161 | 38942 | 17219 (509) | 6 | $-20821.06 | -5.9% |
| **+10¢ (15¢ stop)** | 122856 | 122490 | 366 (219) | 0 | $-43729.58 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 21:17 | +10 stop | DOGE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-26 21:17 | +10 stop | NEAR | DOWN | 0.70 | 0.83 | 1.05 |
| 12-26 21:17 | +20 | NEAR | DOWN | 0.70 | open |  |
| 12-26 21:17 | +15 | NEAR | DOWN | 0.70 | 0.89 | 1.68 |
| 12-26 21:17 | +10 | NEAR | DOWN | 0.70 | 0.83 | 1.04 |
| 12-26 21:17 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.31 |
| 12-26 21:17 | +10 stop | BNB | DOWN | 0.69 | 0.80 | 0.81 |
| 12-26 21:17 | +20 | BNB | DOWN | 0.69 | 0.93 | 2.12 |
| 12-26 21:17 | +15 | BNB | DOWN | 0.69 | 0.86 | 1.43 |
| 12-26 21:17 | +10 | BNB | DOWN | 0.69 | 0.80 | 0.81 |
| 12-26 21:17 | +5 | BNB | DOWN | 0.69 | 0.79 | 0.71 |
| 12-26 21:16 | +10 stop | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-26 21:16 | +10 stop | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-26 21:16 | +20 | BTC | DOWN | 0.63 | 0.86 | 2.04 |
| 12-26 21:16 | +15 | BTC | DOWN | 0.63 | 0.82 | 1.62 |
| 12-26 21:16 | +10 | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-26 21:16 | +5 | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-26 21:16 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-26 21:16 | +10 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-26 21:16 | +5 | ETH | DOWN | 0.64 | 0.72 | 0.48 |
| 12-26 21:16 | +10 stop | HYPE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-26 21:16 | +20 | HYPE | DOWN | 0.71 | 0.92 | 1.87 |
| 12-26 21:16 | +15 | HYPE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-26 21:16 | +10 | HYPE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-26 21:16 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-26 21:16 | +10 stop | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 21:16 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-26 21:16 | +15 | ZEC | DOWN | 0.70 | 0.87 | 1.47 |
| 12-26 21:16 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 21:16 | +5 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 21:16 | +10 stop | ETH | UP | 0.45 | 0.59 | 1.05 |
| 12-26 21:16 | +20 | ETH | UP | 0.45 | open |  |
| 12-26 21:16 | +15 | ETH | UP | 0.45 | open |  |
| 12-26 21:16 | +10 | ETH | UP | 0.45 | 0.59 | 1.05 |
| 12-26 21:16 | +5 | ETH | UP | 0.45 | 0.59 | 1.05 |
| 12-26 21:16 | +10 stop | DOGE | UP | 0.67 | 0.52 | -1.84 |
| 12-26 21:16 | +20 | DOGE | UP | 0.67 | open |  |
| 12-26 21:16 | +15 | DOGE | UP | 0.67 | open |  |
| 12-26 21:16 | +10 | DOGE | UP | 0.67 | open |  |
| 12-26 21:16 | +5 | DOGE | UP | 0.67 | open |  |
