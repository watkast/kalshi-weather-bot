# Range-Scalp Bot

*Updated Mon Dec 21 07:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94499 | 82431 | 12068 (246) | 5 | $-25359.71 | -4.3% |
| **+10¢** | 70019 | 55899 | 14120 (303) | 8 | $-24002.34 | -5.5% |
| **+15¢** | 58591 | 43406 | 15185 (385) | 8 | $-21493.95 | -5.8% |
| **+20¢** | 52123 | 36156 | 15967 (471) | 8 | $-19344.81 | -5.9% |
| **+10¢ (15¢ stop)** | 114170 | 113842 | 328 (198) | 7 | $-41286.07 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 07:47 | +10 stop | ZEC | UP | 0.54 | open |  |
| 12-21 07:47 | +20 | ZEC | UP | 0.54 | open |  |
| 12-21 07:47 | +15 | ZEC | UP | 0.51 | open |  |
| 12-21 07:47 | +10 | ZEC | UP | 0.51 | open |  |
| 12-21 07:47 | +5 | ZEC | UP | 0.51 | open |  |
| 12-21 07:47 | +10 stop | ETH | DOWN | 0.54 | open |  |
| 12-21 07:47 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-21 07:47 | +15 | ETH | DOWN | 0.53 | open |  |
| 12-21 07:47 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-21 07:47 | +5 | ETH | DOWN | 0.58 | open |  |
| 12-21 07:47 | +10 stop | SOL | DOWN | 0.59 | open |  |
| 12-21 07:47 | +20 | SOL | DOWN | 0.59 | open |  |
| 12-21 07:47 | +15 | SOL | DOWN | 0.59 | open |  |
| 12-21 07:47 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-21 07:47 | +5 | SOL | DOWN | 0.59 | 0.66 | 0.37 |
| 12-21 07:47 | +10 stop | NEAR | DOWN | 0.56 | open |  |
| 12-21 07:47 | +20 | NEAR | DOWN | 0.56 | open |  |
| 12-21 07:47 | +15 | NEAR | DOWN | 0.56 | open |  |
| 12-21 07:47 | +10 | NEAR | DOWN | 0.56 | open |  |
| 12-21 07:47 | +5 | NEAR | DOWN | 0.57 | open |  |
| 12-21 07:47 | +10 stop | BNB | DOWN | 0.61 | open |  |
| 12-21 07:47 | +20 | BNB | DOWN | 0.61 | open |  |
| 12-21 07:47 | +15 | BNB | DOWN | 0.61 | open |  |
| 12-21 07:47 | +10 | BNB | DOWN | 0.61 | open |  |
| 12-21 07:47 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-21 07:47 | +10 stop | DOGE | DOWN | 0.63 | open |  |
| 12-21 07:47 | +20 | DOGE | DOWN | 0.63 | open |  |
| 12-21 07:47 | +15 | DOGE | DOWN | 0.63 | open |  |
| 12-21 07:47 | +10 | DOGE | DOWN | 0.63 | open |  |
| 12-21 07:47 | +5 | DOGE | DOWN | 0.63 | 0.70 | 0.39 |
| 12-21 07:46 | +10 stop | XRP | DOWN | 0.59 | 0.71 | 0.88 |
| 12-21 07:46 | +20 | XRP | DOWN | 0.59 | 0.79 | 1.71 |
| 12-21 07:46 | +15 | XRP | DOWN | 0.59 | 0.79 | 1.71 |
| 12-21 07:46 | +10 | XRP | DOWN | 0.59 | 0.71 | 0.88 |
| 12-21 07:46 | +5 | XRP | DOWN | 0.59 | 0.71 | 0.88 |
| 12-21 07:46 | +10 stop | BTC | DOWN | 0.60 | open |  |
| 12-21 07:46 | +20 | BTC | DOWN | 0.60 | open |  |
| 12-21 07:46 | +15 | BTC | DOWN | 0.60 | open |  |
| 12-21 07:46 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-21 07:46 | +5 | BTC | DOWN | 0.60 | open |  |
