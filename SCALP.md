# Range-Scalp Bot

*Updated Sat Dec 26 22:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102115 | 89110 | 13005 (268) | 0 | $-27232.49 | -4.2% |
| **+10¢** | 75510 | 60270 | 15240 (327) | 4 | $-25956.01 | -5.5% |
| **+15¢** | 63162 | 46791 | 16371 (410) | 4 | $-23169.75 | -5.9% |
| **+20¢** | 56194 | 38962 | 17232 (509) | 4 | $-20861.38 | -5.9% |
| **+10¢ (15¢ stop)** | 122909 | 122543 | 366 (219) | 4 | $-43751.51 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 22:30 | +10 stop | BTC | DOWN | 0.68 | open |  |
| 12-26 22:30 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-26 22:30 | +15 | BTC | DOWN | 0.68 | open |  |
| 12-26 22:30 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-26 22:30 | +5 | BTC | DOWN | 0.68 | 0.74 | 0.30 |
| 12-26 22:30 | +10 stop | NEAR | DOWN | 0.60 | open |  |
| 12-26 22:30 | +20 | NEAR | DOWN | 0.60 | open |  |
| 12-26 22:30 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-26 22:30 | +10 | NEAR | DOWN | 0.61 | open |  |
| 12-26 22:30 | +5 | NEAR | DOWN | 0.61 | 0.69 | 0.48 |
| 12-26 22:30 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-26 22:30 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-26 22:30 | +15 | SOL | DOWN | 0.63 | open |  |
| 12-26 22:30 | +10 | SOL | DOWN | 0.63 | open |  |
| 12-26 22:30 | +5 | SOL | DOWN | 0.63 | 0.70 | 0.38 |
| 12-26 22:30 | +10 stop | XRP | DOWN | 0.66 | open |  |
| 12-26 22:30 | +20 | XRP | DOWN | 0.66 | open |  |
| 12-26 22:30 | +15 | XRP | DOWN | 0.66 | open |  |
| 12-26 22:30 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-26 22:30 | +5 | XRP | DOWN | 0.67 | 0.74 | 0.40 |
| 12-26 22:10 | +5 | HYPE | DOWN | 0.71 | 0.76 | 0.22 |
| 12-26 22:09 | +10 stop | HYPE | UP | 0.51 | 0.27 | -2.72 |
| 12-26 22:09 | +10 | HYPE | UP | 0.51 | no | -5.28 |
| 12-26 22:09 | +5 | HYPE | UP | 0.51 | 0.58 | 0.34 |
| 12-26 22:04 | +10 stop | HYPE | UP | 0.68 | 0.79 | 0.82 |
| 12-26 22:04 | +20 | HYPE | UP | 0.68 | no | -6.96 |
| 12-26 22:04 | +15 | HYPE | UP | 0.68 | no | -6.99 |
| 12-26 22:04 | +10 | HYPE | UP | 0.68 | 0.79 | 0.82 |
| 12-26 22:04 | +5 | HYPE | UP | 0.68 | 0.79 | 0.82 |
| 12-26 22:01 | +10 stop | BNB | UP | 0.66 | 0.88 | 1.96 |
| 12-26 22:01 | +20 | BNB | UP | 0.66 | 0.88 | 1.96 |
| 12-26 22:01 | +15 | BNB | UP | 0.66 | 0.88 | 1.96 |
| 12-26 22:01 | +10 | BNB | UP | 0.66 | 0.88 | 1.96 |
| 12-26 22:01 | +5 | BNB | UP | 0.66 | 0.88 | 1.96 |
| 12-26 22:01 | +10 stop | NEAR | UP | 0.65 | 0.79 | 1.12 |
| 12-26 22:01 | +20 | NEAR | UP | 0.65 | 0.85 | 1.75 |
| 12-26 22:01 | +15 | NEAR | UP | 0.65 | 0.85 | 1.75 |
| 12-26 22:01 | +10 | NEAR | UP | 0.65 | 0.79 | 1.12 |
| 12-26 22:01 | +5 | NEAR | UP | 0.65 | 0.79 | 1.12 |
| 12-26 22:01 | +15 | SOL | UP | 0.71 | 0.88 | 1.47 |
