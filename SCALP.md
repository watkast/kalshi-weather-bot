# Range-Scalp Bot

*Updated Thu Dec 24 13:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98802 | 86204 | 12598 (253) | 1 | $-26515.47 | -4.3% |
| **+10¢** | 73107 | 58352 | 14755 (309) | 4 | $-25215.47 | -5.5% |
| **+15¢** | 61199 | 45339 | 15860 (393) | 4 | $-22517.14 | -5.9% |
| **+20¢** | 54418 | 37731 | 16687 (487) | 4 | $-20327.26 | -6.0% |
| **+10¢ (15¢ stop)** | 119126 | 118783 | 343 (203) | 2 | $-42827.40 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 13:53 | +10 stop | DOGE | UP | 0.54 | open |  |
| 12-24 13:53 | +5 | DOGE | UP | 0.54 | 0.59 | 0.15 |
| 12-24 13:53 | +5 | BTC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-24 13:52 | +10 stop | ZEC | DOWN | 0.70 | 0.53 | -2.03 |
| 12-24 13:52 | +10 stop | BTC | DOWN | 0.54 | open |  |
| 12-24 13:52 | +5 | BTC | DOWN | 0.53 | 0.59 | 0.25 |
| 12-24 13:52 | +15 | DOGE | DOWN | 0.55 | open |  |
| 12-24 13:52 | +5 | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-24 13:50 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-24 13:49 | +10 stop | DOGE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-24 13:49 | +5 | DOGE | DOWN | 0.64 | 0.72 | 0.48 |
| 12-24 13:49 | +5 | NEAR | DOWN | 0.69 | 0.81 | 0.94 |
| 12-24 13:49 | +10 stop | ZEC | DOWN | 0.57 | 0.42 | -1.86 |
| 12-24 13:48 | +5 | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-24 13:48 | +5 | HYPE | DOWN | 0.64 | 0.71 | 0.43 |
| 12-24 13:48 | +10 | ZEC | UP | 0.50 | open |  |
| 12-24 13:48 | +10 stop | ZEC | UP | 0.62 | 0.40 | -2.54 |
| 12-24 13:47 | +5 | ZEC | UP | 0.59 | open |  |
| 12-24 13:47 | +10 stop | BNB | DOWN | 0.58 | 0.72 | 1.03 |
| 12-24 13:47 | +20 | BNB | DOWN | 0.59 | 0.79 | 1.71 |
| 12-24 13:47 | +15 | BNB | DOWN | 0.59 | 0.74 | 1.19 |
| 12-24 13:47 | +10 | BNB | DOWN | 0.59 | 0.72 | 0.98 |
| 12-24 13:47 | +5 | BNB | DOWN | 0.59 | 0.72 | 0.98 |
| 12-24 13:47 | +10 stop | NEAR | DOWN | 0.63 | 0.81 | 1.52 |
| 12-24 13:47 | +20 | NEAR | DOWN | 0.63 | 0.83 | 1.73 |
| 12-24 13:47 | +15 | NEAR | DOWN | 0.63 | 0.81 | 1.52 |
| 12-24 13:47 | +10 | NEAR | DOWN | 0.63 | 0.81 | 1.52 |
| 12-24 13:47 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-24 13:46 | +10 stop | DOGE | DOWN | 0.59 | 0.44 | -1.85 |
| 12-24 13:46 | +20 | DOGE | DOWN | 0.57 | open |  |
| 12-24 13:46 | +15 | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-24 13:46 | +10 | DOGE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-24 13:46 | +5 | DOGE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-24 13:46 | +10 stop | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-24 13:46 | +20 | ETH | DOWN | 0.68 | 0.89 | 1.87 |
| 12-24 13:46 | +15 | ETH | DOWN | 0.68 | 0.86 | 1.55 |
| 12-24 13:46 | +10 | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-24 13:46 | +5 | ETH | DOWN | 0.68 | 0.76 | 0.51 |
| 12-24 13:46 | +10 stop | BTC | UP | 0.46 | 0.23 | -2.61 |
| 12-24 13:46 | +20 | BTC | UP | 0.46 | open |  |
