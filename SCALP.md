# Range-Scalp Bot

*Updated Mon Dec 28 03:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104130 | 90878 | 13252 (270) | 1 | $-27766.68 | -4.2% |
| **+10¢** | 76964 | 61426 | 15538 (329) | 1 | $-26530.49 | -5.5% |
| **+15¢** | 64375 | 47685 | 16690 (413) | 2 | $-23655.78 | -5.9% |
| **+20¢** | 57286 | 39725 | 17561 (513) | 2 | $-21270.56 | -5.9% |
| **+10¢ (15¢ stop)** | 125301 | 124934 | 367 (219) | 0 | $-44439.84 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 03:13 | +10 stop | XRP | UP | 0.39 | 0.54 | 1.15 |
| 12-28 03:13 | +10 | XRP | UP | 0.39 | 0.54 | 1.15 |
| 12-28 03:13 | +5 | XRP | UP | 0.39 | 0.54 | 1.15 |
| 12-28 03:11 | +10 stop | SOL | DOWN | 0.54 | 0.65 | 0.76 |
| 12-28 03:11 | +10 stop | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 12-28 03:11 | +20 | HYPE | UP | 0.57 | 0.85 | 2.53 |
| 12-28 03:11 | +15 | HYPE | UP | 0.57 | 0.72 | 1.17 |
| 12-28 03:11 | +10 | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 12-28 03:11 | +5 | HYPE | UP | 0.57 | 0.65 | 0.46 |
| 12-28 03:11 | +10 stop | ZEC | UP | 0.67 | 0.85 | 1.55 |
| 12-28 03:10 | +10 stop | ETH | UP | 0.60 | 0.30 | -3.32 |
| 12-28 03:10 | +5 | ETH | UP | 0.60 | 0.71 | 0.78 |
| 12-28 03:10 | +10 stop | SOL | UP | 0.58 | 0.31 | -3.03 |
| 12-28 03:10 | +10 stop | XRP | DOWN | 0.64 | 0.85 | 1.84 |
| 12-28 03:10 | +10 stop | DOGE | UP | 0.58 | 0.25 | -3.62 |
| 12-28 03:10 | +10 stop | XRP | UP | 0.47 | 0.61 | 1.05 |
| 12-28 03:09 | +10 stop | BNB | UP | 0.69 | 0.48 | -2.43 |
| 12-28 03:09 | +10 stop | XRP | DOWN | 0.44 | 0.54 | 0.64 |
| 12-28 03:09 | +10 | HYPE | UP | 0.64 | 0.80 | 1.31 |
| 12-28 03:08 | +10 stop | HYPE | UP | 0.65 | 0.80 | 1.22 |
| 12-28 03:08 | +5 | HYPE | UP | 0.65 | 0.80 | 1.22 |
| 12-28 03:08 | +10 stop | ZEC | UP | 0.61 | 0.84 | 2.03 |
| 12-28 03:08 | +10 stop | BTC | DOWN | 0.59 | 0.78 | 1.60 |
| 12-28 03:08 | +10 stop | DOGE | DOWN | 0.56 | 0.41 | -1.85 |
| 12-28 03:08 | +10 stop | HYPE | DOWN | 0.50 | 0.65 | 1.16 |
| 12-28 03:08 | +5 | HYPE | DOWN | 0.50 | 0.65 | 1.16 |
| 12-28 03:08 | +10 stop | BNB | DOWN | 0.65 | 0.46 | -2.24 |
| 12-28 03:07 | +10 stop | ZEC | DOWN | 0.71 | 0.45 | -2.93 |
| 12-28 03:07 | +15 | ZEC | DOWN | 0.71 | open |  |
| 12-28 03:07 | +10 | ZEC | DOWN | 0.71 | open |  |
| 12-28 03:07 | +5 | ZEC | DOWN | 0.71 | open |  |
| 12-28 03:07 | +10 stop | SOL | DOWN | 0.71 | 0.51 | -2.33 |
| 12-28 03:06 | +10 stop | BNB | DOWN | 0.52 | 0.68 | 1.26 |
| 12-28 03:06 | +10 stop | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-28 03:06 | +10 stop | ETH | DOWN | 0.61 | 0.43 | -2.15 |
| 12-28 03:05 | +10 stop | BTC | UP | 0.63 | 0.36 | -3.04 |
| 12-28 03:05 | +10 | BTC | UP | 0.63 | 0.83 | 1.73 |
| 12-28 03:05 | +10 stop | BNB | UP | 0.60 | 0.37 | -2.64 |
| 12-28 03:05 | +10 stop | HYPE | DOWN | 0.70 | 0.52 | -2.13 |
| 12-28 03:05 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.42 |
