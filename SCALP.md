# Range-Scalp Bot

*Updated Sat Dec 26 02:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100953 | 88098 | 12855 (263) | 0 | $-26896.38 | -4.2% |
| **+10¢** | 74652 | 59589 | 15063 (321) | 0 | $-25652.07 | -5.5% |
| **+15¢** | 62457 | 46269 | 16188 (405) | 0 | $-22915.23 | -5.9% |
| **+20¢** | 55551 | 38507 | 17044 (504) | 0 | $-20702.45 | -5.9% |
| **+10¢ (15¢ stop)** | 121534 | 121174 | 360 (214) | 0 | $-43360.48 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 02:50 | +5 | DOGE | DOWN | 0.69 | 0.78 | 0.62 |
| 12-26 02:49 | +10 stop | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-26 02:49 | +15 | XRP | DOWN | 0.60 | 0.81 | 1.82 |
| 12-26 02:49 | +10 | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-26 02:49 | +5 | XRP | DOWN | 0.60 | 0.69 | 0.58 |
| 12-26 02:49 | +10 stop | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-26 02:49 | +15 | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-26 02:49 | +10 | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-26 02:49 | +5 | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-26 02:48 | +10 stop | BNB | DOWN | 0.64 | 0.84 | 1.73 |
| 12-26 02:48 | +10 | BNB | DOWN | 0.64 | 0.84 | 1.73 |
| 12-26 02:48 | +10 stop | DOGE | DOWN | 0.56 | 0.69 | 0.97 |
| 12-26 02:48 | +5 | DOGE | DOWN | 0.56 | 0.65 | 0.56 |
| 12-26 02:48 | +10 stop | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-26 02:48 | +10 stop | HYPE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-26 02:48 | +5 | HYPE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-26 02:48 | +5 | NEAR | DOWN | 0.61 | 0.67 | 0.27 |
| 12-26 02:47 | +10 | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-26 02:47 | +5 | ETH | DOWN | 0.59 | 0.79 | 1.71 |
| 12-26 02:47 | +10 stop | XRP | DOWN | 0.54 | 0.68 | 1.06 |
| 12-26 02:47 | +20 | XRP | DOWN | 0.54 | 0.81 | 2.41 |
| 12-26 02:47 | +15 | XRP | DOWN | 0.54 | 0.72 | 1.47 |
| 12-26 02:47 | +10 | XRP | DOWN | 0.54 | 0.68 | 1.06 |
| 12-26 02:47 | +5 | XRP | DOWN | 0.54 | 0.68 | 1.06 |
| 12-26 02:47 | +5 | ZEC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-26 02:46 | +10 stop | DOGE | DOWN | 0.68 | 0.51 | -2.04 |
| 12-26 02:46 | +20 | DOGE | DOWN | 0.68 | 0.92 | 2.17 |
| 12-26 02:46 | +15 | DOGE | DOWN | 0.68 | 0.92 | 2.17 |
| 12-26 02:46 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-26 02:46 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-26 02:46 | +5 | BNB | DOWN | 0.71 | 0.84 | 1.05 |
| 12-26 02:46 | +10 stop | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 12-26 02:46 | +20 | BNB | DOWN | 0.60 | 0.84 | 2.13 |
| 12-26 02:46 | +15 | BNB | DOWN | 0.60 | 0.84 | 2.13 |
| 12-26 02:46 | +10 | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 12-26 02:46 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 12-26 02:45 | +10 stop | HYPE | DOWN | 0.68 | 0.52 | -1.94 |
| 12-26 02:45 | +20 | HYPE | DOWN | 0.68 | 0.89 | 1.87 |
| 12-26 02:45 | +15 | HYPE | DOWN | 0.68 | 0.84 | 1.34 |
| 12-26 02:45 | +10 | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
