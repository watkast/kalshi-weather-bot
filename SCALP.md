# Range-Scalp Bot

*Updated Fri Dec 18 20:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90480 | 78936 | 11544 (233) | 6 | $-24244.42 | -4.3% |
| **+10¢** | 67088 | 53585 | 13503 (290) | 8 | $-22801.93 | -5.4% |
| **+15¢** | 56170 | 41640 | 14530 (368) | 8 | $-20451.40 | -5.8% |
| **+20¢** | 49977 | 34703 | 15274 (451) | 8 | $-18326.57 | -5.8% |
| **+10¢ (15¢ stop)** | 109453 | 109146 | 307 (187) | 2 | $-39702.67 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 20:58 | +10 stop | BNB | UP | 0.64 | open |  |
| 12-18 20:58 | +10 stop | ETH | UP | 0.42 | 0.54 | 0.84 |
| 12-18 20:58 | +5 | ETH | UP | 0.42 | 0.54 | 0.84 |
| 12-18 20:58 | +10 stop | NEAR | DOWN | 0.60 | open |  |
| 12-18 20:57 | +10 stop | BNB | DOWN | 0.46 | 0.66 | 1.66 |
| 12-18 20:57 | +10 stop | NEAR | DOWN | 0.57 | 0.42 | -1.86 |
| 12-18 20:56 | +10 stop | BNB | UP | 0.58 | 0.43 | -1.86 |
| 12-18 20:56 | +10 stop | ETH | DOWN | 0.64 | 0.46 | -2.15 |
| 12-18 20:56 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-18 20:56 | +5 | ETH | DOWN | 0.65 | 0.70 | 0.19 |
| 12-18 20:55 | +5 | ZEC | DOWN | 0.53 | 0.60 | 0.35 |
| 12-18 20:55 | +5 | ZEC | DOWN | 0.51 | 0.62 | 0.75 |
| 12-18 20:54 | +10 stop | BNB | DOWN | 0.63 | 0.47 | -1.95 |
| 12-18 20:54 | +10 stop | BTC | UP | 0.69 | 0.80 | 0.83 |
| 12-18 20:54 | +10 stop | ZEC | DOWN | 0.59 | 0.35 | -2.73 |
| 12-18 20:53 | +10 stop | DOGE | UP | 0.70 | 0.83 | 1.05 |
| 12-18 20:53 | +10 stop | XRP | UP | 0.66 | 0.77 | 0.81 |
| 12-18 20:53 | +5 | ZEC | DOWN | 0.56 | 0.63 | 0.35 |
| 12-18 20:53 | +10 stop | SOL | DOWN | 0.63 | 0.43 | -2.35 |
| 12-18 20:53 | +10 | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-18 20:53 | +5 | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-18 20:52 | +10 stop | BNB | DOWN | 0.71 | 0.54 | -2.03 |
| 12-18 20:52 | +20 | BNB | DOWN | 0.71 | open |  |
| 12-18 20:52 | +15 | BNB | DOWN | 0.71 | open |  |
| 12-18 20:52 | +10 | BNB | DOWN | 0.71 | open |  |
| 12-18 20:52 | +5 | BNB | DOWN | 0.71 | open |  |
| 12-18 20:52 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-18 20:51 | +15 | ETH | DOWN | 0.71 | open |  |
| 12-18 20:51 | +10 stop | DOGE | UP | 0.55 | 0.65 | 0.66 |
| 12-18 20:51 | +10 stop | BTC | UP | 0.50 | 0.68 | 1.46 |
| 12-18 20:51 | +5 | SOL | DOWN | 0.60 | 0.71 | 0.78 |
| 12-18 20:51 | +10 stop | HYPE | DOWN | 0.61 | 0.22 | -4.20 |
| 12-18 20:51 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-18 20:51 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-18 20:51 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-18 20:51 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-18 20:50 | +10 stop | SOL | DOWN | 0.59 | 0.71 | 0.88 |
| 12-18 20:50 | +20 | SOL | DOWN | 0.59 | 0.94 | 3.34 |
| 12-18 20:50 | +15 | SOL | DOWN | 0.59 | 0.75 | 1.29 |
| 12-18 20:50 | +10 | SOL | DOWN | 0.59 | 0.71 | 0.88 |
