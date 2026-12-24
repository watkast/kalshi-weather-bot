# Range-Scalp Bot

*Updated Thu Dec 24 20:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99115 | 86469 | 12646 (253) | 7 | $-26664.04 | -4.3% |
| **+10¢** | 73343 | 58529 | 14814 (309) | 7 | $-25393.14 | -5.5% |
| **+15¢** | 61386 | 45463 | 15923 (393) | 8 | $-22705.44 | -5.9% |
| **+20¢** | 54587 | 37833 | 16754 (489) | 8 | $-20504.46 | -6.0% |
| **+10¢ (15¢ stop)** | 119508 | 119165 | 343 (203) | 0 | $-42931.74 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 20:56 | +10 | NEAR | UP | 0.70 | 0.85 | 1.26 |
| 12-24 20:56 | +5 | NEAR | UP | 0.70 | 0.85 | 1.26 |
| 12-24 20:56 | +10 stop | NEAR | DOWN | 0.47 | 0.30 | -2.03 |
| 12-24 20:56 | +15 | NEAR | DOWN | 0.47 | open |  |
| 12-24 20:56 | +10 | NEAR | DOWN | 0.46 | 0.56 | 0.64 |
| 12-24 20:56 | +5 | NEAR | DOWN | 0.43 | 0.56 | 0.94 |
| 12-24 20:55 | +10 stop | BTC | UP | 0.71 | 0.86 | 1.26 |
| 12-24 20:55 | +10 stop | HYPE | UP | 0.63 | 0.85 | 1.94 |
| 12-24 20:54 | +10 stop | NEAR | DOWN | 0.47 | 0.66 | 1.56 |
| 12-24 20:54 | +15 | NEAR | DOWN | 0.46 | 0.66 | 1.66 |
| 12-24 20:54 | +10 | NEAR | DOWN | 0.47 | 0.66 | 1.56 |
| 12-24 20:54 | +5 | NEAR | DOWN | 0.46 | 0.66 | 1.66 |
| 12-24 20:54 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-24 20:53 | +10 stop | HYPE | DOWN | 0.66 | 0.41 | -2.83 |
| 12-24 20:53 | +10 stop | BTC | DOWN | 0.61 | 0.41 | -2.34 |
| 12-24 20:52 | +10 stop | BNB | UP | 0.63 | 0.80 | 1.41 |
| 12-24 20:52 | +10 stop | XRP | UP | 0.69 | 0.79 | 0.73 |
| 12-24 20:52 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-24 20:52 | +10 stop | DOGE | UP | 0.69 | 0.83 | 1.12 |
| 12-24 20:52 | +10 stop | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-24 20:52 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-24 20:52 | +15 | NEAR | DOWN | 0.68 | 0.83 | 1.24 |
| 12-24 20:52 | +10 | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-24 20:52 | +5 | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-24 20:52 | +10 stop | BTC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-24 20:52 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-24 20:52 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-24 20:52 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-24 20:51 | +10 stop | ETH | DOWN | 0.63 | 0.39 | -2.74 |
| 12-24 20:51 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-24 20:51 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-24 20:51 | +5 | ETH | DOWN | 0.63 | open |  |
| 12-24 20:51 | +10 stop | HYPE | DOWN | 0.49 | 0.63 | 1.05 |
| 12-24 20:51 | +10 stop | ZEC | UP | 0.66 | 0.77 | 0.81 |
| 12-24 20:51 | +10 stop | DOGE | DOWN | 0.60 | 0.41 | -2.24 |
| 12-24 20:51 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-24 20:51 | +10 | DOGE | DOWN | 0.60 | open |  |
| 12-24 20:51 | +5 | DOGE | DOWN | 0.60 | open |  |
| 12-24 20:51 | +10 stop | XRP | DOWN | 0.62 | 0.47 | -1.85 |
| 12-24 20:51 | +20 | XRP | DOWN | 0.62 | open |  |
