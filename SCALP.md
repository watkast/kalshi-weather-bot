# Range-Scalp Bot

*Updated Mon Dec 07 00:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81101 | 70741 | 10360 (187) | 0 | $-21971.56 | -4.3% |
| **+10¢** | 60295 | 48164 | 12131 (233) | 0 | $-20832.47 | -5.5% |
| **+15¢** | 50520 | 37461 | 13059 (295) | 0 | $-18766.27 | -5.9% |
| **+20¢** | 44965 | 31226 | 13739 (369) | 0 | $-16972.42 | -6.0% |
| **+10¢ (15¢ stop)** | 98483 | 98234 | 249 (149) | 0 | $-36280.41 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 00:28 | +10 stop | BTC | UP | 0.39 | 0.55 | 1.25 |
| 12-07 00:27 | +10 stop | BNB | DOWN | 0.67 | 0.92 | 2.23 |
| 12-07 00:27 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-07 00:27 | +10 stop | ETH | DOWN | 0.66 | 0.89 | 2.07 |
| 12-07 00:25 | +10 stop | XRP | UP | 0.57 | 0.88 | 2.84 |
| 12-07 00:25 | +10 stop | ETH | DOWN | 0.57 | 0.40 | -2.05 |
| 12-07 00:24 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.70 |
| 12-07 00:24 | +10 stop | BNB | UP | 0.65 | 0.44 | -2.44 |
| 12-07 00:24 | +10 stop | HYPE | DOWN | 0.64 | 0.85 | 1.82 |
| 12-07 00:24 | +5 | HYPE | DOWN | 0.63 | 0.72 | 0.58 |
| 12-07 00:24 | +5 | XRP | DOWN | 0.51 | 0.68 | 1.36 |
| 12-07 00:24 | +10 stop | NEAR | DOWN | 0.60 | 0.70 | 0.68 |
| 12-07 00:24 | +10 stop | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-07 00:24 | +10 stop | XRP | DOWN | 0.52 | 0.35 | -2.04 |
| 12-07 00:24 | +15 | NEAR | DOWN | 0.63 | 0.84 | 1.83 |
| 12-07 00:24 | +10 | NEAR | DOWN | 0.62 | 0.84 | 1.93 |
| 12-07 00:24 | +5 | NEAR | DOWN | 0.62 | 0.70 | 0.48 |
| 12-07 00:23 | +5 | HYPE | UP | 0.47 | 0.60 | 0.95 |
| 12-07 00:23 | +10 stop | SOL | UP | 0.53 | 0.34 | -2.24 |
| 12-07 00:22 | +5 | BNB | UP | 0.71 | no | -7.25 |
| 12-07 00:22 | +10 stop | ETH | UP | 0.64 | 0.46 | -2.15 |
| 12-07 00:22 | +10 stop | DOGE | DOWN | 0.64 | 0.86 | 1.94 |
| 12-07 00:22 | +15 | DOGE | DOWN | 0.64 | 0.86 | 1.94 |
| 12-07 00:22 | +10 | DOGE | DOWN | 0.64 | 0.86 | 1.94 |
| 12-07 00:22 | +5 | DOGE | DOWN | 0.64 | 0.70 | 0.28 |
| 12-07 00:22 | +10 stop | BNB | UP | 0.66 | 0.46 | -2.34 |
| 12-07 00:22 | +5 | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-07 00:22 | +5 | BNB | UP | 0.53 | 0.65 | 0.87 |
| 12-07 00:22 | +10 stop | HYPE | UP | 0.53 | 0.28 | -2.83 |
| 12-07 00:22 | +20 | HYPE | UP | 0.53 | no | -5.48 |
| 12-07 00:22 | +15 | HYPE | UP | 0.53 | no | -5.48 |
| 12-07 00:22 | +10 | HYPE | UP | 0.53 | no | -5.48 |
| 12-07 00:22 | +5 | HYPE | UP | 0.53 | 0.59 | 0.25 |
| 12-07 00:22 | +5 | XRP | DOWN | 0.52 | 0.58 | 0.29 |
| 12-07 00:21 | +10 stop | HYPE | DOWN | 0.33 | 0.55 | 1.86 |
| 12-07 00:21 | +20 | HYPE | DOWN | 0.34 | 0.55 | 1.76 |
| 12-07 00:21 | +15 | HYPE | DOWN | 0.34 | 0.55 | 1.76 |
| 12-07 00:21 | +10 | HYPE | DOWN | 0.34 | 0.55 | 1.76 |
| 12-07 00:21 | +5 | HYPE | DOWN | 0.34 | 0.55 | 1.76 |
| 12-07 00:21 | +10 stop | XRP | DOWN | 0.63 | 0.46 | -2.06 |
