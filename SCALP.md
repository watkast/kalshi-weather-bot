# Range-Scalp Bot

*Updated Sun Dec 27 18:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103627 | 90460 | 13167 (270) | 2 | $-27461.79 | -4.2% |
| **+10¢** | 76586 | 61148 | 15438 (329) | 3 | $-26201.16 | -5.4% |
| **+15¢** | 64055 | 47468 | 16587 (413) | 3 | $-23363.26 | -5.8% |
| **+20¢** | 56983 | 39525 | 17458 (513) | 3 | $-21040.45 | -5.9% |
| **+10¢ (15¢ stop)** | 124654 | 124288 | 366 (219) | 1 | $-44239.19 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 18:43 | +10 stop | ETH | DOWN | 0.13 | open |  |
| 12-27 18:43 | +5 | ETH | DOWN | 0.47 | 0.61 | 1.05 |
| 12-27 18:43 | +10 stop | ETH | DOWN | 0.56 | 0.66 | 0.66 |
| 12-27 18:43 | +20 | ETH | DOWN | 0.57 | open |  |
| 12-27 18:43 | +15 | ETH | DOWN | 0.59 | open |  |
| 12-27 18:43 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-27 18:43 | +5 | ETH | DOWN | 0.58 | 0.64 | 0.25 |
| 12-27 18:43 | +10 stop | NEAR | DOWN | 0.66 | 0.48 | -2.14 |
| 12-27 18:43 | +15 | NEAR | DOWN | 0.66 | 0.90 | 2.20 |
| 12-27 18:43 | +10 | NEAR | DOWN | 0.70 | 0.90 | 1.81 |
| 12-27 18:43 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |
| 12-27 18:40 | +10 stop | ZEC | UP | 0.55 | 0.22 | -3.61 |
| 12-27 18:39 | +10 stop | ZEC | UP | 0.68 | 0.53 | -1.84 |
| 12-27 18:37 | +5 | NEAR | DOWN | 0.62 | 0.69 | 0.38 |
| 12-27 18:36 | +10 stop | ETH | DOWN | 0.65 | 0.79 | 1.12 |
| 12-27 18:35 | +10 stop | BNB | DOWN | 0.70 | 0.81 | 0.84 |
| 12-27 18:35 | +10 | BNB | DOWN | 0.70 | 0.81 | 0.84 |
| 12-27 18:35 | +10 stop | ZEC | UP | 0.53 | 0.71 | 1.47 |
| 12-27 18:35 | +5 | BNB | DOWN | 0.70 | 0.79 | 0.63 |
| 12-27 18:35 | +10 stop | HYPE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-27 18:34 | +5 | BNB | DOWN | 0.61 | 0.66 | 0.17 |
| 12-27 18:34 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-27 18:33 | +10 stop | XRP | DOWN | 0.62 | 0.72 | 0.68 |
| 12-27 18:33 | +5 | XRP | DOWN | 0.63 | 0.72 | 0.58 |
| 12-27 18:33 | +10 stop | BNB | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 18:33 | +20 | BNB | DOWN | 0.57 | 0.79 | 1.90 |
| 12-27 18:33 | +15 | BNB | DOWN | 0.57 | 0.79 | 1.90 |
| 12-27 18:33 | +10 | BNB | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 18:33 | +5 | BNB | DOWN | 0.57 | 0.64 | 0.35 |
| 12-27 18:33 | +10 stop | HYPE | UP | 0.62 | 0.46 | -2.00 |
| 12-27 18:33 | +10 stop | BTC | UP | 0.46 | 0.30 | -1.93 |
| 12-27 18:33 | +20 | BTC | UP | 0.47 | open |  |
| 12-27 18:33 | +15 | BTC | UP | 0.47 | open |  |
| 12-27 18:33 | +10 | BTC | UP | 0.47 | open |  |
| 12-27 18:33 | +5 | BTC | UP | 0.47 | open |  |
| 12-27 18:32 | +10 stop | DOGE | UP | 0.67 | 0.79 | 0.97 |
| 12-27 18:32 | +10 stop | ETH | UP | 0.61 | 0.46 | -1.85 |
| 12-27 18:32 | +10 stop | ZEC | UP | 0.68 | 0.50 | -2.14 |
| 12-27 18:32 | +10 stop | ETH | DOWN | 0.68 | 0.35 | -3.60 |
| 12-27 18:32 | +20 | ETH | DOWN | 0.68 | 0.89 | 1.89 |
