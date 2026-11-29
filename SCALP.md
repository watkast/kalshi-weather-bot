# Range-Scalp Bot

*Updated Sun Nov 29 19:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75756 | 66075 | 9681 (172) | 0 | $-20506.35 | -4.3% |
| **+10¢** | 56431 | 45134 | 11297 (219) | 0 | $-19080.42 | -5.4% |
| **+15¢** | 47246 | 35082 | 12164 (278) | 0 | $-17105.81 | -5.8% |
| **+20¢** | 42044 | 29247 | 12797 (347) | 0 | $-15409.66 | -5.8% |
| **+10¢ (15¢ stop)** | 92241 | 92017 | 224 (136) | 0 | $-34172.28 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 19:14 | +10 stop | SOL | UP | 0.46 | 0.24 | -2.51 |
| 11-29 19:14 | +20 | SOL | UP | 0.45 | yes | 5.32 |
| 11-29 19:14 | +15 | SOL | UP | 0.45 | yes | 5.32 |
| 11-29 19:14 | +10 | SOL | UP | 0.45 | yes | 5.32 |
| 11-29 19:14 | +5 | SOL | UP | 0.46 | 0.54 | 0.44 |
| 11-29 19:12 | +10 stop | BTC | DOWN | 0.61 | 0.73 | 0.89 |
| 11-29 19:12 | +20 | BTC | DOWN | 0.61 | 0.84 | 2.03 |
| 11-29 19:12 | +5 | BTC | DOWN | 0.61 | 0.73 | 0.89 |
| 11-29 19:12 | +10 stop | NEAR | DOWN | 0.69 | 0.99 | 2.85 |
| 11-29 19:12 | +10 | NEAR | DOWN | 0.69 | 0.99 | 2.85 |
| 11-29 19:12 | +10 stop | BTC | UP | 0.40 | 0.67 | 2.37 |
| 11-29 19:12 | +20 | BTC | UP | 0.35 | 0.67 | 2.88 |
| 11-29 19:12 | +5 | BTC | UP | 0.35 | 0.67 | 2.88 |
| 11-29 19:11 | +10 stop | BNB | DOWN | 0.61 | 0.86 | 2.24 |
| 11-29 19:11 | +10 stop | XRP | UP | 0.69 | 0.35 | -3.71 |
| 11-29 19:10 | +10 stop | ETH | UP | 0.70 | 0.83 | 1.05 |
| 11-29 19:10 | +10 stop | BNB | DOWN | 0.61 | 0.42 | -2.25 |
| 11-29 19:08 | +10 stop | BTC | DOWN | 0.54 | 0.30 | -2.73 |
| 11-29 19:08 | +5 | NEAR | DOWN | 0.69 | 0.78 | 0.62 |
| 11-29 19:08 | +10 stop | DOGE | DOWN | 0.63 | 0.33 | -3.33 |
| 11-29 19:08 | +10 stop | NEAR | DOWN | 0.63 | 0.46 | -2.05 |
| 11-29 19:07 | +10 stop | ETH | DOWN | 0.64 | 0.35 | -3.23 |
| 11-29 19:07 | +10 stop | XRP | DOWN | 0.70 | 0.49 | -2.43 |
| 11-29 19:06 | +10 stop | BTC | UP | 0.66 | 0.51 | -1.84 |
| 11-29 19:06 | +10 | BTC | UP | 0.66 | no | -6.76 |
| 11-29 19:06 | +5 | BTC | UP | 0.66 | 0.75 | 0.60 |
| 11-29 19:06 | +10 stop | NEAR | UP | 0.55 | 0.66 | 0.76 |
| 11-29 19:06 | +5 | SOL | UP | 0.67 | 0.74 | 0.40 |
| 11-29 19:05 | +10 stop | DOGE | UP | 0.59 | 0.32 | -3.03 |
| 11-29 19:05 | +10 stop | XRP | UP | 0.64 | 0.45 | -2.25 |
| 11-29 19:05 | +10 stop | BNB | UP | 0.58 | 0.37 | -2.45 |
| 11-29 19:04 | +10 stop | BTC | UP | 0.62 | 0.72 | 0.68 |
| 11-29 19:04 | +15 | BTC | UP | 0.62 | no | -6.37 |
| 11-29 19:04 | +10 | BTC | UP | 0.62 | 0.72 | 0.68 |
| 11-29 19:04 | +5 | BTC | UP | 0.62 | 0.69 | 0.38 |
| 11-29 19:04 | +5 | SOL | UP | 0.60 | 0.66 | 0.27 |
| 11-29 19:04 | +10 stop | BNB | UP | 0.70 | 0.54 | -1.93 |
| 11-29 19:04 | +15 | BNB | UP | 0.70 | no | -7.15 |
| 11-29 19:04 | +10 | BNB | UP | 0.70 | no | -7.15 |
| 11-29 19:04 | +5 | BNB | UP | 0.70 | no | -7.15 |
