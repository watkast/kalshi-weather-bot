# Range-Scalp Bot

*Updated Thu Dec 31 14:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108284 | 94474 | 13810 (284) | 6 | $-29063.73 | -4.3% |
| **+10¢** | 80045 | 63854 | 16191 (354) | 6 | $-27713.79 | -5.5% |
| **+15¢** | 66939 | 49535 | 17404 (446) | 6 | $-24852.13 | -5.9% |
| **+20¢** | 59556 | 41252 | 18304 (548) | 8 | $-22351.45 | -6.0% |
| **+10¢ (15¢ stop)** | 130162 | 129772 | 390 (235) | 1 | $-45972.52 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 14:03 | +5 | SOL | DOWN | 0.70 | open |  |
| 12-31 14:02 | +10 stop | DOGE | UP | 0.63 | 0.42 | -2.45 |
| 12-31 14:02 | +15 | DOGE | UP | 0.63 | open |  |
| 12-31 14:02 | +10 | DOGE | UP | 0.63 | open |  |
| 12-31 14:02 | +5 | DOGE | UP | 0.63 | open |  |
| 12-31 14:02 | +10 stop | SOL | DOWN | 0.54 | 0.64 | 0.65 |
| 12-31 14:02 | +20 | SOL | DOWN | 0.54 | open |  |
| 12-31 14:02 | +15 | SOL | DOWN | 0.54 | 0.72 | 1.47 |
| 12-31 14:02 | +10 | SOL | DOWN | 0.54 | 0.64 | 0.65 |
| 12-31 14:02 | +5 | SOL | DOWN | 0.54 | 0.60 | 0.25 |
| 12-31 14:02 | +10 stop | BTC | UP | 0.63 | 0.28 | -3.82 |
| 12-31 14:02 | +20 | BTC | UP | 0.63 | open |  |
| 12-31 14:02 | +15 | BTC | UP | 0.65 | open |  |
| 12-31 14:02 | +10 | BTC | UP | 0.65 | open |  |
| 12-31 14:02 | +5 | BTC | UP | 0.65 | open |  |
| 12-31 14:02 | +10 stop | XRP | UP | 0.61 | 0.46 | -1.85 |
| 12-31 14:02 | +20 | XRP | UP | 0.61 | open |  |
| 12-31 14:02 | +15 | XRP | UP | 0.62 | open |  |
| 12-31 14:02 | +10 | XRP | UP | 0.61 | open |  |
| 12-31 14:02 | +5 | XRP | UP | 0.60 | open |  |
| 12-31 14:02 | +10 stop | ZEC | UP | 0.68 | 0.52 | -1.93 |
| 12-31 14:02 | +20 | ZEC | UP | 0.67 | open |  |
| 12-31 14:02 | +15 | ZEC | UP | 0.67 | open |  |
| 12-31 14:02 | +10 | ZEC | UP | 0.67 | open |  |
| 12-31 14:02 | +5 | ZEC | UP | 0.67 | open |  |
| 12-31 14:01 | +10 stop | NEAR | UP | 0.53 | open |  |
| 12-31 14:01 | +20 | NEAR | UP | 0.53 | open |  |
| 12-31 14:01 | +15 | NEAR | UP | 0.53 | open |  |
| 12-31 14:01 | +10 | NEAR | UP | 0.53 | open |  |
| 12-31 14:01 | +5 | NEAR | UP | 0.53 | 0.59 | 0.25 |
| 12-31 14:01 | +10 stop | BNB | UP | 0.67 | 0.34 | -3.62 |
| 12-31 14:01 | +20 | BNB | UP | 0.67 | open |  |
| 12-31 14:01 | +15 | BNB | UP | 0.67 | open |  |
| 12-31 14:01 | +10 | BNB | UP | 0.69 | open |  |
| 12-31 14:01 | +5 | BNB | UP | 0.69 | open |  |
| 12-31 14:01 | +10 stop | ETH | UP | 0.55 | 0.74 | 1.58 |
| 12-31 14:01 | +20 | ETH | UP | 0.55 | open |  |
| 12-31 14:01 | +15 | ETH | UP | 0.55 | 0.74 | 1.58 |
| 12-31 14:01 | +10 | ETH | UP | 0.55 | 0.74 | 1.58 |
| 12-31 14:01 | +5 | ETH | UP | 0.55 | 0.74 | 1.58 |
