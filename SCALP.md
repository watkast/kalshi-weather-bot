# Range-Scalp Bot

*Updated Sun Dec 20 16:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93425 | 81477 | 11948 (246) | 0 | $-25183.64 | -4.3% |
| **+10¢** | 69259 | 55278 | 13981 (303) | 0 | $-23833.57 | -5.5% |
| **+15¢** | 57966 | 42923 | 15043 (385) | 4 | $-21412.94 | -5.9% |
| **+20¢** | 51565 | 35754 | 15811 (470) | 4 | $-19272.95 | -6.0% |
| **+10¢ (15¢ stop)** | 112928 | 112601 | 327 (197) | 0 | $-40854.24 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 16:31 | +10 stop | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-20 16:31 | +20 | BTC | DOWN | 0.64 | open |  |
| 12-20 16:31 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-20 16:31 | +10 | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-20 16:31 | +5 | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-20 16:31 | +10 stop | ZEC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-20 16:31 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-20 16:31 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-20 16:31 | +10 | ZEC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-20 16:31 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-20 16:31 | +10 stop | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-20 16:31 | +20 | XRP | DOWN | 0.70 | open |  |
| 12-20 16:31 | +15 | XRP | DOWN | 0.70 | open |  |
| 12-20 16:31 | +10 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-20 16:31 | +5 | XRP | DOWN | 0.70 | 0.75 | 0.21 |
| 12-20 16:31 | +10 stop | DOGE | DOWN | 0.62 | 0.72 | 0.68 |
| 12-20 16:31 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-20 16:31 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-20 16:31 | +10 | DOGE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-20 16:31 | +5 | DOGE | DOWN | 0.62 | 0.68 | 0.27 |
| 12-20 16:28 | +10 stop | BTC | UP | 0.71 | 0.85 | 1.16 |
| 12-20 16:28 | +10 stop | BNB | DOWN | 0.32 | 0.54 | 1.86 |
| 12-20 16:28 | +20 | BNB | DOWN | 0.32 | 0.54 | 1.86 |
| 12-20 16:28 | +15 | BNB | DOWN | 0.32 | 0.54 | 1.86 |
| 12-20 16:28 | +5 | BNB | DOWN | 0.32 | 0.54 | 1.86 |
| 12-20 16:27 | +10 stop | BTC | DOWN | 0.69 | 0.52 | -2.03 |
| 12-20 16:27 | +15 | BTC | DOWN | 0.69 | 0.95 | 2.42 |
| 12-20 16:27 | +10 | BTC | DOWN | 0.69 | 0.95 | 2.42 |
| 12-20 16:27 | +5 | BTC | DOWN | 0.68 | 0.95 | 2.51 |
| 12-20 16:27 | +10 stop | DOGE | UP | 0.48 | 0.60 | 0.85 |
| 12-20 16:27 | +20 | DOGE | UP | 0.47 | 0.74 | 2.38 |
| 12-20 16:27 | +5 | DOGE | UP | 0.47 | 0.60 | 0.95 |
| 12-20 16:27 | +10 | BNB | DOWN | 0.69 | yes | -7.05 |
| 12-20 16:27 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-20 16:25 | +10 stop | ETH | UP | 0.70 | 0.82 | 0.93 |
| 12-20 16:25 | +10 stop | SOL | DOWN | 0.64 | 0.44 | -2.35 |
| 12-20 16:25 | +20 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-20 16:25 | +15 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-20 16:25 | +10 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-20 16:25 | +5 | SOL | DOWN | 0.65 | yes | -6.66 |
