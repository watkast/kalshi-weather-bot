# Range-Scalp Bot

*Updated Tue Dec 29 16:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105835 | 92330 | 13505 (280) | 7 | $-28419.04 | -4.3% |
| **+10¢** | 78227 | 62395 | 15832 (348) | 7 | $-27138.89 | -5.5% |
| **+15¢** | 65418 | 48402 | 17016 (435) | 8 | $-24346.21 | -5.9% |
| **+20¢** | 58231 | 40334 | 17897 (536) | 8 | $-21881.23 | -6.0% |
| **+10¢ (15¢ stop)** | 127340 | 126961 | 379 (227) | 2 | $-45092.12 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 16:34 | +10 stop | BNB | UP | 0.68 | 0.81 | 1.03 |
| 12-29 16:34 | +5 | ZEC | UP | 0.53 | 0.65 | 0.86 |
| 12-29 16:34 | +10 stop | SOL | UP | 0.70 | open |  |
| 12-29 16:34 | +10 stop | XRP | UP | 0.63 | 0.75 | 0.89 |
| 12-29 16:34 | +10 stop | BTC | UP | 0.71 | open |  |
| 12-29 16:34 | +10 stop | SOL | UP | 0.70 | 0.55 | -1.83 |
| 12-29 16:34 | +10 stop | DOGE | UP | 0.63 | 0.74 | 0.79 |
| 12-29 16:32 | +10 stop | ETH | DOWN | 0.55 | 0.40 | -1.85 |
| 12-29 16:32 | +20 | ETH | DOWN | 0.55 | open |  |
| 12-29 16:32 | +15 | ETH | DOWN | 0.55 | open |  |
| 12-29 16:32 | +10 | ETH | DOWN | 0.55 | open |  |
| 12-29 16:32 | +5 | ETH | DOWN | 0.55 | open |  |
| 12-29 16:32 | +5 | SOL | DOWN | 0.61 | open |  |
| 12-29 16:31 | +10 stop | BTC | DOWN | 0.61 | 0.45 | -1.95 |
| 12-29 16:31 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-29 16:31 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-29 16:31 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-29 16:31 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-29 16:31 | +10 stop | BNB | DOWN | 0.58 | 0.36 | -2.55 |
| 12-29 16:31 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-29 16:31 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-29 16:31 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-29 16:31 | +5 | BNB | DOWN | 0.58 | open |  |
| 12-29 16:31 | +10 stop | NEAR | UP | 0.59 | 0.69 | 0.68 |
| 12-29 16:31 | +20 | NEAR | UP | 0.59 | 0.85 | 2.34 |
| 12-29 16:31 | +15 | NEAR | UP | 0.59 | 0.74 | 1.19 |
| 12-29 16:31 | +10 | NEAR | UP | 0.59 | 0.69 | 0.68 |
| 12-29 16:31 | +5 | NEAR | UP | 0.60 | 0.69 | 0.58 |
| 12-29 16:31 | +10 stop | ZEC | UP | 0.53 | 0.65 | 0.86 |
| 12-29 16:31 | +20 | ZEC | UP | 0.53 | open |  |
| 12-29 16:31 | +15 | ZEC | UP | 0.53 | open |  |
| 12-29 16:31 | +10 | ZEC | UP | 0.54 | 0.65 | 0.76 |
| 12-29 16:31 | +5 | ZEC | UP | 0.53 | 0.62 | 0.55 |
| 12-29 16:31 | +10 stop | DOGE | DOWN | 0.54 | 0.37 | -2.05 |
| 12-29 16:31 | +20 | DOGE | DOWN | 0.54 | open |  |
| 12-29 16:31 | +15 | DOGE | DOWN | 0.54 | open |  |
| 12-29 16:31 | +10 | DOGE | DOWN | 0.54 | open |  |
| 12-29 16:31 | +5 | DOGE | DOWN | 0.54 | open |  |
| 12-29 16:31 | +10 stop | HYPE | DOWN | 0.56 | 0.40 | -1.95 |
| 12-29 16:31 | +20 | HYPE | DOWN | 0.56 | open |  |
