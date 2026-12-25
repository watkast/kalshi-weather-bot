# Range-Scalp Bot

*Updated Fri Dec 25 08:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99776 | 87034 | 12742 (262) | 4 | $-26841.01 | -4.3% |
| **+10¢** | 73832 | 58916 | 14916 (319) | 6 | $-25510.11 | -5.5% |
| **+15¢** | 61786 | 45758 | 16028 (402) | 5 | $-22785.47 | -5.9% |
| **+20¢** | 54952 | 38087 | 16865 (498) | 7 | $-20565.69 | -6.0% |
| **+10¢ (15¢ stop)** | 120230 | 119875 | 355 (212) | 4 | $-43110.84 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 08:24 | +10 stop | BNB | UP | 0.60 | open |  |
| 12-25 08:24 | +10 stop | DOGE | UP | 0.71 | open |  |
| 12-25 08:24 | +10 | DOGE | UP | 0.71 | open |  |
| 12-25 08:24 | +5 | DOGE | UP | 0.71 | 0.77 | 0.32 |
| 12-25 08:24 | +10 stop | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-25 08:24 | +10 | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-25 08:23 | +10 stop | XRP | DOWN | 0.70 | open |  |
| 12-25 08:23 | +15 | XRP | DOWN | 0.70 | open |  |
| 12-25 08:23 | +20 | XRP | DOWN | 0.71 | open |  |
| 12-25 08:23 | +10 | XRP | DOWN | 0.71 | open |  |
| 12-25 08:23 | +5 | XRP | DOWN | 0.71 | open |  |
| 12-25 08:23 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-25 08:22 | +10 stop | ZEC | DOWN | 0.51 | 0.35 | -1.94 |
| 12-25 08:22 | +10 stop | NEAR | UP | 0.63 | 0.77 | 1.10 |
| 12-25 08:22 | +10 | ZEC | UP | 0.53 | 0.64 | 0.75 |
| 12-25 08:21 | +5 | NEAR | UP | 0.64 | 0.71 | 0.38 |
| 12-25 08:21 | +10 | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-25 08:21 | +5 | HYPE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-25 08:21 | +10 stop | ZEC | UP | 0.68 | 0.45 | -2.64 |
| 12-25 08:20 | +10 stop | DOGE | DOWN | 0.51 | 0.28 | -2.63 |
| 12-25 08:19 | +10 stop | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-25 08:19 | +10 stop | BNB | DOWN | 0.67 | 0.51 | -1.94 |
| 12-25 08:19 | +10 stop | ETH | DOWN | 0.55 | 0.38 | -2.05 |
| 12-25 08:19 | +10 stop | NEAR | DOWN | 0.54 | 0.35 | -2.24 |
| 12-25 08:19 | +5 | NEAR | DOWN | 0.54 | 0.63 | 0.55 |
| 12-25 08:18 | +10 stop | HYPE | DOWN | 0.71 | 0.82 | 0.84 |
| 12-25 08:18 | +10 | ZEC | UP | 0.60 | 0.71 | 0.78 |
| 12-25 08:18 | +10 stop | NEAR | UP | 0.55 | 0.31 | -2.72 |
| 12-25 08:18 | +15 | BNB | UP | 0.68 | open |  |
| 12-25 08:18 | +5 | BNB | UP | 0.69 | open |  |
| 12-25 08:18 | +10 stop | DOGE | UP | 0.58 | 0.39 | -2.25 |
| 12-25 08:18 | +20 | DOGE | UP | 0.58 | 0.80 | 1.90 |
| 12-25 08:18 | +15 | DOGE | UP | 0.58 | 0.73 | 1.18 |
| 12-25 08:18 | +10 | DOGE | UP | 0.58 | 0.70 | 0.87 |
| 12-25 08:18 | +5 | DOGE | UP | 0.58 | 0.70 | 0.87 |
| 12-25 08:17 | +5 | ZEC | UP | 0.71 | 0.76 | 0.22 |
| 12-25 08:17 | +5 | BTC | UP | 0.67 | open |  |
| 12-25 08:17 | +10 stop | BNB | UP | 0.71 | 0.55 | -1.93 |
| 12-25 08:17 | +10 | BNB | UP | 0.71 | open |  |
| 12-25 08:17 | +10 stop | SOL | UP | 0.56 | 0.27 | -3.22 |
