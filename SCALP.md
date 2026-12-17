# Range-Scalp Bot

*Updated Thu Dec 17 14:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88408 | 77098 | 11310 (229) | 1 | $-23881.29 | -4.3% |
| **+10¢** | 65610 | 52394 | 13216 (284) | 1 | $-22404.14 | -5.4% |
| **+15¢** | 54916 | 40689 | 14227 (361) | 1 | $-20167.29 | -5.9% |
| **+20¢** | 48874 | 33907 | 14967 (442) | 0 | $-18206.12 | -5.9% |
| **+10¢ (15¢ stop)** | 107037 | 106733 | 304 (185) | 0 | $-38957.01 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 14:41 | +10 stop | BNB | UP | 0.71 | 0.85 | 1.16 |
| 12-17 14:41 | +5 | BNB | UP | 0.71 | 0.78 | 0.42 |
| 12-17 14:40 | +10 stop | NEAR | DOWN | 0.41 | 0.18 | -2.63 |
| 12-17 14:40 | +10 stop | BNB | UP | 0.47 | 0.59 | 0.85 |
| 12-17 14:40 | +5 | BNB | UP | 0.47 | 0.59 | 0.85 |
| 12-17 14:39 | +10 stop | ZEC | UP | 0.66 | 0.76 | 0.71 |
| 12-17 14:38 | +10 stop | BTC | UP | 0.68 | 0.53 | -1.84 |
| 12-17 14:38 | +15 | BTC | UP | 0.68 | 0.85 | 1.45 |
| 12-17 14:38 | +10 | BTC | UP | 0.66 | 0.76 | 0.71 |
| 12-17 14:38 | +10 stop | ETH | UP | 0.69 | 0.83 | 1.16 |
| 12-17 14:38 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-17 14:38 | +5 | DOGE | UP | 0.69 | 0.76 | 0.42 |
| 12-17 14:37 | +10 stop | ETH | UP | 0.57 | 0.67 | 0.66 |
| 12-17 14:37 | +10 stop | HYPE | DOWN | 0.50 | 0.33 | -2.04 |
| 12-17 14:37 | +10 stop | NEAR | UP | 0.65 | 0.45 | -2.34 |
| 12-17 14:36 | +10 stop | DOGE | UP | 0.55 | 0.69 | 1.07 |
| 12-17 14:36 | +10 stop | BNB | UP | 0.61 | 0.76 | 1.20 |
| 12-17 14:36 | +10 stop | BTC | DOWN | 0.67 | 0.45 | -2.54 |
| 12-17 14:36 | +5 | BTC | DOWN | 0.67 | open |  |
| 12-17 14:35 | +10 stop | ETH | DOWN | 0.60 | 0.38 | -2.54 |
| 12-17 14:35 | +10 stop | XRP | DOWN | 0.60 | 0.25 | -3.81 |
| 12-17 14:35 | +10 stop | BNB | DOWN | 0.55 | 0.33 | -2.58 |
| 12-17 14:35 | +10 stop | SOL | DOWN | 0.60 | 0.31 | -3.22 |
| 12-17 14:35 | +10 stop | NEAR | DOWN | 0.57 | 0.36 | -2.45 |
| 12-17 14:35 | +10 stop | BNB | UP | 0.43 | 0.58 | 1.14 |
| 12-17 14:34 | +5 | BTC | DOWN | 0.63 | 0.71 | 0.48 |
| 12-17 14:34 | +10 stop | DOGE | DOWN | 0.63 | 0.40 | -2.64 |
| 12-17 14:34 | +10 stop | ETH | UP | 0.51 | 0.34 | -2.04 |
| 12-17 14:34 | +10 stop | ZEC | DOWN | 0.54 | 0.30 | -2.73 |
| 12-17 14:34 | +15 | ZEC | DOWN | 0.54 | open |  |
| 12-17 14:34 | +10 | ZEC | DOWN | 0.54 | open |  |
| 12-17 14:34 | +5 | NEAR | UP | 0.63 | 0.81 | 1.53 |
| 12-17 14:33 | +10 stop | HYPE | DOWN | 0.70 | 0.54 | -1.92 |
| 12-17 14:33 | +10 stop | SOL | UP | 0.58 | 0.42 | -1.96 |
| 12-17 14:32 | +10 stop | BTC | UP | 0.45 | 0.28 | -2.03 |
| 12-17 14:32 | +10 | BTC | UP | 0.45 | 0.60 | 1.15 |
| 12-17 14:32 | +5 | BTC | UP | 0.46 | 0.54 | 0.44 |
| 12-17 14:32 | +5 | SOL | UP | 0.70 | 0.75 | 0.21 |
| 12-17 14:32 | +10 stop | ETH | UP | 0.70 | 0.53 | -2.03 |
| 12-17 14:32 | +20 | ETH | UP | 0.70 | 0.92 | 1.94 |
