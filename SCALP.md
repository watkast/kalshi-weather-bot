# Range-Scalp Bot

*Updated Fri Dec 18 23:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90624 | 79054 | 11570 (233) | 2 | $-24342.51 | -4.3% |
| **+10¢** | 67198 | 53662 | 13536 (290) | 3 | $-22915.42 | -5.4% |
| **+15¢** | 56264 | 41700 | 14564 (369) | 5 | $-20553.31 | -5.8% |
| **+20¢** | 50061 | 34751 | 15310 (452) | 5 | $-18442.33 | -5.9% |
| **+10¢ (15¢ stop)** | 109610 | 109303 | 307 (187) | 3 | $-39772.92 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 23:06 | +5 | XRP | DOWN | 0.71 | open |  |
| 12-18 23:05 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-18 23:05 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-18 23:05 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-18 23:04 | +10 stop | XRP | DOWN | 0.66 | open |  |
| 12-18 23:04 | +10 | XRP | DOWN | 0.66 | open |  |
| 12-18 23:04 | +5 | XRP | DOWN | 0.66 | 0.72 | 0.29 |
| 12-18 23:04 | +10 stop | ETH | DOWN | 0.60 | 0.72 | 0.88 |
| 12-18 23:04 | +10 | ETH | DOWN | 0.60 | 0.72 | 0.88 |
| 12-18 23:04 | +5 | ETH | DOWN | 0.60 | 0.66 | 0.27 |
| 12-18 23:04 | +5 | BTC | DOWN | 0.58 | 0.65 | 0.36 |
| 12-18 23:03 | +10 stop | BTC | DOWN | 0.56 | open |  |
| 12-18 23:03 | +20 | BTC | DOWN | 0.56 | open |  |
| 12-18 23:03 | +15 | BTC | DOWN | 0.56 | open |  |
| 12-18 23:03 | +10 | BTC | DOWN | 0.56 | open |  |
| 12-18 23:03 | +5 | BTC | DOWN | 0.56 | 0.63 | 0.35 |
| 12-18 23:03 | +5 | ETH | DOWN | 0.59 | 0.66 | 0.37 |
| 12-18 23:03 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-18 23:03 | +20 | NEAR | DOWN | 0.67 | open |  |
| 12-18 23:03 | +15 | NEAR | DOWN | 0.67 | 0.82 | 1.23 |
| 12-18 23:03 | +10 | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-18 23:03 | +5 | NEAR | DOWN | 0.67 | 0.76 | 0.61 |
| 12-18 23:03 | +10 stop | ZEC | DOWN | 0.69 | open |  |
| 12-18 23:03 | +20 | ZEC | DOWN | 0.69 | open |  |
| 12-18 23:03 | +15 | ZEC | DOWN | 0.69 | open |  |
| 12-18 23:03 | +10 | ZEC | DOWN | 0.69 | open |  |
| 12-18 23:03 | +5 | ZEC | DOWN | 0.69 | 0.75 | 0.31 |
| 12-18 23:03 | +10 stop | BNB | DOWN | 0.66 | 0.77 | 0.82 |
| 12-18 23:03 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-18 23:03 | +15 | BNB | DOWN | 0.64 | open |  |
| 12-18 23:03 | +10 | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-18 23:03 | +5 | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-18 23:02 | +10 stop | ETH | DOWN | 0.52 | 0.66 | 1.06 |
| 12-18 23:02 | +20 | ETH | DOWN | 0.52 | 0.72 | 1.67 |
| 12-18 23:02 | +15 | ETH | DOWN | 0.52 | 0.68 | 1.26 |
| 12-18 23:02 | +10 | ETH | DOWN | 0.52 | 0.66 | 1.06 |
| 12-18 23:02 | +5 | ETH | DOWN | 0.52 | 0.57 | 0.14 |
| 12-18 23:02 | +10 stop | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-18 23:02 | +20 | XRP | DOWN | 0.64 | open |  |
| 12-18 23:02 | +15 | XRP | DOWN | 0.64 | open |  |
