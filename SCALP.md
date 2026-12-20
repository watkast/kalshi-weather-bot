# Range-Scalp Bot

*Updated Sun Dec 20 18:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93582 | 81625 | 11957 (246) | 1 | $-25146.30 | -4.3% |
| **+10¢** | 69372 | 55376 | 13996 (303) | 2 | $-23812.59 | -5.5% |
| **+15¢** | 58064 | 43007 | 15057 (385) | 2 | $-21362.53 | -5.9% |
| **+20¢** | 51644 | 35821 | 15823 (470) | 3 | $-19199.01 | -5.9% |
| **+10¢ (15¢ stop)** | 113111 | 112784 | 327 (197) | 1 | $-40901.37 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 18:26 | +10 stop | BNB | DOWN | 0.30 | 0.65 | 3.19 |
| 12-20 18:24 | +10 stop | SOL | DOWN | 0.67 | open |  |
| 12-20 18:24 | +10 stop | BNB | DOWN | 0.69 | 0.51 | -2.12 |
| 12-20 18:23 | +10 stop | BTC | DOWN | 0.57 | 0.77 | 1.69 |
| 12-20 18:23 | +10 stop | DOGE | UP | 0.71 | 0.86 | 1.26 |
| 12-20 18:23 | +15 | DOGE | UP | 0.71 | 0.86 | 1.26 |
| 12-20 18:23 | +10 | DOGE | UP | 0.71 | 0.86 | 1.26 |
| 12-20 18:23 | +5 | DOGE | UP | 0.71 | 0.77 | 0.32 |
| 12-20 18:22 | +5 | ETH | DOWN | 0.52 | 0.78 | 2.29 |
| 12-20 18:22 | +5 | XRP | DOWN | 0.65 | 0.77 | 0.91 |
| 12-20 18:22 | +10 stop | BNB | DOWN | 0.60 | 0.45 | -1.85 |
| 12-20 18:21 | +5 | ETH | UP | 0.46 | 0.63 | 1.35 |
| 12-20 18:20 | +10 stop | BTC | DOWN | 0.62 | 0.43 | -2.25 |
| 12-20 18:20 | +15 | BTC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-20 18:20 | +10 | BTC | DOWN | 0.64 | 0.77 | 1.00 |
| 12-20 18:20 | +5 | BTC | DOWN | 0.64 | 0.77 | 1.00 |
| 12-20 18:19 | +10 stop | NEAR | DOWN | 0.61 | 0.46 | -1.85 |
| 12-20 18:18 | +20 | BNB | DOWN | 0.71 | open |  |
| 12-20 18:17 | +10 stop | BNB | DOWN | 0.67 | 0.50 | -2.04 |
| 12-20 18:17 | +10 stop | XRP | DOWN | 0.61 | 0.77 | 1.30 |
| 12-20 18:17 | +20 | XRP | DOWN | 0.61 | 0.85 | 2.14 |
| 12-20 18:17 | +15 | XRP | DOWN | 0.61 | 0.77 | 1.30 |
| 12-20 18:17 | +10 | XRP | DOWN | 0.61 | 0.77 | 1.30 |
| 12-20 18:17 | +5 | XRP | DOWN | 0.61 | 0.68 | 0.37 |
| 12-20 18:17 | +5 | NEAR | UP | 0.51 | 0.62 | 0.75 |
| 12-20 18:17 | +5 | ETH | UP | 0.55 | 0.62 | 0.35 |
| 12-20 18:16 | +10 stop | BNB | UP | 0.55 | 0.40 | -1.85 |
| 12-20 18:16 | +15 | BNB | UP | 0.55 | 0.71 | 1.27 |
| 12-20 18:16 | +10 | BNB | UP | 0.55 | 0.71 | 1.27 |
| 12-20 18:16 | +5 | BNB | UP | 0.55 | 0.71 | 1.27 |
| 12-20 18:16 | +10 stop | DOGE | UP | 0.56 | 0.41 | -1.85 |
| 12-20 18:16 | +20 | DOGE | UP | 0.56 | 0.77 | 1.79 |
| 12-20 18:16 | +15 | DOGE | UP | 0.56 | 0.73 | 1.38 |
| 12-20 18:16 | +10 | DOGE | UP | 0.56 | 0.73 | 1.38 |
| 12-20 18:16 | +5 | DOGE | UP | 0.56 | 0.73 | 1.38 |
| 12-20 18:16 | +10 stop | BTC | DOWN | 0.57 | 0.73 | 1.28 |
| 12-20 18:16 | +20 | BTC | DOWN | 0.57 | 0.77 | 1.69 |
| 12-20 18:16 | +15 | BTC | DOWN | 0.57 | 0.73 | 1.28 |
| 12-20 18:16 | +10 | BTC | DOWN | 0.57 | 0.73 | 1.28 |
| 12-20 18:16 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
