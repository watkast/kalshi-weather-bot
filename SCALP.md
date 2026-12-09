# Range-Scalp Bot

*Updated Wed Dec 09 22:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83371 | 72697 | 10674 (200) | 3 | $-22739.52 | -4.3% |
| **+10¢** | 61911 | 49413 | 12498 (252) | 6 | $-21575.50 | -5.5% |
| **+15¢** | 51846 | 38394 | 13452 (316) | 7 | $-19518.09 | -6.0% |
| **+20¢** | 46158 | 32008 | 14150 (391) | 7 | $-17672.65 | -6.1% |
| **+10¢ (15¢ stop)** | 101225 | 100955 | 270 (162) | 2 | $-37480.75 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 22:09 | +5 | XRP | DOWN | 0.50 | 0.58 | 0.44 |
| 12-09 22:08 | +5 | XRP | DOWN | 0.56 | 0.61 | 0.15 |
| 12-09 22:08 | +10 stop | ZEC | DOWN | 0.69 | open |  |
| 12-09 22:08 | +5 | ZEC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-09 22:08 | +10 stop | DOGE | DOWN | 0.54 | 0.39 | -1.85 |
| 12-09 22:07 | +10 stop | BNB | UP | 0.68 | open |  |
| 12-09 22:07 | +20 | BNB | UP | 0.68 | open |  |
| 12-09 22:07 | +15 | BNB | UP | 0.68 | open |  |
| 12-09 22:07 | +10 | BNB | UP | 0.68 | open |  |
| 12-09 22:07 | +5 | BNB | UP | 0.68 | 0.74 | 0.30 |
| 12-09 22:07 | +10 stop | XRP | DOWN | 0.68 | 0.50 | -2.14 |
| 12-09 22:07 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-09 22:07 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-09 22:07 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-09 22:07 | +5 | XRP | DOWN | 0.67 | 0.74 | 0.40 |
| 12-09 22:06 | +5 | NEAR | DOWN | 0.61 | 0.69 | 0.48 |
| 12-09 22:06 | +10 stop | DOGE | DOWN | 0.62 | 0.46 | -1.95 |
| 12-09 22:06 | +10 | DOGE | DOWN | 0.62 | open |  |
| 12-09 22:06 | +5 | DOGE | DOWN | 0.62 | open |  |
| 12-09 22:06 | +10 stop | HYPE | UP | 0.65 | 0.82 | 1.43 |
| 12-09 22:06 | +10 | HYPE | UP | 0.65 | 0.82 | 1.43 |
| 12-09 22:06 | +5 | HYPE | UP | 0.65 | 0.74 | 0.60 |
| 12-09 22:04 | +5 | SOL | DOWN | 0.63 | open |  |
| 12-09 22:04 | +5 | ZEC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-09 22:04 | +5 | XRP | DOWN | 0.61 | 0.66 | 0.17 |
| 12-09 22:04 | +10 stop | ETH | UP | 0.60 | 0.79 | 1.61 |
| 12-09 22:03 | +5 | HYPE | UP | 0.56 | 0.63 | 0.35 |
| 12-09 22:03 | +5 | ZEC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-09 22:03 | +10 stop | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-09 22:03 | +20 | BTC | UP | 0.63 | 0.83 | 1.73 |
| 12-09 22:03 | +15 | BTC | UP | 0.63 | 0.83 | 1.73 |
| 12-09 22:03 | +10 | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-09 22:03 | +5 | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-09 22:03 | +5 | SOL | DOWN | 0.58 | 0.64 | 0.25 |
| 12-09 22:03 | +10 stop | NEAR | DOWN | 0.56 | 0.69 | 0.97 |
| 12-09 22:03 | +5 | NEAR | DOWN | 0.56 | 0.61 | 0.15 |
| 12-09 22:03 | +10 stop | ZEC | DOWN | 0.60 | 0.45 | -1.85 |
| 12-09 22:03 | +5 | XRP | DOWN | 0.52 | 0.58 | 0.24 |
| 12-09 22:02 | +10 stop | DOGE | DOWN | 0.53 | 0.64 | 0.75 |
| 12-09 22:02 | +20 | DOGE | DOWN | 0.53 | open |  |
