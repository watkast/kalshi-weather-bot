# Range-Scalp Bot

*Updated Mon Dec 21 17:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94914 | 82787 | 12127 (248) | 2 | $-25516.67 | -4.3% |
| **+10¢** | 70312 | 56125 | 14187 (304) | 2 | $-24165.93 | -5.5% |
| **+15¢** | 58840 | 43583 | 15257 (386) | 2 | $-21649.59 | -5.9% |
| **+20¢** | 52338 | 36297 | 16041 (473) | 3 | $-19483.47 | -5.9% |
| **+10¢ (15¢ stop)** | 114666 | 114338 | 328 (198) | 1 | $-41484.47 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 17:41 | +5 | SOL | UP | 0.66 | 0.76 | 0.71 |
| 12-21 17:40 | +10 stop | SOL | UP | 0.67 | open |  |
| 12-21 17:38 | +10 stop | NEAR | DOWN | 0.66 | 0.77 | 0.81 |
| 12-21 17:38 | +20 | NEAR | DOWN | 0.66 | 0.89 | 2.07 |
| 12-21 17:38 | +15 | NEAR | DOWN | 0.66 | 0.89 | 2.07 |
| 12-21 17:38 | +10 | NEAR | DOWN | 0.66 | 0.77 | 0.81 |
| 12-21 17:38 | +5 | NEAR | DOWN | 0.66 | 0.73 | 0.40 |
| 12-21 17:37 | +5 | ZEC | UP | 0.51 | open |  |
| 12-21 17:37 | +10 stop | ZEC | UP | 0.52 | 0.35 | -2.03 |
| 12-21 17:37 | +10 stop | DOGE | UP | 0.64 | 0.79 | 1.21 |
| 12-21 17:37 | +10 stop | BTC | UP | 0.66 | 0.80 | 1.12 |
| 12-21 17:36 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-21 17:36 | +10 stop | SOL | DOWN | 0.57 | 0.41 | -1.95 |
| 12-21 17:35 | +5 | XRP | UP | 0.68 | 0.82 | 1.15 |
| 12-21 17:35 | +10 stop | ZEC | DOWN | 0.64 | 0.46 | -2.14 |
| 12-21 17:35 | +10 stop | ETH | DOWN | 0.68 | 0.47 | -2.44 |
| 12-21 17:35 | +10 stop | BNB | DOWN | 0.66 | 0.51 | -1.84 |
| 12-21 17:35 | +10 stop | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-21 17:35 | +20 | XRP | UP | 0.62 | 0.82 | 1.72 |
| 12-21 17:35 | +15 | XRP | UP | 0.62 | 0.82 | 1.72 |
| 12-21 17:35 | +10 | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-21 17:35 | +5 | XRP | UP | 0.61 | 0.67 | 0.27 |
| 12-21 17:34 | +10 stop | BTC | DOWN | 0.64 | 0.41 | -2.64 |
| 12-21 17:34 | +10 stop | DOGE | DOWN | 0.70 | 0.49 | -2.43 |
| 12-21 17:34 | +5 | NEAR | DOWN | 0.68 | 0.74 | 0.30 |
| 12-21 17:34 | +10 stop | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 12-21 17:34 | +10 stop | BNB | UP | 0.60 | 0.37 | -2.64 |
| 12-21 17:33 | +10 stop | NEAR | DOWN | 0.55 | 0.68 | 0.96 |
| 12-21 17:33 | +20 | NEAR | DOWN | 0.55 | 0.75 | 1.68 |
| 12-21 17:33 | +15 | NEAR | DOWN | 0.55 | 0.70 | 1.17 |
| 12-21 17:33 | +10 | NEAR | DOWN | 0.55 | 0.68 | 0.96 |
| 12-21 17:33 | +5 | NEAR | DOWN | 0.55 | 0.61 | 0.25 |
| 12-21 17:33 | +5 | ZEC | UP | 0.57 | 0.62 | 0.15 |
| 12-21 17:32 | +10 stop | ZEC | UP | 0.57 | 0.42 | -1.86 |
| 12-21 17:32 | +20 | ZEC | UP | 0.57 | open |  |
| 12-21 17:32 | +15 | ZEC | UP | 0.57 | open |  |
| 12-21 17:32 | +10 | ZEC | UP | 0.57 | open |  |
| 12-21 17:32 | +5 | ZEC | UP | 0.57 | 0.62 | 0.15 |
| 12-21 17:32 | +10 stop | HYPE | UP | 0.57 | 0.37 | -2.35 |
| 12-21 17:31 | +10 stop | SOL | UP | 0.58 | 0.37 | -2.45 |
