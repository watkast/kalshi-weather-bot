# Range-Scalp Bot

*Updated Sat Dec 05 04:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79358 | 69222 | 10136 (182) | 1 | $-21502.55 | -4.3% |
| **+10¢** | 59005 | 47141 | 11864 (228) | 2 | $-20339.87 | -5.5% |
| **+15¢** | 49419 | 36647 | 12772 (289) | 2 | $-18309.04 | -5.9% |
| **+20¢** | 43983 | 30540 | 13443 (363) | 2 | $-16595.71 | -6.0% |
| **+10¢ (15¢ stop)** | 96464 | 96223 | 241 (144) | 0 | $-35720.50 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 04:42 | +10 stop | DOGE | DOWN | 0.53 | 0.88 | 3.24 |
| 12-05 04:42 | +5 | DOGE | DOWN | 0.53 | 0.58 | 0.14 |
| 12-05 04:42 | +10 stop | DOGE | UP | 0.39 | 0.56 | 1.35 |
| 12-05 04:42 | +5 | DOGE | UP | 0.39 | 0.56 | 1.35 |
| 12-05 04:41 | +10 stop | BNB | DOWN | 0.54 | 0.24 | -3.31 |
| 12-05 04:40 | +10 stop | BNB | DOWN | 0.54 | 0.68 | 1.02 |
| 12-05 04:40 | +10 stop | XRP | UP | 0.71 | 0.83 | 0.95 |
| 12-05 04:39 | +10 stop | SOL | DOWN | 0.67 | 0.82 | 1.23 |
| 12-05 04:39 | +5 | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 12-05 04:39 | +10 stop | BNB | DOWN | 0.49 | 0.61 | 0.80 |
| 12-05 04:38 | +10 stop | SOL | DOWN | 0.59 | 0.69 | 0.68 |
| 12-05 04:37 | +10 stop | BNB | UP | 0.62 | 0.33 | -3.23 |
| 12-05 04:37 | +10 stop | SOL | DOWN | 0.48 | 0.58 | 0.64 |
| 12-05 04:36 | +10 stop | BNB | UP | 0.66 | 0.50 | -1.94 |
| 12-05 04:36 | +5 | BNB | UP | 0.66 | 0.75 | 0.60 |
| 12-05 04:35 | +5 | BTC | DOWN | 0.63 | 0.70 | 0.38 |
| 12-05 04:35 | +5 | SOL | DOWN | 0.62 | 0.69 | 0.38 |
| 12-05 04:35 | +5 | DOGE | DOWN | 0.65 | 0.71 | 0.29 |
| 12-05 04:35 | +10 stop | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 12-05 04:35 | +10 | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 12-05 04:35 | +5 | ETH | DOWN | 0.68 | 0.73 | 0.20 |
| 12-05 04:34 | +10 stop | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-05 04:34 | +10 | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-05 04:34 | +5 | BTC | DOWN | 0.59 | 0.68 | 0.57 |
| 12-05 04:34 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-05 04:34 | +10 stop | ETH | DOWN | 0.59 | 0.69 | 0.69 |
| 12-05 04:34 | +10 | ETH | DOWN | 0.58 | 0.69 | 0.77 |
| 12-05 04:34 | +5 | ETH | DOWN | 0.58 | 0.69 | 0.77 |
| 12-05 04:34 | +5 | SOL | DOWN | 0.52 | 0.65 | 0.96 |
| 12-05 04:33 | +5 | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 12-05 04:33 | +10 | XRP | DOWN | 0.62 | open |  |
| 12-05 04:32 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-05 04:31 | +10 stop | SOL | DOWN | 0.65 | 0.49 | -1.94 |
| 12-05 04:31 | +20 | SOL | DOWN | 0.65 | 0.88 | 2.06 |
| 12-05 04:31 | +15 | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 12-05 04:31 | +10 | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 12-05 04:31 | +5 | SOL | DOWN | 0.65 | 0.72 | 0.39 |
| 12-05 04:31 | +10 stop | BNB | DOWN | 0.67 | 0.51 | -1.97 |
| 12-05 04:31 | +20 | BNB | DOWN | 0.67 | open |  |
| 12-05 04:31 | +15 | BNB | DOWN | 0.67 | open |  |
