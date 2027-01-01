# Range-Scalp Bot

*Updated Fri Jan 01 03:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109083 | 95156 | 13927 (291) | 2 | $-29316.99 | -4.3% |
| **+10¢** | 80629 | 64306 | 16323 (362) | 2 | $-27952.12 | -5.5% |
| **+15¢** | 67408 | 49856 | 17552 (457) | 3 | $-25138.42 | -5.9% |
| **+20¢** | 59975 | 41525 | 18450 (560) | 3 | $-22554.69 | -6.0% |
| **+10¢ (15¢ stop)** | 131129 | 130733 | 396 (239) | 0 | $-46347.03 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 03:12 | +10 stop | ETH | DOWN | 0.48 | 0.63 | 1.15 |
| 01-01 03:12 | +10 | ETH | DOWN | 0.49 | 0.63 | 1.05 |
| 01-01 03:12 | +5 | ETH | DOWN | 0.50 | 0.63 | 0.95 |
| 01-01 03:11 | +10 stop | NEAR | UP | 0.44 | 0.54 | 0.64 |
| 01-01 03:11 | +5 | NEAR | UP | 0.44 | 0.54 | 0.64 |
| 01-01 03:11 | +10 | ETH | UP | 0.48 | 0.61 | 0.95 |
| 01-01 03:11 | +5 | ETH | UP | 0.48 | 0.61 | 0.95 |
| 01-01 03:10 | +10 stop | ZEC | UP | 0.56 | 0.79 | 2.00 |
| 01-01 03:10 | +10 stop | SOL | UP | 0.51 | 0.29 | -2.53 |
| 01-01 03:09 | +10 stop | SOL | DOWN | 0.60 | 0.44 | -1.95 |
| 01-01 03:09 | +10 stop | ETH | UP | 0.70 | 0.44 | -2.93 |
| 01-01 03:09 | +5 | ETH | UP | 0.70 | 0.75 | 0.21 |
| 01-01 03:08 | +10 stop | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 01-01 03:08 | +20 | SOL | UP | 0.68 | open |  |
| 01-01 03:08 | +15 | SOL | UP | 0.68 | open |  |
| 01-01 03:08 | +10 | SOL | UP | 0.67 | open |  |
| 01-01 03:08 | +5 | SOL | UP | 0.67 | open |  |
| 01-01 03:06 | +10 stop | BTC | UP | 0.67 | 0.81 | 1.13 |
| 01-01 03:06 | +10 | BTC | UP | 0.67 | 0.81 | 1.13 |
| 01-01 03:06 | +10 stop | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 01-01 03:06 | +5 | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 01-01 03:05 | +5 | BTC | UP | 0.67 | 0.81 | 1.13 |
| 01-01 03:05 | +10 stop | ETH | UP | 0.67 | 0.78 | 0.81 |
| 01-01 03:05 | +10 stop | SOL | UP | 0.71 | 0.44 | -3.03 |
| 01-01 03:05 | +10 stop | HYPE | DOWN | 0.62 | 0.41 | -2.44 |
| 01-01 03:04 | +10 stop | BTC | UP | 0.57 | 0.68 | 0.76 |
| 01-01 03:04 | +20 | BTC | UP | 0.57 | 0.81 | 2.11 |
| 01-01 03:04 | +15 | BTC | UP | 0.57 | 0.81 | 2.11 |
| 01-01 03:04 | +10 | BTC | UP | 0.58 | 0.68 | 0.66 |
| 01-01 03:04 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 01-01 03:04 | +10 stop | ZEC | UP | 0.56 | 0.77 | 1.79 |
| 01-01 03:04 | +15 | SOL | UP | 0.55 | 0.72 | 1.37 |
| 01-01 03:03 | +20 | ETH | UP | 0.71 | open |  |
| 01-01 03:03 | +5 | ETH | UP | 0.71 | 0.78 | 0.42 |
| 01-01 03:02 | +10 stop | SOL | UP | 0.66 | 0.43 | -2.64 |
| 01-01 03:02 | +10 | SOL | UP | 0.66 | 0.76 | 0.71 |
| 01-01 03:02 | +5 | SOL | UP | 0.66 | 0.72 | 0.29 |
| 01-01 03:02 | +10 stop | ETH | UP | 0.69 | 0.50 | -2.23 |
| 01-01 03:02 | +15 | ETH | UP | 0.69 | open |  |
| 01-01 03:02 | +10 | ETH | UP | 0.69 | 0.79 | 0.73 |
