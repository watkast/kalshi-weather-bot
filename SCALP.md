# Range-Scalp Bot

*Updated Wed Dec 16 05:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86922 | 75797 | 11125 (218) | 3 | $-23592.32 | -4.3% |
| **+10¢** | 64529 | 51516 | 13013 (272) | 3 | $-22237.59 | -5.5% |
| **+15¢** | 54021 | 40010 | 14011 (346) | 4 | $-20093.43 | -5.9% |
| **+20¢** | 48074 | 33337 | 14737 (426) | 4 | $-18151.40 | -6.0% |
| **+10¢ (15¢ stop)** | 105342 | 105050 | 292 (177) | 1 | $-38502.16 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 05:02 | +10 stop | HYPE | UP | 0.71 | open |  |
| 12-16 05:02 | +20 | HYPE | UP | 0.71 | open |  |
| 12-16 05:02 | +15 | HYPE | UP | 0.70 | open |  |
| 12-16 05:02 | +10 | HYPE | UP | 0.69 | open |  |
| 12-16 05:02 | +5 | HYPE | UP | 0.69 | open |  |
| 12-16 05:01 | +10 stop | ETH | UP | 0.70 | 0.83 | 1.05 |
| 12-16 05:01 | +20 | ETH | UP | 0.70 | open |  |
| 12-16 05:01 | +15 | ETH | UP | 0.70 | open |  |
| 12-16 05:01 | +10 | ETH | UP | 0.70 | 0.83 | 1.05 |
| 12-16 05:01 | +5 | ETH | UP | 0.70 | 0.83 | 1.05 |
| 12-16 05:01 | +10 stop | ZEC | DOWN | 0.50 | 0.23 | -3.01 |
| 12-16 05:01 | +20 | ZEC | DOWN | 0.50 | open |  |
| 12-16 05:01 | +15 | ZEC | DOWN | 0.50 | open |  |
| 12-16 05:01 | +10 | ZEC | DOWN | 0.51 | open |  |
| 12-16 05:01 | +5 | ZEC | DOWN | 0.51 | open |  |
| 12-16 05:01 | +10 stop | DOGE | DOWN | 0.53 | 0.32 | -2.44 |
| 12-16 05:01 | +20 | DOGE | DOWN | 0.53 | open |  |
| 12-16 05:01 | +15 | DOGE | DOWN | 0.53 | open |  |
| 12-16 05:01 | +10 | DOGE | DOWN | 0.53 | open |  |
| 12-16 05:01 | +5 | DOGE | DOWN | 0.53 | open |  |
| 12-16 04:56 | +10 stop | DOGE | UP | 0.64 | 0.83 | 1.63 |
| 12-16 04:56 | +15 | DOGE | UP | 0.64 | 0.83 | 1.63 |
| 12-16 04:56 | +10 | DOGE | UP | 0.65 | 0.83 | 1.54 |
| 12-16 04:56 | +5 | DOGE | UP | 0.65 | 0.83 | 1.54 |
| 12-16 04:53 | +10 stop | SOL | UP | 0.57 | 0.72 | 1.17 |
| 12-16 04:52 | +10 stop | XRP | UP | 0.69 | 0.80 | 0.83 |
| 12-16 04:52 | +15 | XRP | UP | 0.69 | 0.86 | 1.46 |
| 12-16 04:52 | +10 | XRP | UP | 0.69 | 0.80 | 0.83 |
| 12-16 04:52 | +5 | XRP | UP | 0.69 | 0.75 | 0.31 |
| 12-16 04:51 | +10 stop | HYPE | UP | 0.56 | 0.72 | 1.27 |
| 12-16 04:51 | +15 | HYPE | UP | 0.56 | 0.72 | 1.27 |
| 12-16 04:51 | +10 | HYPE | UP | 0.56 | 0.72 | 1.27 |
| 12-16 04:51 | +5 | HYPE | UP | 0.56 | 0.65 | 0.56 |
| 12-16 04:51 | +10 stop | ETH | UP | 0.67 | 0.81 | 1.13 |
| 12-16 04:51 | +5 | DOGE | UP | 0.62 | 0.67 | 0.17 |
| 12-16 04:49 | +10 stop | NEAR | UP | 0.46 | 0.27 | -2.22 |
| 12-16 04:49 | +10 | NEAR | UP | 0.46 | no | -4.78 |
| 12-16 04:49 | +5 | BTC | UP | 0.70 | 0.80 | 0.73 |
| 12-16 04:49 | +5 | NEAR | UP | 0.67 | no | -6.86 |
| 12-16 04:48 | +5 | HYPE | UP | 0.68 | 0.78 | 0.71 |
