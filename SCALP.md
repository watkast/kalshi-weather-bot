# Range-Scalp Bot

*Updated Thu Dec 24 12:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98650 | 86074 | 12576 (253) | 5 | $-26455.92 | -4.3% |
| **+10¢** | 72998 | 58269 | 14729 (309) | 5 | $-25146.03 | -5.5% |
| **+15¢** | 61116 | 45280 | 15836 (393) | 5 | $-22463.97 | -5.9% |
| **+20¢** | 54344 | 37684 | 16660 (487) | 5 | $-20255.94 | -5.9% |
| **+10¢ (15¢ stop)** | 118939 | 118596 | 343 (203) | 5 | $-42753.92 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 12:01 | +5 | DOGE | DOWN | 0.60 | open |  |
| 12-24 12:01 | +10 stop | NEAR | DOWN | 0.66 | open |  |
| 12-24 12:01 | +20 | NEAR | DOWN | 0.66 | open |  |
| 12-24 12:01 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-24 12:01 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-24 12:01 | +5 | NEAR | DOWN | 0.65 | open |  |
| 12-24 12:01 | +10 stop | SOL | DOWN | 0.62 | open |  |
| 12-24 12:01 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-24 12:01 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-24 12:01 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-24 12:01 | +5 | SOL | DOWN | 0.62 | open |  |
| 12-24 12:01 | +5 | DOGE | DOWN | 0.55 | 0.60 | 0.15 |
| 12-24 12:00 | +10 stop | BTC | DOWN | 0.71 | open |  |
| 12-24 12:00 | +20 | BTC | DOWN | 0.71 | open |  |
| 12-24 12:00 | +15 | BTC | DOWN | 0.71 | open |  |
| 12-24 12:00 | +10 | BTC | DOWN | 0.71 | open |  |
| 12-24 12:00 | +5 | BTC | DOWN | 0.71 | open |  |
| 12-24 12:00 | +10 stop | DOGE | DOWN | 0.64 | open |  |
| 12-24 12:00 | +20 | DOGE | DOWN | 0.64 | open |  |
| 12-24 12:00 | +15 | DOGE | DOWN | 0.64 | open |  |
| 12-24 12:00 | +10 | DOGE | DOWN | 0.64 | open |  |
| 12-24 12:00 | +5 | DOGE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-24 12:00 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-24 12:00 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-24 12:00 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-24 12:00 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-24 12:00 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-24 11:58 | +10 stop | BTC | UP | 0.42 | 0.56 | 1.04 |
| 12-24 11:57 | +10 stop | ETH | UP | 0.49 | 0.62 | 0.95 |
| 12-24 11:56 | +10 stop | BTC | UP | 0.59 | 0.42 | -2.05 |
| 12-24 11:56 | +10 stop | BTC | DOWN | 0.63 | 0.38 | -2.84 |
| 12-24 11:56 | +10 | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-24 11:56 | +5 | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-24 11:56 | +10 stop | ETH | DOWN | 0.60 | 0.41 | -2.24 |
| 12-24 11:56 | +20 | ETH | DOWN | 0.60 | yes | -6.17 |
| 12-24 11:56 | +15 | ETH | DOWN | 0.60 | yes | -6.17 |
| 12-24 11:56 | +10 | ETH | DOWN | 0.60 | yes | -6.17 |
| 12-24 11:56 | +5 | ETH | DOWN | 0.60 | yes | -6.17 |
| 12-24 11:53 | +10 stop | SOL | UP | 0.63 | 0.48 | -1.85 |
| 12-24 11:53 | +20 | SOL | UP | 0.63 | 0.91 | 2.61 |
