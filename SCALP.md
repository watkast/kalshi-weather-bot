# Range-Scalp Bot

*Updated Fri Dec 11 10:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84506 | 73709 | 10797 (208) | 1 | $-22858.89 | -4.3% |
| **+10¢** | 62750 | 50109 | 12641 (261) | 2 | $-21609.66 | -5.5% |
| **+15¢** | 52526 | 38910 | 13616 (327) | 2 | $-19602.76 | -5.9% |
| **+20¢** | 46747 | 32428 | 14319 (404) | 2 | $-17688.36 | -6.0% |
| **+10¢ (15¢ stop)** | 102526 | 102249 | 277 (168) | 0 | $-37744.26 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 10:38 | +5 | NEAR | UP | 0.57 | 0.64 | 0.35 |
| 12-11 10:38 | +10 stop | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-11 10:38 | +10 | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-11 10:37 | +10 stop | NEAR | UP | 0.57 | 0.26 | -3.42 |
| 12-11 10:37 | +10 | NEAR | UP | 0.57 | open |  |
| 12-11 10:37 | +5 | NEAR | UP | 0.58 | 0.63 | 0.15 |
| 12-11 10:37 | +10 stop | BTC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-11 10:37 | +10 stop | ETH | DOWN | 0.58 | 0.74 | 1.28 |
| 12-11 10:36 | +10 stop | BNB | DOWN | 0.55 | 0.66 | 0.76 |
| 12-11 10:36 | +10 | BNB | DOWN | 0.54 | 0.66 | 0.86 |
| 12-11 10:36 | +10 stop | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 10:36 | +20 | HYPE | DOWN | 0.63 | 0.84 | 1.83 |
| 12-11 10:36 | +15 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 10:36 | +10 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 10:36 | +5 | HYPE | DOWN | 0.63 | 0.70 | 0.38 |
| 12-11 10:35 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-11 10:35 | +15 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-11 10:35 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-11 10:35 | +5 | DOGE | DOWN | 0.68 | 0.75 | 0.40 |
| 12-11 10:35 | +10 | BNB | DOWN | 0.51 | 0.65 | 1.06 |
| 12-11 10:34 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-11 10:34 | +5 | ETH | DOWN | 0.65 | 0.74 | 0.60 |
| 12-11 10:34 | +10 stop | BTC | DOWN | 0.58 | 0.40 | -2.15 |
| 12-11 10:33 | +10 stop | BNB | DOWN | 0.61 | 0.46 | -1.85 |
| 12-11 10:33 | +5 | HYPE | DOWN | 0.70 | 0.79 | 0.63 |
| 12-11 10:33 | +10 stop | ZEC | DOWN | 0.63 | 0.83 | 1.70 |
| 12-11 10:33 | +5 | NEAR | UP | 0.67 | 0.72 | 0.19 |
| 12-11 10:32 | +10 stop | NEAR | UP | 0.59 | 0.71 | 0.88 |
| 12-11 10:32 | +20 | NEAR | UP | 0.60 | open |  |
| 12-11 10:32 | +15 | NEAR | UP | 0.60 | open |  |
| 12-11 10:32 | +10 | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-11 10:32 | +5 | NEAR | UP | 0.60 | 0.66 | 0.27 |
| 12-11 10:31 | +10 stop | BTC | UP | 0.61 | 0.45 | -1.95 |
| 12-11 10:31 | +20 | BTC | UP | 0.61 | open |  |
| 12-11 10:31 | +15 | BTC | UP | 0.61 | open |  |
| 12-11 10:31 | +10 | BTC | UP | 0.61 | open |  |
| 12-11 10:31 | +5 | BTC | UP | 0.61 | open |  |
| 12-11 10:31 | +10 stop | ZEC | DOWN | 0.61 | 0.41 | -2.34 |
| 12-11 10:31 | +20 | ZEC | DOWN | 0.61 | 0.83 | 1.93 |
| 12-11 10:31 | +15 | ZEC | DOWN | 0.61 | 0.83 | 1.93 |
