# Range-Scalp Bot

*Updated Sun Dec 27 09:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102960 | 89868 | 13092 (270) | 4 | $-27322.78 | -4.2% |
| **+10¢** | 76101 | 60749 | 15352 (329) | 6 | $-26110.38 | -5.5% |
| **+15¢** | 63647 | 47153 | 16494 (412) | 7 | $-23317.84 | -5.8% |
| **+20¢** | 56619 | 39258 | 17361 (512) | 7 | $-21007.95 | -5.9% |
| **+10¢ (15¢ stop)** | 123887 | 123521 | 366 (219) | 0 | $-44052.15 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 09:24 | +10 stop | ZEC | DOWN | 0.70 | 0.45 | -2.83 |
| 12-27 09:24 | +5 | ZEC | DOWN | 0.70 | 0.78 | 0.52 |
| 12-27 09:23 | +10 stop | NEAR | UP | 0.54 | 0.70 | 1.27 |
| 12-27 09:23 | +10 stop | BNB | UP | 0.71 | 0.83 | 0.95 |
| 12-27 09:23 | +10 stop | ZEC | UP | 0.55 | 0.34 | -2.40 |
| 12-27 09:22 | +10 | NEAR | DOWN | 0.54 | open |  |
| 12-27 09:22 | +5 | NEAR | DOWN | 0.54 | open |  |
| 12-27 09:22 | +5 | ETH | UP | 0.66 | 0.72 | 0.29 |
| 12-27 09:21 | +10 stop | SOL | UP | 0.65 | 0.75 | 0.70 |
| 12-27 09:21 | +10 stop | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-27 09:21 | +10 | BTC | UP | 0.69 | 0.82 | 1.04 |
| 12-27 09:20 | +5 | ETH | UP | 0.59 | 0.64 | 0.16 |
| 12-27 09:20 | +10 stop | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-27 09:20 | +10 stop | NEAR | DOWN | 0.67 | 0.52 | -1.84 |
| 12-27 09:20 | +5 | NEAR | DOWN | 0.67 | 0.76 | 0.61 |
| 12-27 09:20 | +5 | ZEC | DOWN | 0.57 | 0.65 | 0.46 |
| 12-27 09:20 | +10 stop | ETH | DOWN | 0.49 | 0.33 | -1.94 |
| 12-27 09:20 | +20 | ETH | DOWN | 0.49 | open |  |
| 12-27 09:20 | +15 | ETH | DOWN | 0.49 | open |  |
| 12-27 09:20 | +10 | ETH | DOWN | 0.49 | open |  |
| 12-27 09:20 | +5 | ETH | DOWN | 0.49 | 0.58 | 0.54 |
| 12-27 09:20 | +10 stop | SOL | DOWN | 0.46 | 0.56 | 0.64 |
| 12-27 09:20 | +10 stop | BNB | DOWN | 0.64 | 0.48 | -1.95 |
| 12-27 09:20 | +10 | BNB | DOWN | 0.64 | open |  |
| 12-27 09:19 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-27 09:18 | +10 stop | XRP | UP | 0.61 | 0.75 | 1.09 |
| 12-27 09:18 | +5 | BTC | UP | 0.67 | 0.75 | 0.50 |
| 12-27 09:18 | +10 stop | DOGE | UP | 0.68 | 0.83 | 1.24 |
| 12-27 09:18 | +10 stop | HYPE | UP | 0.61 | 0.77 | 1.30 |
| 12-27 09:18 | +10 stop | NEAR | DOWN | 0.59 | 0.70 | 0.78 |
| 12-27 09:18 | +10 | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-27 09:18 | +5 | NEAR | DOWN | 0.61 | 0.70 | 0.58 |
| 12-27 09:18 | +5 | XRP | UP | 0.66 | 0.75 | 0.60 |
| 12-27 09:17 | +10 stop | HYPE | UP | 0.53 | 0.64 | 0.75 |
| 12-27 09:17 | +10 stop | BNB | DOWN | 0.53 | 0.64 | 0.75 |
| 12-27 09:17 | +20 | BNB | DOWN | 0.53 | open |  |
| 12-27 09:17 | +15 | BNB | DOWN | 0.53 | open |  |
| 12-27 09:17 | +10 | BNB | DOWN | 0.53 | 0.64 | 0.75 |
| 12-27 09:17 | +5 | BNB | DOWN | 0.53 | 0.60 | 0.35 |
| 12-27 09:17 | +10 stop | DOGE | DOWN | 0.53 | 0.33 | -2.34 |
