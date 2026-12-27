# Range-Scalp Bot

*Updated Sun Dec 27 01:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102349 | 89316 | 13033 (268) | 0 | $-27293.49 | -4.2% |
| **+10¢** | 75680 | 60411 | 15269 (327) | 3 | $-25992.21 | -5.5% |
| **+15¢** | 63302 | 46899 | 16403 (410) | 5 | $-23198.75 | -5.8% |
| **+20¢** | 56315 | 39047 | 17268 (509) | 5 | $-20916.79 | -5.9% |
| **+10¢ (15¢ stop)** | 123196 | 122830 | 366 (219) | 0 | $-43796.06 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 01:41 | +10 stop | ETH | DOWN | 0.67 | 0.88 | 1.86 |
| 12-27 01:41 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 12-27 01:40 | +10 stop | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-27 01:39 | +5 | XRP | DOWN | 0.71 | 0.76 | 0.22 |
| 12-27 01:38 | +10 stop | HYPE | UP | 0.63 | 0.83 | 1.73 |
| 12-27 01:38 | +10 | HYPE | UP | 0.63 | 0.83 | 1.73 |
| 12-27 01:38 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-27 01:38 | +10 stop | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-27 01:38 | +5 | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-27 01:38 | +5 | BTC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-27 01:38 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-27 01:37 | +5 | NEAR | UP | 0.68 | 0.75 | 0.41 |
| 12-27 01:37 | +20 | DOGE | DOWN | 0.70 | 0.94 | 2.23 |
| 12-27 01:37 | +15 | DOGE | DOWN | 0.70 | 0.94 | 2.23 |
| 12-27 01:37 | +5 | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-27 01:37 | +10 stop | ZEC | DOWN | 0.67 | 0.52 | -1.84 |
| 12-27 01:37 | +10 | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-27 01:37 | +5 | ZEC | DOWN | 0.66 | 0.78 | 0.95 |
| 12-27 01:36 | +10 stop | BTC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-27 01:36 | +10 stop | ETH | DOWN | 0.62 | 0.72 | 0.68 |
| 12-27 01:35 | +5 | ZEC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-27 01:34 | +10 stop | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-27 01:34 | +10 | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-27 01:34 | +5 | DOGE | DOWN | 0.70 | 0.78 | 0.52 |
| 12-27 01:34 | +10 stop | SOL | DOWN | 0.67 | 0.80 | 1.02 |
| 12-27 01:34 | +5 | SOL | DOWN | 0.67 | 0.73 | 0.30 |
| 12-27 01:34 | +5 | ZEC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 01:34 | +10 stop | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-27 01:34 | +10 stop | BTC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-27 01:34 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-27 01:33 | +10 stop | ETH | DOWN | 0.66 | 0.51 | -1.84 |
| 12-27 01:33 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-27 01:33 | +5 | ETH | DOWN | 0.66 | 0.72 | 0.29 |
| 12-27 01:33 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 12-27 01:33 | +10 stop | BNB | UP | 0.69 | 0.80 | 0.83 |
| 12-27 01:33 | +10 stop | HYPE | DOWN | 0.49 | 0.59 | 0.65 |
| 12-27 01:33 | +20 | HYPE | DOWN | 0.49 | open |  |
| 12-27 01:33 | +15 | HYPE | DOWN | 0.49 | open |  |
| 12-27 01:33 | +10 | HYPE | DOWN | 0.49 | 0.59 | 0.65 |
| 12-27 01:33 | +5 | HYPE | DOWN | 0.49 | 0.59 | 0.65 |
