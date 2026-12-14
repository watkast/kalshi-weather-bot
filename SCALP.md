# Range-Scalp Bot

*Updated Mon Dec 14 01:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85998 | 74987 | 11011 (215) | 1 | $-23387.99 | -4.3% |
| **+10¢** | 63871 | 50991 | 12880 (269) | 1 | $-22048.70 | -5.5% |
| **+15¢** | 53453 | 39581 | 13872 (338) | 1 | $-20013.73 | -6.0% |
| **+20¢** | 47565 | 32970 | 14595 (415) | 1 | $-18157.21 | -6.1% |
| **+10¢ (15¢ stop)** | 104321 | 104034 | 287 (174) | 0 | $-38298.69 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 01:54 | +10 stop | NEAR | UP | 0.62 | 0.36 | -2.94 |
| 12-14 01:54 | +20 | NEAR | UP | 0.62 | open |  |
| 12-14 01:54 | +15 | NEAR | UP | 0.62 | open |  |
| 12-14 01:54 | +10 | NEAR | UP | 0.62 | open |  |
| 12-14 01:54 | +5 | NEAR | UP | 0.62 | open |  |
| 12-14 01:48 | +5 | HYPE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-14 01:46 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-14 01:46 | +20 | BNB | DOWN | 0.69 | 0.89 | 1.78 |
| 12-14 01:46 | +15 | BNB | DOWN | 0.70 | 0.87 | 1.48 |
| 12-14 01:46 | +10 | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-14 01:46 | +5 | BNB | DOWN | 0.69 | 0.77 | 0.52 |
| 12-14 01:46 | +10 stop | SOL | DOWN | 0.63 | 0.78 | 1.19 |
| 12-14 01:46 | +20 | SOL | DOWN | 0.63 | 0.91 | 2.52 |
| 12-14 01:46 | +15 | SOL | DOWN | 0.63 | 0.80 | 1.40 |
| 12-14 01:46 | +10 | SOL | DOWN | 0.63 | 0.78 | 1.19 |
| 12-14 01:46 | +5 | SOL | DOWN | 0.63 | 0.70 | 0.38 |
| 12-14 01:46 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-14 01:46 | +20 | ETH | DOWN | 0.66 | 0.88 | 1.96 |
| 12-14 01:46 | +15 | ETH | DOWN | 0.66 | 0.88 | 1.96 |
| 12-14 01:46 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-14 01:46 | +5 | ETH | DOWN | 0.65 | 0.70 | 0.19 |
| 12-14 01:46 | +10 stop | HYPE | DOWN | 0.61 | 0.80 | 1.61 |
| 12-14 01:46 | +20 | HYPE | DOWN | 0.61 | 0.85 | 2.14 |
| 12-14 01:46 | +15 | HYPE | DOWN | 0.61 | 0.80 | 1.61 |
| 12-14 01:46 | +10 | HYPE | DOWN | 0.61 | 0.80 | 1.61 |
| 12-14 01:46 | +5 | HYPE | DOWN | 0.61 | 0.69 | 0.48 |
| 12-14 01:46 | +10 stop | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-14 01:46 | +20 | DOGE | DOWN | 0.62 | 0.84 | 1.93 |
| 12-14 01:46 | +15 | DOGE | DOWN | 0.62 | 0.80 | 1.51 |
| 12-14 01:46 | +10 | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-14 01:46 | +5 | DOGE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-14 01:46 | +10 stop | NEAR | DOWN | 0.63 | 0.76 | 1.00 |
| 12-14 01:46 | +20 | NEAR | DOWN | 0.63 | 0.83 | 1.73 |
| 12-14 01:46 | +15 | NEAR | DOWN | 0.63 | 0.82 | 1.62 |
| 12-14 01:46 | +10 | NEAR | DOWN | 0.63 | 0.76 | 1.00 |
| 12-14 01:46 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-14 01:46 | +10 stop | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-14 01:46 | +20 | BTC | DOWN | 0.66 | 0.89 | 2.07 |
| 12-14 01:46 | +15 | BTC | DOWN | 0.65 | 0.83 | 1.54 |
| 12-14 01:46 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
