# Range-Scalp Bot

*Updated Fri Dec 18 15:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90114 | 78605 | 11509 (233) | 0 | $-24214.39 | -4.3% |
| **+10¢** | 66843 | 53385 | 13458 (289) | 0 | $-22751.99 | -5.4% |
| **+15¢** | 55958 | 41480 | 14478 (366) | 0 | $-20401.77 | -5.8% |
| **+20¢** | 49790 | 34567 | 15223 (449) | 0 | $-18318.39 | -5.9% |
| **+10¢ (15¢ stop)** | 109027 | 108720 | 307 (187) | 0 | $-39549.22 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 15:38 | +5 | ZEC | DOWN | 0.68 | 0.77 | 0.62 |
| 12-18 15:38 | +10 stop | HYPE | DOWN | 0.51 | 0.73 | 1.88 |
| 12-18 15:38 | +5 | HYPE | DOWN | 0.51 | 0.57 | 0.24 |
| 12-18 15:37 | +5 | ETH | DOWN | 0.65 | 0.80 | 1.22 |
| 12-18 15:37 | +5 | XRP | DOWN | 0.65 | 0.70 | 0.21 |
| 12-18 15:37 | +5 | ZEC | DOWN | 0.64 | 0.71 | 0.38 |
| 12-18 15:37 | +10 stop | HYPE | DOWN | 0.54 | 0.65 | 0.76 |
| 12-18 15:37 | +10 | HYPE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-18 15:37 | +5 | HYPE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-18 15:37 | +15 | ETH | DOWN | 0.54 | 0.69 | 1.17 |
| 12-18 15:37 | +5 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-18 15:37 | +5 | BNB | DOWN | 0.63 | 0.70 | 0.38 |
| 12-18 15:37 | +10 stop | XRP | DOWN | 0.59 | 0.69 | 0.68 |
| 12-18 15:37 | +20 | XRP | DOWN | 0.59 | 0.80 | 1.81 |
| 12-18 15:37 | +15 | XRP | DOWN | 0.59 | 0.80 | 1.81 |
| 12-18 15:37 | +10 | XRP | DOWN | 0.59 | 0.69 | 0.68 |
| 12-18 15:37 | +5 | XRP | DOWN | 0.59 | 0.66 | 0.37 |
| 12-18 15:35 | +10 stop | BNB | DOWN | 0.71 | 0.82 | 0.84 |
| 12-18 15:35 | +15 | BNB | DOWN | 0.71 | 0.86 | 1.26 |
| 12-18 15:35 | +10 | BNB | DOWN | 0.71 | 0.82 | 0.84 |
| 12-18 15:35 | +5 | BNB | DOWN | 0.71 | 0.76 | 0.22 |
| 12-18 15:35 | +10 stop | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-18 15:35 | +15 | ZEC | DOWN | 0.66 | 0.84 | 1.54 |
| 12-18 15:35 | +10 | ZEC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-18 15:35 | +5 | ZEC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-18 15:35 | +10 stop | HYPE | DOWN | 0.69 | 0.79 | 0.74 |
| 12-18 15:35 | +20 | HYPE | DOWN | 0.69 | 0.91 | 2.02 |
| 12-18 15:35 | +15 | HYPE | DOWN | 0.69 | 0.91 | 2.02 |
| 12-18 15:35 | +10 | HYPE | DOWN | 0.69 | 0.79 | 0.74 |
| 12-18 15:35 | +5 | HYPE | DOWN | 0.69 | 0.79 | 0.74 |
| 12-18 15:35 | +5 | ETH | DOWN | 0.71 | 0.76 | 0.22 |
| 12-18 15:35 | +10 stop | NEAR | DOWN | 0.64 | 0.77 | 1.00 |
| 12-18 15:35 | +20 | NEAR | DOWN | 0.64 | 0.84 | 1.73 |
| 12-18 15:35 | +15 | NEAR | DOWN | 0.64 | 0.80 | 1.31 |
| 12-18 15:35 | +10 | NEAR | DOWN | 0.64 | 0.77 | 1.00 |
| 12-18 15:35 | +5 | NEAR | DOWN | 0.64 | 0.77 | 1.00 |
| 12-18 15:34 | +10 stop | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-18 15:34 | +10 | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-18 15:34 | +5 | ETH | DOWN | 0.68 | 0.73 | 0.20 |
| 12-18 15:34 | +20 | DOGE | DOWN | 0.65 | 0.85 | 1.75 |
