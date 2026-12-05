# Range-Scalp Bot

*Updated Sat Dec 05 17:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79638 | 69455 | 10183 (183) | 6 | $-21675.17 | -4.3% |
| **+10¢** | 59219 | 47297 | 11922 (229) | 7 | $-20531.01 | -5.5% |
| **+15¢** | 49601 | 36772 | 12829 (290) | 7 | $-18458.49 | -5.9% |
| **+20¢** | 44156 | 30657 | 13499 (364) | 7 | $-16699.16 | -6.0% |
| **+10¢ (15¢ stop)** | 96832 | 96590 | 242 (145) | 0 | $-35869.25 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 17:20 | +10 stop | HYPE | UP | 0.68 | 0.83 | 1.24 |
| 12-05 17:20 | +10 | HYPE | UP | 0.68 | 0.83 | 1.24 |
| 12-05 17:20 | +5 | HYPE | UP | 0.68 | 0.83 | 1.24 |
| 12-05 17:20 | +10 stop | DOGE | UP | 0.66 | 0.81 | 1.23 |
| 12-05 17:20 | +10 stop | ETH | UP | 0.64 | 0.77 | 1.00 |
| 12-05 17:19 | +10 stop | BNB | UP | 0.71 | 0.85 | 1.16 |
| 12-05 17:18 | +10 stop | DOGE | DOWN | 0.55 | 0.30 | -2.83 |
| 12-05 17:18 | +10 stop | ETH | DOWN | 0.56 | 0.34 | -2.54 |
| 12-05 17:18 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-05 17:18 | +15 | ETH | DOWN | 0.56 | open |  |
| 12-05 17:18 | +10 | ETH | DOWN | 0.56 | open |  |
| 12-05 17:18 | +5 | ETH | DOWN | 0.56 | open |  |
| 12-05 17:18 | +10 stop | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-05 17:18 | +10 stop | XRP | UP | 0.69 | 0.83 | 1.15 |
| 12-05 17:18 | +10 stop | NEAR | UP | 0.70 | 0.85 | 1.26 |
| 12-05 17:18 | +10 stop | HYPE | UP | 0.64 | 0.75 | 0.79 |
| 12-05 17:18 | +20 | HYPE | UP | 0.64 | 0.89 | 2.26 |
| 12-05 17:18 | +15 | HYPE | UP | 0.64 | 0.83 | 1.63 |
| 12-05 17:18 | +10 | HYPE | UP | 0.64 | 0.75 | 0.79 |
| 12-05 17:18 | +5 | HYPE | UP | 0.64 | 0.75 | 0.79 |
| 12-05 17:17 | +10 stop | BTC | DOWN | 0.58 | 0.22 | -3.91 |
| 12-05 17:17 | +20 | BTC | DOWN | 0.58 | open |  |
| 12-05 17:17 | +15 | BTC | DOWN | 0.58 | open |  |
| 12-05 17:17 | +10 | BTC | DOWN | 0.57 | open |  |
| 12-05 17:17 | +5 | BTC | DOWN | 0.58 | 0.66 | 0.46 |
| 12-05 17:17 | +10 stop | BNB | DOWN | 0.63 | 0.43 | -2.35 |
| 12-05 17:17 | +20 | BNB | DOWN | 0.63 | open |  |
| 12-05 17:17 | +15 | BNB | DOWN | 0.63 | open |  |
| 12-05 17:17 | +10 | BNB | DOWN | 0.63 | open |  |
| 12-05 17:17 | +5 | BNB | DOWN | 0.64 | open |  |
| 12-05 17:17 | +5 | XRP | DOWN | 0.55 | open |  |
| 12-05 17:16 | +10 stop | XRP | DOWN | 0.60 | 0.45 | -1.85 |
| 12-05 17:16 | +20 | XRP | DOWN | 0.60 | open |  |
| 12-05 17:16 | +15 | XRP | DOWN | 0.60 | open |  |
| 12-05 17:16 | +10 | XRP | DOWN | 0.60 | open |  |
| 12-05 17:16 | +5 | XRP | DOWN | 0.60 | 0.66 | 0.27 |
| 12-05 17:16 | +10 stop | ZEC | UP | 0.59 | 0.71 | 0.88 |
| 12-05 17:16 | +20 | ZEC | UP | 0.59 | 0.80 | 1.81 |
| 12-05 17:16 | +15 | ZEC | UP | 0.59 | 0.80 | 1.81 |
| 12-05 17:16 | +10 | ZEC | UP | 0.59 | 0.71 | 0.88 |
