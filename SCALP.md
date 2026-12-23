# Range-Scalp Bot

*Updated Wed Dec 23 13:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97366 | 84935 | 12431 (251) | 5 | $-26225.27 | -4.3% |
| **+10¢** | 72071 | 57525 | 14546 (307) | 5 | $-24862.30 | -5.5% |
| **+15¢** | 60334 | 44688 | 15646 (391) | 7 | $-22272.24 | -5.9% |
| **+20¢** | 53647 | 37190 | 16457 (483) | 7 | $-20087.07 | -6.0% |
| **+10¢ (15¢ stop)** | 117450 | 117108 | 342 (203) | 4 | $-42312.86 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 13:18 | +5 | ZEC | UP | 0.68 | open |  |
| 12-23 13:18 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-23 13:18 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-23 13:18 | +5 | BTC | DOWN | 0.59 | 0.66 | 0.37 |
| 12-23 13:18 | +10 stop | SOL | DOWN | 0.61 | open |  |
| 12-23 13:18 | +5 | SOL | DOWN | 0.61 | open |  |
| 12-23 13:18 | +5 | NEAR | DOWN | 0.60 | open |  |
| 12-23 13:17 | +10 stop | NEAR | DOWN | 0.61 | open |  |
| 12-23 13:17 | +10 | NEAR | DOWN | 0.60 | open |  |
| 12-23 13:17 | +5 | NEAR | DOWN | 0.60 | 0.68 | 0.47 |
| 12-23 13:17 | +10 stop | ETH | DOWN | 0.56 | open |  |
| 12-23 13:17 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-23 13:17 | +15 | ETH | DOWN | 0.56 | open |  |
| 12-23 13:17 | +10 | ETH | DOWN | 0.56 | open |  |
| 12-23 13:17 | +5 | ETH | DOWN | 0.56 | open |  |
| 12-23 13:17 | +5 | ZEC | UP | 0.52 | 0.57 | 0.14 |
| 12-23 13:16 | +10 stop | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 12-23 13:16 | +10 | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 12-23 13:16 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-23 13:16 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-23 13:16 | +15 | BNB | DOWN | 0.64 | open |  |
| 12-23 13:16 | +10 | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-23 13:16 | +5 | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-23 13:16 | +10 stop | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 12-23 13:16 | +20 | NEAR | DOWN | 0.58 | open |  |
| 12-23 13:16 | +15 | NEAR | DOWN | 0.58 | open |  |
| 12-23 13:16 | +10 | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 12-23 13:16 | +5 | NEAR | DOWN | 0.58 | 0.64 | 0.25 |
| 12-23 13:16 | +5 | XRP | DOWN | 0.70 | 0.79 | 0.63 |
| 12-23 13:16 | +5 | DOGE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-23 13:16 | +10 stop | BTC | DOWN | 0.68 | open |  |
| 12-23 13:16 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-23 13:16 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-23 13:16 | +5 | SOL | DOWN | 0.64 | 0.73 | 0.59 |
| 12-23 13:15 | +10 stop | SOL | UP | 0.46 | 0.26 | -2.32 |
| 12-23 13:15 | +20 | SOL | UP | 0.46 | open |  |
| 12-23 13:15 | +15 | SOL | UP | 0.48 | open |  |
| 12-23 13:15 | +10 | SOL | UP | 0.49 | open |  |
| 12-23 13:15 | +5 | SOL | UP | 0.49 | 0.55 | 0.24 |
| 12-23 13:15 | +10 stop | HYPE | UP | 0.58 | 0.43 | -1.86 |
