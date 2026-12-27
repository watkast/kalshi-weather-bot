# Range-Scalp Bot

*Updated Sun Dec 27 06:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102748 | 89675 | 13073 (269) | 2 | $-27331.05 | -4.2% |
| **+10¢** | 75954 | 60624 | 15330 (328) | 2 | $-26124.33 | -5.5% |
| **+15¢** | 63529 | 47060 | 16469 (411) | 2 | $-23325.26 | -5.9% |
| **+20¢** | 56518 | 39181 | 17337 (511) | 2 | $-21028.47 | -5.9% |
| **+10¢ (15¢ stop)** | 123649 | 123283 | 366 (219) | 0 | $-43989.51 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 06:27 | +10 stop | ZEC | DOWN | 0.67 | 0.84 | 1.44 |
| 12-27 06:25 | +10 stop | SOL | DOWN | 0.60 | 0.43 | -2.05 |
| 12-27 06:24 | +10 stop | SOL | UP | 0.46 | 0.60 | 1.05 |
| 12-27 06:24 | +10 stop | BTC | UP | 0.68 | 0.80 | 0.92 |
| 12-27 06:23 | +5 | ETH | UP | 0.70 | 0.78 | 0.52 |
| 12-27 06:22 | +5 | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-27 06:22 | +5 | ETH | UP | 0.55 | 0.62 | 0.35 |
| 12-27 06:22 | +10 stop | ETH | UP | 0.55 | 0.67 | 0.86 |
| 12-27 06:22 | +10 stop | XRP | UP | 0.67 | 0.83 | 1.34 |
| 12-27 06:21 | +10 stop | BTC | DOWN | 0.58 | 0.43 | -1.86 |
| 12-27 06:21 | +10 stop | SOL | DOWN | 0.63 | 0.43 | -2.35 |
| 12-27 06:20 | +10 stop | BNB | UP | 0.58 | 0.76 | 1.49 |
| 12-27 06:20 | +10 | BNB | UP | 0.58 | 0.76 | 1.49 |
| 12-27 06:20 | +5 | BNB | UP | 0.58 | 0.67 | 0.56 |
| 12-27 06:20 | +10 stop | DOGE | UP | 0.65 | 0.81 | 1.33 |
| 12-27 06:20 | +20 | DOGE | UP | 0.65 | 0.89 | 2.17 |
| 12-27 06:20 | +15 | DOGE | UP | 0.65 | 0.81 | 1.33 |
| 12-27 06:20 | +10 | DOGE | UP | 0.65 | 0.81 | 1.33 |
| 12-27 06:20 | +5 | DOGE | UP | 0.65 | 0.74 | 0.60 |
| 12-27 06:20 | +5 | ETH | UP | 0.54 | 0.64 | 0.65 |
| 12-27 06:20 | +10 stop | HYPE | UP | 0.61 | 0.73 | 0.89 |
| 12-27 06:20 | +10 stop | SOL | UP | 0.61 | 0.44 | -2.05 |
| 12-27 06:20 | +10 stop | XRP | UP | 0.68 | 0.53 | -1.84 |
| 12-27 06:19 | +10 stop | BTC | UP | 0.65 | 0.48 | -2.04 |
| 12-27 06:19 | +10 stop | ZEC | DOWN | 0.59 | 0.73 | 1.10 |
| 12-27 06:18 | +10 stop | BNB | UP | 0.61 | 0.72 | 0.78 |
| 12-27 06:18 | +20 | BNB | UP | 0.60 | 0.80 | 1.71 |
| 12-27 06:18 | +15 | BNB | UP | 0.60 | 0.76 | 1.30 |
| 12-27 06:18 | +10 | BNB | UP | 0.60 | 0.70 | 0.68 |
| 12-27 06:18 | +5 | BNB | UP | 0.61 | 0.70 | 0.58 |
| 12-27 06:18 | +5 | ETH | UP | 0.67 | 0.72 | 0.19 |
| 12-27 06:17 | +10 stop | ZEC | UP | 0.64 | 0.46 | -2.15 |
| 12-27 06:17 | +20 | ZEC | UP | 0.64 | open |  |
| 12-27 06:17 | +15 | ZEC | UP | 0.64 | open |  |
| 12-27 06:17 | +10 | ZEC | UP | 0.64 | open |  |
| 12-27 06:17 | +5 | ZEC | UP | 0.64 | open |  |
| 12-27 06:16 | +10 stop | BTC | UP | 0.67 | 0.48 | -2.24 |
| 12-27 06:16 | +20 | BTC | UP | 0.67 | 0.91 | 2.16 |
| 12-27 06:16 | +15 | BTC | UP | 0.67 | 0.91 | 2.16 |
| 12-27 06:16 | +10 | BTC | UP | 0.67 | 0.80 | 1.02 |
