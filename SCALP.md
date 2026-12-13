# Range-Scalp Bot

*Updated Sun Dec 13 23:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85852 | 74862 | 10990 (215) | 1 | $-23326.33 | -4.3% |
| **+10¢** | 63756 | 50900 | 12856 (268) | 1 | $-22014.64 | -5.5% |
| **+15¢** | 53358 | 39514 | 13844 (338) | 3 | $-19945.11 | -6.0% |
| **+20¢** | 47482 | 32919 | 14563 (414) | 3 | $-18073.38 | -6.1% |
| **+10¢ (15¢ stop)** | 104161 | 103874 | 287 (174) | 0 | $-38264.70 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 23:42 | +10 stop | NEAR | UP | 0.61 | 0.32 | -3.23 |
| 12-13 23:42 | +20 | NEAR | UP | 0.61 | open |  |
| 12-13 23:42 | +15 | NEAR | UP | 0.62 | open |  |
| 12-13 23:42 | +10 | NEAR | UP | 0.62 | open |  |
| 12-13 23:41 | +5 | NEAR | UP | 0.70 | open |  |
| 12-13 23:41 | +10 stop | DOGE | UP | 0.48 | 0.60 | 0.85 |
| 12-13 23:41 | +15 | DOGE | UP | 0.48 | open |  |
| 12-13 23:41 | +10 | DOGE | UP | 0.48 | 0.60 | 0.85 |
| 12-13 23:41 | +5 | DOGE | UP | 0.48 | 0.60 | 0.85 |
| 12-13 23:40 | +15 | ETH | DOWN | 0.63 | 0.80 | 1.46 |
| 12-13 23:40 | +10 | ETH | DOWN | 0.62 | 0.75 | 0.94 |
| 12-13 23:40 | +10 | BTC | DOWN | 0.59 | 0.73 | 1.09 |
| 12-13 23:40 | +5 | HYPE | UP | 0.62 | 0.69 | 0.38 |
| 12-13 23:39 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-13 23:39 | +5 | BTC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-13 23:39 | +10 stop | HYPE | UP | 0.60 | 0.72 | 0.88 |
| 12-13 23:39 | +15 | HYPE | UP | 0.60 | open |  |
| 12-13 23:39 | +10 | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-13 23:39 | +5 | HYPE | UP | 0.61 | 0.68 | 0.37 |
| 12-13 23:39 | +10 stop | XRP | DOWN | 0.68 | 0.86 | 1.55 |
| 12-13 23:39 | +20 | XRP | DOWN | 0.68 | 0.97 | 2.71 |
| 12-13 23:39 | +15 | XRP | DOWN | 0.68 | 0.86 | 1.55 |
| 12-13 23:39 | +10 | XRP | DOWN | 0.68 | 0.86 | 1.55 |
| 12-13 23:39 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.30 |
| 12-13 23:39 | +10 stop | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-13 23:38 | +10 stop | DOGE | UP | 0.50 | 0.62 | 0.85 |
| 12-13 23:38 | +10 | DOGE | UP | 0.50 | 0.62 | 0.85 |
| 12-13 23:38 | +5 | DOGE | UP | 0.50 | 0.55 | 0.14 |
| 12-13 23:38 | +10 stop | NEAR | UP | 0.59 | 0.83 | 2.11 |
| 12-13 23:38 | +10 | NEAR | UP | 0.59 | 0.83 | 2.12 |
| 12-13 23:38 | +20 | ZEC | DOWN | 0.57 | 0.77 | 1.69 |
| 12-13 23:38 | +5 | ZEC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-13 23:38 | +10 stop | SOL | DOWN | 0.59 | 0.80 | 1.81 |
| 12-13 23:38 | +15 | SOL | DOWN | 0.59 | 0.80 | 1.81 |
| 12-13 23:38 | +5 | SOL | DOWN | 0.59 | 0.68 | 0.57 |
| 12-13 23:37 | +5 | NEAR | UP | 0.65 | 0.83 | 1.51 |
| 12-13 23:37 | +10 stop | XRP | UP | 0.65 | 0.79 | 1.12 |
| 12-13 23:37 | +10 | XRP | UP | 0.65 | 0.79 | 1.12 |
| 12-13 23:36 | +10 stop | BNB | DOWN | 0.70 | 0.84 | 1.15 |
| 12-13 23:36 | +20 | BNB | DOWN | 0.70 | 0.94 | 2.15 |
