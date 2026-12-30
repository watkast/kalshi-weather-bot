# Range-Scalp Bot

*Updated Wed Dec 30 12:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106832 | 93206 | 13626 (282) | 3 | $-28651.25 | -4.3% |
| **+10¢** | 78984 | 63009 | 15975 (351) | 3 | $-27312.16 | -5.5% |
| **+15¢** | 66052 | 48880 | 17172 (441) | 3 | $-24497.36 | -5.9% |
| **+20¢** | 58777 | 40716 | 18061 (543) | 5 | $-22049.45 | -6.0% |
| **+10¢ (15¢ stop)** | 128488 | 128101 | 387 (232) | 3 | $-45391.44 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 12:54 | +5 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 12:54 | +10 stop | NEAR | UP | 0.49 | open |  |
| 12-30 12:53 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 12:53 | +15 | DOGE | DOWN | 0.68 | open |  |
| 12-30 12:53 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 12:53 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-30 12:52 | +10 stop | SOL | DOWN | 0.70 | open |  |
| 12-30 12:52 | +10 | SOL | DOWN | 0.71 | open |  |
| 12-30 12:52 | +5 | SOL | DOWN | 0.70 | open |  |
| 12-30 12:52 | +10 stop | ZEC | DOWN | 0.64 | open |  |
| 12-30 12:52 | +15 | ETH | DOWN | 0.59 | 0.75 | 1.29 |
| 12-30 12:51 | +10 stop | ETH | DOWN | 0.68 | 0.52 | -1.94 |
| 12-30 12:51 | +5 | ETH | DOWN | 0.68 | 0.75 | 0.40 |
| 12-30 12:51 | +10 | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-30 12:50 | +10 stop | NEAR | UP | 0.61 | 0.45 | -1.95 |
| 12-30 12:50 | +15 | NEAR | UP | 0.61 | open |  |
| 12-30 12:50 | +10 | NEAR | UP | 0.58 | open |  |
| 12-30 12:50 | +5 | NEAR | UP | 0.58 | open |  |
| 12-30 12:50 | +5 | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-30 12:50 | +10 stop | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-30 12:49 | +10 stop | ZEC | UP | 0.54 | 0.37 | -2.05 |
| 12-30 12:49 | +10 stop | SOL | UP | 0.53 | 0.35 | -2.14 |
| 12-30 12:49 | +10 | HYPE | DOWN | 0.68 | 0.78 | 0.72 |
| 12-30 12:49 | +5 | HYPE | DOWN | 0.68 | 0.78 | 0.72 |
| 12-30 12:49 | +5 | NEAR | UP | 0.68 | 0.76 | 0.51 |
| 12-30 12:48 | +10 stop | ZEC | DOWN | 0.59 | 0.40 | -2.23 |
| 12-30 12:47 | +5 | ETH | DOWN | 0.60 | 0.69 | 0.55 |
| 12-30 12:47 | +10 stop | BTC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-30 12:47 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-30 12:47 | +15 | BTC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-30 12:47 | +10 | BTC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-30 12:47 | +5 | BTC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-30 12:47 | +5 | XRP | DOWN | 0.71 | 0.78 | 0.42 |
| 12-30 12:47 | +10 stop | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-30 12:47 | +20 | NEAR | UP | 0.58 | open |  |
| 12-30 12:47 | +15 | NEAR | UP | 0.58 | 0.76 | 1.49 |
| 12-30 12:47 | +10 | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-30 12:47 | +5 | NEAR | UP | 0.58 | 0.67 | 0.56 |
| 12-30 12:46 | +10 stop | HYPE | DOWN | 0.62 | 0.78 | 1.31 |
| 12-30 12:46 | +20 | HYPE | DOWN | 0.63 | 0.89 | 2.38 |
