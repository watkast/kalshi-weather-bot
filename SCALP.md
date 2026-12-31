# Range-Scalp Bot

*Updated Thu Dec 31 10:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107985 | 94208 | 13777 (284) | 4 | $-29018.60 | -4.3% |
| **+10¢** | 79826 | 63675 | 16151 (354) | 5 | $-27668.78 | -5.5% |
| **+15¢** | 66752 | 49391 | 17361 (446) | 5 | $-24811.84 | -5.9% |
| **+20¢** | 59401 | 41142 | 18259 (548) | 5 | $-22315.54 | -6.0% |
| **+10¢ (15¢ stop)** | 129802 | 129412 | 390 (235) | 2 | $-45828.72 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 10:08 | +5 | DOGE | UP | 0.64 | open |  |
| 12-31 10:06 | +10 stop | DOGE | UP | 0.69 | open |  |
| 12-31 10:06 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-31 10:06 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-31 10:05 | +15 | BTC | DOWN | 0.58 | open |  |
| 12-31 10:05 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-31 10:05 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-31 10:05 | +5 | HYPE | UP | 0.64 | 0.71 | 0.38 |
| 12-31 10:05 | +10 stop | SOL | UP | 0.69 | 0.81 | 0.94 |
| 12-31 10:05 | +10 | SOL | UP | 0.70 | 0.81 | 0.84 |
| 12-31 10:05 | +5 | SOL | UP | 0.70 | 0.77 | 0.42 |
| 12-31 10:04 | +10 stop | HYPE | UP | 0.58 | 0.71 | 0.97 |
| 12-31 10:04 | +10 | HYPE | UP | 0.57 | 0.71 | 1.07 |
| 12-31 10:04 | +5 | HYPE | UP | 0.57 | 0.62 | 0.15 |
| 12-31 10:03 | +10 stop | BNB | DOWN | 0.61 | 0.43 | -2.15 |
| 12-31 10:03 | +10 stop | SOL | UP | 0.63 | 0.73 | 0.69 |
| 12-31 10:03 | +20 | SOL | UP | 0.63 | 0.83 | 1.73 |
| 12-31 10:03 | +15 | SOL | UP | 0.63 | 0.81 | 1.52 |
| 12-31 10:03 | +10 | SOL | UP | 0.63 | 0.73 | 0.69 |
| 12-31 10:03 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-31 10:02 | +10 stop | ZEC | DOWN | 0.63 | open |  |
| 12-31 10:02 | +5 | ETH | DOWN | 0.60 | 0.66 | 0.27 |
| 12-31 10:01 | +5 | HYPE | UP | 0.63 | 0.71 | 0.48 |
| 12-31 10:01 | +10 stop | ZEC | UP | 0.55 | 0.38 | -2.05 |
| 12-31 10:01 | +5 | BTC | UP | 0.61 | open |  |
| 12-31 10:01 | +10 stop | DOGE | UP | 0.63 | 0.48 | -1.85 |
| 12-31 10:01 | +20 | DOGE | UP | 0.63 | open |  |
| 12-31 10:01 | +15 | DOGE | UP | 0.63 | open |  |
| 12-31 10:01 | +10 | DOGE | UP | 0.63 | open |  |
| 12-31 10:01 | +5 | DOGE | UP | 0.63 | 0.69 | 0.28 |
| 12-31 10:01 | +10 stop | ETH | UP | 0.53 | 0.33 | -2.34 |
| 12-31 10:01 | +20 | ETH | UP | 0.53 | open |  |
| 12-31 10:01 | +15 | ETH | UP | 0.53 | open |  |
| 12-31 10:01 | +10 | ETH | UP | 0.53 | open |  |
| 12-31 10:01 | +5 | ETH | UP | 0.53 | 0.58 | 0.14 |
| 12-31 10:01 | +10 stop | BNB | UP | 0.64 | 0.42 | -2.50 |
| 12-31 10:01 | +20 | BNB | UP | 0.64 | open |  |
| 12-31 10:01 | +15 | BNB | UP | 0.64 | open |  |
| 12-31 10:01 | +10 | BNB | UP | 0.64 | open |  |
| 12-31 10:01 | +5 | BNB | UP | 0.64 | open |  |
