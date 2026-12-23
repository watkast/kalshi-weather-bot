# Range-Scalp Bot

*Updated Wed Dec 23 22:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97888 | 85389 | 12499 (251) | 0 | $-26394.80 | -4.3% |
| **+10¢** | 72452 | 57824 | 14628 (307) | 0 | $-25041.65 | -5.5% |
| **+15¢** | 60657 | 44927 | 15730 (391) | 0 | $-22401.65 | -5.9% |
| **+20¢** | 53941 | 37398 | 16543 (483) | 0 | $-20174.42 | -6.0% |
| **+10¢ (15¢ stop)** | 118082 | 117740 | 342 (203) | 0 | $-42486.62 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 22:48 | +10 stop | DOGE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-23 22:48 | +10 | DOGE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-23 22:48 | +5 | DOGE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-23 22:48 | +10 stop | ETH | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 22:48 | +10 stop | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 12-23 22:48 | +10 | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 12-23 22:48 | +5 | NEAR | DOWN | 0.67 | 0.75 | 0.50 |
| 12-23 22:48 | +5 | BNB | DOWN | 0.68 | 0.76 | 0.51 |
| 12-23 22:48 | +10 stop | ZEC | DOWN | 0.70 | 0.84 | 1.15 |
| 12-23 22:48 | +20 | ZEC | DOWN | 0.70 | 0.92 | 1.98 |
| 12-23 22:48 | +15 | ZEC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-23 22:48 | +10 | ZEC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-23 22:48 | +5 | ZEC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-23 22:47 | +10 stop | ETH | UP | 0.52 | 0.35 | -2.04 |
| 12-23 22:46 | +5 | BNB | DOWN | 0.51 | 0.61 | 0.65 |
| 12-23 22:46 | +10 stop | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-23 22:46 | +20 | HYPE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-23 22:46 | +15 | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-23 22:46 | +10 | HYPE | DOWN | 0.66 | 0.83 | 1.44 |
| 12-23 22:46 | +5 | HYPE | DOWN | 0.66 | 0.74 | 0.50 |
| 12-23 22:46 | +10 stop | DOGE | DOWN | 0.50 | 0.61 | 0.75 |
| 12-23 22:46 | +20 | DOGE | DOWN | 0.50 | 0.75 | 2.18 |
| 12-23 22:46 | +15 | DOGE | DOWN | 0.50 | 0.75 | 2.18 |
| 12-23 22:46 | +10 | DOGE | DOWN | 0.50 | 0.61 | 0.75 |
| 12-23 22:46 | +5 | DOGE | DOWN | 0.50 | 0.61 | 0.75 |
| 12-23 22:46 | +10 stop | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-23 22:46 | +20 | SOL | DOWN | 0.56 | 0.76 | 1.69 |
| 12-23 22:46 | +15 | SOL | DOWN | 0.56 | 0.71 | 1.17 |
| 12-23 22:46 | +10 | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-23 22:46 | +5 | SOL | DOWN | 0.56 | 0.63 | 0.35 |
| 12-23 22:46 | +10 stop | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-23 22:46 | +20 | XRP | DOWN | 0.61 | 0.81 | 1.72 |
| 12-23 22:46 | +15 | XRP | DOWN | 0.61 | 0.81 | 1.72 |
| 12-23 22:46 | +10 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-23 22:46 | +5 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-23 22:46 | +10 stop | NEAR | DOWN | 0.57 | 0.75 | 1.48 |
| 12-23 22:46 | +20 | NEAR | DOWN | 0.57 | 0.78 | 1.79 |
| 12-23 22:46 | +15 | NEAR | DOWN | 0.57 | 0.75 | 1.48 |
| 12-23 22:46 | +10 | NEAR | DOWN | 0.57 | 0.75 | 1.48 |
| 12-23 22:46 | +5 | NEAR | DOWN | 0.57 | 0.62 | 0.15 |
