# Range-Scalp Bot

*Updated Mon Dec 07 05:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81453 | 71037 | 10416 (192) | 6 | $-22119.95 | -4.3% |
| **+10¢** | 60549 | 48359 | 12190 (240) | 8 | $-20930.06 | -5.5% |
| **+15¢** | 50727 | 37605 | 13122 (302) | 7 | $-18867.11 | -5.9% |
| **+20¢** | 45147 | 31340 | 13807 (376) | 8 | $-17091.42 | -6.0% |
| **+10¢ (15¢ stop)** | 98931 | 98676 | 255 (151) | 6 | $-36461.71 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 05:33 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-07 05:33 | +10 stop | SOL | DOWN | 0.71 | open |  |
| 12-07 05:33 | +10 | SOL | DOWN | 0.71 | open |  |
| 12-07 05:33 | +10 stop | BNB | DOWN | 0.69 | open |  |
| 12-07 05:33 | +10 stop | DOGE | UP | 0.49 | open |  |
| 12-07 05:33 | +10 | DOGE | UP | 0.49 | open |  |
| 12-07 05:33 | +5 | DOGE | UP | 0.49 | 0.56 | 0.34 |
| 12-07 05:33 | +5 | SOL | DOWN | 0.58 | 0.65 | 0.36 |
| 12-07 05:33 | +5 | XRP | UP | 0.58 | open |  |
| 12-07 05:32 | +10 | XRP | UP | 0.60 | open |  |
| 12-07 05:32 | +10 stop | BNB | UP | 0.44 | 0.55 | 0.74 |
| 12-07 05:32 | +10 stop | ZEC | DOWN | 0.70 | open |  |
| 12-07 05:32 | +10 | ZEC | DOWN | 0.70 | open |  |
| 12-07 05:32 | +5 | ZEC | DOWN | 0.70 | open |  |
| 12-07 05:32 | +5 | XRP | UP | 0.57 | 0.67 | 0.66 |
| 12-07 05:32 | +10 stop | DOGE | UP | 0.57 | 0.67 | 0.66 |
| 12-07 05:32 | +20 | DOGE | UP | 0.57 | open |  |
| 12-07 05:32 | +15 | DOGE | UP | 0.57 | open |  |
| 12-07 05:32 | +10 | DOGE | UP | 0.57 | 0.67 | 0.66 |
| 12-07 05:32 | +5 | DOGE | UP | 0.57 | 0.67 | 0.66 |
| 12-07 05:32 | +5 | HYPE | DOWN | 0.60 | 0.66 | 0.27 |
| 12-07 05:32 | +10 stop | SOL | DOWN | 0.50 | 0.60 | 0.65 |
| 12-07 05:32 | +20 | SOL | DOWN | 0.50 | 0.70 | 1.67 |
| 12-07 05:32 | +15 | SOL | DOWN | 0.50 | 0.65 | 1.16 |
| 12-07 05:32 | +10 | SOL | DOWN | 0.50 | 0.60 | 0.65 |
| 12-07 05:32 | +5 | SOL | DOWN | 0.50 | 0.58 | 0.44 |
| 12-07 05:31 | +10 stop | ZEC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-07 05:31 | +20 | ZEC | DOWN | 0.57 | open |  |
| 12-07 05:31 | +15 | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-07 05:31 | +10 | ZEC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-07 05:31 | +5 | ZEC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-07 05:31 | +10 stop | ETH | UP | 0.53 | open |  |
| 12-07 05:31 | +20 | ETH | UP | 0.53 | open |  |
| 12-07 05:31 | +15 | ETH | UP | 0.53 | open |  |
| 12-07 05:31 | +10 | ETH | UP | 0.53 | open |  |
| 12-07 05:31 | +5 | ETH | UP | 0.54 | open |  |
| 12-07 05:31 | +10 stop | BTC | UP | 0.59 | 0.42 | -2.05 |
| 12-07 05:31 | +20 | BTC | UP | 0.59 | open |  |
| 12-07 05:31 | +15 | BTC | UP | 0.59 | open |  |
| 12-07 05:31 | +10 | BTC | UP | 0.59 | open |  |
