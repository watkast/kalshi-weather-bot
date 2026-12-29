# Range-Scalp Bot

*Updated Tue Dec 29 15:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105753 | 92260 | 13493 (279) | 7 | $-28393.34 | -4.3% |
| **+10¢** | 78165 | 62349 | 15816 (347) | 8 | $-27098.58 | -5.5% |
| **+15¢** | 65368 | 48370 | 16998 (434) | 8 | $-24292.21 | -5.9% |
| **+20¢** | 58184 | 40306 | 17878 (535) | 8 | $-21831.26 | -6.0% |
| **+10¢ (15¢ stop)** | 127255 | 126876 | 379 (227) | 0 | $-45066.96 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 15:24 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.73 |
| 12-29 15:24 | +10 stop | ZEC | DOWN | 0.70 | 0.90 | 1.81 |
| 12-29 15:24 | +5 | ZEC | DOWN | 0.70 | 0.78 | 0.52 |
| 12-29 15:21 | +10 stop | ZEC | UP | 0.55 | 0.68 | 0.96 |
| 12-29 15:21 | +20 | ZEC | UP | 0.55 | open |  |
| 12-29 15:21 | +15 | ZEC | UP | 0.59 | open |  |
| 12-29 15:21 | +10 | ZEC | UP | 0.59 | open |  |
| 12-29 15:21 | +5 | ZEC | UP | 0.59 | 0.68 | 0.57 |
| 12-29 15:21 | +10 stop | SOL | DOWN | 0.68 | 0.91 | 2.08 |
| 12-29 15:21 | +10 stop | HYPE | UP | 0.63 | 0.40 | -2.63 |
| 12-29 15:21 | +20 | HYPE | UP | 0.62 | open |  |
| 12-29 15:21 | +15 | HYPE | UP | 0.62 | open |  |
| 12-29 15:21 | +10 | HYPE | UP | 0.62 | open |  |
| 12-29 15:21 | +5 | HYPE | UP | 0.62 | open |  |
| 12-29 15:21 | +5 | ETH | UP | 0.54 | open |  |
| 12-29 15:21 | +10 stop | ETH | UP | 0.59 | 0.09 | -5.22 |
| 12-29 15:21 | +10 | ETH | UP | 0.59 | open |  |
| 12-29 15:21 | +5 | ETH | UP | 0.59 | 0.66 | 0.37 |
| 12-29 15:20 | +10 | BNB | UP | 0.63 | open |  |
| 12-29 15:20 | +5 | BNB | UP | 0.63 | open |  |
| 12-29 15:20 | +10 stop | BTC | UP | 0.67 | 0.45 | -2.54 |
| 12-29 15:20 | +10 | BTC | UP | 0.68 | open |  |
| 12-29 15:20 | +5 | BTC | UP | 0.68 | open |  |
| 12-29 15:20 | +5 | SOL | UP | 0.61 | open |  |
| 12-29 15:20 | +5 | DOGE | UP | 0.64 | open |  |
| 12-29 15:19 | +10 stop | DOGE | UP | 0.63 | 0.44 | -2.25 |
| 12-29 15:19 | +10 | DOGE | UP | 0.63 | open |  |
| 12-29 15:19 | +5 | DOGE | UP | 0.63 | 0.69 | 0.28 |
| 12-29 15:19 | +10 stop | XRP | UP | 0.65 | 0.47 | -2.14 |
| 12-29 15:19 | +20 | XRP | UP | 0.65 | open |  |
| 12-29 15:19 | +5 | XRP | UP | 0.65 | open |  |
| 12-29 15:17 | +15 | XRP | UP | 0.71 | open |  |
| 12-29 15:17 | +10 | XRP | UP | 0.71 | open |  |
| 12-29 15:17 | +5 | XRP | UP | 0.71 | 0.76 | 0.22 |
| 12-29 15:17 | +10 stop | BNB | UP | 0.69 | 0.51 | -2.17 |
| 12-29 15:17 | +20 | BNB | UP | 0.69 | open |  |
| 12-29 15:17 | +15 | BNB | UP | 0.69 | open |  |
| 12-29 15:17 | +10 | BNB | UP | 0.69 | 0.79 | 0.74 |
| 12-29 15:17 | +5 | BNB | UP | 0.69 | 0.78 | 0.63 |
| 12-29 15:17 | +10 stop | ZEC | UP | 0.68 | 0.80 | 0.92 |
