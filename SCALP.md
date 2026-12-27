# Range-Scalp Bot

*Updated Sun Dec 27 23:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103914 | 90691 | 13223 (270) | 6 | $-27702.06 | -4.2% |
| **+10¢** | 76798 | 61293 | 15505 (329) | 7 | $-26479.76 | -5.5% |
| **+15¢** | 64232 | 47575 | 16657 (413) | 7 | $-23629.32 | -5.9% |
| **+20¢** | 57154 | 39627 | 17527 (513) | 7 | $-21266.93 | -5.9% |
| **+10¢ (15¢ stop)** | 125010 | 124643 | 367 (219) | 7 | $-44390.38 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 23:31 | +10 stop | BTC | DOWN | 0.64 | open |  |
| 12-27 23:31 | +20 | BTC | DOWN | 0.64 | open |  |
| 12-27 23:31 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-27 23:31 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-27 23:31 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-27 23:31 | +10 stop | ETH | DOWN | 0.65 | open |  |
| 12-27 23:31 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-27 23:31 | +15 | ETH | DOWN | 0.65 | open |  |
| 12-27 23:31 | +10 | ETH | DOWN | 0.66 | open |  |
| 12-27 23:31 | +5 | ETH | DOWN | 0.64 | open |  |
| 12-27 23:31 | +10 stop | HYPE | DOWN | 0.71 | open |  |
| 12-27 23:31 | +20 | HYPE | DOWN | 0.69 | open |  |
| 12-27 23:31 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-27 23:31 | +10 | HYPE | DOWN | 0.68 | open |  |
| 12-27 23:31 | +5 | HYPE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-27 23:31 | +10 stop | DOGE | DOWN | 0.70 | open |  |
| 12-27 23:31 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-27 23:31 | +15 | DOGE | DOWN | 0.70 | open |  |
| 12-27 23:30 | +10 stop | BNB | DOWN | 0.69 | open |  |
| 12-27 23:30 | +20 | BNB | DOWN | 0.70 | open |  |
| 12-27 23:30 | +15 | BNB | DOWN | 0.70 | open |  |
| 12-27 23:30 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-27 23:30 | +5 | BNB | DOWN | 0.70 | open |  |
| 12-27 23:30 | +10 | DOGE | DOWN | 0.70 | open |  |
| 12-27 23:30 | +5 | DOGE | DOWN | 0.70 | open |  |
| 12-27 23:30 | +10 stop | NEAR | DOWN | 0.67 | open |  |
| 12-27 23:30 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-27 23:30 | +15 | NEAR | DOWN | 0.67 | open |  |
| 12-27 23:30 | +10 | NEAR | DOWN | 0.66 | open |  |
| 12-27 23:30 | +5 | NEAR | DOWN | 0.66 | open |  |
| 12-27 23:30 | +10 stop | SOL | DOWN | 0.71 | open |  |
| 12-27 23:30 | +20 | SOL | DOWN | 0.71 | open |  |
| 12-27 23:30 | +15 | SOL | DOWN | 0.71 | open |  |
| 12-27 23:30 | +10 | SOL | DOWN | 0.71 | open |  |
| 12-27 23:30 | +5 | SOL | DOWN | 0.71 | open |  |
| 12-27 23:27 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-27 23:27 | +20 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-27 23:27 | +15 | BTC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-27 23:27 | +10 | BTC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-27 23:27 | +5 | BTC | DOWN | 0.68 | 0.78 | 0.71 |
