# Range-Scalp Bot

*Updated Sat Dec 05 22:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79760 | 69549 | 10211 (183) | 1 | $-21796.95 | -4.3% |
| **+10¢** | 59314 | 47359 | 11955 (229) | 2 | $-20664.34 | -5.5% |
| **+15¢** | 49684 | 36821 | 12863 (290) | 2 | $-18583.95 | -6.0% |
| **+20¢** | 44234 | 30699 | 13535 (364) | 3 | $-16833.35 | -6.1% |
| **+10¢ (15¢ stop)** | 96978 | 96736 | 242 (145) | 0 | $-35937.80 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 22:13 | +10 stop | SOL | DOWN | 0.64 | 0.91 | 2.45 |
| 12-05 22:13 | +10 | SOL | DOWN | 0.61 | 0.91 | 2.75 |
| 12-05 22:13 | +5 | SOL | DOWN | 0.61 | 0.68 | 0.37 |
| 12-05 22:12 | +10 stop | DOGE | UP | 0.69 | 0.88 | 1.67 |
| 12-05 22:12 | +20 | DOGE | UP | 0.69 | 0.98 | 2.70 |
| 12-05 22:12 | +15 | DOGE | UP | 0.69 | 0.88 | 1.67 |
| 12-05 22:12 | +10 | DOGE | UP | 0.69 | 0.88 | 1.67 |
| 12-05 22:12 | +5 | DOGE | UP | 0.69 | 0.78 | 0.62 |
| 12-05 22:12 | +10 stop | SOL | DOWN | 0.59 | 0.70 | 0.82 |
| 12-05 22:12 | +15 | SOL | DOWN | 0.56 | 0.91 | 3.22 |
| 12-05 22:12 | +10 | SOL | DOWN | 0.56 | 0.70 | 1.07 |
| 12-05 22:12 | +5 | SOL | DOWN | 0.56 | 0.61 | 0.15 |
| 12-05 22:11 | +10 stop | HYPE | UP | 0.52 | 0.33 | -2.23 |
| 12-05 22:11 | +10 | HYPE | UP | 0.53 | open |  |
| 12-05 22:11 | +5 | HYPE | UP | 0.53 | 0.61 | 0.45 |
| 12-05 22:09 | +10 stop | HYPE | UP | 0.64 | 0.77 | 1.00 |
| 12-05 22:09 | +20 | HYPE | UP | 0.64 | open |  |
| 12-05 22:09 | +15 | HYPE | UP | 0.64 | open |  |
| 12-05 22:09 | +10 | HYPE | UP | 0.64 | 0.77 | 1.00 |
| 12-05 22:09 | +5 | HYPE | UP | 0.64 | 0.77 | 1.00 |
| 12-05 22:08 | +10 stop | ZEC | UP | 0.68 | 0.50 | -2.09 |
| 12-05 22:08 | +20 | ZEC | UP | 0.68 | 0.96 | 2.68 |
| 12-05 22:08 | +15 | ZEC | UP | 0.68 | 0.96 | 2.68 |
| 12-05 22:08 | +10 | ZEC | UP | 0.68 | 0.82 | 1.18 |
| 12-05 22:08 | +5 | ZEC | UP | 0.68 | 0.75 | 0.40 |
| 12-05 22:08 | +10 stop | XRP | UP | 0.62 | 0.42 | -2.35 |
| 12-05 22:08 | +20 | XRP | UP | 0.62 | open |  |
| 12-05 22:08 | +15 | XRP | UP | 0.62 | open |  |
| 12-05 22:08 | +10 | XRP | UP | 0.62 | open |  |
| 12-05 22:08 | +5 | XRP | UP | 0.62 | open |  |
| 12-05 22:08 | +10 stop | SOL | UP | 0.71 | 0.84 | 1.05 |
| 12-05 22:08 | +20 | SOL | UP | 0.70 | open |  |
| 12-05 22:08 | +15 | SOL | UP | 0.70 | 0.85 | 1.26 |
| 12-05 22:08 | +10 | SOL | UP | 0.70 | 0.84 | 1.15 |
| 12-05 22:08 | +5 | SOL | UP | 0.70 | 0.77 | 0.42 |
| 12-05 19:18 | +10 stop | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 12-05 19:18 | +20 | NEAR | DOWN | 0.65 | 0.88 | 2.04 |
| 12-05 19:18 | +15 | NEAR | DOWN | 0.65 | 0.88 | 2.04 |
| 12-05 19:18 | +10 | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 12-05 19:18 | +5 | NEAR | DOWN | 0.65 | 0.71 | 0.27 |
