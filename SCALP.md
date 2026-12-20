# Range-Scalp Bot

*Updated Sun Dec 20 04:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92656 | 80828 | 11828 (241) | 7 | $-24852.81 | -4.3% |
| **+10¢** | 68696 | 54860 | 13836 (298) | 7 | $-23428.79 | -5.4% |
| **+15¢** | 57500 | 42612 | 14888 (381) | 7 | $-20982.54 | -5.8% |
| **+20¢** | 51145 | 35493 | 15652 (465) | 7 | $-18874.64 | -5.9% |
| **+10¢ (15¢ stop)** | 112017 | 111694 | 323 (194) | 0 | $-40550.50 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 04:25 | +10 stop | NEAR | DOWN | 0.56 | 0.67 | 0.76 |
| 12-20 04:24 | +10 stop | BTC | UP | 0.61 | 0.79 | 1.51 |
| 12-20 04:22 | +10 stop | NEAR | DOWN | 0.69 | 0.54 | -1.83 |
| 12-20 04:22 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-20 04:22 | +5 | NEAR | DOWN | 0.69 | open |  |
| 12-20 04:22 | +10 stop | BTC | DOWN | 0.60 | 0.44 | -1.95 |
| 12-20 04:21 | +10 stop | ETH | UP | 0.57 | 0.69 | 0.87 |
| 12-20 04:20 | +10 stop | SOL | UP | 0.65 | 0.77 | 0.91 |
| 12-20 04:20 | +10 stop | BNB | UP | 0.70 | 0.82 | 0.94 |
| 12-20 04:19 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-20 04:19 | +10 stop | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-20 04:19 | +15 | NEAR | DOWN | 0.66 | open |  |
| 12-20 04:19 | +10 | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-20 04:19 | +5 | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-20 04:19 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-20 04:19 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-20 04:19 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-20 04:19 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-20 04:19 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-20 04:18 | +10 stop | ETH | DOWN | 0.70 | 0.53 | -2.03 |
| 12-20 04:18 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-20 04:18 | +5 | ETH | DOWN | 0.71 | open |  |
| 12-20 04:18 | +10 stop | DOGE | DOWN | 0.64 | 0.35 | -3.23 |
| 12-20 04:18 | +10 | DOGE | DOWN | 0.64 | open |  |
| 12-20 04:18 | +5 | DOGE | DOWN | 0.64 | open |  |
| 12-20 04:17 | +10 stop | ZEC | UP | 0.70 | 0.81 | 0.84 |
| 12-20 04:17 | +10 | ZEC | UP | 0.70 | 0.81 | 0.84 |
| 12-20 04:17 | +5 | ZEC | UP | 0.70 | 0.77 | 0.42 |
| 12-20 04:17 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-20 04:16 | +10 stop | ETH | DOWN | 0.58 | 0.69 | 0.77 |
| 12-20 04:16 | +20 | ETH | DOWN | 0.58 | open |  |
| 12-20 04:16 | +15 | ETH | DOWN | 0.58 | open |  |
| 12-20 04:16 | +10 | ETH | DOWN | 0.57 | 0.69 | 0.87 |
| 12-20 04:16 | +5 | ETH | DOWN | 0.56 | 0.69 | 0.95 |
| 12-20 04:16 | +10 stop | XRP | DOWN | 0.55 | 0.39 | -1.95 |
| 12-20 04:16 | +20 | XRP | DOWN | 0.55 | open |  |
| 12-20 04:16 | +15 | XRP | DOWN | 0.55 | open |  |
| 12-20 04:16 | +10 | XRP | DOWN | 0.55 | open |  |
| 12-20 04:16 | +5 | XRP | DOWN | 0.55 | open |  |
| 12-20 04:16 | +10 stop | SOL | DOWN | 0.63 | 0.42 | -2.45 |
