# Range-Scalp Bot

*Updated Sun Dec 20 22:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93876 | 81889 | 11987 (246) | 3 | $-25178.90 | -4.3% |
| **+10¢** | 69570 | 55539 | 14031 (303) | 6 | $-23846.54 | -5.5% |
| **+15¢** | 58221 | 43132 | 15089 (385) | 6 | $-21355.77 | -5.8% |
| **+20¢** | 51778 | 35915 | 15863 (470) | 6 | $-19232.74 | -5.9% |
| **+10¢ (15¢ stop)** | 113452 | 113124 | 328 (198) | 0 | $-41108.47 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 22:27 | +10 stop | ZEC | UP | 0.66 | 0.40 | -2.93 |
| 12-20 22:27 | +20 | ZEC | UP | 0.66 | open |  |
| 12-20 22:27 | +15 | ZEC | UP | 0.66 | open |  |
| 12-20 22:27 | +10 | ZEC | UP | 0.67 | open |  |
| 12-20 22:27 | +5 | ZEC | UP | 0.67 | open |  |
| 12-20 22:26 | +10 stop | XRP | DOWN | 0.67 | 0.37 | -3.33 |
| 12-20 22:26 | +10 stop | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 12-20 22:26 | +5 | XRP | DOWN | 0.69 | 0.78 | 0.62 |
| 12-20 22:24 | +10 stop | BNB | DOWN | 0.67 | 0.49 | -2.14 |
| 12-20 22:24 | +10 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-20 22:24 | +5 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-20 22:24 | +10 stop | BTC | DOWN | 0.60 | 0.80 | 1.71 |
| 12-20 22:24 | +10 stop | DOGE | UP | 0.68 | 0.52 | -1.94 |
| 12-20 22:24 | +10 | DOGE | UP | 0.68 | open |  |
| 12-20 22:24 | +5 | DOGE | UP | 0.67 | 0.76 | 0.61 |
| 12-20 22:24 | +10 stop | SOL | UP | 0.60 | 0.37 | -2.64 |
| 12-20 22:24 | +10 stop | ETH | DOWN | 0.69 | 0.81 | 0.94 |
| 12-20 22:23 | +5 | ETH | DOWN | 0.62 | 0.68 | 0.27 |
| 12-20 22:23 | +5 | BNB | DOWN | 0.59 | 0.67 | 0.48 |
| 12-20 22:22 | +10 stop | XRP | UP | 0.56 | 0.40 | -1.95 |
| 12-20 22:22 | +10 stop | BNB | DOWN | 0.57 | 0.67 | 0.66 |
| 12-20 22:22 | +10 | BNB | DOWN | 0.57 | 0.67 | 0.66 |
| 12-20 22:22 | +5 | BNB | DOWN | 0.57 | 0.64 | 0.35 |
| 12-20 22:22 | +5 | ETH | DOWN | 0.56 | 0.66 | 0.66 |
| 12-20 22:22 | +10 stop | ETH | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 22:22 | +5 | ETH | DOWN | 0.58 | 0.66 | 0.46 |
| 12-20 22:22 | +10 stop | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-20 22:21 | +10 stop | HYPE | DOWN | 0.60 | 0.79 | 1.61 |
| 12-20 22:21 | +10 stop | HYPE | UP | 0.40 | 0.55 | 1.15 |
| 12-20 22:20 | +5 | SOL | DOWN | 0.62 | 0.76 | 1.10 |
| 12-20 22:19 | +10 stop | NEAR | UP | 0.56 | 0.37 | -2.25 |
| 12-20 22:19 | +20 | BNB | DOWN | 0.68 | 0.95 | 2.55 |
| 12-20 22:19 | +5 | BNB | DOWN | 0.68 | 0.74 | 0.30 |
| 12-20 22:19 | +10 stop | DOGE | DOWN | 0.52 | 0.35 | -2.04 |
| 12-20 22:19 | +5 | ETH | DOWN | 0.65 | 0.72 | 0.39 |
| 12-20 22:18 | +10 stop | BTC | DOWN | 0.66 | 0.47 | -2.24 |
| 12-20 22:18 | +10 | BTC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-20 22:18 | +5 | BTC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-20 22:18 | +10 stop | XRP | DOWN | 0.63 | 0.41 | -2.54 |
| 12-20 22:17 | +15 | BNB | DOWN | 0.66 | 0.86 | 1.75 |
