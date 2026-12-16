# Range-Scalp Bot

*Updated Wed Dec 16 17:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87418 | 76230 | 11188 (224) | 5 | $-23655.56 | -4.3% |
| **+10¢** | 64889 | 51812 | 13077 (278) | 6 | $-22237.13 | -5.5% |
| **+15¢** | 54310 | 40231 | 14079 (352) | 6 | $-20076.78 | -5.9% |
| **+20¢** | 48339 | 33528 | 14811 (432) | 8 | $-18130.66 | -6.0% |
| **+10¢ (15¢ stop)** | 105890 | 105590 | 300 (182) | 2 | $-38703.62 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 17:25 | +10 stop | ETH | DOWN | 0.58 | open |  |
| 12-16 17:25 | +5 | ETH | DOWN | 0.60 | open |  |
| 12-16 17:25 | +10 stop | NEAR | UP | 0.61 | 0.45 | -1.93 |
| 12-16 17:25 | +20 | NEAR | UP | 0.60 | open |  |
| 12-16 17:25 | +15 | NEAR | UP | 0.61 | open |  |
| 12-16 17:25 | +10 | NEAR | UP | 0.61 | open |  |
| 12-16 17:25 | +5 | NEAR | UP | 0.62 | open |  |
| 12-16 17:24 | +10 stop | BNB | UP | 0.69 | 0.49 | -2.33 |
| 12-16 17:24 | +5 | SOL | DOWN | 0.59 | 0.68 | 0.62 |
| 12-16 17:23 | +10 stop | BTC | UP | 0.58 | open |  |
| 12-16 17:23 | +10 stop | DOGE | DOWN | 0.62 | 0.86 | 2.14 |
| 12-16 17:23 | +10 stop | HYPE | UP | 0.51 | 0.63 | 0.85 |
| 12-16 17:23 | +5 | HYPE | UP | 0.50 | 0.58 | 0.44 |
| 12-16 17:22 | +10 | SOL | DOWN | 0.62 | 0.80 | 1.51 |
| 12-16 17:22 | +5 | SOL | DOWN | 0.62 | 0.71 | 0.58 |
| 12-16 17:21 | +10 stop | BNB | DOWN | 0.51 | 0.61 | 0.65 |
| 12-16 17:21 | +5 | ZEC | DOWN | 0.66 | 0.74 | 0.50 |
| 12-16 17:21 | +5 | NEAR | DOWN | 0.48 | 0.55 | 0.34 |
| 12-16 17:20 | +10 stop | BTC | UP | 0.64 | 0.49 | -1.85 |
| 12-16 17:20 | +10 stop | HYPE | UP | 0.59 | 0.76 | 1.40 |
| 12-16 17:20 | +5 | HYPE | UP | 0.62 | 0.76 | 1.09 |
| 12-16 17:20 | +10 stop | XRP | UP | 0.59 | 0.70 | 0.78 |
| 12-16 17:20 | +10 stop | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-16 17:20 | +10 | ZEC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-16 17:20 | +5 | ZEC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-16 17:20 | +5 | SOL | DOWN | 0.60 | 0.66 | 0.27 |
| 12-16 17:20 | +10 stop | ETH | DOWN | 0.54 | 0.66 | 0.86 |
| 12-16 17:20 | +10 | ETH | DOWN | 0.57 | open |  |
| 12-16 17:20 | +5 | ETH | DOWN | 0.57 | 0.66 | 0.56 |
| 12-16 17:19 | +10 stop | DOGE | DOWN | 0.65 | 0.49 | -1.94 |
| 12-16 17:18 | +10 stop | NEAR | UP | 0.49 | 0.67 | 1.46 |
| 12-16 17:18 | +20 | NEAR | UP | 0.48 | 0.83 | 3.22 |
| 12-16 17:18 | +15 | NEAR | UP | 0.48 | 0.67 | 1.56 |
| 12-16 17:18 | +10 | NEAR | UP | 0.49 | 0.67 | 1.46 |
| 12-16 17:18 | +5 | NEAR | UP | 0.48 | 0.55 | 0.34 |
| 12-16 17:18 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-16 17:17 | +10 stop | BNB | DOWN | 0.65 | 0.50 | -1.84 |
| 12-16 17:17 | +5 | SOL | DOWN | 0.59 | 0.68 | 0.57 |
| 12-16 17:17 | +5 | ZEC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-16 17:16 | +10 stop | BNB | DOWN | 0.69 | 0.54 | -1.83 |
