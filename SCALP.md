# Range-Scalp Bot

*Updated Wed Dec 09 06:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83001 | 72381 | 10620 (197) | 2 | $-22597.25 | -4.3% |
| **+10¢** | 61662 | 49224 | 12438 (245) | 3 | $-21466.91 | -5.5% |
| **+15¢** | 51631 | 38242 | 13389 (311) | 3 | $-19411.91 | -6.0% |
| **+20¢** | 45966 | 31882 | 14084 (386) | 3 | $-17576.27 | -6.1% |
| **+10¢ (15¢ stop)** | 100794 | 100527 | 267 (161) | 0 | $-37317.27 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 05:56 | +10 stop | XRP | DOWN | 0.60 | 0.38 | -2.54 |
| 12-09 05:49 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.67 |
| 12-09 05:49 | +10 stop | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-09 05:49 | +10 stop | BNB | DOWN | 0.62 | 0.78 | 1.25 |
| 12-09 05:49 | +10 stop | ZEC | DOWN | 0.57 | 0.73 | 1.24 |
| 12-09 05:49 | +5 | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 12-09 05:49 | +10 stop | NEAR | DOWN | 0.59 | 0.71 | 0.88 |
| 12-09 05:49 | +20 | NEAR | DOWN | 0.59 | 0.85 | 2.34 |
| 12-09 05:49 | +15 | NEAR | DOWN | 0.59 | 0.85 | 2.34 |
| 12-09 05:49 | +10 | NEAR | DOWN | 0.59 | 0.71 | 0.88 |
| 12-09 05:49 | +5 | NEAR | DOWN | 0.59 | 0.64 | 0.16 |
| 12-09 05:48 | +5 | BTC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-09 05:48 | +5 | DOGE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-09 05:48 | +10 stop | XRP | UP | 0.56 | 0.38 | -2.15 |
| 12-09 05:48 | +10 | XRP | UP | 0.56 | 0.74 | 1.48 |
| 12-09 05:48 | +5 | DOGE | DOWN | 0.53 | 0.60 | 0.35 |
| 12-09 05:48 | +5 | XRP | UP | 0.65 | 0.74 | 0.61 |
| 12-09 05:47 | +5 | SOL | UP | 0.51 | 0.57 | 0.24 |
| 12-09 05:47 | +10 stop | XRP | UP | 0.51 | 0.65 | 1.06 |
| 12-09 05:47 | +20 | XRP | UP | 0.51 | 0.74 | 1.98 |
| 12-09 05:47 | +15 | XRP | UP | 0.51 | 0.74 | 1.98 |
| 12-09 05:47 | +10 | XRP | UP | 0.51 | 0.65 | 1.06 |
| 12-09 05:47 | +5 | XRP | UP | 0.51 | 0.57 | 0.24 |
| 12-09 05:47 | +10 stop | BTC | UP | 0.49 | 0.31 | -2.13 |
| 12-09 05:47 | +20 | BTC | UP | 0.49 | open |  |
| 12-09 05:47 | +15 | BTC | UP | 0.49 | open |  |
| 12-09 05:47 | +10 | BTC | UP | 0.49 | open |  |
| 12-09 05:47 | +5 | BTC | UP | 0.49 | 0.55 | 0.24 |
| 12-09 05:47 | +10 stop | ETH | UP | 0.55 | 0.29 | -2.93 |
| 12-09 05:47 | +20 | ETH | UP | 0.55 | open |  |
| 12-09 05:47 | +15 | ETH | UP | 0.55 | open |  |
| 12-09 05:47 | +10 | ETH | UP | 0.55 | open |  |
| 12-09 05:47 | +5 | ETH | UP | 0.55 | open |  |
| 12-09 05:46 | +10 stop | ZEC | UP | 0.61 | 0.45 | -1.95 |
| 12-09 05:46 | +20 | ZEC | UP | 0.61 | 0.85 | 2.14 |
| 12-09 05:46 | +15 | ZEC | UP | 0.61 | 0.78 | 1.40 |
| 12-09 05:46 | +10 | ZEC | UP | 0.61 | 0.78 | 1.40 |
| 12-09 05:46 | +5 | ZEC | UP | 0.61 | 0.78 | 1.40 |
| 12-09 05:46 | +10 stop | BNB | UP | 0.60 | 0.36 | -2.74 |
| 12-09 05:46 | +20 | BNB | UP | 0.60 | open |  |
