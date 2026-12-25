# Range-Scalp Bot

*Updated Fri Dec 25 22:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100601 | 87781 | 12820 (263) | 3 | $-26877.51 | -4.2% |
| **+10¢** | 74411 | 59394 | 15017 (321) | 6 | $-25580.52 | -5.5% |
| **+15¢** | 62261 | 46122 | 16139 (405) | 6 | $-22841.97 | -5.9% |
| **+20¢** | 55374 | 38381 | 16993 (504) | 6 | $-20637.09 | -5.9% |
| **+10¢ (15¢ stop)** | 121145 | 120785 | 360 (214) | 6 | $-43293.95 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 22:01 | +10 stop | BNB | UP | 0.59 | open |  |
| 12-25 22:01 | +10 stop | BTC | UP | 0.53 | open |  |
| 12-25 22:01 | +10 stop | ETH | UP | 0.55 | open |  |
| 12-25 22:01 | +20 | ETH | UP | 0.55 | open |  |
| 12-25 22:01 | +15 | ETH | UP | 0.55 | open |  |
| 12-25 22:01 | +10 | ETH | UP | 0.55 | open |  |
| 12-25 22:01 | +5 | ETH | UP | 0.55 | 0.63 | 0.45 |
| 12-25 22:01 | +10 stop | SOL | UP | 0.52 | open |  |
| 12-25 22:01 | +20 | SOL | UP | 0.51 | open |  |
| 12-25 22:01 | +15 | SOL | UP | 0.51 | open |  |
| 12-25 22:01 | +10 | SOL | UP | 0.51 | open |  |
| 12-25 22:01 | +5 | SOL | UP | 0.52 | 0.60 | 0.45 |
| 12-25 22:01 | +10 stop | ZEC | UP | 0.48 | open |  |
| 12-25 22:01 | +20 | ZEC | UP | 0.48 | open |  |
| 12-25 22:01 | +15 | ZEC | UP | 0.48 | open |  |
| 12-25 22:01 | +10 | ZEC | UP | 0.49 | open |  |
| 12-25 22:01 | +5 | ZEC | UP | 0.49 | 0.54 | 0.14 |
| 12-25 22:01 | +10 stop | DOGE | UP | 0.69 | open |  |
| 12-25 22:01 | +10 stop | BNB | DOWN | 0.54 | 0.35 | -2.24 |
| 12-25 22:01 | +20 | BNB | DOWN | 0.54 | open |  |
| 12-25 22:01 | +15 | BNB | DOWN | 0.54 | open |  |
| 12-25 22:01 | +10 | BNB | DOWN | 0.54 | open |  |
| 12-25 22:01 | +5 | BNB | DOWN | 0.54 | open |  |
| 12-25 22:00 | +10 stop | BTC | DOWN | 0.63 | 0.45 | -2.15 |
| 12-25 22:00 | +20 | BTC | DOWN | 0.63 | open |  |
| 12-25 22:00 | +15 | BTC | DOWN | 0.63 | open |  |
| 12-25 22:00 | +10 | BTC | DOWN | 0.63 | open |  |
| 12-25 22:00 | +5 | BTC | DOWN | 0.63 | open |  |
| 12-25 22:00 | +10 stop | DOGE | DOWN | 0.60 | 0.44 | -1.95 |
| 12-25 22:00 | +20 | DOGE | DOWN | 0.60 | open |  |
| 12-25 22:00 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-25 22:00 | +10 | DOGE | DOWN | 0.60 | open |  |
| 12-25 22:00 | +5 | DOGE | DOWN | 0.60 | open |  |
| 12-25 21:52 | +10 stop | NEAR | DOWN | 0.70 | 0.80 | 0.73 |
| 12-25 21:52 | +5 | NEAR | DOWN | 0.70 | 0.80 | 0.73 |
| 12-25 21:51 | +5 | XRP | DOWN | 0.70 | 0.75 | 0.21 |
| 12-25 21:51 | +10 stop | BTC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-25 21:51 | +10 stop | ETH | UP | 0.52 | 0.32 | -2.34 |
| 12-25 21:51 | +10 stop | SOL | UP | 0.54 | 0.39 | -1.85 |
| 12-25 21:51 | +10 stop | XRP | DOWN | 0.60 | 0.72 | 0.88 |
