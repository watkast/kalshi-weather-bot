# Range-Scalp Bot

*Updated Sun Dec 06 02:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80036 | 69802 | 10234 (183) | 0 | $-21766.24 | -4.3% |
| **+10¢** | 59521 | 47541 | 11980 (229) | 1 | $-20600.95 | -5.5% |
| **+15¢** | 49872 | 36981 | 12891 (290) | 1 | $-18505.01 | -5.9% |
| **+20¢** | 44392 | 30829 | 13563 (364) | 2 | $-16745.46 | -6.0% |
| **+10¢ (15¢ stop)** | 97308 | 97066 | 242 (145) | 0 | $-36062.84 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 02:26 | +10 | BTC | DOWN | 0.58 | 0.80 | 1.90 |
| 12-06 02:26 | +5 | BTC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-06 02:26 | +10 stop | DOGE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-06 02:26 | +15 | DOGE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-06 02:26 | +10 | DOGE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-06 02:26 | +5 | DOGE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-06 02:26 | +10 stop | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-06 02:26 | +20 | BNB | DOWN | 0.68 | 0.88 | 1.76 |
| 12-06 02:26 | +15 | BNB | DOWN | 0.68 | 0.83 | 1.24 |
| 12-06 02:26 | +10 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-06 02:26 | +5 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-06 02:26 | +10 stop | BTC | DOWN | 0.55 | 0.66 | 0.76 |
| 12-06 02:26 | +10 | BTC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-06 02:26 | +5 | BTC | DOWN | 0.53 | 0.59 | 0.25 |
| 12-06 02:26 | +5 | ETH | DOWN | 0.43 | 0.57 | 1.04 |
| 12-06 02:25 | +10 stop | ZEC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-06 02:25 | +10 | ZEC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-06 02:25 | +5 | ZEC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-06 02:24 | +10 stop | ETH | DOWN | 0.71 | 0.47 | -2.73 |
| 12-06 02:24 | +10 | ETH | DOWN | 0.71 | 0.84 | 1.05 |
| 12-06 02:24 | +5 | ETH | DOWN | 0.71 | 0.78 | 0.42 |
| 12-06 02:24 | +10 stop | HYPE | UP | 0.51 | 0.62 | 0.75 |
| 12-06 02:23 | +15 | SOL | DOWN | 0.56 | open |  |
| 12-06 02:23 | +5 | SOL | DOWN | 0.56 | 0.69 | 0.97 |
| 12-06 02:22 | +10 stop | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-06 02:22 | +15 | BTC | DOWN | 0.67 | 0.90 | 2.08 |
| 12-06 02:22 | +10 | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-06 02:22 | +5 | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-06 02:22 | +10 stop | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 02:22 | +15 | ETH | DOWN | 0.65 | 0.84 | 1.64 |
| 12-06 02:22 | +10 | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 02:22 | +5 | ETH | DOWN | 0.66 | 0.75 | 0.60 |
| 12-06 02:22 | +10 stop | SOL | DOWN | 0.62 | 0.37 | -2.89 |
| 12-06 02:22 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-06 02:22 | +5 | SOL | DOWN | 0.61 | 0.68 | 0.37 |
| 12-06 02:21 | +10 stop | ZEC | DOWN | 0.59 | 0.44 | -1.85 |
| 12-06 02:21 | +20 | ZEC | DOWN | 0.59 | 0.84 | 2.23 |
| 12-06 02:21 | +15 | ZEC | DOWN | 0.59 | 0.84 | 2.23 |
| 12-06 02:21 | +10 | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-06 02:21 | +5 | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
