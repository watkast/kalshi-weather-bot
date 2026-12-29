# Range-Scalp Bot

*Updated Tue Dec 29 23:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106163 | 92620 | 13543 (281) | 6 | $-28475.66 | -4.3% |
| **+10¢** | 78477 | 62602 | 15875 (350) | 5 | $-27151.37 | -5.5% |
| **+15¢** | 65624 | 48559 | 17065 (438) | 7 | $-24363.42 | -5.9% |
| **+20¢** | 58413 | 40465 | 17948 (539) | 7 | $-21893.34 | -6.0% |
| **+10¢ (15¢ stop)** | 127747 | 127366 | 381 (229) | 5 | $-45271.28 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 23:53 | +10 stop | HYPE | UP | 0.53 | open |  |
| 12-29 23:53 | +5 | HYPE | UP | 0.53 | open |  |
| 12-29 23:53 | +10 stop | SOL | DOWN | 0.67 | open |  |
| 12-29 23:53 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-29 23:53 | +10 stop | ZEC | DOWN | 0.67 | open |  |
| 12-29 23:52 | +10 stop | BNB | UP | 0.62 | open |  |
| 12-29 23:52 | +10 stop | ZEC | UP | 0.41 | 0.55 | 1.05 |
| 12-29 23:52 | +5 | SOL | UP | 0.38 | 0.54 | 1.25 |
| 12-29 23:52 | +5 | XRP | DOWN | 0.70 | open |  |
| 12-29 23:52 | +10 stop | BTC | DOWN | 0.69 | open |  |
| 12-29 23:51 | +5 | SOL | UP | 0.59 | 0.64 | 0.16 |
| 12-29 23:51 | +10 stop | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-29 23:51 | +10 stop | BTC | UP | 0.60 | 0.42 | -2.15 |
| 12-29 23:51 | +10 | BTC | UP | 0.60 | open |  |
| 12-29 23:51 | +5 | BTC | UP | 0.60 | open |  |
| 12-29 23:51 | +10 stop | XRP | UP | 0.43 | 0.54 | 0.74 |
| 12-29 23:51 | +10 stop | ZEC | DOWN | 0.58 | 0.42 | -2.01 |
| 12-29 23:51 | +10 | ZEC | DOWN | 0.58 | 0.71 | 0.92 |
| 12-29 23:51 | +5 | ZEC | DOWN | 0.58 | 0.66 | 0.41 |
| 12-29 23:50 | +10 stop | DOGE | UP | 0.62 | 0.47 | -1.85 |
| 12-29 23:50 | +10 stop | ETH | UP | 0.58 | 0.41 | -2.05 |
| 12-29 23:50 | +15 | ETH | UP | 0.58 | open |  |
| 12-29 23:50 | +10 | ETH | UP | 0.58 | open |  |
| 12-29 23:49 | +10 stop | BNB | UP | 0.62 | 0.42 | -2.35 |
| 12-29 23:49 | +10 stop | DOGE | UP | 0.57 | 0.38 | -2.25 |
| 12-29 23:48 | +10 stop | SOL | UP | 0.65 | 0.36 | -3.23 |
| 12-29 23:48 | +20 | SOL | UP | 0.65 | open |  |
| 12-29 23:48 | +15 | SOL | UP | 0.65 | open |  |
| 12-29 23:48 | +10 | SOL | UP | 0.65 | open |  |
| 12-29 23:48 | +5 | SOL | UP | 0.65 | 0.70 | 0.19 |
| 12-29 23:47 | +10 stop | HYPE | UP | 0.69 | 0.50 | -2.23 |
| 12-29 23:47 | +5 | BTC | UP | 0.64 | 0.71 | 0.38 |
| 12-29 23:47 | +10 stop | ZEC | UP | 0.64 | 0.47 | -2.05 |
| 12-29 23:47 | +5 | ETH | UP | 0.59 | open |  |
| 12-29 23:46 | +10 stop | BTC | UP | 0.62 | 0.47 | -1.85 |
| 12-29 23:46 | +20 | BTC | UP | 0.62 | open |  |
| 12-29 23:46 | +15 | BTC | UP | 0.62 | open |  |
| 12-29 23:46 | +10 | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-29 23:46 | +5 | BTC | UP | 0.62 | 0.67 | 0.17 |
| 12-29 23:46 | +5 | NEAR | DOWN | 0.64 | 0.70 | 0.28 |
