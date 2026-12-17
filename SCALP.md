# Range-Scalp Bot

*Updated Thu Dec 17 10:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88273 | 76976 | 11297 (229) | 3 | $-23863.38 | -4.3% |
| **+10¢** | 65514 | 52313 | 13201 (284) | 3 | $-22405.77 | -5.4% |
| **+15¢** | 54833 | 40623 | 14210 (360) | 4 | $-20181.06 | -5.9% |
| **+20¢** | 48794 | 33845 | 14949 (441) | 5 | $-18233.62 | -6.0% |
| **+10¢ (15¢ stop)** | 106860 | 106557 | 303 (185) | 1 | $-38847.36 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 10:57 | +10 stop | BNB | UP | 0.58 | open |  |
| 12-17 10:56 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-17 10:56 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-17 10:55 | +10 stop | SOL | DOWN | 0.68 | 0.81 | 1.03 |
| 12-17 10:55 | +5 | SOL | DOWN | 0.68 | 0.73 | 0.20 |
| 12-17 10:55 | +10 stop | NEAR | UP | 0.70 | 0.54 | -1.93 |
| 12-17 10:54 | +10 stop | BNB | DOWN | 0.57 | 0.28 | -3.23 |
| 12-17 10:54 | +10 stop | XRP | UP | 0.59 | 0.77 | 1.50 |
| 12-17 10:54 | +15 | XRP | UP | 0.59 | 0.77 | 1.50 |
| 12-17 10:54 | +10 | XRP | UP | 0.59 | 0.77 | 1.50 |
| 12-17 10:53 | +10 stop | SOL | DOWN | 0.57 | 0.72 | 1.17 |
| 12-17 10:53 | +15 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-17 10:53 | +5 | SOL | DOWN | 0.58 | 0.64 | 0.25 |
| 12-17 10:53 | +5 | DOGE | DOWN | 0.59 | 0.68 | 0.57 |
| 12-17 10:52 | +5 | BNB | DOWN | 0.57 | 0.64 | 0.35 |
| 12-17 10:52 | +10 | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-17 10:52 | +5 | SOL | DOWN | 0.67 | 0.73 | 0.30 |
| 12-17 10:52 | +10 stop | XRP | UP | 0.60 | 0.72 | 0.88 |
| 12-17 10:52 | +10 stop | SOL | DOWN | 0.71 | 0.55 | -1.93 |
| 12-17 10:52 | +20 | SOL | DOWN | 0.70 | 0.94 | 2.17 |
| 12-17 10:52 | +10 stop | ETH | UP | 0.48 | 0.68 | 1.66 |
| 12-17 10:52 | +10 stop | NEAR | UP | 0.65 | 0.29 | -3.91 |
| 12-17 10:52 | +10 stop | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 10:52 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-17 10:52 | +15 | BTC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-17 10:52 | +10 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-17 10:52 | +5 | BTC | DOWN | 0.68 | 0.75 | 0.40 |
| 12-17 10:52 | +10 stop | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-17 10:52 | +15 | DOGE | DOWN | 0.62 | 0.80 | 1.51 |
| 12-17 10:52 | +10 | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-17 10:52 | +5 | DOGE | DOWN | 0.61 | 0.70 | 0.58 |
| 12-17 10:51 | +10 stop | ZEC | UP | 0.61 | 0.75 | 1.09 |
| 12-17 10:51 | +10 stop | BNB | DOWN | 0.56 | 0.41 | -1.85 |
| 12-17 10:51 | +10 | BNB | DOWN | 0.52 | 0.64 | 0.85 |
| 12-17 10:51 | +5 | BNB | DOWN | 0.52 | 0.59 | 0.35 |
| 12-17 10:51 | +5 | XRP | DOWN | 0.57 | open |  |
| 12-17 10:50 | +10 stop | NEAR | UP | 0.54 | 0.65 | 0.76 |
| 12-17 10:50 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.73 |
| 12-17 10:50 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.73 |
| 12-17 10:50 | +5 | DOGE | DOWN | 0.67 | 0.75 | 0.51 |
