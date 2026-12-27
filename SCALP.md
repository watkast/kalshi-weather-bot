# Range-Scalp Bot

*Updated Sun Dec 27 00:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102245 | 89228 | 13017 (268) | 6 | $-27239.66 | -4.2% |
| **+10¢** | 75610 | 60355 | 15255 (327) | 6 | $-25963.15 | -5.5% |
| **+15¢** | 63246 | 46858 | 16388 (410) | 6 | $-23173.03 | -5.8% |
| **+20¢** | 56263 | 39011 | 17252 (509) | 6 | $-20894.55 | -5.9% |
| **+10¢ (15¢ stop)** | 123080 | 122714 | 366 (219) | 2 | $-43794.62 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 00:23 | +10 stop | DOGE | UP | 0.52 | 0.64 | 0.85 |
| 12-27 00:22 | +10 stop | ZEC | UP | 0.55 | open |  |
| 12-27 00:22 | +5 | XRP | UP | 0.64 | open |  |
| 12-27 00:22 | +10 stop | BTC | UP | 0.69 | 0.49 | -2.33 |
| 12-27 00:21 | +10 stop | ZEC | UP | 0.66 | 0.50 | -1.94 |
| 12-27 00:21 | +10 stop | NEAR | UP | 0.70 | open |  |
| 12-27 00:21 | +10 stop | HYPE | UP | 0.71 | 0.81 | 0.76 |
| 12-27 00:21 | +10 stop | XRP | UP | 0.61 | 0.45 | -1.95 |
| 12-27 00:21 | +10 | XRP | UP | 0.61 | open |  |
| 12-27 00:21 | +5 | XRP | UP | 0.61 | 0.66 | 0.17 |
| 12-27 00:20 | +10 stop | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-27 00:20 | +10 stop | BTC | UP | 0.64 | 0.76 | 0.90 |
| 12-27 00:19 | +10 stop | DOGE | UP | 0.55 | 0.73 | 1.48 |
| 12-27 00:19 | +10 stop | BNB | UP | 0.69 | 0.83 | 1.15 |
| 12-27 00:19 | +10 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-27 00:19 | +5 | BNB | UP | 0.68 | 0.73 | 0.20 |
| 12-27 00:19 | +10 stop | ZEC | DOWN | 0.52 | 0.37 | -1.85 |
| 12-27 00:19 | +10 stop | ETH | UP | 0.57 | 0.71 | 1.07 |
| 12-27 00:19 | +20 | ETH | UP | 0.57 | 0.80 | 2.00 |
| 12-27 00:19 | +15 | ETH | UP | 0.57 | 0.76 | 1.59 |
| 12-27 00:19 | +10 | ETH | UP | 0.57 | 0.71 | 1.07 |
| 12-27 00:19 | +5 | ETH | UP | 0.57 | 0.62 | 0.15 |
| 12-27 00:18 | +5 | BNB | UP | 0.57 | 0.64 | 0.35 |
| 12-27 00:18 | +5 | NEAR | DOWN | 0.61 | open |  |
| 12-27 00:18 | +10 stop | ZEC | UP | 0.62 | 0.45 | -2.05 |
| 12-27 00:17 | +10 stop | BTC | DOWN | 0.59 | 0.44 | -1.85 |
| 12-27 00:17 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-27 00:17 | +15 | BTC | DOWN | 0.60 | open |  |
| 12-27 00:17 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-27 00:17 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-27 00:17 | +10 stop | HYPE | UP | 0.64 | 0.49 | -1.85 |
| 12-27 00:17 | +20 | HYPE | UP | 0.64 | 0.84 | 1.73 |
| 12-27 00:17 | +15 | HYPE | UP | 0.64 | 0.79 | 1.21 |
| 12-27 00:17 | +10 | HYPE | UP | 0.64 | 0.74 | 0.69 |
| 12-27 00:17 | +5 | HYPE | UP | 0.63 | 0.74 | 0.79 |
| 12-27 00:17 | +10 stop | BNB | UP | 0.49 | 0.64 | 1.15 |
| 12-27 00:17 | +20 | BNB | UP | 0.50 | 0.73 | 1.98 |
| 12-27 00:17 | +15 | BNB | UP | 0.50 | 0.67 | 1.36 |
| 12-27 00:17 | +10 | BNB | UP | 0.50 | 0.64 | 1.05 |
| 12-27 00:17 | +5 | BNB | UP | 0.50 | 0.55 | 0.14 |
