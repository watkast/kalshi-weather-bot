# Range-Scalp Bot

*Updated Fri Jan 01 20:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109831 | 95824 | 14007 (291) | 1 | $-29453.27 | -4.3% |
| **+10¢** | 81207 | 64790 | 16417 (362) | 1 | $-28021.65 | -5.5% |
| **+15¢** | 67895 | 50242 | 17653 (457) | 1 | $-25171.27 | -5.9% |
| **+20¢** | 60416 | 41862 | 18554 (560) | 1 | $-22507.33 | -5.9% |
| **+10¢ (15¢ stop)** | 131987 | 131591 | 396 (239) | 0 | $-46385.49 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 20:22 | +10 stop | ZEC | DOWN | 0.63 | 0.91 | 2.58 |
| 01-01 20:21 | +10 stop | DOGE | DOWN | 0.68 | 0.81 | 1.03 |
| 01-01 20:21 | +10 stop | XRP | DOWN | 0.71 | 0.85 | 1.16 |
| 01-01 20:19 | +10 stop | ZEC | UP | 0.68 | 0.53 | -1.84 |
| 01-01 20:19 | +10 | ZEC | UP | 0.68 | open |  |
| 01-01 20:19 | +5 | ZEC | UP | 0.68 | open |  |
| 01-01 20:19 | +10 stop | DOGE | UP | 0.55 | 0.39 | -1.95 |
| 01-01 20:19 | +10 stop | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 01-01 20:19 | +20 | ETH | DOWN | 0.64 | 0.88 | 2.15 |
| 01-01 20:19 | +15 | ETH | DOWN | 0.64 | 0.82 | 1.52 |
| 01-01 20:19 | +10 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 01-01 20:19 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 01-01 20:18 | +10 stop | XRP | UP | 0.58 | 0.42 | -1.96 |
| 01-01 20:17 | +10 stop | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 01-01 20:17 | +20 | SOL | DOWN | 0.66 | 0.88 | 1.96 |
| 01-01 20:17 | +15 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 01-01 20:17 | +10 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 01-01 20:17 | +5 | SOL | DOWN | 0.66 | 0.74 | 0.50 |
| 01-01 20:17 | +10 stop | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 01-01 20:17 | +20 | ZEC | UP | 0.67 | open |  |
| 01-01 20:17 | +15 | ZEC | UP | 0.67 | open |  |
| 01-01 20:17 | +10 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 01-01 20:17 | +5 | ZEC | UP | 0.67 | 0.76 | 0.61 |
| 01-01 20:17 | +10 stop | BNB | DOWN | 0.56 | 0.76 | 1.69 |
| 01-01 20:17 | +20 | BNB | DOWN | 0.56 | 0.76 | 1.69 |
| 01-01 20:17 | +15 | BNB | DOWN | 0.56 | 0.76 | 1.69 |
| 01-01 20:17 | +10 | BNB | DOWN | 0.56 | 0.76 | 1.69 |
| 01-01 20:17 | +5 | BNB | DOWN | 0.57 | 0.62 | 0.15 |
| 01-01 20:17 | +10 stop | BTC | DOWN | 0.59 | 0.76 | 1.40 |
| 01-01 20:17 | +20 | BTC | DOWN | 0.59 | 0.85 | 2.34 |
| 01-01 20:17 | +15 | BTC | DOWN | 0.59 | 0.76 | 1.40 |
| 01-01 20:17 | +10 | BTC | DOWN | 0.59 | 0.76 | 1.40 |
| 01-01 20:17 | +5 | BTC | DOWN | 0.59 | 0.67 | 0.47 |
| 01-01 20:16 | +10 stop | DOGE | DOWN | 0.70 | 0.54 | -1.93 |
| 01-01 20:16 | +20 | DOGE | DOWN | 0.70 | 0.90 | 1.78 |
| 01-01 20:16 | +15 | DOGE | DOWN | 0.70 | 0.89 | 1.68 |
| 01-01 20:16 | +10 | DOGE | DOWN | 0.69 | 0.81 | 0.94 |
| 01-01 20:16 | +5 | DOGE | DOWN | 0.69 | 0.81 | 0.94 |
| 01-01 20:16 | +10 stop | XRP | DOWN | 0.66 | 0.50 | -1.94 |
| 01-01 20:16 | +20 | XRP | DOWN | 0.66 | 0.92 | 2.33 |
