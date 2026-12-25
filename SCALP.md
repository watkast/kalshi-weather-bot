# Range-Scalp Bot

*Updated Fri Dec 25 20:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100476 | 87671 | 12805 (263) | 3 | $-26851.60 | -4.2% |
| **+10¢** | 74321 | 59324 | 14997 (321) | 6 | $-25537.15 | -5.5% |
| **+15¢** | 62188 | 46072 | 16116 (404) | 6 | $-22797.31 | -5.8% |
| **+20¢** | 55308 | 38340 | 16968 (503) | 6 | $-20588.90 | -5.9% |
| **+10¢ (15¢ stop)** | 121010 | 120650 | 360 (214) | 0 | $-43270.70 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 20:27 | +10 stop | DOGE | UP | 0.44 | 0.54 | 0.64 |
| 12-25 20:27 | +5 | DOGE | UP | 0.44 | 0.54 | 0.64 |
| 12-25 20:25 | +5 | DOGE | DOWN | 0.54 | 0.62 | 0.45 |
| 12-25 20:24 | +5 | DOGE | DOWN | 0.54 | 0.62 | 0.45 |
| 12-25 20:24 | +10 stop | NEAR | UP | 0.59 | 0.72 | 0.98 |
| 12-25 20:24 | +10 stop | DOGE | DOWN | 0.59 | 0.35 | -2.73 |
| 12-25 20:24 | +20 | DOGE | DOWN | 0.59 | 0.90 | 2.89 |
| 12-25 20:24 | +15 | DOGE | DOWN | 0.59 | 0.90 | 2.89 |
| 12-25 20:24 | +10 | DOGE | DOWN | 0.59 | 0.72 | 0.98 |
| 12-25 20:24 | +5 | DOGE | DOWN | 0.59 | 0.66 | 0.37 |
| 12-25 20:21 | +10 stop | SOL | UP | 0.63 | 0.77 | 1.10 |
| 12-25 20:21 | +10 stop | XRP | UP | 0.71 | 0.81 | 0.74 |
| 12-25 20:21 | +5 | XRP | UP | 0.71 | 0.77 | 0.32 |
| 12-25 20:21 | +10 stop | ETH | UP | 0.68 | 0.53 | -1.84 |
| 12-25 20:21 | +10 stop | BNB | DOWN | 0.55 | 0.33 | -2.54 |
| 12-25 20:21 | +10 | BNB | DOWN | 0.55 | 0.88 | 3.04 |
| 12-25 20:21 | +5 | BNB | DOWN | 0.55 | 0.88 | 3.04 |
| 12-25 20:21 | +10 stop | DOGE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-25 20:21 | +20 | DOGE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-25 20:21 | +15 | DOGE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-25 20:21 | +10 | DOGE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-25 20:21 | +5 | DOGE | DOWN | 0.58 | 0.78 | 1.69 |
| 12-25 20:21 | +5 | NEAR | DOWN | 0.66 | 0.77 | 0.81 |
| 12-25 20:20 | +5 | XRP | DOWN | 0.50 | 0.60 | 0.65 |
| 12-25 20:20 | +10 stop | ZEC | UP | 0.69 | 0.80 | 0.83 |
| 12-25 20:20 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-25 20:20 | +10 stop | SOL | DOWN | 0.65 | 0.39 | -2.93 |
| 12-25 20:20 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-25 20:20 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-25 20:20 | +10 | SOL | DOWN | 0.65 | open |  |
| 12-25 20:20 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-25 20:19 | +10 stop | XRP | DOWN | 0.55 | 0.39 | -1.95 |
| 12-25 20:19 | +20 | XRP | DOWN | 0.55 | open |  |
| 12-25 20:19 | +15 | XRP | DOWN | 0.55 | open |  |
| 12-25 20:19 | +10 | XRP | DOWN | 0.55 | open |  |
| 12-25 20:19 | +5 | XRP | DOWN | 0.55 | 0.61 | 0.25 |
| 12-25 20:18 | +10 stop | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-25 20:18 | +5 | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-25 20:18 | +10 stop | BNB | DOWN | 0.66 | 0.77 | 0.81 |
| 12-25 20:18 | +20 | BNB | DOWN | 0.67 | 0.88 | 1.86 |
