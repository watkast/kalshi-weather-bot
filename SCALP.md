# Range-Scalp Bot

*Updated Mon Dec 07 00:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81073 | 70719 | 10354 (187) | 5 | $-21947.06 | -4.3% |
| **+10¢** | 60273 | 48150 | 12123 (233) | 6 | $-20799.97 | -5.5% |
| **+15¢** | 50500 | 37449 | 13051 (295) | 6 | $-18737.18 | -5.9% |
| **+20¢** | 44948 | 31218 | 13730 (369) | 7 | $-16933.69 | -6.0% |
| **+10¢ (15¢ stop)** | 98445 | 98196 | 249 (149) | 1 | $-36266.63 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 00:10 | +10 stop | NEAR | UP | 0.68 | open |  |
| 12-07 00:08 | +10 stop | ETH | UP | 0.62 | 0.80 | 1.51 |
| 12-07 00:07 | +5 | BNB | UP | 0.64 | 0.72 | 0.51 |
| 12-07 00:07 | +10 stop | SOL | DOWN | 0.55 | 0.37 | -2.12 |
| 12-07 00:07 | +5 | SOL | DOWN | 0.55 | open |  |
| 12-07 00:06 | +10 stop | BNB | UP | 0.55 | 0.72 | 1.37 |
| 12-07 00:06 | +5 | BNB | UP | 0.54 | 0.60 | 0.25 |
| 12-07 00:05 | +10 stop | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-07 00:05 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-07 00:05 | +15 | ZEC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-07 00:05 | +10 stop | BNB | UP | 0.54 | 0.65 | 0.81 |
| 12-07 00:05 | +5 | BNB | UP | 0.57 | 0.65 | 0.46 |
| 12-07 00:05 | +10 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-07 00:05 | +5 | ZEC | DOWN | 0.71 | 0.79 | 0.55 |
| 12-07 00:05 | +10 stop | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-07 00:05 | +10 stop | ETH | DOWN | 0.63 | 0.46 | -2.05 |
| 12-07 00:05 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-07 00:05 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-07 00:05 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-07 00:05 | +5 | ETH | DOWN | 0.64 | open |  |
| 12-07 00:05 | +10 stop | XRP | DOWN | 0.64 | 0.48 | -1.95 |
| 12-07 00:05 | +15 | XRP | DOWN | 0.64 | open |  |
| 12-07 00:05 | +10 | XRP | DOWN | 0.64 | open |  |
| 12-07 00:05 | +5 | XRP | DOWN | 0.64 | open |  |
| 12-07 00:05 | +5 | BNB | DOWN | 0.43 | 0.54 | 0.74 |
| 12-07 00:04 | +5 | DOGE | UP | 0.61 | 0.74 | 0.99 |
| 12-07 00:04 | +10 stop | SOL | DOWN | 0.67 | 0.46 | -2.44 |
| 12-07 00:04 | +10 | SOL | DOWN | 0.67 | open |  |
| 12-07 00:04 | +5 | SOL | DOWN | 0.67 | 0.75 | 0.50 |
| 12-07 00:03 | +10 stop | NEAR | DOWN | 0.70 | 0.54 | -1.93 |
| 12-07 00:03 | +10 | NEAR | DOWN | 0.71 | open |  |
| 12-07 00:03 | +5 | NEAR | DOWN | 0.71 | open |  |
| 12-07 00:02 | +5 | ZEC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-07 00:02 | +5 | XRP | DOWN | 0.68 | 0.75 | 0.41 |
| 12-07 00:01 | +10 stop | DOGE | UP | 0.52 | 0.65 | 0.96 |
| 12-07 00:01 | +20 | DOGE | UP | 0.52 | 0.74 | 1.88 |
| 12-07 00:01 | +15 | DOGE | UP | 0.52 | 0.74 | 1.88 |
| 12-07 00:01 | +10 | DOGE | UP | 0.52 | 0.65 | 0.96 |
| 12-07 00:01 | +5 | DOGE | UP | 0.52 | 0.57 | 0.14 |
| 12-07 00:01 | +5 | SOL | DOWN | 0.67 | 0.72 | 0.19 |
