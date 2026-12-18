# Range-Scalp Bot

*Updated Fri Dec 18 21:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90545 | 78992 | 11553 (233) | 2 | $-24274.66 | -4.3% |
| **+10¢** | 67137 | 53620 | 13517 (290) | 0 | $-22855.70 | -5.4% |
| **+15¢** | 56214 | 41669 | 14545 (369) | 0 | $-20492.07 | -5.8% |
| **+20¢** | 50019 | 34731 | 15288 (452) | 0 | $-18348.89 | -5.8% |
| **+10¢ (15¢ stop)** | 109526 | 109219 | 307 (187) | 0 | $-39730.97 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 21:53 | +10 stop | SOL | UP | 0.52 | 0.66 | 1.06 |
| 12-18 21:53 | +10 | SOL | UP | 0.52 | 0.66 | 1.06 |
| 12-18 21:53 | +10 | ETH | UP | 0.58 | 0.86 | 2.53 |
| 12-18 21:53 | +5 | ETH | UP | 0.58 | 0.66 | 0.46 |
| 12-18 21:53 | +10 stop | ETH | UP | 0.64 | 0.86 | 1.94 |
| 12-18 21:52 | +5 | SOL | UP | 0.62 | 0.68 | 0.27 |
| 12-18 21:52 | +10 stop | ZEC | DOWN | 0.28 | 0.58 | 2.67 |
| 12-18 21:52 | +20 | ZEC | DOWN | 0.28 | 0.58 | 2.67 |
| 12-18 21:52 | +15 | ZEC | DOWN | 0.28 | 0.58 | 2.67 |
| 12-18 21:52 | +10 | ZEC | DOWN | 0.28 | 0.58 | 2.67 |
| 12-18 21:52 | +5 | ZEC | DOWN | 0.28 | 0.58 | 2.67 |
| 12-18 21:52 | +10 stop | BTC | DOWN | 0.51 | 0.63 | 0.85 |
| 12-18 21:51 | +10 stop | SOL | DOWN | 0.52 | 0.33 | -2.24 |
| 12-18 21:51 | +5 | SOL | DOWN | 0.52 | 0.57 | 0.14 |
| 12-18 21:51 | +10 stop | BNB | DOWN | 0.60 | 0.42 | -2.15 |
| 12-18 21:51 | +5 | BNB | DOWN | 0.60 | open |  |
| 12-18 21:50 | +10 stop | NEAR | UP | 0.67 | 0.84 | 1.45 |
| 12-18 21:49 | +10 stop | XRP | DOWN | 0.56 | 0.40 | -1.95 |
| 12-18 21:48 | +5 | DOGE | DOWN | 0.58 | open |  |
| 12-18 21:48 | +10 stop | BNB | DOWN | 0.60 | 0.70 | 0.68 |
| 12-18 21:48 | +5 | BNB | DOWN | 0.65 | 0.70 | 0.19 |
| 12-18 21:48 | +10 stop | DOGE | DOWN | 0.54 | 0.39 | -1.85 |
| 12-18 21:48 | +5 | DOGE | DOWN | 0.51 | 0.57 | 0.24 |
| 12-18 21:48 | +10 stop | HYPE | UP | 0.67 | 0.77 | 0.71 |
| 12-18 21:48 | +20 | HYPE | UP | 0.67 | 0.87 | 1.76 |
| 12-18 21:48 | +15 | HYPE | UP | 0.67 | 0.82 | 1.23 |
| 12-18 21:48 | +10 | HYPE | UP | 0.67 | 0.77 | 0.71 |
| 12-18 21:48 | +5 | HYPE | UP | 0.67 | 0.72 | 0.19 |
| 12-18 21:47 | +10 stop | ETH | DOWN | 0.64 | 0.76 | 0.90 |
| 12-18 21:47 | +10 stop | SOL | DOWN | 0.62 | 0.73 | 0.79 |
| 12-18 21:47 | +10 stop | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-18 21:47 | +5 | SOL | DOWN | 0.64 | 0.73 | 0.59 |
| 12-18 21:46 | +10 stop | DOGE | UP | 0.56 | 0.41 | -1.85 |
| 12-18 21:46 | +20 | DOGE | UP | 0.56 | 0.79 | 2.00 |
| 12-18 21:46 | +15 | DOGE | UP | 0.56 | 0.73 | 1.38 |
| 12-18 21:46 | +10 | DOGE | UP | 0.56 | 0.70 | 1.07 |
| 12-18 21:46 | +5 | DOGE | UP | 0.56 | 0.62 | 0.25 |
| 12-18 21:46 | +10 stop | BNB | UP | 0.57 | 0.40 | -2.10 |
| 12-18 21:46 | +20 | BNB | UP | 0.57 | 0.82 | 2.16 |
| 12-18 21:46 | +15 | BNB | UP | 0.57 | 0.82 | 2.16 |
