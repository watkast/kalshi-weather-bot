# Range-Scalp Bot

*Updated Sat Dec 05 06:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79417 | 69256 | 10161 (182) | 1 | $-21648.47 | -4.3% |
| **+10¢** | 59051 | 47160 | 11891 (228) | 1 | $-20491.09 | -5.5% |
| **+15¢** | 49463 | 36664 | 12799 (289) | 1 | $-18457.48 | -5.9% |
| **+20¢** | 44026 | 30556 | 13470 (363) | 1 | $-16738.40 | -6.1% |
| **+10¢ (15¢ stop)** | 96533 | 96292 | 241 (144) | 1 | $-35752.34 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 06:16 | +10 stop | ETH | UP | 0.69 | open |  |
| 12-05 06:16 | +20 | ETH | UP | 0.69 | open |  |
| 12-05 06:16 | +15 | ETH | UP | 0.70 | open |  |
| 12-05 06:16 | +10 | ETH | UP | 0.70 | open |  |
| 12-05 06:16 | +5 | ETH | UP | 0.70 | open |  |
| 12-05 06:05 | +10 stop | HYPE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-05 06:05 | +10 stop | ZEC | UP | 0.64 | 0.78 | 1.10 |
| 12-05 06:03 | +10 stop | SOL | UP | 0.68 | 0.79 | 0.87 |
| 12-05 06:03 | +10 stop | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 12-05 06:03 | +10 stop | ZEC | UP | 0.60 | 0.41 | -2.24 |
| 12-05 06:02 | +10 stop | DOGE | UP | 0.68 | 0.78 | 0.71 |
| 12-05 06:02 | +10 stop | ETH | UP | 0.71 | 0.82 | 0.84 |
| 12-05 06:02 | +10 stop | XRP | UP | 0.69 | 0.84 | 1.25 |
| 12-05 06:02 | +10 stop | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-05 06:02 | +10 stop | BTC | UP | 0.64 | 0.76 | 0.90 |
| 12-05 06:02 | +20 | BTC | UP | 0.64 | 0.84 | 1.73 |
| 12-05 06:02 | +15 | BTC | UP | 0.64 | 0.79 | 1.21 |
| 12-05 06:02 | +10 | BTC | UP | 0.64 | 0.76 | 0.90 |
| 12-05 06:02 | +5 | BTC | UP | 0.64 | 0.69 | 0.18 |
| 12-05 06:01 | +10 stop | BNB | DOWN | 0.68 | 0.49 | -2.24 |
| 12-05 06:01 | +20 | BNB | DOWN | 0.68 | yes | -6.96 |
| 12-05 06:01 | +15 | BNB | DOWN | 0.66 | yes | -6.76 |
| 12-05 06:01 | +10 | BNB | DOWN | 0.66 | yes | -6.76 |
| 12-05 06:01 | +5 | BNB | DOWN | 0.66 | yes | -6.76 |
| 12-05 06:01 | +10 stop | SOL | DOWN | 0.66 | 0.37 | -3.23 |
| 12-05 06:01 | +20 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-05 06:01 | +15 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-05 06:01 | +10 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-05 06:01 | +5 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-05 06:01 | +10 stop | DOGE | DOWN | 0.69 | 0.50 | -2.23 |
| 12-05 06:01 | +20 | DOGE | DOWN | 0.70 | yes | -7.15 |
| 12-05 06:01 | +15 | DOGE | DOWN | 0.70 | yes | -7.15 |
| 12-05 06:01 | +10 | DOGE | DOWN | 0.70 | yes | -7.13 |
| 12-05 06:01 | +5 | DOGE | DOWN | 0.70 | yes | -7.13 |
| 12-05 06:01 | +10 stop | NEAR | DOWN | 0.70 | 0.55 | -1.83 |
| 12-05 06:01 | +20 | NEAR | DOWN | 0.69 | yes | -7.05 |
| 12-05 06:01 | +15 | NEAR | DOWN | 0.69 | yes | -7.05 |
| 12-05 06:01 | +10 | NEAR | DOWN | 0.68 | yes | -6.96 |
| 12-05 06:01 | +5 | NEAR | DOWN | 0.68 | yes | -6.96 |
| 12-05 06:01 | +10 stop | ETH | DOWN | 0.63 | 0.46 | -2.05 |
