# Range-Scalp Bot

*Updated Fri Dec 18 17:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90214 | 78701 | 11513 (233) | 6 | $-24185.60 | -4.3% |
| **+10¢** | 66910 | 53449 | 13461 (289) | 7 | $-22700.63 | -5.4% |
| **+15¢** | 56020 | 41539 | 14481 (366) | 7 | $-20328.86 | -5.8% |
| **+20¢** | 49845 | 34618 | 15227 (449) | 7 | $-18237.22 | -5.8% |
| **+10¢ (15¢ stop)** | 109136 | 108829 | 307 (187) | 0 | $-39554.42 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 17:09 | +10 stop | NEAR | UP | 0.59 | 0.80 | 1.82 |
| 12-18 17:09 | +20 | NEAR | UP | 0.59 | 0.80 | 1.82 |
| 12-18 17:09 | +15 | NEAR | UP | 0.59 | 0.80 | 1.81 |
| 12-18 17:09 | +10 | NEAR | UP | 0.59 | 0.80 | 1.81 |
| 12-18 17:09 | +5 | NEAR | UP | 0.59 | 0.65 | 0.27 |
| 12-18 17:08 | +10 stop | XRP | DOWN | 0.63 | 0.75 | 0.87 |
| 12-18 17:08 | +10 stop | DOGE | DOWN | 0.57 | 0.79 | 1.90 |
| 12-18 17:08 | +10 stop | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-18 17:07 | +10 stop | ZEC | UP | 0.53 | 0.26 | -3.02 |
| 12-18 17:07 | +10 | ZEC | UP | 0.53 | open |  |
| 12-18 17:07 | +5 | ZEC | UP | 0.53 | open |  |
| 12-18 17:07 | +10 stop | XRP | UP | 0.58 | 0.35 | -2.64 |
| 12-18 17:07 | +10 | XRP | UP | 0.58 | open |  |
| 12-18 17:07 | +5 | XRP | UP | 0.58 | open |  |
| 12-18 17:06 | +10 stop | BNB | UP | 0.58 | 0.41 | -2.05 |
| 12-18 17:06 | +20 | BNB | UP | 0.58 | open |  |
| 12-18 17:06 | +15 | BNB | UP | 0.58 | open |  |
| 12-18 17:06 | +5 | BNB | UP | 0.58 | 0.63 | 0.15 |
| 12-18 17:06 | +10 stop | SOL | UP | 0.59 | 0.40 | -2.24 |
| 12-18 17:06 | +5 | SOL | UP | 0.59 | open |  |
| 12-18 17:06 | +10 stop | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-18 17:06 | +10 stop | XRP | UP | 0.62 | 0.74 | 0.89 |
| 12-18 17:06 | +15 | XRP | UP | 0.62 | open |  |
| 12-18 17:06 | +10 | XRP | UP | 0.61 | 0.74 | 0.99 |
| 12-18 17:06 | +5 | XRP | UP | 0.61 | 0.70 | 0.58 |
| 12-18 17:05 | +10 stop | ZEC | UP | 0.57 | 0.70 | 0.97 |
| 12-18 17:05 | +15 | ZEC | UP | 0.58 | open |  |
| 12-18 17:05 | +10 | ZEC | UP | 0.57 | 0.70 | 0.97 |
| 12-18 17:05 | +5 | ZEC | UP | 0.58 | 0.70 | 0.87 |
| 12-18 17:05 | +10 | DOGE | UP | 0.67 | open |  |
| 12-18 17:05 | +5 | DOGE | UP | 0.67 | open |  |
| 12-18 17:05 | +10 stop | ETH | UP | 0.51 | 0.34 | -2.04 |
| 12-18 17:05 | +10 | ETH | UP | 0.51 | open |  |
| 12-18 17:04 | +20 | BTC | UP | 0.65 | open |  |
| 12-18 17:04 | +15 | BTC | UP | 0.65 | open |  |
| 12-18 17:04 | +5 | BTC | UP | 0.65 | open |  |
| 12-18 17:04 | +10 stop | HYPE | UP | 0.55 | 0.65 | 0.67 |
| 12-18 17:03 | +10 stop | BNB | UP | 0.66 | 0.48 | -2.13 |
| 12-18 17:03 | +10 | BNB | UP | 0.66 | open |  |
| 12-18 17:03 | +5 | BNB | UP | 0.66 | 0.72 | 0.30 |
