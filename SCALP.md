# Range-Scalp Bot

*Updated Wed Dec 23 22:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97839 | 85341 | 12498 (251) | 0 | $-26414.31 | -4.3% |
| **+10¢** | 72416 | 57789 | 14627 (307) | 0 | $-25072.75 | -5.5% |
| **+15¢** | 60626 | 44898 | 15728 (391) | 0 | $-22432.43 | -5.9% |
| **+20¢** | 53914 | 37372 | 16542 (483) | 0 | $-20219.62 | -6.0% |
| **+10¢ (15¢ stop)** | 118031 | 117689 | 342 (203) | 0 | $-42470.38 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 22:01 | +10 stop | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-23 22:01 | +20 | HYPE | UP | 0.71 | 0.96 | 2.28 |
| 12-23 22:01 | +15 | HYPE | UP | 0.71 | 0.86 | 1.26 |
| 12-23 22:01 | +10 | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-23 22:01 | +5 | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-23 21:57 | +10 stop | BTC | UP | 0.70 | 0.87 | 1.47 |
| 12-23 21:57 | +10 stop | ETH | DOWN | 0.56 | 0.40 | -1.95 |
| 12-23 21:57 | +10 stop | XRP | DOWN | 0.48 | 0.60 | 0.85 |
| 12-23 21:57 | +10 stop | DOGE | DOWN | 0.70 | 0.92 | 1.95 |
| 12-23 21:57 | +10 stop | ETH | UP | 0.40 | 0.64 | 2.06 |
| 12-23 21:56 | +10 stop | NEAR | UP | 0.58 | 0.34 | -2.74 |
| 12-23 21:55 | +10 stop | ETH | UP | 0.47 | 0.57 | 0.64 |
| 12-23 21:55 | +10 stop | XRP | UP | 0.48 | 0.60 | 0.85 |
| 12-23 21:55 | +10 stop | BTC | UP | 0.71 | 0.55 | -1.93 |
| 12-23 21:55 | +20 | BTC | UP | 0.71 | 0.99 | 2.65 |
| 12-23 21:55 | +15 | BTC | UP | 0.71 | 0.87 | 1.37 |
| 12-23 21:55 | +10 | BTC | UP | 0.70 | 0.87 | 1.47 |
| 12-23 21:55 | +10 stop | SOL | UP | 0.68 | 0.80 | 0.92 |
| 12-23 21:55 | +5 | SOL | UP | 0.68 | 0.80 | 0.92 |
| 12-23 21:55 | +10 stop | ZEC | UP | 0.61 | 0.76 | 1.20 |
| 12-23 21:54 | +10 stop | ETH | UP | 0.59 | 0.41 | -2.14 |
| 12-23 21:54 | +10 stop | NEAR | DOWN | 0.56 | 0.35 | -2.44 |
| 12-23 21:54 | +10 stop | ZEC | UP | 0.51 | 0.65 | 1.06 |
| 12-23 21:54 | +5 | SOL | UP | 0.60 | 0.66 | 0.27 |
| 12-23 21:53 | +10 stop | HYPE | DOWN | 0.47 | 0.65 | 1.46 |
| 12-23 21:53 | +10 | HYPE | DOWN | 0.47 | 0.65 | 1.46 |
| 12-23 21:53 | +5 | HYPE | DOWN | 0.47 | 0.65 | 1.46 |
| 12-23 21:52 | +10 stop | BTC | UP | 0.57 | 0.71 | 1.07 |
| 12-23 21:52 | +20 | BTC | UP | 0.57 | 0.77 | 1.69 |
| 12-23 21:52 | +15 | BTC | UP | 0.57 | 0.75 | 1.48 |
| 12-23 21:52 | +10 | BTC | UP | 0.57 | 0.71 | 1.07 |
| 12-23 21:52 | +10 stop | DOGE | UP | 0.70 | 0.44 | -2.93 |
| 12-23 21:52 | +20 | DOGE | UP | 0.70 | no | -7.15 |
| 12-23 21:52 | +15 | DOGE | UP | 0.70 | no | -7.15 |
| 12-23 21:52 | +10 | DOGE | UP | 0.70 | no | -7.15 |
| 12-23 21:52 | +5 | DOGE | UP | 0.70 | no | -7.15 |
| 12-23 21:52 | +10 stop | ETH | UP | 0.58 | 0.68 | 0.66 |
| 12-23 21:52 | +10 stop | ETH | UP | 0.57 | 0.67 | 0.66 |
| 12-23 21:52 | +10 stop | NEAR | UP | 0.71 | 0.47 | -2.73 |
| 12-23 21:51 | +10 stop | XRP | UP | 0.63 | 0.41 | -2.54 |
