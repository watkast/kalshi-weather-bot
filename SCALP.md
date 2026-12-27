# Range-Scalp Bot

*Updated Sun Dec 27 03:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102507 | 89456 | 13051 (268) | 4 | $-27332.50 | -4.2% |
| **+10¢** | 75779 | 60479 | 15300 (327) | 5 | $-26111.09 | -5.5% |
| **+15¢** | 63382 | 46944 | 16438 (410) | 5 | $-23340.70 | -5.9% |
| **+20¢** | 56387 | 39082 | 17305 (509) | 5 | $-21067.17 | -6.0% |
| **+10¢ (15¢ stop)** | 123394 | 123028 | 366 (219) | 0 | $-43929.37 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 03:26 | +10 stop | BTC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-27 03:26 | +20 | BTC | DOWN | 0.66 | open |  |
| 12-27 03:26 | +15 | BTC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-27 03:26 | +10 | BTC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-27 03:26 | +5 | BTC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-27 03:26 | +10 stop | ETH | DOWN | 0.65 | 0.88 | 2.06 |
| 12-27 03:24 | +10 stop | DOGE | UP | 0.65 | 0.79 | 1.12 |
| 12-27 03:24 | +20 | DOGE | UP | 0.65 | 0.86 | 1.85 |
| 12-27 03:24 | +15 | DOGE | UP | 0.65 | 0.81 | 1.33 |
| 12-27 03:24 | +10 | DOGE | UP | 0.65 | 0.79 | 1.12 |
| 12-27 03:24 | +5 | DOGE | UP | 0.65 | 0.79 | 1.12 |
| 12-27 03:24 | +10 stop | BNB | DOWN | 0.57 | 0.34 | -2.64 |
| 12-27 03:24 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-27 03:24 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-27 03:24 | +5 | BNB | DOWN | 0.57 | 0.64 | 0.35 |
| 12-27 03:24 | +10 stop | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-27 03:24 | +5 | BTC | DOWN | 0.56 | 0.61 | 0.15 |
| 12-27 03:23 | +10 stop | ETH | DOWN | 0.66 | 0.79 | 1.02 |
| 12-27 03:23 | +10 stop | SOL | UP | 0.53 | 0.24 | -3.21 |
| 12-27 03:23 | +10 | SOL | UP | 0.53 | open |  |
| 12-27 03:23 | +5 | SOL | UP | 0.53 | open |  |
| 12-27 03:23 | +10 stop | ETH | UP | 0.65 | 0.45 | -2.34 |
| 12-27 03:23 | +15 | ETH | UP | 0.67 | open |  |
| 12-27 03:23 | +10 | ETH | UP | 0.67 | open |  |
| 12-27 03:23 | +5 | ETH | UP | 0.67 | open |  |
| 12-27 03:21 | +10 stop | XRP | UP | 0.62 | 0.83 | 1.83 |
| 12-27 03:20 | +5 | DOGE | UP | 0.59 | 0.74 | 1.19 |
| 12-27 03:20 | +5 | ETH | UP | 0.65 | 0.74 | 0.60 |
| 12-27 03:20 | +10 stop | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-27 03:20 | +5 | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-27 03:19 | +10 stop | HYPE | DOWN | 0.68 | 0.86 | 1.55 |
| 12-27 03:19 | +10 stop | BNB | DOWN | 0.65 | 0.46 | -2.24 |
| 12-27 03:19 | +5 | ETH | UP | 0.55 | 0.63 | 0.45 |
| 12-27 03:19 | +10 stop | XRP | UP | 0.57 | 0.68 | 0.76 |
| 12-27 03:19 | +10 stop | DOGE | UP | 0.54 | 0.74 | 1.68 |
| 12-27 03:19 | +20 | DOGE | UP | 0.54 | 0.74 | 1.68 |
| 12-27 03:19 | +15 | DOGE | UP | 0.54 | 0.74 | 1.68 |
| 12-27 03:19 | +10 | DOGE | UP | 0.54 | 0.74 | 1.68 |
| 12-27 03:19 | +5 | DOGE | UP | 0.54 | 0.62 | 0.45 |
| 12-27 03:19 | +10 stop | ZEC | DOWN | 0.65 | 0.48 | -2.04 |
