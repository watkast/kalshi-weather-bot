# Range-Scalp Bot

*Updated Mon Dec 28 05:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104284 | 91013 | 13271 (270) | 1 | $-27810.03 | -4.2% |
| **+10¢** | 77080 | 61520 | 15560 (329) | 1 | $-26572.52 | -5.5% |
| **+15¢** | 64472 | 47758 | 16714 (413) | 1 | $-23693.98 | -5.9% |
| **+20¢** | 57378 | 39790 | 17588 (513) | 2 | $-21307.90 | -5.9% |
| **+10¢ (15¢ stop)** | 125491 | 125124 | 367 (219) | 1 | $-44471.43 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 05:38 | +10 stop | ZEC | UP | 0.69 | open |  |
| 12-28 05:38 | +10 stop | BNB | DOWN | 0.47 | 0.66 | 1.56 |
| 12-28 05:38 | +20 | BNB | DOWN | 0.47 | open |  |
| 12-28 05:38 | +15 | BNB | DOWN | 0.47 | 0.66 | 1.56 |
| 12-28 05:38 | +10 | BNB | DOWN | 0.47 | 0.66 | 1.56 |
| 12-28 05:38 | +5 | BNB | DOWN | 0.47 | 0.66 | 1.56 |
| 12-28 05:37 | +10 stop | ZEC | DOWN | 0.63 | 0.45 | -2.15 |
| 12-28 05:37 | +20 | ZEC | DOWN | 0.63 | open |  |
| 12-28 05:37 | +15 | ZEC | DOWN | 0.63 | open |  |
| 12-28 05:37 | +10 | ZEC | DOWN | 0.63 | open |  |
| 12-28 05:37 | +5 | ZEC | DOWN | 0.63 | open |  |
| 12-28 05:32 | +10 stop | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-28 05:32 | +20 | BTC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-28 05:32 | +15 | BTC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-28 05:32 | +10 | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-28 05:32 | +5 | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-28 05:32 | +10 stop | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-28 05:32 | +20 | XRP | DOWN | 0.67 | 0.90 | 2.07 |
| 12-28 05:32 | +15 | XRP | DOWN | 0.67 | 0.82 | 1.23 |
| 12-28 05:32 | +10 | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-28 05:32 | +5 | XRP | DOWN | 0.67 | 0.74 | 0.40 |
| 12-28 05:31 | +10 stop | SOL | DOWN | 0.67 | 0.80 | 1.02 |
| 12-28 05:31 | +20 | SOL | DOWN | 0.67 | 0.89 | 1.97 |
| 12-28 05:31 | +15 | SOL | DOWN | 0.67 | 0.82 | 1.23 |
| 12-28 05:31 | +10 | SOL | DOWN | 0.67 | 0.80 | 1.02 |
| 12-28 05:31 | +5 | SOL | DOWN | 0.67 | 0.74 | 0.40 |
| 12-28 05:30 | +10 stop | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-28 05:30 | +20 | BNB | DOWN | 0.63 | 0.85 | 1.94 |
| 12-28 05:30 | +15 | BNB | DOWN | 0.63 | 0.78 | 1.20 |
| 12-28 05:30 | +10 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-28 05:30 | +5 | BNB | DOWN | 0.63 | 0.69 | 0.28 |
| 12-28 05:30 | +10 stop | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-28 05:30 | +20 | DOGE | DOWN | 0.56 | 0.79 | 2.00 |
| 12-28 05:30 | +15 | DOGE | DOWN | 0.56 | 0.72 | 1.27 |
| 12-28 05:30 | +10 | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-28 05:30 | +5 | DOGE | DOWN | 0.56 | 0.65 | 0.56 |
| 12-28 05:30 | +10 stop | ETH | DOWN | 0.59 | 0.74 | 1.19 |
| 12-28 05:30 | +20 | ETH | DOWN | 0.59 | 0.79 | 1.71 |
| 12-28 05:30 | +15 | ETH | DOWN | 0.59 | 0.74 | 1.19 |
| 12-28 05:30 | +10 | ETH | DOWN | 0.59 | 0.74 | 1.19 |
