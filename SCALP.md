# Range-Scalp Bot

*Updated Sat Dec 19 11:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91535 | 79850 | 11685 (235) | 3 | $-24586.71 | -4.3% |
| **+10¢** | 67870 | 54206 | 13664 (292) | 5 | $-23106.10 | -5.4% |
| **+15¢** | 56816 | 42108 | 14708 (373) | 5 | $-20757.33 | -5.8% |
| **+20¢** | 50551 | 35093 | 15458 (457) | 5 | $-18592.14 | -5.9% |
| **+10¢ (15¢ stop)** | 110697 | 110387 | 310 (188) | 1 | $-40149.81 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 11:44 | +10 | XRP | UP | 0.56 | 0.69 | 0.97 |
| 12-19 11:44 | +5 | XRP | UP | 0.55 | 0.69 | 1.07 |
| 12-19 11:44 | +10 stop | XRP | UP | 0.62 | open |  |
| 12-19 11:44 | +20 | XRP | UP | 0.65 | open |  |
| 12-19 11:44 | +15 | XRP | UP | 0.65 | open |  |
| 12-19 11:43 | +10 stop | NEAR | DOWN | 0.33 | 0.65 | 2.88 |
| 12-19 11:43 | +15 | NEAR | DOWN | 0.33 | 0.65 | 2.88 |
| 12-19 11:43 | +10 | NEAR | DOWN | 0.34 | 0.65 | 2.78 |
| 12-19 11:43 | +5 | NEAR | DOWN | 0.35 | 0.65 | 2.69 |
| 12-19 11:41 | +5 | NEAR | UP | 0.48 | 0.61 | 0.95 |
| 12-19 11:40 | +5 | BTC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-19 11:40 | +5 | HYPE | UP | 0.49 | 0.64 | 1.15 |
| 12-19 11:40 | +10 stop | BTC | DOWN | 0.47 | 0.66 | 1.56 |
| 12-19 11:40 | +10 stop | NEAR | UP | 0.63 | 0.47 | -1.95 |
| 12-19 11:40 | +10 | NEAR | UP | 0.63 | 0.78 | 1.20 |
| 12-19 11:40 | +5 | NEAR | UP | 0.63 | 0.69 | 0.28 |
| 12-19 11:40 | +10 stop | HYPE | UP | 0.56 | 0.33 | -2.64 |
| 12-19 11:40 | +10 | HYPE | UP | 0.55 | open |  |
| 12-19 11:40 | +5 | HYPE | UP | 0.55 | 0.62 | 0.35 |
| 12-19 11:40 | +10 stop | SOL | UP | 0.59 | 0.91 | 3.01 |
| 12-19 11:39 | +10 stop | NEAR | UP | 0.55 | 0.68 | 0.96 |
| 12-19 11:39 | +10 | NEAR | UP | 0.55 | 0.68 | 0.96 |
| 12-19 11:39 | +5 | NEAR | UP | 0.55 | 0.68 | 0.96 |
| 12-19 11:39 | +10 stop | BTC | DOWN | 0.49 | 0.59 | 0.65 |
| 12-19 11:39 | +10 stop | HYPE | DOWN | 0.44 | 0.58 | 1.04 |
| 12-19 11:39 | +20 | HYPE | DOWN | 0.44 | 0.66 | 1.86 |
| 12-19 11:39 | +15 | HYPE | DOWN | 0.44 | 0.66 | 1.86 |
| 12-19 11:39 | +10 | HYPE | DOWN | 0.44 | 0.58 | 1.04 |
| 12-19 11:39 | +5 | HYPE | DOWN | 0.44 | 0.58 | 1.04 |
| 12-19 11:38 | +5 | NEAR | UP | 0.67 | 0.73 | 0.30 |
| 12-19 11:37 | +10 stop | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-19 11:37 | +15 | NEAR | UP | 0.60 | 0.78 | 1.50 |
| 12-19 11:37 | +10 | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-19 11:37 | +5 | NEAR | UP | 0.60 | 0.67 | 0.37 |
| 12-19 11:37 | +10 stop | BTC | UP | 0.56 | 0.38 | -2.15 |
| 12-19 11:37 | +10 | BTC | UP | 0.56 | open |  |
| 12-19 11:37 | +10 stop | SOL | UP | 0.70 | 0.53 | -2.02 |
| 12-19 11:37 | +15 | SOL | UP | 0.70 | 0.91 | 1.94 |
| 12-19 11:37 | +10 | SOL | UP | 0.70 | 0.91 | 1.94 |
| 12-19 11:37 | +5 | SOL | UP | 0.69 | 0.91 | 2.06 |
