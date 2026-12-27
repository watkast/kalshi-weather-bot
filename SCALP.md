# Range-Scalp Bot

*Updated Sun Dec 27 12:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103143 | 90022 | 13121 (270) | 7 | $-27415.86 | -4.2% |
| **+10¢** | 76231 | 60844 | 15387 (329) | 7 | $-26219.32 | -5.5% |
| **+15¢** | 63760 | 47228 | 16532 (413) | 7 | $-23418.99 | -5.9% |
| **+20¢** | 56724 | 39323 | 17401 (513) | 7 | $-21111.10 | -5.9% |
| **+10¢ (15¢ stop)** | 124090 | 123724 | 366 (219) | 7 | $-44118.90 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 12:16 | +10 stop | DOGE | DOWN | 0.59 | open |  |
| 12-27 12:16 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-27 12:16 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-27 12:16 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-27 12:16 | +5 | DOGE | DOWN | 0.58 | open |  |
| 12-27 12:16 | +10 stop | ETH | DOWN | 0.61 | open |  |
| 12-27 12:16 | +20 | ETH | DOWN | 0.61 | open |  |
| 12-27 12:16 | +15 | ETH | DOWN | 0.61 | open |  |
| 12-27 12:16 | +10 | ETH | DOWN | 0.61 | open |  |
| 12-27 12:16 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-27 12:16 | +10 stop | BTC | DOWN | 0.59 | open |  |
| 12-27 12:16 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-27 12:16 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-27 12:16 | +10 | BTC | DOWN | 0.59 | open |  |
| 12-27 12:16 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-27 12:16 | +10 stop | SOL | DOWN | 0.69 | open |  |
| 12-27 12:16 | +20 | SOL | DOWN | 0.69 | open |  |
| 12-27 12:16 | +15 | SOL | DOWN | 0.69 | open |  |
| 12-27 12:16 | +10 | SOL | DOWN | 0.69 | open |  |
| 12-27 12:16 | +5 | SOL | DOWN | 0.69 | open |  |
| 12-27 12:16 | +10 stop | BNB | DOWN | 0.53 | open |  |
| 12-27 12:16 | +20 | BNB | DOWN | 0.53 | open |  |
| 12-27 12:16 | +15 | BNB | DOWN | 0.53 | open |  |
| 12-27 12:16 | +10 | BNB | DOWN | 0.53 | open |  |
| 12-27 12:16 | +5 | BNB | DOWN | 0.54 | open |  |
| 12-27 12:16 | +10 stop | NEAR | UP | 0.71 | open |  |
| 12-27 12:16 | +20 | NEAR | UP | 0.71 | open |  |
| 12-27 12:16 | +15 | NEAR | UP | 0.70 | open |  |
| 12-27 12:16 | +10 | NEAR | UP | 0.70 | open |  |
| 12-27 12:16 | +5 | NEAR | UP | 0.71 | open |  |
| 12-27 12:16 | +10 stop | XRP | UP | 0.55 | open |  |
| 12-27 12:16 | +20 | XRP | UP | 0.55 | open |  |
| 12-27 12:16 | +15 | XRP | UP | 0.55 | open |  |
| 12-27 12:16 | +10 | XRP | UP | 0.55 | open |  |
| 12-27 12:16 | +5 | XRP | UP | 0.55 | open |  |
| 12-27 12:12 | +5 | SOL | DOWN | 0.69 | 0.86 | 1.46 |
| 12-27 12:11 | +10 stop | XRP | DOWN | 0.57 | 0.76 | 1.59 |
| 12-27 12:10 | +10 stop | DOGE | UP | 0.53 | 0.68 | 1.16 |
| 12-27 12:09 | +15 | ETH | UP | 0.60 | 0.80 | 1.71 |
| 12-27 12:09 | +10 stop | SOL | DOWN | 0.68 | 0.86 | 1.55 |
