# Range-Scalp Bot

*Updated Tue Dec 08 08:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82346 | 71814 | 10532 (195) | 1 | $-22384.35 | -4.3% |
| **+10¢** | 61193 | 48869 | 12324 (243) | 2 | $-21168.27 | -5.5% |
| **+15¢** | 51242 | 37983 | 13259 (307) | 3 | $-19057.25 | -5.9% |
| **+20¢** | 45609 | 31658 | 13951 (382) | 3 | $-17256.47 | -6.0% |
| **+10¢ (15¢ stop)** | 100017 | 99755 | 262 (156) | 0 | $-36951.53 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 08:14 | +10 stop | BNB | DOWN | 0.49 | 0.63 | 1.05 |
| 12-08 08:14 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-08 08:14 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-08 08:14 | +10 | BNB | DOWN | 0.55 | open |  |
| 12-08 08:14 | +5 | BNB | DOWN | 0.54 | 0.63 | 0.56 |
| 12-08 08:13 | +10 stop | XRP | DOWN | 0.61 | 0.75 | 1.12 |
| 12-08 08:13 | +20 | XRP | DOWN | 0.61 | open |  |
| 12-08 08:13 | +15 | XRP | DOWN | 0.62 | open |  |
| 12-08 08:13 | +10 | XRP | DOWN | 0.61 | 0.75 | 1.13 |
| 12-08 08:13 | +5 | XRP | DOWN | 0.61 | 0.75 | 1.13 |
| 12-08 08:10 | +10 stop | ETH | UP | 0.57 | 0.30 | -3.01 |
| 12-08 08:10 | +5 | ETH | UP | 0.56 | 0.61 | 0.15 |
| 12-08 08:10 | +10 stop | BTC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-08 08:09 | +10 stop | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-08 08:09 | +10 | NEAR | DOWN | 0.64 | 0.76 | 0.90 |
| 12-08 08:09 | +5 | NEAR | DOWN | 0.63 | 0.76 | 1.00 |
| 12-08 08:08 | +10 stop | NEAR | DOWN | 0.64 | 0.76 | 0.90 |
| 12-08 08:08 | +10 stop | SOL | UP | 0.67 | 0.52 | -1.84 |
| 12-08 08:08 | +10 stop | ETH | UP | 0.61 | 0.77 | 1.30 |
| 12-08 08:08 | +5 | ETH | UP | 0.61 | 0.77 | 1.30 |
| 12-08 08:08 | +10 stop | XRP | UP | 0.59 | 0.42 | -2.05 |
| 12-08 08:07 | +5 | ETH | UP | 0.58 | 0.63 | 0.15 |
| 12-08 08:07 | +10 stop | XRP | UP | 0.54 | 0.66 | 0.86 |
| 12-08 08:07 | +10 stop | SOL | UP | 0.60 | 0.70 | 0.68 |
| 12-08 08:06 | +10 stop | BNB | UP | 0.63 | 0.29 | -3.72 |
| 12-08 08:06 | +5 | BNB | UP | 0.63 | 0.68 | 0.17 |
| 12-08 08:05 | +5 | DOGE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-08 08:05 | +5 | ZEC | UP | 0.71 | open |  |
| 12-08 08:05 | +5 | BTC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-08 08:05 | +10 stop | NEAR | UP | 0.60 | 0.74 | 1.09 |
| 12-08 08:04 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-08 08:04 | +10 stop | XRP | DOWN | 0.63 | 0.45 | -2.15 |
| 12-08 08:04 | +5 | ZEC | UP | 0.54 | 0.70 | 1.27 |
| 12-08 08:03 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-08 08:03 | +5 | BNB | UP | 0.53 | 0.58 | 0.14 |
| 12-08 08:03 | +10 stop | SOL | DOWN | 0.62 | 0.46 | -1.95 |
| 12-08 08:03 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 12-08 08:03 | +5 | ETH | UP | 0.53 | 0.58 | 0.14 |
| 12-08 08:03 | +5 | DOGE | DOWN | 0.55 | 0.60 | 0.15 |
| 12-08 08:02 | +10 stop | NEAR | UP | 0.65 | 0.49 | -1.94 |
