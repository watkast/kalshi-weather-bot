# Range-Scalp Bot

*Updated Tue Dec 22 18:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96272 | 83978 | 12294 (251) | 4 | $-25881.35 | -4.3% |
| **+10¢** | 71276 | 56895 | 14381 (307) | 6 | $-24503.72 | -5.5% |
| **+15¢** | 59659 | 44186 | 15473 (391) | 6 | $-22002.97 | -5.9% |
| **+20¢** | 53039 | 36763 | 16276 (481) | 6 | $-19893.14 | -6.0% |
| **+10¢ (15¢ stop)** | 116203 | 115861 | 342 (203) | 0 | $-41943.92 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 18:57 | +10 stop | BTC | DOWN | 0.64 | 0.41 | -2.64 |
| 12-22 18:57 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-22 18:57 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-22 18:57 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-22 18:57 | +5 | BTC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-22 18:56 | +10 stop | XRP | UP | 0.51 | 0.62 | 0.75 |
| 12-22 18:56 | +10 | XRP | UP | 0.52 | 0.62 | 0.65 |
| 12-22 18:56 | +5 | XRP | UP | 0.52 | 0.62 | 0.65 |
| 12-22 18:56 | +10 stop | XRP | DOWN | 0.42 | 0.66 | 2.06 |
| 12-22 18:56 | +10 | XRP | DOWN | 0.42 | 0.66 | 2.06 |
| 12-22 18:56 | +5 | XRP | DOWN | 0.42 | 0.66 | 2.06 |
| 12-22 18:55 | +10 stop | ETH | UP | 0.52 | 0.84 | 2.96 |
| 12-22 18:55 | +10 stop | NEAR | UP | 0.66 | 0.92 | 2.35 |
| 12-22 18:54 | +10 stop | DOGE | DOWN | 0.54 | 0.72 | 1.47 |
| 12-22 18:53 | +10 stop | ETH | DOWN | 0.68 | 0.30 | -4.11 |
| 12-22 18:53 | +5 | ETH | DOWN | 0.68 | open |  |
| 12-22 18:53 | +10 stop | ZEC | DOWN | 0.65 | 0.88 | 2.06 |
| 12-22 18:52 | +10 stop | NEAR | UP | 0.71 | 0.49 | -2.53 |
| 12-22 18:52 | +20 | NEAR | UP | 0.71 | 0.92 | 1.86 |
| 12-22 18:52 | +15 | NEAR | UP | 0.71 | 0.92 | 1.86 |
| 12-22 18:52 | +10 | NEAR | UP | 0.71 | 0.92 | 1.86 |
| 12-22 18:52 | +5 | NEAR | UP | 0.70 | 0.92 | 1.96 |
| 12-22 18:52 | +10 stop | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-22 18:52 | +10 | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-22 18:52 | +5 | XRP | DOWN | 0.71 | 0.78 | 0.42 |
| 12-22 18:51 | +10 stop | ETH | DOWN | 0.58 | 0.69 | 0.77 |
| 12-22 18:51 | +10 stop | ZEC | UP | 0.60 | 0.35 | -2.83 |
| 12-22 18:51 | +20 | ZEC | UP | 0.60 | open |  |
| 12-22 18:51 | +15 | ZEC | UP | 0.60 | open |  |
| 12-22 18:51 | +10 | ZEC | UP | 0.60 | open |  |
| 12-22 18:51 | +5 | ZEC | UP | 0.60 | open |  |
| 12-22 18:51 | +10 stop | HYPE | DOWN | 0.70 | 0.90 | 1.86 |
| 12-22 18:49 | +10 stop | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-22 18:48 | +10 stop | ETH | UP | 0.66 | 0.42 | -2.74 |
| 12-22 18:48 | +10 stop | HYPE | UP | 0.59 | 0.39 | -2.31 |
| 12-22 18:48 | +5 | HYPE | UP | 0.59 | open |  |
| 12-22 18:47 | +10 stop | SOL | DOWN | 0.56 | 0.72 | 1.27 |
| 12-22 18:47 | +5 | SOL | DOWN | 0.56 | 0.63 | 0.35 |
| 12-22 18:47 | +10 stop | DOGE | UP | 0.63 | 0.47 | -1.95 |
| 12-22 18:47 | +10 stop | BNB | DOWN | 0.60 | 0.44 | -1.95 |
