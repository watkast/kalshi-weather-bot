# Range-Scalp Bot

*Updated Thu Dec 24 10:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98506 | 85953 | 12553 (253) | 5 | $-26371.54 | -4.3% |
| **+10¢** | 72897 | 58194 | 14703 (309) | 5 | $-25062.00 | -5.5% |
| **+15¢** | 61032 | 45222 | 15810 (393) | 6 | $-22394.65 | -5.9% |
| **+20¢** | 54267 | 37635 | 16632 (487) | 6 | $-20185.82 | -5.9% |
| **+10¢ (15¢ stop)** | 118785 | 118442 | 343 (203) | 4 | $-42683.34 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 10:08 | +10 stop | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 10:08 | +10 | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 10:08 | +5 | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 10:08 | +10 stop | ETH | DOWN | 0.69 | open |  |
| 12-24 10:08 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-24 10:07 | +10 stop | HYPE | DOWN | 0.61 | open |  |
| 12-24 10:07 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-24 10:07 | +5 | HYPE | DOWN | 0.65 | open |  |
| 12-24 10:07 | +10 stop | XRP | UP | 0.66 | open |  |
| 12-24 10:07 | +20 | XRP | UP | 0.66 | open |  |
| 12-24 10:07 | +15 | XRP | UP | 0.66 | open |  |
| 12-24 10:07 | +10 | XRP | UP | 0.66 | open |  |
| 12-24 10:07 | +5 | XRP | UP | 0.66 | open |  |
| 12-24 10:07 | +15 | ETH | DOWN | 0.71 | open |  |
| 12-24 10:07 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-24 10:07 | +5 | ETH | DOWN | 0.71 | open |  |
| 12-24 10:07 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-24 10:07 | +10 stop | BTC | DOWN | 0.62 | open |  |
| 12-24 10:06 | +5 | ETH | DOWN | 0.61 | 0.69 | 0.48 |
| 12-24 10:06 | +10 stop | BTC | UP | 0.51 | 0.61 | 0.65 |
| 12-24 10:06 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-24 10:06 | +10 stop | ETH | DOWN | 0.61 | 0.71 | 0.68 |
| 12-24 10:04 | +5 | XRP | UP | 0.63 | 0.77 | 1.10 |
| 12-24 10:04 | +10 stop | SOL | UP | 0.65 | 0.76 | 0.81 |
| 12-24 10:04 | +10 | SOL | UP | 0.65 | 0.76 | 0.81 |
| 12-24 10:04 | +5 | SOL | UP | 0.65 | 0.76 | 0.81 |
| 12-24 10:03 | +10 stop | BTC | UP | 0.59 | 0.73 | 1.09 |
| 12-24 10:03 | +5 | SOL | UP | 0.61 | 0.70 | 0.58 |
| 12-24 10:03 | +5 | XRP | UP | 0.58 | 0.63 | 0.15 |
| 12-24 10:02 | +10 stop | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-24 10:02 | +20 | HYPE | DOWN | 0.57 | open |  |
| 12-24 10:02 | +15 | HYPE | DOWN | 0.57 | open |  |
| 12-24 10:02 | +10 | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-24 10:02 | +5 | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-24 10:02 | +5 | ZEC | DOWN | 0.70 | 0.79 | 0.63 |
| 12-24 10:02 | +10 stop | BNB | DOWN | 0.58 | 0.73 | 1.18 |
| 12-24 10:02 | +10 stop | DOGE | UP | 0.60 | 0.77 | 1.40 |
| 12-24 10:02 | +10 stop | SOL | UP | 0.59 | 0.70 | 0.78 |
| 12-24 10:02 | +20 | SOL | UP | 0.59 | 0.85 | 2.34 |
| 12-24 10:02 | +15 | SOL | UP | 0.59 | 0.76 | 1.40 |
