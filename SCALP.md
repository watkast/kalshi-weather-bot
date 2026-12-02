# Range-Scalp Bot

*Updated Wed Dec 02 03:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77545 | 67632 | 9913 (172) | 0 | $-21096.08 | -4.3% |
| **+10¢** | 57710 | 46116 | 11594 (219) | 0 | $-19835.11 | -5.5% |
| **+15¢** | 48331 | 35847 | 12484 (279) | 0 | $-17857.52 | -5.9% |
| **+20¢** | 43001 | 29864 | 13137 (350) | 1 | $-16188.35 | -6.0% |
| **+10¢ (15¢ stop)** | 94423 | 94194 | 229 (138) | 0 | $-35090.29 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 03:28 | +5 | NEAR | DOWN | 0.52 | 0.64 | 0.85 |
| 12-02 03:27 | +10 stop | DOGE | UP | 0.65 | 0.83 | 1.54 |
| 12-02 03:27 | +15 | DOGE | UP | 0.68 | 0.83 | 1.24 |
| 12-02 03:27 | +10 | DOGE | UP | 0.70 | 0.83 | 1.05 |
| 12-02 03:27 | +5 | DOGE | UP | 0.69 | 0.83 | 1.15 |
| 12-02 03:27 | +10 stop | NEAR | DOWN | 0.57 | 0.82 | 2.21 |
| 12-02 03:27 | +20 | NEAR | DOWN | 0.57 | 0.82 | 2.21 |
| 12-02 03:27 | +15 | NEAR | DOWN | 0.57 | 0.82 | 2.23 |
| 12-02 03:27 | +10 | NEAR | DOWN | 0.57 | 0.82 | 2.24 |
| 12-02 03:27 | +5 | NEAR | DOWN | 0.53 | 0.65 | 0.89 |
| 12-02 03:24 | +10 stop | BTC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-02 03:24 | +10 stop | DOGE | DOWN | 0.56 | 0.87 | 2.84 |
| 12-02 03:23 | +10 stop | SOL | DOWN | 0.67 | 0.87 | 1.76 |
| 12-02 03:23 | +5 | SOL | DOWN | 0.67 | 0.76 | 0.61 |
| 12-02 03:23 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.92 |
| 12-02 03:23 | +15 | ETH | DOWN | 0.66 | 0.86 | 1.76 |
| 12-02 03:23 | +10 | ETH | DOWN | 0.65 | 0.78 | 1.01 |
| 12-02 03:23 | +5 | ETH | DOWN | 0.65 | 0.74 | 0.60 |
| 12-02 03:22 | +10 stop | NEAR | DOWN | 0.63 | 0.77 | 1.10 |
| 12-02 03:22 | +10 | NEAR | DOWN | 0.64 | 0.77 | 1.01 |
| 12-02 03:22 | +5 | NEAR | DOWN | 0.63 | 0.77 | 1.10 |
| 12-02 03:22 | +10 stop | BTC | DOWN | 0.71 | 0.52 | -2.23 |
| 12-02 03:22 | +15 | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-02 03:22 | +10 | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-02 03:22 | +5 | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-02 03:22 | +10 stop | DOGE | DOWN | 0.65 | 0.48 | -2.04 |
| 12-02 03:21 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.69 |
| 12-02 03:20 | +10 stop | NEAR | UP | 0.64 | 0.45 | -2.25 |
| 12-02 03:19 | +10 stop | DOGE | UP | 0.55 | 0.34 | -2.44 |
| 12-02 03:19 | +10 stop | SOL | DOWN | 0.60 | 0.75 | 1.19 |
| 12-02 03:19 | +10 stop | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-02 03:19 | +20 | ETH | DOWN | 0.63 | 0.86 | 2.04 |
| 12-02 03:19 | +15 | ETH | DOWN | 0.63 | 0.80 | 1.41 |
| 12-02 03:19 | +10 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-02 03:19 | +5 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-02 03:19 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-02 03:19 | +20 | BTC | DOWN | 0.64 | 0.86 | 1.94 |
| 12-02 03:19 | +15 | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-02 03:19 | +10 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-02 03:19 | +5 | BTC | DOWN | 0.65 | 0.71 | 0.29 |
