# Range-Scalp Bot

*Updated Thu Dec 31 15:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108400 | 94573 | 13827 (284) | 2 | $-29111.86 | -4.3% |
| **+10¢** | 80132 | 63922 | 16210 (354) | 3 | $-27759.54 | -5.5% |
| **+15¢** | 67001 | 49577 | 17424 (446) | 4 | $-24912.37 | -5.9% |
| **+20¢** | 59611 | 41289 | 18322 (548) | 5 | $-22388.67 | -6.0% |
| **+10¢ (15¢ stop)** | 130297 | 129907 | 390 (235) | 2 | $-46013.05 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 15:24 | +10 stop | BTC | DOWN | 0.64 | open |  |
| 12-31 15:24 | +5 | BNB | UP | 0.62 | open |  |
| 12-31 15:24 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-31 15:24 | +10 stop | NEAR | UP | 0.65 | 0.18 | -4.97 |
| 12-31 15:24 | +10 stop | BNB | UP | 0.64 | open |  |
| 12-31 15:24 | +5 | BNB | UP | 0.57 | 0.69 | 0.87 |
| 12-31 15:24 | +10 stop | ETH | UP | 0.50 | 0.34 | -1.94 |
| 12-31 15:24 | +10 | ETH | UP | 0.51 | open |  |
| 12-31 15:24 | +5 | ETH | UP | 0.51 | 0.58 | 0.34 |
| 12-31 15:24 | +10 stop | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-31 15:24 | +15 | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-31 15:24 | +10 | SOL | DOWN | 0.57 | 0.74 | 1.38 |
| 12-31 15:24 | +5 | SOL | DOWN | 0.58 | 0.74 | 1.28 |
| 12-31 15:23 | +10 | DOGE | DOWN | 0.47 | 0.67 | 1.66 |
| 12-31 15:23 | +5 | DOGE | DOWN | 0.48 | 0.67 | 1.56 |
| 12-31 15:23 | +10 stop | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-31 15:23 | +15 | BNB | UP | 0.59 | open |  |
| 12-31 15:23 | +5 | BNB | UP | 0.59 | 0.65 | 0.27 |
| 12-31 15:23 | +10 stop | ETH | UP | 0.50 | 0.60 | 0.65 |
| 12-31 15:23 | +10 | ETH | UP | 0.50 | 0.60 | 0.65 |
| 12-31 15:23 | +5 | ETH | UP | 0.50 | 0.60 | 0.65 |
| 12-31 15:23 | +10 stop | BTC | UP | 0.56 | 0.32 | -2.74 |
| 12-31 15:23 | +5 | BTC | UP | 0.56 | 0.62 | 0.25 |
| 12-31 15:23 | +20 | SOL | DOWN | 0.71 | open |  |
| 12-31 15:23 | +10 stop | NEAR | UP | 0.60 | 0.70 | 0.68 |
| 12-31 15:23 | +10 stop | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-31 15:23 | +10 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-31 15:23 | +5 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-31 15:23 | +10 stop | HYPE | DOWN | 0.46 | 0.30 | -1.93 |
| 12-31 15:22 | +10 stop | BTC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-31 15:22 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-31 15:22 | +5 | BTC | DOWN | 0.64 | 0.71 | 0.38 |
| 12-31 15:21 | +10 stop | XRP | UP | 0.48 | 0.67 | 1.53 |
| 12-31 15:21 | +10 stop | ZEC | UP | 0.51 | 0.68 | 1.36 |
| 12-31 15:21 | +10 stop | NEAR | DOWN | 0.66 | 0.45 | -2.44 |
| 12-31 15:21 | +10 | NEAR | DOWN | 0.66 | 0.81 | 1.23 |
| 12-31 15:21 | +5 | NEAR | DOWN | 0.66 | 0.81 | 1.23 |
| 12-31 15:20 | +10 stop | XRP | DOWN | 0.63 | 0.43 | -2.35 |
| 12-31 15:19 | +10 stop | ETH | DOWN | 0.66 | 0.44 | -2.59 |
| 12-31 15:19 | +15 | ETH | DOWN | 0.65 | open |  |
