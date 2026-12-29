# Range-Scalp Bot

*Updated Tue Dec 29 16:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105816 | 92312 | 13504 (280) | 3 | $-28426.87 | -4.3% |
| **+10¢** | 78211 | 62380 | 15831 (348) | 3 | $-27153.86 | -5.5% |
| **+15¢** | 65403 | 48390 | 17013 (435) | 5 | $-24351.23 | -5.9% |
| **+20¢** | 58216 | 40323 | 17893 (536) | 7 | $-21883.18 | -6.0% |
| **+10¢ (15¢ stop)** | 127313 | 126934 | 379 (227) | 3 | $-45090.62 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 16:06 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-29 16:06 | +5 | NEAR | DOWN | 0.63 | open |  |
| 12-29 16:05 | +10 stop | ETH | DOWN | 0.68 | open |  |
| 12-29 16:05 | +10 | ETH | DOWN | 0.68 | open |  |
| 12-29 16:05 | +10 stop | NEAR | DOWN | 0.61 | open |  |
| 12-29 16:05 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-29 16:05 | +10 | NEAR | DOWN | 0.61 | open |  |
| 12-29 16:05 | +5 | NEAR | DOWN | 0.61 | 0.68 | 0.37 |
| 12-29 16:05 | +10 stop | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-29 16:05 | +10 stop | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-29 16:05 | +10 stop | ZEC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-29 16:04 | +5 | DOGE | DOWN | 0.71 | 0.84 | 1.05 |
| 12-29 16:04 | +10 stop | HYPE | UP | 0.54 | open |  |
| 12-29 16:04 | +10 | HYPE | UP | 0.55 | open |  |
| 12-29 16:04 | +5 | HYPE | UP | 0.54 | open |  |
| 12-29 16:03 | +5 | DOGE | DOWN | 0.58 | 0.64 | 0.25 |
| 12-29 16:03 | +5 | DOGE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-29 16:03 | +10 | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-29 16:03 | +5 | SOL | DOWN | 0.66 | 0.77 | 0.81 |
| 12-29 16:03 | +10 stop | ZEC | DOWN | 0.65 | 0.47 | -2.14 |
| 12-29 16:03 | +10 | ZEC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-29 16:03 | +5 | ZEC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-29 16:03 | +5 | ETH | DOWN | 0.59 | 0.64 | 0.16 |
| 12-29 16:03 | +10 stop | BNB | DOWN | 0.57 | 0.41 | -1.95 |
| 12-29 16:03 | +10 | BNB | DOWN | 0.57 | 0.67 | 0.66 |
| 12-29 16:03 | +5 | BNB | DOWN | 0.57 | 0.67 | 0.66 |
| 12-29 16:02 | +10 stop | XRP | DOWN | 0.56 | 0.68 | 0.88 |
| 12-29 16:02 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-29 16:02 | +15 | XRP | DOWN | 0.56 | 0.74 | 1.50 |
| 12-29 16:02 | +10 | XRP | DOWN | 0.56 | 0.68 | 0.88 |
| 12-29 16:02 | +5 | XRP | DOWN | 0.56 | 0.68 | 0.88 |
| 12-29 16:02 | +10 stop | ETH | DOWN | 0.53 | 0.63 | 0.65 |
| 12-29 16:02 | +20 | ETH | DOWN | 0.53 | open |  |
| 12-29 16:02 | +15 | ETH | DOWN | 0.53 | open |  |
| 12-29 16:02 | +10 | ETH | DOWN | 0.53 | 0.63 | 0.65 |
| 12-29 16:02 | +5 | ETH | DOWN | 0.53 | 0.58 | 0.14 |
| 12-29 16:02 | +10 stop | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-29 16:02 | +10 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-29 16:02 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-29 16:02 | +10 stop | DOGE | DOWN | 0.56 | 0.69 | 0.97 |
