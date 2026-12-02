# Range-Scalp Bot

*Updated Wed Dec 02 03:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77550 | 67637 | 9913 (172) | 0 | $-21091.44 | -4.3% |
| **+10¢** | 57715 | 46121 | 11594 (219) | 0 | $-19829.10 | -5.5% |
| **+15¢** | 48336 | 35852 | 12484 (279) | 0 | $-17850.03 | -5.9% |
| **+20¢** | 43007 | 29869 | 13138 (350) | 0 | $-16185.53 | -6.0% |
| **+10¢ (15¢ stop)** | 94428 | 94199 | 229 (138) | 0 | $-35084.08 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 03:31 | +10 stop | ETH | DOWN | 0.68 | 0.91 | 2.07 |
| 12-02 03:31 | +20 | ETH | DOWN | 0.69 | 0.91 | 1.98 |
| 12-02 03:31 | +15 | ETH | DOWN | 0.69 | 0.91 | 1.98 |
| 12-02 03:31 | +10 | ETH | DOWN | 0.69 | 0.91 | 1.98 |
| 12-02 03:31 | +5 | ETH | DOWN | 0.69 | 0.77 | 0.52 |
| 12-02 03:31 | +10 stop | BTC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-02 03:31 | +20 | BTC | DOWN | 0.65 | 0.85 | 1.75 |
| 12-02 03:31 | +15 | BTC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-02 03:31 | +10 | BTC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-02 03:31 | +5 | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-02 03:31 | +10 stop | DOGE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-02 03:31 | +20 | DOGE | DOWN | 0.59 | 0.87 | 2.55 |
| 12-02 03:31 | +15 | DOGE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-02 03:31 | +10 | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-02 03:31 | +5 | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-02 03:31 | +10 stop | NEAR | DOWN | 0.69 | 0.82 | 1.04 |
| 12-02 03:31 | +20 | NEAR | DOWN | 0.69 | 0.91 | 1.96 |
| 12-02 03:31 | +15 | NEAR | DOWN | 0.69 | 0.85 | 1.36 |
| 12-02 03:31 | +10 | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 12-02 03:31 | +5 | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 12-02 03:31 | +10 stop | XRP | DOWN | 0.64 | 0.78 | 1.10 |
| 12-02 03:31 | +20 | XRP | DOWN | 0.64 | 0.84 | 1.73 |
| 12-02 03:31 | +15 | XRP | DOWN | 0.64 | 0.83 | 1.63 |
| 12-02 03:31 | +10 | XRP | DOWN | 0.64 | 0.78 | 1.10 |
| 12-02 03:31 | +5 | XRP | DOWN | 0.64 | 0.78 | 1.10 |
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
