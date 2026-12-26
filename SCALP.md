# Range-Scalp Bot

*Updated Sat Dec 26 12:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101633 | 88700 | 12933 (268) | 3 | $-27004.20 | -4.2% |
| **+10¢** | 75144 | 59985 | 15159 (327) | 5 | $-25759.84 | -5.5% |
| **+15¢** | 62845 | 46555 | 16290 (410) | 7 | $-23032.57 | -5.8% |
| **+20¢** | 55906 | 38756 | 17150 (509) | 7 | $-20776.19 | -5.9% |
| **+10¢ (15¢ stop)** | 122329 | 121963 | 366 (219) | 1 | $-43564.91 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 12:25 | +10 stop | ETH | DOWN | 0.55 | 0.65 | 0.66 |
| 12-26 12:25 | +15 | ETH | DOWN | 0.55 | open |  |
| 12-26 12:25 | +10 | ETH | DOWN | 0.56 | open |  |
| 12-26 12:25 | +5 | ETH | DOWN | 0.57 | 0.65 | 0.46 |
| 12-26 12:24 | +5 | NEAR | DOWN | 0.63 | 0.83 | 1.73 |
| 12-26 12:24 | +10 stop | SOL | DOWN | 0.62 | 0.42 | -2.35 |
| 12-26 12:24 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-26 12:24 | +10 | SOL | DOWN | 0.62 | 0.74 | 0.89 |
| 12-26 12:24 | +5 | SOL | DOWN | 0.62 | 0.74 | 0.89 |
| 12-26 12:24 | +10 stop | NEAR | DOWN | 0.57 | 0.83 | 2.32 |
| 12-26 12:24 | +15 | NEAR | DOWN | 0.57 | 0.83 | 2.32 |
| 12-26 12:24 | +10 | NEAR | DOWN | 0.57 | 0.83 | 2.32 |
| 12-26 12:24 | +5 | NEAR | DOWN | 0.57 | 0.66 | 0.56 |
| 12-26 12:23 | +10 stop | HYPE | UP | 0.54 | 0.65 | 0.76 |
| 12-26 12:23 | +5 | BTC | UP | 0.65 | 0.70 | 0.19 |
| 12-26 12:22 | +10 stop | BNB | UP | 0.66 | 0.79 | 1.02 |
| 12-26 12:21 | +5 | HYPE | DOWN | 0.64 | open |  |
| 12-26 12:21 | +10 stop | ZEC | UP | 0.67 | 0.80 | 1.02 |
| 12-26 12:21 | +10 | ZEC | UP | 0.67 | 0.80 | 1.02 |
| 12-26 12:21 | +10 stop | HYPE | DOWN | 0.65 | 0.47 | -2.14 |
| 12-26 12:21 | +10 stop | NEAR | DOWN | 0.59 | 0.70 | 0.78 |
| 12-26 12:21 | +15 | NEAR | DOWN | 0.59 | 0.74 | 1.19 |
| 12-26 12:21 | +10 | NEAR | DOWN | 0.59 | 0.70 | 0.78 |
| 12-26 12:21 | +5 | NEAR | DOWN | 0.59 | 0.70 | 0.78 |
| 12-26 12:20 | +10 stop | BNB | UP | 0.62 | 0.75 | 0.99 |
| 12-26 12:20 | +10 stop | BTC | UP | 0.56 | 0.70 | 1.07 |
| 12-26 12:20 | +5 | BTC | UP | 0.56 | 0.65 | 0.56 |
| 12-26 12:20 | +5 | HYPE | DOWN | 0.56 | 0.65 | 0.56 |
| 12-26 12:20 | +5 | HYPE | DOWN | 0.58 | 0.64 | 0.25 |
| 12-26 12:19 | +5 | BNB | DOWN | 0.57 | open |  |
| 12-26 12:19 | +5 | BTC | DOWN | 0.55 | 0.60 | 0.15 |
| 12-26 12:19 | +10 stop | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-26 12:19 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-26 12:19 | +10 | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-26 12:19 | +5 | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-26 12:19 | +5 | BNB | DOWN | 0.55 | 0.65 | 0.66 |
| 12-26 12:19 | +5 | BTC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-26 12:19 | +10 stop | ZEC | DOWN | 0.50 | 0.64 | 1.05 |
| 12-26 12:19 | +10 | ZEC | DOWN | 0.49 | 0.64 | 1.15 |
| 12-26 12:18 | +10 stop | BTC | DOWN | 0.69 | 0.52 | -2.03 |
