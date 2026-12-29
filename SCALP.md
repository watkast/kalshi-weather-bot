# Range-Scalp Bot

*Updated Tue Dec 29 15:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105741 | 92248 | 13493 (279) | 0 | $-28399.57 | -4.3% |
| **+10¢** | 78158 | 62343 | 15815 (347) | 1 | $-27097.60 | -5.5% |
| **+15¢** | 65365 | 48368 | 16997 (434) | 1 | $-24289.08 | -5.9% |
| **+20¢** | 58181 | 40304 | 17877 (535) | 1 | $-21828.75 | -6.0% |
| **+10¢ (15¢ stop)** | 127239 | 126860 | 379 (227) | 0 | $-45057.13 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 15:07 | +10 stop | HYPE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-29 15:07 | +5 | HYPE | DOWN | 0.67 | 0.72 | 0.19 |
| 12-29 15:06 | +10 stop | HYPE | UP | 0.40 | 0.62 | 1.86 |
| 12-29 15:06 | +5 | HYPE | UP | 0.41 | 0.62 | 1.76 |
| 12-29 15:06 | +10 stop | BTC | DOWN | 0.50 | 0.69 | 1.57 |
| 12-29 15:06 | +5 | BTC | DOWN | 0.49 | 0.69 | 1.67 |
| 12-29 15:04 | +5 | BNB | DOWN | 0.70 | 0.84 | 1.15 |
| 12-29 15:03 | +5 | BNB | DOWN | 0.61 | 0.68 | 0.37 |
| 12-29 15:03 | +5 | SOL | DOWN | 0.70 | 0.79 | 0.63 |
| 12-29 15:03 | +10 stop | ETH | DOWN | 0.69 | 0.81 | 0.94 |
| 12-29 15:03 | +10 | ETH | DOWN | 0.69 | 0.81 | 0.94 |
| 12-29 15:03 | +5 | ETH | DOWN | 0.69 | 0.76 | 0.42 |
| 12-29 15:03 | +10 stop | HYPE | DOWN | 0.60 | 0.35 | -2.82 |
| 12-29 15:03 | +5 | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-29 15:03 | +10 stop | BTC | DOWN | 0.67 | 0.52 | -1.84 |
| 12-29 15:03 | +20 | BTC | DOWN | 0.67 | 0.88 | 1.86 |
| 12-29 15:03 | +15 | BTC | DOWN | 0.67 | 0.88 | 1.86 |
| 12-29 15:03 | +10 | BTC | DOWN | 0.67 | 0.88 | 1.86 |
| 12-29 15:03 | +5 | BTC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-29 15:03 | +10 stop | DOGE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-29 15:03 | +20 | DOGE | DOWN | 0.65 | 0.91 | 2.34 |
| 12-29 15:03 | +15 | DOGE | DOWN | 0.65 | 0.83 | 1.54 |
| 12-29 15:03 | +10 | DOGE | DOWN | 0.65 | 0.83 | 1.54 |
| 12-29 15:03 | +5 | DOGE | DOWN | 0.65 | 0.83 | 1.54 |
| 12-29 15:02 | +10 stop | XRP | DOWN | 0.64 | 0.81 | 1.42 |
| 12-29 15:02 | +20 | XRP | DOWN | 0.64 | 0.91 | 2.46 |
| 12-29 15:02 | +15 | XRP | DOWN | 0.64 | 0.81 | 1.42 |
| 12-29 15:02 | +10 | XRP | DOWN | 0.64 | 0.81 | 1.42 |
| 12-29 15:02 | +5 | XRP | DOWN | 0.64 | 0.69 | 0.18 |
| 12-29 15:02 | +10 stop | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-29 15:02 | +20 | ZEC | DOWN | 0.66 | 0.86 | 1.75 |
| 12-29 15:02 | +15 | ZEC | DOWN | 0.66 | 0.85 | 1.65 |
| 12-29 15:02 | +10 | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-29 15:02 | +5 | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-29 15:02 | +10 stop | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-29 15:02 | +20 | ETH | DOWN | 0.54 | 0.76 | 1.89 |
| 12-29 15:02 | +15 | ETH | DOWN | 0.54 | 0.76 | 1.89 |
| 12-29 15:02 | +10 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-29 15:02 | +5 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-29 15:02 | +10 stop | NEAR | DOWN | 0.59 | 0.78 | 1.60 |
