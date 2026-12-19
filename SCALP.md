# Range-Scalp Bot

*Updated Sat Dec 19 08:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91324 | 79675 | 11649 (235) | 3 | $-24456.22 | -4.3% |
| **+10¢** | 67712 | 54086 | 13626 (292) | 3 | $-22988.69 | -5.4% |
| **+15¢** | 56684 | 42015 | 14669 (373) | 4 | $-20650.54 | -5.8% |
| **+20¢** | 50430 | 35013 | 15417 (457) | 4 | $-18492.72 | -5.8% |
| **+10¢ (15¢ stop)** | 110422 | 110112 | 310 (188) | 0 | $-40024.50 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 08:26 | +10 stop | BNB | DOWN | 0.62 | 0.83 | 1.85 |
| 12-19 08:26 | +10 stop | BTC | DOWN | 0.69 | 0.88 | 1.67 |
| 12-19 08:25 | +10 stop | HYPE | UP | 0.64 | 0.84 | 1.73 |
| 12-19 08:25 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-19 08:25 | +10 stop | SOL | DOWN | 0.67 | 0.46 | -2.44 |
| 12-19 08:24 | +10 stop | DOGE | DOWN | 0.55 | 0.20 | -3.83 |
| 12-19 08:24 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-19 08:23 | +10 stop | NEAR | DOWN | 0.59 | 0.42 | -2.02 |
| 12-19 08:23 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-19 08:23 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-19 08:22 | +10 stop | HYPE | DOWN | 0.53 | 0.28 | -2.83 |
| 12-19 08:21 | +10 stop | BTC | DOWN | 0.69 | 0.53 | -1.93 |
| 12-19 08:21 | +10 stop | XRP | DOWN | 0.59 | 0.42 | -2.05 |
| 12-19 08:20 | +5 | HYPE | UP | 0.52 | 0.59 | 0.35 |
| 12-19 08:20 | +10 stop | DOGE | DOWN | 0.70 | 0.49 | -2.43 |
| 12-19 08:20 | +10 stop | BNB | DOWN | 0.57 | 0.77 | 1.69 |
| 12-19 08:19 | +10 stop | ETH | UP | 0.55 | 0.19 | -3.89 |
| 12-19 08:19 | +5 | ETH | UP | 0.55 | open |  |
| 12-19 08:18 | +10 stop | ZEC | DOWN | 0.57 | 0.70 | 0.97 |
| 12-19 08:18 | +10 stop | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-19 08:18 | +5 | ZEC | DOWN | 0.61 | 0.70 | 0.58 |
| 12-19 08:18 | +10 stop | BTC | UP | 0.69 | 0.39 | -3.32 |
| 12-19 08:18 | +20 | BTC | UP | 0.69 | open |  |
| 12-19 08:18 | +15 | BTC | UP | 0.69 | open |  |
| 12-19 08:18 | +10 | BTC | UP | 0.69 | open |  |
| 12-19 08:18 | +5 | BTC | UP | 0.69 | open |  |
| 12-19 08:18 | +5 | XRP | UP | 0.65 | 0.75 | 0.71 |
| 12-19 08:18 | +5 | DOGE | UP | 0.57 | 0.79 | 1.90 |
| 12-19 08:18 | +10 stop | ETH | UP | 0.49 | 0.61 | 0.85 |
| 12-19 08:18 | +5 | ETH | UP | 0.49 | 0.61 | 0.85 |
| 12-19 08:18 | +10 stop | ZEC | UP | 0.54 | 0.39 | -1.85 |
| 12-19 08:18 | +10 | ZEC | UP | 0.54 | 0.72 | 1.47 |
| 12-19 08:18 | +5 | ZEC | UP | 0.54 | 0.59 | 0.15 |
| 12-19 08:17 | +10 stop | NEAR | UP | 0.59 | 0.35 | -2.73 |
| 12-19 08:17 | +10 | NEAR | UP | 0.59 | 0.75 | 1.29 |
| 12-19 08:17 | +5 | NEAR | UP | 0.59 | 0.75 | 1.29 |
| 12-19 08:17 | +10 stop | SOL | UP | 0.60 | 0.40 | -2.34 |
| 12-19 08:17 | +20 | SOL | UP | 0.60 | 0.90 | 2.78 |
| 12-19 08:17 | +15 | SOL | UP | 0.60 | 0.90 | 2.78 |
| 12-19 08:17 | +10 | SOL | UP | 0.60 | 0.74 | 1.09 |
