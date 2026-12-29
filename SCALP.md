# Range-Scalp Bot

*Updated Tue Dec 29 15:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105794 | 92293 | 13501 (280) | 4 | $-28420.08 | -4.3% |
| **+10¢** | 78192 | 62366 | 15826 (348) | 6 | $-27137.42 | -5.5% |
| **+15¢** | 65392 | 48384 | 17008 (435) | 6 | $-24329.96 | -5.9% |
| **+20¢** | 58207 | 40319 | 17888 (536) | 7 | $-21862.07 | -6.0% |
| **+10¢ (15¢ stop)** | 127297 | 126918 | 379 (227) | 0 | $-45096.58 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 15:54 | +10 stop | BNB | UP | 0.57 | 0.88 | 2.84 |
| 12-29 15:53 | +10 stop | BTC | UP | 0.71 | 0.85 | 1.16 |
| 12-29 15:52 | +5 | ETH | UP | 0.68 | 0.80 | 0.92 |
| 12-29 15:52 | +10 stop | BNB | DOWN | 0.58 | 0.23 | -3.81 |
| 12-29 15:52 | +10 stop | XRP | DOWN | 0.55 | 0.38 | -2.05 |
| 12-29 15:51 | +10 stop | ETH | UP | 0.64 | 0.80 | 1.31 |
| 12-29 15:51 | +20 | ETH | UP | 0.64 | 0.91 | 2.46 |
| 12-29 15:51 | +15 | ETH | UP | 0.64 | 0.80 | 1.31 |
| 12-29 15:51 | +10 | ETH | UP | 0.64 | 0.80 | 1.31 |
| 12-29 15:51 | +5 | ETH | UP | 0.64 | 0.69 | 0.18 |
| 12-29 15:51 | +5 | SOL | UP | 0.60 | 0.65 | 0.17 |
| 12-29 15:50 | +10 stop | BNB | UP | 0.63 | 0.43 | -2.35 |
| 12-29 15:50 | +10 stop | BTC | UP | 0.69 | 0.49 | -2.33 |
| 12-29 15:50 | +5 | HYPE | DOWN | 0.58 | 0.63 | 0.15 |
| 12-29 15:50 | +5 | SOL | UP | 0.64 | 0.71 | 0.38 |
| 12-29 15:50 | +10 stop | ETH | UP | 0.65 | 0.77 | 0.91 |
| 12-29 15:50 | +10 | ETH | UP | 0.66 | 0.77 | 0.81 |
| 12-29 15:50 | +10 stop | SOL | UP | 0.71 | 0.83 | 0.95 |
| 12-29 15:50 | +10 stop | XRP | UP | 0.61 | 0.38 | -2.64 |
| 12-29 15:50 | +5 | XRP | UP | 0.61 | 0.74 | 0.99 |
| 12-29 15:49 | +5 | ETH | UP | 0.70 | 0.77 | 0.42 |
| 12-29 15:49 | +5 | BNB | DOWN | 0.56 | open |  |
| 12-29 15:48 | +10 stop | SOL | UP | 0.58 | 0.69 | 0.79 |
| 12-29 15:48 | +5 | SOL | UP | 0.58 | 0.64 | 0.27 |
| 12-29 15:48 | +10 stop | BNB | DOWN | 0.57 | 0.40 | -2.05 |
| 12-29 15:48 | +20 | BNB | DOWN | 0.57 | open |  |
| 12-29 15:48 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-29 15:48 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-29 15:48 | +5 | BNB | DOWN | 0.58 | 0.63 | 0.15 |
| 12-29 15:48 | +10 stop | ETH | UP | 0.55 | 0.65 | 0.66 |
| 12-29 15:48 | +20 | ETH | UP | 0.55 | 0.77 | 1.89 |
| 12-29 15:48 | +15 | ETH | UP | 0.55 | 0.77 | 1.89 |
| 12-29 15:48 | +10 | ETH | UP | 0.55 | 0.65 | 0.66 |
| 12-29 15:48 | +5 | ETH | UP | 0.54 | 0.64 | 0.65 |
| 12-29 15:48 | +10 stop | ZEC | UP | 0.65 | 0.78 | 1.01 |
| 12-29 15:48 | +10 stop | BTC | DOWN | 0.52 | 0.31 | -2.43 |
| 12-29 15:48 | +20 | BTC | DOWN | 0.52 | open |  |
| 12-29 15:48 | +15 | BTC | DOWN | 0.52 | open |  |
| 12-29 15:48 | +10 | BTC | DOWN | 0.51 | open |  |
| 12-29 15:48 | +5 | BTC | DOWN | 0.51 | open |  |
