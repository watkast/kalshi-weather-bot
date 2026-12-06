# Range-Scalp Bot

*Updated Sun Dec 06 08:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80495 | 70203 | 10292 (183) | 6 | $-21893.25 | -4.3% |
| **+10¢** | 59849 | 47796 | 12053 (229) | 7 | $-20768.04 | -5.5% |
| **+15¢** | 50148 | 37177 | 12971 (290) | 8 | $-18702.97 | -5.9% |
| **+20¢** | 44638 | 30991 | 13647 (365) | 7 | $-16923.28 | -6.0% |
| **+10¢ (15¢ stop)** | 97813 | 97571 | 242 (145) | 3 | $-36151.17 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 08:33 | +10 stop | ETH | UP | 0.66 | 0.78 | 0.91 |
| 12-06 08:33 | +15 | ETH | UP | 0.66 | open |  |
| 12-06 08:33 | +10 | ETH | UP | 0.66 | 0.78 | 0.91 |
| 12-06 08:33 | +5 | ETH | UP | 0.66 | 0.72 | 0.29 |
| 12-06 08:33 | +10 stop | BTC | UP | 0.69 | open |  |
| 12-06 08:33 | +10 stop | HYPE | UP | 0.69 | 0.80 | 0.83 |
| 12-06 08:33 | +10 stop | XRP | UP | 0.60 | open |  |
| 12-06 08:32 | +10 stop | SOL | UP | 0.70 | open |  |
| 12-06 08:32 | +10 stop | NEAR | UP | 0.69 | 0.82 | 1.04 |
| 12-06 08:32 | +5 | NEAR | UP | 0.65 | 0.82 | 1.43 |
| 12-06 08:31 | +10 stop | DOGE | UP | 0.59 | 0.72 | 0.98 |
| 12-06 08:31 | +20 | DOGE | UP | 0.59 | 0.79 | 1.71 |
| 12-06 08:31 | +15 | DOGE | UP | 0.59 | 0.74 | 1.19 |
| 12-06 08:31 | +10 | DOGE | UP | 0.59 | 0.72 | 0.98 |
| 12-06 08:31 | +5 | DOGE | UP | 0.59 | 0.67 | 0.47 |
| 12-06 08:31 | +10 stop | ETH | UP | 0.56 | 0.68 | 0.86 |
| 12-06 08:31 | +20 | ETH | UP | 0.56 | 0.78 | 1.89 |
| 12-06 08:31 | +15 | ETH | UP | 0.56 | 0.73 | 1.38 |
| 12-06 08:31 | +10 | ETH | UP | 0.56 | 0.68 | 0.86 |
| 12-06 08:31 | +5 | ETH | UP | 0.56 | 0.61 | 0.15 |
| 12-06 08:31 | +10 stop | ZEC | DOWN | 0.61 | 0.45 | -1.95 |
| 12-06 08:31 | +20 | ZEC | DOWN | 0.61 | open |  |
| 12-06 08:31 | +15 | ZEC | DOWN | 0.61 | open |  |
| 12-06 08:31 | +10 | ZEC | DOWN | 0.61 | open |  |
| 12-06 08:31 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-06 08:31 | +10 stop | NEAR | DOWN | 0.50 | 0.32 | -2.14 |
| 12-06 08:31 | +20 | NEAR | DOWN | 0.50 | open |  |
| 12-06 08:31 | +15 | NEAR | DOWN | 0.50 | open |  |
| 12-06 08:31 | +10 | NEAR | DOWN | 0.50 | open |  |
| 12-06 08:31 | +5 | NEAR | DOWN | 0.50 | 0.56 | 0.24 |
| 12-06 08:31 | +10 stop | BTC | DOWN | 0.53 | 0.36 | -2.05 |
| 12-06 08:31 | +20 | BTC | DOWN | 0.53 | open |  |
| 12-06 08:31 | +15 | BTC | DOWN | 0.53 | open |  |
| 12-06 08:31 | +10 | BTC | DOWN | 0.53 | open |  |
| 12-06 08:31 | +5 | BTC | DOWN | 0.53 | open |  |
| 12-06 08:31 | +10 stop | BNB | DOWN | 0.58 | 0.26 | -3.52 |
| 12-06 08:31 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-06 08:31 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-06 08:31 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-06 08:31 | +5 | BNB | DOWN | 0.58 | open |  |
