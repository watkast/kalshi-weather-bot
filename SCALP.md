# Range-Scalp Bot

*Updated Sat Jan 02 07:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110459 | 96384 | 14075 (292) | 0 | $-29546.23 | -4.3% |
| **+10¢** | 81665 | 65168 | 16497 (364) | 0 | $-28086.50 | -5.5% |
| **+15¢** | 68266 | 50523 | 17743 (460) | 0 | $-25243.77 | -5.9% |
| **+20¢** | 60759 | 42105 | 18654 (565) | 0 | $-22565.97 | -5.9% |
| **+10¢ (15¢ stop)** | 132650 | 132253 | 397 (240) | 0 | $-46529.06 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 07:34 | +10 stop | NEAR | DOWN | 0.63 | 0.82 | 1.62 |
| 01-02 07:34 | +10 | NEAR | DOWN | 0.63 | 0.82 | 1.62 |
| 01-02 07:34 | +5 | NEAR | DOWN | 0.64 | 0.72 | 0.49 |
| 01-02 07:32 | +10 stop | NEAR | DOWN | 0.55 | 0.65 | 0.66 |
| 01-02 07:32 | +20 | NEAR | DOWN | 0.55 | 0.82 | 2.41 |
| 01-02 07:32 | +15 | NEAR | DOWN | 0.55 | 0.72 | 1.37 |
| 01-02 07:32 | +10 | NEAR | DOWN | 0.55 | 0.65 | 0.66 |
| 01-02 07:32 | +5 | NEAR | DOWN | 0.55 | 0.65 | 0.66 |
| 01-02 07:32 | +10 stop | XRP | DOWN | 0.52 | 0.78 | 2.29 |
| 01-02 07:32 | +20 | XRP | DOWN | 0.52 | 0.78 | 2.29 |
| 01-02 07:32 | +15 | XRP | DOWN | 0.52 | 0.78 | 2.29 |
| 01-02 07:32 | +10 | XRP | DOWN | 0.51 | 0.61 | 0.65 |
| 01-02 07:32 | +5 | XRP | DOWN | 0.51 | 0.61 | 0.65 |
| 01-02 07:32 | +10 stop | BNB | DOWN | 0.63 | 0.82 | 1.62 |
| 01-02 07:32 | +20 | BNB | DOWN | 0.63 | 0.85 | 1.94 |
| 01-02 07:32 | +15 | BNB | DOWN | 0.63 | 0.82 | 1.62 |
| 01-02 07:32 | +10 | BNB | DOWN | 0.63 | 0.82 | 1.62 |
| 01-02 07:32 | +5 | BNB | DOWN | 0.63 | 0.82 | 1.62 |
| 01-02 07:31 | +10 stop | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 01-02 07:31 | +20 | ZEC | DOWN | 0.69 | 0.90 | 1.89 |
| 01-02 07:31 | +15 | ZEC | DOWN | 0.69 | 0.90 | 1.90 |
| 01-02 07:31 | +10 | ZEC | DOWN | 0.69 | 0.80 | 0.84 |
| 01-02 07:31 | +5 | ZEC | DOWN | 0.69 | 0.78 | 0.63 |
| 01-02 07:31 | +10 stop | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 01-02 07:31 | +20 | BTC | DOWN | 0.62 | 0.82 | 1.72 |
| 01-02 07:31 | +15 | BTC | DOWN | 0.62 | 0.77 | 1.20 |
| 01-02 07:31 | +10 | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 01-02 07:31 | +5 | BTC | DOWN | 0.62 | 0.70 | 0.48 |
| 01-02 07:31 | +10 stop | ETH | DOWN | 0.63 | 0.76 | 1.00 |
| 01-02 07:31 | +20 | ETH | DOWN | 0.63 | 0.83 | 1.73 |
| 01-02 07:31 | +15 | ETH | DOWN | 0.63 | 0.79 | 1.31 |
| 01-02 07:31 | +10 | ETH | DOWN | 0.63 | 0.76 | 1.00 |
| 01-02 07:31 | +5 | ETH | DOWN | 0.63 | 0.70 | 0.38 |
| 01-02 07:31 | +10 stop | HYPE | DOWN | 0.59 | 0.72 | 0.98 |
| 01-02 07:31 | +20 | HYPE | DOWN | 0.59 | 0.80 | 1.81 |
| 01-02 07:31 | +15 | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 01-02 07:31 | +10 | HYPE | DOWN | 0.59 | 0.72 | 0.98 |
| 01-02 07:31 | +5 | HYPE | DOWN | 0.58 | 0.64 | 0.27 |
| 01-02 07:28 | +10 stop | HYPE | UP | 0.42 | 0.58 | 1.24 |
| 01-02 07:28 | +20 | HYPE | UP | 0.43 | no | -4.48 |
