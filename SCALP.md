# Range-Scalp Bot

*Updated Mon Dec 07 08:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81648 | 71208 | 10440 (192) | 6 | $-22171.65 | -4.3% |
| **+10¢** | 60674 | 48457 | 12217 (240) | 8 | $-20980.78 | -5.5% |
| **+15¢** | 50827 | 37680 | 13147 (302) | 8 | $-18895.54 | -5.9% |
| **+20¢** | 45239 | 31406 | 13833 (376) | 8 | $-17112.42 | -6.0% |
| **+10¢ (15¢ stop)** | 99187 | 98932 | 255 (151) | 0 | $-36622.35 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 08:26 | +5 | ETH | DOWN | 0.56 | 0.63 | 0.40 |
| 12-07 08:26 | +10 stop | BNB | DOWN | 0.55 | 0.29 | -2.93 |
| 12-07 08:25 | +5 | ETH | DOWN | 0.58 | 0.63 | 0.15 |
| 12-07 08:25 | +10 stop | DOGE | DOWN | 0.71 | 0.50 | -2.43 |
| 12-07 08:25 | +20 | DOGE | DOWN | 0.71 | open |  |
| 12-07 08:25 | +15 | DOGE | DOWN | 0.71 | open |  |
| 12-07 08:25 | +10 | DOGE | DOWN | 0.71 | open |  |
| 12-07 08:25 | +5 | DOGE | DOWN | 0.71 | open |  |
| 12-07 08:25 | +10 stop | ETH | DOWN | 0.60 | 0.28 | -3.51 |
| 12-07 08:25 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-07 08:25 | +5 | ETH | DOWN | 0.59 | 0.68 | 0.57 |
| 12-07 08:24 | +10 stop | BTC | DOWN | 0.68 | 0.42 | -2.94 |
| 12-07 08:24 | +10 stop | BNB | DOWN | 0.60 | 0.43 | -2.05 |
| 12-07 08:24 | +10 stop | XRP | UP | 0.62 | 0.75 | 0.99 |
| 12-07 08:22 | +5 | BTC | UP | 0.59 | 0.70 | 0.78 |
| 12-07 08:21 | +10 stop | BTC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-07 08:21 | +5 | BTC | DOWN | 0.55 | 0.61 | 0.25 |
| 12-07 08:20 | +5 | DOGE | DOWN | 0.55 | 0.61 | 0.25 |
| 12-07 08:20 | +10 stop | ZEC | UP | 0.67 | 0.80 | 1.02 |
| 12-07 08:19 | +5 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-07 08:19 | +10 stop | BTC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-07 08:19 | +10 stop | BNB | DOWN | 0.59 | 0.35 | -2.73 |
| 12-07 08:19 | +10 stop | ZEC | DOWN | 0.67 | 0.30 | -4.01 |
| 12-07 08:19 | +10 | ZEC | DOWN | 0.68 | open |  |
| 12-07 08:19 | +5 | ZEC | DOWN | 0.68 | open |  |
| 12-07 08:19 | +10 stop | XRP | DOWN | 0.49 | 0.31 | -2.13 |
| 12-07 08:19 | +10 stop | ETH | DOWN | 0.70 | 0.55 | -1.83 |
| 12-07 08:18 | +10 stop | NEAR | UP | 0.58 | 0.76 | 1.49 |
| 12-07 08:18 | +10 stop | SOL | DOWN | 0.67 | 0.77 | 0.76 |
| 12-07 08:18 | +20 | SOL | DOWN | 0.66 | 0.87 | 1.82 |
| 12-07 08:18 | +15 | SOL | DOWN | 0.66 | 0.87 | 1.82 |
| 12-07 08:18 | +10 | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-07 08:18 | +5 | SOL | DOWN | 0.66 | 0.72 | 0.29 |
| 12-07 08:18 | +10 stop | DOGE | UP | 0.50 | 0.61 | 0.75 |
| 12-07 08:18 | +5 | DOGE | UP | 0.50 | 0.58 | 0.44 |
| 12-07 08:18 | +10 stop | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-07 08:18 | +10 stop | ETH | UP | 0.45 | 0.56 | 0.74 |
| 12-07 08:18 | +10 stop | BTC | UP | 0.53 | 0.38 | -1.85 |
| 12-07 08:18 | +10 stop | BNB | UP | 0.65 | 0.42 | -2.64 |
| 12-07 08:18 | +5 | DOGE | UP | 0.66 | 0.72 | 0.29 |
