# Range-Scalp Bot

*Updated Fri Jan 01 04:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109198 | 95254 | 13944 (291) | 1 | $-29370.56 | -4.3% |
| **+10¢** | 80719 | 64377 | 16342 (362) | 1 | $-27998.49 | -5.5% |
| **+15¢** | 67477 | 49904 | 17573 (457) | 2 | $-25199.72 | -6.0% |
| **+20¢** | 60037 | 41566 | 18471 (560) | 4 | $-22605.25 | -6.0% |
| **+10¢ (15¢ stop)** | 131264 | 130868 | 396 (239) | 1 | $-46387.61 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 04:35 | +10 stop | ZEC | DOWN | 0.63 | 0.45 | -2.15 |
| 01-01 04:35 | +10 stop | SOL | DOWN | 0.68 | open |  |
| 01-01 04:35 | +5 | SOL | DOWN | 0.68 | 0.77 | 0.61 |
| 01-01 04:34 | +10 stop | HYPE | DOWN | 0.67 | 0.82 | 1.24 |
| 01-01 04:34 | +10 | HYPE | DOWN | 0.67 | 0.82 | 1.24 |
| 01-01 04:34 | +5 | HYPE | DOWN | 0.67 | 0.73 | 0.31 |
| 01-01 04:33 | +10 stop | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 01-01 04:33 | +10 stop | BNB | DOWN | 0.65 | 0.78 | 1.01 |
| 01-01 04:33 | +20 | BNB | DOWN | 0.65 | open |  |
| 01-01 04:33 | +15 | BNB | DOWN | 0.65 | 0.80 | 1.22 |
| 01-01 04:33 | +10 | BNB | DOWN | 0.65 | 0.78 | 1.01 |
| 01-01 04:33 | +5 | BNB | DOWN | 0.65 | 0.72 | 0.39 |
| 01-01 04:33 | +10 stop | HYPE | UP | 0.37 | 0.57 | 1.65 |
| 01-01 04:33 | +10 | HYPE | UP | 0.38 | 0.57 | 1.56 |
| 01-01 04:33 | +5 | HYPE | UP | 0.38 | 0.57 | 1.56 |
| 01-01 04:32 | +10 stop | ZEC | UP | 0.63 | 0.43 | -2.35 |
| 01-01 04:32 | +20 | ZEC | UP | 0.63 | open |  |
| 01-01 04:32 | +15 | ZEC | UP | 0.62 | open |  |
| 01-01 04:32 | +10 | ZEC | UP | 0.62 | open |  |
| 01-01 04:32 | +5 | ZEC | UP | 0.62 | open |  |
| 01-01 04:32 | +10 stop | SOL | UP | 0.65 | 0.42 | -2.64 |
| 01-01 04:31 | +10 stop | ETH | DOWN | 0.54 | 0.71 | 1.37 |
| 01-01 04:31 | +20 | ETH | DOWN | 0.53 | 0.77 | 2.09 |
| 01-01 04:31 | +15 | ETH | DOWN | 0.54 | 0.71 | 1.37 |
| 01-01 04:31 | +10 | ETH | DOWN | 0.53 | 0.63 | 0.65 |
| 01-01 04:31 | +5 | ETH | DOWN | 0.53 | 0.60 | 0.35 |
| 01-01 04:31 | +10 stop | HYPE | UP | 0.63 | 0.75 | 0.89 |
| 01-01 04:31 | +20 | HYPE | UP | 0.63 | open |  |
| 01-01 04:31 | +15 | HYPE | UP | 0.63 | open |  |
| 01-01 04:31 | +10 | HYPE | UP | 0.63 | 0.75 | 0.89 |
| 01-01 04:31 | +5 | HYPE | UP | 0.63 | 0.75 | 0.89 |
| 01-01 04:31 | +10 stop | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 01-01 04:31 | +20 | BTC | DOWN | 0.67 | 0.87 | 1.76 |
| 01-01 04:31 | +15 | BTC | DOWN | 0.67 | 0.82 | 1.23 |
| 01-01 04:31 | +10 | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 01-01 04:31 | +5 | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 01-01 04:31 | +10 stop | DOGE | DOWN | 0.64 | 0.47 | -2.05 |
| 01-01 04:31 | +20 | DOGE | DOWN | 0.64 | 0.84 | 1.73 |
| 01-01 04:31 | +15 | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 01-01 04:31 | +10 | DOGE | DOWN | 0.64 | 0.76 | 0.90 |
