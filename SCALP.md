# Range-Scalp Bot

*Updated Sat Dec 19 19:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92009 | 80256 | 11753 (237) | 2 | $-24751.06 | -4.3% |
| **+10¢** | 68221 | 54471 | 13750 (294) | 2 | $-23339.00 | -5.4% |
| **+15¢** | 57110 | 42311 | 14799 (375) | 3 | $-20971.74 | -5.9% |
| **+20¢** | 50815 | 35255 | 15560 (459) | 3 | $-18869.05 | -5.9% |
| **+10¢ (15¢ stop)** | 111252 | 110933 | 319 (192) | 0 | $-40312.81 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 19:20 | +10 stop | HYPE | UP | 0.65 | 0.77 | 0.91 |
| 12-19 19:20 | +20 | HYPE | UP | 0.65 | 0.85 | 1.75 |
| 12-19 19:20 | +15 | HYPE | UP | 0.65 | 0.82 | 1.43 |
| 12-19 19:20 | +10 | HYPE | UP | 0.65 | 0.77 | 0.91 |
| 12-19 19:20 | +5 | HYPE | UP | 0.65 | 0.70 | 0.19 |
| 12-19 19:19 | +10 stop | SOL | UP | 0.61 | 0.80 | 1.61 |
| 12-19 19:19 | +10 stop | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-19 19:19 | +20 | ZEC | UP | 0.69 | 0.89 | 1.78 |
| 12-19 19:19 | +15 | ZEC | UP | 0.69 | 0.89 | 1.78 |
| 12-19 19:19 | +10 | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-19 19:19 | +5 | ZEC | UP | 0.69 | 0.75 | 0.31 |
| 12-19 19:19 | +10 stop | ETH | UP | 0.61 | 0.84 | 2.03 |
| 12-19 19:19 | +10 stop | XRP | UP | 0.65 | 0.83 | 1.53 |
| 12-19 19:19 | +10 | XRP | UP | 0.65 | 0.83 | 1.54 |
| 12-19 19:19 | +5 | XRP | UP | 0.65 | 0.83 | 1.54 |
| 12-19 19:18 | +5 | ZEC | UP | 0.64 | 0.72 | 0.48 |
| 12-19 19:18 | +5 | NEAR | UP | 0.58 | 0.78 | 1.70 |
| 12-19 19:18 | +5 | XRP | DOWN | 0.53 | 0.60 | 0.35 |
| 12-19 19:17 | +5 | BTC | UP | 0.58 | 0.70 | 0.87 |
| 12-19 19:17 | +10 stop | SOL | DOWN | 0.59 | 0.43 | -1.95 |
| 12-19 19:17 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-19 19:17 | +10 stop | ETH | DOWN | 0.52 | 0.37 | -1.85 |
| 12-19 19:17 | +20 | ETH | DOWN | 0.52 | open |  |
| 12-19 19:17 | +15 | ETH | DOWN | 0.52 | open |  |
| 12-19 19:17 | +10 | ETH | DOWN | 0.52 | open |  |
| 12-19 19:17 | +5 | ETH | DOWN | 0.52 | open |  |
| 12-19 19:17 | +10 stop | XRP | DOWN | 0.49 | 0.60 | 0.75 |
| 12-19 19:17 | +20 | XRP | DOWN | 0.49 | open |  |
| 12-19 19:17 | +15 | XRP | DOWN | 0.49 | open |  |
| 12-19 19:17 | +10 | XRP | DOWN | 0.49 | 0.60 | 0.75 |
| 12-19 19:17 | +5 | XRP | DOWN | 0.49 | 0.56 | 0.34 |
| 12-19 19:16 | +5 | SOL | DOWN | 0.66 | open |  |
| 12-19 19:16 | +10 stop | ZEC | UP | 0.50 | 0.64 | 1.05 |
| 12-19 19:16 | +20 | ZEC | UP | 0.50 | 0.72 | 1.87 |
| 12-19 19:16 | +15 | ZEC | UP | 0.50 | 0.72 | 1.87 |
| 12-19 19:16 | +10 | ZEC | UP | 0.50 | 0.64 | 1.05 |
| 12-19 19:16 | +5 | ZEC | UP | 0.50 | 0.58 | 0.44 |
| 12-19 19:16 | +10 stop | DOGE | UP | 0.47 | 0.60 | 0.95 |
| 12-19 19:16 | +20 | DOGE | UP | 0.47 | 0.72 | 2.17 |
| 12-19 19:16 | +15 | DOGE | UP | 0.47 | 0.72 | 2.17 |
