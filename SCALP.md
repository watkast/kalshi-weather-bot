# Range-Scalp Bot

*Updated Sun Dec 27 11:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103095 | 89977 | 13118 (270) | 8 | $-27421.15 | -4.2% |
| **+10¢** | 76199 | 60815 | 15384 (329) | 8 | $-26232.59 | -5.5% |
| **+15¢** | 63729 | 47199 | 16530 (413) | 9 | $-23454.54 | -5.9% |
| **+20¢** | 56696 | 39298 | 17398 (513) | 9 | $-21143.61 | -6.0% |
| **+10¢ (15¢ stop)** | 124044 | 123678 | 366 (219) | 0 | $-44113.31 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 11:35 | +10 stop | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-27 11:34 | +10 stop | SOL | DOWN | 0.63 | 0.74 | 0.79 |
| 12-27 11:34 | +10 stop | ZEC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-27 11:34 | +10 stop | BNB | DOWN | 0.51 | 0.63 | 0.85 |
| 12-27 11:34 | +10 | BNB | DOWN | 0.51 | 0.63 | 0.85 |
| 12-27 11:34 | +5 | BNB | DOWN | 0.51 | 0.63 | 0.85 |
| 12-27 11:34 | +10 stop | DOGE | DOWN | 0.55 | 0.69 | 1.07 |
| 12-27 11:34 | +10 stop | BTC | UP | 0.58 | 0.42 | -1.96 |
| 12-27 11:34 | +15 | BTC | UP | 0.58 | open |  |
| 12-27 11:34 | +10 | BTC | UP | 0.58 | open |  |
| 12-27 11:34 | +5 | BTC | UP | 0.59 | open |  |
| 12-27 11:34 | +10 stop | ETH | DOWN | 0.62 | 0.81 | 1.62 |
| 12-27 11:33 | +10 stop | BNB | UP | 0.56 | 0.66 | 0.66 |
| 12-27 11:33 | +10 | BNB | UP | 0.56 | 0.66 | 0.66 |
| 12-27 11:33 | +5 | BNB | UP | 0.56 | 0.66 | 0.66 |
| 12-27 11:33 | +10 stop | NEAR | UP | 0.54 | 0.39 | -1.85 |
| 12-27 11:33 | +10 | NEAR | UP | 0.54 | open |  |
| 12-27 11:33 | +10 | SOL | UP | 0.68 | open |  |
| 12-27 11:33 | +5 | SOL | UP | 0.68 | open |  |
| 12-27 11:32 | +10 stop | HYPE | UP | 0.62 | 0.40 | -2.54 |
| 12-27 11:32 | +10 | HYPE | UP | 0.63 | open |  |
| 12-27 11:32 | +5 | XRP | UP | 0.68 | open |  |
| 12-27 11:32 | +10 stop | ETH | UP | 0.65 | 0.50 | -1.84 |
| 12-27 11:32 | +20 | ETH | UP | 0.65 | open |  |
| 12-27 11:32 | +15 | ETH | UP | 0.65 | open |  |
| 12-27 11:32 | +10 | ETH | UP | 0.65 | open |  |
| 12-27 11:32 | +5 | ETH | UP | 0.65 | open |  |
| 12-27 11:32 | +5 | HYPE | UP | 0.63 | open |  |
| 12-27 11:32 | +5 | BNB | UP | 0.68 | 0.74 | 0.30 |
| 12-27 11:32 | +5 | BTC | UP | 0.71 | 0.80 | 0.63 |
| 12-27 11:31 | +5 | NEAR | UP | 0.68 | open |  |
| 12-27 11:31 | +5 | SOL | UP | 0.64 | 0.72 | 0.48 |
| 12-27 11:31 | +10 stop | BTC | UP | 0.64 | 0.80 | 1.31 |
| 12-27 11:31 | +20 | BTC | UP | 0.64 | open |  |
| 12-27 11:31 | +15 | BTC | UP | 0.64 | 0.80 | 1.31 |
| 12-27 11:31 | +10 | BTC | UP | 0.64 | 0.80 | 1.31 |
| 12-27 11:31 | +5 | BTC | UP | 0.64 | 0.70 | 0.28 |
| 12-27 11:31 | +10 stop | HYPE | UP | 0.47 | 0.61 | 1.05 |
| 12-27 11:31 | +20 | HYPE | UP | 0.47 | open |  |
| 12-27 11:31 | +15 | HYPE | UP | 0.48 | open |  |
