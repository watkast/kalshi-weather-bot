# Range-Scalp Bot

*Updated Fri Dec 18 09:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89724 | 78244 | 11480 (230) | 1 | $-24271.27 | -4.3% |
| **+10¢** | 66560 | 53140 | 13420 (286) | 1 | $-22825.90 | -5.5% |
| **+15¢** | 55723 | 41288 | 14435 (363) | 1 | $-20476.89 | -5.9% |
| **+20¢** | 49582 | 34405 | 15177 (446) | 1 | $-18409.00 | -5.9% |
| **+10¢ (15¢ stop)** | 108579 | 108274 | 305 (185) | 0 | $-39457.57 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 09:12 | +10 stop | HYPE | DOWN | 0.69 | 0.54 | -1.83 |
| 12-18 09:12 | +20 | HYPE | DOWN | 0.69 | open |  |
| 12-18 09:12 | +15 | HYPE | DOWN | 0.69 | open |  |
| 12-18 09:12 | +10 | HYPE | DOWN | 0.69 | open |  |
| 12-18 09:12 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-18 09:09 | +5 | HYPE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-18 09:08 | +10 stop | HYPE | DOWN | 0.59 | 0.77 | 1.50 |
| 12-18 09:07 | +10 stop | ZEC | DOWN | 0.55 | 0.65 | 0.66 |
| 12-18 09:06 | +10 stop | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-18 09:06 | +10 | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-18 09:06 | +5 | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-18 09:06 | +10 stop | ETH | DOWN | 0.61 | 0.73 | 0.89 |
| 12-18 09:06 | +10 stop | SOL | UP | 0.52 | 0.37 | -1.85 |
| 12-18 09:05 | +10 stop | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-18 09:05 | +10 | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-18 09:05 | +5 | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-18 09:05 | +10 stop | ZEC | UP | 0.59 | 0.43 | -1.95 |
| 12-18 09:04 | +10 stop | HYPE | UP | 0.65 | 0.40 | -2.83 |
| 12-18 09:04 | +10 stop | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-18 09:04 | +10 | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-18 09:04 | +5 | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-18 09:04 | +10 | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-18 09:04 | +5 | DOGE | DOWN | 0.70 | 0.79 | 0.63 |
| 12-18 09:04 | +5 | ETH | DOWN | 0.59 | 0.73 | 1.09 |
| 12-18 09:04 | +10 stop | ETH | DOWN | 0.60 | 0.40 | -2.34 |
| 12-18 09:04 | +15 | ETH | DOWN | 0.60 | 0.83 | 2.03 |
| 12-18 09:04 | +10 | ETH | DOWN | 0.60 | 0.73 | 0.99 |
| 12-18 09:04 | +5 | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 12-18 09:03 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-18 09:03 | +10 stop | ZEC | DOWN | 0.71 | 0.56 | -1.83 |
| 12-18 09:03 | +10 | ZEC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-18 09:03 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-18 09:03 | +5 | DOGE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-18 09:02 | +5 | ETH | DOWN | 0.53 | 0.60 | 0.35 |
| 12-18 09:02 | +5 | ZEC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-18 09:02 | +10 stop | HYPE | DOWN | 0.58 | 0.36 | -2.55 |
| 12-18 09:02 | +20 | HYPE | DOWN | 0.58 | 0.79 | 1.80 |
| 12-18 09:02 | +15 | HYPE | DOWN | 0.58 | 0.77 | 1.59 |
| 12-18 09:02 | +10 | HYPE | DOWN | 0.58 | 0.77 | 1.59 |
| 12-18 09:02 | +5 | HYPE | DOWN | 0.58 | 0.63 | 0.15 |
