# Range-Scalp Bot

*Updated Tue Dec 22 19:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96283 | 83985 | 12298 (251) | 5 | $-25903.39 | -4.3% |
| **+10¢** | 71287 | 56900 | 14387 (307) | 5 | $-24536.69 | -5.5% |
| **+15¢** | 59670 | 44191 | 15479 (391) | 5 | $-22033.56 | -5.9% |
| **+20¢** | 53049 | 36767 | 16282 (481) | 5 | $-19922.67 | -6.0% |
| **+10¢ (15¢ stop)** | 116219 | 115877 | 342 (203) | 2 | $-41952.37 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 19:09 | +10 stop | HYPE | UP | 0.62 | open |  |
| 12-22 19:09 | +5 | HYPE | UP | 0.62 | open |  |
| 12-22 19:08 | +10 stop | HYPE | UP | 0.52 | 0.74 | 1.88 |
| 12-22 19:07 | +10 stop | HYPE | UP | 0.66 | 0.45 | -2.44 |
| 12-22 19:07 | +20 | HYPE | UP | 0.66 | open |  |
| 12-22 19:07 | +15 | HYPE | UP | 0.66 | open |  |
| 12-22 19:07 | +10 | HYPE | UP | 0.66 | open |  |
| 12-22 19:07 | +5 | HYPE | UP | 0.66 | 0.74 | 0.50 |
| 12-22 19:07 | +10 stop | SOL | DOWN | 0.57 | 0.74 | 1.38 |
| 12-22 19:07 | +10 stop | BNB | DOWN | 0.63 | 0.45 | -2.15 |
| 12-22 19:06 | +10 stop | ETH | DOWN | 0.70 | 0.83 | 1.05 |
| 12-22 19:06 | +15 | ETH | DOWN | 0.70 | 0.86 | 1.36 |
| 12-22 19:06 | +10 | ETH | DOWN | 0.70 | 0.83 | 1.05 |
| 12-22 19:06 | +5 | ETH | DOWN | 0.70 | 0.76 | 0.32 |
| 12-22 19:06 | +10 stop | XRP | UP | 0.58 | open |  |
| 12-22 19:05 | +10 stop | SOL | DOWN | 0.57 | 0.41 | -1.95 |
| 12-22 19:04 | +5 | ETH | DOWN | 0.71 | 0.77 | 0.32 |
| 12-22 19:03 | +10 stop | BNB | DOWN | 0.62 | 0.46 | -1.95 |
| 12-22 19:03 | +10 stop | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-22 19:03 | +20 | ETH | DOWN | 0.62 | 0.83 | 1.83 |
| 12-22 19:03 | +15 | ETH | DOWN | 0.62 | 0.77 | 1.20 |
| 12-22 19:03 | +10 | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-22 19:03 | +5 | ETH | DOWN | 0.62 | 0.68 | 0.27 |
| 12-22 19:02 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-22 19:02 | +20 | DOGE | DOWN | 0.65 | 0.86 | 1.85 |
| 12-22 19:02 | +15 | DOGE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-22 19:02 | +10 | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-22 19:02 | +5 | DOGE | DOWN | 0.65 | 0.72 | 0.39 |
| 12-22 19:02 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-22 19:02 | +10 stop | NEAR | UP | 0.69 | 0.79 | 0.74 |
| 12-22 19:02 | +20 | NEAR | UP | 0.69 | 0.91 | 2.02 |
| 12-22 19:02 | +15 | NEAR | UP | 0.69 | 0.84 | 1.26 |
| 12-22 19:02 | +10 | NEAR | UP | 0.69 | 0.79 | 0.74 |
| 12-22 19:02 | +5 | NEAR | UP | 0.69 | 0.77 | 0.53 |
| 12-22 19:02 | +10 stop | ZEC | UP | 0.66 | 0.79 | 1.02 |
| 12-22 19:02 | +20 | ZEC | UP | 0.68 | 0.88 | 1.80 |
| 12-22 19:02 | +15 | ZEC | UP | 0.68 | 0.86 | 1.59 |
| 12-22 19:02 | +10 | ZEC | UP | 0.68 | 0.79 | 0.87 |
| 12-22 19:02 | +5 | ZEC | UP | 0.68 | 0.79 | 0.87 |
| 12-22 19:02 | +10 stop | SOL | UP | 0.67 | 0.50 | -2.04 |
