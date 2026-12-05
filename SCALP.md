# Range-Scalp Bot

*Updated Sat Dec 05 14:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79459 | 69295 | 10164 (183) | 0 | $-21638.66 | -4.3% |
| **+10¢** | 59079 | 47182 | 11897 (229) | 1 | $-20494.52 | -5.5% |
| **+15¢** | 49485 | 36680 | 12805 (290) | 4 | $-18457.43 | -5.9% |
| **+20¢** | 44046 | 30570 | 13476 (364) | 5 | $-16736.88 | -6.1% |
| **+10¢ (15¢ stop)** | 96572 | 96330 | 242 (145) | 1 | $-35758.45 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 14:18 | +10 stop | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-05 14:18 | +20 | SOL | UP | 0.67 | open |  |
| 12-05 14:18 | +15 | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-05 14:18 | +10 | SOL | UP | 0.67 | 0.82 | 1.25 |
| 12-05 14:18 | +5 | SOL | UP | 0.67 | 0.73 | 0.32 |
| 12-05 14:18 | +5 | ETH | UP | 0.71 | 0.77 | 0.32 |
| 12-05 14:17 | +10 stop | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 12-05 14:17 | +20 | ZEC | UP | 0.71 | open |  |
| 12-05 14:17 | +15 | ZEC | UP | 0.71 | open |  |
| 12-05 14:17 | +10 | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 12-05 14:17 | +5 | ZEC | UP | 0.71 | 0.78 | 0.42 |
| 12-05 14:17 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-05 14:17 | +20 | ETH | UP | 0.66 | open |  |
| 12-05 14:17 | +15 | ETH | UP | 0.67 | open |  |
| 12-05 14:17 | +10 | ETH | UP | 0.67 | 0.77 | 0.71 |
| 12-05 14:17 | +5 | ETH | UP | 0.68 | 0.73 | 0.20 |
| 12-05 14:16 | +10 stop | BNB | UP | 0.69 | open |  |
| 12-05 14:16 | +20 | BNB | UP | 0.70 | open |  |
| 12-05 14:16 | +15 | BNB | UP | 0.70 | open |  |
| 12-05 14:16 | +10 | BNB | UP | 0.70 | open |  |
| 12-05 14:16 | +5 | BNB | UP | 0.70 | 0.77 | 0.42 |
| 12-05 14:16 | +10 stop | BTC | UP | 0.66 | 0.79 | 1.02 |
| 12-05 14:16 | +20 | BTC | UP | 0.65 | open |  |
| 12-05 14:16 | +15 | BTC | UP | 0.65 | open |  |
| 12-05 14:16 | +10 | BTC | UP | 0.67 | 0.79 | 0.92 |
| 12-05 14:16 | +5 | BTC | UP | 0.66 | 0.71 | 0.19 |
| 12-05 14:11 | +10 stop | HYPE | UP | 0.68 | 0.94 | 2.39 |
| 12-05 14:10 | +10 stop | NEAR | UP | 0.68 | 0.80 | 0.96 |
| 12-05 14:10 | +20 | NEAR | UP | 0.68 | 0.91 | 2.11 |
| 12-05 14:10 | +15 | NEAR | UP | 0.69 | 0.91 | 2.02 |
| 12-05 14:10 | +10 | NEAR | UP | 0.69 | 0.80 | 0.81 |
| 12-05 14:10 | +5 | NEAR | UP | 0.68 | 0.74 | 0.27 |
| 12-05 14:08 | +10 stop | HYPE | UP | 0.70 | 0.51 | -2.23 |
| 12-05 14:07 | +10 stop | SOL | UP | 0.64 | 0.85 | 1.84 |
| 12-05 14:07 | +10 stop | DOGE | UP | 0.52 | 0.76 | 2.09 |
| 12-05 14:07 | +5 | DOGE | UP | 0.52 | 0.60 | 0.45 |
| 12-05 14:07 | +10 stop | HYPE | DOWN | 0.68 | 0.41 | -3.03 |
| 12-05 14:07 | +10 | HYPE | DOWN | 0.69 | yes | -7.05 |
| 12-05 14:07 | +5 | HYPE | DOWN | 0.69 | yes | -7.05 |
| 12-05 14:07 | +5 | ZEC | UP | 0.46 | 0.60 | 1.05 |
