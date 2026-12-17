# Range-Scalp Bot

*Updated Thu Dec 17 01:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87867 | 76614 | 11253 (224) | 6 | $-23849.68 | -4.3% |
| **+10¢** | 65215 | 52067 | 13148 (279) | 8 | $-22382.34 | -5.5% |
| **+15¢** | 54587 | 40434 | 14153 (353) | 8 | $-20191.13 | -5.9% |
| **+20¢** | 48579 | 33691 | 14888 (433) | 8 | $-18251.31 | -6.0% |
| **+10¢ (15¢ stop)** | 106396 | 106096 | 300 (182) | 6 | $-38791.07 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 01:21 | +5 | ETH | DOWN | 0.62 | open |  |
| 12-17 01:21 | +10 stop | DOGE | DOWN | 0.67 | open |  |
| 12-17 01:20 | +5 | BTC | DOWN | 0.66 | open |  |
| 12-17 01:19 | +10 stop | ETH | DOWN | 0.62 | open |  |
| 12-17 01:19 | +10 stop | HYPE | DOWN | 0.62 | 0.47 | -1.85 |
| 12-17 01:19 | +15 | HYPE | DOWN | 0.62 | open |  |
| 12-17 01:19 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-17 01:19 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-17 01:19 | +10 stop | BTC | DOWN | 0.63 | open |  |
| 12-17 01:19 | +10 stop | ZEC | UP | 0.54 | open |  |
| 12-17 01:18 | +5 | XRP | DOWN | 0.70 | 0.77 | 0.42 |
| 12-17 01:18 | +10 stop | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-17 01:18 | +10 stop | NEAR | UP | 0.54 | open |  |
| 12-17 01:18 | +10 stop | DOGE | UP | 0.58 | 0.42 | -1.96 |
| 12-17 01:17 | +10 stop | ETH | UP | 0.68 | 0.49 | -2.24 |
| 12-17 01:17 | +10 stop | XRP | DOWN | 0.59 | 0.73 | 1.09 |
| 12-17 01:17 | +20 | XRP | DOWN | 0.59 | 0.79 | 1.71 |
| 12-17 01:17 | +15 | XRP | DOWN | 0.59 | 0.77 | 1.50 |
| 12-17 01:17 | +10 | XRP | DOWN | 0.59 | 0.73 | 1.09 |
| 12-17 01:17 | +5 | XRP | DOWN | 0.59 | 0.66 | 0.37 |
| 12-17 01:17 | +10 stop | HYPE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-17 01:17 | +20 | HYPE | DOWN | 0.55 | open |  |
| 12-17 01:17 | +15 | HYPE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-17 01:17 | +10 | HYPE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-17 01:17 | +5 | HYPE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-17 01:16 | +10 stop | NEAR | DOWN | 0.60 | 0.43 | -2.03 |
| 12-17 01:16 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-17 01:16 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-17 01:16 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-17 01:16 | +5 | NEAR | DOWN | 0.59 | open |  |
| 12-17 01:16 | +10 stop | BNB | DOWN | 0.70 | 0.51 | -2.22 |
| 12-17 01:16 | +20 | BNB | DOWN | 0.70 | open |  |
| 12-17 01:16 | +15 | BNB | DOWN | 0.70 | open |  |
| 12-17 01:16 | +10 | BNB | DOWN | 0.69 | open |  |
| 12-17 01:16 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.22 |
| 12-17 01:16 | +10 stop | SOL | DOWN | 0.70 | open |  |
| 12-17 01:16 | +20 | SOL | DOWN | 0.70 | open |  |
| 12-17 01:16 | +15 | SOL | DOWN | 0.70 | open |  |
| 12-17 01:16 | +10 | SOL | DOWN | 0.70 | open |  |
| 12-17 01:16 | +5 | SOL | DOWN | 0.70 | 0.76 | 0.32 |
