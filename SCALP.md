# Range-Scalp Bot

*Updated Mon Dec 14 00:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85887 | 74893 | 10994 (215) | 5 | $-23331.87 | -4.3% |
| **+10¢** | 63780 | 50920 | 12860 (268) | 6 | $-22011.42 | -5.5% |
| **+15¢** | 53376 | 39526 | 13850 (338) | 7 | $-19961.14 | -6.0% |
| **+20¢** | 47499 | 32930 | 14569 (414) | 7 | $-18086.92 | -6.1% |
| **+10¢ (15¢ stop)** | 104207 | 103920 | 287 (174) | 0 | $-38284.40 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 00:13 | +10 | NEAR | DOWN | 0.11 | 0.67 | 5.40 |
| 12-14 00:12 | +5 | NEAR | DOWN | 0.67 | open |  |
| 12-14 00:11 | +5 | NEAR | DOWN | 0.57 | 0.62 | 0.15 |
| 12-14 00:11 | +10 | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-14 00:11 | +5 | NEAR | DOWN | 0.56 | 0.63 | 0.35 |
| 12-14 00:10 | +10 stop | SOL | DOWN | 0.53 | 0.32 | -2.44 |
| 12-14 00:10 | +10 stop | NEAR | DOWN | 0.65 | 0.06 | -6.09 |
| 12-14 00:10 | +5 | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 12-14 00:09 | +5 | SOL | UP | 0.54 | 0.67 | 0.96 |
| 12-14 00:09 | +10 stop | BNB | UP | 0.53 | 0.70 | 1.37 |
| 12-14 00:09 | +10 stop | SOL | UP | 0.64 | 0.48 | -1.95 |
| 12-14 00:09 | +20 | HYPE | DOWN | 0.66 | 0.90 | 2.17 |
| 12-14 00:09 | +15 | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-14 00:08 | +10 stop | HYPE | DOWN | 0.71 | 0.83 | 0.97 |
| 12-14 00:08 | +10 stop | ZEC | UP | 0.68 | 0.51 | -2.04 |
| 12-14 00:08 | +20 | ZEC | UP | 0.68 | 0.92 | 2.22 |
| 12-14 00:08 | +15 | ZEC | UP | 0.68 | 0.87 | 1.66 |
| 12-14 00:08 | +10 | ZEC | UP | 0.68 | 0.87 | 1.66 |
| 12-14 00:08 | +5 | ZEC | UP | 0.68 | 0.77 | 0.61 |
| 12-14 00:07 | +10 stop | NEAR | UP | 0.70 | 0.54 | -1.93 |
| 12-14 00:07 | +10 | SOL | UP | 0.59 | 0.74 | 1.19 |
| 12-14 00:07 | +5 | SOL | UP | 0.60 | 0.65 | 0.17 |
| 12-14 00:06 | +10 stop | HYPE | UP | 0.61 | 0.46 | -1.85 |
| 12-14 00:06 | +10 stop | ETH | UP | 0.69 | 0.82 | 1.04 |
| 12-14 00:06 | +10 stop | SOL | UP | 0.64 | 0.49 | -1.85 |
| 12-14 00:06 | +10 | SOL | UP | 0.63 | 0.73 | 0.69 |
| 12-14 00:05 | +10 stop | BNB | DOWN | 0.69 | 0.50 | -2.23 |
| 12-14 00:05 | +20 | BNB | DOWN | 0.69 | open |  |
| 12-14 00:05 | +15 | BNB | DOWN | 0.69 | open |  |
| 12-14 00:05 | +10 | BNB | DOWN | 0.69 | open |  |
| 12-14 00:05 | +5 | BNB | DOWN | 0.69 | open |  |
| 12-14 00:05 | +10 stop | XRP | UP | 0.60 | 0.70 | 0.68 |
| 12-14 00:05 | +5 | XRP | UP | 0.60 | 0.68 | 0.47 |
| 12-14 00:05 | +10 stop | HYPE | UP | 0.49 | 0.59 | 0.66 |
| 12-14 00:05 | +5 | SOL | UP | 0.66 | 0.71 | 0.19 |
| 12-14 00:04 | +10 stop | BTC | DOWN | 0.59 | 0.39 | -2.34 |
| 12-14 00:04 | +10 stop | ETH | DOWN | 0.61 | 0.44 | -2.03 |
| 12-14 00:03 | +10 stop | SOL | UP | 0.53 | 0.65 | 0.86 |
| 12-14 00:03 | +10 | SOL | UP | 0.53 | 0.65 | 0.86 |
| 12-14 00:03 | +5 | SOL | UP | 0.53 | 0.60 | 0.35 |
