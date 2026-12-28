# Range-Scalp Bot

*Updated Mon Dec 28 07:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104431 | 91142 | 13289 (271) | 5 | $-27831.86 | -4.2% |
| **+10¢** | 77199 | 61619 | 15580 (330) | 5 | $-26581.68 | -5.5% |
| **+15¢** | 64570 | 47830 | 16740 (414) | 6 | $-23722.11 | -5.9% |
| **+20¢** | 57470 | 39855 | 17615 (514) | 6 | $-21328.71 | -5.9% |
| **+10¢ (15¢ stop)** | 125669 | 125302 | 367 (219) | 0 | $-44516.53 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 07:54 | +10 stop | BTC | UP | 0.68 | 0.79 | 0.82 |
| 12-28 07:52 | +10 stop | NEAR | DOWN | 0.56 | 0.68 | 0.86 |
| 12-28 07:52 | +10 stop | ETH | UP | 0.61 | 0.76 | 1.20 |
| 12-28 07:52 | +10 stop | ZEC | UP | 0.55 | 0.69 | 1.07 |
| 12-28 07:51 | +10 stop | ETH | UP | 0.53 | 0.64 | 0.75 |
| 12-28 07:51 | +10 stop | HYPE | UP | 0.56 | 0.66 | 0.66 |
| 12-28 07:50 | +10 stop | NEAR | DOWN | 0.65 | 0.49 | -1.94 |
| 12-28 07:49 | +10 stop | BTC | UP | 0.61 | 0.72 | 0.78 |
| 12-28 07:48 | +5 | SOL | UP | 0.68 | 0.73 | 0.20 |
| 12-28 07:48 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-28 07:47 | +10 stop | DOGE | UP | 0.54 | 0.67 | 0.96 |
| 12-28 07:47 | +10 stop | SOL | UP | 0.61 | 0.73 | 0.89 |
| 12-28 07:47 | +20 | SOL | UP | 0.61 | 0.85 | 2.14 |
| 12-28 07:47 | +15 | SOL | UP | 0.61 | 0.77 | 1.30 |
| 12-28 07:47 | +10 | SOL | UP | 0.61 | 0.73 | 0.89 |
| 12-28 07:47 | +5 | SOL | UP | 0.61 | 0.66 | 0.17 |
| 12-28 07:47 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-28 07:47 | +10 stop | ETH | DOWN | 0.63 | 0.44 | -2.25 |
| 12-28 07:47 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-28 07:47 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-28 07:47 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-28 07:47 | +5 | ETH | DOWN | 0.63 | open |  |
| 12-28 07:47 | +10 stop | NEAR | DOWN | 0.58 | 0.43 | -1.86 |
| 12-28 07:47 | +20 | NEAR | DOWN | 0.58 | open |  |
| 12-28 07:47 | +15 | NEAR | DOWN | 0.58 | open |  |
| 12-28 07:47 | +10 | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 12-28 07:47 | +5 | NEAR | DOWN | 0.60 | 0.68 | 0.47 |
| 12-28 07:47 | +10 stop | HYPE | DOWN | 0.66 | 0.50 | -1.94 |
| 12-28 07:47 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-28 07:47 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-28 07:47 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-28 07:47 | +5 | HYPE | DOWN | 0.64 | open |  |
| 12-28 07:46 | +10 stop | XRP | UP | 0.69 | 0.79 | 0.73 |
| 12-28 07:46 | +20 | XRP | UP | 0.70 | 0.90 | 1.79 |
| 12-28 07:46 | +15 | XRP | UP | 0.70 | 0.90 | 1.79 |
| 12-28 07:46 | +10 | XRP | UP | 0.70 | 0.82 | 0.94 |
| 12-28 07:46 | +5 | XRP | UP | 0.70 | 0.77 | 0.42 |
| 12-28 07:46 | +10 stop | BTC | DOWN | 0.59 | 0.43 | -1.95 |
| 12-28 07:46 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-28 07:46 | +15 | BTC | DOWN | 0.59 | open |  |
