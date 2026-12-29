# Range-Scalp Bot

*Updated Tue Dec 29 22:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106058 | 92530 | 13528 (280) | 0 | $-28446.59 | -4.3% |
| **+10¢** | 78408 | 62550 | 15858 (349) | 0 | $-27114.21 | -5.5% |
| **+15¢** | 65571 | 48524 | 17047 (437) | 1 | $-24322.36 | -5.9% |
| **+20¢** | 58368 | 40437 | 17931 (538) | 2 | $-21860.87 | -6.0% |
| **+10¢ (15¢ stop)** | 127621 | 127240 | 381 (229) | 0 | $-45164.53 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 22:31 | +10 stop | NEAR | DOWN | 0.51 | 0.67 | 1.26 |
| 12-29 22:31 | +20 | NEAR | DOWN | 0.51 | open |  |
| 12-29 22:31 | +15 | NEAR | DOWN | 0.51 | 0.67 | 1.26 |
| 12-29 22:31 | +10 | NEAR | DOWN | 0.51 | 0.67 | 1.26 |
| 12-29 22:31 | +5 | NEAR | DOWN | 0.51 | 0.67 | 1.26 |
| 12-29 22:30 | +10 stop | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-29 22:30 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-29 22:30 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-29 22:30 | +10 | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-29 22:30 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 12-29 22:26 | +10 stop | NEAR | UP | 0.67 | 0.80 | 1.03 |
| 12-29 22:26 | +5 | NEAR | UP | 0.60 | 0.65 | 0.17 |
| 12-29 22:20 | +10 stop | XRP | UP | 0.64 | 0.83 | 1.63 |
| 12-29 22:20 | +10 stop | SOL | UP | 0.70 | 0.53 | -2.03 |
| 12-29 22:20 | +10 stop | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-29 22:19 | +10 stop | ETH | DOWN | 0.62 | 0.42 | -2.35 |
| 12-29 22:19 | +10 stop | SOL | DOWN | 0.58 | 0.39 | -2.25 |
| 12-29 22:19 | +10 | SOL | DOWN | 0.58 | yes | -5.98 |
| 12-29 22:19 | +5 | SOL | DOWN | 0.58 | yes | -5.98 |
| 12-29 22:19 | +10 stop | DOGE | UP | 0.58 | 0.73 | 1.19 |
| 12-29 22:19 | +10 | DOGE | UP | 0.58 | 0.73 | 1.19 |
| 12-29 22:17 | +10 stop | NEAR | DOWN | 0.60 | 0.25 | -3.81 |
| 12-29 22:17 | +20 | NEAR | DOWN | 0.60 | no | 3.83 |
| 12-29 22:17 | +15 | NEAR | DOWN | 0.60 | no | 3.83 |
| 12-29 22:17 | +10 | NEAR | DOWN | 0.60 | no | 3.83 |
| 12-29 22:17 | +5 | NEAR | DOWN | 0.60 | 0.66 | 0.27 |
| 12-29 22:17 | +5 | BNB | DOWN | 0.54 | yes | -5.58 |
| 12-29 22:17 | +5 | DOGE | DOWN | 0.57 | yes | -5.88 |
| 12-29 22:17 | +10 stop | XRP | DOWN | 0.57 | 0.31 | -2.93 |
| 12-29 22:17 | +20 | XRP | DOWN | 0.57 | yes | -5.88 |
| 12-29 22:17 | +15 | XRP | DOWN | 0.57 | yes | -5.88 |
| 12-29 22:17 | +10 | XRP | DOWN | 0.57 | yes | -5.88 |
| 12-29 22:17 | +5 | XRP | DOWN | 0.57 | yes | -5.88 |
| 12-29 22:17 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-29 22:17 | +20 | BTC | DOWN | 0.61 | yes | -6.27 |
| 12-29 22:17 | +15 | BTC | DOWN | 0.61 | yes | -6.27 |
| 12-29 22:17 | +10 | BTC | DOWN | 0.61 | yes | -6.27 |
| 12-29 22:17 | +5 | BTC | DOWN | 0.61 | yes | -6.27 |
| 12-29 22:17 | +10 stop | ETH | DOWN | 0.66 | 0.50 | -1.94 |
| 12-29 22:17 | +20 | ETH | DOWN | 0.66 | yes | -6.76 |
