# Range-Scalp Bot

*Updated Thu Dec 17 15:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88495 | 77175 | 11320 (229) | 5 | $-23898.16 | -4.3% |
| **+10¢** | 65667 | 52440 | 13227 (284) | 5 | $-22425.13 | -5.4% |
| **+15¢** | 54965 | 40727 | 14238 (361) | 6 | $-20182.88 | -5.9% |
| **+20¢** | 48918 | 33945 | 14973 (442) | 6 | $-18170.53 | -5.9% |
| **+10¢ (15¢ stop)** | 107139 | 106835 | 304 (185) | 1 | $-38975.61 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 15:55 | +10 stop | ETH | UP | 0.63 | open |  |
| 12-17 15:54 | +10 stop | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-17 15:54 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-17 15:54 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-17 15:53 | +10 | BNB | DOWN | 0.71 | open |  |
| 12-17 15:53 | +5 | BNB | DOWN | 0.71 | open |  |
| 12-17 15:53 | +10 stop | SOL | DOWN | 0.65 | 0.79 | 1.12 |
| 12-17 15:53 | +10 stop | ETH | UP | 0.71 | 0.56 | -1.83 |
| 12-17 15:53 | +10 stop | BTC | DOWN | 0.52 | 0.71 | 1.57 |
| 12-17 15:52 | +10 stop | NEAR | DOWN | 0.66 | 0.77 | 0.81 |
| 12-17 15:52 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 12-17 15:52 | +10 stop | DOGE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-17 15:52 | +10 | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-17 15:52 | +5 | DOGE | DOWN | 0.71 | 0.78 | 0.42 |
| 12-17 15:51 | +10 stop | NEAR | DOWN | 0.51 | 0.62 | 0.75 |
| 12-17 15:51 | +5 | NEAR | DOWN | 0.51 | 0.59 | 0.45 |
| 12-17 15:51 | +10 stop | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-17 15:51 | +5 | BNB | DOWN | 0.66 | 0.75 | 0.63 |
| 12-17 15:51 | +5 | XRP | DOWN | 0.57 | 0.71 | 1.07 |
| 12-17 15:50 | +10 stop | XRP | DOWN | 0.59 | 0.71 | 0.88 |
| 12-17 15:50 | +10 stop | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-17 15:50 | +10 stop | NEAR | UP | 0.54 | 0.37 | -2.05 |
| 12-17 15:50 | +10 stop | BTC | UP | 0.57 | 0.41 | -1.95 |
| 12-17 15:50 | +15 | BTC | UP | 0.57 | open |  |
| 12-17 15:50 | +10 | BTC | UP | 0.58 | open |  |
| 12-17 15:50 | +5 | BTC | UP | 0.58 | open |  |
| 12-17 15:49 | +10 stop | SOL | UP | 0.63 | 0.37 | -2.93 |
| 12-17 15:49 | +10 | SOL | UP | 0.63 | open |  |
| 12-17 15:49 | +5 | SOL | UP | 0.63 | open |  |
| 12-17 15:49 | +10 stop | BNB | UP | 0.54 | 0.69 | 1.17 |
| 12-17 15:49 | +5 | BNB | UP | 0.54 | 0.69 | 1.17 |
| 12-17 15:49 | +10 stop | HYPE | DOWN | 0.63 | 0.44 | -2.25 |
| 12-17 15:48 | +5 | SOL | UP | 0.56 | 0.67 | 0.71 |
| 12-17 15:48 | +5 | BNB | UP | 0.57 | 0.64 | 0.35 |
| 12-17 15:48 | +10 stop | ETH | UP | 0.69 | 0.53 | -1.93 |
| 12-17 15:48 | +10 stop | NEAR | DOWN | 0.56 | 0.41 | -1.85 |
| 12-17 15:48 | +20 | NEAR | DOWN | 0.56 | 0.77 | 1.79 |
| 12-17 15:48 | +15 | NEAR | DOWN | 0.56 | 0.72 | 1.27 |
| 12-17 15:48 | +10 | NEAR | DOWN | 0.56 | 0.70 | 1.07 |
| 12-17 15:48 | +5 | NEAR | DOWN | 0.55 | 0.62 | 0.35 |
