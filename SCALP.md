# Range-Scalp Bot

*Updated Fri Dec 25 11:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100008 | 87248 | 12760 (262) | 1 | $-26829.88 | -4.3% |
| **+10¢** | 73991 | 59050 | 14941 (319) | 2 | $-25514.74 | -5.5% |
| **+15¢** | 61916 | 45861 | 16055 (402) | 3 | $-22785.94 | -5.9% |
| **+20¢** | 55068 | 38175 | 16893 (498) | 3 | $-20543.36 | -6.0% |
| **+10¢ (15¢ stop)** | 120471 | 120116 | 355 (212) | 0 | $-43155.68 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 11:28 | +10 stop | NEAR | DOWN | 0.71 | 0.87 | 1.37 |
| 12-25 11:26 | +10 stop | ZEC | DOWN | 0.63 | 0.75 | 0.89 |
| 12-25 11:26 | +10 | ZEC | DOWN | 0.63 | 0.75 | 0.89 |
| 12-25 11:26 | +5 | ZEC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-25 11:25 | +10 stop | BNB | UP | 0.66 | 0.50 | -1.94 |
| 12-25 11:24 | +10 stop | BNB | DOWN | 0.54 | 0.38 | -1.95 |
| 12-25 11:24 | +10 stop | NEAR | DOWN | 0.60 | 0.77 | 1.40 |
| 12-25 11:23 | +10 stop | ZEC | UP | 0.61 | 0.44 | -2.05 |
| 12-25 11:22 | +10 stop | BNB | UP | 0.63 | 0.46 | -2.05 |
| 12-25 11:22 | +15 | BNB | UP | 0.63 | open |  |
| 12-25 11:22 | +10 | BNB | UP | 0.63 | open |  |
| 12-25 11:22 | +5 | BNB | UP | 0.63 | 0.71 | 0.48 |
| 12-25 11:22 | +10 stop | HYPE | UP | 0.65 | 0.48 | -2.02 |
| 12-25 11:22 | +20 | HYPE | UP | 0.64 | 0.92 | 2.64 |
| 12-25 11:22 | +15 | HYPE | UP | 0.63 | 0.79 | 1.31 |
| 12-25 11:22 | +10 | HYPE | UP | 0.63 | 0.73 | 0.69 |
| 12-25 11:22 | +5 | HYPE | UP | 0.63 | 0.73 | 0.69 |
| 12-25 11:22 | +10 stop | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 12-25 11:21 | +10 stop | NEAR | UP | 0.67 | 0.48 | -2.24 |
| 12-25 11:21 | +10 | NEAR | UP | 0.67 | open |  |
| 12-25 11:21 | +5 | NEAR | UP | 0.67 | open |  |
| 12-25 11:19 | +10 stop | ETH | UP | 0.69 | 0.80 | 0.83 |
| 12-25 11:19 | +10 | ETH | UP | 0.69 | 0.80 | 0.83 |
| 12-25 11:19 | +10 stop | HYPE | UP | 0.69 | 0.80 | 0.83 |
| 12-25 11:19 | +5 | HYPE | UP | 0.69 | 0.76 | 0.42 |
| 12-25 11:18 | +5 | DOGE | UP | 0.70 | 0.75 | 0.21 |
| 12-25 11:18 | +10 stop | ZEC | UP | 0.61 | 0.77 | 1.30 |
| 12-25 11:18 | +5 | ETH | UP | 0.63 | 0.73 | 0.69 |
| 12-25 11:16 | +10 stop | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-25 11:16 | +20 | HYPE | UP | 0.59 | 0.80 | 1.81 |
| 12-25 11:16 | +15 | HYPE | UP | 0.60 | 0.76 | 1.30 |
| 12-25 11:16 | +10 | HYPE | UP | 0.60 | 0.72 | 0.88 |
| 12-25 11:16 | +5 | HYPE | UP | 0.60 | 0.69 | 0.58 |
| 12-25 11:16 | +10 stop | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 12-25 11:16 | +20 | NEAR | UP | 0.61 | open |  |
| 12-25 11:16 | +15 | NEAR | UP | 0.61 | open |  |
| 12-25 11:16 | +10 | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 12-25 11:16 | +5 | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 12-25 11:16 | +10 stop | BNB | UP | 0.63 | 0.76 | 1.00 |
| 12-25 11:16 | +20 | BNB | UP | 0.63 | open |  |
