# Range-Scalp Bot

*Updated Sun Dec 06 22:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80975 | 70625 | 10350 (187) | 0 | $-21976.69 | -4.3% |
| **+10¢** | 60199 | 48081 | 12118 (233) | 0 | $-20842.98 | -5.5% |
| **+15¢** | 50439 | 37397 | 13042 (295) | 0 | $-18769.20 | -5.9% |
| **+20¢** | 44891 | 31171 | 13720 (369) | 0 | $-16970.20 | -6.0% |
| **+10¢ (15¢ stop)** | 98338 | 98089 | 249 (149) | 0 | $-36271.28 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 22:17 | +5 | DOGE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-06 22:17 | +10 stop | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-06 22:17 | +10 | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-06 22:17 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 12-06 22:17 | +5 | XRP | DOWN | 0.62 | 0.68 | 0.27 |
| 12-06 22:17 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 12-06 22:16 | +5 | ZEC | DOWN | 0.65 | 0.74 | 0.60 |
| 12-06 22:16 | +10 stop | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-06 22:16 | +20 | BNB | DOWN | 0.63 | 0.85 | 1.94 |
| 12-06 22:16 | +15 | BNB | DOWN | 0.63 | 0.79 | 1.31 |
| 12-06 22:16 | +10 | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-06 22:16 | +5 | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-06 22:16 | +10 stop | NEAR | DOWN | 0.62 | 0.82 | 1.72 |
| 12-06 22:16 | +20 | NEAR | DOWN | 0.64 | 0.86 | 1.94 |
| 12-06 22:16 | +15 | NEAR | DOWN | 0.64 | 0.82 | 1.52 |
| 12-06 22:16 | +10 | NEAR | DOWN | 0.64 | 0.82 | 1.52 |
| 12-06 22:16 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-06 22:16 | +10 stop | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-06 22:16 | +20 | BTC | DOWN | 0.67 | 0.87 | 1.76 |
| 12-06 22:16 | +15 | BTC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-06 22:16 | +10 | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-06 22:16 | +5 | BTC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-06 22:16 | +10 stop | ZEC | DOWN | 0.57 | 0.74 | 1.38 |
| 12-06 22:16 | +20 | ZEC | DOWN | 0.57 | 0.81 | 2.11 |
| 12-06 22:16 | +15 | ZEC | DOWN | 0.58 | 0.74 | 1.28 |
| 12-06 22:16 | +10 | ZEC | DOWN | 0.58 | 0.74 | 1.28 |
| 12-06 22:16 | +5 | ZEC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-06 22:16 | +10 stop | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-06 22:16 | +20 | DOGE | DOWN | 0.62 | 0.83 | 1.83 |
| 12-06 22:16 | +15 | DOGE | DOWN | 0.62 | 0.80 | 1.51 |
| 12-06 22:16 | +10 | DOGE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-06 22:16 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-06 22:16 | +10 stop | ETH | DOWN | 0.60 | 0.72 | 0.88 |
| 12-06 22:16 | +20 | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 12-06 22:16 | +15 | ETH | DOWN | 0.60 | 0.76 | 1.30 |
| 12-06 22:16 | +10 | ETH | DOWN | 0.60 | 0.72 | 0.88 |
| 12-06 22:16 | +5 | ETH | DOWN | 0.60 | 0.66 | 0.27 |
| 12-06 22:16 | +10 stop | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-06 22:16 | +20 | XRP | DOWN | 0.63 | 0.84 | 1.83 |
| 12-06 22:16 | +15 | XRP | DOWN | 0.64 | 0.84 | 1.73 |
