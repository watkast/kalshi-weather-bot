# Range-Scalp Bot

*Updated Mon Dec 21 17:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94901 | 82774 | 12127 (248) | 2 | $-25521.57 | -4.3% |
| **+10¢** | 70304 | 56117 | 14187 (304) | 2 | $-24173.21 | -5.5% |
| **+15¢** | 58832 | 43575 | 15257 (386) | 2 | $-21662.08 | -5.9% |
| **+20¢** | 52331 | 36290 | 16041 (473) | 2 | $-19496.68 | -5.9% |
| **+10¢ (15¢ stop)** | 114643 | 114315 | 328 (198) | 2 | $-41455.98 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 17:30 | +10 stop | HYPE | UP | 0.61 | open |  |
| 12-21 17:30 | +20 | HYPE | UP | 0.61 | open |  |
| 12-21 17:30 | +15 | HYPE | UP | 0.61 | open |  |
| 12-21 17:30 | +10 | HYPE | UP | 0.61 | open |  |
| 12-21 17:30 | +5 | HYPE | UP | 0.61 | open |  |
| 12-21 17:30 | +10 stop | BNB | UP | 0.65 | open |  |
| 12-21 17:30 | +20 | BNB | UP | 0.66 | open |  |
| 12-21 17:30 | +15 | BNB | UP | 0.66 | open |  |
| 12-21 17:30 | +10 | BNB | UP | 0.66 | open |  |
| 12-21 17:30 | +5 | BNB | UP | 0.66 | open |  |
| 12-21 17:29 | +10 stop | BNB | DOWN | 0.29 | 0.69 | 3.70 |
| 12-21 17:27 | +10 stop | XRP | DOWN | 0.62 | 0.10 | -5.45 |
| 12-21 17:27 | +10 stop | NEAR | UP | 0.71 | 0.84 | 1.05 |
| 12-21 17:27 | +20 | NEAR | UP | 0.71 | 0.93 | 2.04 |
| 12-21 17:27 | +15 | NEAR | UP | 0.71 | 0.88 | 1.47 |
| 12-21 17:27 | +5 | NEAR | UP | 0.70 | 0.78 | 0.54 |
| 12-21 17:26 | +10 stop | XRP | UP | 0.59 | 0.34 | -2.83 |
| 12-21 17:26 | +20 | XRP | UP | 0.59 | 0.90 | 2.86 |
| 12-21 17:26 | +15 | XRP | UP | 0.61 | 0.90 | 2.66 |
| 12-21 17:26 | +10 | XRP | UP | 0.61 | 0.90 | 2.66 |
| 12-21 17:26 | +5 | XRP | UP | 0.61 | 0.90 | 2.66 |
| 12-21 17:26 | +10 stop | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-21 17:25 | +10 stop | BNB | DOWN | 0.51 | 0.62 | 0.75 |
| 12-21 17:25 | +10 stop | DOGE | DOWN | 0.64 | 0.82 | 1.52 |
| 12-21 17:24 | +10 stop | ETH | UP | 0.57 | 0.41 | -1.95 |
| 12-21 17:24 | +10 | ETH | UP | 0.57 | 0.96 | 3.65 |
| 12-21 17:24 | +5 | ETH | UP | 0.57 | 0.65 | 0.46 |
| 12-21 17:24 | +10 stop | HYPE | UP | 0.68 | 0.45 | -2.61 |
| 12-21 17:24 | +15 | HYPE | UP | 0.68 | no | -6.93 |
| 12-21 17:24 | +10 | HYPE | UP | 0.68 | no | -6.93 |
| 12-21 17:24 | +5 | HYPE | UP | 0.67 | no | -6.85 |
| 12-21 17:23 | +10 stop | DOGE | UP | 0.64 | 0.43 | -2.45 |
| 12-21 17:23 | +10 stop | BNB | UP | 0.69 | 0.39 | -3.32 |
| 12-21 17:22 | +10 stop | SOL | DOWN | 0.55 | 0.72 | 1.37 |
| 12-21 17:21 | +10 stop | BNB | DOWN | 0.51 | 0.32 | -2.24 |
| 12-21 17:21 | +10 stop | ETH | DOWN | 0.51 | 0.31 | -2.33 |
| 12-21 17:21 | +10 stop | BTC | DOWN | 0.62 | 0.81 | 1.62 |
| 12-21 17:21 | +10 stop | DOGE | DOWN | 0.49 | 0.26 | -2.62 |
| 12-21 17:21 | +10 stop | NEAR | UP | 0.60 | 0.78 | 1.50 |
| 12-21 17:21 | +15 | NEAR | UP | 0.60 | 0.78 | 1.50 |
