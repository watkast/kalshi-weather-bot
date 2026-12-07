# Range-Scalp Bot

*Updated Mon Dec 07 18:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81869 | 71383 | 10486 (194) | 0 | $-22346.25 | -4.3% |
| **+10¢** | 60838 | 48565 | 12273 (242) | 0 | $-21196.74 | -5.5% |
| **+15¢** | 50963 | 37760 | 13203 (306) | 0 | $-19079.25 | -6.0% |
| **+20¢** | 45357 | 31464 | 13893 (381) | 0 | $-17313.36 | -6.1% |
| **+10¢ (15¢ stop)** | 99452 | 99190 | 262 (156) | 0 | $-36753.54 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 18:12 | +10 stop | ZEC | DOWN | 0.70 | 0.53 | -2.03 |
| 12-07 18:09 | +10 stop | ZEC | UP | 0.52 | 0.32 | -2.34 |
| 12-07 18:05 | +10 stop | SOL | UP | 0.61 | 0.75 | 1.09 |
| 12-07 18:05 | +10 stop | NEAR | UP | 0.59 | 0.76 | 1.40 |
| 12-07 18:05 | +10 stop | ZEC | DOWN | 0.66 | 0.50 | -1.98 |
| 12-07 18:05 | +10 | ZEC | DOWN | 0.66 | 0.77 | 0.82 |
| 12-07 18:05 | +10 stop | DOGE | DOWN | 0.57 | 0.34 | -2.64 |
| 12-07 18:05 | +10 | DOGE | DOWN | 0.56 | yes | -5.78 |
| 12-07 18:05 | +5 | DOGE | DOWN | 0.56 | yes | -5.78 |
| 12-07 18:05 | +5 | HYPE | UP | 0.68 | 0.73 | 0.20 |
| 12-07 18:04 | +10 stop | BNB | UP | 0.59 | 0.72 | 0.98 |
| 12-07 18:04 | +10 stop | NEAR | DOWN | 0.66 | 0.39 | -3.03 |
| 12-07 18:04 | +20 | NEAR | DOWN | 0.66 | yes | -6.76 |
| 12-07 18:04 | +15 | NEAR | DOWN | 0.66 | yes | -6.76 |
| 12-07 18:04 | +10 | NEAR | DOWN | 0.66 | yes | -6.76 |
| 12-07 18:04 | +5 | NEAR | DOWN | 0.66 | yes | -6.76 |
| 12-07 18:04 | +5 | XRP | DOWN | 0.63 | yes | -6.47 |
| 12-07 18:04 | +5 | ETH | DOWN | 0.61 | yes | -6.27 |
| 12-07 18:03 | +5 | ZEC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-07 18:02 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-07 18:02 | +5 | HYPE | DOWN | 0.47 | 0.55 | 0.44 |
| 12-07 18:02 | +10 stop | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-07 18:02 | +20 | DOGE | DOWN | 0.64 | yes | -6.57 |
| 12-07 18:02 | +15 | DOGE | DOWN | 0.64 | yes | -6.57 |
| 12-07 18:02 | +10 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-07 18:02 | +5 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-07 18:02 | +10 stop | SOL | DOWN | 0.64 | 0.42 | -2.55 |
| 12-07 18:02 | +20 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-07 18:02 | +15 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-07 18:02 | +10 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-07 18:02 | +5 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-07 18:01 | +10 stop | XRP | UP | 0.52 | 0.73 | 1.78 |
| 12-07 18:01 | +20 | XRP | UP | 0.52 | 0.73 | 1.78 |
| 12-07 18:01 | +15 | XRP | UP | 0.52 | 0.73 | 1.78 |
| 12-07 18:01 | +10 | XRP | UP | 0.52 | 0.73 | 1.78 |
| 12-07 18:01 | +5 | XRP | UP | 0.51 | 0.56 | 0.14 |
| 12-07 18:01 | +10 stop | BNB | UP | 0.55 | 0.40 | -1.85 |
| 12-07 18:01 | +20 | BNB | UP | 0.55 | 0.80 | 2.20 |
| 12-07 18:01 | +15 | BNB | UP | 0.55 | 0.72 | 1.37 |
| 12-07 18:01 | +10 | BNB | UP | 0.55 | 0.72 | 1.37 |
