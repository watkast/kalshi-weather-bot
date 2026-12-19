# Range-Scalp Bot

*Updated Sat Dec 19 13:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91618 | 79922 | 11696 (236) | 0 | $-24608.79 | -4.3% |
| **+10¢** | 67925 | 54241 | 13684 (293) | 1 | $-23183.63 | -5.4% |
| **+15¢** | 56865 | 42138 | 14727 (374) | 1 | $-20815.01 | -5.8% |
| **+20¢** | 50593 | 35116 | 15477 (458) | 2 | $-18649.80 | -5.9% |
| **+10¢ (15¢ stop)** | 110767 | 110454 | 313 (189) | 0 | $-40162.51 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 13:37 | +5 | ETH | DOWN | 0.66 | 0.77 | 0.81 |
| 12-19 13:37 | +10 stop | SOL | DOWN | 0.61 | 0.76 | 1.20 |
| 12-19 13:37 | +15 | SOL | DOWN | 0.62 | 0.82 | 1.72 |
| 12-19 13:37 | +10 | SOL | DOWN | 0.62 | 0.76 | 1.10 |
| 12-19 13:37 | +5 | SOL | DOWN | 0.62 | 0.76 | 1.10 |
| 12-19 13:36 | +10 stop | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-19 13:36 | +15 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-19 13:36 | +10 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-19 13:36 | +5 | ETH | DOWN | 0.69 | 0.77 | 0.52 |
| 12-19 13:33 | +10 stop | HYPE | UP | 0.66 | 0.77 | 0.83 |
| 12-19 13:33 | +5 | HYPE | UP | 0.65 | 0.71 | 0.29 |
| 12-19 13:32 | +10 stop | SOL | DOWN | 0.70 | 0.84 | 1.15 |
| 12-19 13:32 | +20 | SOL | DOWN | 0.70 | open |  |
| 12-19 13:32 | +15 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-19 13:32 | +10 | SOL | DOWN | 0.70 | 0.84 | 1.15 |
| 12-19 13:32 | +5 | SOL | DOWN | 0.70 | 0.75 | 0.21 |
| 12-19 13:32 | +10 stop | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 12-19 13:32 | +20 | ETH | DOWN | 0.59 | 0.84 | 2.23 |
| 12-19 13:32 | +15 | ETH | DOWN | 0.59 | 0.76 | 1.40 |
| 12-19 13:32 | +10 | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 12-19 13:32 | +5 | ETH | DOWN | 0.59 | 0.67 | 0.47 |
| 12-19 13:31 | +10 stop | HYPE | DOWN | 0.65 | 0.49 | -1.94 |
| 12-19 13:31 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-19 13:31 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-19 13:31 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-19 13:31 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-19 13:26 | +10 stop | BTC | UP | 0.44 | 0.59 | 1.15 |
| 12-19 13:25 | +10 stop | BTC | UP | 0.48 | 0.61 | 0.95 |
| 12-19 13:23 | +10 stop | BTC | DOWN | 0.66 | 0.49 | -2.04 |
| 12-19 13:23 | +5 | BTC | DOWN | 0.66 | yes | -6.76 |
| 12-19 13:22 | +5 | SOL | DOWN | 0.70 | 0.77 | 0.42 |
| 12-19 13:22 | +10 stop | BTC | UP | 0.51 | 0.62 | 0.75 |
| 12-19 13:22 | +5 | BTC | UP | 0.49 | 0.62 | 0.95 |
| 12-19 13:21 | +15 | HYPE | UP | 0.57 | no | -5.88 |
| 12-19 13:21 | +10 stop | HYPE | UP | 0.56 | 0.32 | -2.74 |
| 12-19 13:21 | +10 | HYPE | UP | 0.56 | no | -5.78 |
| 12-19 13:21 | +5 | BNB | DOWN | 0.67 | 0.74 | 0.36 |
| 12-19 13:20 | +5 | BTC | DOWN | 0.45 | 0.60 | 1.15 |
| 12-19 13:20 | +5 | BNB | DOWN | 0.59 | 0.68 | 0.57 |
| 12-19 13:18 | +5 | BNB | DOWN | 0.55 | 0.60 | 0.15 |
