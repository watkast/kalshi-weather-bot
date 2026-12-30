# Range-Scalp Bot

*Updated Wed Dec 30 23:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107441 | 93738 | 13703 (283) | 6 | $-28822.59 | -4.3% |
| **+10¢** | 79423 | 63359 | 16064 (352) | 7 | $-27468.40 | -5.5% |
| **+15¢** | 66424 | 49155 | 17269 (443) | 8 | $-24620.78 | -5.9% |
| **+20¢** | 59111 | 40953 | 18158 (545) | 8 | $-22109.83 | -6.0% |
| **+10¢ (15¢ stop)** | 129229 | 128841 | 388 (233) | 1 | $-45699.96 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 23:24 | +10 stop | DOGE | UP | 0.49 | 0.60 | 0.75 |
| 12-30 23:24 | +15 | DOGE | UP | 0.50 | open |  |
| 12-30 23:24 | +10 | DOGE | UP | 0.50 | 0.60 | 0.65 |
| 12-30 23:24 | +5 | DOGE | UP | 0.50 | 0.60 | 0.65 |
| 12-30 23:24 | +10 stop | ETH | UP | 0.50 | 0.31 | -2.23 |
| 12-30 23:24 | +15 | ETH | UP | 0.50 | open |  |
| 12-30 23:24 | +10 | ETH | UP | 0.50 | open |  |
| 12-30 23:24 | +5 | ETH | UP | 0.50 | 0.59 | 0.55 |
| 12-30 23:23 | +10 stop | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-30 23:22 | +5 | ZEC | UP | 0.60 | open |  |
| 12-30 23:22 | +10 stop | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-30 23:22 | +10 stop | SOL | DOWN | 0.60 | 0.71 | 0.78 |
| 12-30 23:21 | +10 stop | SOL | DOWN | 0.50 | 0.60 | 0.65 |
| 12-30 23:20 | +10 | NEAR | DOWN | 0.58 | open |  |
| 12-30 23:20 | +5 | NEAR | DOWN | 0.57 | open |  |
| 12-30 23:19 | +10 stop | BTC | DOWN | 0.57 | 0.69 | 0.87 |
| 12-30 23:19 | +10 stop | ETH | UP | 0.68 | 0.82 | 1.13 |
| 12-30 23:19 | +20 | ETH | UP | 0.68 | open |  |
| 12-30 23:19 | +15 | ETH | UP | 0.68 | 0.83 | 1.24 |
| 12-30 23:19 | +10 | ETH | UP | 0.68 | 0.82 | 1.13 |
| 12-30 23:19 | +5 | ETH | UP | 0.67 | 0.74 | 0.40 |
| 12-30 23:19 | +5 | XRP | UP | 0.64 | open |  |
| 12-30 23:18 | +10 stop | NEAR | DOWN | 0.54 | open |  |
| 12-30 23:18 | +10 | NEAR | DOWN | 0.53 | 0.63 | 0.65 |
| 12-30 23:18 | +5 | NEAR | DOWN | 0.58 | 0.63 | 0.15 |
| 12-30 23:18 | +10 stop | BNB | UP | 0.56 | 0.39 | -2.04 |
| 12-30 23:16 | +10 stop | SOL | UP | 0.59 | 0.43 | -1.95 |
| 12-30 23:16 | +20 | SOL | UP | 0.59 | open |  |
| 12-30 23:16 | +15 | SOL | UP | 0.59 | open |  |
| 12-30 23:16 | +10 | SOL | UP | 0.60 | open |  |
| 12-30 23:16 | +5 | SOL | UP | 0.60 | open |  |
| 12-30 23:16 | +10 stop | BNB | UP | 0.68 | 0.53 | -1.84 |
| 12-30 23:16 | +20 | BNB | UP | 0.68 | open |  |
| 12-30 23:16 | +15 | BNB | UP | 0.68 | open |  |
| 12-30 23:16 | +10 | BNB | UP | 0.68 | open |  |
| 12-30 23:16 | +5 | BNB | UP | 0.68 | open |  |
| 12-30 23:16 | +10 stop | BTC | UP | 0.63 | 0.43 | -2.35 |
| 12-30 23:16 | +20 | BTC | UP | 0.63 | open |  |
| 12-30 23:16 | +15 | BTC | UP | 0.63 | open |  |
| 12-30 23:16 | +10 | BTC | UP | 0.63 | open |  |
