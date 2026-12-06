# Range-Scalp Bot

*Updated Sun Dec 06 05:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80241 | 69980 | 10261 (183) | 5 | $-21840.82 | -4.3% |
| **+10¢** | 59661 | 47645 | 12016 (229) | 5 | $-20719.08 | -5.5% |
| **+15¢** | 49993 | 37065 | 12928 (290) | 7 | $-18614.17 | -5.9% |
| **+20¢** | 44503 | 30899 | 13604 (364) | 7 | $-16864.50 | -6.0% |
| **+10¢ (15¢ stop)** | 97516 | 97274 | 242 (145) | 3 | $-36111.25 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 05:20 | +5 | ETH | DOWN | 0.54 | open |  |
| 12-06 05:20 | +10 stop | BNB | DOWN | 0.63 | open |  |
| 12-06 05:20 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-06 05:20 | +10 stop | BTC | UP | 0.55 | 0.40 | -1.85 |
| 12-06 05:19 | +5 | ETH | UP | 0.50 | 0.56 | 0.24 |
| 12-06 05:19 | +5 | BNB | DOWN | 0.59 | 0.65 | 0.27 |
| 12-06 05:19 | +10 stop | ZEC | DOWN | 0.60 | 0.73 | 0.99 |
| 12-06 05:18 | +5 | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 12-06 05:18 | +10 stop | XRP | DOWN | 0.56 | 0.66 | 0.66 |
| 12-06 05:18 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-06 05:18 | +15 | XRP | DOWN | 0.56 | open |  |
| 12-06 05:18 | +10 | XRP | DOWN | 0.56 | 0.66 | 0.66 |
| 12-06 05:18 | +5 | XRP | DOWN | 0.56 | 0.65 | 0.56 |
| 12-06 05:18 | +10 stop | DOGE | UP | 0.57 | open |  |
| 12-06 05:18 | +20 | DOGE | UP | 0.57 | open |  |
| 12-06 05:18 | +15 | DOGE | UP | 0.57 | open |  |
| 12-06 05:18 | +10 | DOGE | UP | 0.58 | open |  |
| 12-06 05:18 | +5 | DOGE | UP | 0.58 | open |  |
| 12-06 05:17 | +5 | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 12-06 05:17 | +10 stop | BNB | DOWN | 0.60 | 0.45 | -1.85 |
| 12-06 05:17 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-06 05:17 | +15 | BNB | DOWN | 0.60 | open |  |
| 12-06 05:17 | +10 | BNB | DOWN | 0.60 | open |  |
| 12-06 05:17 | +5 | BNB | DOWN | 0.60 | 0.66 | 0.27 |
| 12-06 05:16 | +10 stop | ETH | DOWN | 0.51 | open |  |
| 12-06 05:16 | +20 | ETH | DOWN | 0.51 | open |  |
| 12-06 05:16 | +15 | ETH | DOWN | 0.51 | open |  |
| 12-06 05:16 | +10 | ETH | DOWN | 0.51 | open |  |
| 12-06 05:16 | +5 | ETH | DOWN | 0.51 | 0.57 | 0.24 |
| 12-06 05:16 | +10 stop | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-06 05:16 | +20 | SOL | DOWN | 0.61 | open |  |
| 12-06 05:16 | +15 | SOL | DOWN | 0.61 | open |  |
| 12-06 05:16 | +10 | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-06 05:16 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.17 |
| 12-06 05:16 | +10 stop | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-06 05:16 | +20 | NEAR | DOWN | 0.59 | 0.80 | 1.81 |
| 12-06 05:16 | +15 | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-06 05:16 | +10 | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-06 05:16 | +5 | NEAR | DOWN | 0.59 | 0.66 | 0.37 |
| 12-06 05:16 | +10 stop | BTC | DOWN | 0.62 | 0.43 | -2.25 |
