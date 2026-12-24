# Range-Scalp Bot

*Updated Thu Dec 24 11:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98555 | 85997 | 12558 (253) | 3 | $-26379.70 | -4.3% |
| **+10¢** | 72932 | 58223 | 14709 (309) | 4 | $-25068.17 | -5.5% |
| **+15¢** | 61064 | 45248 | 15816 (393) | 4 | $-22391.15 | -5.8% |
| **+20¢** | 54298 | 37660 | 16638 (487) | 4 | $-20171.32 | -5.9% |
| **+10¢ (15¢ stop)** | 118848 | 118505 | 343 (203) | 0 | $-42697.07 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 10:53 | +10 stop | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-24 10:53 | +10 stop | NEAR | DOWN | 0.60 | 0.79 | 1.61 |
| 12-24 10:52 | +10 stop | SOL | UP | 0.55 | 0.39 | -1.95 |
| 12-24 10:51 | +10 stop | BTC | UP | 0.62 | 0.37 | -2.84 |
| 12-24 10:51 | +5 | BTC | UP | 0.63 | 0.69 | 0.28 |
| 12-24 10:51 | +10 stop | HYPE | DOWN | 0.50 | 0.64 | 1.05 |
| 12-24 10:50 | +10 stop | NEAR | DOWN | 0.58 | 0.42 | -1.96 |
| 12-24 10:50 | +10 stop | SOL | UP | 0.61 | 0.72 | 0.78 |
| 12-24 10:50 | +5 | HYPE | UP | 0.57 | 0.77 | 1.69 |
| 12-24 10:50 | +10 stop | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-24 10:49 | +10 stop | BNB | DOWN | 0.54 | 0.71 | 1.37 |
| 12-24 10:48 | +5 | XRP | DOWN | 0.66 | 0.73 | 0.40 |
| 12-24 10:48 | +5 | ETH | DOWN | 0.64 | 0.73 | 0.59 |
| 12-24 10:48 | +10 stop | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-24 10:48 | +20 | XRP | DOWN | 0.63 | 0.86 | 2.04 |
| 12-24 10:48 | +15 | XRP | DOWN | 0.63 | 0.80 | 1.41 |
| 12-24 10:48 | +10 | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-24 10:48 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.28 |
| 12-24 10:48 | +10 stop | BTC | UP | 0.59 | 0.70 | 0.78 |
| 12-24 10:48 | +20 | BTC | UP | 0.61 | open |  |
| 12-24 10:48 | +15 | BTC | UP | 0.61 | open |  |
| 12-24 10:48 | +10 | BTC | UP | 0.62 | open |  |
| 12-24 10:48 | +5 | BTC | UP | 0.62 | 0.70 | 0.48 |
| 12-24 10:48 | +5 | SOL | DOWN | 0.53 | 0.60 | 0.35 |
| 12-24 10:48 | +10 stop | DOGE | DOWN | 0.69 | 0.81 | 0.98 |
| 12-24 10:48 | +10 | DOGE | DOWN | 0.68 | 0.81 | 1.03 |
| 12-24 10:47 | +10 stop | ETH | DOWN | 0.56 | 0.73 | 1.38 |
| 12-24 10:47 | +20 | ETH | DOWN | 0.56 | 0.85 | 2.63 |
| 12-24 10:47 | +15 | ETH | DOWN | 0.56 | 0.73 | 1.38 |
| 12-24 10:47 | +10 | ETH | DOWN | 0.56 | 0.73 | 1.38 |
| 12-24 10:47 | +5 | ETH | DOWN | 0.56 | 0.62 | 0.25 |
| 12-24 10:47 | +10 stop | ZEC | DOWN | 0.58 | 0.71 | 0.97 |
| 12-24 10:47 | +5 | DOGE | DOWN | 0.68 | 0.74 | 0.30 |
| 12-24 10:47 | +5 | SOL | DOWN | 0.59 | 0.65 | 0.27 |
| 12-24 10:47 | +10 stop | NEAR | DOWN | 0.66 | 0.45 | -2.44 |
| 12-24 10:47 | +10 stop | BNB | UP | 0.62 | 0.43 | -2.25 |
| 12-24 10:47 | +20 | BNB | UP | 0.62 | open |  |
| 12-24 10:47 | +15 | BNB | UP | 0.62 | open |  |
| 12-24 10:47 | +10 | BNB | UP | 0.62 | open |  |
| 12-24 10:47 | +5 | BNB | UP | 0.60 | open |  |
