# Range-Scalp Bot

*Updated Sun Dec 27 03:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102482 | 89437 | 13045 (268) | 6 | $-27306.75 | -4.2% |
| **+10¢** | 75760 | 60469 | 15291 (327) | 9 | $-26068.94 | -5.5% |
| **+15¢** | 63364 | 46935 | 16429 (410) | 9 | $-23299.48 | -5.9% |
| **+20¢** | 56371 | 39075 | 17296 (509) | 9 | $-21027.15 | -6.0% |
| **+10¢ (15¢ stop)** | 123369 | 123003 | 366 (219) | 2 | $-43928.01 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 03:06 | +10 stop | ETH | UP | 0.66 | open |  |
| 12-27 03:05 | +10 stop | BNB | UP | 0.69 | open |  |
| 12-27 03:05 | +10 stop | DOGE | UP | 0.62 | 0.73 | 0.79 |
| 12-27 03:05 | +10 stop | ZEC | UP | 0.66 | 0.83 | 1.44 |
| 12-27 03:05 | +10 stop | BTC | UP | 0.60 | 0.73 | 0.99 |
| 12-27 03:05 | +10 stop | HYPE | UP | 0.64 | 0.76 | 0.90 |
| 12-27 03:04 | +5 | XRP | UP | 0.70 | 0.78 | 0.52 |
| 12-27 03:04 | +10 stop | ETH | DOWN | 0.54 | 0.33 | -2.44 |
| 12-27 03:04 | +10 | ETH | DOWN | 0.54 | open |  |
| 12-27 03:04 | +5 | ETH | DOWN | 0.54 | open |  |
| 12-27 03:04 | +5 | SOL | UP | 0.70 | 0.75 | 0.21 |
| 12-27 03:03 | +10 stop | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-27 03:03 | +5 | NEAR | UP | 0.71 | 0.83 | 0.95 |
| 12-27 03:03 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-27 03:03 | +10 stop | XRP | UP | 0.61 | 0.71 | 0.68 |
| 12-27 03:03 | +5 | XRP | UP | 0.61 | 0.66 | 0.17 |
| 12-27 03:02 | +5 | NEAR | UP | 0.55 | 0.62 | 0.35 |
| 12-27 03:02 | +10 stop | BNB | DOWN | 0.66 | 0.50 | -1.94 |
| 12-27 03:02 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-27 03:02 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-27 03:02 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-27 03:02 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-27 03:02 | +5 | DOGE | DOWN | 0.53 | 0.59 | 0.25 |
| 12-27 03:02 | +5 | ETH | DOWN | 0.58 | 0.71 | 0.97 |
| 12-27 03:02 | +5 | ZEC | DOWN | 0.59 | open |  |
| 12-27 03:01 | +10 stop | HYPE | DOWN | 0.62 | 0.44 | -2.15 |
| 12-27 03:01 | +20 | HYPE | DOWN | 0.62 | open |  |
| 12-27 03:01 | +15 | HYPE | DOWN | 0.62 | open |  |
| 12-27 03:01 | +10 | HYPE | DOWN | 0.63 | open |  |
| 12-27 03:01 | +5 | HYPE | DOWN | 0.63 | open |  |
| 12-27 03:01 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-27 03:01 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-27 03:01 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-27 03:01 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-27 03:01 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-27 03:01 | +10 stop | DOGE | DOWN | 0.60 | 0.42 | -2.15 |
| 12-27 03:01 | +20 | DOGE | DOWN | 0.60 | open |  |
| 12-27 03:01 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-27 03:01 | +10 | DOGE | DOWN | 0.60 | open |  |
| 12-27 03:01 | +5 | DOGE | DOWN | 0.60 | 0.67 | 0.37 |
