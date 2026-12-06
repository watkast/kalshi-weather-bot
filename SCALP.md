# Range-Scalp Bot

*Updated Sun Dec 06 22:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80991 | 70641 | 10350 (187) | 0 | $-21968.45 | -4.3% |
| **+10¢** | 60212 | 48094 | 12118 (233) | 0 | $-20826.49 | -5.5% |
| **+15¢** | 50449 | 37407 | 13042 (295) | 0 | $-18750.19 | -5.9% |
| **+20¢** | 44901 | 31181 | 13720 (369) | 0 | $-16946.96 | -6.0% |
| **+10¢ (15¢ stop)** | 98357 | 98108 | 249 (149) | 0 | $-36279.97 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 22:35 | +10 stop | ZEC | DOWN | 0.68 | 0.82 | 1.13 |
| 12-06 22:34 | +10 stop | SOL | DOWN | 0.70 | 0.54 | -1.92 |
| 12-06 22:34 | +5 | SOL | DOWN | 0.67 | 0.85 | 1.55 |
| 12-06 22:34 | +10 stop | XRP | DOWN | 0.57 | 0.77 | 1.69 |
| 12-06 22:34 | +10 stop | BTC | DOWN | 0.70 | 0.88 | 1.57 |
| 12-06 22:34 | +10 stop | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-06 22:34 | +5 | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-06 22:33 | +10 stop | ZEC | UP | 0.62 | 0.40 | -2.54 |
| 12-06 22:33 | +10 stop | BNB | DOWN | 0.66 | 0.91 | 2.29 |
| 12-06 22:33 | +20 | BNB | DOWN | 0.66 | 0.91 | 2.29 |
| 12-06 22:33 | +15 | BNB | DOWN | 0.67 | 0.91 | 2.19 |
| 12-06 22:33 | +10 | BNB | DOWN | 0.66 | 0.91 | 2.29 |
| 12-06 22:33 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-06 22:33 | +10 stop | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-06 22:33 | +10 | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-06 22:32 | +5 | HYPE | DOWN | 0.66 | 0.73 | 0.40 |
| 12-06 22:32 | +10 stop | SOL | DOWN | 0.52 | 0.37 | -1.85 |
| 12-06 22:32 | +20 | SOL | DOWN | 0.52 | 0.85 | 3.03 |
| 12-06 22:32 | +15 | SOL | DOWN | 0.53 | 0.71 | 1.48 |
| 12-06 22:32 | +10 | SOL | DOWN | 0.52 | 0.71 | 1.57 |
| 12-06 22:32 | +5 | SOL | DOWN | 0.52 | 0.58 | 0.24 |
| 12-06 22:32 | +10 stop | XRP | DOWN | 0.69 | 0.44 | -2.83 |
| 12-06 22:32 | +20 | XRP | DOWN | 0.70 | 0.91 | 1.85 |
| 12-06 22:32 | +15 | XRP | DOWN | 0.70 | 0.91 | 1.85 |
| 12-06 22:32 | +10 | XRP | DOWN | 0.70 | 0.84 | 1.15 |
| 12-06 22:32 | +5 | XRP | DOWN | 0.70 | 0.77 | 0.42 |
| 12-06 22:32 | +10 stop | BTC | DOWN | 0.66 | 0.44 | -2.54 |
| 12-06 22:32 | +10 | BTC | DOWN | 0.65 | 0.88 | 2.06 |
| 12-06 22:31 | +10 stop | NEAR | DOWN | 0.65 | 0.50 | -1.84 |
| 12-06 22:31 | +20 | NEAR | DOWN | 0.65 | 0.87 | 1.96 |
| 12-06 22:31 | +15 | NEAR | DOWN | 0.65 | 0.87 | 1.96 |
| 12-06 22:31 | +10 | NEAR | DOWN | 0.65 | 0.87 | 1.96 |
| 12-06 22:31 | +5 | NEAR | DOWN | 0.65 | 0.87 | 1.96 |
| 12-06 22:31 | +5 | BTC | DOWN | 0.67 | 0.74 | 0.40 |
| 12-06 22:31 | +10 stop | ZEC | DOWN | 0.60 | 0.41 | -2.24 |
| 12-06 22:31 | +20 | ZEC | DOWN | 0.61 | 0.82 | 1.82 |
| 12-06 22:31 | +15 | ZEC | DOWN | 0.63 | 0.82 | 1.62 |
| 12-06 22:31 | +10 | ZEC | DOWN | 0.63 | 0.82 | 1.62 |
| 12-06 22:31 | +5 | ZEC | DOWN | 0.63 | 0.68 | 0.19 |
| 12-06 22:31 | +10 stop | DOGE | DOWN | 0.69 | 0.50 | -2.23 |
