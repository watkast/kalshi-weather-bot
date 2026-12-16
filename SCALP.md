# Range-Scalp Bot

*Updated Wed Dec 16 08:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87235 | 76076 | 11159 (219) | 3 | $-23634.04 | -4.3% |
| **+10¢** | 64756 | 51711 | 13045 (273) | 4 | $-22214.54 | -5.5% |
| **+15¢** | 54196 | 40150 | 14046 (347) | 6 | $-20066.73 | -5.9% |
| **+20¢** | 48234 | 33461 | 14773 (427) | 8 | $-18101.15 | -6.0% |
| **+10¢ (15¢ stop)** | 105678 | 105386 | 292 (177) | 2 | $-38629.80 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 08:47 | +10 stop | BNB | DOWN | 0.67 | open |  |
| 12-16 08:47 | +20 | BNB | DOWN | 0.67 | open |  |
| 12-16 08:47 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-16 08:47 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-16 08:47 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-16 08:47 | +10 stop | XRP | DOWN | 0.62 | open |  |
| 12-16 08:47 | +20 | XRP | DOWN | 0.62 | open |  |
| 12-16 08:47 | +15 | XRP | DOWN | 0.62 | open |  |
| 12-16 08:47 | +10 | XRP | DOWN | 0.62 | open |  |
| 12-16 08:47 | +5 | XRP | DOWN | 0.62 | open |  |
| 12-16 08:47 | +5 | BTC | DOWN | 0.70 | 0.79 | 0.63 |
| 12-16 08:46 | +10 stop | ZEC | DOWN | 0.68 | 0.53 | -1.84 |
| 12-16 08:46 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-16 08:46 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-16 08:46 | +10 | ZEC | DOWN | 0.68 | open |  |
| 12-16 08:46 | +5 | ZEC | DOWN | 0.68 | open |  |
| 12-16 08:46 | +10 stop | NEAR | UP | 0.49 | 0.61 | 0.85 |
| 12-16 08:46 | +20 | NEAR | UP | 0.49 | open |  |
| 12-16 08:46 | +15 | NEAR | UP | 0.49 | open |  |
| 12-16 08:46 | +10 | NEAR | UP | 0.49 | 0.61 | 0.85 |
| 12-16 08:46 | +5 | NEAR | UP | 0.49 | 0.61 | 0.85 |
| 12-16 08:46 | +10 stop | BTC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-16 08:46 | +20 | BTC | DOWN | 0.53 | 0.79 | 2.30 |
| 12-16 08:46 | +15 | BTC | DOWN | 0.53 | 0.69 | 1.27 |
| 12-16 08:46 | +10 | BTC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-16 08:46 | +5 | BTC | DOWN | 0.53 | 0.58 | 0.14 |
| 12-16 08:46 | +10 stop | HYPE | DOWN | 0.60 | 0.73 | 1.02 |
| 12-16 08:46 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-16 08:46 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-16 08:46 | +10 | HYPE | DOWN | 0.60 | 0.73 | 1.00 |
| 12-16 08:46 | +5 | HYPE | DOWN | 0.60 | 0.69 | 0.59 |
| 12-16 08:46 | +10 stop | DOGE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-16 08:46 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-16 08:46 | +15 | DOGE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-16 08:46 | +10 | DOGE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-16 08:46 | +5 | DOGE | DOWN | 0.58 | 0.66 | 0.46 |
| 12-16 08:46 | +10 stop | SOL | DOWN | 0.63 | 0.74 | 0.79 |
| 12-16 08:46 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-16 08:46 | +15 | SOL | DOWN | 0.63 | 0.80 | 1.41 |
| 12-16 08:46 | +10 | SOL | DOWN | 0.63 | 0.74 | 0.79 |
