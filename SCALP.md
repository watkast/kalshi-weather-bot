# Range-Scalp Bot

*Updated Mon Dec 21 11:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94808 | 82697 | 12111 (247) | 4 | $-25473.83 | -4.3% |
| **+10¢** | 70238 | 56070 | 14168 (304) | 4 | $-24113.64 | -5.5% |
| **+15¢** | 58771 | 43533 | 15238 (385) | 4 | $-21623.64 | -5.9% |
| **+20¢** | 52278 | 36257 | 16021 (472) | 4 | $-19457.21 | -5.9% |
| **+10¢ (15¢ stop)** | 114539 | 114211 | 328 (198) | 0 | $-41422.54 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 11:54 | +10 stop | SOL | UP | 0.69 | 0.80 | 0.83 |
| 12-21 11:53 | +10 stop | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-21 11:52 | +5 | DOGE | UP | 0.66 | 0.79 | 1.02 |
| 12-21 11:52 | +10 stop | DOGE | UP | 0.66 | 0.79 | 1.02 |
| 12-21 11:52 | +10 stop | SOL | UP | 0.59 | 0.70 | 0.78 |
| 12-21 11:51 | +10 stop | ZEC | UP | 0.71 | 0.87 | 1.37 |
| 12-21 11:51 | +10 stop | XRP | UP | 0.66 | 0.81 | 1.23 |
| 12-21 11:51 | +10 stop | BTC | UP | 0.59 | 0.74 | 1.19 |
| 12-21 11:50 | +10 stop | BNB | UP | 0.66 | 0.84 | 1.54 |
| 12-21 11:50 | +10 stop | ZEC | DOWN | 0.63 | 0.39 | -2.73 |
| 12-21 11:49 | +15 | ZEC | DOWN | 0.60 | open |  |
| 12-21 11:48 | +10 stop | ZEC | DOWN | 0.66 | 0.50 | -1.94 |
| 12-21 11:48 | +10 stop | BNB | DOWN | 0.66 | 0.32 | -3.72 |
| 12-21 11:48 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-21 11:48 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-21 11:48 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-21 11:48 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-21 11:48 | +10 stop | BTC | DOWN | 0.64 | 0.44 | -2.35 |
| 12-21 11:48 | +20 | BTC | DOWN | 0.64 | open |  |
| 12-21 11:48 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-21 11:48 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-21 11:48 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-21 11:48 | +5 | ZEC | DOWN | 0.68 | open |  |
| 12-21 11:48 | +10 stop | SOL | DOWN | 0.65 | 0.47 | -2.13 |
| 12-21 11:48 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-21 11:48 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-21 11:48 | +10 | SOL | DOWN | 0.65 | open |  |
| 12-21 11:48 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-21 11:48 | +10 stop | XRP | DOWN | 0.58 | 0.43 | -1.86 |
| 12-21 11:48 | +10 stop | DOGE | DOWN | 0.63 | 0.39 | -2.74 |
| 12-21 11:47 | +10 stop | ETH | DOWN | 0.57 | 0.35 | -2.54 |
| 12-21 11:47 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-21 11:47 | +5 | ETH | DOWN | 0.58 | 0.65 | 0.36 |
| 12-21 11:47 | +5 | ZEC | UP | 0.49 | 0.56 | 0.34 |
| 12-21 11:47 | +5 | HYPE | UP | 0.64 | 0.69 | 0.18 |
| 12-21 11:47 | +10 stop | ZEC | UP | 0.62 | 0.41 | -2.44 |
| 12-21 11:47 | +10 | ZEC | UP | 0.62 | 0.80 | 1.51 |
| 12-21 11:47 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-21 11:46 | +10 stop | NEAR | UP | 0.53 | 0.64 | 0.75 |
| 12-21 11:46 | +20 | NEAR | UP | 0.54 | 0.84 | 2.74 |
