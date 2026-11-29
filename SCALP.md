# Range-Scalp Bot

*Updated Sun Nov 29 10:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75498 | 65866 | 9632 (172) | 0 | $-20321.35 | -4.3% |
| **+10¢** | 56225 | 44987 | 11238 (218) | 1 | $-18883.19 | -5.3% |
| **+15¢** | 47070 | 34968 | 12102 (277) | 1 | $-16911.25 | -5.7% |
| **+20¢** | 41882 | 29148 | 12734 (346) | 1 | $-15235.71 | -5.8% |
| **+10¢ (15¢ stop)** | 91864 | 91644 | 220 (136) | 0 | $-33947.93 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 10:10 | +5 | BTC | DOWN | 0.54 | 0.59 | 0.15 |
| 11-29 10:07 | +5 | BTC | DOWN | 0.65 | 0.71 | 0.29 |
| 11-29 10:06 | +5 | BTC | DOWN | 0.67 | 0.76 | 0.61 |
| 11-29 10:06 | +10 stop | BTC | DOWN | 0.71 | 0.54 | -2.03 |
| 11-29 10:04 | +10 stop | NEAR | DOWN | 0.66 | 0.79 | 1.02 |
| 11-29 10:04 | +10 stop | HYPE | DOWN | 0.66 | 0.84 | 1.54 |
| 11-29 10:04 | +10 | HYPE | DOWN | 0.65 | 0.84 | 1.64 |
| 11-29 10:04 | +5 | HYPE | DOWN | 0.65 | 0.74 | 0.60 |
| 11-29 10:03 | +10 stop | BNB | DOWN | 0.64 | 0.79 | 1.21 |
| 11-29 10:03 | +10 stop | SOL | DOWN | 0.66 | 0.80 | 1.13 |
| 11-29 10:03 | +10 | SOL | DOWN | 0.66 | 0.80 | 1.13 |
| 11-29 10:03 | +5 | SOL | DOWN | 0.65 | 0.72 | 0.39 |
| 11-29 10:03 | +10 stop | XRP | DOWN | 0.70 | 0.88 | 1.57 |
| 11-29 10:03 | +15 | XRP | DOWN | 0.70 | 0.88 | 1.57 |
| 11-29 10:03 | +10 | XRP | DOWN | 0.70 | 0.88 | 1.57 |
| 11-29 10:03 | +5 | XRP | DOWN | 0.70 | 0.88 | 1.57 |
| 11-29 10:03 | +10 stop | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 11-29 10:03 | +20 | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 11-29 10:03 | +15 | DOGE | DOWN | 0.65 | 0.87 | 1.96 |
| 11-29 10:03 | +10 | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 11-29 10:03 | +5 | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 11-29 10:02 | +10 stop | BNB | DOWN | 0.69 | 0.53 | -1.93 |
| 11-29 10:02 | +20 | BNB | DOWN | 0.69 | 0.92 | 2.14 |
| 11-29 10:02 | +15 | BNB | DOWN | 0.69 | 0.92 | 2.14 |
| 11-29 10:02 | +10 | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 11-29 10:02 | +5 | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 11-29 10:02 | +10 stop | BTC | DOWN | 0.69 | 0.51 | -2.13 |
| 11-29 10:02 | +20 | BTC | DOWN | 0.69 | open |  |
| 11-29 10:02 | +15 | BTC | DOWN | 0.69 | open |  |
| 11-29 10:02 | +10 | BTC | DOWN | 0.69 | open |  |
| 11-29 10:02 | +5 | BTC | DOWN | 0.69 | 0.77 | 0.52 |
| 11-29 10:02 | +10 stop | NEAR | DOWN | 0.65 | 0.50 | -1.84 |
| 11-29 10:02 | +20 | NEAR | DOWN | 0.65 | 0.86 | 1.85 |
| 11-29 10:02 | +15 | NEAR | DOWN | 0.65 | 0.80 | 1.22 |
| 11-29 10:02 | +10 | NEAR | DOWN | 0.65 | 0.79 | 1.12 |
| 11-29 10:02 | +5 | NEAR | DOWN | 0.65 | 0.79 | 1.12 |
| 11-29 10:01 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 11-29 10:01 | +20 | SOL | DOWN | 0.66 | 0.87 | 1.86 |
| 11-29 10:01 | +15 | SOL | DOWN | 0.66 | 0.87 | 1.86 |
| 11-29 10:01 | +10 | SOL | DOWN | 0.66 | 0.77 | 0.81 |
