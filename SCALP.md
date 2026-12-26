# Range-Scalp Bot

*Updated Sat Dec 26 13:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101680 | 88743 | 12937 (268) | 0 | $-27000.63 | -4.2% |
| **+10¢** | 75182 | 60017 | 15165 (327) | 0 | $-25757.38 | -5.5% |
| **+15¢** | 62881 | 46584 | 16297 (410) | 0 | $-23029.91 | -5.8% |
| **+20¢** | 55938 | 38781 | 17157 (509) | 1 | $-20767.70 | -5.9% |
| **+10¢ (15¢ stop)** | 122381 | 122015 | 366 (219) | 0 | $-43566.74 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 13:04 | +10 stop | NEAR | UP | 0.68 | 0.84 | 1.34 |
| 12-26 13:04 | +20 | NEAR | UP | 0.68 | open |  |
| 12-26 13:04 | +15 | NEAR | UP | 0.68 | 0.84 | 1.34 |
| 12-26 13:04 | +10 | NEAR | UP | 0.68 | 0.84 | 1.34 |
| 12-26 13:04 | +5 | NEAR | UP | 0.68 | 0.75 | 0.40 |
| 12-26 13:02 | +10 stop | ZEC | UP | 0.65 | 0.79 | 1.12 |
| 12-26 13:02 | +20 | ZEC | UP | 0.65 | 0.85 | 1.75 |
| 12-26 13:02 | +15 | ZEC | UP | 0.65 | 0.85 | 1.75 |
| 12-26 13:02 | +10 | ZEC | UP | 0.65 | 0.79 | 1.12 |
| 12-26 13:02 | +5 | ZEC | UP | 0.65 | 0.74 | 0.60 |
| 12-26 12:58 | +10 stop | HYPE | UP | 0.56 | 0.82 | 2.31 |
| 12-26 12:58 | +5 | HYPE | UP | 0.59 | 0.82 | 2.02 |
| 12-26 12:57 | +10 stop | NEAR | DOWN | 0.65 | 0.79 | 1.12 |
| 12-26 12:57 | +20 | NEAR | DOWN | 0.65 | 0.85 | 1.75 |
| 12-26 12:57 | +15 | NEAR | DOWN | 0.65 | 0.85 | 1.75 |
| 12-26 12:57 | +10 | NEAR | DOWN | 0.65 | 0.79 | 1.12 |
| 12-26 12:57 | +5 | NEAR | DOWN | 0.65 | 0.73 | 0.50 |
| 12-26 12:56 | +10 stop | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-26 12:56 | +20 | HYPE | DOWN | 0.54 | yes | -5.58 |
| 12-26 12:56 | +10 stop | HYPE | DOWN | 0.57 | 0.40 | -2.05 |
| 12-26 12:56 | +15 | HYPE | DOWN | 0.57 | yes | -5.88 |
| 12-26 12:56 | +10 | HYPE | DOWN | 0.57 | yes | -5.88 |
| 12-26 12:56 | +5 | HYPE | DOWN | 0.57 | 0.65 | 0.46 |
| 12-26 12:56 | +10 stop | HYPE | UP | 0.46 | 0.61 | 1.15 |
| 12-26 12:56 | +15 | HYPE | UP | 0.46 | 0.61 | 1.15 |
| 12-26 12:56 | +10 | HYPE | UP | 0.47 | 0.61 | 1.05 |
| 12-26 12:56 | +5 | HYPE | UP | 0.46 | 0.61 | 1.15 |
| 12-26 12:54 | +10 stop | HYPE | DOWN | 0.42 | 0.58 | 1.24 |
| 12-26 12:54 | +20 | HYPE | DOWN | 0.43 | 0.65 | 1.86 |
| 12-26 12:54 | +15 | HYPE | DOWN | 0.42 | 0.58 | 1.24 |
| 12-26 12:54 | +10 | HYPE | DOWN | 0.43 | 0.58 | 1.14 |
| 12-26 12:54 | +5 | HYPE | DOWN | 0.46 | 0.58 | 0.84 |
| 12-26 12:54 | +10 stop | BNB | UP | 0.56 | 0.75 | 1.58 |
| 12-26 12:54 | +10 stop | BTC | UP | 0.55 | 0.67 | 0.86 |
| 12-26 12:54 | +10 stop | ZEC | UP | 0.60 | 0.86 | 2.34 |
| 12-26 12:53 | +10 stop | SOL | UP | 0.67 | 0.81 | 1.13 |
| 12-26 12:52 | +10 stop | BNB | DOWN | 0.66 | 0.40 | -2.93 |
| 12-26 12:51 | +10 stop | BTC | DOWN | 0.68 | 0.42 | -2.94 |
| 12-26 12:51 | +15 | BTC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-26 12:51 | +10 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
