# Range-Scalp Bot

*Updated Sat Dec 12 17:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85179 | 74291 | 10888 (213) | 3 | $-23046.28 | -4.3% |
| **+10¢** | 63253 | 50511 | 12742 (266) | 4 | $-21751.55 | -5.5% |
| **+15¢** | 52940 | 39222 | 13718 (332) | 4 | $-19679.09 | -5.9% |
| **+20¢** | 47110 | 32685 | 14425 (408) | 4 | $-17760.68 | -6.0% |
| **+10¢ (15¢ stop)** | 103287 | 103004 | 283 (172) | 1 | $-37882.57 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 17:42 | +10 stop | BTC | UP | 0.58 | open |  |
| 12-12 17:42 | +15 | BTC | UP | 0.57 | open |  |
| 12-12 17:42 | +10 | BTC | UP | 0.57 | open |  |
| 12-12 17:42 | +5 | BTC | UP | 0.58 | open |  |
| 12-12 17:40 | +10 stop | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-12 17:40 | +10 stop | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-12 17:39 | +5 | ETH | DOWN | 0.64 | 0.86 | 1.94 |
| 12-12 17:38 | +10 stop | ETH | DOWN | 0.62 | 0.43 | -2.25 |
| 12-12 17:38 | +10 | BTC | UP | 0.68 | 0.81 | 1.03 |
| 12-12 17:38 | +5 | BTC | UP | 0.68 | 0.81 | 1.03 |
| 12-12 17:38 | +5 | ETH | DOWN | 0.58 | 0.64 | 0.25 |
| 12-12 17:38 | +10 stop | BTC | UP | 0.71 | 0.55 | -1.93 |
| 12-12 17:37 | +10 stop | HYPE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-12 17:37 | +10 stop | ETH | UP | 0.58 | 0.31 | -3.03 |
| 12-12 17:37 | +10 | ETH | UP | 0.58 | open |  |
| 12-12 17:37 | +5 | ETH | UP | 0.58 | 0.67 | 0.56 |
| 12-12 17:37 | +10 stop | NEAR | UP | 0.67 | 0.52 | -1.84 |
| 12-12 17:37 | +20 | NEAR | UP | 0.67 | 0.89 | 1.97 |
| 12-12 17:37 | +15 | NEAR | UP | 0.67 | 0.83 | 1.34 |
| 12-12 17:37 | +10 | NEAR | UP | 0.67 | 0.79 | 0.92 |
| 12-12 17:37 | +5 | NEAR | UP | 0.67 | 0.72 | 0.19 |
| 12-12 17:37 | +10 stop | SOL | UP | 0.56 | 0.33 | -2.64 |
| 12-12 17:34 | +5 | HYPE | UP | 0.66 | open |  |
| 12-12 17:33 | +5 | HYPE | UP | 0.62 | 0.67 | 0.17 |
| 12-12 17:33 | +10 stop | ETH | UP | 0.62 | 0.77 | 1.20 |
| 12-12 17:32 | +10 stop | BNB | UP | 0.69 | 0.80 | 0.83 |
| 12-12 17:32 | +20 | BNB | UP | 0.69 | 0.91 | 2.02 |
| 12-12 17:32 | +15 | BNB | UP | 0.69 | 0.84 | 1.25 |
| 12-12 17:32 | +10 | BNB | UP | 0.69 | 0.80 | 0.83 |
| 12-12 17:32 | +5 | BNB | UP | 0.69 | 0.77 | 0.52 |
| 12-12 17:32 | +10 stop | SOL | DOWN | 0.62 | 0.46 | -1.95 |
| 12-12 17:32 | +10 stop | BTC | UP | 0.70 | 0.80 | 0.73 |
| 12-12 17:32 | +20 | BTC | UP | 0.70 | open |  |
| 12-12 17:32 | +15 | BTC | UP | 0.70 | 0.87 | 1.47 |
| 12-12 17:32 | +10 | BTC | UP | 0.70 | 0.80 | 0.73 |
| 12-12 17:32 | +5 | BTC | UP | 0.70 | 0.77 | 0.42 |
| 12-12 17:32 | +10 stop | ZEC | DOWN | 0.68 | 0.81 | 1.03 |
| 12-12 17:32 | +20 | ZEC | DOWN | 0.67 | 0.92 | 2.24 |
| 12-12 17:32 | +15 | ZEC | DOWN | 0.67 | 0.92 | 2.24 |
| 12-12 17:32 | +10 | ZEC | DOWN | 0.67 | 0.81 | 1.13 |
