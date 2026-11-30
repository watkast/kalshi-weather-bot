# Range-Scalp Bot

*Updated Mon Nov 30 01:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76016 | 66285 | 9731 (172) | 5 | $-20719.07 | -4.3% |
| **+10¢** | 56615 | 45262 | 11353 (219) | 9 | $-19292.68 | -5.4% |
| **+15¢** | 47412 | 35192 | 12220 (278) | 9 | $-17282.91 | -5.8% |
| **+20¢** | 42192 | 29337 | 12855 (347) | 9 | $-15586.15 | -5.9% |
| **+10¢ (15¢ stop)** | 92576 | 92352 | 224 (136) | 6 | $-34329.76 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 01:22 | +10 stop | SOL | DOWN | 0.53 | open |  |
| 11-30 01:22 | +15 | SOL | DOWN | 0.53 | open |  |
| 11-30 01:22 | +10 | SOL | DOWN | 0.53 | open |  |
| 11-30 01:22 | +5 | SOL | DOWN | 0.53 | 0.58 | 0.15 |
| 11-30 01:22 | +10 stop | BNB | DOWN | 0.58 | open |  |
| 11-30 01:22 | +5 | DOGE | DOWN | 0.52 | 0.61 | 0.55 |
| 11-30 01:22 | +10 stop | ZEC | DOWN | 0.68 | open |  |
| 11-30 01:22 | +5 | ZEC | DOWN | 0.66 | open |  |
| 11-30 01:22 | +10 stop | HYPE | DOWN | 0.70 | 0.54 | -1.93 |
| 11-30 01:22 | +20 | HYPE | DOWN | 0.70 | open |  |
| 11-30 01:22 | +15 | HYPE | DOWN | 0.70 | open |  |
| 11-30 01:22 | +10 | HYPE | DOWN | 0.70 | open |  |
| 11-30 01:22 | +5 | HYPE | DOWN | 0.69 | open |  |
| 11-30 01:21 | +10 stop | XRP | DOWN | 0.69 | open |  |
| 11-30 01:21 | +10 stop | NEAR | UP | 0.44 | 0.54 | 0.64 |
| 11-30 01:21 | +20 | NEAR | UP | 0.44 | open |  |
| 11-30 01:21 | +15 | NEAR | UP | 0.45 | open |  |
| 11-30 01:21 | +10 | NEAR | UP | 0.45 | open |  |
| 11-30 01:21 | +5 | NEAR | UP | 0.45 | 0.54 | 0.54 |
| 11-30 01:21 | +10 stop | BTC | UP | 0.51 | open |  |
| 11-30 01:21 | +20 | BTC | UP | 0.51 | open |  |
| 11-30 01:21 | +15 | BTC | UP | 0.51 | open |  |
| 11-30 01:21 | +10 | BTC | UP | 0.52 | open |  |
| 11-30 01:21 | +5 | BTC | UP | 0.52 | 0.60 | 0.45 |
| 11-30 01:21 | +5 | BNB | UP | 0.53 | open |  |
| 11-30 01:21 | +10 stop | DOGE | UP | 0.50 | open |  |
| 11-30 01:21 | +20 | DOGE | UP | 0.50 | open |  |
| 11-30 01:21 | +15 | DOGE | UP | 0.50 | open |  |
| 11-30 01:21 | +10 | DOGE | UP | 0.50 | open |  |
| 11-30 01:21 | +5 | DOGE | UP | 0.50 | 0.56 | 0.24 |
| 11-30 01:21 | +5 | ZEC | UP | 0.56 | 0.66 | 0.66 |
| 11-30 01:20 | +5 | XRP | UP | 0.66 | open |  |
| 11-30 01:20 | +5 | ETH | UP | 0.69 | open |  |
| 11-30 01:18 | +10 stop | SOL | UP | 0.71 | 0.81 | 0.74 |
| 11-30 01:18 | +20 | SOL | UP | 0.71 | open |  |
| 11-30 01:17 | +10 stop | BNB | UP | 0.68 | 0.51 | -2.04 |
| 11-30 01:17 | +20 | BNB | UP | 0.68 | open |  |
| 11-30 01:17 | +15 | BNB | UP | 0.68 | open |  |
| 11-30 01:17 | +10 | BNB | UP | 0.68 | open |  |
| 11-30 01:17 | +5 | BNB | UP | 0.68 | 0.75 | 0.40 |
