# Range-Scalp Bot

*Updated Tue Dec 01 08:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77205 | 67327 | 9878 (172) | 3 | $-21042.40 | -4.3% |
| **+10¢** | 57469 | 45923 | 11546 (219) | 4 | $-19745.26 | -5.5% |
| **+15¢** | 48131 | 35698 | 12433 (279) | 4 | $-17780.50 | -5.9% |
| **+20¢** | 42824 | 29741 | 13083 (349) | 5 | $-16122.36 | -6.0% |
| **+10¢ (15¢ stop)** | 94022 | 93793 | 229 (138) | 1 | $-34934.59 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 08:10 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 12-01 08:10 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-01 08:10 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-01 08:10 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-01 08:10 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-01 08:07 | +10 stop | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-01 08:07 | +10 stop | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-01 08:06 | +10 stop | BNB | DOWN | 0.68 | 0.80 | 0.92 |
| 12-01 08:06 | +20 | BNB | DOWN | 0.68 | open |  |
| 12-01 08:06 | +15 | BNB | DOWN | 0.68 | 0.85 | 1.45 |
| 12-01 08:06 | +10 | BNB | DOWN | 0.68 | 0.80 | 0.92 |
| 12-01 08:06 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 12-01 08:06 | +10 stop | NEAR | DOWN | 0.63 | 0.79 | 1.31 |
| 12-01 08:06 | +10 stop | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-01 08:06 | +20 | BTC | DOWN | 0.58 | 0.79 | 1.80 |
| 12-01 08:06 | +15 | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-01 08:06 | +10 | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-01 08:06 | +5 | BTC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-01 08:05 | +10 stop | XRP | DOWN | 0.64 | 0.75 | 0.79 |
| 12-01 08:05 | +10 stop | SOL | UP | 0.70 | 0.48 | -2.53 |
| 12-01 08:05 | +20 | SOL | UP | 0.70 | open |  |
| 12-01 08:05 | +15 | SOL | UP | 0.70 | open |  |
| 12-01 08:05 | +10 | SOL | UP | 0.70 | open |  |
| 12-01 08:05 | +5 | SOL | UP | 0.70 | open |  |
| 12-01 08:05 | +10 stop | ETH | UP | 0.61 | 0.44 | -2.10 |
| 12-01 08:05 | +20 | ETH | UP | 0.62 | open |  |
| 12-01 08:05 | +15 | ETH | UP | 0.63 | open |  |
| 12-01 08:05 | +10 | ETH | UP | 0.63 | open |  |
| 12-01 08:05 | +5 | ETH | UP | 0.63 | open |  |
| 12-01 08:05 | +10 stop | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-01 08:05 | +10 stop | DOGE | DOWN | 0.68 | 0.79 | 0.78 |
| 12-01 08:04 | +10 stop | HYPE | DOWN | 0.61 | 0.75 | 1.09 |
| 12-01 08:04 | +10 stop | XRP | UP | 0.66 | 0.43 | -2.64 |
| 12-01 08:03 | +10 stop | ZEC | UP | 0.66 | 0.44 | -2.54 |
| 12-01 08:03 | +20 | ZEC | UP | 0.66 | open |  |
| 12-01 08:03 | +15 | ZEC | UP | 0.66 | open |  |
| 12-01 08:03 | +10 | ZEC | UP | 0.66 | open |  |
| 12-01 08:03 | +5 | ZEC | UP | 0.66 | open |  |
| 12-01 08:03 | +10 stop | HYPE | UP | 0.54 | 0.32 | -2.54 |
| 12-01 08:02 | +15 | BNB | UP | 0.67 | 0.86 | 1.67 |
