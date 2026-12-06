# Range-Scalp Bot

*Updated Sun Dec 06 02:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80058 | 69824 | 10234 (183) | 4 | $-21758.52 | -4.3% |
| **+10¢** | 59534 | 47553 | 11981 (229) | 7 | $-20595.27 | -5.5% |
| **+15¢** | 49883 | 36991 | 12892 (290) | 7 | $-18497.10 | -5.9% |
| **+20¢** | 44404 | 30838 | 13566 (364) | 7 | $-16749.15 | -6.0% |
| **+10¢ (15¢ stop)** | 97332 | 97090 | 242 (145) | 6 | $-36073.28 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 02:50 | +10 stop | DOGE | UP | 0.63 | open |  |
| 12-06 02:50 | +5 | DOGE | UP | 0.61 | open |  |
| 12-06 02:49 | +10 stop | NEAR | UP | 0.65 | open |  |
| 12-06 02:49 | +5 | XRP | UP | 0.60 | open |  |
| 12-06 02:49 | +10 stop | ZEC | DOWN | 0.65 | open |  |
| 12-06 02:49 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-06 02:49 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-06 02:49 | +10 | ZEC | DOWN | 0.65 | open |  |
| 12-06 02:49 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-06 02:49 | +5 | DOGE | UP | 0.67 | 0.72 | 0.19 |
| 12-06 02:48 | +10 stop | HYPE | DOWN | 0.53 | open |  |
| 12-06 02:48 | +10 stop | XRP | DOWN | 0.49 | open |  |
| 12-06 02:48 | +20 | XRP | DOWN | 0.49 | open |  |
| 12-06 02:48 | +15 | XRP | DOWN | 0.49 | open |  |
| 12-06 02:48 | +10 | XRP | DOWN | 0.49 | open |  |
| 12-06 02:48 | +5 | XRP | DOWN | 0.49 | 0.54 | 0.14 |
| 12-06 02:48 | +10 stop | SOL | UP | 0.68 | 0.84 | 1.34 |
| 12-06 02:47 | +10 stop | NEAR | DOWN | 0.65 | 0.43 | -2.54 |
| 12-06 02:47 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-06 02:47 | +5 | NEAR | DOWN | 0.65 | open |  |
| 12-06 02:47 | +5 | ZEC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-06 02:47 | +5 | BNB | UP | 0.62 | 0.68 | 0.27 |
| 12-06 02:47 | +5 | SOL | UP | 0.67 | 0.76 | 0.61 |
| 12-06 02:47 | +10 stop | BNB | UP | 0.59 | 0.72 | 0.98 |
| 12-06 02:47 | +10 | BNB | UP | 0.59 | 0.72 | 0.98 |
| 12-06 02:47 | +5 | BNB | UP | 0.59 | 0.64 | 0.16 |
| 12-06 02:46 | +5 | SOL | UP | 0.59 | 0.64 | 0.16 |
| 12-06 02:46 | +10 stop | ETH | UP | 0.63 | 0.75 | 0.89 |
| 12-06 02:46 | +20 | ETH | UP | 0.63 | 0.83 | 1.73 |
| 12-06 02:46 | +15 | ETH | UP | 0.63 | 0.80 | 1.41 |
| 12-06 02:46 | +10 | ETH | UP | 0.63 | 0.75 | 0.89 |
| 12-06 02:46 | +5 | ETH | UP | 0.63 | 0.68 | 0.17 |
| 12-06 02:46 | +10 stop | BTC | UP | 0.63 | open |  |
| 12-06 02:46 | +20 | BTC | UP | 0.63 | open |  |
| 12-06 02:46 | +15 | BTC | UP | 0.63 | open |  |
| 12-06 02:46 | +10 | BTC | UP | 0.63 | open |  |
| 12-06 02:46 | +5 | BTC | UP | 0.63 | 0.69 | 0.28 |
| 12-06 02:46 | +10 stop | BNB | UP | 0.54 | 0.65 | 0.76 |
| 12-06 02:46 | +20 | BNB | UP | 0.54 | 0.75 | 1.78 |
| 12-06 02:46 | +15 | BNB | UP | 0.54 | 0.72 | 1.47 |
