# Range-Scalp Bot

*Updated Fri Dec 04 01:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78317 | 68306 | 10011 (176) | 0 | $-21284.63 | -4.3% |
| **+10¢** | 58258 | 46550 | 11708 (223) | 0 | $-20038.79 | -5.5% |
| **+15¢** | 48800 | 36192 | 12608 (284) | 0 | $-18034.96 | -5.9% |
| **+20¢** | 43427 | 30156 | 13271 (355) | 0 | $-16374.93 | -6.0% |
| **+10¢ (15¢ stop)** | 95329 | 95096 | 233 (138) | 0 | $-35467.50 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 01:16 | +10 stop | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-04 01:16 | +20 | SOL | DOWN | 0.70 | 0.91 | 1.85 |
| 12-04 01:16 | +15 | SOL | DOWN | 0.70 | 0.86 | 1.36 |
| 12-04 01:16 | +10 | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-04 01:16 | +5 | SOL | DOWN | 0.70 | 0.77 | 0.42 |
| 12-04 01:16 | +10 stop | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-04 01:16 | +20 | DOGE | DOWN | 0.71 | 0.91 | 1.82 |
| 12-04 01:16 | +15 | DOGE | DOWN | 0.71 | 0.87 | 1.37 |
| 12-04 01:16 | +10 | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-04 01:16 | +5 | DOGE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-04 01:16 | +10 stop | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-04 01:16 | +20 | ZEC | DOWN | 0.69 | 0.91 | 1.93 |
| 12-04 01:16 | +15 | ZEC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-04 01:16 | +10 | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-04 01:16 | +5 | ZEC | DOWN | 0.69 | 0.78 | 0.62 |
| 12-04 01:16 | +10 stop | ETH | DOWN | 0.70 | 0.83 | 1.05 |
| 12-04 01:16 | +20 | ETH | DOWN | 0.70 | 0.92 | 2.00 |
| 12-04 01:16 | +15 | ETH | DOWN | 0.70 | 0.86 | 1.36 |
| 12-04 01:16 | +10 | ETH | DOWN | 0.70 | 0.83 | 1.05 |
| 12-04 01:16 | +5 | ETH | DOWN | 0.69 | 0.78 | 0.62 |
| 12-04 01:16 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-04 01:16 | +20 | BTC | DOWN | 0.65 | 0.86 | 1.85 |
| 12-04 01:16 | +15 | BTC | DOWN | 0.65 | 0.84 | 1.64 |
| 12-04 01:16 | +10 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-04 01:16 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-04 01:16 | +10 stop | NEAR | DOWN | 0.62 | 0.76 | 1.10 |
| 12-04 01:16 | +20 | NEAR | DOWN | 0.62 | 0.83 | 1.83 |
| 12-04 01:16 | +15 | NEAR | DOWN | 0.62 | 0.79 | 1.41 |
| 12-04 01:16 | +10 | NEAR | DOWN | 0.62 | 0.76 | 1.10 |
| 12-04 01:16 | +5 | NEAR | DOWN | 0.62 | 0.68 | 0.27 |
| 12-04 01:16 | +10 stop | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-04 01:16 | +20 | XRP | DOWN | 0.61 | 0.83 | 1.93 |
| 12-04 01:16 | +15 | XRP | DOWN | 0.62 | 0.79 | 1.41 |
| 12-04 01:16 | +10 | XRP | DOWN | 0.62 | 0.74 | 0.89 |
| 12-04 01:16 | +5 | XRP | DOWN | 0.62 | 0.67 | 0.17 |
| 12-04 01:07 | +10 stop | NEAR | UP | 0.71 | 0.56 | -1.83 |
| 12-04 01:06 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-04 01:06 | +5 | ZEC | DOWN | 0.68 | yes | -6.96 |
| 12-04 01:05 | +10 stop | HYPE | UP | 0.67 | 0.79 | 0.92 |
| 12-04 01:05 | +10 | HYPE | UP | 0.67 | 0.79 | 0.92 |
