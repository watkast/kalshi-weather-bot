# Range-Scalp Bot

*Updated Sun Dec 27 04:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102616 | 89552 | 13064 (269) | 1 | $-27343.99 | -4.2% |
| **+10¢** | 75866 | 60549 | 15317 (328) | 1 | $-26128.06 | -5.5% |
| **+15¢** | 63457 | 47001 | 16456 (411) | 1 | $-23341.01 | -5.9% |
| **+20¢** | 56454 | 39132 | 17322 (510) | 1 | $-21053.06 | -6.0% |
| **+10¢ (15¢ stop)** | 123498 | 123132 | 366 (219) | 0 | $-43916.17 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 04:58 | +10 stop | SOL | UP | 0.67 | 0.80 | 1.02 |
| 12-27 04:54 | +10 stop | SOL | DOWN | 0.61 | 0.43 | -2.15 |
| 12-27 04:51 | +10 stop | BNB | DOWN | 0.71 | 0.83 | 0.95 |
| 12-27 04:51 | +20 | BNB | DOWN | 0.71 | 0.91 | 1.79 |
| 12-27 04:51 | +15 | BNB | DOWN | 0.71 | 0.87 | 1.37 |
| 12-27 04:51 | +10 | BNB | DOWN | 0.71 | 0.83 | 0.95 |
| 12-27 04:51 | +5 | BNB | DOWN | 0.71 | 0.83 | 0.95 |
| 12-27 04:51 | +10 stop | SOL | DOWN | 0.69 | 0.53 | -1.93 |
| 12-27 04:51 | +20 | SOL | DOWN | 0.67 | open |  |
| 12-27 04:51 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-27 04:51 | +10 | SOL | DOWN | 0.64 | open |  |
| 12-27 04:51 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-27 04:51 | +10 stop | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 04:51 | +15 | ZEC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-27 04:51 | +10 | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 04:51 | +5 | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-27 04:50 | +10 stop | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 12-27 04:50 | +20 | ETH | DOWN | 0.62 | 0.83 | 1.83 |
| 12-27 04:50 | +15 | ETH | DOWN | 0.62 | 0.83 | 1.83 |
| 12-27 04:50 | +10 | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 12-27 04:50 | +5 | ETH | DOWN | 0.62 | 0.67 | 0.17 |
| 12-27 04:50 | +15 | BTC | DOWN | 0.61 | 0.77 | 1.30 |
| 12-27 04:50 | +5 | BTC | DOWN | 0.61 | 0.73 | 0.89 |
| 12-27 04:48 | +10 stop | BTC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 04:48 | +10 | BTC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 04:48 | +5 | BTC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-27 04:47 | +5 | BTC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-27 04:46 | +10 stop | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 04:46 | +20 | ZEC | DOWN | 0.67 | 0.93 | 2.42 |
| 12-27 04:46 | +15 | ZEC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-27 04:46 | +10 | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 04:46 | +5 | ZEC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-27 04:46 | +10 stop | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-27 04:46 | +20 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-27 04:46 | +15 | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-27 04:46 | +10 | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-27 04:46 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-27 04:46 | +10 stop | DOGE | DOWN | 0.70 | 0.84 | 1.15 |
| 12-27 04:46 | +20 | DOGE | DOWN | 0.70 | 0.90 | 1.81 |
| 12-27 04:46 | +15 | DOGE | DOWN | 0.70 | 0.86 | 1.36 |
