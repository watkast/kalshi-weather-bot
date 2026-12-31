# Range-Scalp Bot

*Updated Thu Dec 31 13:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108212 | 94415 | 13797 (284) | 3 | $-29018.09 | -4.3% |
| **+10¢** | 79994 | 63820 | 16174 (354) | 5 | $-27644.40 | -5.5% |
| **+15¢** | 66893 | 49507 | 17386 (446) | 5 | $-24781.36 | -5.9% |
| **+20¢** | 59518 | 41232 | 18286 (548) | 5 | $-22280.19 | -6.0% |
| **+10¢ (15¢ stop)** | 130065 | 129675 | 390 (235) | 1 | $-45908.32 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 13:12 | +10 stop | BNB | UP | 0.32 | open |  |
| 12-31 13:12 | +20 | BNB | UP | 0.33 | open |  |
| 12-31 13:12 | +10 | BNB | UP | 0.32 | open |  |
| 12-31 13:12 | +5 | BNB | UP | 0.32 | open |  |
| 12-31 13:12 | +10 stop | NEAR | UP | 0.26 | 0.65 | 3.60 |
| 12-31 13:12 | +20 | NEAR | UP | 0.26 | 0.65 | 3.60 |
| 12-31 13:12 | +15 | NEAR | UP | 0.26 | 0.65 | 3.60 |
| 12-31 13:12 | +10 | NEAR | UP | 0.26 | 0.65 | 3.60 |
| 12-31 13:12 | +5 | NEAR | UP | 0.26 | 0.65 | 3.60 |
| 12-31 13:12 | +10 stop | BNB | DOWN | 0.42 | 0.65 | 1.96 |
| 12-31 13:12 | +20 | BNB | DOWN | 0.28 | 0.65 | 3.39 |
| 12-31 13:12 | +10 | BNB | DOWN | 0.28 | 0.65 | 3.39 |
| 12-31 13:12 | +5 | BNB | DOWN | 0.28 | 0.65 | 3.39 |
| 12-31 13:11 | +10 stop | SOL | UP | 0.68 | 0.53 | -1.84 |
| 12-31 13:11 | +20 | SOL | UP | 0.68 | open |  |
| 12-31 13:11 | +15 | SOL | UP | 0.68 | open |  |
| 12-31 13:11 | +10 | SOL | UP | 0.68 | open |  |
| 12-31 13:11 | +5 | SOL | UP | 0.68 | open |  |
| 12-31 13:11 | +10 stop | XRP | UP | 0.58 | 0.85 | 2.43 |
| 12-31 13:11 | +20 | XRP | UP | 0.58 | 0.85 | 2.43 |
| 12-31 13:11 | +15 | XRP | UP | 0.58 | 0.85 | 2.43 |
| 12-31 13:11 | +10 | XRP | UP | 0.58 | 0.85 | 2.43 |
| 12-31 13:11 | +5 | XRP | UP | 0.58 | 0.66 | 0.46 |
| 12-31 13:10 | +10 stop | NEAR | UP | 0.59 | 0.79 | 1.71 |
| 12-31 13:10 | +20 | NEAR | UP | 0.59 | 0.79 | 1.71 |
| 12-31 13:10 | +15 | NEAR | UP | 0.59 | 0.79 | 1.71 |
| 12-31 13:10 | +10 | NEAR | UP | 0.59 | 0.79 | 1.71 |
| 12-31 13:10 | +5 | NEAR | UP | 0.59 | 0.79 | 1.71 |
| 12-31 13:09 | +10 stop | SOL | DOWN | 0.47 | 0.28 | -2.23 |
| 12-31 13:09 | +5 | BNB | UP | 0.64 | 0.70 | 0.28 |
| 12-31 13:09 | +10 stop | BNB | UP | 0.64 | 0.37 | -3.04 |
| 12-31 13:09 | +15 | BNB | UP | 0.64 | open |  |
| 12-31 13:08 | +10 stop | SOL | DOWN | 0.68 | 0.45 | -2.64 |
| 12-31 13:07 | +10 stop | BNB | DOWN | 0.55 | 0.37 | -2.15 |
| 12-31 13:06 | +5 | ZEC | UP | 0.61 | 0.69 | 0.48 |
| 12-31 13:06 | +10 stop | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-31 13:06 | +10 | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-31 13:06 | +10 stop | DOGE | DOWN | 0.59 | 0.44 | -1.85 |
| 12-31 13:06 | +10 stop | XRP | UP | 0.71 | 0.84 | 1.05 |
| 12-31 13:06 | +15 | XRP | UP | 0.70 | 0.91 | 1.85 |
