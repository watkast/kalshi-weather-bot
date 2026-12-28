# Range-Scalp Bot

*Updated Mon Dec 28 11:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104695 | 91368 | 13327 (271) | 0 | $-27935.11 | -4.2% |
| **+10¢** | 77388 | 61766 | 15622 (331) | 0 | $-26678.39 | -5.5% |
| **+15¢** | 64728 | 47940 | 16788 (415) | 0 | $-23842.10 | -5.9% |
| **+20¢** | 57610 | 39945 | 17665 (515) | 0 | $-21446.29 | -5.9% |
| **+10¢ (15¢ stop)** | 125951 | 125584 | 367 (219) | 0 | $-44544.12 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 11:11 | +10 stop | XRP | UP | 0.55 | 0.71 | 1.27 |
| 12-28 11:09 | +10 stop | DOGE | UP | 0.62 | 0.74 | 0.89 |
| 12-28 11:09 | +15 | DOGE | UP | 0.62 | 0.87 | 2.25 |
| 12-28 11:09 | +10 | DOGE | UP | 0.62 | 0.74 | 0.89 |
| 12-28 11:09 | +5 | DOGE | UP | 0.62 | 0.71 | 0.58 |
| 12-28 11:09 | +10 stop | XRP | UP | 0.62 | 0.46 | -1.95 |
| 12-28 11:09 | +5 | NEAR | UP | 0.63 | 0.85 | 1.94 |
| 12-28 11:08 | +10 stop | NEAR | DOWN | 0.57 | 0.35 | -2.54 |
| 12-28 11:08 | +20 | NEAR | DOWN | 0.57 | yes | -5.88 |
| 12-28 11:08 | +15 | NEAR | DOWN | 0.57 | yes | -5.88 |
| 12-28 11:08 | +10 | NEAR | DOWN | 0.58 | yes | -5.98 |
| 12-28 11:08 | +5 | NEAR | DOWN | 0.58 | 0.64 | 0.25 |
| 12-28 11:08 | +10 stop | XRP | UP | 0.48 | 0.67 | 1.57 |
| 12-28 11:07 | +10 stop | XRP | DOWN | 0.63 | 0.38 | -2.84 |
| 12-28 11:06 | +10 stop | BNB | UP | 0.61 | 0.78 | 1.40 |
| 12-28 11:06 | +5 | BNB | UP | 0.56 | 0.78 | 1.87 |
| 12-28 11:06 | +10 stop | SOL | UP | 0.48 | 0.63 | 1.15 |
| 12-28 11:06 | +10 stop | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-28 11:06 | +10 stop | XRP | UP | 0.60 | 0.42 | -2.15 |
| 12-28 11:03 | +10 stop | BNB | UP | 0.60 | 0.84 | 2.13 |
| 12-28 11:03 | +10 stop | ETH | UP | 0.58 | 0.95 | 3.53 |
| 12-28 11:03 | +10 stop | HYPE | UP | 0.63 | 0.83 | 1.73 |
| 12-28 11:03 | +10 stop | XRP | UP | 0.57 | 0.92 | 3.23 |
| 12-28 11:03 | +5 | BNB | UP | 0.60 | 0.84 | 2.13 |
| 12-28 11:03 | +10 stop | BTC | UP | 0.63 | 0.94 | 2.93 |
| 12-28 11:03 | +5 | HYPE | UP | 0.63 | 0.83 | 1.73 |
| 12-28 11:03 | +5 | BNB | DOWN | 0.50 | 0.57 | 0.34 |
| 12-28 11:02 | +10 stop | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-28 11:02 | +5 | BNB | DOWN | 0.49 | 0.57 | 0.44 |
| 12-28 11:02 | +10 stop | NEAR | UP | 0.70 | 0.85 | 1.25 |
| 12-28 11:02 | +20 | NEAR | UP | 0.70 | 0.90 | 1.78 |
| 12-28 11:02 | +15 | NEAR | UP | 0.70 | 0.90 | 1.78 |
| 12-28 11:02 | +10 | NEAR | UP | 0.70 | 0.85 | 1.25 |
| 12-28 11:02 | +5 | NEAR | UP | 0.70 | 0.85 | 1.25 |
| 12-28 11:02 | +5 | HYPE | DOWN | 0.52 | 0.58 | 0.24 |
| 12-28 11:01 | +10 stop | HYPE | DOWN | 0.60 | 0.40 | -2.34 |
| 12-28 11:01 | +20 | HYPE | DOWN | 0.60 | yes | -6.17 |
| 12-28 11:01 | +15 | HYPE | DOWN | 0.60 | yes | -6.17 |
| 12-28 11:01 | +10 | HYPE | DOWN | 0.60 | yes | -6.17 |
| 12-28 11:01 | +5 | HYPE | DOWN | 0.61 | 0.69 | 0.48 |
