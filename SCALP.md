# Range-Scalp Bot

*Updated Thu Dec 03 22:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78116 | 68124 | 9992 (176) | 3 | $-21265.09 | -4.3% |
| **+10¢** | 58112 | 46426 | 11686 (223) | 7 | $-20028.21 | -5.5% |
| **+15¢** | 48675 | 36090 | 12585 (284) | 7 | $-18046.37 | -5.9% |
| **+20¢** | 43314 | 30070 | 13244 (355) | 7 | $-16377.18 | -6.0% |
| **+10¢ (15¢ stop)** | 95112 | 94879 | 233 (138) | 6 | $-35414.81 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 22:33 | +5 | DOGE | DOWN | 0.66 | open |  |
| 12-03 22:33 | +10 stop | HYPE | UP | 0.63 | open |  |
| 12-03 22:33 | +20 | HYPE | UP | 0.63 | open |  |
| 12-03 22:33 | +15 | HYPE | UP | 0.65 | open |  |
| 12-03 22:33 | +10 | HYPE | UP | 0.64 | open |  |
| 12-03 22:33 | +5 | HYPE | UP | 0.65 | 0.72 | 0.43 |
| 12-03 22:32 | +10 stop | ZEC | DOWN | 0.71 | open |  |
| 12-03 22:32 | +10 | ZEC | DOWN | 0.71 | open |  |
| 12-03 22:32 | +5 | ZEC | DOWN | 0.71 | 0.80 | 0.63 |
| 12-03 22:32 | +10 stop | SOL | DOWN | 0.61 | open |  |
| 12-03 22:31 | +10 stop | DOGE | DOWN | 0.58 | open |  |
| 12-03 22:31 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-03 22:31 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-03 22:31 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-03 22:31 | +5 | DOGE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-03 22:31 | +10 stop | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-03 22:31 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-03 22:31 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-03 22:31 | +10 | BTC | DOWN | 0.70 | open |  |
| 12-03 22:31 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-03 22:31 | +10 stop | NEAR | UP | 0.65 | 0.77 | 0.91 |
| 12-03 22:31 | +20 | NEAR | UP | 0.65 | open |  |
| 12-03 22:31 | +15 | NEAR | UP | 0.65 | open |  |
| 12-03 22:31 | +10 | NEAR | UP | 0.65 | 0.77 | 0.91 |
| 12-03 22:31 | +5 | NEAR | UP | 0.65 | 0.70 | 0.19 |
| 12-03 22:31 | +10 stop | ETH | DOWN | 0.66 | open |  |
| 12-03 22:31 | +20 | ETH | DOWN | 0.66 | open |  |
| 12-03 22:31 | +15 | ETH | DOWN | 0.66 | open |  |
| 12-03 22:31 | +10 | ETH | DOWN | 0.66 | open |  |
| 12-03 22:31 | +5 | ETH | DOWN | 0.66 | 0.72 | 0.29 |
| 12-03 22:31 | +10 stop | XRP | DOWN | 0.66 | open |  |
| 12-03 22:31 | +20 | XRP | DOWN | 0.66 | open |  |
| 12-03 22:31 | +15 | XRP | DOWN | 0.66 | open |  |
| 12-03 22:31 | +10 | XRP | DOWN | 0.66 | open |  |
| 12-03 22:31 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-03 22:31 | +10 stop | ZEC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-03 22:31 | +20 | ZEC | DOWN | 0.53 | 0.73 | 1.68 |
| 12-03 22:31 | +15 | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-03 22:31 | +10 | ZEC | DOWN | 0.57 | 0.70 | 0.97 |
| 12-03 22:31 | +5 | ZEC | DOWN | 0.57 | 0.64 | 0.30 |
