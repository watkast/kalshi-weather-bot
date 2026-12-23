# Range-Scalp Bot

*Updated Wed Dec 23 02:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96772 | 84425 | 12347 (251) | 6 | $-25968.61 | -4.3% |
| **+10¢** | 71645 | 57198 | 14447 (307) | 7 | $-24579.80 | -5.5% |
| **+15¢** | 59976 | 44432 | 15544 (391) | 8 | $-22035.97 | -5.9% |
| **+20¢** | 53326 | 36976 | 16350 (481) | 8 | $-19891.22 | -6.0% |
| **+10¢ (15¢ stop)** | 116785 | 116443 | 342 (203) | 0 | $-42091.08 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 02:25 | +10 stop | BTC | DOWN | 0.69 | 0.86 | 1.46 |
| 12-23 02:24 | +10 stop | XRP | DOWN | 0.64 | 0.80 | 1.31 |
| 12-23 02:24 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-23 02:23 | +10 stop | BTC | UP | 0.52 | 0.35 | -2.04 |
| 12-23 02:22 | +10 stop | BNB | DOWN | 0.69 | 0.83 | 1.15 |
| 12-23 02:22 | +10 stop | SOL | DOWN | 0.67 | 0.85 | 1.55 |
| 12-23 02:22 | +5 | SOL | DOWN | 0.67 | 0.74 | 0.40 |
| 12-23 02:22 | +10 stop | DOGE | DOWN | 0.66 | 0.77 | 0.86 |
| 12-23 02:22 | +5 | ETH | UP | 0.61 | open |  |
| 12-23 02:22 | +10 stop | XRP | UP | 0.49 | 0.31 | -2.13 |
| 12-23 02:22 | +10 stop | SOL | UP | 0.38 | 0.54 | 1.25 |
| 12-23 02:22 | +5 | SOL | UP | 0.41 | 0.54 | 0.95 |
| 12-23 02:22 | +10 stop | BTC | UP | 0.70 | 0.54 | -1.93 |
| 12-23 02:22 | +5 | BTC | UP | 0.70 | open |  |
| 12-23 02:21 | +10 stop | SOL | DOWN | 0.45 | 0.56 | 0.74 |
| 12-23 02:21 | +5 | SOL | DOWN | 0.45 | 0.56 | 0.74 |
| 12-23 02:21 | +10 stop | DOGE | DOWN | 0.57 | 0.41 | -1.95 |
| 12-23 02:21 | +20 | ZEC | DOWN | 0.71 | 0.92 | 1.86 |
| 12-23 02:21 | +15 | ZEC | DOWN | 0.71 | 0.88 | 1.47 |
| 12-23 02:20 | +10 stop | BNB | DOWN | 0.63 | 0.46 | -2.05 |
| 12-23 02:20 | +10 stop | HYPE | DOWN | 0.71 | 0.88 | 1.48 |
| 12-23 02:20 | +10 stop | ETH | UP | 0.63 | 0.48 | -1.85 |
| 12-23 02:20 | +10 | ETH | UP | 0.63 | open |  |
| 12-23 02:20 | +5 | ETH | UP | 0.63 | 0.68 | 0.17 |
| 12-23 02:20 | +10 stop | NEAR | DOWN | 0.70 | 0.53 | -2.03 |
| 12-23 02:20 | +10 | NEAR | DOWN | 0.70 | 0.89 | 1.68 |
| 12-23 02:20 | +5 | NEAR | DOWN | 0.70 | 0.75 | 0.21 |
| 12-23 02:20 | +5 | SOL | UP | 0.45 | 0.54 | 0.54 |
| 12-23 02:19 | +5 | BNB | UP | 0.68 | open |  |
| 12-23 02:19 | +5 | XRP | UP | 0.63 | open |  |
| 12-23 02:19 | +15 | ZEC | DOWN | 0.57 | 0.73 | 1.28 |
| 12-23 02:18 | +10 stop | BNB | UP | 0.60 | 0.42 | -2.15 |
| 12-23 02:18 | +20 | BNB | UP | 0.60 | open |  |
| 12-23 02:18 | +15 | BNB | UP | 0.60 | open |  |
| 12-23 02:18 | +10 | BNB | UP | 0.60 | open |  |
| 12-23 02:18 | +5 | BNB | UP | 0.60 | 0.67 | 0.35 |
| 12-23 02:18 | +10 stop | ZEC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 02:18 | +10 | ZEC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-23 02:18 | +10 stop | HYPE | DOWN | 0.53 | 0.64 | 0.75 |
| 12-23 02:18 | +10 stop | BTC | UP | 0.65 | 0.47 | -2.14 |
