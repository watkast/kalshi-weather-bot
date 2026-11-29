# Range-Scalp Bot

*Updated Sun Nov 29 21:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75902 | 66193 | 9709 (172) | 0 | $-20624.80 | -4.3% |
| **+10¢** | 56533 | 45207 | 11326 (219) | 3 | $-19185.90 | -5.4% |
| **+15¢** | 47336 | 35143 | 12193 (278) | 3 | $-17194.96 | -5.8% |
| **+20¢** | 42121 | 29294 | 12827 (347) | 3 | $-15500.25 | -5.9% |
| **+10¢ (15¢ stop)** | 92418 | 92194 | 224 (136) | 0 | $-34237.42 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 21:34 | +10 stop | XRP | DOWN | 0.71 | 0.85 | 1.16 |
| 11-29 21:34 | +5 | XRP | DOWN | 0.71 | 0.85 | 1.16 |
| 11-29 21:31 | +10 stop | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 11-29 21:31 | +20 | BTC | DOWN | 0.63 | 0.83 | 1.73 |
| 11-29 21:31 | +15 | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 11-29 21:31 | +10 | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 11-29 21:31 | +5 | BTC | DOWN | 0.62 | 0.74 | 0.89 |
| 11-29 21:31 | +10 stop | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 11-29 21:31 | +20 | SOL | DOWN | 0.58 | 0.83 | 2.22 |
| 11-29 21:31 | +15 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 11-29 21:31 | +10 | SOL | DOWN | 0.59 | 0.73 | 1.09 |
| 11-29 21:31 | +5 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 11-29 21:31 | +10 stop | NEAR | UP | 0.51 | 0.30 | -2.43 |
| 11-29 21:31 | +20 | NEAR | UP | 0.51 | open |  |
| 11-29 21:31 | +15 | NEAR | UP | 0.51 | open |  |
| 11-29 21:31 | +10 | NEAR | UP | 0.51 | open |  |
| 11-29 21:31 | +5 | NEAR | UP | 0.51 | 0.57 | 0.24 |
| 11-29 21:31 | +10 stop | ZEC | UP | 0.56 | 0.34 | -2.54 |
| 11-29 21:31 | +20 | ZEC | UP | 0.56 | open |  |
| 11-29 21:31 | +15 | ZEC | UP | 0.55 | open |  |
| 11-29 21:31 | +10 | ZEC | UP | 0.55 | open |  |
| 11-29 21:31 | +5 | ZEC | UP | 0.57 | 0.62 | 0.15 |
| 11-29 21:31 | +10 stop | XRP | UP | 0.51 | 0.24 | -3.01 |
| 11-29 21:31 | +20 | XRP | UP | 0.51 | open |  |
| 11-29 21:31 | +15 | XRP | UP | 0.51 | open |  |
| 11-29 21:31 | +10 | XRP | UP | 0.52 | open |  |
| 11-29 21:31 | +5 | XRP | UP | 0.53 | 0.58 | 0.14 |
| 11-29 21:21 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.94 |
| 11-29 21:21 | +5 | NEAR | DOWN | 0.63 | 0.70 | 0.38 |
| 11-29 21:20 | +10 stop | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 11-29 21:20 | +10 stop | SOL | DOWN | 0.60 | 0.75 | 1.19 |
| 11-29 21:20 | +10 stop | DOGE | UP | 0.62 | 0.44 | -2.15 |
| 11-29 21:19 | +10 stop | BNB | UP | 0.64 | 0.42 | -2.55 |
| 11-29 21:19 | +10 stop | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 11-29 21:19 | +10 | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 11-29 21:19 | +5 | XRP | DOWN | 0.65 | 0.71 | 0.29 |
| 11-29 21:19 | +10 stop | BTC | DOWN | 0.70 | 0.48 | -2.53 |
| 11-29 21:19 | +10 | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 11-29 21:19 | +5 | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 11-29 21:19 | +5 | ZEC | DOWN | 0.67 | 0.72 | 0.19 |
