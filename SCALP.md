# Range-Scalp Bot

*Updated Thu Dec 31 07:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107966 | 94191 | 13775 (283) | 3 | $-29022.75 | -4.3% |
| **+10¢** | 79814 | 63665 | 16149 (352) | 3 | $-27687.35 | -5.5% |
| **+15¢** | 66742 | 49384 | 17358 (443) | 4 | $-24833.65 | -5.9% |
| **+20¢** | 59392 | 41136 | 18256 (545) | 5 | $-22337.97 | -6.0% |
| **+10¢ (15¢ stop)** | 129783 | 129395 | 388 (233) | 2 | $-45820.64 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 07:05 | +5 | BNB | UP | 0.59 | open |  |
| 12-31 07:05 | +10 stop | SOL | DOWN | 0.61 | open |  |
| 12-31 07:05 | +10 | SOL | DOWN | 0.61 | open |  |
| 12-31 07:05 | +5 | SOL | DOWN | 0.61 | open |  |
| 12-31 07:04 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-31 07:03 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-31 07:02 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-31 07:01 | +10 stop | ZEC | UP | 0.58 | 0.71 | 0.97 |
| 12-31 07:01 | +20 | ZEC | UP | 0.58 | 0.82 | 2.11 |
| 12-31 07:01 | +15 | ZEC | UP | 0.58 | 0.73 | 1.18 |
| 12-31 07:01 | +10 | ZEC | UP | 0.58 | 0.71 | 0.97 |
| 12-31 07:01 | +5 | ZEC | UP | 0.59 | 0.71 | 0.88 |
| 12-31 07:01 | +10 stop | BNB | DOWN | 0.70 | 0.40 | -3.32 |
| 12-31 07:01 | +20 | BNB | DOWN | 0.70 | open |  |
| 12-31 07:01 | +15 | BNB | DOWN | 0.70 | open |  |
| 12-31 07:01 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-31 07:01 | +5 | BNB | DOWN | 0.70 | 0.79 | 0.63 |
| 12-31 07:01 | +5 | ETH | DOWN | 0.61 | 0.68 | 0.37 |
| 12-31 07:01 | +10 stop | BTC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-31 07:01 | +20 | BTC | DOWN | 0.66 | open |  |
| 12-31 07:01 | +15 | BTC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-31 07:01 | +10 | BTC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-31 07:01 | +5 | BTC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-31 07:01 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-31 07:01 | +20 | DOGE | DOWN | 0.64 | open |  |
| 12-31 07:01 | +15 | DOGE | DOWN | 0.64 | open |  |
| 12-31 07:01 | +10 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-31 07:01 | +5 | DOGE | DOWN | 0.64 | 0.72 | 0.48 |
| 12-31 07:01 | +10 stop | ETH | DOWN | 0.60 | open |  |
| 12-31 07:01 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-31 07:01 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-31 07:01 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-31 07:01 | +5 | ETH | DOWN | 0.60 | 0.65 | 0.17 |
| 12-31 07:01 | +10 stop | NEAR | UP | 0.59 | 0.75 | 1.29 |
| 12-31 07:01 | +20 | NEAR | UP | 0.60 | 0.81 | 1.82 |
| 12-31 07:01 | +15 | NEAR | UP | 0.60 | 0.75 | 1.19 |
| 12-31 07:01 | +10 | NEAR | UP | 0.60 | 0.75 | 1.19 |
| 12-31 07:01 | +5 | NEAR | UP | 0.60 | 0.67 | 0.37 |
| 12-31 07:01 | +10 stop | SOL | DOWN | 0.64 | 0.77 | 1.00 |
| 12-31 07:01 | +20 | SOL | DOWN | 0.65 | open |  |
