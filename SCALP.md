# Range-Scalp Bot

*Updated Wed Dec 23 07:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97127 | 84721 | 12406 (251) | 6 | $-26185.61 | -4.3% |
| **+10¢** | 71896 | 57379 | 14517 (307) | 6 | $-24831.97 | -5.5% |
| **+15¢** | 60182 | 44565 | 15617 (391) | 6 | $-22286.13 | -5.9% |
| **+20¢** | 53514 | 37086 | 16428 (483) | 7 | $-20128.42 | -6.0% |
| **+10¢ (15¢ stop)** | 117184 | 116842 | 342 (203) | 2 | $-42248.94 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 07:33 | +10 stop | SOL | DOWN | 0.66 | open |  |
| 12-23 07:33 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-23 07:33 | +20 | BNB | DOWN | 0.70 | open |  |
| 12-23 07:33 | +15 | BNB | DOWN | 0.69 | 0.84 | 1.25 |
| 12-23 07:33 | +10 | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-23 07:33 | +5 | BNB | DOWN | 0.70 | 0.79 | 0.63 |
| 12-23 07:32 | +5 | DOGE | UP | 0.59 | open |  |
| 12-23 07:32 | +10 stop | NEAR | UP | 0.68 | open |  |
| 12-23 07:32 | +10 | NEAR | UP | 0.68 | open |  |
| 12-23 07:32 | +5 | NEAR | UP | 0.68 | open |  |
| 12-23 07:32 | +5 | BTC | DOWN | 0.60 | 0.74 | 1.09 |
| 12-23 07:31 | +10 stop | ZEC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-23 07:31 | +20 | ZEC | DOWN | 0.58 | 0.81 | 2.01 |
| 12-23 07:31 | +15 | ZEC | DOWN | 0.58 | 0.81 | 2.01 |
| 12-23 07:31 | +10 | ZEC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-23 07:31 | +5 | ZEC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-23 07:31 | +10 stop | DOGE | UP | 0.61 | 0.44 | -2.04 |
| 12-23 07:31 | +20 | DOGE | UP | 0.61 | open |  |
| 12-23 07:31 | +15 | DOGE | UP | 0.61 | open |  |
| 12-23 07:31 | +10 | DOGE | UP | 0.61 | open |  |
| 12-23 07:31 | +5 | DOGE | UP | 0.61 | 0.66 | 0.18 |
| 12-23 07:31 | +10 stop | XRP | UP | 0.64 | 0.49 | -1.85 |
| 12-23 07:31 | +20 | XRP | UP | 0.64 | open |  |
| 12-23 07:31 | +15 | XRP | UP | 0.64 | open |  |
| 12-23 07:31 | +10 | XRP | UP | 0.64 | open |  |
| 12-23 07:31 | +5 | XRP | UP | 0.64 | open |  |
| 12-23 07:31 | +10 stop | BTC | DOWN | 0.57 | 0.74 | 1.38 |
| 12-23 07:31 | +20 | BTC | DOWN | 0.57 | 0.77 | 1.69 |
| 12-23 07:31 | +15 | BTC | DOWN | 0.57 | 0.74 | 1.38 |
| 12-23 07:31 | +10 | BTC | DOWN | 0.56 | 0.74 | 1.48 |
| 12-23 07:31 | +5 | BTC | DOWN | 0.55 | 0.63 | 0.45 |
| 12-23 07:30 | +10 stop | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-23 07:30 | +20 | NEAR | UP | 0.56 | open |  |
| 12-23 07:30 | +15 | NEAR | UP | 0.56 | open |  |
| 12-23 07:30 | +10 | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-23 07:30 | +5 | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-23 07:30 | +10 stop | HYPE | UP | 0.63 | 0.44 | -2.25 |
| 12-23 07:30 | +20 | HYPE | UP | 0.63 | open |  |
| 12-23 07:30 | +15 | HYPE | UP | 0.63 | open |  |
| 12-23 07:30 | +10 | HYPE | UP | 0.63 | open |  |
