# Range-Scalp Bot

*Updated Thu Dec 31 20:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108609 | 94763 | 13846 (284) | 6 | $-29112.71 | -4.3% |
| **+10¢** | 80280 | 64043 | 16237 (355) | 5 | $-27773.44 | -5.5% |
| **+15¢** | 67123 | 49667 | 17456 (447) | 5 | $-24950.90 | -5.9% |
| **+20¢** | 59719 | 41366 | 18353 (550) | 6 | $-22391.79 | -6.0% |
| **+10¢ (15¢ stop)** | 130540 | 130150 | 390 (235) | 0 | $-46146.94 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 20:40 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-31 20:39 | +10 stop | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-31 20:39 | +10 stop | BTC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-31 20:39 | +5 | ETH | DOWN | 0.52 | 0.66 | 1.06 |
| 12-31 20:39 | +10 stop | HYPE | UP | 0.68 | 0.48 | -2.34 |
| 12-31 20:39 | +15 | HYPE | UP | 0.68 | open |  |
| 12-31 20:39 | +10 | HYPE | UP | 0.69 | open |  |
| 12-31 20:39 | +5 | HYPE | UP | 0.69 | open |  |
| 12-31 20:39 | +5 | ETH | UP | 0.41 | 0.60 | 1.56 |
| 12-31 20:38 | +15 | BNB | DOWN | 0.61 | 0.84 | 2.03 |
| 12-31 20:38 | +10 | BNB | DOWN | 0.61 | 0.72 | 0.73 |
| 12-31 20:38 | +10 stop | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-31 20:37 | +10 stop | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 12-31 20:36 | +5 | BNB | UP | 0.64 | open |  |
| 12-31 20:36 | +10 stop | ETH | UP | 0.59 | 0.40 | -2.24 |
| 12-31 20:36 | +10 | ETH | UP | 0.59 | open |  |
| 12-31 20:36 | +5 | ETH | UP | 0.59 | 0.64 | 0.16 |
| 12-31 20:36 | +10 stop | ZEC | UP | 0.56 | 0.39 | -2.05 |
| 12-31 20:36 | +15 | ZEC | UP | 0.56 | open |  |
| 12-31 20:36 | +10 | ZEC | UP | 0.56 | open |  |
| 12-31 20:35 | +10 stop | SOL | UP | 0.70 | 0.52 | -2.13 |
| 12-31 20:35 | +20 | SOL | UP | 0.70 | open |  |
| 12-31 20:35 | +15 | SOL | UP | 0.70 | open |  |
| 12-31 20:35 | +10 | SOL | UP | 0.70 | open |  |
| 12-31 20:35 | +5 | SOL | UP | 0.70 | open |  |
| 12-31 20:35 | +10 stop | DOGE | DOWN | 0.62 | 0.78 | 1.31 |
| 12-31 20:35 | +20 | DOGE | DOWN | 0.61 | 0.85 | 2.14 |
| 12-31 20:35 | +15 | DOGE | DOWN | 0.61 | 0.78 | 1.40 |
| 12-31 20:35 | +10 | DOGE | DOWN | 0.61 | 0.78 | 1.40 |
| 12-31 20:35 | +5 | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-31 20:35 | +10 stop | BNB | DOWN | 0.53 | 0.35 | -2.14 |
| 12-31 20:35 | +20 | BNB | DOWN | 0.52 | 0.72 | 1.67 |
| 12-31 20:35 | +15 | BNB | DOWN | 0.52 | 0.69 | 1.37 |
| 12-31 20:35 | +10 | BNB | DOWN | 0.52 | 0.69 | 1.37 |
| 12-31 20:35 | +5 | BNB | DOWN | 0.52 | 0.60 | 0.45 |
| 12-31 20:35 | +10 stop | BTC | DOWN | 0.65 | 0.50 | -1.84 |
| 12-31 20:35 | +10 | BTC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-31 20:35 | +5 | BTC | DOWN | 0.65 | 0.72 | 0.39 |
| 12-31 20:35 | +5 | ZEC | UP | 0.67 | open |  |
| 12-31 20:34 | +10 stop | ZEC | DOWN | 0.47 | 0.28 | -2.23 |
