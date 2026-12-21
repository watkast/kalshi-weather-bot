# Range-Scalp Bot

*Updated Mon Dec 21 20:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95141 | 82991 | 12150 (249) | 0 | $-25533.04 | -4.3% |
| **+10¢** | 70472 | 56256 | 14216 (305) | 0 | $-24190.04 | -5.5% |
| **+15¢** | 58976 | 43687 | 15289 (387) | 0 | $-21661.83 | -5.9% |
| **+20¢** | 52451 | 36375 | 16076 (474) | 0 | $-19514.11 | -5.9% |
| **+10¢ (15¢ stop)** | 114912 | 114584 | 328 (198) | 0 | $-41565.28 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 20:12 | +5 | NEAR | UP | 0.60 | 0.68 | 0.47 |
| 12-21 20:12 | +10 stop | NEAR | DOWN | 0.48 | 0.31 | -2.03 |
| 12-21 20:12 | +5 | NEAR | DOWN | 0.49 | 0.54 | 0.14 |
| 12-21 20:12 | +10 stop | BNB | DOWN | 0.60 | 0.41 | -2.24 |
| 12-21 20:12 | +15 | BNB | DOWN | 0.60 | yes | -6.17 |
| 12-21 20:12 | +10 | BNB | DOWN | 0.60 | yes | -6.17 |
| 12-21 20:12 | +5 | BNB | DOWN | 0.60 | yes | -6.17 |
| 12-21 20:10 | +10 stop | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-21 20:09 | +5 | BTC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-21 20:09 | +10 stop | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-21 20:09 | +5 | NEAR | DOWN | 0.65 | 0.74 | 0.60 |
| 12-21 20:09 | +10 stop | BNB | DOWN | 0.50 | 0.71 | 1.77 |
| 12-21 20:09 | +10 stop | XRP | UP | 0.63 | 0.46 | -2.05 |
| 12-21 20:08 | +10 stop | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-21 20:08 | +20 | BTC | DOWN | 0.62 | 0.86 | 2.14 |
| 12-21 20:08 | +15 | BTC | DOWN | 0.63 | 0.86 | 2.04 |
| 12-21 20:08 | +10 | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-21 20:08 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-21 20:06 | +10 stop | XRP | UP | 0.56 | 0.69 | 0.97 |
| 12-21 20:06 | +10 stop | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-21 20:06 | +10 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-21 20:06 | +10 stop | BNB | DOWN | 0.69 | 0.54 | -1.83 |
| 12-21 20:06 | +20 | BNB | DOWN | 0.69 | yes | -7.05 |
| 12-21 20:06 | +15 | BNB | DOWN | 0.69 | 0.88 | 1.67 |
| 12-21 20:06 | +10 | BNB | DOWN | 0.69 | 0.88 | 1.67 |
| 12-21 20:06 | +5 | BNB | DOWN | 0.69 | 0.76 | 0.42 |
| 12-21 20:06 | +10 stop | SOL | UP | 0.56 | 0.32 | -2.74 |
| 12-21 20:06 | +10 stop | NEAR | UP | 0.70 | 0.44 | -2.93 |
| 12-21 20:06 | +10 stop | DOGE | UP | 0.68 | 0.42 | -2.91 |
| 12-21 20:05 | +10 stop | XRP | DOWN | 0.65 | 0.45 | -2.34 |
| 12-21 20:05 | +20 | XRP | DOWN | 0.65 | yes | -6.66 |
| 12-21 20:05 | +15 | XRP | DOWN | 0.65 | yes | -6.66 |
| 12-21 20:05 | +10 | XRP | DOWN | 0.65 | yes | -6.66 |
| 12-21 20:05 | +5 | XRP | DOWN | 0.65 | 0.71 | 0.29 |
| 12-21 20:04 | +10 stop | SOL | DOWN | 0.66 | 0.49 | -2.04 |
| 12-21 20:04 | +15 | SOL | DOWN | 0.66 | 0.83 | 1.44 |
| 12-21 20:04 | +10 | SOL | DOWN | 0.66 | 0.83 | 1.44 |
| 12-21 20:04 | +5 | SOL | DOWN | 0.66 | 0.73 | 0.40 |
| 12-21 20:04 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-21 20:03 | +5 | ZEC | DOWN | 0.61 | 0.68 | 0.37 |
