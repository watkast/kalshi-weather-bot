# Range-Scalp Bot

*Updated Wed Dec 09 21:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83348 | 72675 | 10673 (200) | 1 | $-22741.24 | -4.3% |
| **+10¢** | 61904 | 49407 | 12497 (252) | 1 | $-21574.38 | -5.5% |
| **+15¢** | 51842 | 38391 | 13451 (316) | 1 | $-19516.40 | -6.0% |
| **+20¢** | 46154 | 32005 | 14149 (391) | 1 | $-17671.48 | -6.1% |
| **+10¢ (15¢ stop)** | 101210 | 100940 | 270 (162) | 0 | $-37474.54 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 21:56 | +10 stop | XRP | UP | 0.52 | 0.66 | 1.06 |
| 12-09 21:54 | +10 stop | NEAR | DOWN | 0.62 | 0.76 | 1.10 |
| 12-09 21:54 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.72 |
| 12-09 21:54 | +5 | DOGE | DOWN | 0.70 | 0.78 | 0.52 |
| 12-09 21:53 | +10 stop | XRP | UP | 0.67 | 0.52 | -1.84 |
| 12-09 21:53 | +15 | XRP | UP | 0.67 | 0.82 | 1.23 |
| 12-09 21:53 | +10 | XRP | UP | 0.69 | 0.82 | 1.04 |
| 12-09 21:53 | +5 | XRP | UP | 0.69 | 0.82 | 1.04 |
| 12-09 21:52 | +10 stop | DOGE | UP | 0.51 | 0.33 | -2.14 |
| 12-09 21:52 | +10 stop | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-09 21:52 | +10 | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-09 21:52 | +5 | ETH | DOWN | 0.70 | 0.76 | 0.32 |
| 12-09 21:52 | +10 stop | NEAR | UP | 0.63 | 0.41 | -2.54 |
| 12-09 21:52 | +20 | NEAR | UP | 0.63 | open |  |
| 12-09 21:52 | +15 | NEAR | UP | 0.63 | open |  |
| 12-09 21:52 | +10 | NEAR | UP | 0.61 | open |  |
| 12-09 21:52 | +5 | NEAR | UP | 0.63 | open |  |
| 12-09 21:51 | +5 | XRP | UP | 0.62 | 0.67 | 0.17 |
| 12-09 21:51 | +5 | BTC | DOWN | 0.67 | 0.74 | 0.40 |
| 12-09 21:50 | +5 | DOGE | DOWN | 0.55 | 0.62 | 0.35 |
| 12-09 21:50 | +10 stop | SOL | DOWN | 0.63 | 0.77 | 1.10 |
| 12-09 21:50 | +20 | SOL | DOWN | 0.63 | 0.84 | 1.83 |
| 12-09 21:50 | +15 | SOL | DOWN | 0.63 | 0.84 | 1.83 |
| 12-09 21:50 | +10 | SOL | DOWN | 0.63 | 0.77 | 1.10 |
| 12-09 21:50 | +5 | SOL | DOWN | 0.63 | 0.77 | 1.10 |
| 12-09 21:50 | +10 stop | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-09 21:50 | +20 | ZEC | UP | 0.58 | 0.82 | 2.11 |
| 12-09 21:50 | +15 | ZEC | UP | 0.58 | 0.73 | 1.18 |
| 12-09 21:50 | +10 | ZEC | UP | 0.58 | 0.70 | 0.87 |
| 12-09 21:50 | +5 | ZEC | UP | 0.59 | 0.67 | 0.47 |
| 12-09 21:50 | +10 stop | XRP | UP | 0.55 | 0.67 | 0.86 |
| 12-09 21:50 | +20 | XRP | UP | 0.55 | 0.82 | 2.41 |
| 12-09 21:50 | +15 | XRP | UP | 0.55 | 0.73 | 1.48 |
| 12-09 21:50 | +10 | XRP | UP | 0.55 | 0.67 | 0.86 |
| 12-09 21:50 | +5 | XRP | UP | 0.55 | 0.60 | 0.15 |
| 12-09 21:49 | +10 stop | DOGE | DOWN | 0.61 | 0.39 | -2.54 |
| 12-09 21:49 | +20 | DOGE | DOWN | 0.61 | 0.92 | 2.82 |
| 12-09 21:49 | +15 | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-09 21:49 | +10 | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-09 21:49 | +5 | DOGE | DOWN | 0.58 | 0.63 | 0.15 |
