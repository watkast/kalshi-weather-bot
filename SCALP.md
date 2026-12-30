# Range-Scalp Bot

*Updated Wed Dec 30 17:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107182 | 93519 | 13663 (282) | 5 | $-28716.21 | -4.3% |
| **+10¢** | 79230 | 63211 | 16019 (351) | 6 | $-27365.70 | -5.5% |
| **+15¢** | 66258 | 49040 | 17218 (441) | 7 | $-24522.15 | -5.9% |
| **+20¢** | 58965 | 40860 | 18105 (543) | 7 | $-22004.20 | -6.0% |
| **+10¢ (15¢ stop)** | 128910 | 128523 | 387 (232) | 1 | $-45619.36 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 17:42 | +10 | ZEC | DOWN | 0.68 | open |  |
| 12-30 17:41 | +10 stop | ZEC | DOWN | 0.63 | open |  |
| 12-30 17:39 | +10 stop | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-30 17:39 | +10 stop | BNB | DOWN | 0.71 | 0.82 | 0.84 |
| 12-30 17:39 | +10 stop | HYPE | UP | 0.54 | 0.64 | 0.65 |
| 12-30 17:39 | +5 | HYPE | UP | 0.53 | 0.64 | 0.75 |
| 12-30 17:39 | +10 stop | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-30 17:39 | +5 | BTC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-30 17:39 | +10 stop | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-30 17:39 | +10 stop | NEAR | DOWN | 0.67 | 0.82 | 1.23 |
| 12-30 17:38 | +10 stop | BNB | UP | 0.62 | 0.43 | -2.25 |
| 12-30 17:38 | +5 | BNB | UP | 0.63 | open |  |
| 12-30 17:38 | +10 stop | ETH | UP | 0.58 | 0.40 | -2.15 |
| 12-30 17:38 | +20 | ETH | UP | 0.58 | open |  |
| 12-30 17:38 | +15 | ETH | UP | 0.58 | open |  |
| 12-30 17:38 | +10 stop | ZEC | UP | 0.66 | 0.50 | -1.93 |
| 12-30 17:37 | +10 stop | DOGE | DOWN | 0.53 | 0.63 | 0.65 |
| 12-30 17:36 | +10 stop | BNB | UP | 0.50 | 0.64 | 1.05 |
| 12-30 17:36 | +10 stop | NEAR | DOWN | 0.70 | 0.49 | -2.43 |
| 12-30 17:35 | +10 stop | HYPE | UP | 0.59 | 0.72 | 0.98 |
| 12-30 17:34 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-30 17:34 | +10 stop | BNB | UP | 0.48 | 0.64 | 1.25 |
| 12-30 17:34 | +10 stop | BTC | DOWN | 0.59 | 0.43 | -1.95 |
| 12-30 17:34 | +10 stop | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-30 17:34 | +10 stop | ETH | DOWN | 0.53 | 0.33 | -2.34 |
| 12-30 17:34 | +10 | ETH | DOWN | 0.53 | 0.66 | 0.96 |
| 12-30 17:34 | +10 stop | XRP | DOWN | 0.60 | 0.73 | 0.99 |
| 12-30 17:34 | +20 | XRP | DOWN | 0.60 | 0.80 | 1.71 |
| 12-30 17:34 | +15 | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 12-30 17:34 | +10 | XRP | DOWN | 0.60 | 0.73 | 0.99 |
| 12-30 17:34 | +5 | XRP | DOWN | 0.60 | 0.73 | 0.99 |
| 12-30 17:33 | +5 | DOGE | UP | 0.55 | open |  |
| 12-30 17:33 | +10 stop | DOGE | UP | 0.55 | 0.39 | -1.95 |
| 12-30 17:33 | +20 | DOGE | UP | 0.55 | open |  |
| 12-30 17:33 | +15 | DOGE | UP | 0.55 | open |  |
| 12-30 17:33 | +10 | DOGE | UP | 0.55 | open |  |
| 12-30 17:33 | +5 | DOGE | UP | 0.55 | 0.61 | 0.25 |
| 12-30 17:33 | +10 stop | SOL | UP | 0.54 | 0.36 | -2.15 |
| 12-30 17:33 | +20 | SOL | UP | 0.54 | open |  |
| 12-30 17:33 | +15 | SOL | UP | 0.54 | open |  |
