# Range-Scalp Bot

*Updated Sat Dec 26 10:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101453 | 88532 | 12921 (268) | 4 | $-27030.84 | -4.2% |
| **+10¢** | 75010 | 59865 | 15145 (326) | 5 | $-25812.74 | -5.5% |
| **+15¢** | 62746 | 46469 | 16277 (409) | 5 | $-23103.03 | -5.9% |
| **+20¢** | 55816 | 38680 | 17136 (508) | 6 | $-20864.28 | -6.0% |
| **+10¢ (15¢ stop)** | 122131 | 121765 | 366 (219) | 1 | $-43564.98 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 10:12 | +20 | BNB | DOWN | 0.71 | open |  |
| 12-26 10:12 | +15 | BNB | DOWN | 0.67 | 0.85 | 1.55 |
| 12-26 10:12 | +10 | BNB | DOWN | 0.66 | 0.85 | 1.65 |
| 12-26 10:12 | +5 | BNB | DOWN | 0.66 | 0.74 | 0.50 |
| 12-26 10:12 | +10 stop | BTC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-26 10:11 | +10 stop | DOGE | UP | 0.69 | open |  |
| 12-26 10:10 | +10 stop | ZEC | UP | 0.64 | 0.87 | 2.05 |
| 12-26 10:10 | +10 stop | ETH | DOWN | 0.58 | 0.42 | -1.96 |
| 12-26 10:09 | +10 stop | DOGE | DOWN | 0.67 | 0.35 | -3.52 |
| 12-26 10:09 | +10 | DOGE | UP | 0.65 | open |  |
| 12-26 10:09 | +10 stop | ETH | UP | 0.66 | 0.44 | -2.54 |
| 12-26 10:09 | +10 | ETH | UP | 0.66 | 0.82 | 1.33 |
| 12-26 10:09 | +5 | ETH | UP | 0.66 | 0.75 | 0.60 |
| 12-26 10:09 | +10 stop | ZEC | UP | 0.62 | 0.47 | -1.85 |
| 12-26 10:09 | +10 | ZEC | UP | 0.62 | 0.87 | 2.25 |
| 12-26 10:09 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-26 10:08 | +10 stop | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-26 10:08 | +10 stop | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-26 10:08 | +20 | BNB | DOWN | 0.68 | 0.91 | 2.10 |
| 12-26 10:08 | +15 | BNB | DOWN | 0.68 | 0.84 | 1.34 |
| 12-26 10:08 | +10 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-26 10:08 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 12-26 10:08 | +10 stop | DOGE | UP | 0.63 | 0.41 | -2.54 |
| 12-26 10:08 | +5 | HYPE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-26 10:08 | +10 stop | SOL | DOWN | 0.67 | 0.79 | 0.92 |
| 12-26 10:07 | +10 stop | ETH | DOWN | 0.57 | 0.36 | -2.45 |
| 12-26 10:07 | +10 stop | DOGE | UP | 0.46 | 0.56 | 0.64 |
| 12-26 10:07 | +10 stop | HYPE | DOWN | 0.67 | 0.46 | -2.44 |
| 12-26 10:07 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-26 10:07 | +10 stop | ZEC | UP | 0.42 | 0.54 | 0.84 |
| 12-26 10:07 | +10 | ZEC | UP | 0.42 | 0.54 | 0.84 |
| 12-26 10:07 | +5 | ZEC | UP | 0.42 | 0.54 | 0.84 |
| 12-26 10:06 | +10 stop | XRP | DOWN | 0.68 | 0.53 | -1.84 |
| 12-26 10:06 | +10 | XRP | DOWN | 0.68 | 0.88 | 1.76 |
| 12-26 10:06 | +5 | XRP | DOWN | 0.68 | 0.76 | 0.51 |
| 12-26 10:06 | +10 stop | DOGE | DOWN | 0.55 | 0.78 | 1.99 |
| 12-26 10:06 | +10 stop | ETH | DOWN | 0.59 | 0.73 | 1.09 |
| 12-26 10:06 | +10 stop | NEAR | DOWN | 0.53 | 0.38 | -1.85 |
| 12-26 10:04 | +10 stop | HYPE | DOWN | 0.65 | 0.82 | 1.43 |
| 12-26 10:04 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.19 |
