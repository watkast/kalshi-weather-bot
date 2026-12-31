# Range-Scalp Bot

*Updated Thu Dec 31 10:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108012 | 94235 | 13777 (284) | 6 | $-29003.24 | -4.3% |
| **+10¢** | 79845 | 63692 | 16153 (354) | 6 | $-27663.33 | -5.5% |
| **+15¢** | 66764 | 49401 | 17363 (446) | 8 | $-24809.53 | -5.9% |
| **+20¢** | 59409 | 41147 | 18262 (548) | 9 | $-22320.44 | -6.0% |
| **+10¢ (15¢ stop)** | 129840 | 129450 | 390 (235) | 0 | $-45834.91 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 10:26 | +10 stop | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-31 10:26 | +10 | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-31 10:26 | +5 | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-31 10:26 | +10 stop | HYPE | DOWN | 0.64 | 0.88 | 2.15 |
| 12-31 10:25 | +10 | HYPE | DOWN | 0.55 | 0.67 | 0.86 |
| 12-31 10:24 | +5 | HYPE | UP | 0.67 | open |  |
| 12-31 10:24 | +10 stop | HYPE | UP | 0.66 | 0.39 | -3.03 |
| 12-31 10:23 | +10 stop | ZEC | UP | 0.63 | 0.76 | 1.01 |
| 12-31 10:23 | +10 stop | HYPE | UP | 0.50 | 0.64 | 1.06 |
| 12-31 10:22 | +10 stop | ZEC | DOWN | 0.42 | 0.56 | 1.04 |
| 12-31 10:22 | +10 stop | ZEC | UP | 0.56 | 0.41 | -1.85 |
| 12-31 10:20 | +10 stop | HYPE | UP | 0.47 | 0.63 | 1.25 |
| 12-31 10:20 | +5 | ZEC | UP | 0.65 | 0.71 | 0.29 |
| 12-31 10:19 | +5 | ZEC | UP | 0.53 | 0.59 | 0.25 |
| 12-31 10:18 | +10 stop | BNB | DOWN | 0.70 | 0.82 | 0.94 |
| 12-31 10:18 | +10 stop | ETH | DOWN | 0.70 | 0.83 | 1.05 |
| 12-31 10:18 | +10 stop | SOL | DOWN | 0.65 | 0.78 | 1.01 |
| 12-31 10:18 | +10 stop | NEAR | DOWN | 0.71 | 0.92 | 1.85 |
| 12-31 10:18 | +10 | NEAR | DOWN | 0.71 | 0.92 | 1.85 |
| 12-31 10:18 | +10 stop | XRP | DOWN | 0.69 | 0.82 | 1.04 |
| 12-31 10:17 | +10 stop | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-31 10:17 | +10 stop | DOGE | DOWN | 0.60 | 0.72 | 0.88 |
| 12-31 10:17 | +5 | BTC | DOWN | 0.63 | 0.69 | 0.28 |
| 12-31 10:17 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.32 |
| 12-31 10:17 | +10 stop | BNB | UP | 0.65 | 0.42 | -2.64 |
| 12-31 10:17 | +20 | BNB | UP | 0.65 | open |  |
| 12-31 10:17 | +15 | BNB | UP | 0.65 | open |  |
| 12-31 10:17 | +10 | BNB | UP | 0.65 | open |  |
| 12-31 10:17 | +5 | BNB | UP | 0.65 | open |  |
| 12-31 10:16 | +5 | DOGE | UP | 0.57 | open |  |
| 12-31 10:16 | +5 | ETH | UP | 0.64 | open |  |
| 12-31 10:16 | +10 stop | NEAR | DOWN | 0.60 | 0.70 | 0.68 |
| 12-31 10:16 | +15 | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 12-31 10:16 | +10 | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 12-31 10:16 | +5 | NEAR | DOWN | 0.57 | 0.63 | 0.25 |
| 12-31 10:16 | +5 | SOL | UP | 0.61 | open |  |
| 12-31 10:16 | +10 stop | XRP | UP | 0.63 | 0.48 | -1.85 |
| 12-31 10:16 | +20 | XRP | UP | 0.64 | open |  |
| 12-31 10:16 | +15 | XRP | UP | 0.64 | open |  |
| 12-31 10:16 | +10 | XRP | UP | 0.64 | open |  |
