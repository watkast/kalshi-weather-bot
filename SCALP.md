# Range-Scalp Bot

*Updated Sat Dec 26 21:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102041 | 89049 | 12992 (268) | 0 | $-27184.41 | -4.2% |
| **+10¢** | 75453 | 60230 | 15223 (327) | 0 | $-25891.11 | -5.5% |
| **+15¢** | 63116 | 46761 | 16355 (410) | 0 | $-23116.09 | -5.8% |
| **+20¢** | 56151 | 38934 | 17217 (509) | 0 | $-20823.45 | -5.9% |
| **+10¢ (15¢ stop)** | 122830 | 122464 | 366 (219) | 0 | $-43734.47 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 20:58 | +10 stop | XRP | DOWN | 0.35 | 0.61 | 2.27 |
| 12-26 20:58 | +20 | XRP | DOWN | 0.35 | 0.61 | 2.27 |
| 12-26 20:58 | +15 | XRP | DOWN | 0.35 | 0.61 | 2.27 |
| 12-26 20:58 | +10 | XRP | DOWN | 0.33 | 0.61 | 2.48 |
| 12-26 20:58 | +5 | XRP | DOWN | 0.32 | 0.61 | 2.57 |
| 12-26 20:57 | +10 stop | BTC | UP | 0.48 | 0.21 | -3.00 |
| 12-26 20:57 | +20 | BTC | UP | 0.47 | no | -4.88 |
| 12-26 20:57 | +15 | BTC | UP | 0.47 | no | -4.88 |
| 12-26 20:57 | +10 | BTC | UP | 0.47 | 0.57 | 0.64 |
| 12-26 20:57 | +5 | BTC | UP | 0.47 | 0.56 | 0.54 |
| 12-26 20:55 | +10 stop | HYPE | UP | 0.54 | 0.31 | -2.63 |
| 12-26 20:54 | +10 | BTC | UP | 0.48 | 0.58 | 0.64 |
| 12-26 20:54 | +10 stop | BTC | UP | 0.48 | 0.58 | 0.64 |
| 12-26 20:54 | +10 stop | XRP | UP | 0.54 | 0.69 | 1.17 |
| 12-26 20:54 | +10 stop | XRP | DOWN | 0.46 | 0.58 | 0.84 |
| 12-26 20:54 | +10 stop | HYPE | UP | 0.51 | 0.69 | 1.47 |
| 12-26 20:54 | +10 stop | DOGE | UP | 0.55 | 0.67 | 0.86 |
| 12-26 20:53 | +10 stop | ZEC | UP | 0.68 | 0.80 | 0.92 |
| 12-26 20:53 | +10 | ZEC | UP | 0.68 | 0.80 | 0.92 |
| 12-26 20:53 | +10 stop | SOL | DOWN | 0.50 | 0.60 | 0.65 |
| 12-26 20:53 | +10 stop | BTC | DOWN | 0.60 | 0.44 | -1.95 |
| 12-26 20:52 | +10 stop | BNB | DOWN | 0.63 | 0.80 | 1.41 |
| 12-26 20:52 | +10 stop | ZEC | DOWN | 0.59 | 0.35 | -2.73 |
| 12-26 20:52 | +5 | ZEC | DOWN | 0.57 | yes | -5.88 |
| 12-26 20:52 | +10 stop | XRP | DOWN | 0.70 | 0.48 | -2.53 |
| 12-26 20:51 | +10 stop | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-26 20:51 | +10 stop | ETH | DOWN | 0.67 | 0.82 | 1.23 |
| 12-26 20:51 | +10 stop | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-26 20:51 | +10 stop | DOGE | UP | 0.58 | 0.41 | -2.05 |
| 12-26 20:51 | +20 | DOGE | UP | 0.58 | 0.78 | 1.69 |
| 12-26 20:51 | +15 | DOGE | UP | 0.58 | 0.76 | 1.49 |
| 12-26 20:51 | +10 | DOGE | UP | 0.58 | 0.76 | 1.49 |
| 12-26 20:51 | +5 | DOGE | UP | 0.58 | 0.67 | 0.56 |
| 12-26 20:51 | +10 stop | NEAR | UP | 0.67 | 0.79 | 0.92 |
| 12-26 20:51 | +15 | NEAR | UP | 0.67 | 0.82 | 1.23 |
| 12-26 20:51 | +10 | NEAR | UP | 0.67 | 0.79 | 0.92 |
| 12-26 20:51 | +5 | NEAR | UP | 0.67 | 0.79 | 0.92 |
| 12-26 20:51 | +10 | ZEC | UP | 0.52 | 0.64 | 0.85 |
| 12-26 20:51 | +5 | ZEC | UP | 0.52 | 0.58 | 0.24 |
| 12-26 20:49 | +5 | XRP | UP | 0.61 | 0.69 | 0.48 |
