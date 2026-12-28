# Range-Scalp Bot

*Updated Mon Dec 28 04:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104227 | 90969 | 13258 (270) | 6 | $-27755.14 | -4.2% |
| **+10¢** | 77038 | 61493 | 15545 (329) | 6 | $-26505.93 | -5.5% |
| **+15¢** | 64437 | 47738 | 16699 (413) | 6 | $-23631.34 | -5.8% |
| **+20¢** | 57344 | 39774 | 17570 (513) | 6 | $-21228.51 | -5.9% |
| **+10¢ (15¢ stop)** | 125419 | 125052 | 367 (219) | 1 | $-44461.43 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 04:56 | +10 stop | BNB | UP | 0.63 | 0.80 | 1.41 |
| 12-28 04:56 | +20 | BNB | UP | 0.63 | 0.85 | 1.94 |
| 12-28 04:56 | +15 | BNB | UP | 0.62 | 0.80 | 1.46 |
| 12-28 04:56 | +10 | BNB | UP | 0.62 | 0.80 | 1.46 |
| 12-28 04:56 | +5 | BNB | UP | 0.62 | 0.80 | 1.46 |
| 12-28 04:55 | +10 stop | BTC | DOWN | 0.66 | open |  |
| 12-28 04:55 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-28 04:55 | +5 | BTC | DOWN | 0.67 | open |  |
| 12-28 04:55 | +10 stop | ETH | DOWN | 0.68 | 0.51 | -2.04 |
| 12-28 04:55 | +20 | ETH | DOWN | 0.68 | open |  |
| 12-28 04:55 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-28 04:55 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-28 04:55 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-28 04:55 | +10 stop | HYPE | UP | 0.52 | 0.74 | 1.88 |
| 12-28 04:55 | +20 | HYPE | UP | 0.52 | 0.74 | 1.88 |
| 12-28 04:55 | +15 | HYPE | UP | 0.52 | 0.74 | 1.88 |
| 12-28 04:55 | +10 | HYPE | UP | 0.51 | 0.74 | 1.98 |
| 12-28 04:55 | +5 | HYPE | UP | 0.51 | 0.57 | 0.24 |
| 12-28 04:53 | +5 | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-28 04:53 | +10 stop | HYPE | DOWN | 0.67 | 0.83 | 1.34 |
| 12-28 04:53 | +15 | HYPE | DOWN | 0.67 | 0.83 | 1.34 |
| 12-28 04:53 | +10 | HYPE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-28 04:53 | +5 | HYPE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-28 04:53 | +5 | BTC | DOWN | 0.59 | 0.68 | 0.57 |
| 12-28 04:52 | +5 | HYPE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-28 04:51 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-28 04:50 | +10 stop | SOL | DOWN | 0.69 | 0.38 | -3.42 |
| 12-28 04:50 | +10 stop | DOGE | DOWN | 0.65 | 0.30 | -3.81 |
| 12-28 04:50 | +10 stop | XRP | UP | 0.54 | 0.72 | 1.47 |
| 12-28 04:49 | +10 stop | SOL | DOWN | 0.68 | 0.52 | -1.94 |
| 12-28 04:49 | +10 | SOL | DOWN | 0.68 | open |  |
| 12-28 04:49 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-28 04:48 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-28 04:48 | +10 stop | XRP | DOWN | 0.66 | 0.51 | -1.84 |
| 12-28 04:47 | +10 stop | ETH | DOWN | 0.71 | 0.82 | 0.84 |
| 12-28 04:47 | +20 | ETH | DOWN | 0.71 | 0.91 | 1.82 |
| 12-28 04:47 | +15 | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-28 04:47 | +10 | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-28 04:47 | +5 | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-28 04:47 | +10 stop | HYPE | DOWN | 0.61 | 0.76 | 1.20 |
