# Range-Scalp Bot

*Updated Mon Dec 21 06:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94449 | 82392 | 12057 (246) | 5 | $-25318.30 | -4.3% |
| **+10¢** | 69980 | 55871 | 14109 (303) | 6 | $-23970.67 | -5.5% |
| **+15¢** | 58556 | 43381 | 15175 (385) | 7 | $-21478.33 | -5.8% |
| **+20¢** | 52089 | 36133 | 15956 (470) | 7 | $-19339.19 | -5.9% |
| **+10¢ (15¢ stop)** | 114102 | 113774 | 328 (198) | 4 | $-41273.12 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 06:56 | +10 stop | SOL | DOWN | 0.65 | open |  |
| 12-21 06:56 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-21 06:56 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-21 06:56 | +10 | SOL | DOWN | 0.64 | open |  |
| 12-21 06:56 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-21 06:56 | +10 stop | DOGE | UP | 0.69 | open |  |
| 12-21 06:56 | +10 | DOGE | UP | 0.69 | open |  |
| 12-21 06:56 | +5 | DOGE | UP | 0.67 | 0.74 | 0.35 |
| 12-21 06:56 | +10 stop | ETH | UP | 0.49 | open |  |
| 12-21 06:55 | +5 | SOL | DOWN | 0.54 | 0.67 | 0.96 |
| 12-21 06:54 | +10 stop | ZEC | UP | 0.65 | 0.76 | 0.81 |
| 12-21 06:54 | +10 stop | XRP | DOWN | 0.69 | 0.81 | 0.94 |
| 12-21 06:54 | +20 | XRP | DOWN | 0.70 | open |  |
| 12-21 06:54 | +15 | XRP | DOWN | 0.70 | open |  |
| 12-21 06:54 | +10 | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-21 06:54 | +5 | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-21 06:54 | +10 stop | BTC | DOWN | 0.70 | 0.52 | -2.13 |
| 12-21 06:54 | +10 stop | BNB | DOWN | 0.66 | open |  |
| 12-21 06:54 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-21 06:54 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-21 06:54 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-21 06:54 | +10 stop | SOL | DOWN | 0.52 | 0.67 | 1.16 |
| 12-21 06:54 | +20 | SOL | DOWN | 0.52 | 0.72 | 1.67 |
| 12-21 06:54 | +15 | SOL | DOWN | 0.52 | 0.67 | 1.16 |
| 12-21 06:54 | +10 | SOL | DOWN | 0.52 | 0.67 | 1.16 |
| 12-21 06:54 | +5 | SOL | DOWN | 0.52 | 0.57 | 0.14 |
| 12-21 06:54 | +10 stop | ETH | DOWN | 0.50 | 0.62 | 0.85 |
| 12-21 06:52 | +10 stop | ZEC | DOWN | 0.55 | 0.27 | -3.12 |
| 12-21 06:52 | +5 | ZEC | DOWN | 0.55 | open |  |
| 12-21 06:52 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-21 06:52 | +15 | BNB | DOWN | 0.70 | open |  |
| 12-21 06:52 | +10 | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-21 06:52 | +5 | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-21 06:52 | +10 stop | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 12-21 06:51 | +5 | XRP | DOWN | 0.71 | 0.79 | 0.53 |
| 12-21 06:51 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.30 |
| 12-21 06:51 | +5 | BNB | DOWN | 0.62 | 0.70 | 0.48 |
| 12-21 06:51 | +10 stop | ZEC | DOWN | 0.58 | 0.72 | 1.07 |
| 12-21 06:51 | +5 | ZEC | DOWN | 0.58 | 0.66 | 0.46 |
| 12-21 06:51 | +10 stop | DOGE | UP | 0.67 | 0.82 | 1.23 |
