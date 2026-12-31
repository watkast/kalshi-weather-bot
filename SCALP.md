# Range-Scalp Bot

*Updated Thu Dec 31 15:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108358 | 94537 | 13821 (284) | 6 | $-29097.68 | -4.3% |
| **+10¢** | 80101 | 63898 | 16203 (354) | 7 | $-27739.75 | -5.5% |
| **+15¢** | 66980 | 49563 | 17417 (446) | 9 | $-24889.82 | -5.9% |
| **+20¢** | 59594 | 41278 | 18316 (548) | 9 | $-22371.59 | -6.0% |
| **+10¢ (15¢ stop)** | 130243 | 129853 | 390 (235) | 3 | $-45995.38 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 15:04 | +5 | BTC | UP | 0.55 | 0.64 | 0.55 |
| 12-31 15:04 | +10 stop | ZEC | UP | 0.55 | 0.65 | 0.66 |
| 12-31 15:03 | +10 stop | ETH | UP | 0.70 | open |  |
| 12-31 15:03 | +15 | ETH | UP | 0.70 | open |  |
| 12-31 15:03 | +10 | ETH | UP | 0.70 | open |  |
| 12-31 15:03 | +5 | ETH | UP | 0.70 | open |  |
| 12-31 15:02 | +10 stop | ZEC | DOWN | 0.58 | 0.34 | -2.74 |
| 12-31 15:02 | +20 | ZEC | DOWN | 0.59 | open |  |
| 12-31 15:02 | +15 | ZEC | DOWN | 0.59 | open |  |
| 12-31 15:02 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-31 15:02 | +5 | ZEC | DOWN | 0.59 | open |  |
| 12-31 15:02 | +10 stop | NEAR | DOWN | 0.64 | 0.43 | -2.45 |
| 12-31 15:02 | +10 stop | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 12-31 15:02 | +20 | SOL | DOWN | 0.61 | open |  |
| 12-31 15:02 | +15 | SOL | DOWN | 0.61 | open |  |
| 12-31 15:02 | +10 | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 12-31 15:02 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.17 |
| 12-31 15:02 | +5 | BNB | UP | 0.62 | open |  |
| 12-31 15:02 | +5 | BTC | UP | 0.59 | 0.64 | 0.16 |
| 12-31 15:02 | +5 | DOGE | UP | 0.60 | open |  |
| 12-31 15:02 | +5 | ETH | UP | 0.64 | 0.70 | 0.30 |
| 12-31 15:01 | +10 stop | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 12-31 15:01 | +20 | HYPE | UP | 0.68 | open |  |
| 12-31 15:01 | +15 | HYPE | UP | 0.68 | open |  |
| 12-31 15:01 | +10 | HYPE | UP | 0.69 | 0.82 | 1.05 |
| 12-31 15:01 | +5 | HYPE | UP | 0.68 | 0.74 | 0.30 |
| 12-31 15:01 | +10 stop | NEAR | UP | 0.62 | 0.43 | -2.25 |
| 12-31 15:01 | +20 | NEAR | UP | 0.62 | open |  |
| 12-31 15:01 | +15 | NEAR | UP | 0.62 | open |  |
| 12-31 15:01 | +10 | NEAR | UP | 0.62 | open |  |
| 12-31 15:01 | +5 | NEAR | UP | 0.62 | open |  |
| 12-31 15:01 | +10 stop | XRP | UP | 0.67 | 0.51 | -1.94 |
| 12-31 15:01 | +20 | XRP | UP | 0.67 | open |  |
| 12-31 15:01 | +15 | XRP | UP | 0.67 | open |  |
| 12-31 15:01 | +10 | XRP | UP | 0.67 | open |  |
| 12-31 15:01 | +5 | XRP | UP | 0.67 | open |  |
| 12-31 15:01 | +5 | ETH | UP | 0.57 | 0.62 | 0.15 |
| 12-31 15:01 | +10 stop | DOGE | UP | 0.54 | open |  |
| 12-31 15:01 | +20 | DOGE | UP | 0.54 | open |  |
| 12-31 15:01 | +15 | DOGE | UP | 0.54 | open |  |
