# Range-Scalp Bot

*Updated Thu Dec 03 22:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78139 | 68145 | 9994 (176) | 2 | $-21265.22 | -4.3% |
| **+10¢** | 58128 | 46440 | 11688 (223) | 2 | $-20024.25 | -5.5% |
| **+15¢** | 48692 | 36105 | 12587 (284) | 2 | $-18034.77 | -5.9% |
| **+20¢** | 43331 | 30085 | 13246 (355) | 2 | $-16358.85 | -6.0% |
| **+10¢ (15¢ stop)** | 95140 | 94907 | 233 (138) | 0 | $-35421.93 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 22:49 | +10 stop | DOGE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-03 22:49 | +5 | BNB | DOWN | 0.69 | 0.76 | 0.42 |
| 12-03 22:48 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-03 22:48 | +5 | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-03 22:48 | +5 | BNB | DOWN | 0.57 | 0.63 | 0.25 |
| 12-03 22:47 | +10 stop | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-03 22:47 | +20 | XRP | DOWN | 0.64 | 0.87 | 2.05 |
| 12-03 22:47 | +15 | XRP | DOWN | 0.64 | 0.87 | 2.05 |
| 12-03 22:47 | +10 | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-03 22:47 | +5 | XRP | DOWN | 0.63 | 0.71 | 0.48 |
| 12-03 22:47 | +10 stop | HYPE | DOWN | 0.61 | 0.73 | 0.89 |
| 12-03 22:47 | +20 | HYPE | DOWN | 0.61 | 0.81 | 1.72 |
| 12-03 22:47 | +15 | HYPE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-03 22:47 | +10 | HYPE | DOWN | 0.61 | 0.73 | 0.89 |
| 12-03 22:47 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-03 22:47 | +10 stop | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 12-03 22:47 | +20 | SOL | DOWN | 0.61 | 0.84 | 2.03 |
| 12-03 22:47 | +15 | SOL | DOWN | 0.61 | 0.76 | 1.20 |
| 12-03 22:47 | +10 | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 12-03 22:47 | +5 | SOL | DOWN | 0.61 | 0.68 | 0.37 |
| 12-03 22:47 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-03 22:47 | +20 | BTC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-03 22:47 | +15 | BTC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-03 22:47 | +10 | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-03 22:47 | +5 | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-03 22:47 | +10 stop | ETH | DOWN | 0.63 | 0.76 | 1.00 |
| 12-03 22:47 | +20 | ETH | DOWN | 0.63 | 0.84 | 1.83 |
| 12-03 22:47 | +15 | ETH | DOWN | 0.63 | 0.80 | 1.41 |
| 12-03 22:47 | +10 | ETH | DOWN | 0.63 | 0.76 | 1.00 |
| 12-03 22:47 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-03 22:47 | +10 stop | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 12-03 22:47 | +20 | BNB | DOWN | 0.60 | 0.80 | 1.71 |
| 12-03 22:47 | +15 | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 12-03 22:47 | +10 | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 12-03 22:47 | +5 | BNB | DOWN | 0.60 | 0.68 | 0.47 |
| 12-03 22:47 | +10 stop | ZEC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-03 22:47 | +20 | ZEC | DOWN | 0.60 | 0.84 | 2.13 |
| 12-03 22:47 | +15 | ZEC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-03 22:47 | +10 | ZEC | DOWN | 0.60 | 0.75 | 1.19 |
| 12-03 22:47 | +5 | ZEC | DOWN | 0.59 | 0.64 | 0.16 |
