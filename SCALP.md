# Range-Scalp Bot

*Updated Mon Dec 07 00:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81115 | 70755 | 10360 (187) | 4 | $-21965.84 | -4.3% |
| **+10¢** | 60301 | 48170 | 12131 (233) | 5 | $-20826.45 | -5.5% |
| **+15¢** | 50525 | 37466 | 13059 (295) | 4 | $-18759.45 | -5.9% |
| **+20¢** | 44970 | 31231 | 13739 (369) | 4 | $-16962.88 | -6.0% |
| **+10¢ (15¢ stop)** | 98504 | 98255 | 249 (149) | 1 | $-36298.31 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 00:41 | +5 | BNB | DOWN | 0.60 | open |  |
| 12-07 00:40 | +10 stop | ETH | UP | 0.67 | 0.84 | 1.45 |
| 12-07 00:40 | +5 | ETH | UP | 0.67 | 0.73 | 0.30 |
| 12-07 00:40 | +10 stop | BNB | DOWN | 0.64 | open |  |
| 12-07 00:40 | +10 stop | SOL | DOWN | 0.70 | 0.49 | -2.43 |
| 12-07 00:40 | +10 stop | BTC | UP | 0.65 | 0.49 | -1.94 |
| 12-07 00:37 | +10 stop | ZEC | UP | 0.67 | 0.51 | -1.94 |
| 12-07 00:37 | +10 stop | SOL | UP | 0.57 | 0.39 | -2.15 |
| 12-07 00:37 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
| 12-07 00:36 | +10 stop | DOGE | UP | 0.63 | 0.47 | -1.93 |
| 12-07 00:36 | +5 | DOGE | UP | 0.60 | open |  |
| 12-07 00:35 | +10 stop | HYPE | UP | 0.67 | 0.52 | -1.84 |
| 12-07 00:35 | +10 | HYPE | UP | 0.67 | open |  |
| 12-07 00:34 | +10 stop | BNB | UP | 0.71 | 0.86 | 1.26 |
| 12-07 00:34 | +10 stop | HYPE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-07 00:34 | +10 | HYPE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-07 00:34 | +10 stop | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-07 00:34 | +5 | ZEC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-07 00:33 | +10 stop | BTC | UP | 0.57 | 0.68 | 0.76 |
| 12-07 00:33 | +5 | ZEC | DOWN | 0.59 | 0.66 | 0.37 |
| 12-07 00:33 | +5 | HYPE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-07 00:33 | +10 stop | BNB | UP | 0.56 | 0.67 | 0.76 |
| 12-07 00:33 | +5 | ETH | UP | 0.60 | 0.70 | 0.68 |
| 12-07 00:33 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-07 00:33 | +10 stop | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-07 00:33 | +20 | NEAR | DOWN | 0.71 | 0.93 | 2.03 |
| 12-07 00:33 | +15 | NEAR | DOWN | 0.71 | 0.86 | 1.26 |
| 12-07 00:33 | +10 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-07 00:33 | +5 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-07 00:32 | +10 stop | BTC | DOWN | 0.56 | 0.37 | -2.25 |
| 12-07 00:32 | +20 | BTC | DOWN | 0.56 | open |  |
| 12-07 00:32 | +15 | BTC | DOWN | 0.56 | open |  |
| 12-07 00:32 | +10 | BTC | DOWN | 0.57 | open |  |
| 12-07 00:32 | +5 | BTC | DOWN | 0.57 | open |  |
| 12-07 00:32 | +10 stop | ETH | DOWN | 0.50 | 0.29 | -2.43 |
| 12-07 00:32 | +20 | ETH | DOWN | 0.50 | open |  |
| 12-07 00:32 | +15 | ETH | DOWN | 0.51 | open |  |
| 12-07 00:32 | +10 | ETH | DOWN | 0.50 | open |  |
| 12-07 00:32 | +5 | ETH | DOWN | 0.50 | 0.55 | 0.14 |
| 12-07 00:32 | +10 stop | BNB | DOWN | 0.59 | 0.43 | -1.95 |
