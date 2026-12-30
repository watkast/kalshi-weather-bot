# Range-Scalp Bot

*Updated Wed Dec 30 00:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106183 | 92637 | 13546 (281) | 1 | $-28480.24 | -4.3% |
| **+10¢** | 78491 | 62611 | 15880 (350) | 1 | $-27168.72 | -5.5% |
| **+15¢** | 65635 | 48565 | 17070 (438) | 4 | $-24382.11 | -5.9% |
| **+20¢** | 58423 | 40469 | 17954 (539) | 6 | $-21921.28 | -6.0% |
| **+10¢ (15¢ stop)** | 127767 | 127386 | 381 (229) | 0 | $-45269.73 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 00:02 | +10 stop | BNB | UP | 0.60 | 0.73 | 0.99 |
| 12-30 00:02 | +20 | BNB | UP | 0.60 | open |  |
| 12-30 00:02 | +15 | BNB | UP | 0.60 | open |  |
| 12-30 00:02 | +10 | BNB | UP | 0.60 | 0.73 | 0.99 |
| 12-30 00:02 | +5 | BNB | UP | 0.60 | 0.73 | 0.99 |
| 12-30 00:02 | +10 stop | HYPE | UP | 0.58 | 0.73 | 1.18 |
| 12-30 00:02 | +20 | HYPE | UP | 0.58 | 0.79 | 1.80 |
| 12-30 00:02 | +15 | HYPE | UP | 0.58 | 0.73 | 1.18 |
| 12-30 00:02 | +10 | HYPE | UP | 0.58 | 0.73 | 1.18 |
| 12-30 00:02 | +5 | HYPE | UP | 0.58 | 0.67 | 0.56 |
| 12-30 00:01 | +10 stop | DOGE | UP | 0.61 | 0.74 | 0.99 |
| 12-30 00:01 | +20 | DOGE | UP | 0.61 | open |  |
| 12-30 00:01 | +15 | DOGE | UP | 0.61 | open |  |
| 12-30 00:01 | +10 | DOGE | UP | 0.61 | 0.74 | 0.99 |
| 12-30 00:01 | +5 | DOGE | UP | 0.61 | 0.74 | 0.99 |
| 12-30 00:01 | +10 stop | ETH | UP | 0.64 | 0.75 | 0.79 |
| 12-30 00:01 | +20 | ETH | UP | 0.64 | open |  |
| 12-30 00:01 | +15 | ETH | UP | 0.64 | 0.80 | 1.31 |
| 12-30 00:01 | +10 | ETH | UP | 0.64 | 0.75 | 0.79 |
| 12-30 00:01 | +5 | ETH | UP | 0.64 | 0.75 | 0.79 |
| 12-30 00:01 | +10 stop | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-30 00:01 | +20 | BTC | UP | 0.70 | open |  |
| 12-30 00:01 | +15 | BTC | UP | 0.70 | 0.89 | 1.68 |
| 12-30 00:01 | +10 | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-30 00:01 | +5 | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-30 00:01 | +10 stop | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-30 00:01 | +20 | XRP | UP | 0.65 | open |  |
| 12-30 00:01 | +15 | XRP | UP | 0.65 | open |  |
| 12-30 00:01 | +10 | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-30 00:01 | +5 | XRP | UP | 0.65 | 0.72 | 0.39 |
| 12-30 00:01 | +10 stop | ZEC | DOWN | 0.60 | 0.44 | -1.95 |
| 12-30 00:01 | +20 | ZEC | DOWN | 0.60 | open |  |
| 12-30 00:01 | +15 | ZEC | DOWN | 0.60 | open |  |
| 12-30 00:01 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-30 00:01 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-29 23:58 | +10 stop | SOL | DOWN | 0.38 | 0.60 | 1.86 |
| 12-29 23:58 | +5 | SOL | DOWN | 0.49 | 0.60 | 0.75 |
| 12-29 23:57 | +10 stop | SOL | DOWN | 0.51 | 0.65 | 1.06 |
| 12-29 23:57 | +5 | SOL | DOWN | 0.52 | 0.59 | 0.35 |
| 12-29 23:56 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
