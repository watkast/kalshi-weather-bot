# Range-Scalp Bot

*Updated Sun Dec 27 09:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102975 | 89879 | 13096 (270) | 7 | $-27342.25 | -4.2% |
| **+10¢** | 76110 | 60752 | 15358 (329) | 8 | $-26141.88 | -5.5% |
| **+15¢** | 63656 | 47155 | 16501 (413) | 8 | $-23346.69 | -5.8% |
| **+20¢** | 56628 | 39260 | 17368 (513) | 8 | $-21035.45 | -5.9% |
| **+10¢ (15¢ stop)** | 123907 | 123541 | 366 (219) | 0 | $-44063.64 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 09:50 | +5 | NEAR | DOWN | 0.63 | 0.76 | 1.00 |
| 12-27 09:50 | +10 stop | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 12-27 09:50 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-27 09:50 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-27 09:49 | +10 stop | BNB | DOWN | 0.64 | 0.79 | 1.21 |
| 12-27 09:49 | +10 stop | NEAR | DOWN | 0.62 | 0.76 | 1.10 |
| 12-27 09:49 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-27 09:49 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-27 09:48 | +10 stop | XRP | UP | 0.56 | 0.38 | -2.15 |
| 12-27 09:48 | +20 | XRP | UP | 0.56 | open |  |
| 12-27 09:48 | +15 | XRP | UP | 0.56 | open |  |
| 12-27 09:48 | +10 | XRP | UP | 0.56 | open |  |
| 12-27 09:48 | +5 | XRP | UP | 0.56 | open |  |
| 12-27 09:48 | +5 | NEAR | UP | 0.49 | 0.56 | 0.34 |
| 12-27 09:48 | +10 stop | ZEC | DOWN | 0.62 | 0.79 | 1.45 |
| 12-27 09:47 | +10 stop | SOL | UP | 0.50 | 0.35 | -1.84 |
| 12-27 09:47 | +10 stop | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-27 09:47 | +5 | BNB | UP | 0.56 | open |  |
| 12-27 09:47 | +5 | BTC | UP | 0.51 | open |  |
| 12-27 09:47 | +10 stop | BNB | UP | 0.60 | 0.39 | -2.44 |
| 12-27 09:47 | +10 | BNB | UP | 0.60 | open |  |
| 12-27 09:47 | +5 | BNB | UP | 0.60 | 0.69 | 0.58 |
| 12-27 09:47 | +5 | BTC | UP | 0.61 | 0.66 | 0.17 |
| 12-27 09:47 | +10 stop | ETH | UP | 0.67 | 0.47 | -2.34 |
| 12-27 09:47 | +20 | ETH | UP | 0.67 | open |  |
| 12-27 09:47 | +15 | ETH | UP | 0.67 | open |  |
| 12-27 09:47 | +10 | ETH | UP | 0.67 | open |  |
| 12-27 09:47 | +5 | ETH | UP | 0.67 | open |  |
| 12-27 09:47 | +5 | SOL | UP | 0.69 | open |  |
| 12-27 09:46 | +10 stop | NEAR | UP | 0.57 | 0.37 | -2.35 |
| 12-27 09:46 | +20 | NEAR | UP | 0.57 | open |  |
| 12-27 09:46 | +15 | NEAR | UP | 0.57 | open |  |
| 12-27 09:46 | +10 | NEAR | UP | 0.58 | open |  |
| 12-27 09:46 | +5 | NEAR | UP | 0.58 | 0.65 | 0.36 |
| 12-27 09:46 | +10 stop | ZEC | UP | 0.58 | 0.39 | -2.29 |
| 12-27 09:46 | +20 | ZEC | UP | 0.58 | open |  |
| 12-27 09:46 | +15 | ZEC | UP | 0.58 | open |  |
| 12-27 09:46 | +10 | ZEC | UP | 0.58 | open |  |
| 12-27 09:46 | +5 | ZEC | UP | 0.58 | open |  |
| 12-27 09:46 | +10 stop | HYPE | UP | 0.67 | 0.48 | -2.24 |
