# Range-Scalp Bot

*Updated Fri Dec 04 22:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79002 | 68917 | 10085 (177) | 0 | $-21387.18 | -4.3% |
| **+10¢** | 58759 | 46957 | 11802 (223) | 0 | $-20195.27 | -5.5% |
| **+15¢** | 49214 | 36508 | 12706 (284) | 0 | $-18157.97 | -5.9% |
| **+20¢** | 43797 | 30423 | 13374 (357) | 0 | $-16462.78 | -6.0% |
| **+10¢ (15¢ stop)** | 96091 | 95855 | 236 (139) | 0 | $-35651.14 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 22:46 | +20 | ZEC | DOWN | 0.71 | 0.93 | 2.02 |
| 12-04 22:46 | +15 | ZEC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-04 22:46 | +10 | ZEC | DOWN | 0.71 | 0.85 | 1.16 |
| 12-04 22:46 | +5 | ZEC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-04 22:43 | +10 stop | NEAR | UP | 0.42 | 0.59 | 1.31 |
| 12-04 22:43 | +20 | NEAR | UP | 0.42 | 0.84 | 3.88 |
| 12-04 22:43 | +15 | NEAR | UP | 0.41 | 0.59 | 1.42 |
| 12-04 22:43 | +10 | NEAR | UP | 0.42 | 0.59 | 1.33 |
| 12-04 22:43 | +5 | NEAR | UP | 0.38 | 0.59 | 1.76 |
| 12-04 22:40 | +10 stop | NEAR | UP | 0.52 | 0.63 | 0.78 |
| 12-04 22:40 | +10 | NEAR | UP | 0.51 | 0.63 | 0.85 |
| 12-04 22:40 | +5 | NEAR | UP | 0.51 | 0.63 | 0.85 |
| 12-04 22:40 | +10 stop | HYPE | UP | 0.40 | 0.54 | 1.05 |
| 12-04 22:39 | +10 stop | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-04 22:38 | +10 stop | NEAR | UP | 0.50 | 0.62 | 0.90 |
| 12-04 22:38 | +10 | NEAR | UP | 0.50 | 0.62 | 0.90 |
| 12-04 22:38 | +5 | NEAR | UP | 0.50 | 0.62 | 0.90 |
| 12-04 22:38 | +10 stop | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-04 22:38 | +10 stop | ETH | DOWN | 0.60 | 0.78 | 1.50 |
| 12-04 22:37 | +10 stop | SOL | UP | 0.62 | 0.47 | -1.85 |
| 12-04 22:37 | +10 stop | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-04 22:37 | +10 | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-04 22:37 | +5 | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-04 22:37 | +10 stop | BNB | DOWN | 0.63 | 0.81 | 1.52 |
| 12-04 22:37 | +10 | BNB | DOWN | 0.62 | 0.81 | 1.62 |
| 12-04 22:37 | +5 | BNB | DOWN | 0.62 | 0.71 | 0.58 |
| 12-04 22:36 | +10 stop | ZEC | UP | 0.56 | 0.69 | 0.97 |
| 12-04 22:36 | +10 stop | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-04 22:36 | +10 | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-04 22:36 | +5 | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-04 22:36 | +10 stop | HYPE | UP | 0.68 | 0.45 | -2.64 |
| 12-04 22:36 | +20 | HYPE | UP | 0.68 | no | -6.96 |
| 12-04 22:36 | +15 | HYPE | UP | 0.68 | no | -6.96 |
| 12-04 22:36 | +10 | HYPE | UP | 0.68 | no | -6.96 |
| 12-04 22:36 | +5 | HYPE | UP | 0.68 | no | -6.96 |
| 12-04 22:36 | +10 stop | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-04 22:36 | +10 stop | SOL | UP | 0.62 | 0.45 | -2.05 |
| 12-04 22:36 | +15 | SOL | UP | 0.63 | no | -6.47 |
| 12-04 22:36 | +10 | SOL | UP | 0.63 | no | -6.47 |
| 12-04 22:36 | +5 | SOL | UP | 0.63 | no | -6.47 |
