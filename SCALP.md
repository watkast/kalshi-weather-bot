# Range-Scalp Bot

*Updated Thu Dec 24 04:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98368 | 85832 | 12536 (252) | 6 | $-26347.94 | -4.3% |
| **+10¢** | 72794 | 58115 | 14679 (308) | 9 | $-25006.51 | -5.5% |
| **+15¢** | 60949 | 45163 | 15786 (392) | 8 | $-22350.62 | -5.8% |
| **+20¢** | 54191 | 37587 | 16604 (486) | 9 | $-20124.88 | -5.9% |
| **+10¢ (15¢ stop)** | 118619 | 118276 | 343 (203) | 3 | $-42613.06 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 04:55 | +5 | DOGE | UP | 0.62 | open |  |
| 12-24 04:54 | +10 stop | SOL | UP | 0.70 | open |  |
| 12-24 04:54 | +10 stop | HYPE | UP | 0.63 | open |  |
| 12-24 04:54 | +10 stop | DOGE | UP | 0.61 | open |  |
| 12-24 04:54 | +5 | DOGE | UP | 0.61 | 0.70 | 0.58 |
| 12-24 04:53 | +10 stop | BNB | UP | 0.54 | 0.67 | 0.96 |
| 12-24 04:53 | +10 stop | ETH | DOWN | 0.48 | 0.64 | 1.25 |
| 12-24 04:53 | +10 stop | SOL | DOWN | 0.70 | 0.44 | -2.93 |
| 12-24 04:53 | +10 | SOL | DOWN | 0.70 | open |  |
| 12-24 04:53 | +5 | SOL | DOWN | 0.70 | open |  |
| 12-24 04:53 | +10 stop | HYPE | UP | 0.48 | 0.64 | 1.25 |
| 12-24 04:53 | +10 stop | BTC | UP | 0.68 | 0.84 | 1.34 |
| 12-24 04:52 | +10 stop | BNB | UP | 0.59 | 0.44 | -1.85 |
| 12-24 04:52 | +5 | BNB | UP | 0.57 | 0.67 | 0.66 |
| 12-24 04:52 | +5 | SOL | DOWN | 0.59 | 0.64 | 0.16 |
| 12-24 04:51 | +10 stop | ETH | DOWN | 0.67 | 0.51 | -1.94 |
| 12-24 04:51 | +20 | ETH | DOWN | 0.67 | open |  |
| 12-24 04:51 | +15 | ETH | DOWN | 0.67 | open |  |
| 12-24 04:51 | +10 | ETH | DOWN | 0.67 | open |  |
| 12-24 04:51 | +5 | ETH | DOWN | 0.67 | open |  |
| 12-24 04:51 | +10 stop | SOL | DOWN | 0.51 | 0.64 | 0.95 |
| 12-24 04:51 | +20 | SOL | DOWN | 0.51 | open |  |
| 12-24 04:51 | +10 | SOL | DOWN | 0.51 | 0.64 | 0.95 |
| 12-24 04:51 | +5 | SOL | DOWN | 0.51 | 0.56 | 0.14 |
| 12-24 04:51 | +15 | XRP | DOWN | 0.47 | 0.63 | 1.25 |
| 12-24 04:51 | +5 | XRP | DOWN | 0.47 | 0.63 | 1.25 |
| 12-24 04:51 | +10 stop | BNB | DOWN | 0.60 | 0.42 | -2.15 |
| 12-24 04:51 | +15 | BNB | DOWN | 0.60 | open |  |
| 12-24 04:51 | +10 | BNB | DOWN | 0.60 | open |  |
| 12-24 04:51 | +5 | BNB | DOWN | 0.60 | 0.69 | 0.58 |
| 12-24 04:50 | +10 stop | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-24 04:50 | +5 | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-24 04:50 | +10 stop | ZEC | UP | 0.52 | 0.72 | 1.67 |
| 12-24 04:49 | +10 stop | XRP | DOWN | 0.71 | 0.43 | -3.13 |
| 12-24 04:49 | +10 | XRP | DOWN | 0.71 | open |  |
| 12-24 04:49 | +5 | DOGE | UP | 0.46 | 0.54 | 0.44 |
| 12-24 04:49 | +10 stop | ZEC | DOWN | 0.63 | 0.40 | -2.64 |
| 12-24 04:49 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-24 04:48 | +5 | BNB | DOWN | 0.60 | 0.65 | 0.17 |
| 12-24 04:48 | +5 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
