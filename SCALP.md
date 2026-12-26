# Range-Scalp Bot

*Updated Sat Dec 26 08:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101357 | 88459 | 12898 (263) | 2 | $-26978.66 | -4.2% |
| **+10¢** | 74933 | 59813 | 15120 (321) | 2 | $-25760.95 | -5.5% |
| **+15¢** | 62682 | 46431 | 16251 (405) | 2 | $-23036.98 | -5.9% |
| **+20¢** | 55758 | 38649 | 17109 (504) | 2 | $-20793.93 | -6.0% |
| **+10¢ (15¢ stop)** | 122003 | 121643 | 360 (214) | 0 | $-43520.49 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 08:21 | +10 stop | XRP | DOWN | 0.64 | 0.82 | 1.52 |
| 12-26 08:21 | +5 | XRP | DOWN | 0.64 | 0.72 | 0.48 |
| 12-26 08:20 | +10 stop | HYPE | DOWN | 0.65 | 0.40 | -2.83 |
| 12-26 08:20 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 12-26 08:20 | +10 stop | BNB | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 08:19 | +10 stop | DOGE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-26 08:19 | +10 | DOGE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-26 08:19 | +5 | DOGE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-26 08:19 | +10 | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-26 08:19 | +5 | BNB | DOWN | 0.60 | 0.69 | 0.58 |
| 12-26 08:19 | +5 | BTC | DOWN | 0.63 | 0.69 | 0.28 |
| 12-26 08:19 | +10 stop | XRP | DOWN | 0.54 | 0.65 | 0.76 |
| 12-26 08:19 | +5 | ZEC | DOWN | 0.70 | 0.78 | 0.52 |
| 12-26 08:18 | +10 stop | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-26 08:17 | +10 stop | BTC | DOWN | 0.66 | 0.78 | 0.91 |
| 12-26 08:17 | +10 stop | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-26 08:16 | +10 stop | XRP | UP | 0.64 | 0.41 | -2.64 |
| 12-26 08:16 | +20 | BNB | DOWN | 0.61 | 0.81 | 1.72 |
| 12-26 08:16 | +15 | BNB | DOWN | 0.61 | 0.79 | 1.47 |
| 12-26 08:16 | +10 | BNB | DOWN | 0.61 | 0.75 | 1.05 |
| 12-26 08:16 | +5 | BNB | DOWN | 0.61 | 0.68 | 0.33 |
| 12-26 08:16 | +10 stop | NEAR | UP | 0.63 | 0.46 | -2.05 |
| 12-26 08:16 | +20 | NEAR | UP | 0.63 | open |  |
| 12-26 08:16 | +15 | NEAR | UP | 0.63 | open |  |
| 12-26 08:16 | +10 | NEAR | UP | 0.63 | open |  |
| 12-26 08:16 | +5 | NEAR | UP | 0.63 | open |  |
| 12-26 08:15 | +10 stop | BNB | DOWN | 0.71 | 0.55 | -1.93 |
| 12-26 08:15 | +10 stop | BTC | DOWN | 0.66 | 0.50 | -1.94 |
| 12-26 08:15 | +20 | BTC | DOWN | 0.66 | 0.88 | 1.96 |
| 12-26 08:15 | +15 | BTC | DOWN | 0.66 | 0.84 | 1.54 |
| 12-26 08:15 | +10 | BTC | DOWN | 0.66 | 0.78 | 0.91 |
| 12-26 08:15 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-26 08:15 | +10 stop | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-26 08:15 | +20 | DOGE | DOWN | 0.61 | 0.81 | 1.72 |
| 12-26 08:15 | +15 | DOGE | DOWN | 0.61 | 0.78 | 1.40 |
| 12-26 08:15 | +10 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-26 08:15 | +5 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-26 08:15 | +10 stop | ETH | DOWN | 0.63 | 0.76 | 1.00 |
| 12-26 08:15 | +20 | ETH | DOWN | 0.63 | 0.83 | 1.73 |
| 12-26 08:15 | +15 | ETH | DOWN | 0.63 | 0.83 | 1.73 |
