# Range-Scalp Bot

*Updated Fri Dec 25 04:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99635 | 86909 | 12726 (258) | 6 | $-26858.60 | -4.3% |
| **+10¢** | 73726 | 58828 | 14898 (315) | 6 | $-25535.70 | -5.5% |
| **+15¢** | 61695 | 45687 | 16008 (399) | 8 | $-22803.94 | -5.9% |
| **+20¢** | 54868 | 38025 | 16843 (495) | 9 | $-20586.49 | -6.0% |
| **+10¢ (15¢ stop)** | 120065 | 119713 | 352 (209) | 5 | $-43068.04 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 04:05 | +10 stop | BTC | UP | 0.64 | open |  |
| 12-25 04:05 | +10 stop | NEAR | UP | 0.62 | open |  |
| 12-25 04:05 | +10 | NEAR | UP | 0.62 | open |  |
| 12-25 04:05 | +5 | NEAR | UP | 0.62 | open |  |
| 12-25 04:04 | +10 stop | NEAR | DOWN | 0.44 | 0.57 | 0.94 |
| 12-25 04:04 | +10 | NEAR | DOWN | 0.43 | 0.57 | 1.04 |
| 12-25 04:04 | +10 stop | BNB | DOWN | 0.57 | open |  |
| 12-25 04:04 | +5 | NEAR | DOWN | 0.59 | 0.66 | 0.37 |
| 12-25 04:04 | +10 stop | BTC | DOWN | 0.64 | 0.48 | -1.95 |
| 12-25 04:04 | +20 | BTC | DOWN | 0.64 | open |  |
| 12-25 04:04 | +10 stop | HYPE | DOWN | 0.56 | open |  |
| 12-25 04:04 | +10 stop | SOL | DOWN | 0.64 | 0.47 | -2.05 |
| 12-25 04:03 | +10 stop | DOGE | DOWN | 0.65 | open |  |
| 12-25 04:03 | +10 stop | ETH | UP | 0.70 | 0.83 | 1.05 |
| 12-25 04:03 | +20 | ETH | UP | 0.70 | open |  |
| 12-25 04:03 | +15 | ETH | UP | 0.70 | open |  |
| 12-25 04:03 | +10 | ETH | UP | 0.70 | 0.83 | 1.05 |
| 12-25 04:03 | +5 | ETH | UP | 0.70 | 0.75 | 0.21 |
| 12-25 04:03 | +10 stop | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-25 04:03 | +20 | NEAR | DOWN | 0.56 | open |  |
| 12-25 04:03 | +15 | NEAR | DOWN | 0.56 | open |  |
| 12-25 04:03 | +10 | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-25 04:03 | +5 | NEAR | DOWN | 0.56 | 0.62 | 0.25 |
| 12-25 04:03 | +5 | BNB | UP | 0.60 | open |  |
| 12-25 04:03 | +10 stop | XRP | UP | 0.65 | 0.76 | 0.81 |
| 12-25 04:02 | +10 stop | BTC | UP | 0.56 | 0.41 | -1.85 |
| 12-25 04:02 | +15 | BTC | UP | 0.56 | open |  |
| 12-25 04:02 | +10 | BTC | UP | 0.57 | 0.69 | 0.87 |
| 12-25 04:02 | +5 | BTC | UP | 0.57 | 0.69 | 0.87 |
| 12-25 04:02 | +10 stop | HYPE | UP | 0.60 | 0.42 | -2.15 |
| 12-25 04:02 | +20 | HYPE | UP | 0.61 | open |  |
| 12-25 04:02 | +15 | HYPE | UP | 0.61 | open |  |
| 12-25 04:02 | +10 | HYPE | UP | 0.61 | open |  |
| 12-25 04:02 | +5 | HYPE | UP | 0.60 | open |  |
| 12-25 04:02 | +10 stop | BTC | DOWN | 0.38 | 0.54 | 1.25 |
| 12-25 04:02 | +20 | BTC | DOWN | 0.38 | 0.58 | 1.65 |
| 12-25 04:02 | +15 | BTC | DOWN | 0.38 | 0.54 | 1.25 |
| 12-25 04:02 | +10 | BTC | DOWN | 0.38 | 0.54 | 1.25 |
| 12-25 04:02 | +5 | BTC | DOWN | 0.38 | 0.54 | 1.25 |
| 12-25 04:02 | +10 stop | XRP | DOWN | 0.56 | 0.34 | -2.54 |
