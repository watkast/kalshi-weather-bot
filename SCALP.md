# Range-Scalp Bot

*Updated Sat Dec 12 01:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84646 | 73830 | 10816 (212) | 1 | $-22868.14 | -4.3% |
| **+10¢** | 62851 | 50191 | 12660 (265) | 2 | $-21594.01 | -5.5% |
| **+15¢** | 52611 | 38974 | 13637 (331) | 2 | $-19585.23 | -5.9% |
| **+20¢** | 46829 | 32489 | 14340 (408) | 2 | $-17646.37 | -6.0% |
| **+10¢ (15¢ stop)** | 102671 | 102388 | 283 (172) | 2 | $-37757.76 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 01:00 | +10 stop | SOL | DOWN | 0.54 | open |  |
| 12-12 01:00 | +20 | SOL | DOWN | 0.54 | open |  |
| 12-12 01:00 | +15 | SOL | DOWN | 0.54 | open |  |
| 12-12 01:00 | +10 | SOL | DOWN | 0.54 | open |  |
| 12-12 01:00 | +5 | SOL | DOWN | 0.54 | 0.59 | 0.15 |
| 12-12 01:00 | +10 stop | DOGE | DOWN | 0.54 | open |  |
| 12-12 01:00 | +20 | DOGE | DOWN | 0.56 | open |  |
| 12-12 01:00 | +15 | DOGE | DOWN | 0.57 | open |  |
| 12-12 01:00 | +10 | DOGE | DOWN | 0.57 | open |  |
| 12-12 01:00 | +5 | DOGE | DOWN | 0.57 | open |  |
| 12-12 00:58 | +10 stop | ZEC | UP | 0.43 | 0.69 | 2.27 |
| 12-12 00:58 | +5 | ZEC | UP | 0.44 | 0.69 | 2.17 |
| 12-12 00:58 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-12 00:58 | +10 | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-12 00:58 | +10 stop | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 12-12 00:58 | +10 | DOGE | UP | 0.57 | 0.68 | 0.78 |
| 12-12 00:57 | +10 stop | ZEC | UP | 0.59 | 0.71 | 0.88 |
| 12-12 00:56 | +10 stop | DOGE | DOWN | 0.61 | 0.31 | -3.32 |
| 12-12 00:56 | +5 | DOGE | DOWN | 0.59 | yes | -6.07 |
| 12-12 00:55 | +5 | SOL | DOWN | 0.70 | 0.75 | 0.21 |
| 12-12 00:55 | +10 stop | ZEC | DOWN | 0.58 | 0.41 | -2.05 |
| 12-12 00:55 | +10 stop | ZEC | UP | 0.46 | 0.61 | 1.15 |
| 12-12 00:54 | +10 stop | BTC | DOWN | 0.61 | 0.73 | 0.89 |
| 12-12 00:54 | +20 | BTC | DOWN | 0.62 | 0.83 | 1.83 |
| 12-12 00:54 | +10 | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-12 00:54 | +5 | BTC | DOWN | 0.64 | 0.73 | 0.59 |
| 12-12 00:54 | +10 stop | ETH | DOWN | 0.64 | 0.77 | 1.00 |
| 12-12 00:54 | +20 | ETH | DOWN | 0.64 | 0.88 | 2.15 |
| 12-12 00:54 | +15 | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-12 00:54 | +10 | ETH | DOWN | 0.64 | 0.77 | 1.00 |
| 12-12 00:54 | +5 | ETH | DOWN | 0.64 | 0.77 | 1.00 |
| 12-12 00:54 | +10 stop | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-12 00:54 | +20 | SOL | DOWN | 0.63 | 0.88 | 2.25 |
| 12-12 00:54 | +15 | SOL | DOWN | 0.63 | 0.78 | 1.20 |
| 12-12 00:54 | +10 | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-12 00:54 | +5 | SOL | DOWN | 0.63 | 0.69 | 0.28 |
| 12-12 00:54 | +10 stop | DOGE | UP | 0.61 | 0.43 | -2.15 |
| 12-12 00:54 | +10 stop | ZEC | DOWN | 0.62 | 0.40 | -2.54 |
| 12-12 00:51 | +10 stop | DOGE | DOWN | 0.66 | 0.48 | -2.18 |
| 12-12 00:50 | +15 | BTC | DOWN | 0.70 | 0.93 | 2.14 |
