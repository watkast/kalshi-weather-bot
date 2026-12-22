# Range-Scalp Bot

*Updated Tue Dec 22 20:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96396 | 84085 | 12311 (251) | 2 | $-25928.03 | -4.3% |
| **+10¢** | 71367 | 56966 | 14401 (307) | 5 | $-24552.30 | -5.5% |
| **+15¢** | 59735 | 44240 | 15495 (391) | 5 | $-22051.41 | -5.9% |
| **+20¢** | 53107 | 36809 | 16298 (481) | 5 | $-19930.56 | -6.0% |
| **+10¢ (15¢ stop)** | 116364 | 116022 | 342 (203) | 0 | $-42041.53 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 20:41 | +10 stop | BTC | DOWN | 0.41 | 0.63 | 1.86 |
| 12-22 20:41 | +20 | BTC | DOWN | 0.41 | 0.63 | 1.86 |
| 12-22 20:41 | +15 | BTC | DOWN | 0.41 | 0.63 | 1.86 |
| 12-22 20:41 | +10 | BTC | DOWN | 0.41 | 0.63 | 1.86 |
| 12-22 20:41 | +5 | BTC | DOWN | 0.41 | 0.63 | 1.86 |
| 12-22 20:40 | +10 stop | NEAR | UP | 0.56 | 0.81 | 2.21 |
| 12-22 20:40 | +5 | NEAR | UP | 0.57 | 0.64 | 0.35 |
| 12-22 20:40 | +10 stop | SOL | UP | 0.69 | 0.81 | 0.94 |
| 12-22 20:40 | +5 | SOL | UP | 0.69 | 0.77 | 0.52 |
| 12-22 20:39 | +10 stop | ETH | UP | 0.70 | 0.84 | 1.15 |
| 12-22 20:39 | +20 | ETH | UP | 0.70 | 0.95 | 2.36 |
| 12-22 20:39 | +15 | ETH | UP | 0.70 | 0.95 | 2.36 |
| 12-22 20:39 | +10 | ETH | UP | 0.70 | 0.84 | 1.15 |
| 12-22 20:39 | +5 | ETH | UP | 0.70 | 0.76 | 0.32 |
| 12-22 20:39 | +5 | BNB | UP | 0.66 | 0.72 | 0.29 |
| 12-22 20:39 | +5 | XRP | DOWN | 0.53 | open |  |
| 12-22 20:39 | +10 stop | NEAR | UP | 0.60 | 0.73 | 0.99 |
| 12-22 20:39 | +5 | NEAR | UP | 0.67 | 0.73 | 0.30 |
| 12-22 20:39 | +10 stop | DOGE | UP | 0.68 | 0.96 | 2.59 |
| 12-22 20:39 | +10 stop | XRP | DOWN | 0.54 | 0.39 | -1.85 |
| 12-22 20:39 | +20 | XRP | DOWN | 0.54 | open |  |
| 12-22 20:39 | +15 | XRP | DOWN | 0.54 | open |  |
| 12-22 20:39 | +10 | XRP | DOWN | 0.54 | open |  |
| 12-22 20:39 | +5 | XRP | DOWN | 0.54 | 0.61 | 0.35 |
| 12-22 20:38 | +10 stop | HYPE | UP | 0.70 | 0.54 | -1.93 |
| 12-22 20:38 | +20 | NEAR | DOWN | 0.41 | open |  |
| 12-22 20:38 | +5 | NEAR | DOWN | 0.43 | 0.54 | 0.74 |
| 12-22 20:38 | +10 stop | BNB | DOWN | 0.50 | 0.32 | -2.14 |
| 12-22 20:38 | +15 | BNB | DOWN | 0.50 | open |  |
| 12-22 20:38 | +10 | BNB | DOWN | 0.49 | open |  |
| 12-22 20:38 | +5 | BNB | DOWN | 0.48 | 0.53 | 0.14 |
| 12-22 20:38 | +10 stop | SOL | DOWN | 0.56 | 0.41 | -1.85 |
| 12-22 20:38 | +20 | SOL | DOWN | 0.56 | open |  |
| 12-22 20:38 | +15 | SOL | DOWN | 0.56 | open |  |
| 12-22 20:38 | +10 | SOL | DOWN | 0.56 | open |  |
| 12-22 20:38 | +5 | SOL | DOWN | 0.56 | 0.65 | 0.56 |
| 12-22 20:37 | +10 stop | DOGE | DOWN | 0.69 | 0.47 | -2.52 |
| 12-22 20:36 | +15 | NEAR | DOWN | 0.66 | open |  |
| 12-22 20:36 | +10 | NEAR | DOWN | 0.64 | open |  |
| 12-22 20:36 | +10 stop | HYPE | UP | 0.68 | 0.52 | -1.94 |
