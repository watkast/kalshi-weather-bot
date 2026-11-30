# Range-Scalp Bot

*Updated Mon Nov 30 06:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76359 | 66590 | 9769 (172) | 5 | $-20780.81 | -4.3% |
| **+10¢** | 56860 | 45452 | 11408 (219) | 7 | $-19420.96 | -5.4% |
| **+15¢** | 47616 | 35337 | 12279 (279) | 7 | $-17405.59 | -5.8% |
| **+20¢** | 42368 | 29449 | 12919 (348) | 7 | $-15738.06 | -5.9% |
| **+10¢ (15¢ stop)** | 92998 | 92774 | 224 (136) | 5 | $-34514.31 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 06:09 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 11-30 06:08 | +10 stop | ZEC | UP | 0.64 | open |  |
| 11-30 06:08 | +15 | ZEC | UP | 0.64 | open |  |
| 11-30 06:08 | +10 | ZEC | UP | 0.63 | open |  |
| 11-30 06:08 | +5 | ZEC | UP | 0.63 | open |  |
| 11-30 06:08 | +10 stop | ETH | DOWN | 0.69 | open |  |
| 11-30 06:08 | +5 | ETH | DOWN | 0.69 | 0.78 | 0.62 |
| 11-30 06:08 | +5 | BNB | DOWN | 0.55 | 0.67 | 0.86 |
| 11-30 06:07 | +10 stop | SOL | UP | 0.56 | open |  |
| 11-30 06:07 | +5 | SOL | UP | 0.56 | open |  |
| 11-30 06:07 | +10 stop | XRP | UP | 0.61 | 0.46 | -1.85 |
| 11-30 06:07 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 11-30 06:07 | +20 | BTC | DOWN | 0.65 | 0.88 | 2.06 |
| 11-30 06:07 | +15 | BTC | DOWN | 0.65 | 0.82 | 1.43 |
| 11-30 06:07 | +10 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 11-30 06:07 | +5 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 11-30 06:07 | +10 stop | DOGE | UP | 0.62 | open |  |
| 11-30 06:07 | +10 stop | BNB | DOWN | 0.56 | 0.67 | 0.79 |
| 11-30 06:07 | +5 | BNB | DOWN | 0.54 | 0.60 | 0.25 |
| 11-30 06:06 | +5 | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 11-30 06:06 | +5 | SOL | DOWN | 0.51 | 0.56 | 0.15 |
| 11-30 06:06 | +10 stop | HYPE | UP | 0.55 | 0.40 | -1.85 |
| 11-30 06:05 | +10 stop | XRP | DOWN | 0.70 | 0.47 | -2.63 |
| 11-30 06:05 | +15 | ZEC | UP | 0.44 | 0.63 | 1.55 |
| 11-30 06:05 | +10 | ZEC | UP | 0.45 | 0.63 | 1.46 |
| 11-30 06:05 | +5 | ZEC | UP | 0.43 | 0.63 | 1.65 |
| 11-30 06:05 | +10 stop | ZEC | UP | 0.41 | 0.63 | 1.86 |
| 11-30 06:05 | +10 stop | SOL | DOWN | 0.70 | 0.48 | -2.53 |
| 11-30 06:05 | +20 | SOL | DOWN | 0.70 | open |  |
| 11-30 06:05 | +15 | SOL | DOWN | 0.70 | open |  |
| 11-30 06:05 | +10 | SOL | DOWN | 0.70 | open |  |
| 11-30 06:05 | +5 | SOL | DOWN | 0.70 | 0.76 | 0.32 |
| 11-30 06:04 | +5 | HYPE | DOWN | 0.70 | open |  |
| 11-30 06:04 | +10 stop | DOGE | DOWN | 0.70 | 0.53 | -2.02 |
| 11-30 06:04 | +20 | DOGE | DOWN | 0.70 | open |  |
| 11-30 06:04 | +15 | DOGE | DOWN | 0.70 | open |  |
| 11-30 06:04 | +10 | DOGE | DOWN | 0.70 | open |  |
| 11-30 06:03 | +10 stop | ZEC | DOWN | 0.63 | 0.45 | -2.15 |
| 11-30 06:03 | +10 stop | NEAR | DOWN | 0.62 | 0.46 | -1.92 |
| 11-30 06:02 | +10 stop | BTC | DOWN | 0.70 | 0.83 | 1.05 |
