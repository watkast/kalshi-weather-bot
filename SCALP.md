# Range-Scalp Bot

*Updated Thu Dec 17 23:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89058 | 77676 | 11382 (229) | 0 | $-23999.53 | -4.3% |
| **+10¢** | 66073 | 52761 | 13312 (285) | 0 | $-22579.15 | -5.4% |
| **+15¢** | 55312 | 40988 | 14324 (362) | 0 | $-20282.06 | -5.8% |
| **+20¢** | 49222 | 34162 | 15060 (443) | 0 | $-18234.10 | -5.9% |
| **+10¢ (15¢ stop)** | 107777 | 107473 | 304 (185) | 0 | $-39154.54 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 23:33 | +10 stop | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 23:33 | +10 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 23:33 | +5 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 23:33 | +10 stop | SOL | DOWN | 0.70 | 0.83 | 1.03 |
| 12-17 23:33 | +15 | SOL | DOWN | 0.70 | 0.89 | 1.66 |
| 12-17 23:33 | +10 | SOL | DOWN | 0.71 | 0.83 | 0.96 |
| 12-17 23:33 | +5 | SOL | DOWN | 0.71 | 0.79 | 0.54 |
| 12-17 23:33 | +10 stop | ZEC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-17 23:33 | +10 | ZEC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-17 23:33 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-17 23:33 | +5 | NEAR | DOWN | 0.68 | 0.73 | 0.22 |
| 12-17 23:33 | +10 stop | HYPE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-17 23:33 | +20 | HYPE | DOWN | 0.70 | 0.95 | 2.28 |
| 12-17 23:33 | +15 | HYPE | DOWN | 0.70 | 0.89 | 1.68 |
| 12-17 23:33 | +10 | HYPE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-17 23:33 | +5 | HYPE | DOWN | 0.70 | 0.76 | 0.32 |
| 12-17 23:31 | +5 | ZEC | DOWN | 0.66 | 0.75 | 0.60 |
| 12-17 23:31 | +10 stop | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-17 23:31 | +20 | XRP | DOWN | 0.64 | 0.86 | 1.95 |
| 12-17 23:31 | +15 | XRP | DOWN | 0.63 | 0.78 | 1.20 |
| 12-17 23:31 | +10 | XRP | DOWN | 0.63 | 0.76 | 1.00 |
| 12-17 23:31 | +5 | XRP | DOWN | 0.63 | 0.76 | 1.00 |
| 12-17 23:31 | +10 stop | DOGE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-17 23:31 | +20 | DOGE | DOWN | 0.71 | 0.94 | 2.05 |
| 12-17 23:31 | +15 | DOGE | DOWN | 0.71 | 0.88 | 1.47 |
| 12-17 23:31 | +10 | DOGE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-17 23:31 | +5 | DOGE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-17 23:31 | +10 stop | BNB | DOWN | 0.65 | 0.81 | 1.33 |
| 12-17 23:31 | +20 | BNB | DOWN | 0.65 | 0.85 | 1.75 |
| 12-17 23:31 | +15 | BNB | DOWN | 0.65 | 0.81 | 1.33 |
| 12-17 23:31 | +10 | BNB | DOWN | 0.65 | 0.81 | 1.33 |
| 12-17 23:31 | +5 | BNB | DOWN | 0.65 | 0.81 | 1.33 |
| 12-17 23:31 | +10 stop | NEAR | DOWN | 0.70 | 0.85 | 1.26 |
| 12-17 23:31 | +20 | NEAR | DOWN | 0.70 | 0.90 | 1.82 |
| 12-17 23:31 | +15 | NEAR | DOWN | 0.70 | 0.85 | 1.26 |
| 12-17 23:31 | +10 | NEAR | DOWN | 0.70 | 0.85 | 1.26 |
| 12-17 23:31 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
| 12-17 23:31 | +10 stop | ZEC | DOWN | 0.61 | 0.75 | 1.09 |
| 12-17 23:31 | +20 | ZEC | DOWN | 0.61 | 0.81 | 1.72 |
| 12-17 23:31 | +15 | ZEC | DOWN | 0.61 | 0.81 | 1.72 |
