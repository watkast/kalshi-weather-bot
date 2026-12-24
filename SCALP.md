# Range-Scalp Bot

*Updated Thu Dec 24 12:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98679 | 86100 | 12579 (253) | 2 | $-26460.57 | -4.3% |
| **+10¢** | 73017 | 58283 | 14734 (309) | 5 | $-25160.33 | -5.5% |
| **+15¢** | 61130 | 45289 | 15841 (393) | 5 | $-22480.73 | -5.9% |
| **+20¢** | 54356 | 37690 | 16666 (487) | 5 | $-20282.20 | -6.0% |
| **+10¢ (15¢ stop)** | 118986 | 118643 | 343 (203) | 4 | $-42767.72 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 12:22 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-24 12:22 | +10 | BTC | UP | 0.70 | open |  |
| 12-24 12:22 | +5 | BTC | UP | 0.70 | open |  |
| 12-24 12:22 | +10 stop | DOGE | DOWN | 0.59 | open |  |
| 12-24 12:22 | +10 | DOGE | DOWN | 0.59 | open |  |
| 12-24 12:22 | +5 | DOGE | DOWN | 0.59 | open |  |
| 12-24 12:22 | +10 stop | NEAR | DOWN | 0.53 | open |  |
| 12-24 12:22 | +15 | NEAR | DOWN | 0.53 | open |  |
| 12-24 12:22 | +10 | NEAR | DOWN | 0.53 | open |  |
| 12-24 12:22 | +5 | NEAR | DOWN | 0.53 | 0.58 | 0.14 |
| 12-24 12:21 | +10 stop | ETH | DOWN | 0.46 | 0.56 | 0.64 |
| 12-24 12:21 | +15 | ETH | DOWN | 0.47 | open |  |
| 12-24 12:21 | +10 | ETH | DOWN | 0.47 | open |  |
| 12-24 12:21 | +5 | ETH | DOWN | 0.47 | 0.56 | 0.54 |
| 12-24 12:21 | +10 stop | SOL | DOWN | 0.50 | open |  |
| 12-24 12:21 | +10 | SOL | DOWN | 0.50 | open |  |
| 12-24 12:21 | +5 | SOL | DOWN | 0.50 | 0.58 | 0.44 |
| 12-24 12:18 | +10 stop | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 12-24 12:18 | +10 | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 12-24 12:18 | +5 | XRP | DOWN | 0.66 | 0.74 | 0.50 |
| 12-24 12:17 | +10 stop | ZEC | DOWN | 0.67 | 0.84 | 1.44 |
| 12-24 12:17 | +20 | ZEC | DOWN | 0.67 | 0.87 | 1.76 |
| 12-24 12:17 | +15 | ZEC | DOWN | 0.67 | 0.84 | 1.44 |
| 12-24 12:17 | +10 | ZEC | DOWN | 0.67 | 0.84 | 1.44 |
| 12-24 12:17 | +5 | ZEC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-24 12:16 | +5 | HYPE | DOWN | 0.53 | 0.58 | 0.14 |
| 12-24 12:16 | +10 stop | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-24 12:16 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-24 12:16 | +15 | DOGE | DOWN | 0.70 | open |  |
| 12-24 12:16 | +10 | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-24 12:16 | +5 | DOGE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-24 12:16 | +10 stop | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-24 12:16 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-24 12:16 | +15 | BTC | DOWN | 0.68 | open |  |
| 12-24 12:16 | +10 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-24 12:16 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-24 12:16 | +10 stop | ETH | DOWN | 0.69 | 0.81 | 0.94 |
| 12-24 12:16 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-24 12:16 | +15 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-24 12:16 | +10 | ETH | DOWN | 0.69 | 0.81 | 0.94 |
