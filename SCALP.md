# Range-Scalp Bot

*Updated Thu Dec 17 22:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88982 | 77605 | 11377 (229) | 3 | $-24009.14 | -4.3% |
| **+10¢** | 66013 | 52709 | 13304 (285) | 4 | $-22583.34 | -5.4% |
| **+15¢** | 55262 | 40947 | 14315 (362) | 4 | $-20290.06 | -5.9% |
| **+20¢** | 49177 | 34124 | 15053 (443) | 4 | $-18264.99 | -5.9% |
| **+10¢ (15¢ stop)** | 107703 | 107399 | 304 (185) | 0 | $-39175.76 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 22:20 | +10 stop | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 22:20 | +10 stop | NEAR | UP | 0.63 | 0.29 | -3.72 |
| 12-17 22:20 | +10 stop | BTC | DOWN | 0.68 | 0.81 | 1.03 |
| 12-17 22:20 | +5 | NEAR | UP | 0.60 | open |  |
| 12-17 22:19 | +5 | NEAR | UP | 0.60 | 0.69 | 0.58 |
| 12-17 22:19 | +5 | ZEC | UP | 0.61 | open |  |
| 12-17 22:19 | +5 | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-17 22:18 | +10 stop | BTC | UP | 0.58 | 0.35 | -2.64 |
| 12-17 22:18 | +20 | BTC | UP | 0.58 | open |  |
| 12-17 22:18 | +15 | BTC | UP | 0.58 | open |  |
| 12-17 22:18 | +10 | BTC | UP | 0.58 | open |  |
| 12-17 22:18 | +5 | BTC | UP | 0.58 | open |  |
| 12-17 22:18 | +10 stop | BNB | DOWN | 0.66 | 0.83 | 1.44 |
| 12-17 22:18 | +10 | BNB | DOWN | 0.66 | 0.83 | 1.44 |
| 12-17 22:18 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-17 22:18 | +10 stop | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-17 22:18 | +15 | HYPE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-17 22:18 | +10 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-17 22:18 | +5 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-17 22:18 | +10 stop | NEAR | UP | 0.71 | 0.56 | -1.83 |
| 12-17 22:18 | +15 | NEAR | UP | 0.71 | open |  |
| 12-17 22:18 | +10 | NEAR | UP | 0.71 | open |  |
| 12-17 22:18 | +10 stop | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-17 22:18 | +20 | SOL | DOWN | 0.70 | 0.94 | 2.26 |
| 12-17 22:18 | +15 | SOL | DOWN | 0.70 | 0.89 | 1.68 |
| 12-17 22:18 | +10 | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-17 22:18 | +5 | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-17 22:18 | +10 stop | ETH | UP | 0.50 | 0.30 | -2.33 |
| 12-17 22:17 | +5 | XRP | UP | 0.54 | 0.64 | 0.65 |
| 12-17 22:17 | +5 | NEAR | UP | 0.69 | 0.74 | 0.21 |
| 12-17 22:16 | +10 stop | XRP | UP | 0.55 | 0.32 | -2.64 |
| 12-17 22:16 | +20 | XRP | UP | 0.55 | open |  |
| 12-17 22:16 | +15 | XRP | UP | 0.55 | open |  |
| 12-17 22:16 | +10 | XRP | UP | 0.55 | open |  |
| 12-17 22:16 | +5 | XRP | UP | 0.55 | 0.60 | 0.15 |
| 12-17 22:16 | +10 stop | DOGE | DOWN | 0.55 | 0.67 | 0.86 |
| 12-17 22:16 | +20 | DOGE | DOWN | 0.55 | 0.75 | 1.68 |
| 12-17 22:16 | +15 | DOGE | DOWN | 0.57 | 0.75 | 1.48 |
| 12-17 22:16 | +10 | DOGE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-17 22:16 | +5 | DOGE | DOWN | 0.57 | 0.67 | 0.66 |
