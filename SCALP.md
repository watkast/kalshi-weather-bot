# Range-Scalp Bot

*Updated Fri Dec 25 08:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99819 | 87076 | 12743 (262) | 2 | $-26819.28 | -4.3% |
| **+10¢** | 73863 | 58944 | 14919 (319) | 2 | $-25497.02 | -5.5% |
| **+15¢** | 61808 | 45778 | 16030 (402) | 3 | $-22762.65 | -5.9% |
| **+20¢** | 54974 | 38106 | 16868 (498) | 3 | $-20543.29 | -6.0% |
| **+10¢ (15¢ stop)** | 120273 | 119918 | 355 (212) | 0 | $-43113.26 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 08:54 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-25 08:54 | +20 | SOL | UP | 0.69 | 0.89 | 1.78 |
| 12-25 08:54 | +15 | SOL | UP | 0.69 | 0.89 | 1.78 |
| 12-25 08:54 | +10 | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-25 08:54 | +5 | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-25 08:50 | +10 stop | SOL | UP | 0.69 | 0.85 | 1.36 |
| 12-25 08:50 | +10 | SOL | UP | 0.69 | 0.85 | 1.36 |
| 12-25 08:49 | +10 stop | DOGE | UP | 0.64 | 0.75 | 0.79 |
| 12-25 08:49 | +5 | SOL | UP | 0.65 | 0.77 | 0.91 |
| 12-25 08:49 | +10 stop | ZEC | UP | 0.60 | 0.70 | 0.68 |
| 12-25 08:49 | +10 | ZEC | UP | 0.60 | 0.70 | 0.68 |
| 12-25 08:49 | +5 | ZEC | UP | 0.61 | 0.70 | 0.58 |
| 12-25 08:49 | +10 stop | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-25 08:49 | +10 | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-25 08:49 | +5 | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-25 08:49 | +10 stop | BNB | UP | 0.60 | 0.74 | 1.09 |
| 12-25 08:48 | +10 stop | ETH | DOWN | 0.45 | 0.60 | 1.15 |
| 12-25 08:48 | +20 | ETH | DOWN | 0.45 | open |  |
| 12-25 08:48 | +15 | ETH | DOWN | 0.46 | open |  |
| 12-25 08:48 | +10 | ETH | DOWN | 0.47 | 0.60 | 0.95 |
| 12-25 08:48 | +5 | ETH | DOWN | 0.47 | 0.60 | 0.95 |
| 12-25 08:48 | +10 stop | NEAR | UP | 0.62 | 0.78 | 1.30 |
| 12-25 08:48 | +10 | NEAR | UP | 0.62 | 0.78 | 1.30 |
| 12-25 08:48 | +5 | NEAR | UP | 0.62 | 0.78 | 1.30 |
| 12-25 08:47 | +5 | XRP | UP | 0.55 | 0.68 | 0.96 |
| 12-25 08:46 | +10 stop | BTC | UP | 0.60 | 0.77 | 1.40 |
| 12-25 08:46 | +20 | BTC | UP | 0.60 | 0.83 | 2.03 |
| 12-25 08:46 | +15 | BTC | UP | 0.60 | 0.77 | 1.40 |
| 12-25 08:46 | +10 | BTC | UP | 0.60 | 0.77 | 1.40 |
| 12-25 08:46 | +5 | BTC | UP | 0.60 | 0.77 | 1.40 |
| 12-25 08:46 | +10 stop | BNB | DOWN | 0.59 | 0.41 | -2.14 |
| 12-25 08:46 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-25 08:46 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-25 08:46 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-25 08:46 | +5 | BNB | DOWN | 0.59 | open |  |
| 12-25 08:46 | +10 stop | DOGE | DOWN | 0.61 | 0.37 | -2.74 |
| 12-25 08:46 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-25 08:46 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-25 08:46 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-25 08:46 | +5 | DOGE | DOWN | 0.61 | open |  |
