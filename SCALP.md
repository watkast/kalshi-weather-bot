# Range-Scalp Bot

*Updated Tue Dec 22 21:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96433 | 84117 | 12316 (251) | 4 | $-25944.82 | -4.3% |
| **+10¢** | 71393 | 56981 | 14412 (307) | 4 | $-24602.06 | -5.5% |
| **+15¢** | 59756 | 44250 | 15506 (391) | 7 | $-22102.62 | -5.9% |
| **+20¢** | 53121 | 36810 | 16311 (481) | 8 | $-20008.03 | -6.0% |
| **+10¢ (15¢ stop)** | 116396 | 116054 | 342 (203) | 4 | $-42040.93 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 21:02 | +5 | NEAR | UP | 0.63 | open |  |
| 12-22 21:02 | +10 stop | HYPE | UP | 0.67 | open |  |
| 12-22 21:02 | +10 | HYPE | UP | 0.67 | open |  |
| 12-22 21:02 | +5 | HYPE | UP | 0.67 | open |  |
| 12-22 21:02 | +5 | XRP | DOWN | 0.70 | open |  |
| 12-22 21:02 | +10 stop | NEAR | UP | 0.56 | open |  |
| 12-22 21:02 | +20 | NEAR | UP | 0.56 | open |  |
| 12-22 21:02 | +15 | NEAR | UP | 0.56 | open |  |
| 12-22 21:02 | +10 | NEAR | UP | 0.56 | open |  |
| 12-22 21:02 | +5 | NEAR | UP | 0.58 | 0.63 | 0.15 |
| 12-22 21:01 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-22 21:01 | +10 stop | HYPE | UP | 0.55 | 0.66 | 0.76 |
| 12-22 21:01 | +20 | HYPE | UP | 0.56 | open |  |
| 12-22 21:01 | +15 | HYPE | UP | 0.56 | open |  |
| 12-22 21:01 | +10 | HYPE | UP | 0.56 | 0.66 | 0.66 |
| 12-22 21:01 | +5 | HYPE | UP | 0.56 | 0.66 | 0.66 |
| 12-22 21:01 | +5 | BNB | DOWN | 0.70 | open |  |
| 12-22 21:01 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-22 21:01 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-22 21:01 | +20 | BTC | DOWN | 0.63 | open |  |
| 12-22 21:01 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-22 21:01 | +10 | BTC | DOWN | 0.61 | 0.73 | 0.89 |
| 12-22 21:01 | +5 | BTC | DOWN | 0.61 | 0.69 | 0.48 |
| 12-22 21:01 | +10 stop | BNB | DOWN | 0.59 | 0.73 | 1.09 |
| 12-22 21:01 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-22 21:01 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-22 21:01 | +10 | BNB | DOWN | 0.59 | 0.73 | 1.09 |
| 12-22 21:01 | +5 | BNB | DOWN | 0.59 | 0.64 | 0.16 |
| 12-22 21:01 | +10 stop | ETH | DOWN | 0.50 | open |  |
| 12-22 21:01 | +20 | ETH | DOWN | 0.50 | open |  |
| 12-22 21:01 | +15 | ETH | DOWN | 0.50 | open |  |
| 12-22 21:01 | +10 | ETH | DOWN | 0.50 | open |  |
| 12-22 21:01 | +5 | ETH | DOWN | 0.50 | 0.58 | 0.44 |
| 12-22 21:01 | +10 stop | SOL | DOWN | 0.58 | 0.71 | 0.97 |
| 12-22 21:01 | +20 | SOL | DOWN | 0.58 | open |  |
| 12-22 21:01 | +15 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-22 21:01 | +10 | SOL | DOWN | 0.58 | 0.71 | 0.97 |
| 12-22 21:01 | +5 | SOL | DOWN | 0.58 | 0.63 | 0.15 |
| 12-22 21:01 | +10 stop | XRP | DOWN | 0.59 | 0.69 | 0.68 |
| 12-22 21:01 | +20 | XRP | DOWN | 0.59 | open |  |
