# Range-Scalp Bot

*Updated Sun Dec 27 21:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103805 | 90613 | 13192 (270) | 8 | $-27541.50 | -4.2% |
| **+10¢** | 76717 | 61246 | 15471 (329) | 8 | $-26306.08 | -5.5% |
| **+15¢** | 64158 | 47538 | 16620 (413) | 9 | $-23450.29 | -5.8% |
| **+20¢** | 57082 | 39593 | 17489 (513) | 9 | $-21089.82 | -5.9% |
| **+10¢ (15¢ stop)** | 124887 | 124520 | 367 (219) | 0 | $-44322.80 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 21:36 | +10 stop | NEAR | DOWN | 0.56 | 0.75 | 1.58 |
| 12-27 21:34 | +10 stop | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-27 21:34 | +10 stop | NEAR | DOWN | 0.51 | 0.61 | 0.65 |
| 12-27 21:33 | +10 stop | XRP | DOWN | 0.65 | 0.77 | 0.91 |
| 12-27 21:33 | +10 stop | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-27 21:32 | +10 stop | DOGE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-27 21:32 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-27 21:32 | +10 stop | BNB | DOWN | 0.65 | 0.76 | 0.84 |
| 12-27 21:32 | +10 stop | SOL | DOWN | 0.60 | 0.74 | 1.09 |
| 12-27 21:32 | +10 stop | BTC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-27 21:32 | +10 stop | ETH | DOWN | 0.62 | 0.75 | 0.99 |
| 12-27 21:32 | +10 | ETH | DOWN | 0.62 | 0.75 | 0.99 |
| 12-27 21:32 | +5 | ETH | DOWN | 0.62 | 0.71 | 0.58 |
| 12-27 21:32 | +10 stop | NEAR | UP | 0.62 | 0.40 | -2.54 |
| 12-27 21:32 | +20 | NEAR | UP | 0.62 | open |  |
| 12-27 21:32 | +15 | NEAR | UP | 0.61 | open |  |
| 12-27 21:32 | +10 | NEAR | UP | 0.61 | open |  |
| 12-27 21:32 | +5 | NEAR | UP | 0.62 | open |  |
| 12-27 21:31 | +10 stop | HYPE | UP | 0.61 | 0.43 | -2.15 |
| 12-27 21:31 | +20 | HYPE | UP | 0.61 | open |  |
| 12-27 21:31 | +15 | HYPE | UP | 0.59 | open |  |
| 12-27 21:31 | +10 | HYPE | UP | 0.59 | open |  |
| 12-27 21:31 | +5 | HYPE | UP | 0.59 | open |  |
| 12-27 21:31 | +10 stop | DOGE | UP | 0.61 | 0.44 | -2.05 |
| 12-27 21:31 | +20 | DOGE | UP | 0.61 | open |  |
| 12-27 21:31 | +15 | DOGE | UP | 0.61 | open |  |
| 12-27 21:31 | +10 | DOGE | UP | 0.61 | open |  |
| 12-27 21:31 | +5 | DOGE | UP | 0.61 | open |  |
| 12-27 21:31 | +10 stop | ETH | UP | 0.52 | 0.62 | 0.65 |
| 12-27 21:31 | +20 | ETH | UP | 0.52 | open |  |
| 12-27 21:31 | +15 | ETH | UP | 0.52 | open |  |
| 12-27 21:31 | +10 | ETH | UP | 0.52 | 0.62 | 0.65 |
| 12-27 21:31 | +5 | ETH | UP | 0.52 | 0.62 | 0.65 |
| 12-27 21:31 | +10 stop | BNB | UP | 0.64 | 0.46 | -2.15 |
| 12-27 21:31 | +20 | BNB | UP | 0.64 | open |  |
| 12-27 21:31 | +15 | BNB | UP | 0.64 | open |  |
| 12-27 21:31 | +10 | BNB | UP | 0.65 | open |  |
| 12-27 21:31 | +5 | BNB | UP | 0.65 | open |  |
| 12-27 21:31 | +10 stop | BTC | UP | 0.62 | 0.42 | -2.35 |
| 12-27 21:31 | +20 | BTC | UP | 0.62 | open |  |
