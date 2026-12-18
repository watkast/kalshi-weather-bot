# Range-Scalp Bot

*Updated Fri Dec 18 18:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90343 | 78815 | 11528 (233) | 2 | $-24209.32 | -4.3% |
| **+10¢** | 67004 | 53523 | 13481 (290) | 2 | $-22731.90 | -5.4% |
| **+15¢** | 56102 | 41600 | 14502 (367) | 3 | $-20349.85 | -5.8% |
| **+20¢** | 49916 | 34669 | 15247 (450) | 3 | $-18242.34 | -5.8% |
| **+10¢ (15¢ stop)** | 109297 | 108990 | 307 (187) | 0 | $-39614.61 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 18:57 | +10 stop | NEAR | DOWN | 0.55 | 0.91 | 3.33 |
| 12-18 18:57 | +20 | NEAR | DOWN | 0.52 | 0.91 | 3.60 |
| 12-18 18:57 | +15 | NEAR | DOWN | 0.52 | 0.91 | 3.60 |
| 12-18 18:57 | +10 | NEAR | DOWN | 0.52 | 0.91 | 3.60 |
| 12-18 18:57 | +5 | NEAR | DOWN | 0.52 | 0.60 | 0.45 |
| 12-18 18:56 | +10 stop | HYPE | UP | 0.48 | 0.22 | -2.91 |
| 12-18 18:54 | +10 stop | HYPE | UP | 0.54 | 0.70 | 1.27 |
| 12-18 18:53 | +10 stop | HYPE | UP | 0.71 | 0.52 | -2.23 |
| 12-18 18:51 | +10 stop | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-18 18:50 | +10 stop | NEAR | DOWN | 0.68 | 0.82 | 1.09 |
| 12-18 18:50 | +10 stop | ZEC | DOWN | 0.64 | 0.77 | 1.00 |
| 12-18 18:50 | +10 stop | NEAR | DOWN | 0.57 | 0.68 | 0.79 |
| 12-18 18:50 | +10 stop | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-18 18:50 | +15 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-18 18:50 | +10 | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-18 18:49 | +10 stop | HYPE | UP | 0.68 | 0.48 | -2.37 |
| 12-18 18:49 | +10 stop | XRP | DOWN | 0.60 | 0.70 | 0.68 |
| 12-18 18:49 | +10 stop | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-18 18:49 | +10 | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-18 18:49 | +10 stop | ETH | DOWN | 0.66 | 0.84 | 1.56 |
| 12-18 18:49 | +10 stop | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-18 18:49 | +10 | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-18 18:48 | +10 stop | NEAR | DOWN | 0.70 | 0.51 | -2.22 |
| 12-18 18:48 | +15 | NEAR | DOWN | 0.70 | 0.88 | 1.57 |
| 12-18 18:48 | +10 | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 12-18 18:48 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.32 |
| 12-18 18:48 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |
| 12-18 18:48 | +5 | BTC | DOWN | 0.64 | 0.73 | 0.59 |
| 12-18 18:48 | +5 | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-18 18:48 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-18 18:48 | +20 | DOGE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-18 18:48 | +15 | DOGE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-18 18:48 | +10 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-18 18:48 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-18 18:47 | +5 | NEAR | DOWN | 0.63 | 0.70 | 0.38 |
| 12-18 18:47 | +10 stop | SOL | DOWN | 0.56 | 0.69 | 0.97 |
| 12-18 18:47 | +20 | SOL | DOWN | 0.56 | 0.82 | 2.31 |
| 12-18 18:47 | +15 | SOL | DOWN | 0.57 | 0.72 | 1.17 |
| 12-18 18:47 | +10 | SOL | DOWN | 0.57 | 0.69 | 0.87 |
| 12-18 18:47 | +5 | SOL | DOWN | 0.57 | 0.62 | 0.15 |
