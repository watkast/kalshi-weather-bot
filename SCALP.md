# Range-Scalp Bot

*Updated Tue Dec 08 07:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82279 | 71750 | 10529 (195) | 0 | $-22400.67 | -4.3% |
| **+10¢** | 61150 | 48830 | 12320 (243) | 0 | $-21184.45 | -5.5% |
| **+15¢** | 51209 | 37953 | 13256 (307) | 0 | $-19086.29 | -5.9% |
| **+20¢** | 45578 | 31630 | 13948 (382) | 0 | $-17293.95 | -6.0% |
| **+10¢ (15¢ stop)** | 99940 | 99678 | 262 (156) | 0 | $-36904.38 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 07:12 | +10 stop | NEAR | DOWN | 0.39 | 0.67 | 2.50 |
| 12-08 07:12 | +15 | NEAR | DOWN | 0.39 | 0.67 | 2.50 |
| 12-08 07:12 | +10 | NEAR | DOWN | 0.39 | 0.67 | 2.50 |
| 12-08 07:12 | +5 | NEAR | DOWN | 0.39 | 0.67 | 2.50 |
| 12-08 07:08 | +10 stop | BTC | DOWN | 0.61 | 0.76 | 1.20 |
| 12-08 07:08 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-08 07:08 | +5 | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-08 07:07 | +10 stop | HYPE | DOWN | 0.57 | 0.77 | 1.69 |
| 12-08 07:07 | +10 stop | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-08 07:07 | +10 stop | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-08 07:06 | +10 stop | ZEC | UP | 0.57 | 0.42 | -1.86 |
| 12-08 07:06 | +5 | HYPE | UP | 0.71 | 0.79 | 0.54 |
| 12-08 07:06 | +5 | BNB | DOWN | 0.69 | 0.81 | 0.94 |
| 12-08 07:06 | +10 stop | XRP | DOWN | 0.65 | 0.81 | 1.33 |
| 12-08 07:05 | +10 stop | XRP | UP | 0.44 | 0.57 | 0.94 |
| 12-08 07:05 | +5 | SOL | DOWN | 0.64 | 0.70 | 0.28 |
| 12-08 07:05 | +5 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-08 07:05 | +10 stop | DOGE | UP | 0.68 | 0.52 | -1.94 |
| 12-08 07:04 | +10 stop | HYPE | UP | 0.68 | 0.52 | -1.93 |
| 12-08 07:04 | +20 | HYPE | UP | 0.66 | 0.92 | 2.37 |
| 12-08 07:04 | +15 | HYPE | UP | 0.66 | 0.83 | 1.44 |
| 12-08 07:04 | +10 | HYPE | UP | 0.66 | 0.79 | 1.02 |
| 12-08 07:04 | +5 | HYPE | UP | 0.66 | 0.71 | 0.19 |
| 12-08 07:03 | +10 stop | BTC | UP | 0.65 | 0.47 | -2.14 |
| 12-08 07:03 | +10 stop | DOGE | UP | 0.65 | 0.49 | -1.94 |
| 12-08 07:03 | +20 | DOGE | UP | 0.65 | no | -6.66 |
| 12-08 07:03 | +15 | DOGE | UP | 0.65 | no | -6.66 |
| 12-08 07:03 | +10 | DOGE | UP | 0.65 | 0.76 | 0.81 |
| 12-08 07:03 | +5 | DOGE | UP | 0.65 | 0.74 | 0.60 |
| 12-08 07:02 | +10 stop | BNB | DOWN | 0.57 | 0.81 | 2.11 |
| 12-08 07:02 | +20 | BNB | DOWN | 0.57 | 0.81 | 2.11 |
| 12-08 07:02 | +15 | BNB | DOWN | 0.57 | 0.81 | 2.11 |
| 12-08 07:02 | +10 | BNB | DOWN | 0.57 | 0.81 | 2.11 |
| 12-08 07:02 | +5 | BNB | DOWN | 0.58 | 0.65 | 0.36 |
| 12-08 07:02 | +5 | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-08 07:02 | +10 stop | NEAR | UP | 0.64 | 0.40 | -2.74 |
| 12-08 07:02 | +10 stop | ZEC | UP | 0.70 | 0.54 | -1.93 |
| 12-08 07:02 | +10 stop | XRP | DOWN | 0.58 | 0.38 | -2.35 |
| 12-08 07:02 | +20 | XRP | DOWN | 0.58 | 0.81 | 2.01 |
| 12-08 07:02 | +15 | XRP | DOWN | 0.58 | 0.73 | 1.18 |
