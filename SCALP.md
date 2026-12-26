# Range-Scalp Bot

*Updated Sat Dec 26 19:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101934 | 88957 | 12977 (268) | 0 | $-27143.82 | -4.2% |
| **+10¢** | 75375 | 60168 | 15207 (327) | 0 | $-25864.59 | -5.5% |
| **+15¢** | 63050 | 46711 | 16339 (410) | 0 | $-23103.81 | -5.8% |
| **+20¢** | 56091 | 38890 | 17201 (509) | 0 | $-20827.03 | -5.9% |
| **+10¢ (15¢ stop)** | 122706 | 122340 | 366 (219) | 0 | $-43683.57 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 19:02 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-26 19:02 | +20 | HYPE | DOWN | 0.64 | 0.92 | 2.59 |
| 12-26 19:02 | +15 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-26 19:02 | +10 | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-26 19:02 | +5 | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-26 19:01 | +10 stop | ETH | DOWN | 0.66 | 0.77 | 0.81 |
| 12-26 19:01 | +20 | ETH | DOWN | 0.66 | 0.92 | 2.37 |
| 12-26 19:01 | +15 | ETH | DOWN | 0.66 | 0.92 | 2.37 |
| 12-26 19:01 | +10 | ETH | DOWN | 0.66 | 0.77 | 0.81 |
| 12-26 19:01 | +5 | ETH | DOWN | 0.66 | 0.73 | 0.40 |
| 12-26 19:01 | +10 stop | NEAR | DOWN | 0.56 | 0.75 | 1.58 |
| 12-26 19:01 | +20 | NEAR | DOWN | 0.56 | 0.84 | 2.52 |
| 12-26 19:01 | +15 | NEAR | DOWN | 0.56 | 0.75 | 1.58 |
| 12-26 19:01 | +10 | NEAR | DOWN | 0.56 | 0.75 | 1.58 |
| 12-26 19:01 | +5 | NEAR | DOWN | 0.57 | 0.64 | 0.35 |
| 12-26 19:00 | +10 stop | BTC | DOWN | 0.70 | 0.55 | -1.83 |
| 12-26 19:00 | +20 | BTC | DOWN | 0.69 | 0.92 | 2.13 |
| 12-26 19:00 | +15 | BTC | DOWN | 0.69 | 0.87 | 1.57 |
| 12-26 19:00 | +10 | BTC | DOWN | 0.70 | 0.83 | 1.05 |
| 12-26 19:00 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-26 19:00 | +10 stop | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-26 19:00 | +20 | DOGE | DOWN | 0.71 | 0.92 | 1.90 |
| 12-26 19:00 | +15 | DOGE | DOWN | 0.71 | 0.92 | 1.90 |
| 12-26 19:00 | +10 | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-26 19:00 | +5 | DOGE | DOWN | 0.71 | 0.83 | 0.95 |
| 12-26 18:54 | +10 stop | HYPE | DOWN | 0.49 | 0.27 | -2.52 |
| 12-26 18:54 | +10 stop | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-26 18:54 | +20 | XRP | DOWN | 0.70 | 0.92 | 1.97 |
| 12-26 18:54 | +15 | XRP | DOWN | 0.70 | 0.89 | 1.68 |
| 12-26 18:54 | +10 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-26 18:54 | +5 | XRP | DOWN | 0.71 | 0.80 | 0.63 |
| 12-26 18:52 | +10 stop | HYPE | DOWN | 0.63 | 0.47 | -1.95 |
| 12-26 18:50 | +10 stop | ZEC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-26 18:50 | +10 | ZEC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-26 18:50 | +10 stop | HYPE | UP | 0.62 | 0.37 | -2.84 |
| 12-26 18:48 | +5 | DOGE | DOWN | 0.68 | 0.76 | 0.51 |
| 12-26 18:46 | +5 | ZEC | UP | 0.57 | no | -5.88 |
| 12-26 18:45 | +10 stop | BNB | DOWN | 0.68 | 0.78 | 0.74 |
| 12-26 18:45 | +20 | BNB | DOWN | 0.68 | 0.88 | 1.79 |
| 12-26 18:45 | +15 | BNB | DOWN | 0.68 | 0.86 | 1.57 |
