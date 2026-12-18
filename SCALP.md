# Range-Scalp Bot

*Updated Fri Dec 18 16:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90148 | 78639 | 11509 (233) | 2 | $-24192.51 | -4.3% |
| **+10¢** | 66867 | 53409 | 13458 (289) | 2 | $-22723.59 | -5.4% |
| **+15¢** | 55982 | 41504 | 14478 (366) | 2 | $-20365.90 | -5.8% |
| **+20¢** | 49810 | 34587 | 15223 (449) | 3 | $-18279.64 | -5.9% |
| **+10¢ (15¢ stop)** | 109054 | 108747 | 307 (187) | 0 | $-39530.22 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 16:12 | +10 stop | ZEC | DOWN | 0.42 | 0.66 | 2.06 |
| 12-18 16:12 | +20 | ZEC | DOWN | 0.42 | 0.66 | 2.06 |
| 12-18 16:12 | +15 | ZEC | DOWN | 0.42 | 0.66 | 2.06 |
| 12-18 16:12 | +10 | ZEC | DOWN | 0.42 | 0.66 | 2.06 |
| 12-18 16:12 | +5 | ZEC | DOWN | 0.42 | 0.66 | 2.06 |
| 12-18 16:12 | +10 stop | ZEC | UP | 0.42 | 0.62 | 1.65 |
| 12-18 16:12 | +20 | ZEC | UP | 0.42 | 0.62 | 1.65 |
| 12-18 16:12 | +15 | ZEC | UP | 0.42 | 0.62 | 1.65 |
| 12-18 16:12 | +10 | ZEC | UP | 0.43 | 0.62 | 1.55 |
| 12-18 16:12 | +5 | ZEC | UP | 0.42 | 0.62 | 1.65 |
| 12-18 16:11 | +10 stop | NEAR | DOWN | 0.49 | 0.72 | 1.97 |
| 12-18 16:11 | +20 | NEAR | DOWN | 0.49 | 0.72 | 1.97 |
| 12-18 16:11 | +15 | NEAR | DOWN | 0.50 | 0.72 | 1.87 |
| 12-18 16:11 | +10 | NEAR | DOWN | 0.50 | 0.72 | 1.87 |
| 12-18 16:11 | +5 | NEAR | DOWN | 0.51 | 0.56 | 0.15 |
| 12-18 16:10 | +10 stop | ZEC | DOWN | 0.28 | 0.54 | 2.27 |
| 12-18 16:10 | +10 stop | HYPE | DOWN | 0.41 | 0.60 | 1.56 |
| 12-18 16:10 | +20 | HYPE | DOWN | 0.41 | open |  |
| 12-18 16:10 | +15 | HYPE | DOWN | 0.41 | 0.60 | 1.56 |
| 12-18 16:10 | +10 | HYPE | DOWN | 0.41 | 0.60 | 1.56 |
| 12-18 16:10 | +5 | HYPE | DOWN | 0.43 | 0.60 | 1.35 |
| 12-18 16:03 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-18 16:03 | +10 stop | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-18 16:03 | +20 | NEAR | DOWN | 0.65 | 0.85 | 1.75 |
| 12-18 16:03 | +15 | NEAR | DOWN | 0.65 | 0.85 | 1.75 |
| 12-18 16:03 | +10 | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-18 16:03 | +5 | NEAR | DOWN | 0.65 | 0.73 | 0.50 |
| 12-18 16:02 | +10 stop | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-18 16:02 | +20 | DOGE | DOWN | 0.60 | 0.80 | 1.72 |
| 12-18 16:02 | +15 | DOGE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-18 16:02 | +10 | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-18 16:02 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-18 16:02 | +10 stop | SOL | DOWN | 0.60 | 0.76 | 1.28 |
| 12-18 16:02 | +20 | SOL | DOWN | 0.60 | 0.83 | 2.01 |
| 12-18 16:02 | +15 | SOL | DOWN | 0.61 | 0.76 | 1.24 |
| 12-18 16:02 | +10 | SOL | DOWN | 0.61 | 0.76 | 1.24 |
| 12-18 16:02 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.18 |
| 12-18 16:02 | +5 | HYPE | DOWN | 0.53 | 0.62 | 0.55 |
| 12-18 16:02 | +10 stop | BNB | DOWN | 0.55 | 0.73 | 1.48 |
| 12-18 16:02 | +20 | BNB | DOWN | 0.55 | 0.78 | 1.99 |
