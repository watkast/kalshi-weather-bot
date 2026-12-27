# Range-Scalp Bot

*Updated Sun Dec 27 04:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102611 | 89547 | 13064 (269) | 0 | $-27347.05 | -4.2% |
| **+10¢** | 75861 | 60544 | 15317 (328) | 1 | $-26132.28 | -5.5% |
| **+15¢** | 63449 | 46993 | 16456 (411) | 4 | $-23352.92 | -5.9% |
| **+20¢** | 56447 | 39125 | 17322 (510) | 5 | $-21066.46 | -6.0% |
| **+10¢ (15¢ stop)** | 123490 | 123124 | 366 (219) | 1 | $-43917.33 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 04:47 | +5 | BTC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-27 04:46 | +10 stop | ZEC | DOWN | 0.67 | open |  |
| 12-27 04:46 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-27 04:46 | +15 | ZEC | DOWN | 0.67 | open |  |
| 12-27 04:46 | +10 | ZEC | DOWN | 0.67 | open |  |
| 12-27 04:46 | +5 | ZEC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-27 04:46 | +10 stop | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-27 04:46 | +20 | BTC | DOWN | 0.64 | open |  |
| 12-27 04:46 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-27 04:46 | +10 | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-27 04:46 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 04:46 | +10 stop | DOGE | DOWN | 0.70 | 0.84 | 1.15 |
| 12-27 04:46 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-27 04:46 | +15 | DOGE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-27 04:46 | +10 | DOGE | DOWN | 0.70 | 0.84 | 1.15 |
| 12-27 04:46 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-27 04:46 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-27 04:46 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-27 04:46 | +15 | ETH | DOWN | 0.64 | open |  |
| 12-27 04:46 | +10 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-27 04:46 | +5 | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-27 04:46 | +10 stop | SOL | DOWN | 0.68 | 0.81 | 1.03 |
| 12-27 04:46 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-27 04:46 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-27 04:46 | +10 | SOL | DOWN | 0.68 | 0.81 | 1.03 |
| 12-27 04:46 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-27 04:40 | +10 stop | BNB | DOWN | 0.62 | 0.31 | -3.42 |
| 12-27 04:40 | +20 | BNB | DOWN | 0.62 | yes | -6.37 |
| 12-27 04:40 | +15 | BNB | DOWN | 0.62 | yes | -6.37 |
| 12-27 04:40 | +10 | BNB | DOWN | 0.62 | yes | -6.37 |
| 12-27 04:40 | +5 | BNB | DOWN | 0.62 | 0.69 | 0.38 |
| 12-27 04:40 | +10 stop | BTC | DOWN | 0.54 | 0.26 | -3.12 |
| 12-27 04:40 | +20 | BTC | DOWN | 0.54 | 0.88 | 3.14 |
| 12-27 04:40 | +15 | BTC | DOWN | 0.54 | 0.88 | 3.14 |
| 12-27 04:40 | +10 | BTC | DOWN | 0.54 | 0.88 | 3.14 |
| 12-27 04:40 | +5 | BTC | DOWN | 0.54 | 0.61 | 0.35 |
| 12-27 04:40 | +10 stop | NEAR | DOWN | 0.57 | 0.40 | -2.05 |
| 12-27 04:40 | +20 | NEAR | DOWN | 0.57 | yes | -5.88 |
| 12-27 04:40 | +15 | NEAR | DOWN | 0.57 | yes | -5.88 |
| 12-27 04:40 | +10 | NEAR | DOWN | 0.57 | yes | -5.88 |
