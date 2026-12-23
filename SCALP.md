# Range-Scalp Bot

*Updated Wed Dec 23 15:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97480 | 85039 | 12441 (251) | 4 | $-26226.08 | -4.3% |
| **+10¢** | 72153 | 57591 | 14562 (307) | 5 | $-24888.61 | -5.5% |
| **+15¢** | 60405 | 44744 | 15661 (391) | 5 | $-22273.24 | -5.9% |
| **+20¢** | 53710 | 37237 | 16473 (483) | 6 | $-20084.02 | -6.0% |
| **+10¢ (15¢ stop)** | 117589 | 117247 | 342 (203) | 2 | $-42346.45 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 15:11 | +10 stop | BTC | UP | 0.61 | open |  |
| 12-23 15:10 | +5 | BTC | UP | 0.60 | open |  |
| 12-23 15:09 | +10 stop | SOL | DOWN | 0.62 | 0.75 | 0.99 |
| 12-23 15:08 | +20 | BTC | UP | 0.69 | open |  |
| 12-23 15:08 | +15 | BTC | UP | 0.69 | open |  |
| 12-23 15:08 | +10 | BTC | UP | 0.69 | open |  |
| 12-23 15:08 | +5 | BTC | UP | 0.69 | 0.74 | 0.21 |
| 12-23 15:08 | +10 stop | DOGE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-23 15:08 | +10 stop | BTC | UP | 0.71 | 0.56 | -1.83 |
| 12-23 15:07 | +10 stop | HYPE | UP | 0.64 | 0.76 | 0.90 |
| 12-23 15:07 | +20 | HYPE | UP | 0.63 | open |  |
| 12-23 15:07 | +15 | HYPE | UP | 0.63 | 0.82 | 1.62 |
| 12-23 15:07 | +10 | HYPE | UP | 0.63 | 0.76 | 1.00 |
| 12-23 15:07 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-23 15:06 | +10 stop | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 12-23 15:06 | +10 stop | NEAR | UP | 0.71 | open |  |
| 12-23 15:06 | +20 | NEAR | UP | 0.71 | open |  |
| 12-23 15:06 | +15 | NEAR | UP | 0.71 | open |  |
| 12-23 15:06 | +10 | NEAR | UP | 0.71 | open |  |
| 12-23 15:06 | +5 | NEAR | UP | 0.71 | 0.78 | 0.42 |
| 12-23 15:05 | +10 stop | SOL | UP | 0.70 | 0.54 | -1.93 |
| 12-23 15:05 | +20 | SOL | UP | 0.70 | open |  |
| 12-23 15:05 | +15 | SOL | UP | 0.71 | open |  |
| 12-23 15:05 | +10 | SOL | UP | 0.71 | open |  |
| 12-23 15:05 | +5 | SOL | UP | 0.71 | open |  |
| 12-23 15:04 | +10 stop | DOGE | UP | 0.64 | 0.49 | -1.85 |
| 12-23 15:04 | +20 | DOGE | UP | 0.64 | open |  |
| 12-23 15:04 | +15 | DOGE | UP | 0.64 | open |  |
| 12-23 15:04 | +10 | DOGE | UP | 0.64 | open |  |
| 12-23 15:04 | +5 | DOGE | UP | 0.64 | open |  |
| 12-23 15:04 | +10 stop | XRP | UP | 0.65 | 0.49 | -1.94 |
| 12-23 15:04 | +20 | XRP | UP | 0.65 | open |  |
| 12-23 15:04 | +15 | XRP | UP | 0.66 | open |  |
| 12-23 15:04 | +10 | XRP | UP | 0.66 | open |  |
| 12-23 15:04 | +5 | XRP | UP | 0.66 | open |  |
| 12-23 14:58 | +10 stop | SOL | UP | 0.22 | 0.56 | 3.09 |
| 12-23 14:57 | +10 stop | HYPE | DOWN | 0.45 | 0.58 | 0.94 |
| 12-23 14:57 | +10 | HYPE | DOWN | 0.45 | 0.58 | 0.94 |
| 12-23 14:57 | +5 | HYPE | DOWN | 0.45 | 0.58 | 0.94 |
| 12-23 14:56 | +10 stop | XRP | DOWN | 0.53 | 0.94 | 3.86 |
