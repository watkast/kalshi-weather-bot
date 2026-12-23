# Range-Scalp Bot

*Updated Wed Dec 23 07:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97099 | 84695 | 12404 (251) | 3 | $-26190.36 | -4.3% |
| **+10¢** | 71874 | 57359 | 14515 (307) | 5 | $-24839.58 | -5.5% |
| **+15¢** | 60162 | 44548 | 15614 (391) | 7 | $-22292.28 | -5.9% |
| **+20¢** | 53495 | 37071 | 16424 (482) | 7 | $-20143.59 | -6.0% |
| **+10¢ (15¢ stop)** | 117146 | 116804 | 342 (203) | 5 | $-42236.49 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 07:04 | +10 stop | BTC | UP | 0.68 | open |  |
| 12-23 07:02 | +10 stop | BNB | UP | 0.65 | 0.77 | 0.91 |
| 12-23 07:02 | +20 | BNB | UP | 0.65 | open |  |
| 12-23 07:02 | +15 | BNB | UP | 0.65 | open |  |
| 12-23 07:02 | +10 | BNB | UP | 0.65 | 0.77 | 0.91 |
| 12-23 07:02 | +5 | BNB | UP | 0.64 | 0.77 | 1.00 |
| 12-23 07:02 | +10 stop | SOL | UP | 0.65 | open |  |
| 12-23 07:02 | +20 | SOL | UP | 0.65 | open |  |
| 12-23 07:02 | +15 | SOL | UP | 0.65 | open |  |
| 12-23 07:02 | +10 | SOL | UP | 0.65 | open |  |
| 12-23 07:02 | +5 | SOL | UP | 0.65 | 0.70 | 0.19 |
| 12-23 07:02 | +10 stop | XRP | UP | 0.66 | open |  |
| 12-23 07:02 | +20 | XRP | UP | 0.66 | open |  |
| 12-23 07:02 | +15 | XRP | UP | 0.66 | open |  |
| 12-23 07:02 | +10 | XRP | UP | 0.66 | open |  |
| 12-23 07:02 | +5 | XRP | UP | 0.66 | open |  |
| 12-23 07:02 | +10 stop | HYPE | UP | 0.67 | 0.79 | 0.92 |
| 12-23 07:02 | +20 | HYPE | UP | 0.67 | open |  |
| 12-23 07:02 | +15 | HYPE | UP | 0.66 | open |  |
| 12-23 07:02 | +10 | HYPE | UP | 0.66 | 0.79 | 1.02 |
| 12-23 07:02 | +5 | HYPE | UP | 0.67 | 0.72 | 0.19 |
| 12-23 07:01 | +10 stop | NEAR | UP | 0.65 | open |  |
| 12-23 07:01 | +20 | NEAR | UP | 0.65 | open |  |
| 12-23 07:01 | +15 | NEAR | UP | 0.65 | open |  |
| 12-23 07:01 | +10 | NEAR | UP | 0.65 | open |  |
| 12-23 07:01 | +5 | NEAR | UP | 0.65 | 0.71 | 0.29 |
| 12-23 07:01 | +10 stop | DOGE | UP | 0.65 | open |  |
| 12-23 07:01 | +20 | DOGE | UP | 0.65 | open |  |
| 12-23 07:01 | +15 | DOGE | UP | 0.66 | open |  |
| 12-23 07:01 | +10 | DOGE | UP | 0.66 | open |  |
| 12-23 07:01 | +5 | DOGE | UP | 0.66 | open |  |
| 12-23 07:01 | +10 stop | BTC | UP | 0.71 | 0.52 | -2.23 |
| 12-23 07:01 | +20 | BTC | UP | 0.71 | open |  |
| 12-23 07:01 | +15 | BTC | UP | 0.71 | open |  |
| 12-23 07:01 | +10 | BTC | UP | 0.71 | open |  |
| 12-23 07:01 | +5 | BTC | UP | 0.71 | open |  |
| 12-23 06:57 | +10 stop | DOGE | DOWN | 0.66 | 0.37 | -3.23 |
| 12-23 06:57 | +10 stop | NEAR | UP | 0.54 | 0.76 | 1.94 |
| 12-23 06:56 | +10 stop | DOGE | UP | 0.70 | 0.43 | -3.03 |
| 12-23 06:56 | +20 | DOGE | UP | 0.70 | 0.94 | 2.23 |
