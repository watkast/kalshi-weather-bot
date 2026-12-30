# Range-Scalp Bot

*Updated Wed Dec 30 13:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106866 | 93237 | 13629 (282) | 0 | $-28652.38 | -4.3% |
| **+10¢** | 79010 | 63031 | 15979 (351) | 0 | $-27316.40 | -5.5% |
| **+15¢** | 66075 | 48898 | 17177 (441) | 0 | $-24499.05 | -5.9% |
| **+20¢** | 58800 | 40734 | 18066 (543) | 0 | $-22043.86 | -6.0% |
| **+10¢ (15¢ stop)** | 128523 | 128136 | 387 (232) | 0 | $-45393.50 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 13:21 | +10 stop | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-30 13:20 | +10 stop | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-30 13:19 | +5 | BNB | DOWN | 0.62 | 0.77 | 1.20 |
| 12-30 13:19 | +5 | DOGE | DOWN | 0.59 | 0.67 | 0.47 |
| 12-30 13:19 | +10 stop | ETH | DOWN | 0.59 | 0.71 | 0.88 |
| 12-30 13:19 | +10 | ETH | DOWN | 0.59 | 0.71 | 0.88 |
| 12-30 13:19 | +5 | ETH | DOWN | 0.59 | 0.71 | 0.88 |
| 12-30 13:18 | +10 stop | BTC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-30 13:18 | +10 | BTC | DOWN | 0.57 | 0.69 | 0.87 |
| 12-30 13:18 | +5 | BTC | DOWN | 0.60 | 0.69 | 0.58 |
| 12-30 13:18 | +10 stop | NEAR | DOWN | 0.62 | 0.75 | 0.99 |
| 12-30 13:18 | +20 | NEAR | DOWN | 0.63 | 0.85 | 1.94 |
| 12-30 13:18 | +15 | NEAR | DOWN | 0.63 | 0.81 | 1.52 |
| 12-30 13:18 | +10 | NEAR | DOWN | 0.63 | 0.75 | 0.86 |
| 12-30 13:18 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-30 13:17 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-30 13:17 | +20 | HYPE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-30 13:17 | +15 | HYPE | DOWN | 0.68 | 0.85 | 1.46 |
| 12-30 13:17 | +10 | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-30 13:17 | +5 | HYPE | DOWN | 0.67 | 0.76 | 0.61 |
| 12-30 13:17 | +5 | ETH | DOWN | 0.62 | 0.70 | 0.48 |
| 12-30 13:17 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-30 13:16 | +10 stop | BTC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-30 13:16 | +20 | BTC | DOWN | 0.53 | 0.78 | 2.19 |
| 12-30 13:16 | +15 | BTC | DOWN | 0.53 | 0.69 | 1.27 |
| 12-30 13:16 | +10 | BTC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-30 13:16 | +5 | BTC | DOWN | 0.53 | 0.59 | 0.25 |
| 12-30 13:16 | +10 stop | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-30 13:16 | +20 | BNB | DOWN | 0.65 | 0.88 | 2.06 |
| 12-30 13:16 | +15 | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-30 13:16 | +10 | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-30 13:16 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-30 13:16 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-30 13:16 | +20 | DOGE | DOWN | 0.65 | 0.86 | 1.85 |
| 12-30 13:16 | +15 | DOGE | DOWN | 0.65 | 0.86 | 1.85 |
| 12-30 13:16 | +10 | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-30 13:16 | +5 | DOGE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-30 13:16 | +10 stop | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-30 13:16 | +20 | ETH | DOWN | 0.59 | 0.86 | 2.44 |
| 12-30 13:16 | +15 | ETH | DOWN | 0.59 | 0.86 | 2.44 |
