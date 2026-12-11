# Range-Scalp Bot

*Updated Fri Dec 11 10:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84478 | 73682 | 10796 (208) | 3 | $-22869.90 | -4.3% |
| **+10¢** | 62725 | 50085 | 12640 (261) | 4 | $-21628.94 | -5.5% |
| **+15¢** | 52508 | 38893 | 13615 (327) | 3 | $-19626.10 | -6.0% |
| **+20¢** | 46729 | 32411 | 14318 (404) | 5 | $-17720.42 | -6.0% |
| **+10¢ (15¢ stop)** | 102496 | 102219 | 277 (168) | 1 | $-37753.03 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 10:20 | +5 | SOL | DOWN | 0.70 | open |  |
| 12-11 10:20 | +10 stop | ETH | DOWN | 0.65 | open |  |
| 12-11 10:20 | +10 | ETH | DOWN | 0.65 | open |  |
| 12-11 10:20 | +5 | ETH | DOWN | 0.65 | 0.74 | 0.60 |
| 12-11 10:20 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-11 10:19 | +10 | SOL | DOWN | 0.71 | open |  |
| 12-11 10:19 | +10 stop | XRP | DOWN | 0.55 | 0.68 | 0.96 |
| 12-11 10:19 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-11 10:19 | +10 stop | DOGE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-11 10:19 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-11 10:19 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-11 10:19 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-11 10:19 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-11 10:18 | +5 | XRP | UP | 0.59 | open |  |
| 12-11 10:18 | +5 | HYPE | DOWN | 0.67 | 0.79 | 0.96 |
| 12-11 10:16 | +10 stop | XRP | UP | 0.56 | 0.38 | -2.15 |
| 12-11 10:16 | +20 | XRP | UP | 0.56 | open |  |
| 12-11 10:16 | +15 | XRP | UP | 0.56 | open |  |
| 12-11 10:16 | +10 | XRP | UP | 0.56 | open |  |
| 12-11 10:16 | +5 | XRP | UP | 0.56 | 0.61 | 0.15 |
| 12-11 10:16 | +10 stop | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-11 10:16 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-11 10:16 | +15 | BNB | DOWN | 0.59 | 0.74 | 1.19 |
| 12-11 10:16 | +10 | BNB | DOWN | 0.60 | 0.74 | 1.14 |
| 12-11 10:16 | +5 | BNB | DOWN | 0.60 | 0.69 | 0.63 |
| 12-11 10:16 | +10 stop | SOL | DOWN | 0.60 | 0.74 | 1.11 |
| 12-11 10:16 | +20 | SOL | DOWN | 0.59 | open |  |
| 12-11 10:16 | +15 | SOL | DOWN | 0.59 | 0.74 | 1.20 |
| 12-11 10:16 | +10 | SOL | DOWN | 0.59 | 0.69 | 0.69 |
| 12-11 10:16 | +5 | SOL | DOWN | 0.59 | 0.65 | 0.28 |
| 12-11 10:16 | +10 stop | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-11 10:16 | +20 | BTC | DOWN | 0.61 | 0.81 | 1.72 |
| 12-11 10:16 | +15 | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-11 10:16 | +10 | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-11 10:16 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-11 10:16 | +10 stop | ETH | DOWN | 0.62 | 0.75 | 0.99 |
| 12-11 10:16 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-11 10:16 | +15 | ETH | DOWN | 0.62 | open |  |
| 12-11 10:16 | +10 | ETH | DOWN | 0.62 | 0.75 | 0.99 |
| 12-11 10:16 | +5 | ETH | DOWN | 0.62 | 0.75 | 0.99 |
