# Range-Scalp Bot

*Updated Mon Dec 21 03:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94233 | 82198 | 12035 (246) | 2 | $-25291.57 | -4.3% |
| **+10¢** | 69829 | 55746 | 14083 (303) | 2 | $-23937.92 | -5.5% |
| **+15¢** | 58438 | 43291 | 15147 (385) | 1 | $-21444.99 | -5.9% |
| **+20¢** | 51979 | 36057 | 15922 (470) | 2 | $-19286.65 | -5.9% |
| **+10¢ (15¢ stop)** | 113859 | 113531 | 328 (198) | 0 | $-41229.20 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 03:41 | +10 stop | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-21 03:41 | +15 | SOL | DOWN | 0.66 | 0.87 | 1.86 |
| 12-21 03:40 | +10 stop | DOGE | DOWN | 0.71 | 0.50 | -2.43 |
| 12-21 03:38 | +10 stop | ETH | DOWN | 0.56 | 0.70 | 1.07 |
| 12-21 03:38 | +20 | ETH | DOWN | 0.56 | 0.82 | 2.31 |
| 12-21 03:38 | +15 | ETH | DOWN | 0.56 | 0.72 | 1.27 |
| 12-21 03:38 | +10 | ETH | DOWN | 0.56 | 0.70 | 1.07 |
| 12-21 03:38 | +5 | ETH | DOWN | 0.56 | 0.61 | 0.15 |
| 12-21 03:38 | +10 stop | DOGE | UP | 0.65 | 0.44 | -2.44 |
| 12-21 03:37 | +10 stop | XRP | DOWN | 0.64 | 0.76 | 0.92 |
| 12-21 03:37 | +20 | XRP | DOWN | 0.64 | 0.87 | 2.07 |
| 12-21 03:37 | +15 | XRP | DOWN | 0.64 | 0.87 | 2.07 |
| 12-21 03:37 | +10 | XRP | DOWN | 0.64 | 0.76 | 0.92 |
| 12-21 03:37 | +5 | XRP | DOWN | 0.63 | 0.70 | 0.38 |
| 12-21 03:37 | +10 stop | SOL | UP | 0.69 | 0.48 | -2.43 |
| 12-21 03:37 | +20 | SOL | UP | 0.69 | open |  |
| 12-21 03:37 | +10 | SOL | UP | 0.68 | open |  |
| 12-21 03:37 | +5 | SOL | UP | 0.68 | open |  |
| 12-21 03:36 | +10 stop | DOGE | DOWN | 0.57 | 0.39 | -2.15 |
| 12-21 03:35 | +5 | ZEC | DOWN | 0.55 | open |  |
| 12-21 03:34 | +15 | SOL | DOWN | 0.65 | 0.81 | 1.33 |
| 12-21 03:33 | +10 stop | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-21 03:33 | +10 | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-21 03:33 | +5 | SOL | DOWN | 0.69 | 0.75 | 0.31 |
| 12-21 03:33 | +10 stop | DOGE | DOWN | 0.69 | 0.50 | -2.23 |
| 12-21 03:33 | +20 | DOGE | DOWN | 0.69 | 0.91 | 1.99 |
| 12-21 03:33 | +15 | DOGE | DOWN | 0.69 | 0.86 | 1.46 |
| 12-21 03:33 | +10 | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-21 03:33 | +5 | DOGE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-21 03:32 | +5 | NEAR | UP | 0.55 | 0.71 | 1.27 |
| 12-21 03:32 | +10 stop | NEAR | UP | 0.54 | 0.71 | 1.37 |
| 12-21 03:32 | +20 | NEAR | UP | 0.54 | 0.77 | 1.99 |
| 12-21 03:32 | +15 | NEAR | UP | 0.54 | 0.71 | 1.37 |
| 12-21 03:32 | +10 | NEAR | UP | 0.54 | 0.71 | 1.37 |
| 12-21 03:32 | +5 | NEAR | UP | 0.55 | 0.63 | 0.45 |
| 12-21 03:31 | +10 stop | XRP | DOWN | 0.52 | 0.63 | 0.75 |
| 12-21 03:31 | +20 | XRP | DOWN | 0.52 | 0.73 | 1.78 |
| 12-21 03:31 | +15 | XRP | DOWN | 0.53 | 0.73 | 1.68 |
| 12-21 03:31 | +10 | XRP | DOWN | 0.53 | 0.63 | 0.65 |
| 12-21 03:31 | +5 | XRP | DOWN | 0.53 | 0.63 | 0.65 |
