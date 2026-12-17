# Range-Scalp Bot

*Updated Thu Dec 17 07:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88167 | 76889 | 11278 (228) | 3 | $-23798.19 | -4.3% |
| **+10¢** | 65435 | 52254 | 13181 (283) | 5 | $-22351.83 | -5.4% |
| **+15¢** | 54769 | 40580 | 14189 (359) | 4 | $-20125.63 | -5.9% |
| **+20¢** | 48740 | 33814 | 14926 (440) | 4 | $-18162.19 | -5.9% |
| **+10¢ (15¢ stop)** | 106723 | 106420 | 303 (185) | 1 | $-38803.98 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 07:13 | +5 | DOGE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-17 07:13 | +10 stop | DOGE | DOWN | 0.71 | open |  |
| 12-17 07:12 | +10 stop | DOGE | UP | 0.56 | 0.67 | 0.76 |
| 12-17 07:12 | +5 | DOGE | UP | 0.58 | 0.67 | 0.56 |
| 12-17 07:12 | +10 stop | ETH | UP | 0.64 | 0.91 | 2.48 |
| 12-17 07:12 | +5 | ETH | UP | 0.64 | 0.91 | 2.48 |
| 12-17 07:10 | +10 stop | BNB | DOWN | 0.67 | 0.45 | -2.49 |
| 12-17 07:10 | +10 stop | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-17 07:09 | +10 stop | NEAR | DOWN | 0.60 | 0.78 | 1.50 |
| 12-17 07:09 | +20 | NEAR | DOWN | 0.60 | 0.84 | 2.13 |
| 12-17 07:09 | +15 | NEAR | DOWN | 0.60 | 0.78 | 1.50 |
| 12-17 07:09 | +10 | NEAR | DOWN | 0.60 | 0.78 | 1.50 |
| 12-17 07:09 | +5 | NEAR | DOWN | 0.60 | 0.78 | 1.50 |
| 12-17 07:09 | +5 | ZEC | UP | 0.66 | 0.88 | 1.96 |
| 12-17 07:09 | +10 stop | ZEC | DOWN | 0.49 | 0.34 | -1.84 |
| 12-17 07:09 | +5 | ZEC | DOWN | 0.49 | 0.56 | 0.34 |
| 12-17 07:08 | +5 | ETH | UP | 0.60 | 0.73 | 0.99 |
| 12-17 07:07 | +10 stop | BTC | UP | 0.71 | 0.83 | 0.95 |
| 12-17 07:06 | +10 stop | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-17 07:06 | +10 stop | ZEC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-17 07:06 | +10 stop | NEAR | UP | 0.39 | 0.54 | 1.15 |
| 12-17 07:06 | +10 stop | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-17 07:06 | +10 stop | BNB | UP | 0.58 | 0.39 | -2.25 |
| 12-17 07:05 | +10 stop | BNB | UP | 0.69 | 0.54 | -1.83 |
| 12-17 07:05 | +10 | BNB | UP | 0.69 | open |  |
| 12-17 07:05 | +5 | BNB | UP | 0.69 | open |  |
| 12-17 07:05 | +5 | ETH | UP | 0.62 | 0.68 | 0.27 |
| 12-17 07:05 | +5 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-17 07:05 | +5 | ZEC | DOWN | 0.58 | 0.66 | 0.46 |
| 12-17 07:05 | +5 | ETH | DOWN | 0.55 | 0.64 | 0.55 |
| 12-17 07:05 | +5 | BNB | DOWN | 0.60 | 0.67 | 0.37 |
| 12-17 07:04 | +5 | SOL | UP | 0.59 | 0.65 | 0.27 |
| 12-17 07:04 | +5 | XRP | UP | 0.66 | 0.78 | 0.91 |
| 12-17 07:04 | +10 stop | BTC | DOWN | 0.59 | 0.34 | -2.83 |
| 12-17 07:04 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-17 07:04 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-17 07:04 | +10 | BTC | DOWN | 0.59 | open |  |
| 12-17 07:04 | +5 | BTC | DOWN | 0.59 | open |  |
| 12-17 07:04 | +5 | ETH | DOWN | 0.58 | 0.64 | 0.25 |
| 12-17 07:03 | +10 stop | NEAR | DOWN | 0.64 | 0.42 | -2.55 |
