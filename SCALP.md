# Range-Scalp Bot

*Updated Sat Dec 26 11:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101530 | 88606 | 12924 (268) | 3 | $-27000.02 | -4.2% |
| **+10¢** | 75071 | 59922 | 15149 (327) | 2 | $-25763.01 | -5.5% |
| **+15¢** | 62794 | 46513 | 16281 (410) | 2 | $-23045.61 | -5.9% |
| **+20¢** | 55861 | 38720 | 17141 (509) | 2 | $-20798.66 | -5.9% |
| **+10¢ (15¢ stop)** | 122217 | 121851 | 366 (219) | 0 | $-43559.95 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 11:14 | +10 stop | DOGE | UP | 0.03 | 0.59 | 5.39 |
| 12-26 11:14 | +5 | DOGE | UP | 0.04 | 0.59 | 5.35 |
| 12-26 11:12 | +5 | ZEC | DOWN | 0.52 | 0.65 | 0.96 |
| 12-26 11:12 | +10 stop | SOL | UP | 0.63 | 0.35 | -3.13 |
| 12-26 11:11 | +5 | BTC | UP | 0.64 | 0.72 | 0.48 |
| 12-26 11:11 | +10 stop | ZEC | DOWN | 0.62 | 0.38 | -2.74 |
| 12-26 11:11 | +10 | ZEC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-26 11:11 | +5 | ZEC | DOWN | 0.63 | 0.69 | 0.28 |
| 12-26 11:11 | +10 stop | HYPE | UP | 0.69 | 0.46 | -2.63 |
| 12-26 11:11 | +5 | HYPE | UP | 0.68 | open |  |
| 12-26 11:09 | +10 stop | BTC | UP | 0.54 | 0.66 | 0.86 |
| 12-26 11:09 | +10 | BTC | UP | 0.54 | 0.66 | 0.86 |
| 12-26 11:09 | +5 | BTC | UP | 0.54 | 0.59 | 0.15 |
| 12-26 11:09 | +10 stop | HYPE | DOWN | 0.50 | 0.62 | 0.85 |
| 12-26 11:09 | +5 | HYPE | DOWN | 0.50 | 0.62 | 0.85 |
| 12-26 11:08 | +5 | DOGE | UP | 0.70 | 0.78 | 0.52 |
| 12-26 11:07 | +10 stop | XRP | UP | 0.63 | 0.73 | 0.69 |
| 12-26 11:07 | +5 | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-26 11:07 | +5 | BTC | UP | 0.55 | 0.61 | 0.25 |
| 12-26 11:06 | +10 stop | ZEC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-26 11:06 | +10 | ZEC | DOWN | 0.65 | 0.76 | 0.81 |
| 12-26 11:06 | +10 stop | ETH | UP | 0.66 | 0.77 | 0.81 |
| 12-26 11:06 | +5 | ZEC | DOWN | 0.65 | 0.72 | 0.39 |
| 12-26 11:06 | +5 | DOGE | UP | 0.64 | 0.69 | 0.18 |
| 12-26 11:06 | +10 stop | SOL | UP | 0.58 | 0.42 | -1.96 |
| 12-26 11:06 | +10 stop | XRP | UP | 0.52 | 0.66 | 1.06 |
| 12-26 11:06 | +10 stop | BTC | UP | 0.49 | 0.61 | 0.85 |
| 12-26 11:06 | +10 | BTC | UP | 0.49 | 0.61 | 0.85 |
| 12-26 11:06 | +5 | BTC | UP | 0.49 | 0.54 | 0.14 |
| 12-26 11:06 | +10 stop | DOGE | UP | 0.61 | 0.78 | 1.40 |
| 12-26 11:06 | +5 | DOGE | UP | 0.61 | 0.68 | 0.37 |
| 12-26 11:06 | +10 stop | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 12-26 11:06 | +10 | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 12-26 11:06 | +5 | NEAR | DOWN | 0.60 | 0.69 | 0.58 |
| 12-26 11:06 | +10 stop | ZEC | DOWN | 0.48 | 0.63 | 1.16 |
| 12-26 11:06 | +10 | ZEC | DOWN | 0.48 | 0.63 | 1.16 |
| 12-26 11:06 | +5 | ZEC | DOWN | 0.48 | 0.54 | 0.25 |
| 12-26 11:05 | +5 | DOGE | DOWN | 0.49 | 0.69 | 1.67 |
| 12-26 11:05 | +10 stop | SOL | DOWN | 0.65 | 0.44 | -2.44 |
| 12-26 11:04 | +5 | BNB | UP | 0.60 | 0.72 | 0.88 |
