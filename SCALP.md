# Range-Scalp Bot

*Updated Fri Dec 18 00:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89103 | 77718 | 11385 (229) | 2 | $-23987.35 | -4.3% |
| **+10¢** | 66107 | 52792 | 13315 (285) | 2 | $-22558.77 | -5.4% |
| **+15¢** | 55338 | 41011 | 14327 (362) | 4 | $-20257.93 | -5.8% |
| **+20¢** | 49243 | 34180 | 15063 (444) | 6 | $-18199.48 | -5.9% |
| **+10¢ (15¢ stop)** | 107837 | 107533 | 304 (185) | 1 | $-39198.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 00:25 | +5 | XRP | DOWN | 0.66 | 0.80 | 1.12 |
| 12-18 00:24 | +10 stop | XRP | DOWN | 0.71 | open |  |
| 12-18 00:24 | +10 | XRP | DOWN | 0.68 | 0.80 | 0.92 |
| 12-18 00:24 | +5 | XRP | DOWN | 0.65 | 0.72 | 0.39 |
| 12-18 00:24 | +10 stop | DOGE | UP | 0.61 | 0.74 | 0.99 |
| 12-18 00:24 | +20 | DOGE | UP | 0.61 | 0.82 | 1.82 |
| 12-18 00:24 | +15 | DOGE | UP | 0.62 | 0.82 | 1.73 |
| 12-18 00:24 | +10 | DOGE | UP | 0.61 | 0.74 | 0.99 |
| 12-18 00:24 | +5 | DOGE | UP | 0.61 | 0.74 | 0.99 |
| 12-18 00:23 | +10 stop | HYPE | UP | 0.55 | 0.30 | -2.83 |
| 12-18 00:23 | +5 | HYPE | UP | 0.54 | open |  |
| 12-18 00:23 | +10 stop | HYPE | UP | 0.51 | 0.67 | 1.26 |
| 12-18 00:23 | +5 | HYPE | UP | 0.51 | 0.67 | 1.26 |
| 12-18 00:23 | +10 stop | SOL | UP | 0.56 | 0.67 | 0.75 |
| 12-18 00:23 | +10 | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-18 00:23 | +5 | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-18 00:21 | +10 stop | NEAR | UP | 0.65 | 0.76 | 0.81 |
| 12-18 00:20 | +10 | BNB | UP | 0.62 | open |  |
| 12-18 00:19 | +10 stop | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-18 00:19 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
| 12-18 00:19 | +10 stop | BNB | UP | 0.65 | 0.24 | -4.39 |
| 12-18 00:19 | +5 | BNB | UP | 0.64 | open |  |
| 12-18 00:19 | +10 stop | HYPE | UP | 0.64 | 0.74 | 0.69 |
| 12-18 00:18 | +10 stop | NEAR | UP | 0.68 | 0.53 | -1.84 |
| 12-18 00:18 | +5 | XRP | UP | 0.67 | 0.73 | 0.30 |
| 12-18 00:18 | +10 stop | BNB | UP | 0.53 | 0.63 | 0.66 |
| 12-18 00:18 | +20 | BNB | UP | 0.53 | open |  |
| 12-18 00:18 | +15 | BNB | UP | 0.55 | open |  |
| 12-18 00:18 | +10 | BNB | UP | 0.55 | 0.65 | 0.66 |
| 12-18 00:18 | +5 | BNB | UP | 0.55 | 0.63 | 0.45 |
| 12-18 00:17 | +10 stop | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-18 00:17 | +20 | BTC | UP | 0.67 | open |  |
| 12-18 00:17 | +15 | BTC | UP | 0.67 | 0.82 | 1.23 |
| 12-18 00:17 | +10 | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-18 00:17 | +5 | BTC | UP | 0.67 | 0.72 | 0.19 |
| 12-18 00:16 | +10 stop | SOL | UP | 0.69 | 0.81 | 0.94 |
| 12-18 00:16 | +20 | SOL | UP | 0.69 | open |  |
| 12-18 00:16 | +15 | SOL | UP | 0.69 | open |  |
| 12-18 00:16 | +10 | SOL | UP | 0.69 | 0.81 | 0.94 |
| 12-18 00:16 | +5 | SOL | UP | 0.69 | 0.74 | 0.21 |
