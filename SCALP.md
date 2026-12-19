# Range-Scalp Bot

*Updated Sat Dec 19 18:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91970 | 80222 | 11748 (236) | 4 | $-24756.44 | -4.3% |
| **+10¢** | 68185 | 54443 | 13742 (293) | 7 | $-23335.86 | -5.4% |
| **+15¢** | 57079 | 42288 | 14791 (374) | 7 | $-20976.08 | -5.9% |
| **+20¢** | 50785 | 35233 | 15552 (458) | 7 | $-18877.91 | -5.9% |
| **+10¢ (15¢ stop)** | 111205 | 110892 | 313 (189) | 6 | $-40320.34 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 18:21 | +5 | BNB | DOWN | 0.57 | 0.62 | 0.15 |
| 12-19 18:21 | +5 | BTC | DOWN | 0.53 | 0.58 | 0.14 |
| 12-19 18:20 | +10 | BNB | DOWN | 0.56 | open |  |
| 12-19 18:20 | +5 | BNB | DOWN | 0.56 | 0.65 | 0.56 |
| 12-19 18:20 | +10 stop | BTC | DOWN | 0.50 | open |  |
| 12-19 18:19 | +10 stop | BNB | DOWN | 0.66 | open |  |
| 12-19 18:19 | +10 stop | XRP | UP | 0.67 | open |  |
| 12-19 18:19 | +5 | XRP | UP | 0.67 | 0.75 | 0.50 |
| 12-19 18:19 | +10 stop | NEAR | DOWN | 0.56 | open |  |
| 12-19 18:17 | +10 stop | ETH | UP | 0.66 | open |  |
| 12-19 18:17 | +10 stop | BNB | UP | 0.57 | 0.42 | -1.86 |
| 12-19 18:17 | +10 stop | BTC | UP | 0.61 | 0.45 | -1.95 |
| 12-19 18:17 | +10 stop | DOGE | UP | 0.65 | open |  |
| 12-19 18:17 | +10 stop | SOL | UP | 0.66 | 0.50 | -1.94 |
| 12-19 18:17 | +10 stop | ZEC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-19 18:17 | +10 stop | NEAR | UP | 0.65 | 0.50 | -1.84 |
| 12-19 18:17 | +20 | NEAR | UP | 0.65 | open |  |
| 12-19 18:17 | +15 | NEAR | UP | 0.64 | open |  |
| 12-19 18:17 | +10 | NEAR | UP | 0.64 | open |  |
| 12-19 18:17 | +5 | NEAR | UP | 0.64 | open |  |
| 12-19 18:16 | +10 stop | HYPE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-19 18:16 | +20 | HYPE | DOWN | 0.64 | 0.88 | 2.15 |
| 12-19 18:16 | +15 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-19 18:16 | +10 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-19 18:16 | +5 | HYPE | DOWN | 0.64 | 0.70 | 0.28 |
| 12-19 18:16 | +5 | ZEC | DOWN | 0.67 | 0.74 | 0.40 |
| 12-19 18:16 | +10 stop | XRP | DOWN | 0.47 | 0.28 | -2.23 |
| 12-19 18:16 | +20 | XRP | DOWN | 0.47 | open |  |
| 12-19 18:16 | +15 | XRP | DOWN | 0.47 | open |  |
| 12-19 18:16 | +10 | XRP | DOWN | 0.47 | open |  |
| 12-19 18:16 | +5 | XRP | DOWN | 0.47 | 0.56 | 0.54 |
| 12-19 18:16 | +10 stop | DOGE | DOWN | 0.54 | 0.39 | -1.85 |
| 12-19 18:16 | +20 | DOGE | DOWN | 0.54 | open |  |
| 12-19 18:16 | +15 | DOGE | DOWN | 0.54 | open |  |
| 12-19 18:16 | +10 | DOGE | DOWN | 0.54 | open |  |
| 12-19 18:16 | +5 | DOGE | DOWN | 0.54 | open |  |
| 12-19 18:16 | +10 stop | ETH | DOWN | 0.53 | 0.33 | -2.34 |
| 12-19 18:16 | +20 | ETH | DOWN | 0.53 | open |  |
| 12-19 18:16 | +15 | ETH | DOWN | 0.53 | open |  |
| 12-19 18:16 | +10 | ETH | DOWN | 0.53 | open |  |
