# Range-Scalp Bot

*Updated Mon Dec 28 20:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104915 | 91553 | 13362 (273) | 9 | $-28039.14 | -4.2% |
| **+10¢** | 77551 | 61890 | 15661 (334) | 9 | $-26767.40 | -5.5% |
| **+15¢** | 64855 | 48023 | 16832 (418) | 9 | $-23964.02 | -5.9% |
| **+20¢** | 57723 | 40013 | 17710 (519) | 9 | $-21553.85 | -6.0% |
| **+10¢ (15¢ stop)** | 126239 | 125870 | 369 (221) | 0 | $-44625.69 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 20:23 | +10 stop | BTC | UP | 0.63 | 0.75 | 0.89 |
| 12-28 20:22 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-28 20:22 | +10 stop | BTC | DOWN | 0.60 | 0.41 | -2.24 |
| 12-28 20:22 | +10 stop | ETH | UP | 0.61 | 0.88 | 2.45 |
| 12-28 20:22 | +10 stop | BTC | UP | 0.40 | 0.54 | 1.05 |
| 12-28 20:21 | +10 stop | SOL | UP | 0.51 | 0.62 | 0.75 |
| 12-28 20:21 | +10 stop | DOGE | UP | 0.71 | 0.56 | -1.83 |
| 12-28 20:20 | +10 stop | XRP | UP | 0.70 | 0.84 | 1.18 |
| 12-28 20:20 | +10 stop | BNB | UP | 0.67 | 0.82 | 1.23 |
| 12-28 20:20 | +10 stop | BTC | DOWN | 0.66 | 0.37 | -3.23 |
| 12-28 20:20 | +10 | BTC | DOWN | 0.66 | open |  |
| 12-28 20:20 | +5 | BTC | DOWN | 0.66 | open |  |
| 12-28 20:20 | +10 stop | HYPE | DOWN | 0.67 | 0.43 | -2.74 |
| 12-28 20:20 | +10 | HYPE | DOWN | 0.67 | open |  |
| 12-28 20:19 | +10 stop | ZEC | UP | 0.61 | 0.73 | 0.89 |
| 12-28 20:18 | +10 stop | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-28 20:18 | +10 | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-28 20:18 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-28 20:17 | +5 | HYPE | DOWN | 0.70 | open |  |
| 12-28 20:17 | +5 | NEAR | DOWN | 0.57 | open |  |
| 12-28 20:17 | +10 stop | DOGE | DOWN | 0.58 | 0.42 | -1.96 |
| 12-28 20:17 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-28 20:17 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-28 20:17 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-28 20:17 | +5 | DOGE | DOWN | 0.58 | open |  |
| 12-28 20:16 | +10 stop | NEAR | DOWN | 0.52 | 0.31 | -2.43 |
| 12-28 20:16 | +20 | NEAR | DOWN | 0.53 | open |  |
| 12-28 20:16 | +15 | NEAR | DOWN | 0.53 | open |  |
| 12-28 20:16 | +10 | NEAR | DOWN | 0.53 | open |  |
| 12-28 20:16 | +5 | NEAR | DOWN | 0.53 | 0.61 | 0.45 |
| 12-28 20:16 | +10 stop | HYPE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-28 20:16 | +20 | HYPE | DOWN | 0.57 | open |  |
| 12-28 20:16 | +15 | HYPE | DOWN | 0.57 | open |  |
| 12-28 20:16 | +10 | HYPE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-28 20:16 | +5 | HYPE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-28 20:15 | +10 stop | BNB | DOWN | 0.63 | 0.48 | -1.85 |
| 12-28 20:15 | +20 | BNB | DOWN | 0.63 | open |  |
| 12-28 20:15 | +15 | BNB | DOWN | 0.63 | open |  |
| 12-28 20:15 | +10 | BNB | DOWN | 0.63 | open |  |
| 12-28 20:15 | +5 | BNB | DOWN | 0.63 | open |  |
