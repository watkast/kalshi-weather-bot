# Range-Scalp Bot

*Updated Thu Dec 31 22:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108762 | 94888 | 13874 (285) | 5 | $-29199.36 | -4.3% |
| **+10¢** | 80392 | 64124 | 16268 (356) | 5 | $-27861.71 | -5.5% |
| **+15¢** | 67219 | 49732 | 17487 (448) | 6 | $-25025.65 | -5.9% |
| **+20¢** | 59805 | 41421 | 18384 (551) | 7 | $-22456.41 | -6.0% |
| **+10¢ (15¢ stop)** | 130745 | 130355 | 390 (235) | 1 | $-46261.10 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 22:53 | +10 stop | DOGE | UP | 0.69 | open |  |
| 12-31 22:53 | +10 | DOGE | UP | 0.68 | open |  |
| 12-31 22:53 | +5 | DOGE | UP | 0.68 | open |  |
| 12-31 22:53 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-31 22:53 | +5 | ETH | DOWN | 0.62 | 0.67 | 0.17 |
| 12-31 22:52 | +10 stop | ZEC | UP | 0.43 | 0.58 | 1.14 |
| 12-31 22:52 | +10 stop | SOL | DOWN | 0.68 | 0.84 | 1.34 |
| 12-31 22:52 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-31 22:52 | +15 | SOL | DOWN | 0.67 | 0.84 | 1.40 |
| 12-31 22:52 | +10 | SOL | DOWN | 0.67 | 0.84 | 1.40 |
| 12-31 22:52 | +5 | SOL | DOWN | 0.67 | 0.75 | 0.46 |
| 12-31 22:51 | +10 stop | XRP | DOWN | 0.50 | 0.64 | 1.05 |
| 12-31 22:51 | +10 stop | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-31 22:51 | +20 | BTC | DOWN | 0.66 | open |  |
| 12-31 22:51 | +15 | BTC | DOWN | 0.66 | open |  |
| 12-31 22:51 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-31 22:51 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-31 22:51 | +10 stop | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 12-31 22:51 | +20 | DOGE | UP | 0.67 | open |  |
| 12-31 22:51 | +15 | DOGE | UP | 0.66 | open |  |
| 12-31 22:51 | +10 | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-31 22:51 | +5 | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-31 22:51 | +10 stop | NEAR | UP | 0.68 | 0.53 | -1.84 |
| 12-31 22:51 | +20 | NEAR | UP | 0.68 | open |  |
| 12-31 22:51 | +15 | NEAR | UP | 0.68 | open |  |
| 12-31 22:51 | +10 | NEAR | UP | 0.68 | open |  |
| 12-31 22:51 | +5 | NEAR | UP | 0.67 | open |  |
| 12-31 22:51 | +5 | BNB | UP | 0.57 | open |  |
| 12-31 22:50 | +10 stop | ETH | DOWN | 0.71 | 0.54 | -1.99 |
| 12-31 22:50 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-31 22:50 | +15 | ETH | DOWN | 0.70 | open |  |
| 12-31 22:50 | +10 | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-31 22:50 | +5 | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-31 22:48 | +5 | XRP | UP | 0.64 | open |  |
| 12-31 22:47 | +10 stop | XRP | UP | 0.61 | 0.45 | -1.95 |
| 12-31 22:47 | +20 | XRP | UP | 0.61 | open |  |
| 12-31 22:47 | +15 | XRP | UP | 0.61 | open |  |
| 12-31 22:47 | +10 | XRP | UP | 0.61 | open |  |
| 12-31 22:47 | +5 | XRP | UP | 0.62 | 0.69 | 0.38 |
| 12-31 22:47 | +10 stop | ZEC | UP | 0.64 | 0.45 | -2.23 |
