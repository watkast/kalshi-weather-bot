# Range-Scalp Bot

*Updated Wed Dec 30 16:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107111 | 93458 | 13653 (282) | 3 | $-28685.57 | -4.3% |
| **+10¢** | 79180 | 63170 | 16010 (351) | 3 | $-27355.90 | -5.5% |
| **+15¢** | 66219 | 49009 | 17210 (441) | 3 | $-24524.83 | -5.9% |
| **+20¢** | 58929 | 40832 | 18097 (543) | 3 | $-22017.19 | -6.0% |
| **+10¢ (15¢ stop)** | 128812 | 128425 | 387 (232) | 1 | $-45561.10 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 16:40 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-30 16:39 | +5 | HYPE | DOWN | 0.53 | 0.64 | 0.73 |
| 12-30 16:38 | +10 stop | ZEC | UP | 0.71 | 0.49 | -2.53 |
| 12-30 16:37 | +10 stop | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-30 16:37 | +10 | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-30 16:37 | +5 | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-30 16:37 | +10 stop | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-30 16:37 | +5 | BTC | DOWN | 0.68 | 0.77 | 0.61 |
| 12-30 16:37 | +10 stop | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-30 16:37 | +15 | ETH | DOWN | 0.68 | 0.84 | 1.34 |
| 12-30 16:37 | +10 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 16:37 | +5 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 16:37 | +10 stop | HYPE | DOWN | 0.57 | open |  |
| 12-30 16:37 | +10 | HYPE | DOWN | 0.58 | open |  |
| 12-30 16:37 | +5 | HYPE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-30 16:37 | +10 stop | NEAR | DOWN | 0.64 | 0.80 | 1.31 |
| 12-30 16:37 | +10 stop | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 12-30 16:37 | +15 | SOL | DOWN | 0.65 | 0.83 | 1.54 |
| 12-30 16:37 | +10 | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-30 16:37 | +5 | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-30 16:37 | +10 stop | ZEC | DOWN | 0.43 | 0.56 | 0.94 |
| 12-30 16:36 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 12-30 16:36 | +10 stop | ETH | UP | 0.57 | 0.37 | -2.35 |
| 12-30 16:36 | +10 stop | SOL | UP | 0.49 | 0.24 | -2.81 |
| 12-30 16:36 | +10 stop | XRP | DOWN | 0.70 | 0.82 | 0.94 |
| 12-30 16:36 | +20 | XRP | DOWN | 0.70 | 0.91 | 1.85 |
| 12-30 16:36 | +15 | XRP | DOWN | 0.71 | 0.89 | 1.58 |
| 12-30 16:36 | +10 | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-30 16:36 | +5 | XRP | DOWN | 0.70 | 0.82 | 0.94 |
| 12-30 16:35 | +10 stop | BNB | UP | 0.54 | 0.30 | -2.73 |
| 12-30 16:35 | +10 stop | BTC | UP | 0.58 | 0.36 | -2.55 |
| 12-30 16:35 | +5 | DOGE | DOWN | 0.68 | 0.74 | 0.30 |
| 12-30 16:34 | +10 stop | HYPE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-30 16:34 | +5 | BNB | DOWN | 0.61 | 0.69 | 0.48 |
| 12-30 16:34 | +5 | ETH | DOWN | 0.59 | 0.65 | 0.27 |
| 12-30 16:34 | +5 | HYPE | DOWN | 0.63 | 0.72 | 0.58 |
| 12-30 16:33 | +10 stop | DOGE | DOWN | 0.66 | 0.84 | 1.50 |
| 12-30 16:33 | +20 | DOGE | DOWN | 0.66 | 0.88 | 1.92 |
| 12-30 16:33 | +15 | DOGE | DOWN | 0.66 | 0.84 | 1.50 |
| 12-30 16:33 | +10 | DOGE | DOWN | 0.66 | 0.84 | 1.54 |
