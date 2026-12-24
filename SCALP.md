# Range-Scalp Bot

*Updated Thu Dec 24 21:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99158 | 86501 | 12657 (253) | 0 | $-26713.85 | -4.3% |
| **+10¢** | 73375 | 58551 | 14824 (309) | 5 | $-25433.34 | -5.5% |
| **+15¢** | 61410 | 45476 | 15934 (393) | 6 | $-22748.10 | -5.9% |
| **+20¢** | 54605 | 37840 | 16765 (489) | 8 | $-20551.85 | -6.0% |
| **+10¢ (15¢ stop)** | 119537 | 119194 | 343 (203) | 5 | $-42921.59 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 21:18 | +10 stop | XRP | DOWN | 0.56 | open |  |
| 12-24 21:18 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-24 21:18 | +15 | XRP | DOWN | 0.56 | open |  |
| 12-24 21:18 | +10 | XRP | DOWN | 0.58 | open |  |
| 12-24 21:18 | +5 | XRP | DOWN | 0.58 | 0.63 | 0.15 |
| 12-24 21:17 | +10 stop | DOGE | DOWN | 0.63 | open |  |
| 12-24 21:17 | +20 | DOGE | DOWN | 0.63 | open |  |
| 12-24 21:17 | +15 | DOGE | DOWN | 0.63 | open |  |
| 12-24 21:17 | +10 | DOGE | DOWN | 0.63 | open |  |
| 12-24 21:17 | +5 | DOGE | DOWN | 0.63 | 0.72 | 0.59 |
| 12-24 21:16 | +5 | ETH | DOWN | 0.66 | 0.71 | 0.19 |
| 12-24 21:16 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-24 21:16 | +20 | BTC | DOWN | 0.64 | open |  |
| 12-24 21:16 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-24 21:16 | +10 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-24 21:16 | +5 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-24 21:16 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-24 21:16 | +20 | BNB | DOWN | 0.62 | 0.82 | 1.72 |
| 12-24 21:16 | +15 | BNB | DOWN | 0.62 | 0.82 | 1.72 |
| 12-24 21:16 | +10 | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-24 21:16 | +5 | BNB | DOWN | 0.63 | 0.69 | 0.28 |
| 12-24 21:16 | +10 stop | HYPE | DOWN | 0.65 | 0.78 | 1.02 |
| 12-24 21:16 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-24 21:16 | +15 | HYPE | DOWN | 0.65 | 0.81 | 1.34 |
| 12-24 21:16 | +10 | HYPE | DOWN | 0.65 | 0.78 | 1.02 |
| 12-24 21:16 | +5 | HYPE | DOWN | 0.65 | 0.78 | 1.02 |
| 12-24 21:16 | +10 stop | ZEC | DOWN | 0.67 | open |  |
| 12-24 21:16 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-24 21:16 | +15 | ZEC | DOWN | 0.67 | open |  |
| 12-24 21:16 | +10 | ZEC | DOWN | 0.67 | open |  |
| 12-24 21:16 | +5 | ZEC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-24 21:16 | +10 stop | SOL | DOWN | 0.69 | open |  |
| 12-24 21:16 | +20 | SOL | DOWN | 0.69 | open |  |
| 12-24 21:16 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-24 21:16 | +10 | SOL | DOWN | 0.67 | open |  |
| 12-24 21:16 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 12-24 21:15 | +10 stop | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-24 21:15 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-24 21:15 | +15 | ETH | DOWN | 0.56 | 0.71 | 1.17 |
| 12-24 21:15 | +10 | ETH | DOWN | 0.57 | 0.67 | 0.66 |
