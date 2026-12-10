# Range-Scalp Bot

*Updated Thu Dec 10 01:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83640 | 72946 | 10694 (200) | 4 | $-22721.12 | -4.3% |
| **+10¢** | 62103 | 49585 | 12518 (252) | 7 | $-21503.34 | -5.5% |
| **+15¢** | 52009 | 38531 | 13478 (316) | 7 | $-19451.86 | -6.0% |
| **+20¢** | 46300 | 32123 | 14177 (391) | 7 | $-17586.43 | -6.1% |
| **+10¢ (15¢ stop)** | 101544 | 101274 | 270 (162) | 0 | $-37550.02 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 01:38 | +10 stop | HYPE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-10 01:38 | +10 stop | SOL | UP | 0.54 | 0.39 | -1.85 |
| 12-10 01:38 | +5 | SOL | UP | 0.54 | open |  |
| 12-10 01:37 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-10 01:37 | +15 | XRP | DOWN | 0.67 | 0.89 | 1.97 |
| 12-10 01:37 | +10 | XRP | DOWN | 0.68 | 0.78 | 0.71 |
| 12-10 01:37 | +5 | XRP | DOWN | 0.68 | 0.76 | 0.51 |
| 12-10 01:37 | +10 stop | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-10 01:37 | +5 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-10 01:37 | +10 stop | SOL | DOWN | 0.44 | 0.57 | 0.94 |
| 12-10 01:37 | +5 | SOL | DOWN | 0.44 | 0.57 | 0.94 |
| 12-10 01:37 | +10 stop | ZEC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-10 01:37 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-10 01:36 | +10 stop | XRP | DOWN | 0.41 | 0.67 | 2.27 |
| 12-10 01:36 | +15 | XRP | DOWN | 0.42 | 0.67 | 2.16 |
| 12-10 01:36 | +10 | XRP | DOWN | 0.42 | 0.67 | 2.16 |
| 12-10 01:36 | +5 | XRP | DOWN | 0.42 | 0.67 | 2.16 |
| 12-10 01:35 | +10 stop | XRP | DOWN | 0.52 | 0.62 | 0.65 |
| 12-10 01:35 | +10 stop | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-10 01:35 | +10 stop | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-10 01:34 | +5 | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-10 01:34 | +10 stop | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-10 01:34 | +5 | NEAR | UP | 0.55 | 0.71 | 1.27 |
| 12-10 01:34 | +10 stop | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-10 01:34 | +5 | SOL | DOWN | 0.71 | 0.78 | 0.42 |
| 12-10 01:34 | +5 | ETH | UP | 0.49 | 0.63 | 1.05 |
| 12-10 01:33 | +5 | SOL | UP | 0.50 | 0.57 | 0.34 |
| 12-10 01:33 | +10 stop | DOGE | UP | 0.60 | 0.45 | -1.85 |
| 12-10 01:33 | +5 | HYPE | UP | 0.61 | open |  |
| 12-10 01:32 | +5 | SOL | UP | 0.51 | 0.59 | 0.49 |
| 12-10 01:32 | +10 stop | XRP | UP | 0.70 | 0.53 | -2.03 |
| 12-10 01:32 | +10 stop | ZEC | UP | 0.67 | 0.45 | -2.54 |
| 12-10 01:32 | +20 | ZEC | UP | 0.67 | open |  |
| 12-10 01:32 | +15 | ZEC | UP | 0.67 | open |  |
| 12-10 01:32 | +10 | ZEC | UP | 0.67 | open |  |
| 12-10 01:32 | +5 | ZEC | UP | 0.67 | 0.73 | 0.30 |
| 12-10 01:32 | +10 stop | BTC | UP | 0.62 | 0.43 | -2.25 |
| 12-10 01:32 | +20 | BTC | UP | 0.62 | open |  |
| 12-10 01:32 | +15 | BTC | UP | 0.61 | open |  |
| 12-10 01:32 | +10 | BTC | UP | 0.61 | open |  |
