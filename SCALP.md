# Range-Scalp Bot

*Updated Sat Dec 26 23:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102191 | 89181 | 13010 (268) | 2 | $-27217.59 | -4.2% |
| **+10¢** | 75572 | 60325 | 15247 (327) | 2 | $-25944.04 | -5.5% |
| **+15¢** | 63217 | 46838 | 16379 (410) | 2 | $-23149.53 | -5.8% |
| **+20¢** | 56238 | 38995 | 17243 (509) | 2 | $-20872.24 | -5.9% |
| **+10¢ (15¢ stop)** | 123009 | 122643 | 366 (219) | 1 | $-43764.54 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 23:41 | +10 stop | SOL | UP | 0.68 | 0.80 | 0.92 |
| 12-26 23:41 | +10 stop | DOGE | DOWN | 0.60 | open |  |
| 12-26 23:41 | +5 | DOGE | DOWN | 0.60 | open |  |
| 12-26 23:40 | +10 stop | ZEC | DOWN | 0.60 | 0.33 | -3.03 |
| 12-26 23:40 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-26 23:40 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-26 23:40 | +10 stop | SOL | DOWN | 0.47 | 0.62 | 1.15 |
| 12-26 23:40 | +10 stop | ZEC | DOWN | 0.54 | 0.67 | 0.96 |
| 12-26 23:40 | +20 | ZEC | DOWN | 0.54 | open |  |
| 12-26 23:40 | +15 | ZEC | DOWN | 0.54 | open |  |
| 12-26 23:40 | +10 | ZEC | DOWN | 0.54 | 0.67 | 0.96 |
| 12-26 23:40 | +5 | ZEC | DOWN | 0.54 | 0.67 | 0.96 |
| 12-26 23:39 | +15 | BTC | UP | 0.59 | 0.75 | 1.29 |
| 12-26 23:38 | +10 | SOL | UP | 0.61 | 0.80 | 1.61 |
| 12-26 23:38 | +10 stop | DOGE | UP | 0.52 | 0.29 | -2.63 |
| 12-26 23:38 | +10 stop | SOL | UP | 0.71 | 0.43 | -3.13 |
| 12-26 23:38 | +5 | SOL | UP | 0.71 | 0.80 | 0.63 |
| 12-26 23:38 | +10 stop | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-26 23:37 | +10 stop | ETH | UP | 0.64 | 0.76 | 0.90 |
| 12-26 23:37 | +20 | ETH | UP | 0.63 | 0.85 | 1.94 |
| 12-26 23:37 | +15 | ETH | UP | 0.63 | 0.81 | 1.52 |
| 12-26 23:37 | +10 | ETH | UP | 0.63 | 0.76 | 1.00 |
| 12-26 23:37 | +5 | ETH | UP | 0.63 | 0.71 | 0.48 |
| 12-26 23:37 | +10 stop | DOGE | DOWN | 0.70 | 0.46 | -2.73 |
| 12-26 23:37 | +10 stop | SOL | DOWN | 0.60 | 0.35 | -2.83 |
| 12-26 23:36 | +5 | SOL | UP | 0.52 | 0.64 | 0.85 |
| 12-26 23:36 | +10 stop | BTC | UP | 0.67 | 0.37 | -3.33 |
| 12-26 23:36 | +10 | BTC | UP | 0.67 | 0.77 | 0.71 |
| 12-26 23:36 | +15 | ZEC | UP | 0.66 | 0.82 | 1.33 |
| 12-26 23:35 | +10 stop | SOL | UP | 0.63 | 0.44 | -2.25 |
| 12-26 23:35 | +10 stop | ZEC | UP | 0.68 | 0.51 | -2.04 |
| 12-26 23:35 | +10 | ZEC | UP | 0.68 | 0.79 | 0.82 |
| 12-26 23:35 | +5 | BTC | UP | 0.71 | 0.77 | 0.32 |
| 12-26 23:35 | +5 | ZEC | UP | 0.66 | 0.73 | 0.40 |
| 12-26 23:35 | +10 stop | BTC | UP | 0.61 | 0.72 | 0.78 |
| 12-26 23:34 | +10 stop | NEAR | UP | 0.60 | 0.82 | 1.92 |
| 12-26 23:34 | +5 | BNB | UP | 0.70 | 0.82 | 0.94 |
| 12-26 23:34 | +5 | HYPE | UP | 0.70 | 0.80 | 0.73 |
| 12-26 23:34 | +10 stop | ETH | UP | 0.56 | 0.72 | 1.27 |
| 12-26 23:34 | +5 | XRP | UP | 0.55 | 0.63 | 0.45 |
