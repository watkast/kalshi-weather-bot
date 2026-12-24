# Range-Scalp Bot

*Updated Thu Dec 24 00:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98023 | 85515 | 12508 (251) | 3 | $-26373.17 | -4.3% |
| **+10¢** | 72551 | 57910 | 14641 (307) | 4 | $-25022.44 | -5.5% |
| **+15¢** | 60739 | 44991 | 15748 (391) | 4 | $-22407.92 | -5.9% |
| **+20¢** | 54015 | 37452 | 16563 (483) | 4 | $-20188.37 | -6.0% |
| **+10¢ (15¢ stop)** | 118214 | 117872 | 342 (203) | 3 | $-42496.15 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 00:31 | +10 stop | SOL | DOWN | 0.62 | open |  |
| 12-24 00:31 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-24 00:31 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-24 00:31 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-24 00:31 | +5 | SOL | DOWN | 0.62 | 0.68 | 0.27 |
| 12-24 00:30 | +10 stop | NEAR | DOWN | 0.70 | open |  |
| 12-24 00:30 | +20 | NEAR | DOWN | 0.70 | open |  |
| 12-24 00:30 | +15 | NEAR | DOWN | 0.70 | open |  |
| 12-24 00:30 | +10 | NEAR | DOWN | 0.70 | open |  |
| 12-24 00:30 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-24 00:30 | +10 stop | HYPE | DOWN | 0.70 | 0.53 | -2.08 |
| 12-24 00:30 | +20 | HYPE | DOWN | 0.70 | open |  |
| 12-24 00:30 | +15 | HYPE | DOWN | 0.70 | open |  |
| 12-24 00:30 | +10 | HYPE | DOWN | 0.70 | open |  |
| 12-24 00:30 | +5 | HYPE | DOWN | 0.70 | open |  |
| 12-24 00:30 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 12-24 00:30 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-24 00:30 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-24 00:30 | +10 | BTC | DOWN | 0.70 | open |  |
| 12-24 00:30 | +5 | BTC | DOWN | 0.70 | open |  |
| 12-24 00:23 | +10 stop | DOGE | UP | 0.56 | 0.77 | 1.79 |
| 12-24 00:23 | +10 stop | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 12-24 00:23 | +20 | HYPE | UP | 0.66 | 0.95 | 2.69 |
| 12-24 00:23 | +15 | HYPE | UP | 0.66 | 0.95 | 2.69 |
| 12-24 00:23 | +10 | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 12-24 00:23 | +5 | HYPE | UP | 0.66 | 0.73 | 0.40 |
| 12-24 00:23 | +10 stop | NEAR | UP | 0.68 | 0.81 | 1.03 |
| 12-24 00:23 | +20 | NEAR | UP | 0.68 | 0.90 | 1.99 |
| 12-24 00:23 | +15 | NEAR | UP | 0.68 | 0.90 | 1.99 |
| 12-24 00:23 | +10 | NEAR | UP | 0.68 | 0.81 | 1.03 |
| 12-24 00:23 | +5 | NEAR | UP | 0.68 | 0.73 | 0.20 |
| 12-24 00:23 | +20 | ZEC | UP | 0.68 | 0.88 | 1.76 |
| 12-24 00:23 | +15 | ZEC | UP | 0.68 | 0.84 | 1.34 |
| 12-24 00:23 | +5 | ZEC | UP | 0.68 | 0.76 | 0.51 |
| 12-24 00:22 | +5 | DOGE | UP | 0.61 | 0.77 | 1.30 |
| 12-24 00:21 | +10 stop | DOGE | UP | 0.63 | 0.46 | -2.05 |
| 12-24 00:21 | +10 stop | ZEC | UP | 0.69 | 0.80 | 0.83 |
| 12-24 00:21 | +10 | ZEC | UP | 0.69 | 0.80 | 0.83 |
| 12-24 00:21 | +5 | ZEC | UP | 0.69 | 0.78 | 0.62 |
| 12-24 00:21 | +15 | HYPE | UP | 0.63 | 0.78 | 1.20 |
