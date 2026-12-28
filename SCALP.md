# Range-Scalp Bot

*Updated Mon Dec 28 13:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104864 | 91509 | 13355 (272) | 1 | $-28032.05 | -4.2% |
| **+10¢** | 77510 | 61857 | 15653 (332) | 2 | $-26772.96 | -5.5% |
| **+15¢** | 64822 | 47999 | 16823 (416) | 2 | $-23965.62 | -5.9% |
| **+20¢** | 57695 | 39996 | 17699 (516) | 2 | $-21550.46 | -6.0% |
| **+10¢ (15¢ stop)** | 126152 | 125785 | 367 (219) | 2 | $-44598.25 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 13:31 | +10 stop | BNB | UP | 0.52 | open |  |
| 12-28 13:31 | +20 | BNB | UP | 0.52 | open |  |
| 12-28 13:31 | +15 | BNB | UP | 0.52 | open |  |
| 12-28 13:31 | +10 | BNB | UP | 0.52 | open |  |
| 12-28 13:31 | +5 | BNB | UP | 0.50 | 0.56 | 0.24 |
| 12-28 13:31 | +10 stop | NEAR | UP | 0.52 | open |  |
| 12-28 13:31 | +20 | NEAR | UP | 0.52 | open |  |
| 12-28 13:31 | +15 | NEAR | UP | 0.52 | open |  |
| 12-28 13:31 | +10 | NEAR | UP | 0.52 | open |  |
| 12-28 13:31 | +5 | NEAR | UP | 0.52 | open |  |
| 12-28 13:29 | +10 stop | XRP | DOWN | 0.65 | 0.50 | -1.84 |
| 12-28 13:29 | +10 | XRP | DOWN | 0.63 | no | 3.53 |
| 12-28 13:29 | +5 | XRP | DOWN | 0.63 | no | 3.53 |
| 12-28 13:27 | +10 stop | XRP | UP | 0.53 | 0.25 | -3.12 |
| 12-28 13:19 | +10 stop | ETH | UP | 0.68 | 0.87 | 1.66 |
| 12-28 13:19 | +10 stop | SOL | UP | 0.69 | 0.94 | 2.26 |
| 12-28 13:19 | +10 stop | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-28 13:18 | +10 stop | XRP | UP | 0.71 | 0.83 | 0.95 |
| 12-28 13:18 | +10 stop | DOGE | UP | 0.58 | 0.78 | 1.69 |
| 12-28 13:18 | +10 stop | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 12-28 13:18 | +10 | HYPE | UP | 0.67 | 0.78 | 0.81 |
| 12-28 13:18 | +5 | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 12-28 13:18 | +10 stop | SOL | DOWN | 0.66 | 0.49 | -2.04 |
| 12-28 13:18 | +20 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-28 13:18 | +15 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-28 13:18 | +10 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-28 13:18 | +5 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-28 13:17 | +10 stop | ZEC | UP | 0.68 | 0.81 | 1.03 |
| 12-28 13:17 | +10 stop | BTC | DOWN | 0.70 | 0.44 | -2.93 |
| 12-28 13:17 | +20 | BTC | DOWN | 0.70 | yes | -7.15 |
| 12-28 13:17 | +15 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-28 13:17 | +10 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-28 13:17 | +5 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-28 13:17 | +5 | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 12-28 13:16 | +10 stop | NEAR | UP | 0.54 | 0.80 | 2.30 |
| 12-28 13:16 | +20 | NEAR | UP | 0.54 | 0.80 | 2.30 |
| 12-28 13:16 | +15 | NEAR | UP | 0.54 | 0.80 | 2.30 |
| 12-28 13:16 | +10 | NEAR | UP | 0.54 | 0.80 | 2.30 |
| 12-28 13:16 | +5 | NEAR | UP | 0.54 | 0.59 | 0.15 |
| 12-28 13:16 | +10 stop | XRP | DOWN | 0.61 | 0.43 | -2.15 |
