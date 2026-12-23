# Range-Scalp Bot

*Updated Wed Dec 23 12:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97329 | 84901 | 12428 (251) | 0 | $-26224.41 | -4.3% |
| **+10¢** | 72047 | 57504 | 14543 (307) | 0 | $-24864.02 | -5.5% |
| **+15¢** | 60315 | 44673 | 15642 (391) | 0 | $-22269.59 | -5.9% |
| **+20¢** | 53628 | 37176 | 16452 (483) | 1 | $-20087.80 | -6.0% |
| **+10¢ (15¢ stop)** | 117419 | 117077 | 342 (203) | 0 | $-42304.50 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 12:56 | +10 stop | ZEC | DOWN | 0.55 | 0.69 | 1.07 |
| 12-23 12:56 | +15 | ZEC | DOWN | 0.55 | 0.80 | 2.20 |
| 12-23 12:56 | +10 | ZEC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-23 12:56 | +5 | ZEC | DOWN | 0.56 | 0.62 | 0.25 |
| 12-23 12:53 | +10 stop | ZEC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-23 12:53 | +15 | ZEC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-23 12:53 | +10 | ZEC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-23 12:53 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-23 12:51 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-23 12:50 | +5 | HYPE | DOWN | 0.56 | 0.63 | 0.35 |
| 12-23 12:50 | +10 stop | BNB | DOWN | 0.64 | 0.80 | 1.31 |
| 12-23 12:50 | +5 | ZEC | DOWN | 0.64 | 0.72 | 0.48 |
| 12-23 12:49 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-23 12:49 | +10 stop | ETH | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 12:49 | +15 | ETH | DOWN | 0.71 | 0.86 | 1.26 |
| 12-23 12:49 | +10 | ETH | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 12:48 | +10 stop | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-23 12:48 | +15 | HYPE | DOWN | 0.63 | 0.80 | 1.41 |
| 12-23 12:48 | +10 | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-23 12:48 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-23 12:48 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 12-23 12:48 | +20 | NEAR | DOWN | 0.64 | 0.84 | 1.73 |
| 12-23 12:48 | +15 | NEAR | DOWN | 0.64 | 0.81 | 1.42 |
| 12-23 12:48 | +10 | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 12-23 12:48 | +10 stop | ZEC | DOWN | 0.56 | 0.41 | -1.85 |
| 12-23 12:48 | +15 | ZEC | DOWN | 0.56 | 0.72 | 1.27 |
| 12-23 12:48 | +10 | ZEC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-23 12:48 | +5 | ZEC | DOWN | 0.56 | 0.64 | 0.45 |
| 12-23 12:47 | +5 | ETH | DOWN | 0.67 | 0.72 | 0.19 |
| 12-23 12:47 | +10 stop | BNB | DOWN | 0.70 | 0.53 | -2.03 |
| 12-23 12:47 | +20 | BNB | DOWN | 0.70 | 0.92 | 1.95 |
| 12-23 12:47 | +15 | BNB | DOWN | 0.70 | 0.85 | 1.26 |
| 12-23 12:47 | +10 | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-23 12:47 | +5 | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-23 12:47 | +10 stop | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-23 12:47 | +20 | BTC | DOWN | 0.66 | 0.97 | 2.87 |
| 12-23 12:47 | +15 | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-23 12:47 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-23 12:47 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-23 12:47 | +5 | NEAR | DOWN | 0.70 | 0.78 | 0.52 |
