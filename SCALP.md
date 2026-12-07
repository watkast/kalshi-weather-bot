# Range-Scalp Bot

*Updated Mon Dec 07 02:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81189 | 70816 | 10373 (187) | 1 | $-22008.41 | -4.3% |
| **+10¢** | 60360 | 48213 | 12147 (233) | 1 | $-20874.09 | -5.5% |
| **+15¢** | 50581 | 37505 | 13076 (295) | 0 | $-18796.61 | -5.9% |
| **+20¢** | 45023 | 31268 | 13755 (369) | 0 | $-16980.44 | -6.0% |
| **+10¢ (15¢ stop)** | 98616 | 98367 | 249 (149) | 0 | $-36344.06 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 02:08 | +10 stop | ZEC | DOWN | 0.67 | 0.51 | -1.94 |
| 12-07 02:08 | +10 | ZEC | DOWN | 0.67 | open |  |
| 12-07 02:08 | +5 | ZEC | DOWN | 0.67 | open |  |
| 12-07 02:05 | +10 stop | ZEC | UP | 0.54 | 0.65 | 0.76 |
| 12-07 02:05 | +20 | ZEC | UP | 0.53 | 0.77 | 2.09 |
| 12-07 02:05 | +15 | ZEC | UP | 0.53 | 0.77 | 2.09 |
| 12-07 02:05 | +10 | ZEC | UP | 0.53 | 0.65 | 0.86 |
| 12-07 02:05 | +5 | ZEC | UP | 0.53 | 0.65 | 0.86 |
| 12-07 01:55 | +10 stop | ZEC | DOWN | 0.37 | 0.54 | 1.35 |
| 12-07 01:54 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-07 01:52 | +10 stop | NEAR | UP | 0.71 | 0.81 | 0.74 |
| 12-07 01:52 | +10 stop | DOGE | DOWN | 0.55 | 0.38 | -2.05 |
| 12-07 01:51 | +10 stop | XRP | UP | 0.71 | 0.83 | 0.95 |
| 12-07 01:50 | +10 stop | ZEC | DOWN | 0.55 | 0.31 | -2.70 |
| 12-07 01:50 | +15 | XRP | UP | 0.71 | 0.91 | 1.79 |
| 12-07 01:50 | +10 | XRP | UP | 0.71 | 0.83 | 0.95 |
| 12-07 01:50 | +5 | XRP | UP | 0.71 | 0.83 | 0.95 |
| 12-07 01:50 | +10 stop | ZEC | UP | 0.39 | 0.55 | 1.25 |
| 12-07 01:50 | +10 stop | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-07 01:50 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-07 01:50 | +10 stop | BNB | UP | 0.58 | 0.72 | 1.07 |
| 12-07 01:50 | +10 stop | SOL | UP | 0.66 | 0.80 | 1.12 |
| 12-07 01:49 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-07 01:48 | +10 stop | HYPE | UP | 0.59 | 0.43 | -1.95 |
| 12-07 01:48 | +20 | HYPE | UP | 0.59 | 0.80 | 1.81 |
| 12-07 01:48 | +15 | HYPE | UP | 0.59 | 0.80 | 1.81 |
| 12-07 01:48 | +10 | HYPE | UP | 0.61 | 0.71 | 0.68 |
| 12-07 01:48 | +5 | HYPE | UP | 0.61 | 0.70 | 0.58 |
| 12-07 01:48 | +5 | ZEC | DOWN | 0.61 | yes | -6.27 |
| 12-07 01:48 | +10 stop | DOGE | DOWN | 0.65 | 0.48 | -2.04 |
| 12-07 01:48 | +10 stop | BNB | DOWN | 0.66 | 0.48 | -2.14 |
| 12-07 01:47 | +10 stop | ZEC | DOWN | 0.58 | 0.35 | -2.64 |
| 12-07 01:47 | +20 | ZEC | DOWN | 0.58 | yes | -5.98 |
| 12-07 01:47 | +15 | ZEC | DOWN | 0.59 | yes | -6.07 |
| 12-07 01:47 | +10 | ZEC | DOWN | 0.59 | yes | -6.07 |
| 12-07 01:47 | +5 | ZEC | DOWN | 0.59 | 0.64 | 0.16 |
| 12-07 01:47 | +10 stop | XRP | UP | 0.58 | 0.74 | 1.25 |
| 12-07 01:47 | +20 | XRP | UP | 0.58 | 0.83 | 2.22 |
| 12-07 01:47 | +15 | XRP | UP | 0.58 | 0.74 | 1.28 |
| 12-07 01:47 | +10 | XRP | UP | 0.58 | 0.74 | 1.28 |
