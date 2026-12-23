# Range-Scalp Bot

*Updated Wed Dec 23 13:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97380 | 84949 | 12431 (251) | 1 | $-26210.76 | -4.3% |
| **+10¢** | 72080 | 57534 | 14546 (307) | 2 | $-24850.66 | -5.5% |
| **+15¢** | 60343 | 44697 | 15646 (391) | 2 | $-22255.50 | -5.9% |
| **+20¢** | 53655 | 37198 | 16457 (483) | 3 | $-20070.12 | -6.0% |
| **+10¢ (15¢ stop)** | 117467 | 117125 | 342 (203) | 0 | $-42333.95 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 13:26 | +10 stop | SOL | UP | 0.70 | 0.41 | -3.22 |
| 12-23 13:25 | +10 stop | BNB | DOWN | 0.54 | 0.25 | -3.22 |
| 12-23 13:25 | +20 | BNB | DOWN | 0.54 | 0.80 | 2.30 |
| 12-23 13:25 | +15 | BNB | DOWN | 0.54 | 0.80 | 2.30 |
| 12-23 13:25 | +10 | BNB | DOWN | 0.54 | 0.65 | 0.76 |
| 12-23 13:25 | +5 | BNB | DOWN | 0.54 | 0.65 | 0.76 |
| 12-23 13:25 | +5 | BTC | DOWN | 0.61 | 0.84 | 2.03 |
| 12-23 13:23 | +10 stop | HYPE | UP | 0.56 | 0.68 | 0.86 |
| 12-23 13:23 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-23 13:23 | +10 stop | BTC | DOWN | 0.67 | 0.37 | -3.33 |
| 12-23 13:23 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-23 13:23 | +15 | BTC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-23 13:23 | +10 | BTC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-23 13:23 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-23 13:23 | +10 stop | NEAR | UP | 0.66 | 0.79 | 1.02 |
| 12-23 13:22 | +10 stop | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-23 13:22 | +20 | ZEC | UP | 0.57 | 0.81 | 2.11 |
| 12-23 13:22 | +15 | ZEC | UP | 0.57 | 0.75 | 1.48 |
| 12-23 13:22 | +10 | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-23 13:22 | +5 | ZEC | UP | 0.57 | 0.65 | 0.46 |
| 12-23 13:22 | +10 stop | SOL | DOWN | 0.67 | 0.46 | -2.41 |
| 12-23 13:22 | +5 | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 12-23 13:22 | +10 stop | HYPE | DOWN | 0.64 | 0.45 | -2.22 |
| 12-23 13:20 | +10 stop | NEAR | DOWN | 0.70 | 0.51 | -2.23 |
| 12-23 13:20 | +10 | NEAR | DOWN | 0.70 | open |  |
| 12-23 13:20 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-23 13:19 | +10 stop | SOL | UP | 0.59 | 0.22 | -4.00 |
| 12-23 13:19 | +20 | SOL | UP | 0.59 | open |  |
| 12-23 13:19 | +15 | SOL | UP | 0.59 | open |  |
| 12-23 13:19 | +10 | SOL | UP | 0.59 | open |  |
| 12-23 13:19 | +10 stop | BNB | DOWN | 0.59 | 0.86 | 2.44 |
| 12-23 13:19 | +10 | BNB | DOWN | 0.60 | 0.86 | 2.34 |
| 12-23 13:19 | +5 | BNB | DOWN | 0.60 | 0.86 | 2.34 |
| 12-23 13:19 | +5 | BTC | DOWN | 0.64 | 0.86 | 1.94 |
| 12-23 13:19 | +10 stop | NEAR | UP | 0.51 | 0.28 | -2.63 |
| 12-23 13:18 | +10 stop | HYPE | UP | 0.66 | 0.49 | -2.04 |
| 12-23 13:18 | +5 | BTC | DOWN | 0.50 | 0.55 | 0.14 |
| 12-23 13:18 | +5 | ZEC | UP | 0.68 | 0.75 | 0.40 |
| 12-23 13:18 | +20 | BTC | DOWN | 0.59 | 0.86 | 2.44 |
| 12-23 13:18 | +15 | BTC | DOWN | 0.59 | 0.86 | 2.44 |
