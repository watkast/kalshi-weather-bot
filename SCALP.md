# Range-Scalp Bot

*Updated Tue Dec 22 09:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95775 | 83547 | 12228 (251) | 0 | $-25711.44 | -4.3% |
| **+10¢** | 70924 | 56617 | 14307 (307) | 1 | $-24346.35 | -5.5% |
| **+15¢** | 59369 | 43979 | 15390 (391) | 1 | $-21806.87 | -5.9% |
| **+20¢** | 52790 | 36605 | 16185 (481) | 3 | $-19647.76 | -5.9% |
| **+10¢ (15¢ stop)** | 115631 | 115294 | 337 (202) | 0 | $-41774.73 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 09:08 | +10 stop | NEAR | UP | 0.70 | 0.86 | 1.34 |
| 12-22 09:08 | +10 stop | ETH | DOWN | 0.69 | 0.47 | -2.52 |
| 12-22 09:07 | +10 stop | SOL | DOWN | 0.52 | 0.36 | -1.95 |
| 12-22 09:06 | +10 stop | ZEC | UP | 0.66 | 0.79 | 1.02 |
| 12-22 09:06 | +5 | ZEC | UP | 0.68 | 0.79 | 0.82 |
| 12-22 09:06 | +10 stop | XRP | DOWN | 0.65 | 0.49 | -1.94 |
| 12-22 09:06 | +10 stop | ETH | DOWN | 0.66 | 0.45 | -2.44 |
| 12-22 09:06 | +5 | NEAR | UP | 0.70 | 0.77 | 0.42 |
| 12-22 09:06 | +10 stop | NEAR | UP | 0.71 | 0.53 | -2.13 |
| 12-22 09:05 | +10 stop | SOL | UP | 0.62 | 0.41 | -2.43 |
| 12-22 09:05 | +10 stop | DOGE | UP | 0.63 | 0.43 | -2.36 |
| 12-22 09:03 | +10 stop | DOGE | UP | 0.50 | 0.63 | 0.95 |
| 12-22 09:03 | +10 stop | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-22 09:03 | +10 stop | XRP | UP | 0.62 | 0.46 | -1.91 |
| 12-22 09:03 | +10 stop | HYPE | UP | 0.64 | 0.74 | 0.69 |
| 12-22 09:02 | +10 stop | ETH | DOWN | 0.64 | 0.47 | -2.05 |
| 12-22 09:01 | +10 stop | SOL | UP | 0.65 | 0.50 | -1.84 |
| 12-22 09:01 | +20 | SOL | UP | 0.65 | open |  |
| 12-22 09:01 | +15 | SOL | UP | 0.65 | 0.83 | 1.54 |
| 12-22 09:01 | +10 | SOL | UP | 0.65 | 0.79 | 1.12 |
| 12-22 09:01 | +5 | SOL | UP | 0.65 | 0.71 | 0.29 |
| 12-22 09:01 | +10 stop | ZEC | UP | 0.67 | 0.51 | -1.94 |
| 12-22 09:01 | +20 | ZEC | UP | 0.67 | 0.88 | 1.86 |
| 12-22 09:01 | +15 | ZEC | UP | 0.67 | 0.88 | 1.86 |
| 12-22 09:01 | +10 | ZEC | UP | 0.67 | 0.79 | 0.92 |
| 12-22 09:01 | +5 | ZEC | UP | 0.67 | 0.76 | 0.61 |
| 12-22 09:01 | +10 stop | NEAR | UP | 0.60 | 0.42 | -2.15 |
| 12-22 09:01 | +20 | NEAR | UP | 0.60 | 0.86 | 2.34 |
| 12-22 09:01 | +15 | NEAR | UP | 0.60 | 0.77 | 1.40 |
| 12-22 09:01 | +10 | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-22 09:01 | +5 | NEAR | UP | 0.60 | 0.68 | 0.47 |
| 12-22 09:01 | +10 stop | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-22 09:01 | +20 | BNB | UP | 0.65 | 0.85 | 1.75 |
| 12-22 09:01 | +15 | BNB | UP | 0.65 | 0.80 | 1.22 |
| 12-22 09:01 | +10 | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-22 09:01 | +5 | BNB | UP | 0.65 | 0.74 | 0.60 |
| 12-22 09:01 | +10 stop | XRP | UP | 0.69 | 0.53 | -1.93 |
| 12-22 09:01 | +20 | XRP | UP | 0.69 | open |  |
| 12-22 09:01 | +15 | XRP | UP | 0.69 | open |  |
| 12-22 09:01 | +10 | XRP | UP | 0.70 | open |  |
