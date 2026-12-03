# Range-Scalp Bot

*Updated Thu Dec 03 02:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77958 | 67987 | 9971 (173) | 0 | $-21240.25 | -4.3% |
| **+10¢** | 58005 | 46340 | 11665 (220) | 0 | $-20020.41 | -5.5% |
| **+15¢** | 48578 | 36018 | 12560 (280) | 2 | $-18045.27 | -5.9% |
| **+20¢** | 43223 | 30007 | 13216 (350) | 3 | $-16378.03 | -6.0% |
| **+10¢ (15¢ stop)** | 94935 | 94706 | 229 (138) | 0 | $-35301.80 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 02:21 | +10 stop | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-03 02:21 | +10 | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-03 02:21 | +5 | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-03 02:18 | +10 stop | BNB | DOWN | 0.69 | 0.84 | 1.25 |
| 12-03 02:18 | +10 | BNB | DOWN | 0.69 | 0.84 | 1.25 |
| 12-03 02:18 | +5 | BNB | DOWN | 0.69 | 0.77 | 0.52 |
| 12-03 02:18 | +10 stop | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-03 02:18 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-03 02:18 | +15 | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-03 02:18 | +10 | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-03 02:18 | +5 | DOGE | DOWN | 0.71 | 0.79 | 0.53 |
| 12-03 02:18 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-03 02:18 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-03 02:18 | +10 | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-03 02:18 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-03 02:18 | +10 stop | NEAR | DOWN | 0.65 | 0.76 | 0.81 |
| 12-03 02:18 | +20 | NEAR | DOWN | 0.65 | open |  |
| 12-03 02:18 | +15 | NEAR | DOWN | 0.64 | open |  |
| 12-03 02:18 | +10 | NEAR | DOWN | 0.64 | 0.76 | 0.90 |
| 12-03 02:18 | +5 | NEAR | DOWN | 0.65 | 0.71 | 0.29 |
| 12-03 02:16 | +10 stop | HYPE | DOWN | 0.69 | 0.82 | 0.99 |
| 12-03 02:16 | +20 | HYPE | DOWN | 0.69 | 0.93 | 2.16 |
| 12-03 02:16 | +15 | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-03 02:16 | +10 | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-03 02:16 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.26 |
| 12-03 02:16 | +10 stop | BTC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-03 02:16 | +20 | BTC | DOWN | 0.61 | 0.81 | 1.72 |
| 12-03 02:16 | +15 | BTC | DOWN | 0.61 | 0.77 | 1.30 |
| 12-03 02:16 | +10 | BTC | DOWN | 0.61 | 0.74 | 0.99 |
| 12-03 02:16 | +5 | BTC | DOWN | 0.61 | 0.66 | 0.17 |
| 12-03 02:16 | +10 stop | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-03 02:16 | +20 | BNB | DOWN | 0.69 | open |  |
| 12-03 02:16 | +15 | BNB | DOWN | 0.69 | 0.84 | 1.25 |
| 12-03 02:16 | +10 | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-03 02:16 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.21 |
| 12-03 02:16 | +10 stop | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-03 02:16 | +20 | SOL | DOWN | 0.66 | 0.88 | 1.96 |
| 12-03 02:16 | +15 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-03 02:16 | +10 | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-03 02:16 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
