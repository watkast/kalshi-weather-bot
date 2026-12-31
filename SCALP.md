# Range-Scalp Bot

*Updated Thu Dec 31 19:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108543 | 94705 | 13838 (284) | 6 | $-29098.51 | -4.3% |
| **+10¢** | 80234 | 64007 | 16227 (355) | 5 | $-27751.95 | -5.5% |
| **+15¢** | 67084 | 49640 | 17444 (447) | 7 | $-24920.68 | -5.9% |
| **+20¢** | 59686 | 41344 | 18342 (550) | 7 | $-22371.67 | -6.0% |
| **+10¢ (15¢ stop)** | 130453 | 130063 | 390 (235) | 6 | $-46088.00 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 19:49 | +10 | BTC | UP | 0.47 | 0.58 | 0.74 |
| 12-31 19:49 | +10 stop | XRP | UP | 0.54 | open |  |
| 12-31 19:49 | +20 | XRP | UP | 0.54 | open |  |
| 12-31 19:49 | +15 | XRP | UP | 0.54 | open |  |
| 12-31 19:49 | +10 | XRP | UP | 0.54 | open |  |
| 12-31 19:49 | +5 | XRP | UP | 0.54 | open |  |
| 12-31 19:49 | +10 stop | ZEC | UP | 0.56 | open |  |
| 12-31 19:48 | +10 | BTC | DOWN | 0.41 | 0.57 | 1.25 |
| 12-31 19:48 | +10 stop | ETH | DOWN | 0.51 | 0.64 | 0.95 |
| 12-31 19:48 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-31 19:47 | +10 stop | BNB | UP | 0.61 | open |  |
| 12-31 19:47 | +5 | BTC | DOWN | 0.50 | 0.56 | 0.24 |
| 12-31 19:46 | +10 stop | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-31 19:46 | +20 | HYPE | DOWN | 0.64 | 0.88 | 2.15 |
| 12-31 19:46 | +15 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-31 19:46 | +10 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-31 19:46 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-31 19:46 | +10 stop | BTC | DOWN | 0.54 | open |  |
| 12-31 19:46 | +20 | BTC | DOWN | 0.54 | open |  |
| 12-31 19:46 | +15 | BTC | DOWN | 0.54 | open |  |
| 12-31 19:46 | +10 | BTC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-31 19:46 | +5 | BTC | DOWN | 0.53 | 0.59 | 0.25 |
| 12-31 19:46 | +10 stop | SOL | DOWN | 0.55 | open |  |
| 12-31 19:46 | +20 | SOL | DOWN | 0.58 | open |  |
| 12-31 19:46 | +15 | SOL | DOWN | 0.60 | open |  |
| 12-31 19:46 | +10 | SOL | DOWN | 0.60 | open |  |
| 12-31 19:46 | +5 | SOL | DOWN | 0.60 | open |  |
| 12-31 19:46 | +10 stop | DOGE | DOWN | 0.54 | open |  |
| 12-31 19:46 | +20 | DOGE | DOWN | 0.54 | open |  |
| 12-31 19:46 | +15 | DOGE | DOWN | 0.54 | open |  |
| 12-31 19:46 | +10 | DOGE | DOWN | 0.54 | open |  |
| 12-31 19:46 | +5 | DOGE | DOWN | 0.54 | open |  |
| 12-31 19:45 | +10 stop | ZEC | DOWN | 0.58 | 0.43 | -1.86 |
| 12-31 19:45 | +20 | ZEC | DOWN | 0.58 | open |  |
| 12-31 19:45 | +15 | ZEC | DOWN | 0.58 | open |  |
| 12-31 19:45 | +10 | ZEC | DOWN | 0.58 | open |  |
| 12-31 19:45 | +5 | ZEC | DOWN | 0.58 | open |  |
| 12-31 19:45 | +10 stop | BNB | DOWN | 0.59 | 0.42 | -2.05 |
| 12-31 19:45 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-31 19:45 | +15 | BNB | DOWN | 0.59 | open |  |
