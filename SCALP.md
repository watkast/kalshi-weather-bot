# Range-Scalp Bot

*Updated Thu Dec 24 02:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98185 | 85661 | 12524 (251) | 2 | $-26388.88 | -4.3% |
| **+10¢** | 72664 | 57999 | 14665 (307) | 4 | $-25067.10 | -5.5% |
| **+15¢** | 60835 | 45062 | 15773 (391) | 4 | $-22441.86 | -5.9% |
| **+20¢** | 54096 | 37506 | 16590 (485) | 5 | $-20222.65 | -6.0% |
| **+10¢ (15¢ stop)** | 118409 | 118066 | 343 (203) | 2 | $-42603.65 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 02:52 | +5 | XRP | DOWN | 0.59 | 0.64 | 0.16 |
| 12-24 02:52 | +10 stop | XRP | DOWN | 0.57 | open |  |
| 12-24 02:51 | +10 stop | DOGE | UP | 0.58 | open |  |
| 12-24 02:51 | +20 | DOGE | UP | 0.58 | open |  |
| 12-24 02:51 | +15 | DOGE | UP | 0.58 | open |  |
| 12-24 02:51 | +10 | DOGE | UP | 0.58 | open |  |
| 12-24 02:51 | +5 | DOGE | UP | 0.58 | open |  |
| 12-24 02:48 | +5 | ZEC | UP | 0.70 | 0.77 | 0.42 |
| 12-24 02:47 | +10 stop | XRP | UP | 0.68 | 0.50 | -2.14 |
| 12-24 02:47 | +10 stop | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-24 02:47 | +20 | NEAR | UP | 0.60 | 0.80 | 1.71 |
| 12-24 02:47 | +15 | NEAR | UP | 0.61 | 0.80 | 1.62 |
| 12-24 02:47 | +10 | NEAR | UP | 0.61 | 0.71 | 0.69 |
| 12-24 02:47 | +5 | NEAR | UP | 0.58 | 0.66 | 0.43 |
| 12-24 02:47 | +10 stop | SOL | UP | 0.62 | 0.73 | 0.79 |
| 12-24 02:47 | +20 | SOL | UP | 0.62 | 0.82 | 1.72 |
| 12-24 02:47 | +15 | SOL | UP | 0.61 | 0.82 | 1.82 |
| 12-24 02:47 | +10 | SOL | UP | 0.61 | 0.73 | 0.89 |
| 12-24 02:47 | +5 | SOL | UP | 0.60 | 0.73 | 0.99 |
| 12-24 02:47 | +10 stop | BTC | UP | 0.66 | 0.82 | 1.33 |
| 12-24 02:47 | +20 | BTC | UP | 0.65 | open |  |
| 12-24 02:47 | +15 | BTC | UP | 0.63 | 0.82 | 1.62 |
| 12-24 02:47 | +10 | BTC | UP | 0.62 | 0.74 | 0.89 |
| 12-24 02:47 | +5 | BTC | UP | 0.64 | 0.74 | 0.69 |
| 12-24 02:47 | +5 | ZEC | UP | 0.53 | 0.62 | 0.55 |
| 12-24 02:47 | +10 stop | BNB | UP | 0.58 | 0.70 | 0.87 |
| 12-24 02:47 | +20 | BNB | UP | 0.58 | 0.78 | 1.69 |
| 12-24 02:47 | +15 | BNB | UP | 0.59 | 0.78 | 1.60 |
| 12-24 02:47 | +10 | BNB | UP | 0.59 | 0.70 | 0.78 |
| 12-24 02:47 | +5 | BNB | UP | 0.59 | 0.70 | 0.78 |
| 12-24 02:46 | +10 stop | XRP | DOWN | 0.57 | 0.41 | -1.95 |
| 12-24 02:46 | +20 | XRP | DOWN | 0.57 | open |  |
| 12-24 02:46 | +15 | XRP | DOWN | 0.57 | open |  |
| 12-24 02:46 | +10 | XRP | DOWN | 0.57 | open |  |
| 12-24 02:46 | +5 | XRP | DOWN | 0.57 | 0.62 | 0.15 |
| 12-24 02:46 | +10 stop | ZEC | DOWN | 0.51 | 0.32 | -2.24 |
| 12-24 02:46 | +20 | ZEC | DOWN | 0.51 | open |  |
| 12-24 02:46 | +15 | ZEC | DOWN | 0.51 | open |  |
| 12-24 02:46 | +10 | ZEC | DOWN | 0.52 | open |  |
| 12-24 02:46 | +5 | ZEC | DOWN | 0.51 | 0.58 | 0.34 |
