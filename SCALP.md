# Range-Scalp Bot

*Updated Mon Dec 21 21:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95218 | 83064 | 12154 (249) | 6 | $-25513.49 | -4.3% |
| **+10¢** | 70532 | 56314 | 14218 (305) | 7 | $-24130.44 | -5.4% |
| **+15¢** | 59024 | 43732 | 15292 (387) | 7 | $-21608.27 | -5.8% |
| **+20¢** | 52492 | 36413 | 16079 (475) | 7 | $-19446.65 | -5.9% |
| **+10¢ (15¢ stop)** | 114991 | 114663 | 328 (198) | 7 | $-41557.36 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 21:16 | +10 stop | ETH | UP | 0.62 | open |  |
| 12-21 21:16 | +20 | ETH | UP | 0.62 | open |  |
| 12-21 21:16 | +15 | ETH | UP | 0.62 | open |  |
| 12-21 21:16 | +10 | ETH | UP | 0.62 | open |  |
| 12-21 21:16 | +5 | ETH | UP | 0.62 | open |  |
| 12-21 21:16 | +10 stop | HYPE | UP | 0.60 | open |  |
| 12-21 21:16 | +20 | HYPE | UP | 0.60 | open |  |
| 12-21 21:16 | +15 | HYPE | UP | 0.60 | open |  |
| 12-21 21:16 | +10 | HYPE | UP | 0.60 | open |  |
| 12-21 21:16 | +5 | HYPE | UP | 0.60 | open |  |
| 12-21 21:16 | +10 stop | SOL | UP | 0.59 | open |  |
| 12-21 21:16 | +20 | SOL | UP | 0.60 | open |  |
| 12-21 21:16 | +15 | SOL | UP | 0.61 | open |  |
| 12-21 21:16 | +10 | SOL | UP | 0.61 | open |  |
| 12-21 21:16 | +5 | SOL | UP | 0.61 | open |  |
| 12-21 21:16 | +10 stop | BTC | UP | 0.61 | open |  |
| 12-21 21:16 | +20 | BTC | UP | 0.61 | open |  |
| 12-21 21:16 | +15 | BTC | UP | 0.61 | open |  |
| 12-21 21:16 | +10 | BTC | UP | 0.61 | open |  |
| 12-21 21:16 | +5 | BTC | UP | 0.61 | open |  |
| 12-21 21:15 | +10 stop | ZEC | DOWN | 0.60 | open |  |
| 12-21 21:15 | +20 | ZEC | DOWN | 0.60 | open |  |
| 12-21 21:15 | +15 | ZEC | DOWN | 0.60 | open |  |
| 12-21 21:15 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-21 21:15 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-21 21:15 | +10 stop | XRP | DOWN | 0.51 | open |  |
| 12-21 21:15 | +20 | XRP | DOWN | 0.51 | open |  |
| 12-21 21:15 | +15 | XRP | DOWN | 0.51 | open |  |
| 12-21 21:15 | +10 | XRP | DOWN | 0.51 | open |  |
| 12-21 21:15 | +5 | XRP | DOWN | 0.52 | 0.57 | 0.14 |
| 12-21 21:15 | +10 stop | DOGE | DOWN | 0.54 | open |  |
| 12-21 21:15 | +20 | DOGE | DOWN | 0.54 | open |  |
| 12-21 21:15 | +15 | DOGE | DOWN | 0.54 | open |  |
| 12-21 21:15 | +10 | DOGE | DOWN | 0.54 | open |  |
| 12-21 21:15 | +5 | DOGE | DOWN | 0.54 | open |  |
| 12-21 21:08 | +5 | ZEC | UP | 0.67 | 0.80 | 1.02 |
| 12-21 21:06 | +10 stop | ZEC | UP | 0.56 | 0.66 | 0.66 |
| 12-21 21:06 | +10 | ZEC | UP | 0.56 | 0.80 | 2.07 |
| 12-21 21:06 | +5 | ZEC | UP | 0.57 | 0.63 | 0.27 |
| 12-21 21:06 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.94 |
