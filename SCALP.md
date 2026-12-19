# Range-Scalp Bot

*Updated Sat Dec 19 13:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91589 | 79895 | 11694 (236) | 0 | $-24609.72 | -4.3% |
| **+10¢** | 67908 | 54230 | 13678 (293) | 2 | $-23159.78 | -5.4% |
| **+15¢** | 56850 | 42128 | 14722 (374) | 1 | $-20801.56 | -5.8% |
| **+20¢** | 50582 | 35110 | 15472 (458) | 1 | $-18634.00 | -5.9% |
| **+10¢ (15¢ stop)** | 110744 | 110431 | 313 (189) | 0 | $-40165.14 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 13:11 | +5 | ETH | UP | 0.61 | 0.69 | 0.48 |
| 12-19 13:10 | +10 | ETH | DOWN | 0.50 | open |  |
| 12-19 13:10 | +10 stop | ETH | DOWN | 0.58 | 0.30 | -3.13 |
| 12-19 13:10 | +5 | ETH | DOWN | 0.58 | 0.66 | 0.46 |
| 12-19 13:07 | +10 stop | ZEC | DOWN | 0.69 | 0.85 | 1.35 |
| 12-19 13:07 | +15 | ZEC | DOWN | 0.69 | 0.85 | 1.35 |
| 12-19 13:07 | +5 | ZEC | DOWN | 0.69 | 0.76 | 0.41 |
| 12-19 13:06 | +10 stop | ETH | UP | 0.59 | 0.35 | -2.73 |
| 12-19 13:05 | +10 stop | NEAR | DOWN | 0.66 | 0.50 | -1.94 |
| 12-19 13:05 | +10 | NEAR | DOWN | 0.66 | 0.81 | 1.23 |
| 12-19 13:05 | +5 | NEAR | DOWN | 0.65 | 0.74 | 0.60 |
| 12-19 13:05 | +10 stop | ZEC | DOWN | 0.65 | 0.39 | -2.93 |
| 12-19 13:05 | +5 | ZEC | DOWN | 0.65 | 0.72 | 0.39 |
| 12-19 13:04 | +10 stop | ZEC | UP | 0.41 | 0.68 | 2.37 |
| 12-19 13:04 | +10 | ZEC | UP | 0.62 | open |  |
| 12-19 13:04 | +5 | ZEC | UP | 0.62 | 0.68 | 0.27 |
| 12-19 13:03 | +10 stop | NEAR | DOWN | 0.58 | 0.69 | 0.77 |
| 12-19 13:03 | +20 | NEAR | DOWN | 0.58 | 0.81 | 2.01 |
| 12-19 13:03 | +15 | NEAR | DOWN | 0.58 | 0.74 | 1.28 |
| 12-19 13:03 | +10 | NEAR | DOWN | 0.58 | 0.69 | 0.77 |
| 12-19 13:03 | +5 | NEAR | DOWN | 0.58 | 0.67 | 0.56 |
| 12-19 13:03 | +10 stop | XRP | UP | 0.71 | 0.82 | 0.84 |
| 12-19 13:03 | +20 | XRP | UP | 0.71 | 0.94 | 2.05 |
| 12-19 13:03 | +15 | XRP | UP | 0.71 | 0.87 | 1.37 |
| 12-19 13:03 | +10 | XRP | UP | 0.71 | 0.82 | 0.84 |
| 12-19 13:03 | +5 | XRP | UP | 0.71 | 0.76 | 0.22 |
| 12-19 13:03 | +5 | BNB | UP | 0.61 | 0.69 | 0.48 |
| 12-19 13:02 | +10 stop | ETH | DOWN | 0.56 | 0.40 | -1.95 |
| 12-19 13:02 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-19 13:02 | +15 | ETH | DOWN | 0.56 | open |  |
| 12-19 13:02 | +10 | ETH | DOWN | 0.56 | 0.66 | 0.66 |
| 12-19 13:02 | +5 | ETH | DOWN | 0.56 | 0.64 | 0.45 |
| 12-19 13:02 | +10 stop | BNB | UP | 0.53 | 0.63 | 0.67 |
| 12-19 13:02 | +20 | BNB | UP | 0.53 | 0.74 | 1.80 |
| 12-19 13:02 | +15 | BNB | UP | 0.53 | 0.69 | 1.29 |
| 12-19 13:02 | +10 | BNB | UP | 0.53 | 0.63 | 0.67 |
| 12-19 13:02 | +5 | BNB | UP | 0.53 | 0.58 | 0.16 |
| 12-19 13:02 | +10 stop | SOL | UP | 0.62 | 0.73 | 0.81 |
| 12-19 13:02 | +20 | SOL | UP | 0.62 | 0.84 | 1.95 |
| 12-19 13:02 | +15 | SOL | UP | 0.62 | 0.81 | 1.64 |
