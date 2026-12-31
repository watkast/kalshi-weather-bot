# Range-Scalp Bot

*Updated Thu Dec 31 23:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108804 | 94923 | 13881 (285) | 5 | $-29223.48 | -4.3% |
| **+10¢** | 80421 | 64146 | 16275 (356) | 6 | $-27883.01 | -5.5% |
| **+15¢** | 67241 | 49746 | 17495 (448) | 7 | $-25054.86 | -5.9% |
| **+20¢** | 59823 | 41431 | 18392 (551) | 9 | $-22485.51 | -6.0% |
| **+10¢ (15¢ stop)** | 130793 | 130403 | 390 (235) | 2 | $-46279.41 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 23:24 | +10 stop | BTC | UP | 0.36 | 0.55 | 1.55 |
| 12-31 23:23 | +15 | BTC | UP | 0.49 | open |  |
| 12-31 23:23 | +10 stop | BTC | UP | 0.59 | 0.44 | -1.85 |
| 12-31 23:23 | +10 | BTC | UP | 0.59 | open |  |
| 12-31 23:23 | +5 | BTC | UP | 0.59 | open |  |
| 12-31 23:23 | +5 | HYPE | DOWN | 0.58 | 0.69 | 0.78 |
| 12-31 23:23 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-31 23:23 | +10 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-31 23:23 | +5 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-31 23:22 | +10 stop | XRP | DOWN | 0.57 | 0.41 | -1.95 |
| 12-31 23:22 | +10 stop | ETH | DOWN | 0.57 | open |  |
| 12-31 23:22 | +15 | ETH | DOWN | 0.57 | open |  |
| 12-31 23:22 | +10 | ETH | DOWN | 0.57 | open |  |
| 12-31 23:22 | +5 | ETH | DOWN | 0.57 | 0.66 | 0.56 |
| 12-31 23:22 | +10 stop | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-31 23:22 | +5 | XRP | DOWN | 0.57 | open |  |
| 12-31 23:22 | +10 stop | ZEC | DOWN | 0.53 | open |  |
| 12-31 23:22 | +10 stop | BNB | UP | 0.71 | 0.81 | 0.74 |
| 12-31 23:22 | +20 | BNB | UP | 0.71 | open |  |
| 12-31 23:22 | +15 | BNB | UP | 0.71 | 0.86 | 1.26 |
| 12-31 23:22 | +10 | BNB | UP | 0.71 | 0.81 | 0.74 |
| 12-31 23:22 | +5 | BNB | UP | 0.71 | 0.80 | 0.63 |
| 12-31 23:22 | +10 stop | SOL | DOWN | 0.71 | 0.56 | -1.83 |
| 12-31 23:22 | +10 stop | BTC | UP | 0.46 | 0.56 | 0.64 |
| 12-31 23:22 | +20 | BTC | UP | 0.46 | open |  |
| 12-31 23:22 | +15 | BTC | UP | 0.46 | 0.61 | 1.15 |
| 12-31 23:22 | +10 | BTC | UP | 0.46 | 0.56 | 0.64 |
| 12-31 23:22 | +5 | BTC | UP | 0.46 | 0.56 | 0.64 |
| 12-31 23:21 | +10 stop | DOGE | UP | 0.46 | 0.56 | 0.64 |
| 12-31 23:21 | +15 | DOGE | UP | 0.46 | open |  |
| 12-31 23:21 | +10 | DOGE | UP | 0.46 | 0.56 | 0.64 |
| 12-31 23:21 | +5 | DOGE | UP | 0.46 | 0.56 | 0.64 |
| 12-31 23:21 | +5 | XRP | UP | 0.51 | 0.66 | 1.16 |
| 12-31 23:19 | +10 stop | NEAR | UP | 0.58 | 0.28 | -3.33 |
| 12-31 23:19 | +20 | NEAR | UP | 0.58 | open |  |
| 12-31 23:19 | +15 | NEAR | UP | 0.58 | open |  |
| 12-31 23:19 | +10 | NEAR | UP | 0.58 | open |  |
| 12-31 23:19 | +5 | NEAR | UP | 0.58 | open |  |
| 12-31 23:19 | +10 stop | ZEC | UP | 0.68 | 0.40 | -3.13 |
| 12-31 23:19 | +10 | ZEC | UP | 0.69 | open |  |
