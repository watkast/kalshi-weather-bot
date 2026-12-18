# Range-Scalp Bot

*Updated Fri Dec 18 13:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89970 | 78472 | 11498 (233) | 1 | $-24226.69 | -4.3% |
| **+10¢** | 66737 | 53296 | 13441 (289) | 2 | $-22750.08 | -5.4% |
| **+15¢** | 55868 | 41408 | 14460 (366) | 4 | $-20411.61 | -5.8% |
| **+20¢** | 49712 | 34506 | 15206 (449) | 3 | $-18345.86 | -5.9% |
| **+10¢ (15¢ stop)** | 108863 | 108556 | 307 (187) | 0 | $-39509.06 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 13:37 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-18 13:37 | +10 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-18 13:37 | +5 | BTC | DOWN | 0.65 | 0.73 | 0.50 |
| 12-18 13:35 | +5 | DOGE | DOWN | 0.64 | 0.70 | 0.29 |
| 12-18 13:35 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-18 13:35 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-18 13:35 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-18 13:34 | +10 stop | DOGE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-18 13:34 | +10 stop | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-18 13:34 | +10 | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-18 13:34 | +10 stop | ETH | DOWN | 0.69 | 0.81 | 0.89 |
| 12-18 13:34 | +10 | ETH | DOWN | 0.70 | 0.81 | 0.88 |
| 12-18 13:34 | +10 stop | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-18 13:34 | +20 | XRP | DOWN | 0.68 | 0.89 | 1.87 |
| 12-18 13:34 | +15 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-18 13:34 | +10 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-18 13:34 | +5 | XRP | DOWN | 0.68 | 0.75 | 0.40 |
| 12-18 13:34 | +10 stop | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-18 13:34 | +5 | DOGE | DOWN | 0.58 | 0.63 | 0.15 |
| 12-18 13:34 | +5 | BTC | DOWN | 0.61 | 0.70 | 0.58 |
| 12-18 13:33 | +15 | NEAR | DOWN | 0.71 | open |  |
| 12-18 13:33 | +5 | NEAR | DOWN | 0.71 | 0.78 | 0.42 |
| 12-18 13:33 | +5 | ETH | DOWN | 0.70 | 0.79 | 0.63 |
| 12-18 13:32 | +10 stop | SOL | UP | 0.60 | 0.45 | -1.85 |
| 12-18 13:32 | +10 | SOL | UP | 0.61 | open |  |
| 12-18 13:32 | +5 | SOL | UP | 0.61 | open |  |
| 12-18 13:32 | +10 stop | DOGE | UP | 0.54 | 0.37 | -2.05 |
| 12-18 13:32 | +20 | DOGE | UP | 0.54 | open |  |
| 12-18 13:32 | +15 | DOGE | UP | 0.54 | open |  |
| 12-18 13:32 | +10 | DOGE | UP | 0.54 | open |  |
| 12-18 13:32 | +5 | DOGE | UP | 0.54 | 0.59 | 0.15 |
| 12-18 13:32 | +10 stop | BTC | DOWN | 0.49 | 0.60 | 0.75 |
| 12-18 13:32 | +20 | BTC | DOWN | 0.49 | 0.70 | 1.77 |
| 12-18 13:32 | +15 | BTC | DOWN | 0.49 | 0.70 | 1.77 |
| 12-18 13:32 | +10 | BTC | DOWN | 0.49 | 0.60 | 0.75 |
| 12-18 13:32 | +5 | BTC | DOWN | 0.49 | 0.56 | 0.34 |
| 12-18 13:32 | +10 stop | ETH | DOWN | 0.50 | 0.61 | 0.75 |
| 12-18 13:32 | +20 | ETH | DOWN | 0.50 | 0.71 | 1.77 |
| 12-18 13:32 | +15 | ETH | DOWN | 0.50 | 0.71 | 1.77 |
| 12-18 13:32 | +10 | ETH | DOWN | 0.50 | 0.61 | 0.76 |
