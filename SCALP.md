# Range-Scalp Bot

*Updated Sat Dec 26 06:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101166 | 88291 | 12875 (263) | 0 | $-26928.28 | -4.2% |
| **+10¢** | 74805 | 59714 | 15091 (321) | 0 | $-25697.12 | -5.5% |
| **+15¢** | 62579 | 46359 | 16220 (405) | 0 | $-22972.77 | -5.9% |
| **+20¢** | 55663 | 38587 | 17076 (504) | 0 | $-20734.56 | -5.9% |
| **+10¢ (15¢ stop)** | 121770 | 121410 | 360 (214) | 0 | $-43426.15 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 05:57 | +10 stop | XRP | DOWN | 0.35 | 0.54 | 1.56 |
| 12-26 05:57 | +5 | XRP | DOWN | 0.36 | 0.54 | 1.46 |
| 12-26 05:57 | +5 | ZEC | DOWN | 0.49 | 0.63 | 1.05 |
| 12-26 05:56 | +10 stop | NEAR | DOWN | 0.67 | 0.49 | -2.14 |
| 12-26 05:56 | +10 | ZEC | DOWN | 0.58 | yes | -5.98 |
| 12-26 05:56 | +10 stop | ZEC | DOWN | 0.56 | 0.17 | -4.18 |
| 12-26 05:56 | +5 | ZEC | DOWN | 0.56 | 0.62 | 0.25 |
| 12-26 05:55 | +10 stop | NEAR | DOWN | 0.70 | 0.52 | -2.13 |
| 12-26 05:55 | +5 | SOL | DOWN | 0.67 | 0.75 | 0.50 |
| 12-26 05:54 | +10 | ZEC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-26 05:54 | +10 stop | DOGE | UP | 0.65 | 0.25 | -4.30 |
| 12-26 05:54 | +5 | ZEC | DOWN | 0.59 | 0.68 | 0.57 |
| 12-26 05:54 | +10 stop | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-26 05:54 | +10 | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-26 05:54 | +5 | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-26 05:54 | +10 stop | ZEC | DOWN | 0.68 | 0.51 | -2.04 |
| 12-26 05:54 | +10 stop | BNB | DOWN | 0.65 | 0.82 | 1.43 |
| 12-26 05:54 | +10 stop | XRP | UP | 0.69 | 0.40 | -3.22 |
| 12-26 05:54 | +15 | XRP | UP | 0.69 | 0.96 | 2.50 |
| 12-26 05:54 | +10 | XRP | UP | 0.69 | 0.83 | 1.15 |
| 12-26 05:54 | +5 | XRP | UP | 0.69 | 0.75 | 0.31 |
| 12-26 05:54 | +10 stop | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 12-26 05:53 | +5 | DOGE | UP | 0.63 | 0.69 | 0.28 |
| 12-26 05:53 | +10 stop | ETH | UP | 0.65 | 0.39 | -2.93 |
| 12-26 05:53 | +15 | ETH | UP | 0.65 | 0.81 | 1.33 |
| 12-26 05:53 | +10 | ETH | UP | 0.65 | 0.81 | 1.33 |
| 12-26 05:53 | +5 | ETH | UP | 0.65 | 0.72 | 0.39 |
| 12-26 05:53 | +10 stop | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-26 05:53 | +10 | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-26 05:53 | +5 | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-26 05:52 | +10 stop | BNB | UP | 0.59 | 0.42 | -2.05 |
| 12-26 05:52 | +10 stop | NEAR | UP | 0.48 | 0.31 | -2.03 |
| 12-26 05:51 | +10 stop | BTC | UP | 0.53 | 0.67 | 1.06 |
| 12-26 05:51 | +10 | BTC | UP | 0.52 | 0.67 | 1.16 |
| 12-26 05:51 | +5 | BTC | UP | 0.52 | 0.67 | 1.16 |
| 12-26 05:51 | +10 stop | DOGE | UP | 0.69 | 0.54 | -1.83 |
| 12-26 05:51 | +20 | DOGE | UP | 0.69 | 0.92 | 2.08 |
| 12-26 05:51 | +15 | DOGE | UP | 0.68 | 0.92 | 2.17 |
| 12-26 05:51 | +10 | DOGE | UP | 0.68 | 0.92 | 2.17 |
| 12-26 05:51 | +5 | DOGE | UP | 0.68 | 0.77 | 0.61 |
