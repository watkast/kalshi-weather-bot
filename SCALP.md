# Range-Scalp Bot

*Updated Tue Dec 22 21:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96460 | 84140 | 12320 (251) | 3 | $-25956.03 | -4.3% |
| **+10¢** | 71411 | 56993 | 14418 (307) | 7 | $-24623.68 | -5.5% |
| **+15¢** | 59772 | 44259 | 15513 (391) | 8 | $-22131.70 | -5.9% |
| **+20¢** | 53135 | 36817 | 16318 (481) | 8 | $-20035.51 | -6.0% |
| **+10¢ (15¢ stop)** | 116429 | 116087 | 342 (203) | 1 | $-42065.07 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 21:22 | +10 stop | DOGE | UP | 0.58 | 0.83 | 2.22 |
| 12-22 21:22 | +5 | ZEC | DOWN | 0.52 | 0.58 | 0.24 |
| 12-22 21:21 | +10 stop | XRP | UP | 0.69 | open |  |
| 12-22 21:21 | +15 | XRP | UP | 0.69 | open |  |
| 12-22 21:21 | +10 | XRP | UP | 0.70 | open |  |
| 12-22 21:21 | +5 | XRP | UP | 0.70 | 0.76 | 0.32 |
| 12-22 21:21 | +5 | DOGE | UP | 0.64 | 0.83 | 1.63 |
| 12-22 21:21 | +10 stop | ETH | DOWN | 0.63 | 0.33 | -3.33 |
| 12-22 21:21 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-22 21:21 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-22 21:21 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-22 21:21 | +5 | ETH | DOWN | 0.63 | open |  |
| 12-22 21:21 | +5 | NEAR | UP | 0.71 | 0.78 | 0.43 |
| 12-22 21:21 | +10 stop | SOL | DOWN | 0.53 | 0.66 | 0.96 |
| 12-22 21:21 | +20 | SOL | DOWN | 0.53 | open |  |
| 12-22 21:21 | +15 | SOL | DOWN | 0.53 | open |  |
| 12-22 21:21 | +10 | SOL | DOWN | 0.53 | 0.66 | 0.96 |
| 12-22 21:21 | +5 | SOL | DOWN | 0.53 | 0.66 | 0.96 |
| 12-22 21:21 | +10 | BTC | DOWN | 0.66 | open |  |
| 12-22 21:21 | +5 | BTC | DOWN | 0.70 | open |  |
| 12-22 21:21 | +10 stop | BTC | DOWN | 0.70 | 0.52 | -2.13 |
| 12-22 21:21 | +20 | BTC | DOWN | 0.71 | open |  |
| 12-22 21:21 | +15 | BTC | DOWN | 0.71 | open |  |
| 12-22 21:21 | +20 | BNB | DOWN | 0.69 | open |  |
| 12-22 21:21 | +15 | BNB | DOWN | 0.69 | open |  |
| 12-22 21:21 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-22 21:21 | +5 | BNB | DOWN | 0.70 | open |  |
| 12-22 21:21 | +10 stop | BNB | DOWN | 0.70 | 0.55 | -1.83 |
| 12-22 21:20 | +10 stop | DOGE | DOWN | 0.50 | 0.32 | -2.14 |
| 12-22 21:20 | +20 | DOGE | DOWN | 0.50 | open |  |
| 12-22 21:20 | +15 | DOGE | DOWN | 0.49 | open |  |
| 12-22 21:20 | +10 | DOGE | DOWN | 0.48 | open |  |
| 12-22 21:20 | +5 | DOGE | DOWN | 0.48 | 0.55 | 0.29 |
| 12-22 21:20 | +10 stop | XRP | DOWN | 0.59 | 0.39 | -2.34 |
| 12-22 21:20 | +5 | NEAR | DOWN | 0.47 | 0.57 | 0.64 |
| 12-22 21:20 | +10 stop | NEAR | DOWN | 0.56 | 0.41 | -1.85 |
| 12-22 21:20 | +20 | NEAR | DOWN | 0.57 | open |  |
| 12-22 21:20 | +15 | NEAR | DOWN | 0.57 | open |  |
| 12-22 21:20 | +10 | NEAR | DOWN | 0.57 | open |  |
| 12-22 21:20 | +5 | NEAR | DOWN | 0.58 | 0.65 | 0.36 |
