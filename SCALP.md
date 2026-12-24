# Range-Scalp Bot

*Updated Thu Dec 24 14:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98822 | 86223 | 12599 (253) | 1 | $-26512.07 | -4.3% |
| **+10¢** | 73126 | 58367 | 14759 (309) | 1 | $-25223.70 | -5.5% |
| **+15¢** | 61216 | 45352 | 15864 (393) | 1 | $-22519.54 | -5.9% |
| **+20¢** | 54434 | 37743 | 16691 (487) | 1 | $-20324.91 | -6.0% |
| **+10¢ (15¢ stop)** | 119147 | 118804 | 343 (203) | 0 | $-42817.62 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 14:11 | +10 stop | NEAR | DOWN | 0.70 | 0.84 | 1.15 |
| 12-24 14:11 | +20 | NEAR | DOWN | 0.70 | 0.92 | 1.99 |
| 12-24 14:11 | +15 | NEAR | DOWN | 0.70 | 0.87 | 1.47 |
| 12-24 14:11 | +10 | NEAR | DOWN | 0.70 | 0.84 | 1.15 |
| 12-24 14:11 | +5 | NEAR | DOWN | 0.70 | 0.78 | 0.52 |
| 12-24 14:10 | +10 stop | DOGE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-24 14:10 | +20 | DOGE | DOWN | 0.61 | 0.84 | 2.03 |
| 12-24 14:10 | +15 | DOGE | DOWN | 0.61 | 0.80 | 1.61 |
| 12-24 14:10 | +10 | DOGE | DOWN | 0.61 | 0.80 | 1.61 |
| 12-24 14:10 | +5 | DOGE | DOWN | 0.61 | 0.70 | 0.58 |
| 12-24 14:09 | +10 stop | SOL | UP | 0.62 | 0.88 | 2.35 |
| 12-24 14:07 | +5 | XRP | UP | 0.71 | 0.84 | 1.05 |
| 12-24 14:05 | +5 | XRP | UP | 0.57 | 0.65 | 0.46 |
| 12-24 14:05 | +10 stop | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 12-24 14:05 | +15 | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-24 14:05 | +10 | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 12-24 14:05 | +5 | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 12-24 14:04 | +10 stop | XRP | UP | 0.55 | 0.65 | 0.66 |
| 12-24 14:04 | +20 | XRP | UP | 0.55 | 0.84 | 2.62 |
| 12-24 14:04 | +15 | XRP | UP | 0.56 | 0.71 | 1.17 |
| 12-24 14:04 | +10 | XRP | UP | 0.59 | 0.71 | 0.88 |
| 12-24 14:04 | +5 | XRP | UP | 0.59 | 0.64 | 0.16 |
| 12-24 14:04 | +5 | NEAR | DOWN | 0.71 | 0.78 | 0.42 |
| 12-24 14:03 | +10 stop | SOL | DOWN | 0.54 | 0.26 | -3.12 |
| 12-24 14:03 | +20 | SOL | DOWN | 0.54 | open |  |
| 12-24 14:03 | +15 | SOL | DOWN | 0.55 | open |  |
| 12-24 14:03 | +10 | SOL | DOWN | 0.54 | open |  |
| 12-24 14:03 | +5 | SOL | DOWN | 0.54 | open |  |
| 12-24 14:03 | +5 | HYPE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-24 14:03 | +10 stop | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-24 14:02 | +10 stop | NEAR | DOWN | 0.59 | 0.71 | 0.88 |
| 12-24 14:02 | +20 | NEAR | DOWN | 0.60 | 0.84 | 2.13 |
| 12-24 14:02 | +15 | NEAR | DOWN | 0.60 | 0.78 | 1.50 |
| 12-24 14:02 | +10 | NEAR | DOWN | 0.60 | 0.71 | 0.78 |
| 12-24 14:02 | +5 | NEAR | DOWN | 0.60 | 0.65 | 0.17 |
| 12-24 14:01 | +10 stop | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-24 14:01 | +20 | BNB | DOWN | 0.60 | 0.82 | 1.92 |
| 12-24 14:01 | +15 | BNB | DOWN | 0.61 | 0.76 | 1.20 |
| 12-24 14:01 | +10 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-24 14:01 | +5 | BNB | DOWN | 0.61 | 0.67 | 0.27 |
