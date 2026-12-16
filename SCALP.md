# Range-Scalp Bot

*Updated Wed Dec 16 06:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87009 | 75873 | 11136 (218) | 5 | $-23618.61 | -4.3% |
| **+10¢** | 64584 | 51559 | 13025 (272) | 6 | $-22262.84 | -5.5% |
| **+15¢** | 54064 | 40041 | 14023 (346) | 7 | $-20113.41 | -5.9% |
| **+20¢** | 48113 | 33363 | 14750 (426) | 9 | $-18172.62 | -6.0% |
| **+10¢ (15¢ stop)** | 105434 | 105142 | 292 (177) | 6 | $-38549.85 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 06:04 | +5 | XRP | DOWN | 0.63 | open |  |
| 12-16 06:04 | +10 stop | ETH | UP | 0.51 | open |  |
| 12-16 06:04 | +5 | BTC | UP | 0.53 | 0.60 | 0.35 |
| 12-16 06:04 | +10 stop | ZEC | UP | 0.53 | open |  |
| 12-16 06:04 | +5 | NEAR | DOWN | 0.56 | 0.73 | 1.38 |
| 12-16 06:04 | +5 | XRP | DOWN | 0.52 | 0.58 | 0.24 |
| 12-16 06:03 | +10 stop | BNB | UP | 0.57 | open |  |
| 12-16 06:03 | +5 | ETH | UP | 0.61 | open |  |
| 12-16 06:03 | +10 stop | DOGE | UP | 0.58 | open |  |
| 12-16 06:03 | +20 | DOGE | UP | 0.58 | open |  |
| 12-16 06:03 | +15 | DOGE | UP | 0.58 | open |  |
| 12-16 06:03 | +10 | DOGE | UP | 0.58 | open |  |
| 12-16 06:03 | +5 | DOGE | UP | 0.58 | open |  |
| 12-16 06:03 | +10 stop | NEAR | DOWN | 0.57 | 0.73 | 1.28 |
| 12-16 06:03 | +20 | NEAR | DOWN | 0.57 | open |  |
| 12-16 06:03 | +15 | NEAR | DOWN | 0.57 | 0.73 | 1.28 |
| 12-16 06:03 | +10 | NEAR | DOWN | 0.57 | 0.73 | 1.28 |
| 12-16 06:03 | +5 | NEAR | DOWN | 0.57 | 0.62 | 0.15 |
| 12-16 06:02 | +5 | HYPE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-16 06:02 | +10 stop | BTC | UP | 0.59 | open |  |
| 12-16 06:02 | +20 | BTC | UP | 0.59 | open |  |
| 12-16 06:02 | +15 | BTC | UP | 0.59 | open |  |
| 12-16 06:02 | +10 | BTC | UP | 0.59 | open |  |
| 12-16 06:02 | +5 | BTC | UP | 0.59 | 0.65 | 0.27 |
| 12-16 06:02 | +10 stop | ZEC | UP | 0.62 | 0.45 | -2.05 |
| 12-16 06:02 | +20 | ZEC | UP | 0.59 | open |  |
| 12-16 06:02 | +15 | ZEC | UP | 0.59 | open |  |
| 12-16 06:02 | +10 | ZEC | UP | 0.59 | open |  |
| 12-16 06:02 | +5 | ZEC | UP | 0.59 | open |  |
| 12-16 06:01 | +5 | SOL | DOWN | 0.65 | 0.73 | 0.50 |
| 12-16 06:01 | +5 | XRP | DOWN | 0.56 | 0.63 | 0.35 |
| 12-16 06:01 | +10 stop | SOL | DOWN | 0.60 | 0.73 | 0.99 |
| 12-16 06:01 | +20 | SOL | DOWN | 0.60 | open |  |
| 12-16 06:01 | +15 | SOL | DOWN | 0.60 | 0.77 | 1.40 |
| 12-16 06:01 | +10 | SOL | DOWN | 0.60 | 0.73 | 0.99 |
| 12-16 06:01 | +5 | SOL | DOWN | 0.60 | 0.66 | 0.27 |
| 12-16 06:01 | +10 stop | ETH | DOWN | 0.52 | 0.37 | -1.85 |
| 12-16 06:01 | +20 | ETH | DOWN | 0.52 | open |  |
| 12-16 06:01 | +15 | ETH | DOWN | 0.52 | open |  |
| 12-16 06:01 | +10 | ETH | DOWN | 0.52 | open |  |
