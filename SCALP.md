# Range-Scalp Bot

*Updated Tue Dec 15 13:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86838 | 75735 | 11103 (217) | 3 | $-23498.44 | -4.3% |
| **+10¢** | 64464 | 51475 | 12989 (271) | 4 | $-22149.61 | -5.5% |
| **+15¢** | 53962 | 39977 | 13985 (344) | 4 | $-20002.62 | -5.9% |
| **+20¢** | 48022 | 33310 | 14712 (424) | 4 | $-18071.29 | -6.0% |
| **+10¢ (15¢ stop)** | 105228 | 104939 | 289 (176) | 4 | $-38460.06 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 13:10 | +10 stop | BTC | DOWN | 0.65 | open |  |
| 12-15 13:10 | +10 stop | ETH | DOWN | 0.32 | open |  |
| 12-15 13:10 | +10 stop | NEAR | DOWN | 0.50 | open |  |
| 12-15 13:10 | +10 | NEAR | DOWN | 0.50 | open |  |
| 12-15 13:10 | +5 | NEAR | DOWN | 0.50 | 0.58 | 0.44 |
| 12-15 13:08 | +5 | BNB | DOWN | 0.68 | open |  |
| 12-15 13:08 | +10 stop | BNB | DOWN | 0.67 | open |  |
| 12-15 13:07 | +10 stop | BNB | UP | 0.63 | 0.44 | -2.25 |
| 12-15 13:07 | +5 | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-15 13:06 | +5 | BTC | UP | 0.71 | open |  |
| 12-15 13:06 | +10 stop | HYPE | DOWN | 0.62 | 0.81 | 1.62 |
| 12-15 13:06 | +20 | HYPE | DOWN | 0.62 | 0.91 | 2.61 |
| 12-15 13:06 | +15 | HYPE | DOWN | 0.62 | 0.81 | 1.62 |
| 12-15 13:06 | +10 | HYPE | DOWN | 0.62 | 0.81 | 1.62 |
| 12-15 13:06 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-15 13:06 | +5 | DOGE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-15 13:05 | +10 stop | BTC | UP | 0.64 | 0.43 | -2.45 |
| 12-15 13:05 | +20 | BTC | UP | 0.64 | open |  |
| 12-15 13:05 | +15 | BTC | UP | 0.62 | open |  |
| 12-15 13:05 | +5 | BTC | UP | 0.60 | 0.69 | 0.58 |
| 12-15 13:04 | +5 | ETH | UP | 0.62 | open |  |
| 12-15 13:04 | +10 stop | SOL | DOWN | 0.71 | 0.83 | 0.95 |
| 12-15 13:04 | +5 | DOGE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-15 13:04 | +5 | HYPE | DOWN | 0.68 | 0.73 | 0.21 |
| 12-15 13:03 | +10 stop | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-15 13:03 | +20 | DOGE | DOWN | 0.62 | 0.86 | 2.14 |
| 12-15 13:03 | +15 | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-15 13:03 | +10 | DOGE | DOWN | 0.62 | 0.78 | 1.30 |
| 12-15 13:03 | +5 | DOGE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-15 13:03 | +10 stop | ETH | UP | 0.61 | 0.41 | -2.33 |
| 12-15 13:03 | +20 | ETH | UP | 0.61 | open |  |
| 12-15 13:03 | +15 | ETH | UP | 0.61 | open |  |
| 12-15 13:03 | +10 | ETH | UP | 0.61 | open |  |
| 12-15 13:03 | +5 | ETH | UP | 0.61 | 0.69 | 0.49 |
| 12-15 13:03 | +10 | BTC | UP | 0.69 | open |  |
| 12-15 13:03 | +10 stop | BNB | UP | 0.61 | 0.72 | 0.78 |
| 12-15 13:02 | +10 stop | BTC | UP | 0.58 | 0.70 | 0.87 |
| 12-15 13:02 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 12-15 13:02 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-15 13:02 | +20 | ZEC | DOWN | 0.71 | 0.92 | 1.88 |
