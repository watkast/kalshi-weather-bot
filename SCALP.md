# Range-Scalp Bot

*Updated Sun Nov 29 01:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75204 | 65623 | 9581 (172) | 5 | $-20129.54 | -4.3% |
| **+10¢** | 56019 | 44837 | 11182 (218) | 3 | $-18690.19 | -5.3% |
| **+15¢** | 46898 | 34855 | 12043 (276) | 7 | $-16732.87 | -5.7% |
| **+20¢** | 41724 | 29051 | 12673 (344) | 7 | $-15069.39 | -5.8% |
| **+10¢ (15¢ stop)** | 91524 | 91304 | 220 (136) | 1 | $-33801.38 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 01:07 | +5 | BTC | DOWN | 0.68 | open |  |
| 11-29 01:06 | +10 stop | ZEC | DOWN | 0.54 | 0.33 | -2.44 |
| 11-29 01:06 | +5 | ZEC | DOWN | 0.52 | open |  |
| 11-29 01:06 | +10 stop | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 11-29 01:06 | +15 | BTC | DOWN | 0.59 | open |  |
| 11-29 01:06 | +10 | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 11-29 01:06 | +5 | BTC | DOWN | 0.59 | 0.65 | 0.27 |
| 11-29 01:06 | +10 stop | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 11-29 01:05 | +10 stop | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 11-29 01:05 | +10 stop | NEAR | UP | 0.66 | 0.78 | 0.91 |
| 11-29 01:04 | +5 | ZEC | UP | 0.47 | 0.60 | 0.95 |
| 11-29 01:04 | +10 stop | ETH | DOWN | 0.55 | 0.69 | 1.07 |
| 11-29 01:04 | +10 stop | HYPE | UP | 0.57 | open |  |
| 11-29 01:03 | +10 | BTC | UP | 0.63 | 0.75 | 0.89 |
| 11-29 01:03 | +5 | BTC | UP | 0.63 | 0.75 | 0.89 |
| 11-29 01:03 | +10 stop | ZEC | UP | 0.61 | 0.45 | -1.95 |
| 11-29 01:03 | +20 | ZEC | UP | 0.61 | open |  |
| 11-29 01:03 | +15 | ZEC | UP | 0.61 | open |  |
| 11-29 01:03 | +10 | ZEC | UP | 0.61 | 0.72 | 0.78 |
| 11-29 01:03 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 11-29 01:03 | +10 stop | SOL | UP | 0.53 | 0.30 | -2.63 |
| 11-29 01:03 | +10 stop | NEAR | UP | 0.59 | 0.69 | 0.68 |
| 11-29 01:03 | +5 | BTC | UP | 0.64 | 0.69 | 0.18 |
| 11-29 01:03 | +10 stop | DOGE | UP | 0.59 | 0.70 | 0.78 |
| 11-29 01:02 | +10 stop | BTC | UP | 0.67 | 0.52 | -1.84 |
| 11-29 01:02 | +10 stop | BNB | UP | 0.71 | 0.81 | 0.74 |
| 11-29 01:02 | +20 | BNB | UP | 0.71 | open |  |
| 11-29 01:02 | +15 | BNB | UP | 0.71 | open |  |
| 11-29 01:02 | +10 | BNB | UP | 0.71 | 0.81 | 0.74 |
| 11-29 01:02 | +5 | BNB | UP | 0.71 | 0.79 | 0.53 |
| 11-29 01:02 | +10 stop | BTC | DOWN | 0.50 | 0.61 | 0.75 |
| 11-29 01:02 | +10 stop | DOGE | DOWN | 0.61 | 0.39 | -2.54 |
| 11-29 01:02 | +20 | DOGE | DOWN | 0.61 | open |  |
| 11-29 01:02 | +15 | DOGE | DOWN | 0.61 | open |  |
| 11-29 01:02 | +10 | DOGE | DOWN | 0.61 | open |  |
| 11-29 01:02 | +5 | DOGE | DOWN | 0.61 | open |  |
| 11-29 01:02 | +10 stop | NEAR | DOWN | 0.70 | 0.34 | -3.91 |
| 11-29 01:02 | +20 | NEAR | DOWN | 0.70 | open |  |
| 11-29 01:02 | +15 | NEAR | DOWN | 0.70 | open |  |
| 11-29 01:02 | +10 | NEAR | DOWN | 0.70 | open |  |
