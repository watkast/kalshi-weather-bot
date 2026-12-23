# Range-Scalp Bot

*Updated Wed Dec 23 13:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97344 | 84916 | 12428 (251) | 3 | $-26218.91 | -4.3% |
| **+10¢** | 72056 | 57513 | 14543 (307) | 3 | $-24855.33 | -5.5% |
| **+15¢** | 60323 | 44681 | 15642 (391) | 3 | $-22259.41 | -5.9% |
| **+20¢** | 53635 | 37182 | 16453 (483) | 4 | $-20079.37 | -6.0% |
| **+10¢ (15¢ stop)** | 117431 | 117089 | 342 (203) | 2 | $-42306.23 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 13:08 | +5 | NEAR | UP | 0.54 | open |  |
| 12-23 13:07 | +10 stop | HYPE | UP | 0.61 | open |  |
| 12-23 13:07 | +20 | HYPE | UP | 0.61 | open |  |
| 12-23 13:07 | +15 | HYPE | UP | 0.59 | open |  |
| 12-23 13:07 | +10 | HYPE | UP | 0.59 | open |  |
| 12-23 13:07 | +10 stop | NEAR | UP | 0.57 | open |  |
| 12-23 13:07 | +5 | NEAR | UP | 0.57 | 0.65 | 0.46 |
| 12-23 13:05 | +10 stop | SOL | UP | 0.67 | 0.79 | 0.92 |
| 12-23 13:05 | +15 | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-23 13:05 | +10 | SOL | UP | 0.67 | 0.79 | 0.92 |
| 12-23 13:05 | +5 | SOL | UP | 0.67 | 0.73 | 0.30 |
| 12-23 13:04 | +5 | DOGE | UP | 0.69 | 0.74 | 0.21 |
| 12-23 13:03 | +5 | ETH | UP | 0.66 | 0.73 | 0.40 |
| 12-23 13:03 | +10 stop | HYPE | DOWN | 0.60 | 0.44 | -1.95 |
| 12-23 13:03 | +5 | HYPE | DOWN | 0.60 | open |  |
| 12-23 13:03 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-23 13:03 | +10 stop | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-23 13:03 | +10 | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-23 13:03 | +5 | BTC | UP | 0.63 | 0.72 | 0.58 |
| 12-23 13:03 | +10 stop | XRP | DOWN | 0.57 | 0.41 | -1.95 |
| 12-23 13:03 | +20 | XRP | DOWN | 0.58 | open |  |
| 12-23 13:03 | +15 | XRP | DOWN | 0.58 | open |  |
| 12-23 13:03 | +10 | XRP | DOWN | 0.58 | open |  |
| 12-23 13:03 | +5 | XRP | DOWN | 0.58 | open |  |
| 12-23 13:02 | +10 stop | DOGE | UP | 0.57 | 0.72 | 1.17 |
| 12-23 13:02 | +20 | DOGE | UP | 0.57 | 0.81 | 2.11 |
| 12-23 13:02 | +15 | DOGE | UP | 0.57 | 0.72 | 1.17 |
| 12-23 13:02 | +10 | DOGE | UP | 0.57 | 0.72 | 1.17 |
| 12-23 13:02 | +5 | DOGE | UP | 0.57 | 0.66 | 0.56 |
| 12-23 13:02 | +5 | HYPE | DOWN | 0.58 | 0.67 | 0.56 |
| 12-23 13:02 | +10 stop | ZEC | UP | 0.64 | 0.78 | 1.10 |
| 12-23 13:02 | +20 | ZEC | UP | 0.64 | 0.88 | 2.15 |
| 12-23 13:02 | +15 | ZEC | UP | 0.63 | 0.78 | 1.20 |
| 12-23 13:02 | +10 | ZEC | UP | 0.63 | 0.78 | 1.20 |
| 12-23 13:02 | +5 | ZEC | UP | 0.63 | 0.69 | 0.28 |
| 12-23 13:02 | +10 stop | ETH | UP | 0.63 | 0.73 | 0.69 |
| 12-23 13:02 | +20 | ETH | UP | 0.63 | 0.86 | 2.04 |
| 12-23 13:02 | +15 | ETH | UP | 0.63 | 0.81 | 1.52 |
| 12-23 13:02 | +10 | ETH | UP | 0.63 | 0.73 | 0.69 |
| 12-23 13:02 | +5 | ETH | UP | 0.63 | 0.69 | 0.28 |
