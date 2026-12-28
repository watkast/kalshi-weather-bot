# Range-Scalp Bot

*Updated Mon Dec 28 06:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104376 | 91095 | 13281 (271) | 1 | $-27812.64 | -4.2% |
| **+10¢** | 77149 | 61578 | 15571 (330) | 1 | $-26568.76 | -5.5% |
| **+15¢** | 64527 | 47800 | 16727 (414) | 1 | $-23688.53 | -5.9% |
| **+20¢** | 57429 | 39828 | 17601 (514) | 0 | $-21293.49 | -5.9% |
| **+10¢ (15¢ stop)** | 125591 | 125224 | 367 (219) | 0 | $-44498.34 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 06:38 | +15 | NEAR | UP | 0.67 | open |  |
| 12-28 06:38 | +10 stop | NEAR | UP | 0.65 | 0.47 | -2.14 |
| 12-28 06:34 | +10 stop | NEAR | DOWN | 0.63 | 0.47 | -1.95 |
| 12-28 06:34 | +10 | NEAR | DOWN | 0.63 | open |  |
| 12-28 06:34 | +5 | NEAR | DOWN | 0.63 | open |  |
| 12-28 06:33 | +10 stop | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-28 06:33 | +10 | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-28 06:33 | +5 | BTC | DOWN | 0.62 | 0.70 | 0.48 |
| 12-28 06:32 | +10 stop | NEAR | UP | 0.43 | 0.56 | 0.94 |
| 12-28 06:32 | +20 | NEAR | UP | 0.43 | 0.65 | 1.86 |
| 12-28 06:32 | +15 | NEAR | UP | 0.43 | 0.58 | 1.14 |
| 12-28 06:32 | +10 | NEAR | UP | 0.42 | 0.56 | 1.04 |
| 12-28 06:32 | +5 | NEAR | UP | 0.42 | 0.56 | 1.04 |
| 12-28 06:32 | +5 | BTC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-28 06:32 | +10 stop | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-28 06:32 | +10 | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-28 06:31 | +5 | SOL | DOWN | 0.67 | 0.73 | 0.30 |
| 12-28 06:31 | +10 stop | DOGE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-28 06:31 | +20 | DOGE | DOWN | 0.60 | 0.85 | 2.24 |
| 12-28 06:31 | +15 | DOGE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-28 06:31 | +10 | DOGE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-28 06:31 | +5 | DOGE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-28 06:31 | +5 | ETH | DOWN | 0.66 | 0.71 | 0.24 |
| 12-28 06:31 | +10 stop | ZEC | DOWN | 0.64 | 0.77 | 1.00 |
| 12-28 06:31 | +20 | ZEC | DOWN | 0.64 | 0.96 | 3.03 |
| 12-28 06:31 | +15 | ZEC | DOWN | 0.64 | 0.96 | 3.03 |
| 12-28 06:31 | +10 | ZEC | DOWN | 0.64 | 0.77 | 1.00 |
| 12-28 06:31 | +5 | ZEC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-28 06:30 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-28 06:30 | +20 | BNB | DOWN | 0.62 | 0.83 | 1.83 |
| 12-28 06:30 | +15 | BNB | DOWN | 0.62 | 0.79 | 1.41 |
| 12-28 06:30 | +10 | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-28 06:30 | +5 | BNB | DOWN | 0.62 | 0.70 | 0.48 |
| 12-28 06:30 | +10 stop | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-28 06:30 | +20 | BTC | DOWN | 0.56 | 0.76 | 1.69 |
| 12-28 06:30 | +15 | BTC | DOWN | 0.56 | 0.72 | 1.27 |
| 12-28 06:30 | +10 | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-28 06:30 | +5 | BTC | DOWN | 0.56 | 0.64 | 0.45 |
| 12-28 06:30 | +10 stop | ETH | DOWN | 0.58 | 0.68 | 0.66 |
| 12-28 06:30 | +20 | ETH | DOWN | 0.58 | 0.80 | 1.90 |
