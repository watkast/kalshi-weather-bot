# Range-Scalp Bot

*Updated Fri Dec 04 12:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78540 | 68506 | 10034 (177) | 4 | $-21296.06 | -4.3% |
| **+10¢** | 58420 | 46680 | 11740 (223) | 5 | $-20095.24 | -5.5% |
| **+15¢** | 48933 | 36292 | 12641 (284) | 5 | $-18092.06 | -5.9% |
| **+20¢** | 43547 | 30243 | 13304 (355) | 5 | $-16419.33 | -6.0% |
| **+10¢ (15¢ stop)** | 95554 | 95318 | 236 (139) | 5 | $-35526.31 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 12:01 | +10 stop | SOL | DOWN | 0.65 | open |  |
| 12-04 12:01 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-04 12:01 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-04 12:01 | +10 | SOL | DOWN | 0.65 | open |  |
| 12-04 12:01 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-04 12:01 | +10 stop | DOGE | DOWN | 0.65 | open |  |
| 12-04 12:01 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-04 12:01 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-04 12:01 | +10 | DOGE | DOWN | 0.68 | open |  |
| 12-04 12:01 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-04 12:01 | +10 stop | NEAR | UP | 0.53 | open |  |
| 12-04 12:01 | +20 | NEAR | UP | 0.53 | open |  |
| 12-04 12:01 | +15 | NEAR | UP | 0.53 | open |  |
| 12-04 12:01 | +10 | NEAR | UP | 0.53 | open |  |
| 12-04 12:01 | +5 | NEAR | UP | 0.53 | open |  |
| 12-04 12:00 | +10 stop | XRP | DOWN | 0.51 | open |  |
| 12-04 12:00 | +20 | XRP | DOWN | 0.52 | open |  |
| 12-04 12:00 | +15 | XRP | DOWN | 0.52 | open |  |
| 12-04 12:00 | +10 | XRP | DOWN | 0.53 | open |  |
| 12-04 12:00 | +5 | XRP | DOWN | 0.53 | 0.59 | 0.25 |
| 12-04 12:00 | +10 stop | HYPE | UP | 0.65 | open |  |
| 12-04 12:00 | +20 | HYPE | UP | 0.65 | open |  |
| 12-04 12:00 | +15 | HYPE | UP | 0.63 | open |  |
| 12-04 12:00 | +10 | HYPE | UP | 0.63 | open |  |
| 12-04 12:00 | +5 | HYPE | UP | 0.63 | open |  |
| 12-04 11:56 | +5 | BNB | DOWN | 0.70 | 0.85 | 1.26 |
| 12-04 11:55 | +10 stop | BTC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-04 11:55 | +20 | BTC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-04 11:55 | +15 | BTC | DOWN | 0.64 | 0.87 | 2.05 |
| 12-04 11:55 | +10 | BTC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-04 11:55 | +5 | BTC | DOWN | 0.65 | 0.87 | 1.96 |
| 12-04 11:55 | +10 stop | BNB | UP | 0.50 | 0.33 | -2.04 |
| 12-04 11:55 | +20 | BNB | UP | 0.50 | no | -5.18 |
| 12-04 11:55 | +15 | BNB | UP | 0.50 | no | -5.18 |
| 12-04 11:55 | +10 | BNB | UP | 0.50 | no | -5.18 |
| 12-04 11:55 | +5 | BNB | UP | 0.50 | 0.56 | 0.24 |
| 12-04 11:55 | +10 stop | ETH | UP | 0.49 | 0.32 | -2.04 |
| 12-04 11:55 | +15 | ETH | UP | 0.49 | no | -5.08 |
| 12-04 11:55 | +10 | ETH | UP | 0.49 | no | -5.08 |
| 12-04 11:55 | +5 | ETH | UP | 0.49 | 0.54 | 0.14 |
