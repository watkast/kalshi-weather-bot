# Range-Scalp Bot

*Updated Sun Dec 06 22:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81002 | 70652 | 10350 (187) | 1 | $-21960.77 | -4.3% |
| **+10¢** | 60221 | 48103 | 12118 (233) | 1 | $-20817.18 | -5.5% |
| **+15¢** | 50457 | 37415 | 13042 (295) | 1 | $-18736.59 | -5.9% |
| **+20¢** | 44909 | 31189 | 13720 (369) | 1 | $-16931.71 | -6.0% |
| **+10¢ (15¢ stop)** | 98370 | 98121 | 249 (149) | 0 | $-36275.40 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 22:55 | +10 stop | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-06 22:55 | +5 | HYPE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-06 22:53 | +20 | HYPE | DOWN | 0.67 | 0.91 | 2.17 |
| 12-06 22:53 | +15 | HYPE | DOWN | 0.67 | 0.84 | 1.44 |
| 12-06 22:53 | +10 | HYPE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-06 22:53 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-06 22:53 | +10 stop | HYPE | DOWN | 0.71 | 0.52 | -2.23 |
| 12-06 22:48 | +10 stop | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 12-06 22:48 | +10 | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 12-06 22:48 | +5 | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 12-06 22:48 | +5 | XRP | DOWN | 0.67 | 0.75 | 0.51 |
| 12-06 22:48 | +10 stop | XRP | DOWN | 0.67 | 0.84 | 1.44 |
| 12-06 22:48 | +10 stop | BTC | DOWN | 0.60 | 0.71 | 0.78 |
| 12-06 22:48 | +20 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-06 22:48 | +15 | BTC | DOWN | 0.60 | 0.79 | 1.61 |
| 12-06 22:48 | +10 | BTC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-06 22:48 | +5 | BTC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-06 22:48 | +10 stop | ETH | DOWN | 0.58 | 0.68 | 0.66 |
| 12-06 22:47 | +10 stop | ETH | UP | 0.64 | 0.49 | -1.85 |
| 12-06 22:47 | +20 | ETH | UP | 0.64 | open |  |
| 12-06 22:47 | +15 | ETH | UP | 0.63 | open |  |
| 12-06 22:47 | +10 | ETH | UP | 0.63 | open |  |
| 12-06 22:47 | +5 | ETH | UP | 0.63 | open |  |
| 12-06 22:47 | +10 stop | ZEC | DOWN | 0.62 | 0.79 | 1.41 |
| 12-06 22:47 | +20 | ZEC | DOWN | 0.62 | 0.82 | 1.72 |
| 12-06 22:47 | +15 | ZEC | DOWN | 0.62 | 0.79 | 1.41 |
| 12-06 22:47 | +10 | ZEC | DOWN | 0.62 | 0.79 | 1.41 |
| 12-06 22:47 | +5 | ZEC | DOWN | 0.62 | 0.79 | 1.41 |
| 12-06 22:46 | +10 stop | BNB | DOWN | 0.56 | 0.70 | 1.07 |
| 12-06 22:46 | +20 | BNB | DOWN | 0.56 | 0.76 | 1.69 |
| 12-06 22:46 | +15 | BNB | DOWN | 0.56 | 0.76 | 1.69 |
| 12-06 22:46 | +10 | BNB | DOWN | 0.56 | 0.70 | 1.07 |
| 12-06 22:46 | +5 | BNB | DOWN | 0.56 | 0.70 | 1.07 |
| 12-06 22:46 | +10 stop | XRP | DOWN | 0.53 | 0.37 | -1.95 |
| 12-06 22:46 | +20 | XRP | DOWN | 0.53 | 0.75 | 1.88 |
| 12-06 22:46 | +15 | XRP | DOWN | 0.53 | 0.75 | 1.88 |
| 12-06 22:46 | +10 | XRP | DOWN | 0.53 | 0.65 | 0.86 |
| 12-06 22:46 | +5 | XRP | DOWN | 0.53 | 0.61 | 0.45 |
| 12-06 22:46 | +10 stop | NEAR | DOWN | 0.54 | 0.76 | 1.89 |
| 12-06 22:46 | +20 | NEAR | DOWN | 0.54 | 0.76 | 1.89 |
