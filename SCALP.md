# Range-Scalp Bot

*Updated Mon Dec 21 10:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94651 | 82562 | 12089 (247) | 4 | $-25416.85 | -4.3% |
| **+10¢** | 70134 | 55992 | 14142 (304) | 4 | $-24040.05 | -5.5% |
| **+15¢** | 58687 | 43477 | 15210 (385) | 4 | $-21547.19 | -5.9% |
| **+20¢** | 52207 | 36215 | 15992 (472) | 4 | $-19371.96 | -5.9% |
| **+10¢ (15¢ stop)** | 114360 | 114032 | 328 (198) | 0 | $-41348.99 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 10:09 | +10 stop | ETH | DOWN | 0.67 | 0.87 | 1.76 |
| 12-21 10:09 | +15 | SOL | UP | 0.53 | open |  |
| 12-21 10:09 | +10 | SOL | UP | 0.59 | open |  |
| 12-21 10:09 | +5 | SOL | UP | 0.59 | open |  |
| 12-21 10:08 | +10 stop | ETH | UP | 0.58 | 0.39 | -2.25 |
| 12-21 10:08 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-21 10:08 | +10 stop | SOL | UP | 0.69 | 0.51 | -2.13 |
| 12-21 10:08 | +10 stop | ETH | DOWN | 0.49 | 0.59 | 0.65 |
| 12-21 10:08 | +10 stop | BNB | DOWN | 0.49 | 0.71 | 1.87 |
| 12-21 10:08 | +5 | BNB | DOWN | 0.49 | 0.56 | 0.34 |
| 12-21 10:07 | +10 stop | BNB | UP | 0.24 | 0.36 | 0.90 |
| 12-21 10:07 | +5 | BNB | UP | 0.25 | 0.36 | 0.79 |
| 12-21 10:07 | +10 stop | NEAR | UP | 0.55 | 0.67 | 0.86 |
| 12-21 10:07 | +5 | NEAR | UP | 0.68 | open |  |
| 12-21 10:06 | +10 stop | HYPE | DOWN | 0.61 | 0.21 | -4.34 |
| 12-21 10:05 | +5 | NEAR | DOWN | 0.53 | 0.61 | 0.45 |
| 12-21 10:05 | +10 stop | ETH | DOWN | 0.52 | 0.64 | 0.85 |
| 12-21 10:04 | +10 stop | HYPE | DOWN | 0.66 | 0.77 | 0.84 |
| 12-21 10:04 | +10 stop | BTC | UP | 0.63 | 0.46 | -2.05 |
| 12-21 10:04 | +10 stop | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-21 10:03 | +10 stop | ZEC | UP | 0.71 | 0.84 | 1.05 |
| 12-21 10:03 | +5 | ZEC | UP | 0.71 | 0.78 | 0.42 |
| 12-21 10:02 | +10 stop | NEAR | DOWN | 0.58 | 0.43 | -1.86 |
| 12-21 10:02 | +20 | NEAR | DOWN | 0.58 | 0.81 | 2.01 |
| 12-21 10:02 | +15 | NEAR | DOWN | 0.58 | 0.81 | 2.01 |
| 12-21 10:02 | +10 | NEAR | DOWN | 0.58 | 0.70 | 0.87 |
| 12-21 10:02 | +5 | NEAR | DOWN | 0.58 | 0.66 | 0.46 |
| 12-21 10:01 | +10 stop | ZEC | UP | 0.63 | 0.47 | -1.94 |
| 12-21 10:01 | +20 | ZEC | UP | 0.63 | 0.84 | 1.84 |
| 12-21 10:01 | +15 | ZEC | UP | 0.64 | 0.84 | 1.75 |
| 12-21 10:01 | +10 | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-21 10:01 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-21 10:01 | +10 stop | HYPE | UP | 0.53 | 0.38 | -1.85 |
| 12-21 10:01 | +20 | HYPE | UP | 0.53 | 0.78 | 2.19 |
| 12-21 10:01 | +15 | HYPE | UP | 0.53 | 0.78 | 2.19 |
| 12-21 10:01 | +10 | HYPE | UP | 0.53 | 0.78 | 2.19 |
| 12-21 10:01 | +5 | HYPE | UP | 0.53 | 0.78 | 2.19 |
| 12-21 10:01 | +10 stop | ETH | UP | 0.61 | 0.46 | -1.85 |
| 12-21 10:01 | +20 | ETH | UP | 0.61 | open |  |
| 12-21 10:01 | +15 | ETH | UP | 0.61 | open |  |
