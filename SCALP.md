# Range-Scalp Bot

*Updated Wed Dec 30 23:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107467 | 93760 | 13707 (283) | 3 | $-28829.89 | -4.3% |
| **+10¢** | 79448 | 63380 | 16068 (352) | 3 | $-27471.95 | -5.5% |
| **+15¢** | 66444 | 49171 | 17273 (443) | 3 | $-24623.93 | -5.9% |
| **+20¢** | 59130 | 40967 | 18163 (545) | 4 | $-22113.02 | -6.0% |
| **+10¢ (15¢ stop)** | 129262 | 128874 | 388 (233) | 0 | $-45726.57 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 23:44 | +10 stop | BNB | DOWN | 0.56 | 0.68 | 0.86 |
| 12-30 23:43 | +10 stop | BNB | DOWN | 0.25 | 0.40 | 1.19 |
| 12-30 23:42 | +10 stop | BNB | DOWN | 0.54 | 0.68 | 1.06 |
| 12-30 23:42 | +20 | BNB | DOWN | 0.52 | open |  |
| 12-30 23:42 | +15 | BNB | DOWN | 0.68 | open |  |
| 12-30 23:42 | +10 | BNB | DOWN | 0.67 | open |  |
| 12-30 23:42 | +5 | BNB | DOWN | 0.67 | open |  |
| 12-30 23:40 | +10 stop | NEAR | UP | 0.66 | 0.50 | -1.94 |
| 12-30 23:40 | +20 | NEAR | UP | 0.66 | open |  |
| 12-30 23:40 | +15 | NEAR | UP | 0.67 | open |  |
| 12-30 23:40 | +10 | NEAR | UP | 0.68 | open |  |
| 12-30 23:40 | +5 | NEAR | UP | 0.67 | open |  |
| 12-30 23:38 | +10 stop | HYPE | UP | 0.57 | 0.36 | -2.45 |
| 12-30 23:38 | +20 | HYPE | UP | 0.57 | open |  |
| 12-30 23:38 | +10 | HYPE | UP | 0.58 | open |  |
| 12-30 23:38 | +5 | HYPE | UP | 0.60 | open |  |
| 12-30 23:38 | +10 stop | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-30 23:38 | +20 | ZEC | DOWN | 0.69 | 0.96 | 2.52 |
| 12-30 23:38 | +15 | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-30 23:38 | +10 | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-30 23:38 | +5 | ZEC | DOWN | 0.69 | 0.77 | 0.52 |
| 12-30 23:38 | +10 stop | NEAR | UP | 0.50 | 0.63 | 0.95 |
| 12-30 23:38 | +20 | NEAR | UP | 0.50 | 0.75 | 2.18 |
| 12-30 23:38 | +15 | NEAR | UP | 0.50 | 0.75 | 2.18 |
| 12-30 23:38 | +10 | NEAR | UP | 0.50 | 0.63 | 0.95 |
| 12-30 23:38 | +5 | NEAR | UP | 0.50 | 0.63 | 0.95 |
| 12-30 23:37 | +10 stop | HYPE | DOWN | 0.54 | 0.33 | -2.44 |
| 12-30 23:35 | +10 stop | BNB | DOWN | 0.59 | 0.41 | -2.14 |
| 12-30 23:35 | +10 stop | HYPE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-30 23:35 | +10 | SOL | DOWN | 0.60 | 0.71 | 0.78 |
| 12-30 23:35 | +5 | SOL | DOWN | 0.60 | 0.71 | 0.78 |
| 12-30 23:35 | +10 stop | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-30 23:35 | +10 stop | XRP | DOWN | 0.60 | 0.70 | 0.68 |
| 12-30 23:35 | +10 stop | BTC | DOWN | 0.60 | 0.37 | -2.64 |
| 12-30 23:35 | +10 stop | DOGE | UP | 0.53 | 0.73 | 1.68 |
| 12-30 23:35 | +10 | DOGE | UP | 0.52 | 0.73 | 1.78 |
| 12-30 23:35 | +5 | DOGE | UP | 0.53 | 0.73 | 1.68 |
| 12-30 23:33 | +5 | BNB | UP | 0.67 | 0.72 | 0.19 |
| 12-30 23:33 | +10 stop | ETH | UP | 0.70 | 0.53 | -2.03 |
| 12-30 23:33 | +15 | ETH | UP | 0.70 | 0.87 | 1.47 |
