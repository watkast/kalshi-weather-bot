# Range-Scalp Bot

*Updated Thu Dec 03 02:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77996 | 68022 | 9974 (173) | 5 | $-21239.51 | -4.3% |
| **+10¢** | 58024 | 46356 | 11668 (220) | 6 | $-20019.99 | -5.5% |
| **+15¢** | 48597 | 36034 | 12563 (280) | 6 | $-18040.51 | -5.9% |
| **+20¢** | 43243 | 30024 | 13219 (350) | 6 | $-16365.65 | -6.0% |
| **+10¢ (15¢ stop)** | 94967 | 94738 | 229 (138) | 3 | $-35302.43 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 02:52 | +5 | XRP | UP | 0.67 | open |  |
| 12-03 02:51 | +5 | DOGE | UP | 0.61 | open |  |
| 12-03 02:50 | +10 stop | XRP | UP | 0.63 | open |  |
| 12-03 02:50 | +20 | XRP | UP | 0.63 | open |  |
| 12-03 02:50 | +5 | XRP | UP | 0.63 | 0.71 | 0.46 |
| 12-03 02:50 | +10 stop | DOGE | UP | 0.59 | open |  |
| 12-03 02:50 | +5 | DOGE | UP | 0.59 | 0.66 | 0.37 |
| 12-03 02:50 | +5 | ETH | UP | 0.68 | 0.77 | 0.61 |
| 12-03 02:50 | +10 stop | ETH | UP | 0.60 | 0.77 | 1.40 |
| 12-03 02:50 | +10 stop | BTC | UP | 0.65 | open |  |
| 12-03 02:49 | +5 | ETH | UP | 0.61 | 0.66 | 0.17 |
| 12-03 02:49 | +5 | SOL | DOWN | 0.63 | open |  |
| 12-03 02:49 | +10 stop | DOGE | UP | 0.55 | 0.68 | 0.96 |
| 12-03 02:49 | +5 | DOGE | UP | 0.55 | 0.68 | 0.96 |
| 12-03 02:48 | +5 | BNB | UP | 0.68 | 0.76 | 0.51 |
| 12-03 02:48 | +10 stop | ZEC | UP | 0.60 | 0.76 | 1.30 |
| 12-03 02:48 | +5 | XRP | DOWN | 0.44 | 0.54 | 0.64 |
| 12-03 02:47 | +10 stop | ZEC | UP | 0.56 | 0.69 | 0.97 |
| 12-03 02:47 | +10 stop | BNB | UP | 0.58 | 0.72 | 1.07 |
| 12-03 02:47 | +20 | BNB | UP | 0.58 | 0.79 | 1.80 |
| 12-03 02:47 | +15 | BNB | UP | 0.58 | 0.76 | 1.49 |
| 12-03 02:47 | +10 | BNB | UP | 0.58 | 0.72 | 1.07 |
| 12-03 02:47 | +5 | BNB | UP | 0.58 | 0.64 | 0.25 |
| 12-03 02:47 | +10 stop | NEAR | UP | 0.68 | 0.84 | 1.34 |
| 12-03 02:47 | +20 | NEAR | UP | 0.68 | 0.88 | 1.76 |
| 12-03 02:47 | +15 | NEAR | UP | 0.68 | 0.84 | 1.34 |
| 12-03 02:47 | +10 | NEAR | UP | 0.68 | 0.84 | 1.34 |
| 12-03 02:47 | +5 | NEAR | UP | 0.68 | 0.84 | 1.30 |
| 12-03 02:46 | +5 | XRP | DOWN | 0.51 | 0.59 | 0.45 |
| 12-03 02:46 | +5 | ETH | DOWN | 0.54 | 0.59 | 0.15 |
| 12-03 02:46 | +10 stop | BTC | DOWN | 0.57 | 0.42 | -1.86 |
| 12-03 02:46 | +20 | BTC | DOWN | 0.57 | open |  |
| 12-03 02:46 | +15 | BTC | DOWN | 0.57 | open |  |
| 12-03 02:46 | +10 | BTC | DOWN | 0.57 | open |  |
| 12-03 02:46 | +5 | BTC | DOWN | 0.57 | open |  |
| 12-03 02:46 | +10 stop | XRP | DOWN | 0.55 | 0.38 | -2.05 |
| 12-03 02:46 | +15 | XRP | DOWN | 0.55 | open |  |
| 12-03 02:46 | +10 | XRP | DOWN | 0.55 | open |  |
| 12-03 02:46 | +5 | XRP | DOWN | 0.54 | 0.62 | 0.45 |
| 12-03 02:46 | +10 stop | ZEC | DOWN | 0.56 | 0.41 | -1.85 |
