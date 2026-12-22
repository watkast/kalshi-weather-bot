# Range-Scalp Bot

*Updated Tue Dec 22 23:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96599 | 84266 | 12333 (251) | 4 | $-25969.80 | -4.3% |
| **+10¢** | 71521 | 57087 | 14434 (307) | 5 | $-24617.44 | -5.5% |
| **+15¢** | 59866 | 44336 | 15530 (391) | 5 | $-22113.19 | -5.9% |
| **+20¢** | 53222 | 36885 | 16337 (481) | 5 | $-20007.46 | -6.0% |
| **+10¢ (15¢ stop)** | 116600 | 116258 | 342 (203) | 0 | $-42104.17 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 23:54 | +10 stop | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-22 23:53 | +10 stop | DOGE | UP | 0.64 | 0.80 | 1.31 |
| 12-22 23:53 | +10 stop | SOL | DOWN | 0.58 | 0.39 | -2.25 |
| 12-22 23:53 | +10 stop | XRP | DOWN | 0.52 | 0.33 | -2.24 |
| 12-22 23:52 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-22 23:52 | +10 stop | HYPE | DOWN | 0.40 | 0.60 | 1.66 |
| 12-22 23:52 | +5 | ZEC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-22 23:51 | +10 | ZEC | DOWN | 0.61 | open |  |
| 12-22 23:51 | +5 | ZEC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-22 23:51 | +10 stop | BTC | UP | 0.64 | 0.76 | 0.90 |
| 12-22 23:51 | +10 stop | NEAR | DOWN | 0.55 | 0.37 | -2.15 |
| 12-22 23:51 | +10 stop | DOGE | DOWN | 0.70 | 0.49 | -2.43 |
| 12-22 23:51 | +5 | DOGE | DOWN | 0.70 | open |  |
| 12-22 23:51 | +10 stop | ZEC | DOWN | 0.68 | 0.49 | -2.24 |
| 12-22 23:50 | +10 stop | HYPE | UP | 0.61 | 0.43 | -2.15 |
| 12-22 23:50 | +20 | HYPE | UP | 0.60 | 0.80 | 1.71 |
| 12-22 23:50 | +15 | HYPE | UP | 0.60 | 0.76 | 1.30 |
| 12-22 23:50 | +10 | HYPE | UP | 0.61 | 0.76 | 1.20 |
| 12-22 23:50 | +5 | HYPE | UP | 0.61 | 0.76 | 1.20 |
| 12-22 23:50 | +10 stop | BNB | UP | 0.65 | 0.84 | 1.64 |
| 12-22 23:50 | +15 | BNB | UP | 0.65 | 0.84 | 1.64 |
| 12-22 23:50 | +10 | BNB | UP | 0.65 | 0.84 | 1.64 |
| 12-22 23:50 | +10 stop | SOL | DOWN | 0.70 | 0.51 | -2.23 |
| 12-22 23:50 | +10 stop | ETH | UP | 0.64 | 0.80 | 1.31 |
| 12-22 23:50 | +20 | ETH | UP | 0.64 | 0.84 | 1.73 |
| 12-22 23:50 | +15 | ETH | UP | 0.64 | 0.80 | 1.31 |
| 12-22 23:50 | +10 | ETH | UP | 0.64 | 0.80 | 1.31 |
| 12-22 23:50 | +5 | ETH | UP | 0.64 | 0.69 | 0.18 |
| 12-22 23:50 | +10 stop | XRP | DOWN | 0.64 | 0.49 | -1.85 |
| 12-22 23:49 | +10 stop | NEAR | UP | 0.58 | 0.43 | -1.86 |
| 12-22 23:48 | +10 stop | NEAR | UP | 0.51 | 0.62 | 0.75 |
| 12-22 23:48 | +10 stop | BTC | UP | 0.69 | 0.49 | -2.33 |
| 12-22 23:48 | +20 | BTC | UP | 0.69 | 0.89 | 1.78 |
| 12-22 23:48 | +15 | BTC | UP | 0.69 | 0.89 | 1.78 |
| 12-22 23:48 | +10 | BTC | UP | 0.69 | 0.80 | 0.83 |
| 12-22 23:48 | +5 | BTC | UP | 0.69 | 0.76 | 0.42 |
| 12-22 23:48 | +10 stop | SOL | UP | 0.63 | 0.35 | -3.13 |
| 12-22 23:48 | +10 | SOL | UP | 0.63 | open |  |
| 12-22 23:48 | +5 | SOL | UP | 0.63 | open |  |
| 12-22 23:48 | +20 | XRP | UP | 0.70 | open |  |
