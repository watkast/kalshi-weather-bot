# Range-Scalp Bot

*Updated Mon Dec 21 19:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95046 | 82908 | 12138 (248) | 7 | $-25507.79 | -4.3% |
| **+10¢** | 70400 | 56198 | 14202 (304) | 7 | $-24173.44 | -5.5% |
| **+15¢** | 58912 | 43638 | 15274 (386) | 7 | $-21655.80 | -5.9% |
| **+20¢** | 52398 | 36336 | 16062 (473) | 7 | $-19519.50 | -5.9% |
| **+10¢ (15¢ stop)** | 114824 | 114496 | 328 (198) | 0 | $-41554.74 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 19:13 | +10 | BTC | UP | 0.63 | open |  |
| 12-21 19:13 | +5 | BTC | UP | 0.67 | open |  |
| 12-21 19:12 | +10 stop | BTC | UP | 0.71 | 0.24 | -4.98 |
| 12-21 19:10 | +10 stop | BTC | DOWN | 0.71 | 0.51 | -2.33 |
| 12-21 19:10 | +10 stop | XRP | DOWN | 0.59 | 0.77 | 1.50 |
| 12-21 19:10 | +10 | XRP | DOWN | 0.59 | 0.77 | 1.50 |
| 12-21 19:09 | +10 stop | SOL | UP | 0.60 | 0.71 | 0.78 |
| 12-21 19:09 | +10 stop | BNB | DOWN | 0.61 | 0.26 | -3.81 |
| 12-21 19:08 | +5 | XRP | DOWN | 0.69 | 0.77 | 0.52 |
| 12-21 19:07 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-21 19:07 | +20 | XRP | DOWN | 0.58 | 0.92 | 3.20 |
| 12-21 19:07 | +15 | XRP | DOWN | 0.58 | 0.77 | 1.59 |
| 12-21 19:07 | +10 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-21 19:07 | +5 | XRP | DOWN | 0.60 | 0.65 | 0.17 |
| 12-21 19:06 | +10 stop | ZEC | UP | 0.62 | 0.73 | 0.79 |
| 12-21 19:05 | +5 | NEAR | DOWN | 0.55 | open |  |
| 12-21 19:05 | +10 stop | DOGE | UP | 0.71 | 0.84 | 1.05 |
| 12-21 19:05 | +10 stop | SOL | UP | 0.55 | 0.67 | 0.86 |
| 12-21 19:05 | +10 stop | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-21 19:05 | +10 stop | BNB | DOWN | 0.66 | 0.50 | -1.94 |
| 12-21 19:05 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-21 19:05 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-21 19:05 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-21 19:05 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-21 19:05 | +10 stop | NEAR | DOWN | 0.53 | 0.37 | -1.95 |
| 12-21 19:05 | +20 | NEAR | DOWN | 0.53 | open |  |
| 12-21 19:05 | +15 | NEAR | DOWN | 0.53 | open |  |
| 12-21 19:05 | +10 | NEAR | DOWN | 0.53 | open |  |
| 12-21 19:05 | +5 | NEAR | DOWN | 0.53 | 0.59 | 0.25 |
| 12-21 19:04 | +10 stop | ZEC | UP | 0.63 | 0.75 | 0.89 |
| 12-21 19:04 | +5 | SOL | DOWN | 0.67 | open |  |
| 12-21 19:04 | +10 stop | DOGE | DOWN | 0.55 | 0.32 | -2.64 |
| 12-21 19:04 | +10 | DOGE | DOWN | 0.55 | open |  |
| 12-21 19:04 | +5 | DOGE | DOWN | 0.55 | open |  |
| 12-21 19:04 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-21 19:03 | +10 stop | SOL | DOWN | 0.62 | 0.45 | -2.05 |
| 12-21 19:03 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-21 19:03 | +5 | SOL | DOWN | 0.62 | 0.70 | 0.48 |
| 12-21 19:03 | +5 | ETH | DOWN | 0.50 | 0.57 | 0.34 |
| 12-21 19:03 | +10 stop | HYPE | DOWN | 0.57 | 0.27 | -3.32 |
