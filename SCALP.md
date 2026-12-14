# Range-Scalp Bot

*Updated Mon Dec 14 01:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85943 | 74941 | 11002 (215) | 4 | $-23356.36 | -4.3% |
| **+10¢** | 63823 | 50954 | 12869 (268) | 6 | $-22027.30 | -5.5% |
| **+15¢** | 53412 | 39550 | 13862 (338) | 6 | $-19999.86 | -6.0% |
| **+20¢** | 47528 | 32946 | 14582 (414) | 8 | $-18134.42 | -6.1% |
| **+10¢ (15¢ stop)** | 104258 | 103971 | 287 (174) | 5 | $-38303.34 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 01:05 | +10 stop | ZEC | UP | 0.60 | open |  |
| 12-14 01:05 | +10 | ZEC | UP | 0.61 | open |  |
| 12-14 01:05 | +5 | ZEC | UP | 0.61 | open |  |
| 12-14 01:05 | +10 stop | SOL | UP | 0.60 | open |  |
| 12-14 01:05 | +10 | SOL | UP | 0.60 | open |  |
| 12-14 01:05 | +5 | SOL | UP | 0.60 | 0.67 | 0.37 |
| 12-14 01:05 | +5 | ETH | UP | 0.68 | open |  |
| 12-14 01:04 | +10 stop | ETH | UP | 0.62 | 0.46 | -1.92 |
| 12-14 01:04 | +20 | ETH | UP | 0.59 | open |  |
| 12-14 01:04 | +15 | ETH | UP | 0.59 | open |  |
| 12-14 01:04 | +10 | ETH | UP | 0.59 | open |  |
| 12-14 01:04 | +5 | ETH | UP | 0.59 | 0.64 | 0.16 |
| 12-14 01:02 | +10 stop | DOGE | DOWN | 0.56 | open |  |
| 12-14 01:02 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-14 01:02 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-14 01:02 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-14 01:02 | +5 | DOGE | DOWN | 0.58 | open |  |
| 12-14 01:01 | +10 stop | SOL | UP | 0.58 | 0.70 | 0.87 |
| 12-14 01:01 | +20 | SOL | UP | 0.58 | open |  |
| 12-14 01:01 | +15 | SOL | UP | 0.59 | open |  |
| 12-14 01:01 | +10 | SOL | UP | 0.59 | 0.70 | 0.78 |
| 12-14 01:01 | +5 | SOL | UP | 0.59 | 0.65 | 0.27 |
| 12-14 01:01 | +10 stop | ZEC | UP | 0.63 | 0.74 | 0.79 |
| 12-14 01:01 | +20 | ZEC | UP | 0.64 | open |  |
| 12-14 01:01 | +15 | ZEC | UP | 0.64 | open |  |
| 12-14 01:01 | +10 | ZEC | UP | 0.64 | 0.74 | 0.69 |
| 12-14 01:01 | +5 | ZEC | UP | 0.64 | 0.72 | 0.48 |
| 12-14 01:01 | +10 stop | NEAR | UP | 0.65 | 0.75 | 0.70 |
| 12-14 01:01 | +20 | NEAR | UP | 0.64 | 0.87 | 2.05 |
| 12-14 01:01 | +15 | NEAR | UP | 0.64 | 0.81 | 1.42 |
| 12-14 01:01 | +10 | NEAR | UP | 0.66 | 0.81 | 1.23 |
| 12-14 01:01 | +5 | NEAR | UP | 0.66 | 0.72 | 0.29 |
| 12-14 01:01 | +10 stop | XRP | UP | 0.66 | 0.77 | 0.81 |
| 12-14 01:01 | +20 | XRP | UP | 0.66 | open |  |
| 12-14 01:01 | +15 | XRP | UP | 0.66 | 0.81 | 1.23 |
| 12-14 01:01 | +10 | XRP | UP | 0.66 | 0.77 | 0.81 |
| 12-14 01:01 | +5 | XRP | UP | 0.66 | 0.73 | 0.40 |
| 12-14 01:01 | +10 stop | BNB | UP | 0.69 | open |  |
| 12-14 01:01 | +20 | BNB | UP | 0.69 | open |  |
| 12-14 01:01 | +15 | BNB | UP | 0.70 | open |  |
