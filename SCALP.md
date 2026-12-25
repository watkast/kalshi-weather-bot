# Range-Scalp Bot

*Updated Fri Dec 25 09:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99895 | 87148 | 12747 (262) | 4 | $-26801.43 | -4.3% |
| **+10¢** | 73906 | 58984 | 14922 (319) | 7 | $-25471.86 | -5.5% |
| **+15¢** | 61848 | 45814 | 16034 (402) | 7 | $-22733.71 | -5.9% |
| **+20¢** | 55009 | 38137 | 16872 (498) | 7 | $-20503.47 | -5.9% |
| **+10¢ (15¢ stop)** | 120350 | 119995 | 355 (212) | 0 | $-43146.74 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 09:54 | +5 | BTC | UP | 0.56 | open |  |
| 12-25 09:53 | +10 stop | BNB | UP | 0.57 | 0.26 | -3.44 |
| 12-25 09:53 | +20 | BNB | UP | 0.57 | open |  |
| 12-25 09:53 | +15 | BNB | UP | 0.57 | open |  |
| 12-25 09:53 | +10 | BNB | UP | 0.57 | open |  |
| 12-25 09:53 | +5 | BNB | UP | 0.57 | 0.63 | 0.25 |
| 12-25 09:53 | +10 stop | BTC | UP | 0.62 | 0.31 | -3.42 |
| 12-25 09:53 | +20 | BTC | UP | 0.62 | open |  |
| 12-25 09:53 | +15 | BTC | UP | 0.62 | open |  |
| 12-25 09:53 | +10 | BTC | UP | 0.62 | open |  |
| 12-25 09:53 | +5 | BTC | UP | 0.62 | 0.68 | 0.27 |
| 12-25 09:52 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-25 09:51 | +10 stop | XRP | UP | 0.59 | 0.41 | -2.14 |
| 12-25 09:50 | +10 stop | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-25 09:50 | +5 | HYPE | DOWN | 0.68 | 0.75 | 0.40 |
| 12-25 09:50 | +10 stop | NEAR | UP | 0.52 | 0.34 | -2.14 |
| 12-25 09:50 | +10 | DOGE | UP | 0.60 | open |  |
| 12-25 09:50 | +10 stop | ETH | DOWN | 0.65 | 0.78 | 1.01 |
| 12-25 09:50 | +10 stop | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-25 09:50 | +5 | SOL | DOWN | 0.70 | 0.75 | 0.21 |
| 12-25 09:50 | +10 stop | DOGE | UP | 0.59 | 0.42 | -2.05 |
| 12-25 09:50 | +5 | DOGE | UP | 0.59 | open |  |
| 12-25 09:48 | +5 | BTC | UP | 0.62 | 0.79 | 1.41 |
| 12-25 09:48 | +10 stop | ETH | DOWN | 0.71 | 0.56 | -1.83 |
| 12-25 09:48 | +10 stop | NEAR | DOWN | 0.58 | 0.41 | -2.04 |
| 12-25 09:48 | +10 stop | ZEC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-25 09:48 | +5 | ZEC | DOWN | 0.59 | 0.66 | 0.37 |
| 12-25 09:48 | +5 | DOGE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-25 09:47 | +10 stop | XRP | DOWN | 0.63 | 0.25 | -4.11 |
| 12-25 09:47 | +20 | XRP | DOWN | 0.63 | 0.83 | 1.73 |
| 12-25 09:47 | +15 | XRP | DOWN | 0.63 | 0.83 | 1.73 |
| 12-25 09:47 | +10 | XRP | DOWN | 0.63 | 0.76 | 1.00 |
| 12-25 09:47 | +5 | XRP | DOWN | 0.63 | 0.70 | 0.38 |
| 12-25 09:47 | +5 | ZEC | DOWN | 0.56 | 0.64 | 0.45 |
| 12-25 09:47 | +10 stop | HYPE | DOWN | 0.68 | 0.51 | -2.04 |
| 12-25 09:47 | +20 | HYPE | DOWN | 0.68 | 0.88 | 1.76 |
| 12-25 09:47 | +15 | HYPE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-25 09:47 | +10 | HYPE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-25 09:47 | +5 | HYPE | DOWN | 0.68 | 0.74 | 0.30 |
| 12-25 09:47 | +5 | SOL | DOWN | 0.53 | 0.78 | 2.19 |
