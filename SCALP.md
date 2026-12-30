# Range-Scalp Bot

*Updated Wed Dec 30 05:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106562 | 92977 | 13585 (281) | 4 | $-28527.13 | -4.3% |
| **+10¢** | 78781 | 62854 | 15927 (350) | 5 | $-27190.32 | -5.5% |
| **+15¢** | 65881 | 48759 | 17122 (440) | 6 | $-24392.03 | -5.9% |
| **+20¢** | 58628 | 40618 | 18010 (542) | 6 | $-21943.34 | -6.0% |
| **+10¢ (15¢ stop)** | 128200 | 127819 | 381 (229) | 2 | $-45311.51 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 05:51 | +5 | ETH | DOWN | 0.63 | open |  |
| 12-30 05:50 | +10 stop | HYPE | DOWN | 0.63 | 0.48 | -1.85 |
| 12-30 05:49 | +10 stop | BNB | DOWN | 0.70 | open |  |
| 12-30 05:49 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-30 05:49 | +5 | BNB | DOWN | 0.70 | 0.75 | 0.22 |
| 12-30 05:49 | +15 | ETH | DOWN | 0.59 | open |  |
| 12-30 05:49 | +5 | ETH | DOWN | 0.59 | 0.65 | 0.27 |
| 12-30 05:47 | +10 stop | ZEC | DOWN | 0.71 | 0.82 | 0.85 |
| 12-30 05:47 | +15 | ZEC | DOWN | 0.70 | 0.88 | 1.57 |
| 12-30 05:47 | +10 | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-30 05:47 | +5 | ZEC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-30 05:47 | +10 stop | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-30 05:47 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-30 05:47 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-30 05:47 | +10 | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-30 05:47 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-30 05:47 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-30 05:47 | +20 | DOGE | DOWN | 0.64 | 0.84 | 1.73 |
| 12-30 05:47 | +15 | DOGE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-30 05:47 | +10 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-30 05:47 | +5 | DOGE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-30 05:47 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-30 05:47 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-30 05:47 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-30 05:47 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-30 05:47 | +15 | BNB | DOWN | 0.64 | open |  |
| 12-30 05:47 | +10 | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-30 05:47 | +5 | BNB | DOWN | 0.64 | 0.69 | 0.18 |
| 12-30 05:46 | +5 | ETH | DOWN | 0.67 | 0.73 | 0.30 |
| 12-30 05:46 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-30 05:46 | +10 stop | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-30 05:46 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-30 05:46 | +15 | ETH | DOWN | 0.54 | 0.70 | 1.27 |
| 12-30 05:46 | +10 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-30 05:46 | +5 | ETH | DOWN | 0.54 | 0.59 | 0.15 |
| 12-30 05:46 | +10 stop | NEAR | DOWN | 0.59 | 0.70 | 0.78 |
| 12-30 05:46 | +20 | NEAR | DOWN | 0.60 | 0.82 | 1.92 |
| 12-30 05:46 | +15 | NEAR | DOWN | 0.60 | 0.75 | 1.19 |
| 12-30 05:46 | +10 | NEAR | DOWN | 0.61 | 0.73 | 0.89 |
| 12-30 05:46 | +5 | NEAR | DOWN | 0.61 | 0.66 | 0.17 |
