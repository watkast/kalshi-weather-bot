# Range-Scalp Bot

*Updated Wed Dec 23 00:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96619 | 84282 | 12337 (251) | 0 | $-25986.91 | -4.3% |
| **+10¢** | 71537 | 57099 | 14438 (307) | 0 | $-24627.26 | -5.5% |
| **+15¢** | 59881 | 44347 | 15534 (391) | 0 | $-22118.94 | -5.9% |
| **+20¢** | 53237 | 36896 | 16341 (481) | 0 | $-20005.04 | -6.0% |
| **+10¢ (15¢ stop)** | 116617 | 116275 | 342 (203) | 0 | $-42105.79 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 00:06 | +10 stop | SOL | DOWN | 0.64 | 0.79 | 1.21 |
| 12-23 00:05 | +5 | NEAR | DOWN | 0.59 | 0.67 | 0.48 |
| 12-23 00:05 | +10 stop | ETH | DOWN | 0.66 | 0.78 | 0.91 |
| 12-23 00:04 | +10 stop | XRP | DOWN | 0.62 | 0.73 | 0.79 |
| 12-23 00:04 | +5 | SOL | UP | 0.53 | 0.61 | 0.45 |
| 12-23 00:04 | +10 stop | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-23 00:04 | +20 | DOGE | DOWN | 0.70 | 0.93 | 2.10 |
| 12-23 00:04 | +15 | DOGE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-23 00:04 | +10 | DOGE | DOWN | 0.70 | 0.82 | 0.94 |
| 12-23 00:04 | +5 | DOGE | DOWN | 0.70 | 0.76 | 0.32 |
| 12-23 00:03 | +5 | BNB | UP | 0.65 | no | -6.66 |
| 12-23 00:03 | +10 stop | ETH | DOWN | 0.49 | 0.64 | 1.15 |
| 12-23 00:03 | +10 stop | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-23 00:03 | +20 | HYPE | DOWN | 0.63 | 0.84 | 1.83 |
| 12-23 00:03 | +15 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-23 00:03 | +10 | HYPE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-23 00:03 | +5 | HYPE | DOWN | 0.62 | 0.71 | 0.58 |
| 12-23 00:02 | +5 | XRP | DOWN | 0.65 | 0.73 | 0.50 |
| 12-23 00:02 | +10 stop | BTC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-23 00:02 | +10 stop | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 12-23 00:02 | +20 | NEAR | DOWN | 0.57 | 0.81 | 2.11 |
| 12-23 00:02 | +15 | NEAR | DOWN | 0.57 | 0.75 | 1.48 |
| 12-23 00:02 | +10 | NEAR | DOWN | 0.57 | 0.67 | 0.66 |
| 12-23 00:02 | +5 | NEAR | DOWN | 0.57 | 0.63 | 0.25 |
| 12-23 00:02 | +10 stop | XRP | DOWN | 0.69 | 0.52 | -2.03 |
| 12-23 00:02 | +10 | XRP | DOWN | 0.69 | 0.81 | 0.94 |
| 12-23 00:02 | +10 stop | BNB | UP | 0.58 | 0.41 | -2.05 |
| 12-23 00:02 | +20 | BNB | UP | 0.58 | no | -5.98 |
| 12-23 00:02 | +15 | BNB | UP | 0.58 | no | -5.98 |
| 12-23 00:02 | +10 | BNB | UP | 0.58 | no | -5.98 |
| 12-23 00:02 | +5 | BNB | UP | 0.58 | 0.65 | 0.36 |
| 12-23 00:02 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.22 |
| 12-23 00:01 | +5 | XRP | DOWN | 0.62 | 0.67 | 0.17 |
| 12-23 00:01 | +10 stop | ZEC | DOWN | 0.58 | 0.81 | 2.02 |
| 12-23 00:01 | +20 | ZEC | DOWN | 0.58 | 0.81 | 2.02 |
| 12-23 00:01 | +15 | ZEC | DOWN | 0.58 | 0.81 | 2.02 |
| 12-23 00:01 | +10 | ZEC | DOWN | 0.57 | 0.81 | 2.11 |
| 12-23 00:01 | +5 | ZEC | DOWN | 0.57 | 0.66 | 0.56 |
| 12-23 00:01 | +10 stop | BTC | UP | 0.61 | 0.42 | -2.25 |
| 12-23 00:01 | +20 | BTC | UP | 0.61 | no | -6.27 |
