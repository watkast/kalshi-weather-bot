# Range-Scalp Bot

*Updated Sun Dec 13 08:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85542 | 74607 | 10935 (214) | 0 | $-23136.46 | -4.3% |
| **+10¢** | 63520 | 50724 | 12796 (267) | 0 | $-21837.96 | -5.5% |
| **+15¢** | 53159 | 39381 | 13778 (336) | 0 | $-19759.18 | -5.9% |
| **+20¢** | 47298 | 32804 | 14494 (411) | 0 | $-17903.61 | -6.0% |
| **+10¢ (15¢ stop)** | 103735 | 103449 | 286 (174) | 0 | $-38101.71 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 08:19 | +10 stop | ZEC | DOWN | 0.56 | 0.68 | 0.86 |
| 12-13 08:18 | +5 | BNB | DOWN | 0.69 | 0.77 | 0.52 |
| 12-13 08:18 | +10 stop | BNB | DOWN | 0.69 | 0.85 | 1.36 |
| 12-13 08:18 | +5 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-13 08:17 | +5 | ZEC | DOWN | 0.55 | 0.60 | 0.15 |
| 12-13 08:16 | +10 stop | ZEC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-13 08:16 | +20 | ZEC | DOWN | 0.60 | 0.80 | 1.71 |
| 12-13 08:16 | +15 | ZEC | DOWN | 0.61 | 0.80 | 1.62 |
| 12-13 08:16 | +10 | ZEC | DOWN | 0.61 | 0.80 | 1.62 |
| 12-13 08:16 | +5 | ZEC | DOWN | 0.61 | 0.68 | 0.38 |
| 12-13 08:16 | +10 stop | BNB | DOWN | 0.58 | 0.43 | -1.86 |
| 12-13 08:16 | +20 | BNB | DOWN | 0.58 | 0.85 | 2.43 |
| 12-13 08:16 | +15 | BNB | DOWN | 0.58 | 0.73 | 1.18 |
| 12-13 08:16 | +10 | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-13 08:16 | +5 | BNB | DOWN | 0.58 | 0.64 | 0.25 |
| 12-13 08:16 | +10 stop | BTC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-13 08:16 | +20 | BTC | DOWN | 0.67 | 0.92 | 2.23 |
| 12-13 08:16 | +15 | BTC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-13 08:16 | +10 | BTC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-13 08:16 | +5 | BTC | DOWN | 0.67 | 0.76 | 0.61 |
| 12-13 08:16 | +10 stop | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-13 08:16 | +20 | HYPE | DOWN | 0.68 | 0.90 | 1.99 |
| 12-13 08:16 | +15 | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-13 08:16 | +10 | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-13 08:16 | +5 | HYPE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-13 08:16 | +10 stop | ETH | DOWN | 0.68 | 0.81 | 1.03 |
| 12-13 08:16 | +20 | ETH | DOWN | 0.66 | 0.88 | 1.95 |
| 12-13 08:16 | +15 | ETH | DOWN | 0.66 | 0.81 | 1.23 |
| 12-13 08:16 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-13 08:16 | +5 | ETH | DOWN | 0.66 | 0.71 | 0.19 |
| 12-13 08:15 | +10 stop | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-13 08:15 | +20 | DOGE | DOWN | 0.68 | 0.90 | 2.01 |
| 12-13 08:15 | +15 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-13 08:15 | +10 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-13 08:15 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.21 |
| 12-13 08:12 | +5 | XRP | DOWN | 0.35 | 0.54 | 1.56 |
| 12-13 08:12 | +10 | DOGE | DOWN | 0.63 | 0.85 | 1.94 |
| 12-13 08:12 | +5 | DOGE | DOWN | 0.63 | 0.85 | 1.94 |
| 12-13 08:12 | +5 | XRP | DOWN | 0.59 | 0.65 | 0.27 |
| 12-13 08:12 | +10 stop | XRP | DOWN | 0.60 | 0.33 | -3.03 |
