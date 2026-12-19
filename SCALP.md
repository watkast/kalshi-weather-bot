# Range-Scalp Bot

*Updated Sat Dec 19 01:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90797 | 79210 | 11587 (235) | 3 | $-24333.09 | -4.3% |
| **+10¢** | 67325 | 53771 | 13554 (292) | 3 | $-22888.86 | -5.4% |
| **+15¢** | 56369 | 41780 | 14589 (373) | 3 | $-20533.60 | -5.8% |
| **+20¢** | 50156 | 34819 | 15337 (457) | 3 | $-18414.00 | -5.9% |
| **+10¢ (15¢ stop)** | 109807 | 109498 | 309 (188) | 0 | $-39837.89 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 01:34 | +10 | BNB | UP | 0.68 | 0.79 | 0.82 |
| 12-19 01:34 | +5 | HYPE | UP | 0.65 | 0.72 | 0.39 |
| 12-19 01:34 | +10 stop | BTC | UP | 0.59 | 0.92 | 3.08 |
| 12-19 01:34 | +5 | BNB | UP | 0.63 | 0.79 | 1.31 |
| 12-19 01:34 | +10 stop | HYPE | UP | 0.63 | 0.86 | 2.04 |
| 12-19 01:34 | +5 | ETH | DOWN | 0.67 | open |  |
| 12-19 01:34 | +10 stop | ZEC | DOWN | 0.67 | 0.27 | -4.30 |
| 12-19 01:34 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-19 01:33 | +10 stop | HYPE | DOWN | 0.52 | 0.66 | 1.02 |
| 12-19 01:32 | +5 | NEAR | UP | 0.67 | 0.76 | 0.58 |
| 12-19 01:32 | +10 stop | XRP | UP | 0.71 | 0.93 | 2.04 |
| 12-19 01:32 | +10 | XRP | UP | 0.70 | 0.93 | 2.14 |
| 12-19 01:32 | +5 | XRP | UP | 0.69 | 0.74 | 0.21 |
| 12-19 01:32 | +5 | DOGE | UP | 0.65 | 0.72 | 0.39 |
| 12-19 01:31 | +10 stop | BTC | DOWN | 0.56 | 0.38 | -2.15 |
| 12-19 01:31 | +20 | BTC | DOWN | 0.56 | open |  |
| 12-19 01:31 | +15 | BTC | DOWN | 0.57 | open |  |
| 12-19 01:31 | +10 | BTC | DOWN | 0.57 | open |  |
| 12-19 01:31 | +5 | BTC | DOWN | 0.57 | open |  |
| 12-19 01:31 | +10 stop | ETH | DOWN | 0.67 | 0.45 | -2.54 |
| 12-19 01:31 | +20 | ETH | DOWN | 0.67 | open |  |
| 12-19 01:31 | +15 | ETH | DOWN | 0.67 | open |  |
| 12-19 01:31 | +10 | ETH | DOWN | 0.67 | open |  |
| 12-19 01:31 | +5 | ETH | DOWN | 0.67 | 0.73 | 0.30 |
| 12-19 01:30 | +10 stop | SOL | DOWN | 0.59 | 0.22 | -4.00 |
| 12-19 01:30 | +20 | SOL | DOWN | 0.59 | open |  |
| 12-19 01:30 | +15 | SOL | DOWN | 0.59 | open |  |
| 12-19 01:30 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-19 01:30 | +5 | SOL | DOWN | 0.59 | 0.67 | 0.47 |
| 12-19 01:30 | +10 stop | BNB | UP | 0.51 | 0.67 | 1.26 |
| 12-19 01:30 | +20 | BNB | UP | 0.51 | 0.79 | 2.50 |
| 12-19 01:30 | +15 | BNB | UP | 0.51 | 0.67 | 1.26 |
| 12-19 01:30 | +10 | BNB | UP | 0.49 | 0.60 | 0.75 |
| 12-19 01:30 | +5 | BNB | UP | 0.49 | 0.55 | 0.24 |
| 12-19 01:30 | +10 stop | HYPE | UP | 0.54 | 0.37 | -2.05 |
| 12-19 01:30 | +20 | HYPE | UP | 0.54 | 0.86 | 2.93 |
| 12-19 01:30 | +15 | HYPE | UP | 0.54 | 0.72 | 1.47 |
| 12-19 01:30 | +10 | HYPE | UP | 0.54 | 0.64 | 0.65 |
| 12-19 01:30 | +5 | HYPE | UP | 0.54 | 0.61 | 0.35 |
| 12-19 01:30 | +10 stop | XRP | UP | 0.55 | 0.66 | 0.76 |
