# Range-Scalp Bot

*Updated Thu Dec 17 22:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88987 | 77608 | 11379 (229) | 6 | $-24018.71 | -4.3% |
| **+10¢** | 66017 | 52710 | 13307 (285) | 7 | $-22600.92 | -5.4% |
| **+15¢** | 55266 | 40947 | 14319 (362) | 7 | $-20315.73 | -5.9% |
| **+20¢** | 49181 | 34125 | 15056 (443) | 7 | $-18281.20 | -5.9% |
| **+10¢ (15¢ stop)** | 107704 | 107400 | 304 (185) | 7 | $-39177.81 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 22:33 | +10 stop | NEAR | UP | 0.65 | open |  |
| 12-17 22:33 | +5 | NEAR | UP | 0.66 | open |  |
| 12-17 22:33 | +10 stop | BTC | UP | 0.63 | open |  |
| 12-17 22:33 | +20 | BTC | UP | 0.63 | open |  |
| 12-17 22:33 | +15 | BTC | UP | 0.63 | open |  |
| 12-17 22:33 | +10 | BTC | UP | 0.62 | open |  |
| 12-17 22:33 | +5 | BTC | UP | 0.62 | open |  |
| 12-17 22:32 | +10 stop | DOGE | DOWN | 0.59 | open |  |
| 12-17 22:32 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-17 22:32 | +15 | DOGE | DOWN | 0.59 | open |  |
| 12-17 22:32 | +10 | DOGE | DOWN | 0.59 | open |  |
| 12-17 22:32 | +5 | DOGE | DOWN | 0.59 | open |  |
| 12-17 22:32 | +10 stop | XRP | UP | 0.61 | open |  |
| 12-17 22:32 | +20 | XRP | UP | 0.61 | open |  |
| 12-17 22:32 | +15 | XRP | UP | 0.61 | open |  |
| 12-17 22:32 | +10 | XRP | UP | 0.61 | open |  |
| 12-17 22:32 | +5 | XRP | UP | 0.61 | open |  |
| 12-17 22:32 | +10 stop | ETH | UP | 0.62 | open |  |
| 12-17 22:32 | +20 | ETH | UP | 0.62 | open |  |
| 12-17 22:32 | +15 | ETH | UP | 0.63 | open |  |
| 12-17 22:32 | +10 | ETH | UP | 0.63 | open |  |
| 12-17 22:32 | +5 | ETH | UP | 0.63 | open |  |
| 12-17 22:32 | +10 stop | HYPE | UP | 0.64 | open |  |
| 12-17 22:32 | +20 | HYPE | UP | 0.64 | open |  |
| 12-17 22:32 | +15 | HYPE | UP | 0.64 | open |  |
| 12-17 22:32 | +10 | HYPE | UP | 0.64 | open |  |
| 12-17 22:32 | +5 | HYPE | UP | 0.64 | open |  |
| 12-17 22:32 | +10 stop | ZEC | UP | 0.69 | open |  |
| 12-17 22:32 | +20 | ZEC | UP | 0.69 | open |  |
| 12-17 22:32 | +15 | ZEC | UP | 0.69 | open |  |
| 12-17 22:32 | +10 | ZEC | UP | 0.69 | open |  |
| 12-17 22:32 | +5 | ZEC | UP | 0.68 | 0.77 | 0.61 |
| 12-17 22:31 | +10 stop | NEAR | DOWN | 0.57 | 0.40 | -2.05 |
| 12-17 22:31 | +20 | NEAR | DOWN | 0.57 | open |  |
| 12-17 22:31 | +15 | NEAR | DOWN | 0.57 | open |  |
| 12-17 22:31 | +10 | NEAR | DOWN | 0.57 | open |  |
| 12-17 22:31 | +5 | NEAR | DOWN | 0.57 | 0.62 | 0.15 |
| 12-17 22:20 | +10 stop | ZEC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 22:20 | +10 stop | NEAR | UP | 0.63 | 0.29 | -3.72 |
| 12-17 22:20 | +10 stop | BTC | DOWN | 0.68 | 0.81 | 1.03 |
