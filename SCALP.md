# Range-Scalp Bot

*Updated Fri Jan 01 19:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109748 | 95743 | 14005 (291) | 4 | $-29486.02 | -4.3% |
| **+10¢** | 81139 | 64726 | 16413 (362) | 4 | $-28062.56 | -5.5% |
| **+15¢** | 67837 | 50192 | 17645 (457) | 4 | $-25199.12 | -5.9% |
| **+20¢** | 60364 | 41819 | 18545 (560) | 4 | $-22541.38 | -6.0% |
| **+10¢ (15¢ stop)** | 131900 | 131504 | 396 (239) | 3 | $-46416.15 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 19:04 | +10 stop | SOL | DOWN | 0.68 | open |  |
| 01-01 19:04 | +15 | SOL | DOWN | 0.68 | open |  |
| 01-01 19:04 | +10 | SOL | DOWN | 0.68 | open |  |
| 01-01 19:04 | +5 | SOL | DOWN | 0.68 | open |  |
| 01-01 19:04 | +10 stop | NEAR | UP | 0.62 | open |  |
| 01-01 19:03 | +5 | XRP | UP | 0.71 | open |  |
| 01-01 19:03 | +10 stop | DOGE | DOWN | 0.62 | open |  |
| 01-01 19:03 | +5 | DOGE | DOWN | 0.62 | open |  |
| 01-01 19:03 | +10 stop | XRP | DOWN | 0.56 | 0.33 | -2.64 |
| 01-01 19:03 | +20 | XRP | DOWN | 0.56 | open |  |
| 01-01 19:03 | +15 | XRP | DOWN | 0.56 | open |  |
| 01-01 19:03 | +10 | XRP | DOWN | 0.56 | open |  |
| 01-01 19:03 | +5 | XRP | DOWN | 0.56 | 0.63 | 0.35 |
| 01-01 19:01 | +10 stop | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 01-01 19:01 | +20 | DOGE | DOWN | 0.57 | open |  |
| 01-01 19:01 | +15 | DOGE | DOWN | 0.59 | open |  |
| 01-01 19:01 | +10 | DOGE | DOWN | 0.59 | open |  |
| 01-01 19:01 | +5 | DOGE | DOWN | 0.59 | 0.68 | 0.57 |
| 01-01 19:01 | +10 stop | NEAR | DOWN | 0.63 | 0.48 | -1.85 |
| 01-01 19:01 | +20 | NEAR | DOWN | 0.63 | open |  |
| 01-01 19:01 | +15 | NEAR | DOWN | 0.63 | open |  |
| 01-01 19:01 | +10 | NEAR | DOWN | 0.63 | open |  |
| 01-01 19:01 | +5 | NEAR | DOWN | 0.65 | open |  |
| 01-01 19:01 | +10 stop | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 01-01 19:01 | +20 | SOL | DOWN | 0.65 | open |  |
| 01-01 19:01 | +15 | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 01-01 19:01 | +10 | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 01-01 19:01 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 01-01 19:00 | +10 stop | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 01-01 19:00 | +20 | BTC | DOWN | 0.58 | 0.78 | 1.69 |
| 01-01 19:00 | +15 | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 01-01 19:00 | +10 | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 01-01 19:00 | +5 | BTC | DOWN | 0.58 | 0.67 | 0.56 |
| 01-01 18:56 | +10 stop | BTC | DOWN | 0.71 | 0.89 | 1.58 |
| 01-01 18:56 | +15 | BTC | DOWN | 0.71 | 0.89 | 1.58 |
| 01-01 18:56 | +10 | BTC | DOWN | 0.71 | 0.89 | 1.58 |
| 01-01 18:56 | +5 | BTC | DOWN | 0.71 | 0.76 | 0.22 |
| 01-01 18:55 | +10 stop | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 01-01 18:55 | +20 | ETH | DOWN | 0.70 | 0.92 | 2.01 |
| 01-01 18:55 | +15 | ETH | DOWN | 0.70 | 0.92 | 2.01 |
