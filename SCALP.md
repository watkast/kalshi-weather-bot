# Range-Scalp Bot

*Updated Thu Dec 10 11:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83807 | 73094 | 10713 (205) | 5 | $-22698.52 | -4.3% |
| **+10¢** | 62237 | 49696 | 12541 (257) | 6 | $-21480.88 | -5.5% |
| **+15¢** | 52111 | 38605 | 13506 (322) | 8 | $-19455.01 | -5.9% |
| **+20¢** | 46387 | 32181 | 14206 (398) | 8 | $-17579.89 | -6.0% |
| **+10¢ (15¢ stop)** | 101733 | 101457 | 276 (167) | 4 | $-37591.03 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 11:23 | +10 | DOGE | DOWN | 0.54 | open |  |
| 12-10 11:23 | +10 stop | NEAR | UP | 0.71 | open |  |
| 12-10 11:23 | +10 | NEAR | UP | 0.71 | open |  |
| 12-10 11:23 | +5 | NEAR | UP | 0.71 | open |  |
| 12-10 11:22 | +10 stop | BNB | DOWN | 0.51 | open |  |
| 12-10 11:22 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-10 11:22 | +10 stop | SOL | UP | 0.59 | 0.73 | 1.09 |
| 12-10 11:22 | +15 | SOL | UP | 0.59 | open |  |
| 12-10 11:22 | +10 | SOL | UP | 0.60 | 0.73 | 1.03 |
| 12-10 11:22 | +5 | SOL | UP | 0.57 | 0.73 | 1.28 |
| 12-10 11:22 | +10 stop | DOGE | DOWN | 0.70 | open |  |
| 12-10 11:22 | +10 stop | HYPE | DOWN | 0.68 | open |  |
| 12-10 11:22 | +10 stop | NEAR | UP | 0.58 | 0.69 | 0.74 |
| 12-10 11:22 | +10 | NEAR | UP | 0.58 | 0.69 | 0.80 |
| 12-10 11:22 | +5 | NEAR | UP | 0.58 | 0.69 | 0.78 |
| 12-10 11:21 | +10 stop | XRP | UP | 0.69 | 0.52 | -2.01 |
| 12-10 11:21 | +10 | XRP | UP | 0.68 | open |  |
| 12-10 11:21 | +5 | XRP | UP | 0.68 | open |  |
| 12-10 11:21 | +10 stop | BNB | UP | 0.69 | 0.45 | -2.73 |
| 12-10 11:21 | +10 stop | ETH | UP | 0.68 | 0.47 | -2.44 |
| 12-10 11:21 | +10 stop | HYPE | UP | 0.61 | 0.44 | -2.05 |
| 12-10 11:21 | +10 stop | XRP | DOWN | 0.40 | 0.54 | 1.05 |
| 12-10 11:21 | +20 | XRP | DOWN | 0.40 | open |  |
| 12-10 11:21 | +15 | XRP | DOWN | 0.40 | open |  |
| 12-10 11:21 | +10 | XRP | DOWN | 0.40 | 0.54 | 1.05 |
| 12-10 11:21 | +5 | XRP | DOWN | 0.40 | 0.54 | 1.05 |
| 12-10 11:20 | +10 stop | NEAR | UP | 0.66 | 0.76 | 0.71 |
| 12-10 11:20 | +20 | NEAR | UP | 0.66 | open |  |
| 12-10 11:20 | +15 | NEAR | UP | 0.66 | open |  |
| 12-10 11:20 | +10 | NEAR | UP | 0.66 | 0.76 | 0.72 |
| 12-10 11:20 | +5 | NEAR | UP | 0.66 | 0.76 | 0.71 |
| 12-10 11:20 | +10 stop | BNB | DOWN | 0.66 | 0.51 | -1.84 |
| 12-10 11:20 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-10 11:20 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-10 11:20 | +10 stop | ETH | DOWN | 0.60 | 0.30 | -3.32 |
| 12-10 11:20 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-10 11:20 | +5 | ETH | DOWN | 0.60 | open |  |
| 12-10 11:20 | +10 stop | DOGE | DOWN | 0.58 | 0.36 | -2.55 |
| 12-10 11:20 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-10 11:20 | +10 | DOGE | DOWN | 0.59 | 0.71 | 0.88 |
