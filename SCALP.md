# Range-Scalp Bot

*Updated Thu Dec 31 12:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108156 | 94361 | 13795 (284) | 1 | $-29043.46 | -4.3% |
| **+10¢** | 79955 | 63784 | 16171 (354) | 1 | $-27669.20 | -5.5% |
| **+15¢** | 66859 | 49475 | 17384 (446) | 2 | $-24821.73 | -5.9% |
| **+20¢** | 59490 | 41206 | 18284 (548) | 5 | $-22325.13 | -6.0% |
| **+10¢ (15¢ stop)** | 130008 | 129618 | 390 (235) | 0 | $-45902.89 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 12:30 | +10 stop | BTC | UP | 0.62 | 0.80 | 1.51 |
| 12-31 12:30 | +20 | BTC | UP | 0.62 | open |  |
| 12-31 12:30 | +15 | BTC | UP | 0.62 | 0.80 | 1.51 |
| 12-31 12:30 | +10 | BTC | UP | 0.62 | 0.80 | 1.51 |
| 12-31 12:30 | +5 | BTC | UP | 0.62 | 0.80 | 1.51 |
| 12-31 12:30 | +10 stop | DOGE | UP | 0.57 | 0.74 | 1.38 |
| 12-31 12:30 | +20 | DOGE | UP | 0.57 | open |  |
| 12-31 12:30 | +15 | DOGE | UP | 0.57 | 0.74 | 1.38 |
| 12-31 12:30 | +10 | DOGE | UP | 0.57 | 0.74 | 1.38 |
| 12-31 12:30 | +5 | DOGE | UP | 0.58 | 0.74 | 1.28 |
| 12-31 12:30 | +10 stop | XRP | UP | 0.58 | 0.77 | 1.59 |
| 12-31 12:30 | +20 | XRP | UP | 0.58 | open |  |
| 12-31 12:30 | +15 | XRP | UP | 0.58 | 0.77 | 1.59 |
| 12-31 12:30 | +10 | XRP | UP | 0.58 | 0.77 | 1.59 |
| 12-31 12:30 | +5 | XRP | UP | 0.58 | 0.77 | 1.59 |
| 12-31 12:30 | +10 stop | BNB | DOWN | 0.52 | 0.27 | -2.82 |
| 12-31 12:30 | +20 | BNB | DOWN | 0.52 | open |  |
| 12-31 12:30 | +15 | BNB | DOWN | 0.52 | open |  |
| 12-31 12:30 | +10 | BNB | DOWN | 0.52 | open |  |
| 12-31 12:30 | +5 | BNB | DOWN | 0.52 | open |  |
| 12-31 12:30 | +10 stop | ZEC | UP | 0.61 | 0.74 | 0.99 |
| 12-31 12:30 | +20 | ZEC | UP | 0.61 | open |  |
| 12-31 12:30 | +15 | ZEC | UP | 0.61 | open |  |
| 12-31 12:30 | +10 | ZEC | UP | 0.60 | 0.74 | 1.09 |
| 12-31 12:30 | +5 | ZEC | UP | 0.60 | 0.74 | 1.09 |
| 12-31 12:27 | +10 stop | SOL | UP | 0.63 | 0.99 | 3.39 |
| 12-31 12:27 | +20 | SOL | UP | 0.62 | 0.99 | 3.49 |
| 12-31 12:27 | +15 | SOL | UP | 0.64 | 0.99 | 3.29 |
| 12-31 12:27 | +10 | SOL | UP | 0.64 | 0.99 | 3.29 |
| 12-31 12:27 | +5 | SOL | UP | 0.64 | 0.70 | 0.28 |
| 12-31 12:18 | +10 stop | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-31 12:17 | +10 stop | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-31 12:17 | +20 | ZEC | DOWN | 0.69 | 0.91 | 1.95 |
| 12-31 12:17 | +15 | ZEC | DOWN | 0.69 | 0.91 | 1.95 |
| 12-31 12:17 | +10 | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-31 12:17 | +5 | ZEC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-31 12:16 | +10 stop | BNB | UP | 0.61 | 0.38 | -2.64 |
| 12-31 12:16 | +20 | BNB | UP | 0.61 | no | -6.27 |
| 12-31 12:16 | +15 | BNB | UP | 0.61 | no | -6.27 |
| 12-31 12:16 | +10 | BNB | UP | 0.61 | no | -6.27 |
