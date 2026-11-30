# Range-Scalp Bot

*Updated Mon Nov 30 17:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76792 | 66953 | 9839 (172) | 1 | $-21015.98 | -4.3% |
| **+10¢** | 57175 | 45680 | 11495 (219) | 1 | $-19702.54 | -5.5% |
| **+15¢** | 47883 | 35509 | 12374 (279) | 1 | $-17715.61 | -5.9% |
| **+20¢** | 42607 | 29592 | 13015 (348) | 3 | $-16028.52 | -6.0% |
| **+10¢ (15¢ stop)** | 93562 | 93333 | 229 (138) | 0 | $-34835.03 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 17:53 | +5 | HYPE | DOWN | 0.59 | open |  |
| 11-30 17:52 | +10 stop | HYPE | DOWN | 0.59 | 0.43 | -1.95 |
| 11-30 17:52 | +5 | NEAR | DOWN | 0.66 | 0.78 | 0.91 |
| 11-30 17:52 | +5 | ETH | DOWN | 0.70 | 0.78 | 0.52 |
| 11-30 17:51 | +10 stop | BNB | DOWN | 0.67 | 0.78 | 0.76 |
| 11-30 17:51 | +20 | BNB | DOWN | 0.66 | open |  |
| 11-30 17:51 | +15 | BNB | DOWN | 0.64 | 0.82 | 1.53 |
| 11-30 17:51 | +10 | BNB | DOWN | 0.61 | 0.74 | 0.98 |
| 11-30 17:51 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 11-30 17:51 | +10 stop | DOGE | DOWN | 0.59 | 0.70 | 0.78 |
| 11-30 17:51 | +20 | DOGE | DOWN | 0.59 | 0.82 | 2.02 |
| 11-30 17:51 | +15 | DOGE | DOWN | 0.59 | 0.82 | 2.02 |
| 11-30 17:51 | +10 | DOGE | DOWN | 0.58 | 0.70 | 0.87 |
| 11-30 17:51 | +5 | DOGE | DOWN | 0.58 | 0.66 | 0.46 |
| 11-30 17:51 | +10 stop | NEAR | DOWN | 0.51 | 0.64 | 0.95 |
| 11-30 17:51 | +15 | NEAR | DOWN | 0.51 | 0.78 | 2.39 |
| 11-30 17:51 | +10 | NEAR | DOWN | 0.52 | 0.64 | 0.85 |
| 11-30 17:51 | +5 | NEAR | DOWN | 0.52 | 0.57 | 0.14 |
| 11-30 17:51 | +10 stop | ETH | DOWN | 0.56 | 0.69 | 0.97 |
| 11-30 17:51 | +20 | ETH | DOWN | 0.56 | 0.78 | 1.89 |
| 11-30 17:51 | +15 | ETH | DOWN | 0.55 | 0.71 | 1.27 |
| 11-30 17:51 | +10 | ETH | DOWN | 0.55 | 0.65 | 0.66 |
| 11-30 17:51 | +5 | ETH | DOWN | 0.55 | 0.61 | 0.25 |
| 11-30 17:50 | +5 | HYPE | DOWN | 0.52 | 0.61 | 0.55 |
| 11-30 17:49 | +10 stop | HYPE | DOWN | 0.68 | 0.52 | -1.94 |
| 11-30 17:49 | +20 | HYPE | DOWN | 0.68 | open |  |
| 11-30 17:49 | +15 | HYPE | DOWN | 0.68 | open |  |
| 11-30 17:49 | +10 | HYPE | DOWN | 0.68 | open |  |
| 11-30 17:49 | +5 | HYPE | DOWN | 0.68 | 0.73 | 0.20 |
| 11-30 17:47 | +10 stop | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 11-30 17:47 | +20 | BNB | DOWN | 0.63 | 0.84 | 1.83 |
| 11-30 17:47 | +15 | BNB | DOWN | 0.63 | 0.80 | 1.41 |
| 11-30 17:47 | +10 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 11-30 17:47 | +5 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 11-30 17:46 | +10 stop | BTC | DOWN | 0.64 | 0.77 | 1.00 |
| 11-30 17:46 | +20 | BTC | DOWN | 0.64 | 0.86 | 1.94 |
| 11-30 17:46 | +15 | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 11-30 17:46 | +10 | BTC | DOWN | 0.64 | 0.77 | 1.00 |
| 11-30 17:46 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 11-30 17:46 | +10 stop | ZEC | DOWN | 0.65 | 0.77 | 0.91 |
