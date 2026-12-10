# Range-Scalp Bot

*Updated Thu Dec 10 11:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83776 | 73065 | 10711 (205) | 6 | $-22702.70 | -4.3% |
| **+10¢** | 62209 | 49670 | 12539 (257) | 8 | $-21495.30 | -5.5% |
| **+15¢** | 52094 | 38590 | 13504 (322) | 8 | $-19468.67 | -6.0% |
| **+20¢** | 46373 | 32169 | 14204 (398) | 8 | $-17594.86 | -6.0% |
| **+10¢ (15¢ stop)** | 101693 | 101417 | 276 (167) | 8 | $-37572.19 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 11:03 | +5 | NEAR | UP | 0.66 | open |  |
| 12-10 11:03 | +10 stop | XRP | DOWN | 0.61 | open |  |
| 12-10 11:03 | +20 | XRP | DOWN | 0.61 | open |  |
| 12-10 11:03 | +15 | XRP | DOWN | 0.61 | open |  |
| 12-10 11:03 | +10 | XRP | DOWN | 0.61 | open |  |
| 12-10 11:03 | +5 | XRP | DOWN | 0.61 | open |  |
| 12-10 11:02 | +10 stop | SOL | DOWN | 0.56 | open |  |
| 12-10 11:02 | +10 stop | NEAR | UP | 0.62 | open |  |
| 12-10 11:02 | +20 | NEAR | UP | 0.63 | open |  |
| 12-10 11:02 | +15 | NEAR | UP | 0.63 | open |  |
| 12-10 11:02 | +10 | NEAR | UP | 0.63 | open |  |
| 12-10 11:02 | +5 | NEAR | UP | 0.63 | 0.68 | 0.17 |
| 12-10 11:02 | +10 stop | ETH | DOWN | 0.55 | open |  |
| 12-10 11:01 | +10 stop | BNB | DOWN | 0.51 | open |  |
| 12-10 11:01 | +10 stop | BTC | DOWN | 0.55 | open |  |
| 12-10 11:01 | +20 | BTC | DOWN | 0.55 | open |  |
| 12-10 11:01 | +15 | BTC | DOWN | 0.55 | open |  |
| 12-10 11:01 | +10 | BTC | DOWN | 0.55 | open |  |
| 12-10 11:01 | +5 | BTC | DOWN | 0.55 | 0.60 | 0.15 |
| 12-10 11:01 | +10 stop | ZEC | UP | 0.67 | open |  |
| 12-10 11:01 | +20 | ZEC | UP | 0.67 | open |  |
| 12-10 11:01 | +15 | ZEC | UP | 0.68 | open |  |
| 12-10 11:01 | +10 | ZEC | UP | 0.68 | open |  |
| 12-10 11:01 | +5 | ZEC | UP | 0.68 | 0.74 | 0.30 |
| 12-10 11:01 | +10 stop | DOGE | UP | 0.65 | open |  |
| 12-10 11:01 | +20 | DOGE | UP | 0.65 | open |  |
| 12-10 11:01 | +15 | DOGE | UP | 0.65 | open |  |
| 12-10 11:01 | +10 | DOGE | UP | 0.66 | open |  |
| 12-10 11:01 | +5 | DOGE | UP | 0.66 | open |  |
| 12-10 11:01 | +10 stop | SOL | UP | 0.61 | 0.45 | -1.95 |
| 12-10 11:01 | +20 | SOL | UP | 0.61 | open |  |
| 12-10 11:01 | +15 | SOL | UP | 0.61 | open |  |
| 12-10 11:01 | +10 | SOL | UP | 0.61 | open |  |
| 12-10 11:01 | +5 | SOL | UP | 0.61 | open |  |
| 12-10 11:00 | +10 stop | BNB | UP | 0.66 | 0.50 | -1.94 |
| 12-10 11:00 | +20 | BNB | UP | 0.66 | open |  |
| 12-10 11:00 | +15 | BNB | UP | 0.66 | open |  |
| 12-10 11:00 | +10 | BNB | UP | 0.66 | open |  |
| 12-10 11:00 | +5 | BNB | UP | 0.66 | open |  |
| 12-10 11:00 | +10 stop | ETH | UP | 0.62 | 0.44 | -2.15 |
