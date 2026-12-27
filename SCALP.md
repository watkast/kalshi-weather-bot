# Range-Scalp Bot

*Updated Sun Dec 27 08:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102916 | 89829 | 13087 (269) | 3 | $-27323.50 | -4.2% |
| **+10¢** | 76072 | 60724 | 15348 (328) | 2 | $-26120.84 | -5.5% |
| **+15¢** | 63624 | 47135 | 16489 (411) | 3 | $-23323.93 | -5.8% |
| **+20¢** | 56597 | 39242 | 17355 (511) | 4 | $-21011.89 | -5.9% |
| **+10¢ (15¢ stop)** | 123827 | 123461 | 366 (219) | 1 | $-44037.73 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 08:43 | +10 stop | SOL | DOWN | 0.46 | open |  |
| 12-27 08:43 | +20 | SOL | DOWN | 0.46 | open |  |
| 12-27 08:43 | +15 | SOL | DOWN | 0.46 | open |  |
| 12-27 08:43 | +10 | SOL | DOWN | 0.51 | open |  |
| 12-27 08:43 | +5 | SOL | DOWN | 0.52 | open |  |
| 12-27 08:41 | +10 stop | BTC | UP | 0.70 | 0.48 | -2.53 |
| 12-27 08:41 | +10 stop | XRP | UP | 0.40 | 0.12 | -3.05 |
| 12-27 08:40 | +10 stop | NEAR | UP | 0.58 | 0.28 | -3.33 |
| 12-27 08:40 | +5 | NEAR | UP | 0.59 | open |  |
| 12-27 08:40 | +10 stop | XRP | DOWN | 0.65 | 0.37 | -3.13 |
| 12-27 08:40 | +20 | XRP | DOWN | 0.65 | 0.87 | 1.96 |
| 12-27 08:40 | +15 | XRP | DOWN | 0.65 | 0.87 | 1.96 |
| 12-27 08:40 | +10 | XRP | DOWN | 0.65 | 0.87 | 1.96 |
| 12-27 08:40 | +5 | XRP | DOWN | 0.67 | 0.87 | 1.76 |
| 12-27 08:39 | +10 stop | BTC | DOWN | 0.65 | 0.30 | -3.81 |
| 12-27 08:39 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-27 08:39 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-27 08:39 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-27 08:39 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-27 08:39 | +5 | NEAR | DOWN | 0.46 | 0.59 | 0.95 |
| 12-27 08:38 | +10 stop | NEAR | DOWN | 0.61 | 0.45 | -1.95 |
| 12-27 08:38 | +5 | NEAR | DOWN | 0.61 | 0.67 | 0.27 |
| 12-27 08:37 | +10 stop | NEAR | DOWN | 0.63 | 0.73 | 0.69 |
| 12-27 08:37 | +5 | NEAR | DOWN | 0.63 | 0.73 | 0.69 |
| 12-27 08:36 | +10 stop | ETH | DOWN | 0.71 | 0.82 | 0.84 |
| 12-27 08:36 | +15 | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-27 08:36 | +10 | ETH | DOWN | 0.71 | 0.82 | 0.84 |
| 12-27 08:36 | +5 | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 08:35 | +10 stop | NEAR | DOWN | 0.48 | 0.68 | 1.66 |
| 12-27 08:35 | +5 | NEAR | DOWN | 0.50 | 0.68 | 1.46 |
| 12-27 08:34 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 12-27 08:33 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 08:33 | +10 | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 08:33 | +5 | ZEC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-27 08:32 | +10 stop | NEAR | UP | 0.53 | 0.37 | -1.95 |
| 12-27 08:32 | +10 stop | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 12-27 08:32 | +20 | XRP | DOWN | 0.61 | 0.83 | 1.93 |
| 12-27 08:32 | +15 | XRP | DOWN | 0.61 | 0.77 | 1.30 |
| 12-27 08:32 | +10 | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 12-27 08:32 | +5 | XRP | DOWN | 0.61 | 0.68 | 0.37 |
