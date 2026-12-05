# Range-Scalp Bot

*Updated Sat Dec 05 05:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79379 | 69240 | 10139 (182) | 1 | $-21512.08 | -4.3% |
| **+10¢** | 59019 | 47150 | 11869 (228) | 1 | $-20360.38 | -5.5% |
| **+15¢** | 49432 | 36655 | 12777 (289) | 1 | $-18328.63 | -5.9% |
| **+20¢** | 43996 | 30548 | 13448 (363) | 1 | $-16612.42 | -6.0% |
| **+10¢ (15¢ stop)** | 96481 | 96240 | 241 (144) | 0 | $-35723.38 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 05:01 | +10 stop | BTC | DOWN | 0.53 | 0.27 | -2.92 |
| 12-05 05:01 | +20 | BTC | DOWN | 0.53 | open |  |
| 12-05 05:01 | +15 | BTC | DOWN | 0.53 | open |  |
| 12-05 05:01 | +10 | BTC | DOWN | 0.53 | open |  |
| 12-05 05:01 | +5 | BTC | DOWN | 0.52 | open |  |
| 12-05 04:58 | +10 stop | ZEC | DOWN | 0.59 | 0.70 | 0.73 |
| 12-05 04:58 | +20 | ZEC | DOWN | 0.70 | 0.92 | 2.02 |
| 12-05 04:58 | +15 | ZEC | DOWN | 0.69 | 0.92 | 2.09 |
| 12-05 04:58 | +10 | ZEC | DOWN | 0.69 | 0.92 | 2.09 |
| 12-05 04:58 | +5 | ZEC | DOWN | 0.69 | 0.92 | 2.09 |
| 12-05 04:52 | +10 stop | DOGE | UP | 0.60 | 0.30 | -3.32 |
| 12-05 04:52 | +10 stop | ZEC | DOWN | 0.68 | 0.86 | 1.55 |
| 12-05 04:52 | +20 | ZEC | DOWN | 0.67 | 0.87 | 1.76 |
| 12-05 04:52 | +15 | ZEC | DOWN | 0.65 | 0.86 | 1.85 |
| 12-05 04:52 | +10 | ZEC | DOWN | 0.65 | 0.86 | 1.85 |
| 12-05 04:52 | +5 | ZEC | DOWN | 0.63 | 0.86 | 2.04 |
| 12-05 04:52 | +10 stop | NEAR | UP | 0.56 | 0.70 | 1.07 |
| 12-05 04:51 | +10 stop | HYPE | DOWN | 0.60 | 0.84 | 2.13 |
| 12-05 04:51 | +10 stop | BNB | UP | 0.64 | 0.78 | 1.10 |
| 12-05 04:50 | +5 | BNB | UP | 0.62 | 0.72 | 0.68 |
| 12-05 04:50 | +10 stop | DOGE | DOWN | 0.61 | 0.45 | -1.95 |
| 12-05 04:50 | +10 | DOGE | DOWN | 0.61 | 0.84 | 2.03 |
| 12-05 04:50 | +5 | DOGE | DOWN | 0.61 | 0.69 | 0.48 |
| 12-05 04:50 | +5 | NEAR | DOWN | 0.70 | yes | -7.15 |
| 12-05 04:48 | +5 | BNB | DOWN | 0.50 | 0.58 | 0.44 |
| 12-05 04:48 | +5 | ZEC | DOWN | 0.68 | 0.75 | 0.40 |
| 12-05 04:48 | +10 stop | NEAR | DOWN | 0.68 | 0.53 | -1.84 |
| 12-05 04:48 | +20 | NEAR | DOWN | 0.68 | yes | -6.96 |
| 12-05 04:48 | +15 | NEAR | DOWN | 0.68 | yes | -6.96 |
| 12-05 04:48 | +10 | NEAR | DOWN | 0.68 | yes | -6.96 |
| 12-05 04:48 | +5 | NEAR | DOWN | 0.68 | 0.73 | 0.20 |
| 12-05 04:48 | +5 | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-05 04:48 | +5 | ZEC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-05 04:47 | +5 | DOGE | DOWN | 0.56 | 0.61 | 0.15 |
| 12-05 04:47 | +10 stop | BNB | DOWN | 0.58 | 0.41 | -2.05 |
| 12-05 04:47 | +20 | BNB | DOWN | 0.59 | yes | -6.07 |
| 12-05 04:47 | +15 | BNB | DOWN | 0.59 | yes | -6.07 |
| 12-05 04:47 | +10 | BNB | DOWN | 0.59 | yes | -6.07 |
| 12-05 04:47 | +5 | BNB | DOWN | 0.58 | 0.63 | 0.15 |
| 12-05 04:46 | +5 | SOL | DOWN | 0.71 | 0.82 | 0.84 |
