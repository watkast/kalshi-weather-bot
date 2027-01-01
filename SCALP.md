# Range-Scalp Bot

*Updated Fri Jan 01 20:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109879 | 95869 | 14010 (291) | 3 | $-29449.30 | -4.3% |
| **+10¢** | 81235 | 64814 | 16421 (362) | 2 | $-28020.73 | -5.5% |
| **+15¢** | 67918 | 50261 | 17657 (457) | 2 | $-25166.67 | -5.9% |
| **+20¢** | 60436 | 41878 | 18558 (560) | 2 | $-22500.90 | -5.9% |
| **+10¢ (15¢ stop)** | 132043 | 131647 | 396 (239) | 0 | $-46430.38 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 20:52 | +10 stop | ETH | UP | 0.41 | 0.65 | 2.07 |
| 01-01 20:52 | +20 | ETH | UP | 0.41 | 0.65 | 2.07 |
| 01-01 20:52 | +15 | ETH | UP | 0.43 | 0.65 | 1.86 |
| 01-01 20:52 | +10 | ETH | UP | 0.43 | 0.65 | 1.86 |
| 01-01 20:52 | +5 | ETH | UP | 0.43 | 0.65 | 1.86 |
| 01-01 20:51 | +10 stop | DOGE | UP | 0.65 | 0.35 | -3.32 |
| 01-01 20:51 | +5 | DOGE | UP | 0.65 | open |  |
| 01-01 20:51 | +20 | ZEC | UP | 0.60 | open |  |
| 01-01 20:51 | +15 | ZEC | UP | 0.64 | open |  |
| 01-01 20:51 | +10 | ZEC | UP | 0.64 | open |  |
| 01-01 20:51 | +5 | ZEC | UP | 0.64 | open |  |
| 01-01 20:50 | +10 stop | BTC | UP | 0.67 | 0.85 | 1.55 |
| 01-01 20:50 | +10 stop | HYPE | UP | 0.70 | 0.41 | -3.22 |
| 01-01 20:50 | +5 | HYPE | UP | 0.70 | open |  |
| 01-01 20:50 | +5 | ETH | UP | 0.66 | 0.78 | 0.91 |
| 01-01 20:50 | +15 | XRP | UP | 0.67 | 0.85 | 1.55 |
| 01-01 20:50 | +10 | XRP | UP | 0.67 | 0.79 | 0.92 |
| 01-01 20:49 | +10 stop | XRP | UP | 0.67 | 0.79 | 0.92 |
| 01-01 20:49 | +10 stop | ZEC | UP | 0.71 | 0.40 | -3.42 |
| 01-01 20:49 | +5 | ZEC | UP | 0.71 | 0.77 | 0.32 |
| 01-01 20:49 | +10 stop | DOGE | DOWN | 0.51 | 0.36 | -1.85 |
| 01-01 20:49 | +10 | DOGE | DOWN | 0.50 | 0.64 | 1.05 |
| 01-01 20:49 | +5 | DOGE | DOWN | 0.50 | 0.59 | 0.55 |
| 01-01 20:49 | +5 | BNB | DOWN | 0.43 | 0.56 | 0.94 |
| 01-01 20:49 | +10 stop | ETH | DOWN | 0.47 | 0.32 | -1.84 |
| 01-01 20:49 | +10 stop | ZEC | DOWN | 0.46 | 0.56 | 0.64 |
| 01-01 20:48 | +10 stop | HYPE | DOWN | 0.56 | 0.34 | -2.54 |
| 01-01 20:48 | +5 | ZEC | DOWN | 0.56 | 0.62 | 0.25 |
| 01-01 20:48 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 01-01 20:47 | +10 stop | ETH | DOWN | 0.58 | 0.69 | 0.77 |
| 01-01 20:47 | +10 stop | SOL | DOWN | 0.54 | 0.30 | -2.73 |
| 01-01 20:47 | +10 | SOL | DOWN | 0.54 | 0.75 | 1.78 |
| 01-01 20:47 | +5 | SOL | DOWN | 0.54 | 0.62 | 0.45 |
| 01-01 20:47 | +10 stop | XRP | DOWN | 0.60 | 0.43 | -2.05 |
| 01-01 20:47 | +10 stop | BNB | DOWN | 0.59 | 0.42 | -2.05 |
| 01-01 20:47 | +20 | BNB | DOWN | 0.59 | 0.86 | 2.44 |
| 01-01 20:47 | +15 | BNB | DOWN | 0.59 | 0.78 | 1.60 |
| 01-01 20:47 | +10 | BNB | DOWN | 0.60 | 0.78 | 1.50 |
| 01-01 20:47 | +5 | BNB | DOWN | 0.60 | 0.68 | 0.47 |
| 01-01 20:47 | +10 stop | BTC | DOWN | 0.56 | 0.30 | -2.93 |
