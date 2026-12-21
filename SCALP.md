# Range-Scalp Bot

*Updated Mon Dec 21 09:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94583 | 82502 | 12081 (246) | 2 | $-25401.05 | -4.3% |
| **+10¢** | 70083 | 55951 | 14132 (303) | 3 | $-24024.82 | -5.5% |
| **+15¢** | 58648 | 43451 | 15197 (385) | 2 | $-21501.59 | -5.8% |
| **+20¢** | 52175 | 36197 | 15978 (471) | 2 | $-19329.89 | -5.9% |
| **+10¢ (15¢ stop)** | 114271 | 113943 | 328 (198) | 0 | $-41299.35 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 09:09 | +10 | SOL | UP | 0.70 | open |  |
| 12-21 09:09 | +5 | SOL | UP | 0.70 | 0.78 | 0.52 |
| 12-21 09:08 | +10 stop | SOL | UP | 0.64 | 0.78 | 1.10 |
| 12-21 09:08 | +10 stop | NEAR | UP | 0.70 | 0.83 | 1.05 |
| 12-21 09:08 | +10 stop | ZEC | UP | 0.67 | 0.81 | 1.13 |
| 12-21 09:07 | +10 stop | NEAR | DOWN | 0.67 | 0.51 | -1.94 |
| 12-21 09:07 | +15 | NEAR | DOWN | 0.67 | open |  |
| 12-21 09:07 | +10 | NEAR | DOWN | 0.67 | open |  |
| 12-21 09:07 | +5 | NEAR | DOWN | 0.67 | open |  |
| 12-21 09:06 | +10 stop | ZEC | DOWN | 0.70 | 0.52 | -2.13 |
| 12-21 09:06 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-21 09:06 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-21 09:06 | +10 | ZEC | DOWN | 0.70 | open |  |
| 12-21 09:06 | +5 | ZEC | DOWN | 0.70 | open |  |
| 12-21 09:06 | +10 stop | SOL | DOWN | 0.69 | 0.47 | -2.53 |
| 12-21 09:05 | +10 stop | HYPE | DOWN | 0.58 | 0.36 | -2.55 |
| 12-21 09:05 | +5 | NEAR | DOWN | 0.68 | 0.75 | 0.40 |
| 12-21 09:04 | +15 | BTC | UP | 0.61 | 0.82 | 1.82 |
| 12-21 09:04 | +10 stop | DOGE | UP | 0.60 | 0.71 | 0.78 |
| 12-21 09:04 | +10 stop | NEAR | DOWN | 0.60 | 0.71 | 0.81 |
| 12-21 09:04 | +20 | NEAR | DOWN | 0.60 | open |  |
| 12-21 09:04 | +15 | NEAR | DOWN | 0.60 | 0.75 | 1.22 |
| 12-21 09:04 | +10 | NEAR | DOWN | 0.60 | 0.71 | 0.81 |
| 12-21 09:04 | +5 | NEAR | DOWN | 0.60 | 0.66 | 0.30 |
| 12-21 09:03 | +5 | SOL | UP | 0.55 | 0.65 | 0.66 |
| 12-21 09:03 | +10 stop | BTC | UP | 0.58 | 0.68 | 0.66 |
| 12-21 09:03 | +10 | BTC | UP | 0.58 | 0.68 | 0.66 |
| 12-21 09:03 | +5 | BTC | UP | 0.60 | 0.68 | 0.47 |
| 12-21 09:03 | +5 | DOGE | UP | 0.68 | 0.76 | 0.51 |
| 12-21 09:03 | +10 stop | SOL | UP | 0.53 | 0.38 | -1.85 |
| 12-21 09:03 | +20 | SOL | UP | 0.53 | 0.73 | 1.68 |
| 12-21 09:03 | +15 | SOL | UP | 0.53 | 0.73 | 1.68 |
| 12-21 09:03 | +10 | SOL | UP | 0.53 | 0.65 | 0.86 |
| 12-21 09:03 | +5 | SOL | UP | 0.53 | 0.58 | 0.14 |
| 12-21 09:02 | +5 | HYPE | UP | 0.60 | 0.69 | 0.58 |
| 12-21 09:02 | +10 stop | XRP | UP | 0.58 | 0.68 | 0.66 |
| 12-21 09:02 | +20 | XRP | UP | 0.58 | 0.83 | 2.22 |
| 12-21 09:02 | +15 | XRP | UP | 0.58 | 0.73 | 1.18 |
| 12-21 09:02 | +10 | XRP | UP | 0.58 | 0.68 | 0.66 |
| 12-21 09:02 | +5 | XRP | UP | 0.58 | 0.68 | 0.66 |
