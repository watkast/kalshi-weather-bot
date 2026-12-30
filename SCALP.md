# Range-Scalp Bot

*Updated Wed Dec 30 02:47 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106366 | 92807 | 13559 (281) | 3 | $-28465.79 | -4.3% |
| **+10¢** | 78632 | 62737 | 15895 (350) | 4 | $-27122.93 | -5.5% |
| **+15¢** | 65756 | 48669 | 17087 (438) | 6 | $-24329.17 | -5.9% |
| **+20¢** | 58522 | 40549 | 17973 (539) | 7 | $-21884.21 | -6.0% |
| **+10¢ (15¢ stop)** | 127968 | 127587 | 381 (229) | 4 | $-45278.42 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 02:47 | +5 | NEAR | DOWN | 0.61 | open |  |
| 12-30 02:46 | +10 stop | HYPE | DOWN | 0.54 | open |  |
| 12-30 02:46 | +20 | HYPE | DOWN | 0.55 | open |  |
| 12-30 02:46 | +15 | HYPE | DOWN | 0.55 | open |  |
| 12-30 02:46 | +10 | HYPE | DOWN | 0.55 | open |  |
| 12-30 02:46 | +5 | HYPE | DOWN | 0.56 | open |  |
| 12-30 02:46 | +10 stop | BNB | DOWN | 0.65 | 0.76 | 0.81 |
| 12-30 02:46 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-30 02:46 | +15 | BNB | DOWN | 0.65 | 0.80 | 1.22 |
| 12-30 02:46 | +10 | BNB | DOWN | 0.65 | 0.76 | 0.81 |
| 12-30 02:46 | +5 | BNB | DOWN | 0.65 | 0.74 | 0.60 |
| 12-30 02:46 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 02:46 | +20 | DOGE | DOWN | 0.69 | open |  |
| 12-30 02:46 | +15 | DOGE | DOWN | 0.69 | open |  |
| 12-30 02:46 | +10 | DOGE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-30 02:46 | +5 | DOGE | DOWN | 0.69 | 0.78 | 0.62 |
| 12-30 02:46 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 02:46 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-30 02:46 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-30 02:46 | +10 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 02:46 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 12-30 02:46 | +10 stop | XRP | DOWN | 0.71 | open |  |
| 12-30 02:46 | +20 | XRP | DOWN | 0.71 | open |  |
| 12-30 02:46 | +15 | XRP | DOWN | 0.71 | open |  |
| 12-30 02:46 | +10 | XRP | DOWN | 0.71 | open |  |
| 12-30 02:46 | +5 | XRP | DOWN | 0.71 | 0.80 | 0.63 |
| 12-30 02:46 | +10 stop | ZEC | DOWN | 0.58 | open |  |
| 12-30 02:46 | +20 | ZEC | DOWN | 0.57 | open |  |
| 12-30 02:46 | +15 | ZEC | DOWN | 0.57 | open |  |
| 12-30 02:46 | +10 | ZEC | DOWN | 0.57 | open |  |
| 12-30 02:46 | +5 | ZEC | DOWN | 0.57 | open |  |
| 12-30 02:45 | +10 stop | NEAR | DOWN | 0.54 | open |  |
| 12-30 02:45 | +20 | NEAR | DOWN | 0.55 | open |  |
| 12-30 02:45 | +15 | NEAR | DOWN | 0.55 | open |  |
| 12-30 02:45 | +10 | NEAR | DOWN | 0.55 | open |  |
| 12-30 02:45 | +5 | NEAR | DOWN | 0.55 | 0.60 | 0.15 |
| 12-30 02:32 | +10 stop | BNB | UP | 0.60 | 0.41 | -2.24 |
| 12-30 02:32 | +10 stop | NEAR | UP | 0.65 | 0.49 | -1.94 |
| 12-30 02:32 | +20 | NEAR | UP | 0.65 | no | -6.66 |
| 12-30 02:32 | +15 | NEAR | UP | 0.64 | no | -6.57 |
