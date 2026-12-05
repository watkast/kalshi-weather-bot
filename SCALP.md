# Range-Scalp Bot

*Updated Sat Dec 05 18:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79723 | 69523 | 10200 (183) | 0 | $-21743.90 | -4.3% |
| **+10¢** | 59281 | 47339 | 11942 (229) | 0 | $-20606.02 | -5.5% |
| **+15¢** | 49654 | 36804 | 12850 (290) | 0 | $-18532.95 | -5.9% |
| **+20¢** | 44206 | 30684 | 13522 (364) | 0 | $-16784.27 | -6.1% |
| **+10¢ (15¢ stop)** | 96926 | 96684 | 242 (145) | 0 | $-35903.62 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 18:33 | +5 | NEAR | DOWN | 0.66 | 0.71 | 0.19 |
| 12-05 18:31 | +10 stop | NEAR | DOWN | 0.68 | 0.81 | 1.03 |
| 12-05 18:31 | +20 | NEAR | DOWN | 0.68 | 0.89 | 1.87 |
| 12-05 18:31 | +15 | NEAR | DOWN | 0.68 | 0.89 | 1.87 |
| 12-05 18:31 | +10 | NEAR | DOWN | 0.68 | 0.81 | 1.03 |
| 12-05 18:31 | +5 | NEAR | DOWN | 0.68 | 0.74 | 0.30 |
| 12-05 18:30 | +20 | SOL | DOWN | 0.71 | 0.92 | 1.87 |
| 12-05 18:30 | +15 | SOL | DOWN | 0.71 | 0.88 | 1.47 |
| 12-05 18:30 | +10 | SOL | DOWN | 0.71 | 0.81 | 0.74 |
| 12-05 18:25 | +10 stop | HYPE | UP | 0.51 | 0.67 | 1.26 |
| 12-05 18:24 | +10 stop | NEAR | DOWN | 0.71 | 0.86 | 1.26 |
| 12-05 18:24 | +5 | HYPE | UP | 0.56 | 0.67 | 0.76 |
| 12-05 18:23 | +10 stop | HYPE | UP | 0.70 | 0.55 | -1.83 |
| 12-05 18:22 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-05 18:22 | +5 | XRP | UP | 0.68 | 0.76 | 0.51 |
| 12-05 18:21 | +10 stop | DOGE | DOWN | 0.62 | 0.81 | 1.63 |
| 12-05 18:21 | +10 stop | NEAR | UP | 0.53 | 0.65 | 0.86 |
| 12-05 18:21 | +10 stop | XRP | UP | 0.57 | 0.68 | 0.76 |
| 12-05 18:21 | +10 stop | BNB | DOWN | 0.67 | 0.82 | 1.23 |
| 12-05 18:21 | +20 | BNB | DOWN | 0.66 | 0.89 | 2.07 |
| 12-05 18:21 | +15 | BNB | DOWN | 0.66 | 0.82 | 1.33 |
| 12-05 18:21 | +10 | BNB | DOWN | 0.67 | 0.82 | 1.23 |
| 12-05 18:21 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 12-05 18:21 | +10 stop | HYPE | UP | 0.59 | 0.69 | 0.68 |
| 12-05 18:21 | +10 stop | SOL | DOWN | 0.57 | 0.69 | 0.87 |
| 12-05 18:20 | +10 stop | SOL | DOWN | 0.57 | 0.67 | 0.66 |
| 12-05 18:20 | +10 stop | XRP | DOWN | 0.58 | 0.40 | -2.15 |
| 12-05 18:20 | +5 | NEAR | DOWN | 0.66 | 0.75 | 0.60 |
| 12-05 18:19 | +10 stop | XRP | DOWN | 0.71 | 0.56 | -1.83 |
| 12-05 18:18 | +10 stop | ZEC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-05 18:18 | +10 stop | HYPE | DOWN | 0.65 | 0.48 | -2.04 |
| 12-05 18:17 | +10 stop | NEAR | DOWN | 0.69 | 0.45 | -2.78 |
| 12-05 18:17 | +20 | NEAR | DOWN | 0.69 | 0.93 | 2.10 |
| 12-05 18:17 | +15 | NEAR | DOWN | 0.69 | 0.86 | 1.41 |
| 12-05 18:17 | +10 | NEAR | DOWN | 0.69 | 0.86 | 1.41 |
| 12-05 18:17 | +5 | NEAR | DOWN | 0.69 | 0.76 | 0.37 |
| 12-05 18:16 | +10 stop | XRP | UP | 0.60 | 0.42 | -2.15 |
| 12-05 18:16 | +20 | XRP | UP | 0.60 | 0.81 | 1.82 |
| 12-05 18:16 | +15 | XRP | UP | 0.60 | 0.76 | 1.30 |
| 12-05 18:16 | +10 | XRP | UP | 0.60 | 0.71 | 0.78 |
