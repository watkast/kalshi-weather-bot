# Range-Scalp Bot

*Updated Wed Dec 30 22:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107408 | 93711 | 13697 (283) | 7 | $-28800.74 | -4.3% |
| **+10¢** | 79397 | 63340 | 16057 (352) | 7 | $-27446.19 | -5.5% |
| **+15¢** | 66403 | 49141 | 17262 (443) | 7 | $-24599.55 | -5.9% |
| **+20¢** | 59094 | 40943 | 18151 (545) | 7 | $-22090.02 | -6.0% |
| **+10¢ (15¢ stop)** | 129195 | 128807 | 388 (233) | 1 | $-45704.75 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 22:52 | +10 stop | ETH | DOWN | 0.58 | 0.80 | 1.90 |
| 12-30 22:51 | +10 stop | ETH | DOWN | 0.55 | 0.66 | 0.76 |
| 12-30 22:51 | +10 stop | NEAR | DOWN | 0.61 | 0.73 | 0.90 |
| 12-30 22:49 | +10 stop | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-30 22:48 | +10 stop | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-30 22:48 | +10 stop | HYPE | DOWN | 0.67 | open |  |
| 12-30 22:48 | +10 stop | ZEC | UP | 0.67 | 0.79 | 0.93 |
| 12-30 22:48 | +20 | ZEC | UP | 0.67 | 0.89 | 1.98 |
| 12-30 22:48 | +15 | ZEC | UP | 0.67 | 0.89 | 1.98 |
| 12-30 22:48 | +10 | ZEC | UP | 0.67 | 0.79 | 0.93 |
| 12-30 22:48 | +5 | ZEC | UP | 0.67 | 0.74 | 0.41 |
| 12-30 22:48 | +10 stop | ETH | DOWN | 0.59 | 0.72 | 0.98 |
| 12-30 22:48 | +10 stop | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-30 22:48 | +10 stop | NEAR | UP | 0.55 | 0.39 | -1.95 |
| 12-30 22:48 | +10 | NEAR | UP | 0.54 | open |  |
| 12-30 22:48 | +5 | NEAR | UP | 0.59 | open |  |
| 12-30 22:47 | +10 stop | SOL | DOWN | 0.71 | 0.89 | 1.58 |
| 12-30 22:47 | +10 stop | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-30 22:47 | +20 | BTC | DOWN | 0.67 | 0.90 | 2.11 |
| 12-30 22:47 | +15 | BTC | DOWN | 0.67 | 0.86 | 1.65 |
| 12-30 22:47 | +10 | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-30 22:47 | +5 | BTC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-30 22:47 | +5 | NEAR | DOWN | 0.42 | 0.54 | 0.84 |
| 12-30 22:46 | +5 | ETH | UP | 0.64 | open |  |
| 12-30 22:46 | +5 | HYPE | UP | 0.61 | open |  |
| 12-30 22:46 | +10 stop | NEAR | UP | 0.47 | 0.59 | 0.85 |
| 12-30 22:46 | +20 | NEAR | UP | 0.47 | open |  |
| 12-30 22:46 | +15 | NEAR | UP | 0.47 | open |  |
| 12-30 22:46 | +10 | NEAR | UP | 0.47 | 0.59 | 0.85 |
| 12-30 22:46 | +5 | NEAR | UP | 0.47 | 0.54 | 0.34 |
| 12-30 22:46 | +5 | SOL | UP | 0.58 | open |  |
| 12-30 22:46 | +5 | XRP | UP | 0.57 | open |  |
| 12-30 22:46 | +10 stop | BNB | UP | 0.52 | 0.35 | -2.04 |
| 12-30 22:46 | +20 | BNB | UP | 0.52 | open |  |
| 12-30 22:46 | +15 | BNB | UP | 0.52 | open |  |
| 12-30 22:46 | +10 | BNB | UP | 0.52 | open |  |
| 12-30 22:46 | +5 | BNB | UP | 0.52 | open |  |
| 12-30 22:46 | +10 stop | DOGE | UP | 0.57 | 0.40 | -2.01 |
| 12-30 22:46 | +20 | DOGE | UP | 0.57 | open |  |
| 12-30 22:46 | +15 | DOGE | UP | 0.57 | open |  |
