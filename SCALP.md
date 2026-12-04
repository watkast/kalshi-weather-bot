# Range-Scalp Bot

*Updated Fri Dec 04 00:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78238 | 68232 | 10006 (176) | 3 | $-21290.80 | -4.3% |
| **+10¢** | 58199 | 46497 | 11702 (223) | 3 | $-20053.30 | -5.5% |
| **+15¢** | 48750 | 36148 | 12602 (284) | 3 | $-18064.75 | -5.9% |
| **+20¢** | 43382 | 30118 | 13264 (355) | 3 | $-16405.95 | -6.0% |
| **+10¢ (15¢ stop)** | 95247 | 95014 | 233 (138) | 3 | $-35464.43 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 00:16 | +10 stop | SOL | UP | 0.64 | open |  |
| 12-04 00:16 | +20 | SOL | UP | 0.63 | open |  |
| 12-04 00:16 | +15 | SOL | UP | 0.63 | open |  |
| 12-04 00:16 | +10 | SOL | UP | 0.65 | open |  |
| 12-04 00:16 | +5 | SOL | UP | 0.65 | open |  |
| 12-04 00:16 | +10 stop | DOGE | UP | 0.65 | open |  |
| 12-04 00:16 | +20 | DOGE | UP | 0.65 | open |  |
| 12-04 00:16 | +15 | DOGE | UP | 0.65 | open |  |
| 12-04 00:16 | +10 | DOGE | UP | 0.64 | open |  |
| 12-04 00:16 | +5 | DOGE | UP | 0.64 | open |  |
| 12-04 00:16 | +10 stop | ETH | UP | 0.71 | open |  |
| 12-04 00:16 | +20 | ETH | UP | 0.71 | open |  |
| 12-04 00:16 | +15 | ETH | UP | 0.71 | open |  |
| 12-04 00:16 | +10 | ETH | UP | 0.71 | open |  |
| 12-04 00:16 | +5 | ETH | UP | 0.71 | open |  |
| 12-04 00:12 | +10 stop | BNB | DOWN | 0.62 | 0.75 | 0.99 |
| 12-04 00:11 | +10 stop | XRP | UP | 0.70 | 0.47 | -2.63 |
| 12-04 00:11 | +10 | XRP | UP | 0.71 | no | -7.25 |
| 12-04 00:11 | +5 | XRP | UP | 0.71 | 0.77 | 0.32 |
| 12-04 00:11 | +10 stop | XRP | UP | 0.61 | 0.73 | 0.89 |
| 12-04 00:11 | +10 | XRP | UP | 0.60 | 0.73 | 0.99 |
| 12-04 00:11 | +5 | XRP | UP | 0.61 | 0.73 | 0.89 |
| 12-04 00:10 | +10 | BTC | DOWN | 0.58 | 0.80 | 1.90 |
| 12-04 00:10 | +5 | BTC | DOWN | 0.58 | 0.80 | 1.90 |
| 12-04 00:10 | +10 stop | BNB | UP | 0.63 | 0.42 | -2.45 |
| 12-04 00:10 | +10 stop | ETH | DOWN | 0.56 | 0.84 | 2.52 |
| 12-04 00:10 | +5 | ETH | DOWN | 0.57 | 0.64 | 0.35 |
| 12-04 00:09 | +5 | XRP | UP | 0.52 | 0.67 | 1.16 |
| 12-04 00:08 | +10 stop | BNB | UP | 0.68 | 0.43 | -2.84 |
| 12-04 00:08 | +15 | BTC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-04 00:08 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-04 00:08 | +5 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-04 00:08 | +10 stop | ETH | DOWN | 0.61 | 0.71 | 0.68 |
| 12-04 00:08 | +15 | ETH | DOWN | 0.61 | 0.84 | 2.03 |
| 12-04 00:08 | +5 | ETH | DOWN | 0.62 | 0.71 | 0.58 |
| 12-04 00:08 | +10 stop | BNB | DOWN | 0.45 | 0.55 | 0.64 |
| 12-04 00:07 | +10 stop | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-04 00:07 | +10 stop | HYPE | DOWN | 0.64 | 0.42 | -2.55 |
| 12-04 00:07 | +10 | ETH | DOWN | 0.64 | 0.84 | 1.73 |
| 12-04 00:07 | +5 | ETH | DOWN | 0.64 | 0.72 | 0.48 |
