# Range-Scalp Bot

*Updated Wed Dec 23 14:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97443 | 85004 | 12439 (251) | 1 | $-26233.76 | -4.3% |
| **+10¢** | 72124 | 57567 | 14557 (307) | 2 | $-24886.35 | -5.5% |
| **+15¢** | 60381 | 44725 | 15656 (391) | 2 | $-22276.01 | -5.9% |
| **+20¢** | 53688 | 37220 | 16468 (483) | 2 | $-20089.06 | -6.0% |
| **+10¢ (15¢ stop)** | 117535 | 117193 | 342 (203) | 0 | $-42323.68 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 14:24 | +10 stop | NEAR | DOWN | 0.65 | 0.79 | 1.12 |
| 12-23 14:23 | +10 stop | SOL | DOWN | 0.71 | 0.93 | 2.04 |
| 12-23 14:23 | +15 | SOL | DOWN | 0.71 | 0.93 | 2.04 |
| 12-23 14:23 | +10 | SOL | DOWN | 0.71 | 0.93 | 2.04 |
| 12-23 14:23 | +5 | SOL | DOWN | 0.71 | 0.93 | 2.04 |
| 12-23 14:23 | +10 stop | NEAR | DOWN | 0.71 | 0.54 | -2.03 |
| 12-23 14:22 | +10 stop | HYPE | DOWN | 0.71 | 0.90 | 1.68 |
| 12-23 14:22 | +20 | HYPE | DOWN | 0.71 | 0.94 | 2.16 |
| 12-23 14:22 | +15 | HYPE | DOWN | 0.71 | 0.90 | 1.68 |
| 12-23 14:22 | +10 | HYPE | DOWN | 0.71 | 0.90 | 1.68 |
| 12-23 14:22 | +5 | HYPE | DOWN | 0.71 | 0.80 | 0.63 |
| 12-23 14:21 | +10 stop | NEAR | DOWN | 0.59 | 0.71 | 0.88 |
| 12-23 14:20 | +5 | DOGE | DOWN | 0.62 | 0.68 | 0.27 |
| 12-23 14:20 | +5 | ETH | DOWN | 0.67 | 0.74 | 0.40 |
| 12-23 14:19 | +10 stop | BTC | DOWN | 0.55 | 0.66 | 0.76 |
| 12-23 14:19 | +10 stop | XRP | DOWN | 0.62 | 0.89 | 2.46 |
| 12-23 14:18 | +10 stop | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-23 14:18 | +20 | SOL | DOWN | 0.58 | 0.93 | 3.31 |
| 12-23 14:18 | +15 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-23 14:18 | +10 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-23 14:18 | +5 | SOL | DOWN | 0.58 | 0.67 | 0.56 |
| 12-23 14:18 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-23 14:18 | +5 | BNB | DOWN | 0.68 | 0.74 | 0.30 |
| 12-23 14:18 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-23 14:17 | +5 | NEAR | DOWN | 0.60 | 0.69 | 0.59 |
| 12-23 14:17 | +5 | BNB | DOWN | 0.58 | 0.66 | 0.46 |
| 12-23 14:17 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-23 14:17 | +20 | DOGE | DOWN | 0.64 | 0.91 | 2.45 |
| 12-23 14:17 | +15 | DOGE | DOWN | 0.64 | 0.82 | 1.52 |
| 12-23 14:17 | +10 | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-23 14:17 | +5 | DOGE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-23 14:17 | +10 stop | ETH | DOWN | 0.65 | 0.79 | 1.12 |
| 12-23 14:17 | +20 | ETH | DOWN | 0.65 | 0.91 | 2.35 |
| 12-23 14:17 | +15 | ETH | DOWN | 0.65 | 0.80 | 1.22 |
| 12-23 14:17 | +10 | ETH | DOWN | 0.65 | 0.79 | 1.12 |
| 12-23 14:17 | +5 | ETH | DOWN | 0.65 | 0.73 | 0.50 |
| 12-23 14:17 | +10 stop | ZEC | DOWN | 0.68 | 0.79 | 0.83 |
| 12-23 14:17 | +20 | ZEC | DOWN | 0.68 | 0.89 | 1.88 |
| 12-23 14:17 | +15 | ZEC | DOWN | 0.68 | 0.83 | 1.25 |
| 12-23 14:17 | +10 | ZEC | DOWN | 0.68 | 0.79 | 0.83 |
