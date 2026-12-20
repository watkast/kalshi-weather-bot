# Range-Scalp Bot

*Updated Sun Dec 20 22:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93884 | 81894 | 11990 (246) | 0 | $-25195.41 | -4.3% |
| **+10¢** | 69580 | 55543 | 14037 (303) | 0 | $-23879.21 | -5.5% |
| **+15¢** | 58231 | 43136 | 15095 (385) | 0 | $-21385.70 | -5.9% |
| **+20¢** | 51788 | 35919 | 15869 (470) | 0 | $-19261.61 | -5.9% |
| **+10¢ (15¢ stop)** | 113456 | 113128 | 328 (198) | 0 | $-41103.04 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 22:31 | +10 stop | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-20 22:31 | +20 | HYPE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-20 22:31 | +15 | HYPE | DOWN | 0.69 | 0.88 | 1.67 |
| 12-20 22:31 | +10 | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-20 22:31 | +5 | HYPE | DOWN | 0.69 | 0.78 | 0.62 |
| 12-20 22:31 | +10 stop | ETH | DOWN | 0.67 | 0.83 | 1.34 |
| 12-20 22:31 | +20 | ETH | DOWN | 0.67 | 0.92 | 2.29 |
| 12-20 22:31 | +15 | ETH | DOWN | 0.67 | 0.83 | 1.34 |
| 12-20 22:31 | +10 | ETH | DOWN | 0.67 | 0.83 | 1.34 |
| 12-20 22:31 | +5 | ETH | DOWN | 0.67 | 0.83 | 1.34 |
| 12-20 22:31 | +5 | BTC | DOWN | 0.71 | 0.84 | 1.05 |
| 12-20 22:30 | +10 stop | BTC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-20 22:30 | +20 | BTC | DOWN | 0.61 | 0.84 | 2.03 |
| 12-20 22:30 | +15 | BTC | DOWN | 0.61 | 0.84 | 2.03 |
| 12-20 22:30 | +10 | BTC | DOWN | 0.61 | 0.84 | 2.03 |
| 12-20 22:30 | +5 | BTC | DOWN | 0.61 | 0.69 | 0.48 |
| 12-20 22:30 | +10 stop | NEAR | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 22:30 | +20 | NEAR | DOWN | 0.65 | 0.94 | 2.64 |
| 12-20 22:30 | +15 | NEAR | DOWN | 0.65 | 0.94 | 2.64 |
| 12-20 22:30 | +10 | NEAR | DOWN | 0.66 | 0.79 | 1.02 |
| 12-20 22:30 | +5 | NEAR | DOWN | 0.64 | 0.72 | 0.48 |
| 12-20 22:27 | +10 stop | ZEC | UP | 0.66 | 0.40 | -2.93 |
| 12-20 22:27 | +20 | ZEC | UP | 0.66 | no | -6.76 |
| 12-20 22:27 | +15 | ZEC | UP | 0.66 | no | -6.76 |
| 12-20 22:27 | +10 | ZEC | UP | 0.67 | no | -6.86 |
| 12-20 22:27 | +5 | ZEC | UP | 0.67 | no | -6.86 |
| 12-20 22:26 | +10 stop | XRP | DOWN | 0.67 | 0.37 | -3.33 |
| 12-20 22:26 | +10 stop | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 12-20 22:26 | +5 | XRP | DOWN | 0.69 | 0.78 | 0.62 |
| 12-20 22:24 | +10 stop | BNB | DOWN | 0.67 | 0.49 | -2.14 |
| 12-20 22:24 | +10 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-20 22:24 | +5 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-20 22:24 | +10 stop | BTC | DOWN | 0.60 | 0.80 | 1.71 |
| 12-20 22:24 | +10 stop | DOGE | UP | 0.68 | 0.52 | -1.94 |
| 12-20 22:24 | +10 | DOGE | UP | 0.68 | no | -6.96 |
| 12-20 22:24 | +5 | DOGE | UP | 0.67 | 0.76 | 0.61 |
| 12-20 22:24 | +10 stop | SOL | UP | 0.60 | 0.37 | -2.64 |
| 12-20 22:24 | +10 stop | ETH | DOWN | 0.69 | 0.81 | 0.94 |
| 12-20 22:23 | +5 | ETH | DOWN | 0.62 | 0.68 | 0.27 |
| 12-20 22:23 | +5 | BNB | DOWN | 0.59 | 0.67 | 0.48 |
