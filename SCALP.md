# Range-Scalp Bot

*Updated Sun Dec 27 13:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103243 | 90112 | 13131 (270) | 0 | $-27427.65 | -4.2% |
| **+10¢** | 76305 | 60906 | 15399 (329) | 1 | $-26228.85 | -5.5% |
| **+15¢** | 63822 | 47276 | 16546 (413) | 1 | $-23424.93 | -5.9% |
| **+20¢** | 56781 | 39366 | 17415 (513) | 1 | $-21110.82 | -5.9% |
| **+10¢ (15¢ stop)** | 124220 | 123854 | 366 (219) | 0 | $-44158.11 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 13:32 | +10 stop | BNB | UP | 0.41 | 0.65 | 2.07 |
| 12-27 13:32 | +20 | BNB | UP | 0.40 | 0.65 | 2.17 |
| 12-27 13:32 | +15 | BNB | UP | 0.39 | 0.65 | 2.27 |
| 12-27 13:32 | +10 | BNB | UP | 0.39 | 0.65 | 2.27 |
| 12-27 13:32 | +5 | BNB | UP | 0.39 | 0.65 | 2.27 |
| 12-27 13:32 | +5 | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 13:32 | +10 stop | HYPE | UP | 0.47 | 0.57 | 0.64 |
| 12-27 13:32 | +20 | HYPE | UP | 0.48 | open |  |
| 12-27 13:32 | +15 | HYPE | UP | 0.48 | open |  |
| 12-27 13:32 | +10 | HYPE | UP | 0.48 | open |  |
| 12-27 13:32 | +5 | HYPE | UP | 0.48 | 0.57 | 0.54 |
| 12-27 13:31 | +10 stop | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-27 13:31 | +20 | DOGE | DOWN | 0.55 | 0.77 | 1.89 |
| 12-27 13:31 | +15 | DOGE | DOWN | 0.54 | 0.77 | 1.99 |
| 12-27 13:31 | +10 | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
| 12-27 13:31 | +5 | DOGE | DOWN | 0.54 | 0.61 | 0.35 |
| 12-27 13:31 | +10 stop | NEAR | DOWN | 0.67 | 0.80 | 1.02 |
| 12-27 13:31 | +20 | NEAR | DOWN | 0.67 | 0.88 | 1.86 |
| 12-27 13:31 | +15 | NEAR | DOWN | 0.67 | 0.88 | 1.86 |
| 12-27 13:31 | +10 | NEAR | DOWN | 0.67 | 0.80 | 1.02 |
| 12-27 13:31 | +5 | NEAR | DOWN | 0.67 | 0.74 | 0.40 |
| 12-27 13:31 | +10 stop | SOL | DOWN | 0.50 | 0.65 | 1.16 |
| 12-27 13:31 | +20 | SOL | DOWN | 0.50 | 0.71 | 1.77 |
| 12-27 13:31 | +15 | SOL | DOWN | 0.52 | 0.71 | 1.57 |
| 12-27 13:31 | +10 | SOL | DOWN | 0.53 | 0.65 | 0.86 |
| 12-27 13:31 | +5 | SOL | DOWN | 0.54 | 0.59 | 0.15 |
| 12-27 13:30 | +10 stop | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 13:30 | +20 | BTC | DOWN | 0.57 | 0.78 | 1.79 |
| 12-27 13:30 | +15 | BTC | DOWN | 0.57 | 0.78 | 1.79 |
| 12-27 13:30 | +10 | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 13:30 | +5 | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 13:30 | +10 stop | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-27 13:30 | +20 | ZEC | DOWN | 0.62 | 0.85 | 2.04 |
| 12-27 13:30 | +15 | ZEC | DOWN | 0.62 | 0.85 | 2.04 |
| 12-27 13:30 | +10 | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-27 13:30 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-27 13:28 | +10 stop | BNB | UP | 0.68 | 0.87 | 1.66 |
| 12-27 13:27 | +10 | XRP | UP | 0.68 | 0.82 | 1.13 |
| 12-27 13:27 | +5 | XRP | UP | 0.68 | 0.82 | 1.13 |
| 12-27 13:27 | +5 | ZEC | DOWN | 0.57 | 0.62 | 0.15 |
