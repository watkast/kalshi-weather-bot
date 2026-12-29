# Range-Scalp Bot

*Updated Tue Dec 29 14:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105685 | 92197 | 13488 (279) | 0 | $-28402.97 | -4.3% |
| **+10¢** | 78122 | 62309 | 15813 (347) | 0 | $-27129.67 | -5.5% |
| **+15¢** | 65336 | 48341 | 16995 (434) | 0 | $-24319.42 | -5.9% |
| **+20¢** | 58154 | 40279 | 17875 (535) | 1 | $-21870.24 | -6.0% |
| **+10¢ (15¢ stop)** | 127173 | 126794 | 379 (227) | 0 | $-45015.52 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 14:32 | +10 stop | DOGE | UP | 0.70 | 0.83 | 1.05 |
| 12-29 14:32 | +20 | DOGE | UP | 0.70 | open |  |
| 12-29 14:32 | +15 | DOGE | UP | 0.70 | 0.87 | 1.47 |
| 12-29 14:32 | +10 | DOGE | UP | 0.71 | 0.83 | 0.95 |
| 12-29 14:32 | +5 | DOGE | UP | 0.71 | 0.76 | 0.22 |
| 12-29 14:30 | +10 stop | HYPE | UP | 0.52 | 0.84 | 2.92 |
| 12-29 14:30 | +20 | HYPE | UP | 0.53 | 0.84 | 2.82 |
| 12-29 14:30 | +15 | HYPE | UP | 0.53 | 0.84 | 2.82 |
| 12-29 14:30 | +10 | HYPE | UP | 0.54 | 0.84 | 2.72 |
| 12-29 14:30 | +5 | HYPE | UP | 0.54 | 0.59 | 0.15 |
| 12-29 14:30 | +10 stop | ZEC | UP | 0.55 | 0.94 | 3.62 |
| 12-29 14:30 | +20 | ZEC | UP | 0.55 | 0.94 | 3.62 |
| 12-29 14:30 | +15 | ZEC | UP | 0.55 | 0.94 | 3.62 |
| 12-29 14:30 | +10 | ZEC | UP | 0.55 | 0.94 | 3.62 |
| 12-29 14:30 | +5 | ZEC | UP | 0.55 | 0.63 | 0.45 |
| 12-29 14:27 | +10 stop | ZEC | UP | 0.71 | 0.55 | -1.93 |
| 12-29 14:27 | +10 | ZEC | UP | 0.71 | 0.89 | 1.58 |
| 12-29 14:27 | +5 | ZEC | UP | 0.71 | 0.89 | 1.58 |
| 12-29 14:26 | +10 stop | ZEC | DOWN | 0.43 | 0.56 | 0.94 |
| 12-29 14:26 | +10 | ZEC | DOWN | 0.42 | 0.56 | 1.04 |
| 12-29 14:26 | +5 | ZEC | DOWN | 0.39 | 0.56 | 1.35 |
| 12-29 14:25 | +10 stop | BTC | DOWN | 0.54 | 0.36 | -2.15 |
| 12-29 14:25 | +10 stop | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-29 14:25 | +10 | BTC | DOWN | 0.62 | yes | -6.37 |
| 12-29 14:25 | +5 | BTC | DOWN | 0.62 | yes | -6.37 |
| 12-29 14:24 | +10 stop | BTC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-29 14:24 | +20 | BTC | DOWN | 0.55 | yes | -5.68 |
| 12-29 14:24 | +15 | BTC | DOWN | 0.55 | yes | -5.68 |
| 12-29 14:24 | +10 | BTC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-29 14:24 | +5 | BTC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-29 14:24 | +10 stop | NEAR | DOWN | 0.62 | 0.46 | -1.95 |
| 12-29 14:24 | +20 | NEAR | DOWN | 0.62 | yes | -6.37 |
| 12-29 14:24 | +10 | NEAR | DOWN | 0.63 | yes | -6.47 |
| 12-29 14:24 | +5 | NEAR | DOWN | 0.63 | yes | -6.47 |
| 12-29 14:23 | +10 stop | ETH | UP | 0.61 | 0.75 | 1.09 |
| 12-29 14:23 | +10 stop | XRP | UP | 0.64 | 0.81 | 1.42 |
| 12-29 14:23 | +5 | HYPE | UP | 0.60 | 0.75 | 1.19 |
| 12-29 14:22 | +10 stop | XRP | DOWN | 0.57 | 0.42 | -1.86 |
| 12-29 14:21 | +10 stop | BNB | UP | 0.58 | 0.69 | 0.77 |
| 12-29 14:21 | +10 stop | SOL | UP | 0.59 | 0.76 | 1.40 |
