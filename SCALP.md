# Range-Scalp Bot

*Updated Fri Dec 04 00:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78293 | 68284 | 10009 (176) | 0 | $-21281.59 | -4.3% |
| **+10¢** | 58236 | 46530 | 11706 (223) | 0 | $-20044.55 | -5.5% |
| **+15¢** | 48781 | 36175 | 12606 (284) | 0 | $-18047.37 | -5.9% |
| **+20¢** | 43410 | 30141 | 13269 (355) | 1 | $-16391.24 | -6.0% |
| **+10¢ (15¢ stop)** | 95300 | 95067 | 233 (138) | 0 | $-35471.65 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 00:53 | +20 | DOGE | DOWN | 0.67 | 0.89 | 1.97 |
| 12-04 00:53 | +5 | DOGE | DOWN | 0.67 | 0.75 | 0.50 |
| 12-04 00:53 | +10 stop | XRP | UP | 0.66 | 0.81 | 1.21 |
| 12-04 00:51 | +15 | DOGE | DOWN | 0.67 | 0.89 | 1.97 |
| 12-04 00:51 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-04 00:50 | +10 stop | SOL | DOWN | 0.65 | 0.78 | 1.01 |
| 12-04 00:50 | +10 | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-04 00:50 | +5 | SOL | DOWN | 0.70 | 0.78 | 0.52 |
| 12-04 00:49 | +5 | SOL | DOWN | 0.60 | 0.65 | 0.17 |
| 12-04 00:48 | +10 stop | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 00:48 | +10 stop | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-04 00:48 | +20 | BNB | DOWN | 0.66 | 0.87 | 1.86 |
| 12-04 00:48 | +15 | BNB | DOWN | 0.66 | 0.81 | 1.23 |
| 12-04 00:48 | +10 | BNB | DOWN | 0.67 | 0.77 | 0.71 |
| 12-04 00:48 | +5 | BNB | DOWN | 0.67 | 0.74 | 0.40 |
| 12-04 00:48 | +10 | ETH | DOWN | 0.71 | 0.81 | 0.74 |
| 12-04 00:47 | +5 | HYPE | DOWN | 0.68 | 0.75 | 0.36 |
| 12-04 00:47 | +5 | ETH | DOWN | 0.69 | 0.77 | 0.52 |
| 12-04 00:47 | +10 stop | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-04 00:47 | +10 | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-04 00:47 | +5 | DOGE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-04 00:47 | +10 stop | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-04 00:47 | +20 | BTC | DOWN | 0.62 | 0.86 | 2.14 |
| 12-04 00:47 | +15 | BTC | DOWN | 0.62 | 0.79 | 1.41 |
| 12-04 00:47 | +10 | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-04 00:47 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-04 00:47 | +10 stop | XRP | DOWN | 0.59 | 0.40 | -2.24 |
| 12-04 00:47 | +20 | XRP | DOWN | 0.59 | open |  |
| 12-04 00:47 | +15 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-04 00:47 | +10 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-04 00:47 | +5 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-04 00:47 | +10 stop | SOL | DOWN | 0.58 | 0.68 | 0.66 |
| 12-04 00:47 | +20 | SOL | DOWN | 0.59 | 0.80 | 1.81 |
| 12-04 00:47 | +15 | SOL | DOWN | 0.59 | 0.78 | 1.61 |
| 12-04 00:47 | +10 | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 12-04 00:47 | +5 | SOL | DOWN | 0.57 | 0.63 | 0.25 |
| 12-04 00:47 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-04 00:47 | +10 stop | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-04 00:47 | +20 | NEAR | DOWN | 0.56 | 0.77 | 1.79 |
| 12-04 00:47 | +15 | NEAR | DOWN | 0.55 | 0.71 | 1.27 |
