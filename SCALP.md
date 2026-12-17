# Range-Scalp Bot

*Updated Thu Dec 17 18:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88723 | 77377 | 11346 (229) | 3 | $-23944.02 | -4.3% |
| **+10¢** | 65825 | 52561 | 13264 (285) | 3 | $-22507.48 | -5.4% |
| **+15¢** | 55101 | 40826 | 14275 (362) | 4 | $-20232.42 | -5.9% |
| **+20¢** | 49040 | 34028 | 15012 (443) | 4 | $-18220.18 | -5.9% |
| **+10¢ (15¢ stop)** | 107416 | 107112 | 304 (185) | 3 | $-39097.04 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 18:47 | +10 stop | BNB | UP | 0.68 | 0.79 | 0.82 |
| 12-17 18:47 | +10 | BNB | UP | 0.68 | 0.79 | 0.82 |
| 12-17 18:47 | +5 | BNB | UP | 0.68 | 0.73 | 0.20 |
| 12-17 18:47 | +5 | XRP | UP | 0.71 | 0.77 | 0.32 |
| 12-17 18:46 | +5 | NEAR | UP | 0.56 | open |  |
| 12-17 18:46 | +10 stop | ZEC | DOWN | 0.57 | open |  |
| 12-17 18:46 | +15 | ZEC | DOWN | 0.58 | open |  |
| 12-17 18:46 | +10 | ZEC | DOWN | 0.57 | open |  |
| 12-17 18:46 | +5 | ZEC | DOWN | 0.57 | open |  |
| 12-17 18:46 | +10 stop | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-17 18:46 | +20 | BTC | UP | 0.62 | 0.82 | 1.72 |
| 12-17 18:46 | +15 | BTC | UP | 0.62 | 0.80 | 1.51 |
| 12-17 18:46 | +10 | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-17 18:46 | +5 | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-17 18:46 | +10 stop | NEAR | UP | 0.53 | open |  |
| 12-17 18:46 | +20 | NEAR | UP | 0.53 | open |  |
| 12-17 18:46 | +15 | NEAR | UP | 0.53 | open |  |
| 12-17 18:46 | +10 | NEAR | UP | 0.53 | open |  |
| 12-17 18:46 | +5 | NEAR | UP | 0.53 | 0.58 | 0.17 |
| 12-17 18:46 | +10 stop | ZEC | UP | 0.39 | 0.57 | 1.45 |
| 12-17 18:46 | +20 | ZEC | UP | 0.39 | open |  |
| 12-17 18:46 | +15 | ZEC | UP | 0.39 | 0.57 | 1.45 |
| 12-17 18:46 | +10 | ZEC | UP | 0.39 | 0.57 | 1.45 |
| 12-17 18:46 | +5 | ZEC | UP | 0.39 | 0.57 | 1.45 |
| 12-17 18:46 | +10 stop | HYPE | UP | 0.51 | open |  |
| 12-17 18:46 | +20 | HYPE | UP | 0.51 | open |  |
| 12-17 18:46 | +15 | HYPE | UP | 0.51 | open |  |
| 12-17 18:46 | +10 | HYPE | UP | 0.51 | open |  |
| 12-17 18:46 | +5 | HYPE | UP | 0.51 | open |  |
| 12-17 18:46 | +10 stop | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-17 18:46 | +20 | BNB | UP | 0.59 | 0.79 | 1.71 |
| 12-17 18:46 | +15 | BNB | UP | 0.59 | 0.79 | 1.71 |
| 12-17 18:46 | +10 | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-17 18:46 | +5 | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-17 18:46 | +10 stop | ETH | UP | 0.56 | 0.71 | 1.17 |
| 12-17 18:46 | +20 | ETH | UP | 0.56 | 0.78 | 1.89 |
| 12-17 18:46 | +15 | ETH | UP | 0.56 | 0.71 | 1.17 |
| 12-17 18:46 | +10 | ETH | UP | 0.56 | 0.71 | 1.17 |
| 12-17 18:46 | +5 | ETH | UP | 0.56 | 0.64 | 0.45 |
| 12-17 18:46 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
