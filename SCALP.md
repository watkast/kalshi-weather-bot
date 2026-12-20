# Range-Scalp Bot

*Updated Sun Dec 20 06:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92805 | 80954 | 11851 (241) | 1 | $-24923.33 | -4.3% |
| **+10¢** | 68815 | 54951 | 13864 (298) | 3 | $-23514.13 | -5.4% |
| **+15¢** | 57596 | 42677 | 14919 (381) | 4 | $-21074.97 | -5.8% |
| **+20¢** | 51229 | 35544 | 15685 (465) | 6 | $-18978.96 | -5.9% |
| **+10¢ (15¢ stop)** | 112216 | 111893 | 323 (194) | 2 | $-40613.61 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 06:35 | +5 | NEAR | UP | 0.54 | 0.59 | 0.15 |
| 12-20 06:35 | +10 stop | SOL | UP | 0.56 | open |  |
| 12-20 06:35 | +15 | SOL | UP | 0.56 | open |  |
| 12-20 06:35 | +10 | SOL | UP | 0.56 | open |  |
| 12-20 06:35 | +5 | SOL | UP | 0.56 | open |  |
| 12-20 06:35 | +10 stop | ETH | DOWN | 0.61 | 0.74 | 0.99 |
| 12-20 06:34 | +10 stop | ETH | UP | 0.40 | 0.55 | 1.15 |
| 12-20 06:34 | +10 stop | HYPE | DOWN | 0.59 | open |  |
| 12-20 06:34 | +10 | HYPE | DOWN | 0.59 | open |  |
| 12-20 06:34 | +5 | HYPE | DOWN | 0.59 | 0.65 | 0.27 |
| 12-20 06:33 | +10 stop | SOL | UP | 0.53 | 0.67 | 1.06 |
| 12-20 06:33 | +10 | SOL | UP | 0.53 | 0.67 | 1.06 |
| 12-20 06:33 | +5 | SOL | UP | 0.53 | 0.60 | 0.35 |
| 12-20 06:33 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-20 06:32 | +5 | HYPE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-20 06:32 | +10 stop | BTC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-20 06:32 | +20 | BTC | DOWN | 0.53 | 0.76 | 1.99 |
| 12-20 06:32 | +15 | BTC | DOWN | 0.53 | 0.76 | 1.99 |
| 12-20 06:32 | +10 | BTC | DOWN | 0.53 | 0.65 | 0.86 |
| 12-20 06:32 | +5 | BTC | DOWN | 0.53 | 0.60 | 0.35 |
| 12-20 06:32 | +10 stop | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-20 06:32 | +20 | SOL | UP | 0.54 | open |  |
| 12-20 06:32 | +15 | SOL | UP | 0.54 | 0.71 | 1.37 |
| 12-20 06:32 | +10 | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-20 06:32 | +5 | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-20 06:31 | +10 stop | HYPE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-20 06:31 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-20 06:31 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-20 06:31 | +10 | HYPE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-20 06:31 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-20 06:31 | +10 stop | NEAR | UP | 0.70 | 0.53 | -2.03 |
| 12-20 06:31 | +20 | NEAR | UP | 0.70 | open |  |
| 12-20 06:31 | +15 | NEAR | UP | 0.70 | open |  |
| 12-20 06:31 | +10 | NEAR | UP | 0.70 | open |  |
| 12-20 06:31 | +5 | NEAR | UP | 0.70 | 0.75 | 0.21 |
| 12-20 06:31 | +10 stop | ZEC | UP | 0.68 | 0.81 | 1.03 |
| 12-20 06:31 | +15 | ZEC | UP | 0.68 | 0.83 | 1.24 |
| 12-20 06:31 | +10 | ZEC | UP | 0.68 | 0.81 | 1.03 |
| 12-20 06:31 | +5 | ZEC | UP | 0.68 | 0.77 | 0.61 |
| 12-20 06:30 | +10 stop | DOGE | DOWN | 0.64 | 0.78 | 1.10 |
