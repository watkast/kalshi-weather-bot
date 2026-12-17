# Range-Scalp Bot

*Updated Thu Dec 17 22:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88966 | 77590 | 11376 (229) | 1 | $-24011.45 | -4.3% |
| **+10¢** | 66002 | 52700 | 13302 (285) | 2 | $-22580.93 | -5.4% |
| **+15¢** | 55251 | 40939 | 14312 (362) | 3 | $-20283.00 | -5.9% |
| **+20¢** | 49168 | 34118 | 15050 (443) | 3 | $-18257.67 | -5.9% |
| **+10¢ (15¢ stop)** | 107685 | 107381 | 304 (185) | 1 | $-39164.13 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 22:12 | +10 stop | HYPE | DOWN | 0.55 | open |  |
| 12-17 22:12 | +10 | HYPE | DOWN | 0.56 | open |  |
| 12-17 22:12 | +5 | HYPE | DOWN | 0.56 | 0.62 | 0.25 |
| 12-17 22:11 | +5 | NEAR | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 22:10 | +5 | NEAR | DOWN | 0.62 | 0.68 | 0.27 |
| 12-17 22:09 | +10 stop | HYPE | DOWN | 0.63 | 0.41 | -2.54 |
| 12-17 22:09 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-17 22:09 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-17 22:09 | +10 | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-17 22:09 | +5 | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-17 22:08 | +15 | DOGE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-17 22:08 | +10 | DOGE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-17 22:08 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-17 22:07 | +10 stop | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-17 22:07 | +15 | ZEC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-17 22:07 | +10 | ZEC | DOWN | 0.63 | 0.75 | 0.89 |
| 12-17 22:07 | +5 | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-17 22:07 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-17 22:07 | +10 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 22:07 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-17 22:07 | +10 | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-17 22:07 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-17 22:07 | +5 | DOGE | DOWN | 0.61 | 0.68 | 0.37 |
| 12-17 22:06 | +10 stop | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-17 22:06 | +20 | NEAR | DOWN | 0.61 | 0.83 | 1.93 |
| 12-17 22:06 | +15 | NEAR | DOWN | 0.61 | 0.79 | 1.51 |
| 12-17 22:06 | +10 | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 12-17 22:06 | +5 | NEAR | DOWN | 0.61 | 0.67 | 0.27 |
| 12-17 22:06 | +10 stop | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-17 22:06 | +15 | DOGE | DOWN | 0.55 | 0.74 | 1.58 |
| 12-17 22:06 | +10 | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-17 22:06 | +5 | DOGE | DOWN | 0.55 | 0.64 | 0.55 |
| 12-17 22:05 | +5 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-17 22:04 | +10 stop | SOL | DOWN | 0.71 | 0.86 | 1.26 |
| 12-17 22:04 | +10 | SOL | DOWN | 0.71 | 0.86 | 1.26 |
| 12-17 22:04 | +5 | SOL | DOWN | 0.71 | 0.86 | 1.26 |
| 12-17 22:04 | +10 stop | BTC | DOWN | 0.71 | 0.84 | 1.05 |
| 12-17 22:04 | +10 stop | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-17 22:04 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 22:03 | +10 stop | ETH | UP | 0.61 | 0.45 | -1.95 |
