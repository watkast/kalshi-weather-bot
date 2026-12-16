# Range-Scalp Bot

*Updated Wed Dec 16 19:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87567 | 76353 | 11214 (224) | 2 | $-23760.41 | -4.3% |
| **+10¢** | 64996 | 51889 | 13107 (278) | 4 | $-22341.31 | -5.5% |
| **+15¢** | 54401 | 40289 | 14112 (352) | 6 | $-20190.21 | -5.9% |
| **+20¢** | 48419 | 33573 | 14846 (432) | 8 | $-18252.63 | -6.0% |
| **+10¢ (15¢ stop)** | 106050 | 105750 | 300 (182) | 3 | $-38737.35 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 19:19 | +10 stop | ETH | DOWN | 0.71 | open |  |
| 12-16 19:19 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-16 19:19 | +5 | ETH | DOWN | 0.71 | 0.77 | 0.32 |
| 12-16 19:19 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-16 19:19 | +5 | XRP | DOWN | 0.71 | 0.79 | 0.53 |
| 12-16 19:18 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-16 19:18 | +10 stop | HYPE | DOWN | 0.69 | open |  |
| 12-16 19:18 | +10 | HYPE | DOWN | 0.69 | open |  |
| 12-16 19:18 | +5 | HYPE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-16 19:18 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-16 19:17 | +5 | ZEC | UP | 0.71 | 0.76 | 0.22 |
| 12-16 19:17 | +10 stop | ZEC | UP | 0.64 | 0.75 | 0.79 |
| 12-16 19:17 | +20 | ZEC | UP | 0.64 | open |  |
| 12-16 19:17 | +15 | ZEC | UP | 0.64 | open |  |
| 12-16 19:17 | +10 | ZEC | UP | 0.64 | 0.75 | 0.79 |
| 12-16 19:17 | +5 | ZEC | UP | 0.64 | 0.69 | 0.18 |
| 12-16 19:17 | +10 stop | BNB | DOWN | 0.66 | open |  |
| 12-16 19:17 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-16 19:17 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-16 19:17 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-16 19:17 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-16 19:16 | +10 stop | DOGE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-16 19:16 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-16 19:16 | +15 | DOGE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-16 19:16 | +10 | DOGE | DOWN | 0.66 | 0.78 | 0.92 |
| 12-16 19:16 | +5 | DOGE | DOWN | 0.66 | 0.73 | 0.41 |
| 12-16 19:16 | +10 stop | NEAR | UP | 0.55 | 0.39 | -1.95 |
| 12-16 19:16 | +20 | NEAR | UP | 0.55 | open |  |
| 12-16 19:16 | +15 | NEAR | UP | 0.55 | open |  |
| 12-16 19:16 | +10 | NEAR | UP | 0.57 | open |  |
| 12-16 19:16 | +5 | NEAR | UP | 0.57 | open |  |
| 12-16 19:16 | +10 stop | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-16 19:16 | +20 | BTC | DOWN | 0.64 | open |  |
| 12-16 19:16 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-16 19:16 | +10 | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-16 19:16 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-16 19:16 | +10 stop | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-16 19:16 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-16 19:16 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-16 19:16 | +10 | SOL | DOWN | 0.68 | 0.80 | 0.92 |
