# Range-Scalp Bot

*Updated Sun Dec 20 20:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93751 | 81776 | 11975 (246) | 1 | $-25173.36 | -4.3% |
| **+10¢** | 69485 | 55465 | 14020 (303) | 2 | $-23862.30 | -5.5% |
| **+15¢** | 58159 | 43081 | 15078 (385) | 2 | $-21378.71 | -5.9% |
| **+20¢** | 51721 | 35870 | 15851 (470) | 2 | $-19261.91 | -5.9% |
| **+10¢ (15¢ stop)** | 113299 | 112971 | 328 (198) | 0 | $-41019.28 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 20:54 | +10 stop | ZEC | DOWN | 0.70 | 0.48 | -2.53 |
| 12-20 20:49 | +10 stop | BNB | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 20:49 | +15 | BNB | DOWN | 0.65 | 0.85 | 1.75 |
| 12-20 20:49 | +10 | BNB | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 20:49 | +5 | BNB | DOWN | 0.65 | 0.79 | 1.12 |
| 12-20 20:49 | +10 stop | XRP | DOWN | 0.69 | 0.81 | 0.94 |
| 12-20 20:49 | +10 | XRP | DOWN | 0.69 | 0.81 | 0.94 |
| 12-20 20:49 | +5 | XRP | DOWN | 0.69 | 0.78 | 0.62 |
| 12-20 20:49 | +5 | ETH | DOWN | 0.67 | 0.77 | 0.71 |
| 12-20 20:49 | +10 stop | BTC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-20 20:49 | +20 | BTC | DOWN | 0.59 | 0.80 | 1.81 |
| 12-20 20:49 | +15 | BTC | DOWN | 0.59 | 0.80 | 1.81 |
| 12-20 20:49 | +10 | BTC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-20 20:49 | +5 | BTC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-20 20:48 | +10 stop | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-20 20:47 | +5 | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-20 20:47 | +5 | XRP | DOWN | 0.61 | 0.68 | 0.37 |
| 12-20 20:47 | +10 stop | ZEC | DOWN | 0.55 | 0.67 | 0.83 |
| 12-20 20:47 | +10 stop | BNB | DOWN | 0.54 | 0.64 | 0.65 |
| 12-20 20:47 | +20 | BNB | DOWN | 0.54 | 0.79 | 2.20 |
| 12-20 20:47 | +15 | BNB | DOWN | 0.54 | 0.71 | 1.37 |
| 12-20 20:47 | +10 | BNB | DOWN | 0.54 | 0.64 | 0.65 |
| 12-20 20:47 | +5 | BNB | DOWN | 0.54 | 0.59 | 0.15 |
| 12-20 20:46 | +5 | HYPE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-20 20:46 | +15 | NEAR | DOWN | 0.70 | 0.85 | 1.26 |
| 12-20 20:46 | +10 | NEAR | DOWN | 0.69 | 0.82 | 1.04 |
| 12-20 20:46 | +5 | NEAR | DOWN | 0.69 | 0.74 | 0.21 |
| 12-20 20:46 | +10 stop | HYPE | UP | 0.48 | 0.32 | -1.94 |
| 12-20 20:46 | +20 | HYPE | UP | 0.47 | open |  |
| 12-20 20:46 | +15 | HYPE | UP | 0.47 | open |  |
| 12-20 20:46 | +10 | HYPE | UP | 0.47 | open |  |
| 12-20 20:46 | +5 | HYPE | UP | 0.47 | 0.54 | 0.34 |
| 12-20 20:46 | +10 stop | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-20 20:46 | +20 | SOL | DOWN | 0.61 | 0.84 | 2.03 |
| 12-20 20:46 | +15 | SOL | DOWN | 0.61 | 0.79 | 1.51 |
| 12-20 20:46 | +10 | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-20 20:46 | +5 | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-20 20:46 | +10 stop | ETH | DOWN | 0.61 | 0.77 | 1.30 |
| 12-20 20:46 | +20 | ETH | DOWN | 0.62 | 0.83 | 1.84 |
| 12-20 20:46 | +15 | ETH | DOWN | 0.61 | 0.77 | 1.30 |
