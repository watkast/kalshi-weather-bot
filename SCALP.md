# Range-Scalp Bot

*Updated Thu Dec 17 21:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88895 | 77524 | 11371 (229) | 2 | $-24013.09 | -4.3% |
| **+10¢** | 65947 | 52653 | 13294 (285) | 4 | $-22582.79 | -5.4% |
| **+15¢** | 55205 | 40903 | 14302 (362) | 6 | $-20275.77 | -5.9% |
| **+20¢** | 49127 | 34089 | 15038 (443) | 8 | $-18244.51 | -5.9% |
| **+10¢ (15¢ stop)** | 107617 | 107313 | 304 (185) | 2 | $-39167.94 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 21:10 | +5 | BNB | UP | 0.60 | 0.68 | 0.47 |
| 12-17 21:09 | +10 stop | BNB | UP | 0.64 | open |  |
| 12-17 21:09 | +20 | BNB | UP | 0.63 | open |  |
| 12-17 21:09 | +15 | BNB | UP | 0.63 | open |  |
| 12-17 21:09 | +10 | BNB | UP | 0.63 | open |  |
| 12-17 21:09 | +5 | BNB | UP | 0.63 | 0.68 | 0.17 |
| 12-17 21:09 | +5 | DOGE | UP | 0.61 | 0.70 | 0.58 |
| 12-17 21:09 | +10 stop | XRP | DOWN | 0.69 | 0.85 | 1.36 |
| 12-17 21:09 | +20 | XRP | DOWN | 0.69 | open |  |
| 12-17 21:09 | +15 | XRP | DOWN | 0.69 | 0.85 | 1.36 |
| 12-17 21:09 | +5 | XRP | DOWN | 0.69 | 0.78 | 0.62 |
| 12-17 21:09 | +10 stop | SOL | DOWN | 0.56 | 0.71 | 1.17 |
| 12-17 21:09 | +10 | SOL | DOWN | 0.56 | 0.71 | 1.17 |
| 12-17 21:09 | +5 | SOL | DOWN | 0.57 | 0.65 | 0.46 |
| 12-17 21:09 | +10 stop | ZEC | UP | 0.57 | 0.29 | -3.13 |
| 12-17 21:09 | +10 stop | DOGE | UP | 0.58 | 0.70 | 0.87 |
| 12-17 21:09 | +20 | DOGE | UP | 0.58 | open |  |
| 12-17 21:09 | +15 | DOGE | UP | 0.58 | open |  |
| 12-17 21:09 | +10 | DOGE | UP | 0.58 | 0.70 | 0.87 |
| 12-17 21:09 | +5 | DOGE | UP | 0.59 | 0.67 | 0.47 |
| 12-17 21:09 | +10 stop | BTC | UP | 0.69 | open |  |
| 12-17 21:09 | +20 | BTC | UP | 0.69 | open |  |
| 12-17 21:09 | +15 | BTC | UP | 0.69 | open |  |
| 12-17 21:09 | +10 | BTC | UP | 0.69 | open |  |
| 12-17 21:09 | +5 | BTC | UP | 0.69 | open |  |
| 12-17 21:08 | +10 stop | SOL | UP | 0.55 | 0.65 | 0.66 |
| 12-17 21:08 | +20 | SOL | UP | 0.55 | open |  |
| 12-17 21:08 | +15 | SOL | UP | 0.55 | open |  |
| 12-17 21:08 | +10 | SOL | UP | 0.55 | 0.65 | 0.66 |
| 12-17 21:08 | +5 | SOL | UP | 0.55 | 0.65 | 0.66 |
| 12-17 21:08 | +10 stop | ZEC | UP | 0.66 | 0.47 | -2.24 |
| 12-17 21:08 | +20 | ZEC | UP | 0.66 | open |  |
| 12-17 21:08 | +15 | ZEC | UP | 0.66 | open |  |
| 12-17 21:08 | +10 | ZEC | UP | 0.63 | open |  |
| 12-17 21:08 | +5 | ZEC | UP | 0.63 | open |  |
| 12-17 21:04 | +10 stop | XRP | UP | 0.66 | 0.80 | 1.12 |
| 12-17 21:04 | +5 | SOL | UP | 0.70 | 0.78 | 0.52 |
| 12-17 21:04 | +5 | XRP | UP | 0.57 | 0.65 | 0.46 |
| 12-17 21:04 | +5 | HYPE | DOWN | 0.55 | 0.63 | 0.50 |
| 12-17 21:03 | +5 | DOGE | UP | 0.58 | 0.63 | 0.15 |
