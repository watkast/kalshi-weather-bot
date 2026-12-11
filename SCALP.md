# Range-Scalp Bot

*Updated Fri Dec 11 09:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84388 | 73603 | 10785 (208) | 7 | $-22839.65 | -4.3% |
| **+10¢** | 62659 | 50031 | 12628 (261) | 7 | $-21611.61 | -5.5% |
| **+15¢** | 52449 | 38846 | 13603 (327) | 7 | $-19626.26 | -6.0% |
| **+20¢** | 46678 | 32375 | 14303 (404) | 8 | $-17698.11 | -6.0% |
| **+10¢ (15¢ stop)** | 102390 | 102113 | 277 (168) | 3 | $-37719.57 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 09:08 | +15 | DOGE | UP | 0.65 | open |  |
| 12-11 09:08 | +10 stop | ZEC | UP | 0.60 | 0.72 | 0.88 |
| 12-11 09:08 | +10 stop | DOGE | UP | 0.69 | 0.54 | -1.83 |
| 12-11 09:07 | +5 | ETH | DOWN | 0.65 | open |  |
| 12-11 09:07 | +10 stop | NEAR | UP | 0.68 | open |  |
| 12-11 09:07 | +10 stop | DOGE | UP | 0.53 | 0.65 | 0.86 |
| 12-11 09:07 | +15 | DOGE | UP | 0.52 | 0.67 | 1.16 |
| 12-11 09:06 | +15 | DOGE | DOWN | 0.49 | 0.66 | 1.36 |
| 12-11 09:06 | +10 | ETH | DOWN | 0.66 | open |  |
| 12-11 09:06 | +5 | ETH | DOWN | 0.67 | 0.72 | 0.19 |
| 12-11 09:05 | +10 stop | NEAR | DOWN | 0.67 | 0.51 | -1.94 |
| 12-11 09:05 | +10 | NEAR | DOWN | 0.68 | open |  |
| 12-11 09:05 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-11 09:05 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-11 09:05 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-11 09:05 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-11 09:05 | +10 stop | ZEC | DOWN | 0.58 | 0.33 | -2.84 |
| 12-11 09:05 | +10 | ZEC | DOWN | 0.58 | open |  |
| 12-11 09:05 | +10 stop | ETH | DOWN | 0.65 | 0.43 | -2.54 |
| 12-11 09:05 | +10 stop | DOGE | DOWN | 0.66 | 0.42 | -2.74 |
| 12-11 09:05 | +10 stop | BNB | DOWN | 0.63 | 0.46 | -2.03 |
| 12-11 09:05 | +5 | BNB | DOWN | 0.55 | 0.61 | 0.25 |
| 12-11 09:04 | +5 | ZEC | DOWN | 0.70 | open |  |
| 12-11 09:04 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-11 09:04 | +10 stop | HYPE | DOWN | 0.64 | open |  |
| 12-11 09:04 | +5 | BNB | UP | 0.52 | 0.57 | 0.14 |
| 12-11 09:04 | +10 stop | BTC | UP | 0.42 | 0.56 | 1.04 |
| 12-11 09:04 | +10 stop | DOGE | UP | 0.57 | 0.40 | -2.05 |
| 12-11 09:03 | +10 stop | BNB | UP | 0.58 | 0.43 | -1.86 |
| 12-11 09:03 | +5 | BNB | UP | 0.58 | 0.65 | 0.36 |
| 12-11 09:02 | +10 stop | ETH | UP | 0.56 | 0.40 | -1.95 |
| 12-11 09:02 | +10 stop | ZEC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-11 09:02 | +10 | ZEC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-11 09:02 | +5 | ZEC | DOWN | 0.57 | 0.65 | 0.46 |
| 12-11 09:02 | +10 stop | XRP | DOWN | 0.58 | 0.72 | 1.07 |
| 12-11 09:02 | +20 | XRP | DOWN | 0.58 | 0.79 | 1.80 |
| 12-11 09:02 | +15 | XRP | DOWN | 0.58 | 0.79 | 1.80 |
| 12-11 09:02 | +10 | XRP | DOWN | 0.58 | 0.72 | 1.07 |
| 12-11 09:02 | +5 | XRP | DOWN | 0.58 | 0.66 | 0.46 |
| 12-11 09:02 | +5 | DOGE | DOWN | 0.56 | 0.63 | 0.35 |
