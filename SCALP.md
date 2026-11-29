# Range-Scalp Bot

*Updated Sun Nov 29 10:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75506 | 65874 | 9632 (172) | 1 | $-20315.32 | -4.3% |
| **+10¢** | 56234 | 44996 | 11238 (218) | 1 | $-18873.02 | -5.3% |
| **+15¢** | 47078 | 34976 | 12102 (277) | 1 | $-16897.32 | -5.7% |
| **+20¢** | 41889 | 29155 | 12734 (346) | 2 | $-15221.62 | -5.8% |
| **+10¢ (15¢ stop)** | 91874 | 91654 | 220 (136) | 0 | $-33940.74 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 10:21 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.74 |
| 11-29 10:21 | +20 | ZEC | DOWN | 0.70 | open |  |
| 11-29 10:21 | +15 | ZEC | DOWN | 0.70 | 0.88 | 1.52 |
| 11-29 10:21 | +10 | ZEC | DOWN | 0.70 | 0.80 | 0.74 |
| 11-29 10:21 | +5 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 11-29 10:18 | +10 stop | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 11-29 10:18 | +10 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 11-29 10:17 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 11-29 10:17 | +10 stop | XRP | DOWN | 0.65 | 0.82 | 1.43 |
| 11-29 10:17 | +20 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 11-29 10:17 | +15 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 11-29 10:17 | +10 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 11-29 10:17 | +5 | XRP | DOWN | 0.61 | 0.82 | 1.82 |
| 11-29 10:17 | +10 stop | DOGE | DOWN | 0.61 | 0.81 | 1.72 |
| 11-29 10:17 | +20 | DOGE | DOWN | 0.60 | 0.81 | 1.82 |
| 11-29 10:17 | +15 | DOGE | DOWN | 0.61 | 0.81 | 1.72 |
| 11-29 10:17 | +10 | DOGE | DOWN | 0.61 | 0.81 | 1.72 |
| 11-29 10:17 | +5 | DOGE | DOWN | 0.61 | 0.66 | 0.17 |
| 11-29 10:16 | +10 stop | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 11-29 10:16 | +10 stop | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 11-29 10:16 | +20 | BNB | DOWN | 0.65 | 0.87 | 1.96 |
| 11-29 10:16 | +15 | BNB | DOWN | 0.65 | 0.87 | 1.96 |
| 11-29 10:16 | +10 | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 11-29 10:16 | +5 | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 11-29 10:16 | +10 stop | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
| 11-29 10:16 | +20 | ZEC | DOWN | 0.59 | 0.80 | 1.81 |
| 11-29 10:16 | +15 | ZEC | DOWN | 0.59 | 0.75 | 1.29 |
| 11-29 10:16 | +10 | ZEC | DOWN | 0.59 | 0.69 | 0.69 |
| 11-29 10:16 | +5 | ZEC | DOWN | 0.59 | 0.68 | 0.57 |
| 11-29 10:16 | +10 stop | BTC | DOWN | 0.65 | 0.80 | 1.22 |
| 11-29 10:16 | +20 | BTC | DOWN | 0.67 | 0.89 | 1.97 |
| 11-29 10:16 | +15 | BTC | DOWN | 0.67 | 0.84 | 1.44 |
| 11-29 10:16 | +10 | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 11-29 10:16 | +5 | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 11-29 10:16 | +10 stop | HYPE | DOWN | 0.64 | 0.77 | 1.00 |
| 11-29 10:16 | +20 | HYPE | DOWN | 0.65 | 0.92 | 2.56 |
| 11-29 10:16 | +15 | HYPE | DOWN | 0.64 | 0.92 | 2.61 |
| 11-29 10:16 | +10 | HYPE | DOWN | 0.64 | 0.77 | 1.00 |
| 11-29 10:16 | +5 | HYPE | DOWN | 0.65 | 0.73 | 0.50 |
| 11-29 10:15 | +10 stop | SOL | UP | 0.54 | 0.33 | -2.44 |
