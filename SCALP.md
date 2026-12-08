# Range-Scalp Bot

*Updated Tue Dec 08 20:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82624 | 72041 | 10583 (197) | 3 | $-22563.45 | -4.3% |
| **+10¢** | 61393 | 49001 | 12392 (245) | 5 | $-21426.43 | -5.6% |
| **+15¢** | 51415 | 38081 | 13334 (310) | 6 | $-19341.95 | -6.0% |
| **+20¢** | 45771 | 31744 | 14027 (385) | 6 | $-17520.28 | -6.1% |
| **+10¢ (15¢ stop)** | 100345 | 100082 | 263 (157) | 4 | $-37115.07 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 20:31 | +10 stop | BTC | UP | 0.56 | open |  |
| 12-08 20:31 | +20 | BTC | UP | 0.56 | open |  |
| 12-08 20:31 | +15 | BTC | UP | 0.56 | open |  |
| 12-08 20:31 | +10 | BTC | UP | 0.56 | open |  |
| 12-08 20:31 | +5 | BTC | UP | 0.56 | 0.63 | 0.35 |
| 12-08 20:31 | +10 stop | BNB | UP | 0.63 | 0.78 | 1.20 |
| 12-08 20:31 | +20 | BNB | UP | 0.63 | open |  |
| 12-08 20:31 | +15 | BNB | UP | 0.64 | open |  |
| 12-08 20:31 | +10 | BNB | UP | 0.64 | 0.78 | 1.10 |
| 12-08 20:31 | +5 | BNB | UP | 0.64 | 0.78 | 1.10 |
| 12-08 20:31 | +10 stop | HYPE | DOWN | 0.61 | open |  |
| 12-08 20:31 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-08 20:31 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-08 20:31 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-08 20:31 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-08 20:31 | +10 stop | NEAR | DOWN | 0.59 | 0.41 | -2.16 |
| 12-08 20:31 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-08 20:31 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-08 20:31 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-08 20:31 | +5 | NEAR | DOWN | 0.58 | open |  |
| 12-08 20:31 | +10 stop | ZEC | DOWN | 0.63 | open |  |
| 12-08 20:31 | +20 | ZEC | DOWN | 0.63 | open |  |
| 12-08 20:31 | +15 | ZEC | DOWN | 0.63 | open |  |
| 12-08 20:31 | +10 | ZEC | DOWN | 0.63 | open |  |
| 12-08 20:31 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-08 20:30 | +10 stop | ETH | UP | 0.56 | open |  |
| 12-08 20:30 | +20 | ETH | UP | 0.55 | open |  |
| 12-08 20:30 | +15 | ETH | UP | 0.55 | open |  |
| 12-08 20:30 | +10 | ETH | UP | 0.55 | open |  |
| 12-08 20:30 | +5 | ETH | UP | 0.55 | 0.60 | 0.15 |
| 12-08 20:28 | +10 stop | NEAR | DOWN | 0.66 | 0.26 | -4.26 |
| 12-08 20:28 | +15 | NEAR | DOWN | 0.66 | yes | -6.72 |
| 12-08 20:28 | +10 | NEAR | DOWN | 0.66 | yes | -6.73 |
| 12-08 20:28 | +5 | NEAR | DOWN | 0.66 | yes | -6.73 |
| 12-08 20:25 | +10 stop | HYPE | DOWN | 0.61 | 0.81 | 1.72 |
| 12-08 20:24 | +10 stop | DOGE | DOWN | 0.62 | 0.85 | 2.04 |
| 12-08 20:24 | +10 stop | ETH | DOWN | 0.67 | 0.83 | 1.34 |
| 12-08 20:24 | +10 stop | HYPE | UP | 0.65 | 0.42 | -2.64 |
| 12-08 20:23 | +10 stop | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-08 20:23 | +10 stop | SOL | DOWN | 0.66 | 0.94 | 2.63 |
