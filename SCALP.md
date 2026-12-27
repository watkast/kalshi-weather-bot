# Range-Scalp Bot

*Updated Sun Dec 27 10:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103015 | 89907 | 13108 (270) | 6 | $-27402.53 | -4.2% |
| **+10¢** | 76138 | 60766 | 15372 (329) | 7 | $-26214.16 | -5.5% |
| **+15¢** | 63679 | 47164 | 16515 (413) | 9 | $-23418.69 | -5.9% |
| **+20¢** | 56651 | 39269 | 17382 (513) | 9 | $-21105.50 | -5.9% |
| **+10¢ (15¢ stop)** | 123944 | 123578 | 366 (219) | 5 | $-44088.26 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 10:34 | +5 | BTC | DOWN | 0.65 | open |  |
| 12-27 10:34 | +5 | SOL | UP | 0.61 | open |  |
| 12-27 10:34 | +5 | XRP | UP | 0.62 | open |  |
| 12-27 10:34 | +5 | ZEC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-27 10:33 | +10 stop | BNB | DOWN | 0.66 | open |  |
| 12-27 10:33 | +10 stop | NEAR | DOWN | 0.53 | open |  |
| 12-27 10:33 | +10 stop | HYPE | DOWN | 0.58 | open |  |
| 12-27 10:33 | +20 | HYPE | DOWN | 0.58 | open |  |
| 12-27 10:33 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-27 10:33 | +10 | HYPE | DOWN | 0.58 | open |  |
| 12-27 10:33 | +5 | HYPE | DOWN | 0.58 | open |  |
| 12-27 10:32 | +10 stop | BTC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-27 10:32 | +5 | BTC | DOWN | 0.55 | 0.63 | 0.45 |
| 12-27 10:32 | +10 stop | ETH | DOWN | 0.62 | open |  |
| 12-27 10:32 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-27 10:32 | +15 | ETH | DOWN | 0.62 | open |  |
| 12-27 10:32 | +10 | ETH | DOWN | 0.62 | open |  |
| 12-27 10:32 | +5 | ETH | DOWN | 0.62 | 0.70 | 0.48 |
| 12-27 10:32 | +5 | XRP | UP | 0.58 | 0.66 | 0.46 |
| 12-27 10:32 | +10 stop | ZEC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-27 10:32 | +10 | ZEC | DOWN | 0.56 | 0.67 | 0.76 |
| 12-27 10:32 | +5 | ZEC | DOWN | 0.56 | 0.62 | 0.25 |
| 12-27 10:32 | +5 | SOL | UP | 0.61 | 0.68 | 0.37 |
| 12-27 10:31 | +5 | BTC | UP | 0.46 | 0.63 | 1.35 |
| 12-27 10:31 | +10 stop | DOGE | UP | 0.51 | 0.65 | 1.06 |
| 12-27 10:31 | +20 | DOGE | UP | 0.51 | open |  |
| 12-27 10:31 | +15 | DOGE | UP | 0.51 | open |  |
| 12-27 10:31 | +10 | DOGE | UP | 0.51 | 0.65 | 1.06 |
| 12-27 10:31 | +5 | DOGE | UP | 0.51 | 0.65 | 1.06 |
| 12-27 10:31 | +10 stop | ZEC | UP | 0.46 | 0.60 | 1.05 |
| 12-27 10:31 | +20 | ZEC | UP | 0.46 | open |  |
| 12-27 10:31 | +15 | ZEC | UP | 0.48 | open |  |
| 12-27 10:31 | +10 | ZEC | UP | 0.47 | 0.60 | 0.95 |
| 12-27 10:31 | +5 | ZEC | UP | 0.47 | 0.60 | 0.95 |
| 12-27 10:30 | +10 stop | BNB | UP | 0.64 | 0.49 | -1.85 |
| 12-27 10:30 | +20 | BNB | UP | 0.62 | open |  |
| 12-27 10:30 | +15 | BNB | UP | 0.62 | open |  |
| 12-27 10:30 | +10 | BNB | UP | 0.62 | open |  |
| 12-27 10:30 | +5 | BNB | UP | 0.62 | open |  |
| 12-27 10:30 | +10 stop | BTC | UP | 0.61 | 0.43 | -2.15 |
