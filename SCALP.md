# Range-Scalp Bot

*Updated Sun Dec 27 06:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102730 | 89659 | 13071 (269) | 5 | $-27331.30 | -4.2% |
| **+10¢** | 75940 | 60613 | 15327 (328) | 5 | $-26120.80 | -5.5% |
| **+15¢** | 63516 | 47050 | 16466 (411) | 5 | $-23326.01 | -5.9% |
| **+20¢** | 56505 | 39171 | 17334 (511) | 5 | $-21033.42 | -5.9% |
| **+10¢ (15¢ stop)** | 123621 | 123255 | 366 (219) | 3 | $-43974.22 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 06:09 | +5 | BNB | UP | 0.29 | 0.58 | 2.57 |
| 12-27 06:09 | +15 | SOL | UP | 0.67 | open |  |
| 12-27 06:09 | +5 | SOL | UP | 0.67 | open |  |
| 12-27 06:07 | +10 stop | BNB | UP | 0.67 | 0.22 | -4.74 |
| 12-27 06:07 | +10 stop | SOL | UP | 0.68 | open |  |
| 12-27 06:07 | +10 | SOL | UP | 0.68 | open |  |
| 12-27 06:07 | +5 | SOL | UP | 0.68 | 0.76 | 0.51 |
| 12-27 06:07 | +5 | BTC | UP | 0.65 | open |  |
| 12-27 06:06 | +10 stop | HYPE | DOWN | 0.60 | 0.72 | 0.88 |
| 12-27 06:06 | +5 | XRP | UP | 0.66 | open |  |
| 12-27 06:06 | +20 | HYPE | DOWN | 0.59 | 0.90 | 2.89 |
| 12-27 06:06 | +15 | HYPE | DOWN | 0.59 | 0.78 | 1.60 |
| 12-27 06:06 | +10 | HYPE | DOWN | 0.59 | 0.72 | 0.98 |
| 12-27 06:06 | +5 | HYPE | DOWN | 0.59 | 0.72 | 0.98 |
| 12-27 06:05 | +10 stop | BNB | DOWN | 0.59 | 0.35 | -2.73 |
| 12-27 06:05 | +5 | XRP | UP | 0.58 | 0.63 | 0.15 |
| 12-27 06:04 | +10 | HYPE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 06:04 | +5 | HYPE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 06:04 | +10 stop | HYPE | DOWN | 0.71 | 0.56 | -1.83 |
| 12-27 06:04 | +5 | ZEC | DOWN | 0.53 | open |  |
| 12-27 06:03 | +10 stop | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-27 06:03 | +15 | HYPE | DOWN | 0.57 | 0.77 | 1.69 |
| 12-27 06:03 | +10 | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-27 06:03 | +5 | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-27 06:03 | +5 | SOL | UP | 0.61 | 0.69 | 0.48 |
| 12-27 06:03 | +10 stop | BNB | UP | 0.68 | 0.52 | -1.94 |
| 12-27 06:03 | +10 | BNB | UP | 0.68 | open |  |
| 12-27 06:03 | +5 | BNB | UP | 0.68 | 0.73 | 0.20 |
| 12-27 06:03 | +5 | HYPE | DOWN | 0.57 | 0.66 | 0.56 |
| 12-27 06:03 | +5 | ETH | UP | 0.61 | open |  |
| 12-27 06:03 | +5 | SOL | UP | 0.58 | 0.63 | 0.15 |
| 12-27 06:02 | +10 stop | ETH | UP | 0.54 | open |  |
| 12-27 06:02 | +5 | ETH | UP | 0.54 | 0.61 | 0.35 |
| 12-27 06:02 | +10 stop | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 06:02 | +20 | NEAR | DOWN | 0.67 | 0.88 | 1.86 |
| 12-27 06:02 | +15 | NEAR | DOWN | 0.67 | 0.84 | 1.44 |
| 12-27 06:02 | +10 | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-27 06:02 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-27 06:02 | +10 stop | HYPE | DOWN | 0.50 | 0.66 | 1.26 |
| 12-27 06:02 | +20 | HYPE | DOWN | 0.50 | 0.70 | 1.67 |
