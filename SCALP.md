# Range-Scalp Bot

*Updated Tue Dec 15 10:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86623 | 75544 | 11079 (217) | 3 | $-23463.29 | -4.3% |
| **+10¢** | 64318 | 51358 | 12960 (271) | 4 | $-22106.59 | -5.5% |
| **+15¢** | 53842 | 39885 | 13957 (343) | 4 | $-19988.42 | -5.9% |
| **+20¢** | 47911 | 33227 | 14684 (422) | 4 | $-18092.09 | -6.0% |
| **+10¢ (15¢ stop)** | 105002 | 104714 | 288 (175) | 2 | $-38368.08 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 10:06 | +10 stop | ZEC | DOWN | 0.57 | open |  |
| 12-15 10:05 | +10 stop | SOL | DOWN | 0.62 | open |  |
| 12-15 10:05 | +10 stop | NEAR | UP | 0.57 | 0.30 | -3.03 |
| 12-15 10:05 | +10 | NEAR | UP | 0.58 | open |  |
| 12-15 10:05 | +5 | NEAR | UP | 0.58 | 0.64 | 0.25 |
| 12-15 10:04 | +10 stop | ZEC | UP | 0.67 | 0.48 | -2.24 |
| 12-15 10:04 | +10 stop | SOL | UP | 0.66 | 0.39 | -3.03 |
| 12-15 10:04 | +15 | SOL | UP | 0.67 | open |  |
| 12-15 10:04 | +10 | SOL | UP | 0.67 | open |  |
| 12-15 10:04 | +5 | SOL | UP | 0.68 | open |  |
| 12-15 10:04 | +10 stop | SOL | DOWN | 0.49 | 0.68 | 1.56 |
| 12-15 10:04 | +15 | SOL | DOWN | 0.52 | 0.68 | 1.26 |
| 12-15 10:04 | +10 | SOL | DOWN | 0.52 | 0.68 | 1.26 |
| 12-15 10:04 | +5 | SOL | DOWN | 0.52 | 0.68 | 1.26 |
| 12-15 10:03 | +5 | ZEC | DOWN | 0.70 | open |  |
| 12-15 10:02 | +10 stop | XRP | UP | 0.56 | 0.70 | 1.07 |
| 12-15 10:02 | +20 | XRP | UP | 0.56 | 0.81 | 2.21 |
| 12-15 10:02 | +15 | XRP | UP | 0.56 | 0.81 | 2.21 |
| 12-15 10:02 | +10 | XRP | UP | 0.56 | 0.70 | 1.07 |
| 12-15 10:02 | +5 | XRP | UP | 0.56 | 0.70 | 1.07 |
| 12-15 10:01 | +10 stop | DOGE | UP | 0.54 | 0.65 | 0.76 |
| 12-15 10:01 | +20 | DOGE | UP | 0.54 | 0.79 | 2.20 |
| 12-15 10:01 | +15 | DOGE | UP | 0.55 | 0.79 | 2.10 |
| 12-15 10:01 | +10 | DOGE | UP | 0.55 | 0.65 | 0.66 |
| 12-15 10:01 | +5 | DOGE | UP | 0.55 | 0.65 | 0.66 |
| 12-15 10:01 | +10 stop | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-15 10:01 | +20 | NEAR | UP | 0.64 | open |  |
| 12-15 10:01 | +15 | NEAR | UP | 0.64 | open |  |
| 12-15 10:01 | +10 | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-15 10:01 | +5 | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-15 10:01 | +10 stop | BNB | UP | 0.60 | 0.72 | 0.88 |
| 12-15 10:01 | +20 | BNB | UP | 0.60 | 0.88 | 2.55 |
| 12-15 10:01 | +15 | BNB | UP | 0.60 | 0.88 | 2.55 |
| 12-15 10:01 | +10 | BNB | UP | 0.60 | 0.72 | 0.88 |
| 12-15 10:01 | +5 | BNB | UP | 0.60 | 0.72 | 0.88 |
| 12-15 10:01 | +10 stop | HYPE | UP | 0.67 | 0.80 | 1.02 |
| 12-15 10:01 | +20 | HYPE | UP | 0.67 | 0.89 | 1.97 |
| 12-15 10:01 | +15 | HYPE | UP | 0.67 | 0.82 | 1.23 |
| 12-15 10:01 | +10 | HYPE | UP | 0.68 | 0.80 | 0.92 |
| 12-15 10:01 | +5 | HYPE | UP | 0.68 | 0.74 | 0.30 |
