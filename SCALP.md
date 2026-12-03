# Range-Scalp Bot

*Updated Thu Dec 03 23:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78145 | 68149 | 9996 (176) | 2 | $-21275.57 | -4.3% |
| **+10¢** | 58133 | 46443 | 11690 (223) | 2 | $-20033.26 | -5.5% |
| **+15¢** | 48696 | 36107 | 12589 (284) | 3 | $-18043.55 | -5.9% |
| **+20¢** | 43335 | 30087 | 13248 (355) | 3 | $-16366.72 | -6.0% |
| **+10¢ (15¢ stop)** | 95146 | 94913 | 233 (138) | 2 | $-35422.31 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 23:05 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-03 23:03 | +10 stop | NEAR | DOWN | 0.62 | open |  |
| 12-03 23:02 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 12-03 23:02 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-03 23:02 | +15 | HYPE | DOWN | 0.66 | open |  |
| 12-03 23:02 | +10 | HYPE | DOWN | 0.66 | open |  |
| 12-03 23:02 | +5 | HYPE | DOWN | 0.66 | 0.74 | 0.50 |
| 12-03 23:02 | +10 stop | NEAR | UP | 0.52 | 0.36 | -1.95 |
| 12-03 23:02 | +10 stop | ZEC | DOWN | 0.59 | 0.73 | 1.09 |
| 12-03 23:02 | +20 | ZEC | DOWN | 0.55 | 0.79 | 2.10 |
| 12-03 23:02 | +15 | ZEC | DOWN | 0.55 | 0.73 | 1.48 |
| 12-03 23:02 | +10 | ZEC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-03 23:02 | +5 | ZEC | DOWN | 0.56 | 0.62 | 0.25 |
| 12-03 23:01 | +10 stop | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-03 23:01 | +10 stop | BTC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-03 23:01 | +20 | BTC | DOWN | 0.58 | 0.78 | 1.69 |
| 12-03 23:01 | +15 | BTC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-03 23:01 | +10 | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-03 23:01 | +5 | BTC | DOWN | 0.59 | 0.64 | 0.16 |
| 12-03 23:00 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-03 23:00 | +20 | ETH | DOWN | 0.66 | open |  |
| 12-03 23:00 | +15 | ETH | DOWN | 0.66 | open |  |
| 12-03 23:00 | +10 | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-03 23:00 | +5 | ETH | DOWN | 0.66 | 0.73 | 0.40 |
| 12-03 23:00 | +10 stop | NEAR | DOWN | 0.61 | 0.45 | -1.95 |
| 12-03 23:00 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-03 23:00 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-03 23:00 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-03 23:00 | +5 | NEAR | DOWN | 0.62 | open |  |
| 12-03 22:49 | +10 stop | DOGE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-03 22:49 | +5 | BNB | DOWN | 0.69 | 0.76 | 0.42 |
| 12-03 22:48 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-03 22:48 | +5 | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-03 22:48 | +5 | BNB | DOWN | 0.57 | 0.63 | 0.25 |
| 12-03 22:47 | +10 stop | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-03 22:47 | +20 | XRP | DOWN | 0.64 | 0.87 | 2.05 |
| 12-03 22:47 | +15 | XRP | DOWN | 0.64 | 0.87 | 2.05 |
| 12-03 22:47 | +10 | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-03 22:47 | +5 | XRP | DOWN | 0.63 | 0.71 | 0.48 |
| 12-03 22:47 | +10 stop | HYPE | DOWN | 0.61 | 0.73 | 0.89 |
