# Range-Scalp Bot

*Updated Sat Dec 05 18:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79728 | 69528 | 10200 (183) | 5 | $-21740.63 | -4.3% |
| **+10¢** | 59286 | 47344 | 11942 (229) | 5 | $-20602.13 | -5.5% |
| **+15¢** | 49659 | 36809 | 12850 (290) | 5 | $-18525.59 | -5.9% |
| **+20¢** | 44211 | 30689 | 13522 (364) | 5 | $-16774.02 | -6.0% |
| **+10¢ (15¢ stop)** | 96947 | 96705 | 242 (145) | 0 | $-35914.55 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 18:54 | +10 stop | XRP | UP | 0.71 | 0.83 | 0.97 |
| 12-05 18:53 | +10 stop | BNB | UP | 0.69 | 0.79 | 0.73 |
| 12-05 18:53 | +10 stop | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-05 18:53 | +20 | BTC | UP | 0.68 | 0.96 | 2.58 |
| 12-05 18:53 | +15 | BTC | UP | 0.68 | 0.86 | 1.55 |
| 12-05 18:53 | +10 | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-05 18:53 | +5 | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-05 18:53 | +10 stop | XRP | DOWN | 0.60 | 0.45 | -1.85 |
| 12-05 18:51 | +10 stop | XRP | UP | 0.65 | 0.40 | -2.85 |
| 12-05 18:50 | +10 stop | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-05 18:49 | +10 stop | SOL | UP | 0.61 | 0.72 | 0.76 |
| 12-05 18:49 | +10 stop | BTC | UP | 0.61 | 0.73 | 0.89 |
| 12-05 18:49 | +10 stop | HYPE | UP | 0.68 | 0.79 | 0.82 |
| 12-05 18:49 | +10 stop | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 12-05 18:49 | +20 | ZEC | UP | 0.70 | 0.91 | 1.90 |
| 12-05 18:49 | +15 | ZEC | UP | 0.70 | 0.88 | 1.57 |
| 12-05 18:49 | +10 | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 12-05 18:49 | +5 | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 12-05 18:49 | +10 stop | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-05 18:48 | +10 stop | NEAR | UP | 0.60 | 0.74 | 1.09 |
| 12-05 18:47 | +10 stop | BTC | DOWN | 0.54 | 0.39 | -1.85 |
| 12-05 18:47 | +10 stop | XRP | DOWN | 0.67 | 0.49 | -2.14 |
| 12-05 18:47 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-05 18:47 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-05 18:47 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-05 18:47 | +5 | XRP | DOWN | 0.68 | open |  |
| 12-05 18:47 | +10 stop | SOL | DOWN | 0.61 | 0.43 | -2.15 |
| 12-05 18:47 | +20 | SOL | DOWN | 0.61 | open |  |
| 12-05 18:47 | +15 | SOL | DOWN | 0.61 | open |  |
| 12-05 18:47 | +10 | SOL | DOWN | 0.61 | open |  |
| 12-05 18:47 | +5 | SOL | DOWN | 0.61 | open |  |
| 12-05 18:47 | +10 stop | BNB | DOWN | 0.59 | 0.40 | -2.24 |
| 12-05 18:47 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-05 18:47 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-05 18:47 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-05 18:47 | +5 | BNB | DOWN | 0.59 | open |  |
| 12-05 18:47 | +10 stop | HYPE | DOWN | 0.55 | 0.40 | -1.85 |
| 12-05 18:47 | +20 | HYPE | DOWN | 0.55 | open |  |
| 12-05 18:47 | +15 | HYPE | DOWN | 0.55 | open |  |
| 12-05 18:47 | +10 | HYPE | DOWN | 0.55 | open |  |
