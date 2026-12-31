# Range-Scalp Bot

*Updated Thu Dec 31 20:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108591 | 94745 | 13846 (284) | 0 | $-29123.69 | -4.3% |
| **+10¢** | 80268 | 64031 | 16237 (355) | 0 | $-27785.11 | -5.5% |
| **+15¢** | 67113 | 49657 | 17456 (447) | 0 | $-24966.79 | -5.9% |
| **+20¢** | 59713 | 41360 | 18353 (550) | 0 | $-22403.19 | -6.0% |
| **+10¢ (15¢ stop)** | 130519 | 130129 | 390 (235) | 0 | $-46136.57 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 20:27 | +10 stop | BNB | DOWN | 0.55 | 0.35 | -2.34 |
| 12-31 20:26 | +10 stop | BNB | UP | 0.70 | 0.53 | -2.03 |
| 12-31 20:26 | +10 stop | ETH | UP | 0.57 | 0.15 | -4.47 |
| 12-31 20:26 | +10 stop | ZEC | DOWN | 0.54 | 0.69 | 1.17 |
| 12-31 20:25 | +10 stop | ZEC | UP | 0.62 | 0.42 | -2.35 |
| 12-31 20:25 | +10 stop | ETH | DOWN | 0.58 | 0.42 | -1.96 |
| 12-31 20:25 | +5 | ETH | DOWN | 0.59 | 0.84 | 2.23 |
| 12-31 20:23 | +10 stop | BNB | UP | 0.57 | 0.73 | 1.28 |
| 12-31 20:21 | +10 stop | ZEC | UP | 0.64 | 0.48 | -1.95 |
| 12-31 20:21 | +10 stop | BNB | UP | 0.71 | 0.54 | -2.00 |
| 12-31 20:20 | +10 stop | BTC | UP | 0.63 | 0.75 | 0.89 |
| 12-31 20:20 | +10 stop | ETH | DOWN | 0.64 | 0.47 | -2.05 |
| 12-31 20:20 | +5 | ETH | DOWN | 0.64 | 0.71 | 0.38 |
| 12-31 20:20 | +10 stop | BNB | DOWN | 0.56 | 0.39 | -2.05 |
| 12-31 20:18 | +10 stop | ZEC | DOWN | 0.67 | 0.45 | -2.54 |
| 12-31 20:18 | +20 | ZEC | DOWN | 0.67 | 0.99 | 3.01 |
| 12-31 20:18 | +15 | ZEC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-31 20:18 | +10 | ZEC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-31 20:18 | +5 | ZEC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-31 20:18 | +10 stop | ETH | UP | 0.48 | 0.33 | -1.84 |
| 12-31 20:18 | +10 stop | BNB | UP | 0.65 | 0.48 | -2.04 |
| 12-31 20:17 | +10 stop | BNB | UP | 0.50 | 0.60 | 0.65 |
| 12-31 20:17 | +5 | DOGE | UP | 0.64 | 0.73 | 0.59 |
| 12-31 20:17 | +10 stop | ETH | UP | 0.50 | 0.63 | 0.95 |
| 12-31 20:17 | +10 stop | SOL | UP | 0.68 | 0.86 | 1.55 |
| 12-31 20:16 | +10 stop | BTC | UP | 0.71 | 0.54 | -2.03 |
| 12-31 20:16 | +20 | BTC | UP | 0.71 | 0.92 | 1.91 |
| 12-31 20:16 | +15 | BTC | UP | 0.71 | 0.86 | 1.26 |
| 12-31 20:16 | +10 | BTC | UP | 0.71 | 0.83 | 0.95 |
| 12-31 20:16 | +5 | BTC | UP | 0.71 | 0.76 | 0.22 |
| 12-31 20:16 | +10 stop | NEAR | UP | 0.70 | 0.93 | 2.06 |
| 12-31 20:16 | +20 | NEAR | UP | 0.70 | 0.93 | 2.06 |
| 12-31 20:16 | +15 | NEAR | UP | 0.69 | 0.93 | 2.16 |
| 12-31 20:16 | +10 | NEAR | UP | 0.70 | 0.93 | 2.06 |
| 12-31 20:16 | +5 | NEAR | UP | 0.70 | 0.75 | 0.21 |
| 12-31 20:15 | +10 stop | BNB | DOWN | 0.61 | 0.33 | -3.13 |
| 12-31 20:15 | +20 | BNB | DOWN | 0.61 | yes | -6.27 |
| 12-31 20:15 | +15 | BNB | DOWN | 0.61 | yes | -6.27 |
| 12-31 20:15 | +10 | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-31 20:15 | +5 | BNB | DOWN | 0.61 | 0.72 | 0.78 |
