# Range-Scalp Bot

*Updated Fri Dec 18 11:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89915 | 78424 | 11491 (230) | 7 | $-24235.34 | -4.3% |
| **+10¢** | 66697 | 53264 | 13433 (286) | 7 | $-22760.56 | -5.4% |
| **+15¢** | 55839 | 41387 | 14452 (363) | 7 | $-20423.82 | -5.8% |
| **+20¢** | 49686 | 34488 | 15198 (446) | 7 | $-18363.86 | -5.9% |
| **+10¢ (15¢ stop)** | 108799 | 108494 | 305 (185) | 6 | $-39507.50 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 11:46 | +5 | BTC | UP | 0.70 | open |  |
| 12-18 11:46 | +10 stop | DOGE | UP | 0.58 | open |  |
| 12-18 11:46 | +20 | DOGE | UP | 0.58 | open |  |
| 12-18 11:46 | +15 | DOGE | UP | 0.58 | open |  |
| 12-18 11:46 | +10 | DOGE | UP | 0.58 | open |  |
| 12-18 11:46 | +5 | DOGE | UP | 0.58 | open |  |
| 12-18 11:46 | +10 stop | BNB | UP | 0.59 | open |  |
| 12-18 11:46 | +20 | BNB | UP | 0.60 | open |  |
| 12-18 11:46 | +15 | BNB | UP | 0.62 | open |  |
| 12-18 11:46 | +10 | BNB | UP | 0.62 | open |  |
| 12-18 11:46 | +5 | BNB | UP | 0.62 | open |  |
| 12-18 11:46 | +10 stop | HYPE | UP | 0.62 | open |  |
| 12-18 11:46 | +20 | HYPE | UP | 0.62 | open |  |
| 12-18 11:46 | +15 | HYPE | UP | 0.62 | open |  |
| 12-18 11:46 | +10 | HYPE | UP | 0.62 | open |  |
| 12-18 11:46 | +5 | HYPE | UP | 0.62 | open |  |
| 12-18 11:46 | +10 stop | SOL | UP | 0.64 | open |  |
| 12-18 11:46 | +20 | SOL | UP | 0.64 | open |  |
| 12-18 11:46 | +15 | SOL | UP | 0.64 | open |  |
| 12-18 11:46 | +10 | SOL | UP | 0.64 | open |  |
| 12-18 11:46 | +5 | SOL | UP | 0.64 | open |  |
| 12-18 11:46 | +10 stop | XRP | UP | 0.64 | open |  |
| 12-18 11:46 | +20 | XRP | UP | 0.64 | open |  |
| 12-18 11:46 | +15 | XRP | UP | 0.65 | open |  |
| 12-18 11:46 | +10 | XRP | UP | 0.65 | open |  |
| 12-18 11:46 | +5 | XRP | UP | 0.65 | open |  |
| 12-18 11:45 | +10 stop | NEAR | DOWN | 0.56 | 0.41 | -1.85 |
| 12-18 11:45 | +20 | NEAR | DOWN | 0.56 | open |  |
| 12-18 11:45 | +15 | NEAR | DOWN | 0.56 | open |  |
| 12-18 11:45 | +10 | NEAR | DOWN | 0.56 | open |  |
| 12-18 11:45 | +5 | NEAR | DOWN | 0.56 | open |  |
| 12-18 11:45 | +10 stop | BTC | UP | 0.59 | open |  |
| 12-18 11:45 | +20 | BTC | UP | 0.59 | open |  |
| 12-18 11:45 | +15 | BTC | UP | 0.59 | open |  |
| 12-18 11:45 | +10 | BTC | UP | 0.59 | open |  |
| 12-18 11:45 | +5 | BTC | UP | 0.58 | 0.64 | 0.25 |
| 12-18 11:43 | +10 stop | XRP | DOWN | 0.57 | 0.78 | 1.79 |
| 12-18 11:43 | +20 | XRP | DOWN | 0.57 | 0.78 | 1.79 |
| 12-18 11:43 | +15 | XRP | DOWN | 0.57 | 0.78 | 1.79 |
| 12-18 11:43 | +10 | XRP | DOWN | 0.57 | 0.78 | 1.79 |
