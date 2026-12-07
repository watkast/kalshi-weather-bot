# Range-Scalp Bot

*Updated Mon Dec 07 19:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82001 | 71504 | 10497 (194) | 2 | $-22356.99 | -4.3% |
| **+10¢** | 60946 | 48662 | 12284 (242) | 1 | $-21165.24 | -5.5% |
| **+15¢** | 51040 | 37825 | 13215 (306) | 2 | $-19056.05 | -5.9% |
| **+20¢** | 45423 | 31518 | 13905 (381) | 2 | $-17280.54 | -6.1% |
| **+10¢ (15¢ stop)** | 99603 | 99341 | 262 (156) | 0 | $-36787.71 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 19:57 | +10 stop | BNB | DOWN | 0.61 | 0.75 | 1.09 |
| 12-07 19:57 | +20 | BNB | DOWN | 0.61 | open |  |
| 12-07 19:57 | +15 | BNB | DOWN | 0.61 | open |  |
| 12-07 19:57 | +10 | BNB | DOWN | 0.62 | 0.75 | 0.99 |
| 12-07 19:57 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-07 19:54 | +10 stop | SOL | DOWN | 0.65 | 0.82 | 1.43 |
| 12-07 19:54 | +10 stop | SOL | UP | 0.42 | 0.55 | 0.94 |
| 12-07 19:53 | +10 stop | BTC | UP | 0.68 | 0.38 | -3.33 |
| 12-07 19:53 | +5 | BTC | UP | 0.68 | open |  |
| 12-07 19:52 | +10 stop | DOGE | DOWN | 0.54 | 0.67 | 0.96 |
| 12-07 19:52 | +10 stop | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 12-07 19:52 | +10 | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 12-07 19:52 | +5 | BNB | DOWN | 0.64 | 0.69 | 0.18 |
| 12-07 19:51 | +10 stop | XRP | DOWN | 0.66 | 0.81 | 1.23 |
| 12-07 19:51 | +5 | XRP | DOWN | 0.66 | 0.71 | 0.19 |
| 12-07 19:51 | +10 stop | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-07 19:51 | +10 | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-07 19:51 | +5 | HYPE | DOWN | 0.68 | 0.74 | 0.30 |
| 12-07 19:51 | +10 stop | SOL | UP | 0.64 | 0.46 | -2.15 |
| 12-07 19:51 | +15 | DOGE | UP | 0.56 | open |  |
| 12-07 19:51 | +5 | DOGE | UP | 0.56 | open |  |
| 12-07 19:50 | +10 stop | DOGE | UP | 0.67 | 0.51 | -1.94 |
| 12-07 19:50 | +10 stop | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-07 19:50 | +10 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-07 19:50 | +5 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-07 19:50 | +10 stop | DOGE | DOWN | 0.43 | 0.56 | 0.94 |
| 12-07 19:50 | +10 stop | HYPE | DOWN | 0.56 | 0.41 | -1.85 |
| 12-07 19:50 | +20 | HYPE | DOWN | 0.55 | 0.77 | 1.89 |
| 12-07 19:50 | +15 | HYPE | DOWN | 0.55 | 0.72 | 1.37 |
| 12-07 19:50 | +10 | HYPE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-07 19:50 | +5 | HYPE | DOWN | 0.56 | 0.65 | 0.56 |
| 12-07 19:49 | +10 stop | ZEC | UP | 0.69 | 0.85 | 1.36 |
| 12-07 19:49 | +15 | ZEC | UP | 0.70 | 0.85 | 1.26 |
| 12-07 19:49 | +10 | ZEC | UP | 0.70 | 0.85 | 1.26 |
| 12-07 19:49 | +5 | ZEC | UP | 0.70 | 0.78 | 0.52 |
| 12-07 19:49 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 12-07 19:48 | +10 stop | XRP | DOWN | 0.71 | 0.51 | -2.33 |
| 12-07 19:48 | +20 | XRP | DOWN | 0.71 | 0.93 | 1.95 |
| 12-07 19:48 | +15 | XRP | DOWN | 0.71 | 0.90 | 1.70 |
| 12-07 19:48 | +10 | XRP | DOWN | 0.71 | 0.81 | 0.75 |
