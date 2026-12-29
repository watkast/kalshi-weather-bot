# Range-Scalp Bot

*Updated Tue Dec 29 14:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105697 | 92209 | 13488 (279) | 2 | $-28389.63 | -4.3% |
| **+10¢** | 78134 | 62321 | 15813 (347) | 1 | $-27111.52 | -5.5% |
| **+15¢** | 65344 | 48349 | 16995 (434) | 1 | $-24304.06 | -5.9% |
| **+20¢** | 58160 | 40285 | 17875 (535) | 2 | $-21854.81 | -6.0% |
| **+10¢ (15¢ stop)** | 127192 | 126813 | 379 (227) | 0 | $-45019.89 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 14:43 | +10 stop | DOGE | DOWN | 0.70 | 0.28 | -4.50 |
| 12-29 14:43 | +5 | DOGE | DOWN | 0.69 | open |  |
| 12-29 14:42 | +10 stop | HYPE | UP | 0.67 | 0.95 | 2.61 |
| 12-29 14:42 | +20 | HYPE | UP | 0.67 | 0.95 | 2.61 |
| 12-29 14:42 | +15 | HYPE | UP | 0.69 | 0.95 | 2.42 |
| 12-29 14:42 | +10 | HYPE | UP | 0.71 | 0.95 | 2.22 |
| 12-29 14:42 | +5 | HYPE | UP | 0.71 | 0.76 | 0.22 |
| 12-29 14:41 | +10 stop | BNB | DOWN | 0.57 | 0.84 | 2.42 |
| 12-29 14:41 | +10 stop | ETH | DOWN | 0.56 | 0.79 | 2.00 |
| 12-29 14:40 | +10 stop | DOGE | UP | 0.61 | 0.44 | -2.05 |
| 12-29 14:40 | +10 | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-29 14:40 | +5 | XRP | UP | 0.62 | 0.81 | 1.62 |
| 12-29 14:40 | +10 stop | BNB | UP | 0.43 | 0.59 | 1.25 |
| 12-29 14:40 | +10 stop | DOGE | UP | 0.51 | 0.64 | 0.95 |
| 12-29 14:40 | +10 | DOGE | UP | 0.46 | 0.64 | 1.45 |
| 12-29 14:40 | +10 stop | ETH | UP | 0.39 | 0.61 | 1.86 |
| 12-29 14:40 | +10 stop | XRP | UP | 0.57 | 0.39 | -2.15 |
| 12-29 14:40 | +10 | XRP | UP | 0.56 | 0.81 | 2.21 |
| 12-29 14:40 | +5 | XRP | UP | 0.56 | 0.64 | 0.45 |
| 12-29 14:39 | +10 stop | XRP | DOWN | 0.39 | 0.54 | 1.15 |
| 12-29 14:39 | +10 | XRP | DOWN | 0.39 | 0.54 | 1.15 |
| 12-29 14:39 | +5 | XRP | DOWN | 0.39 | 0.54 | 1.15 |
| 12-29 14:39 | +15 | SOL | UP | 0.55 | 0.79 | 2.10 |
| 12-29 14:39 | +10 stop | BNB | DOWN | 0.60 | 0.39 | -2.42 |
| 12-29 14:39 | +20 | BNB | DOWN | 0.59 | 0.84 | 2.24 |
| 12-29 14:39 | +15 | BNB | DOWN | 0.59 | 0.84 | 2.24 |
| 12-29 14:39 | +10 | BNB | DOWN | 0.58 | 0.84 | 2.32 |
| 12-29 14:39 | +5 | BNB | DOWN | 0.58 | 0.84 | 2.32 |
| 12-29 14:39 | +10 stop | DOGE | DOWN | 0.63 | 0.32 | -3.43 |
| 12-29 14:39 | +5 | DOGE | DOWN | 0.63 | 0.72 | 0.58 |
| 12-29 14:39 | +10 stop | ETH | DOWN | 0.62 | 0.39 | -2.64 |
| 12-29 14:39 | +20 | ETH | DOWN | 0.62 | 0.93 | 2.91 |
| 12-29 14:39 | +15 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-29 14:39 | +10 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-29 14:39 | +5 | ETH | DOWN | 0.63 | 0.79 | 1.31 |
| 12-29 14:39 | +10 stop | SOL | UP | 0.54 | 0.79 | 2.20 |
| 12-29 14:39 | +10 | SOL | UP | 0.54 | 0.79 | 2.20 |
| 12-29 14:39 | +5 | SOL | UP | 0.54 | 0.79 | 2.20 |
| 12-29 14:38 | +10 stop | HYPE | UP | 0.44 | 0.64 | 1.65 |
| 12-29 14:38 | +20 | HYPE | UP | 0.43 | 0.64 | 1.75 |
