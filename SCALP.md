# Range-Scalp Bot

*Updated Sun Dec 20 00:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92381 | 80584 | 11797 (238) | 4 | $-24826.51 | -4.3% |
| **+10¢** | 68486 | 54685 | 13801 (294) | 6 | $-23433.88 | -5.4% |
| **+15¢** | 57329 | 42478 | 14851 (376) | 7 | $-21024.37 | -5.8% |
| **+20¢** | 50997 | 35382 | 15615 (460) | 7 | $-18929.28 | -5.9% |
| **+10¢ (15¢ stop)** | 111690 | 111371 | 319 (192) | 4 | $-40513.26 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 00:25 | +10 stop | BNB | DOWN | 0.63 | open |  |
| 12-20 00:25 | +10 stop | HYPE | DOWN | 0.57 | open |  |
| 12-20 00:24 | +5 | BTC | DOWN | 0.63 | 0.70 | 0.38 |
| 12-20 00:24 | +5 | ETH | UP | 0.65 | open |  |
| 12-20 00:23 | +10 stop | NEAR | DOWN | 0.60 | 0.71 | 0.80 |
| 12-20 00:23 | +5 | ETH | UP | 0.61 | 0.67 | 0.24 |
| 12-20 00:23 | +10 stop | SOL | UP | 0.65 | open |  |
| 12-20 00:23 | +10 | SOL | UP | 0.66 | open |  |
| 12-20 00:23 | +5 | SOL | UP | 0.66 | 0.71 | 0.19 |
| 12-20 00:22 | +10 stop | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-20 00:22 | +20 | SOL | UP | 0.57 | open |  |
| 12-20 00:22 | +15 | SOL | UP | 0.57 | open |  |
| 12-20 00:22 | +10 | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-20 00:22 | +5 | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-20 00:22 | +10 stop | HYPE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-20 00:22 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-20 00:22 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-20 00:22 | +5 | HYPE | DOWN | 0.65 | open |  |
| 12-20 00:22 | +10 stop | ETH | UP | 0.61 | open |  |
| 12-20 00:22 | +15 | ETH | UP | 0.63 | open |  |
| 12-20 00:22 | +10 | ETH | UP | 0.63 | open |  |
| 12-20 00:22 | +5 | ETH | UP | 0.62 | 0.69 | 0.38 |
| 12-20 00:22 | +10 stop | BTC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-20 00:22 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-20 00:22 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-20 00:22 | +10 | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-20 00:22 | +5 | BTC | DOWN | 0.59 | 0.65 | 0.27 |
| 12-20 00:22 | +15 | NEAR | UP | 0.57 | open |  |
| 12-20 00:22 | +10 stop | BNB | UP | 0.55 | 0.32 | -2.64 |
| 12-20 00:21 | +10 | NEAR | UP | 0.67 | open |  |
| 12-20 00:21 | +5 | NEAR | UP | 0.67 | open |  |
| 12-20 00:21 | +10 stop | ZEC | DOWN | 0.56 | 0.73 | 1.38 |
| 12-20 00:21 | +5 | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-20 00:21 | +10 stop | NEAR | UP | 0.66 | 0.50 | -1.92 |
| 12-20 00:21 | +10 stop | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-20 00:21 | +10 | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-20 00:21 | +5 | XRP | DOWN | 0.65 | 0.78 | 1.01 |
| 12-20 00:21 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-20 00:21 | +10 stop | ETH | UP | 0.61 | 0.77 | 1.30 |
| 12-20 00:21 | +20 | ETH | UP | 0.61 | open |  |
