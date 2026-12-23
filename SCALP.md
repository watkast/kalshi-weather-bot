# Range-Scalp Bot

*Updated Wed Dec 23 00:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96658 | 84321 | 12337 (251) | 1 | $-25967.36 | -4.3% |
| **+10¢** | 71570 | 57132 | 14438 (307) | 1 | $-24594.98 | -5.5% |
| **+15¢** | 59913 | 44379 | 15534 (391) | 1 | $-22069.85 | -5.9% |
| **+20¢** | 53268 | 36927 | 16341 (481) | 1 | $-19943.64 | -6.0% |
| **+10¢ (15¢ stop)** | 116654 | 116312 | 342 (203) | 0 | $-42081.73 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 00:49 | +5 | XRP | DOWN | 0.69 | 0.74 | 0.21 |
| 12-23 00:48 | +10 stop | BTC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-23 00:48 | +10 | BTC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-23 00:47 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-23 00:47 | +10 stop | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 12-23 00:47 | +15 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-23 00:47 | +10 | SOL | DOWN | 0.71 | 0.81 | 0.74 |
| 12-23 00:47 | +5 | BTC | DOWN | 0.69 | 0.78 | 0.62 |
| 12-23 00:47 | +10 stop | BNB | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 00:47 | +10 stop | XRP | DOWN | 0.59 | 0.70 | 0.78 |
| 12-23 00:47 | +20 | XRP | DOWN | 0.59 | 0.79 | 1.71 |
| 12-23 00:47 | +15 | XRP | DOWN | 0.59 | 0.74 | 1.19 |
| 12-23 00:47 | +10 | XRP | DOWN | 0.59 | 0.70 | 0.78 |
| 12-23 00:47 | +5 | XRP | DOWN | 0.59 | 0.65 | 0.27 |
| 12-23 00:46 | +10 stop | HYPE | DOWN | 0.61 | 0.71 | 0.70 |
| 12-23 00:46 | +20 | HYPE | DOWN | 0.61 | 0.81 | 1.74 |
| 12-23 00:46 | +15 | HYPE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-23 00:46 | +10 | HYPE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-23 00:46 | +5 | HYPE | DOWN | 0.60 | 0.68 | 0.47 |
| 12-23 00:46 | +10 stop | NEAR | DOWN | 0.63 | 0.73 | 0.69 |
| 12-23 00:46 | +20 | NEAR | DOWN | 0.63 | 0.83 | 1.73 |
| 12-23 00:46 | +15 | NEAR | DOWN | 0.63 | 0.81 | 1.52 |
| 12-23 00:46 | +10 | NEAR | DOWN | 0.63 | 0.73 | 0.69 |
| 12-23 00:46 | +5 | NEAR | DOWN | 0.63 | 0.69 | 0.28 |
| 12-23 00:46 | +10 stop | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 00:46 | +20 | DOGE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-23 00:46 | +15 | DOGE | DOWN | 0.67 | 0.86 | 1.65 |
| 12-23 00:46 | +10 | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 00:46 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-23 00:46 | +5 | SOL | DOWN | 0.71 | 0.76 | 0.22 |
| 12-23 00:46 | +10 stop | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-23 00:46 | +20 | BTC | DOWN | 0.57 | 0.78 | 1.79 |
| 12-23 00:46 | +15 | BTC | DOWN | 0.57 | 0.78 | 1.79 |
| 12-23 00:46 | +10 | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-23 00:46 | +5 | BTC | DOWN | 0.57 | 0.65 | 0.46 |
| 12-23 00:46 | +10 stop | ETH | DOWN | 0.60 | 0.72 | 0.88 |
| 12-23 00:46 | +20 | ETH | DOWN | 0.60 | 0.81 | 1.82 |
| 12-23 00:46 | +15 | ETH | DOWN | 0.60 | 0.75 | 1.19 |
| 12-23 00:46 | +10 | ETH | DOWN | 0.60 | 0.72 | 0.88 |
| 12-23 00:46 | +5 | ETH | DOWN | 0.60 | 0.68 | 0.47 |
