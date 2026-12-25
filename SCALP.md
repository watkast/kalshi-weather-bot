# Range-Scalp Bot

*Updated Fri Dec 25 19:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100383 | 87580 | 12803 (263) | 0 | $-26888.58 | -4.3% |
| **+10¢** | 74265 | 59275 | 14990 (321) | 1 | $-25552.25 | -5.5% |
| **+15¢** | 62142 | 46035 | 16107 (404) | 2 | $-22803.00 | -5.9% |
| **+20¢** | 55269 | 38315 | 16954 (503) | 4 | $-20562.05 | -5.9% |
| **+10¢ (15¢ stop)** | 120915 | 120555 | 360 (214) | 0 | $-43257.64 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 19:27 | +10 stop | BNB | DOWN | 0.53 | 0.31 | -2.53 |
| 12-25 19:27 | +5 | BNB | DOWN | 0.54 | 0.60 | 0.25 |
| 12-25 19:26 | +10 stop | BNB | DOWN | 0.58 | 0.70 | 0.87 |
| 12-25 19:26 | +10 stop | HYPE | UP | 0.66 | 0.77 | 0.81 |
| 12-25 19:26 | +15 | HYPE | UP | 0.66 | open |  |
| 12-25 19:26 | +10 | HYPE | UP | 0.66 | 0.77 | 0.81 |
| 12-25 19:26 | +5 | HYPE | UP | 0.66 | 0.77 | 0.81 |
| 12-25 19:25 | +10 stop | BTC | UP | 0.71 | 0.91 | 1.78 |
| 12-25 19:25 | +20 | BTC | UP | 0.71 | open |  |
| 12-25 19:25 | +15 | BTC | UP | 0.71 | 0.91 | 1.78 |
| 12-25 19:25 | +10 | BTC | UP | 0.71 | 0.91 | 1.78 |
| 12-25 19:25 | +5 | BTC | UP | 0.71 | 0.91 | 1.78 |
| 12-25 19:25 | +10 | BNB | UP | 0.59 | open |  |
| 12-25 19:24 | +20 | BNB | UP | 0.55 | open |  |
| 12-25 19:24 | +10 | BNB | UP | 0.55 | 0.69 | 1.07 |
| 12-25 19:23 | +10 stop | BNB | UP | 0.63 | 0.46 | -2.05 |
| 12-25 19:23 | +10 stop | BTC | UP | 0.66 | 0.84 | 1.54 |
| 12-25 19:23 | +10 stop | XRP | UP | 0.61 | 0.77 | 1.30 |
| 12-25 19:23 | +10 | DOGE | UP | 0.70 | 0.82 | 0.94 |
| 12-25 19:23 | +5 | DOGE | UP | 0.70 | 0.82 | 0.94 |
| 12-25 19:23 | +10 stop | ZEC | UP | 0.64 | 0.78 | 1.10 |
| 12-25 19:22 | +10 stop | XRP | DOWN | 0.66 | 0.45 | -2.44 |
| 12-25 19:22 | +10 stop | NEAR | UP | 0.69 | 0.86 | 1.46 |
| 12-25 19:22 | +10 | NEAR | UP | 0.69 | 0.86 | 1.46 |
| 12-25 19:22 | +5 | NEAR | UP | 0.69 | 0.77 | 0.52 |
| 12-25 19:21 | +10 stop | ZEC | DOWN | 0.61 | 0.45 | -1.95 |
| 12-25 19:21 | +10 stop | SOL | UP | 0.60 | 0.86 | 2.34 |
| 12-25 19:21 | +10 stop | BTC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-25 19:21 | +10 stop | BNB | DOWN | 0.62 | 0.41 | -2.44 |
| 12-25 19:21 | +15 | BNB | DOWN | 0.61 | open |  |
| 12-25 19:21 | +5 | BNB | DOWN | 0.61 | 0.70 | 0.58 |
| 12-25 19:20 | +10 | DOGE | UP | 0.48 | 0.59 | 0.70 |
| 12-25 19:20 | +5 | DOGE | UP | 0.48 | 0.59 | 0.70 |
| 12-25 19:19 | +15 | BTC | UP | 0.64 | 0.84 | 1.73 |
| 12-25 19:19 | +5 | BTC | UP | 0.64 | 0.84 | 1.73 |
| 12-25 19:19 | +10 stop | BNB | UP | 0.56 | 0.39 | -2.05 |
| 12-25 19:19 | +10 | BNB | UP | 0.56 | 0.70 | 1.07 |
| 12-25 19:19 | +5 | BNB | UP | 0.56 | 0.63 | 0.35 |
| 12-25 19:19 | +10 stop | XRP | DOWN | 0.55 | 0.65 | 0.66 |
| 12-25 19:18 | +5 | ZEC | UP | 0.66 | 0.78 | 0.91 |
