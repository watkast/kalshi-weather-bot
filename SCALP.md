# Range-Scalp Bot

*Updated Tue Dec 01 08:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77192 | 67314 | 9878 (172) | 0 | $-21047.20 | -4.3% |
| **+10¢** | 57458 | 45912 | 11546 (219) | 0 | $-19758.39 | -5.5% |
| **+15¢** | 48120 | 35687 | 12433 (279) | 0 | $-17797.06 | -5.9% |
| **+20¢** | 42815 | 29732 | 13083 (349) | 0 | $-16141.76 | -6.0% |
| **+10¢ (15¢ stop)** | 93998 | 93769 | 229 (138) | 0 | $-34926.60 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 07:56 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-01 07:56 | +20 | DOGE | DOWN | 0.65 | 0.93 | 2.55 |
| 12-01 07:56 | +15 | DOGE | DOWN | 0.67 | 0.93 | 2.35 |
| 12-01 07:56 | +10 | DOGE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-01 07:56 | +5 | DOGE | DOWN | 0.66 | 0.77 | 0.81 |
| 12-01 07:56 | +10 stop | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-01 07:53 | +10 stop | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-01 07:53 | +10 stop | DOGE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-01 07:53 | +10 stop | NEAR | UP | 0.62 | 0.46 | -1.95 |
| 12-01 07:53 | +20 | NEAR | UP | 0.62 | 0.85 | 2.04 |
| 12-01 07:53 | +15 | NEAR | UP | 0.62 | 0.85 | 2.04 |
| 12-01 07:53 | +10 | NEAR | UP | 0.62 | 0.85 | 2.04 |
| 12-01 07:53 | +5 | NEAR | UP | 0.63 | 0.85 | 1.94 |
| 12-01 07:52 | +10 stop | XRP | DOWN | 0.69 | 0.82 | 1.04 |
| 12-01 07:52 | +5 | XRP | DOWN | 0.69 | 0.82 | 1.04 |
| 12-01 07:51 | +10 stop | BTC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-01 07:51 | +10 stop | DOGE | UP | 0.55 | 0.37 | -2.15 |
| 12-01 07:51 | +10 stop | ZEC | UP | 0.67 | 0.45 | -2.54 |
| 12-01 07:51 | +5 | SOL | DOWN | 0.70 | 0.75 | 0.21 |
| 12-01 07:51 | +10 stop | XRP | UP | 0.55 | 0.32 | -2.64 |
| 12-01 07:50 | +5 | BNB | DOWN | 0.59 | 0.66 | 0.37 |
| 12-01 07:50 | +10 stop | BNB | DOWN | 0.55 | 0.66 | 0.76 |
| 12-01 07:50 | +20 | BNB | DOWN | 0.57 | 0.81 | 2.11 |
| 12-01 07:50 | +15 | BNB | DOWN | 0.57 | 0.72 | 1.17 |
| 12-01 07:50 | +10 | BNB | DOWN | 0.57 | 0.72 | 1.17 |
| 12-01 07:50 | +5 | BNB | DOWN | 0.57 | 0.64 | 0.35 |
| 12-01 07:50 | +10 stop | ZEC | UP | 0.59 | 0.73 | 1.09 |
| 12-01 07:50 | +15 | HYPE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-01 07:50 | +10 | HYPE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-01 07:50 | +5 | HYPE | DOWN | 0.71 | 0.78 | 0.42 |
| 12-01 07:49 | +10 stop | SOL | DOWN | 0.64 | 0.75 | 0.77 |
| 12-01 07:49 | +20 | SOL | DOWN | 0.64 | 0.84 | 1.73 |
| 12-01 07:49 | +15 | SOL | DOWN | 0.64 | 0.82 | 1.52 |
| 12-01 07:49 | +10 | SOL | DOWN | 0.64 | 0.75 | 0.77 |
| 12-01 07:49 | +5 | SOL | DOWN | 0.64 | 0.70 | 0.26 |
| 12-01 07:49 | +10 stop | DOGE | UP | 0.68 | 0.80 | 0.92 |
| 12-01 07:49 | +10 stop | XRP | DOWN | 0.62 | 0.45 | -2.05 |
| 12-01 07:49 | +20 | XRP | DOWN | 0.62 | 0.82 | 1.72 |
| 12-01 07:49 | +15 | XRP | DOWN | 0.62 | 0.82 | 1.72 |
| 12-01 07:49 | +10 | XRP | DOWN | 0.62 | 0.73 | 0.79 |
