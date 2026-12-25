# Range-Scalp Bot

*Updated Fri Dec 25 08:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99762 | 87020 | 12742 (262) | 0 | $-26845.75 | -4.3% |
| **+10¢** | 73822 | 58906 | 14916 (319) | 0 | $-25518.49 | -5.5% |
| **+15¢** | 61780 | 45752 | 16028 (402) | 0 | $-22793.70 | -5.9% |
| **+20¢** | 54949 | 38084 | 16865 (498) | 0 | $-20571.13 | -6.0% |
| **+10¢ (15¢ stop)** | 120208 | 119853 | 355 (212) | 0 | $-43076.89 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 08:11 | +10 stop | ETH | DOWN | 0.63 | 0.47 | -1.95 |
| 12-25 08:11 | +10 stop | HYPE | UP | 0.64 | 0.74 | 0.69 |
| 12-25 08:10 | +10 stop | ETH | DOWN | 0.63 | 0.45 | -2.15 |
| 12-25 08:10 | +15 | ETH | DOWN | 0.64 | 0.92 | 2.57 |
| 12-25 08:10 | +10 | ETH | DOWN | 0.65 | 0.92 | 2.48 |
| 12-25 08:10 | +5 | ETH | DOWN | 0.66 | 0.92 | 2.38 |
| 12-25 08:09 | +10 stop | NEAR | UP | 0.68 | 0.80 | 0.92 |
| 12-25 08:08 | +10 stop | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-25 08:08 | +5 | SOL | DOWN | 0.70 | 0.79 | 0.63 |
| 12-25 08:07 | +10 stop | HYPE | UP | 0.65 | 0.78 | 1.01 |
| 12-25 08:07 | +10 stop | HYPE | DOWN | 0.43 | 0.56 | 0.94 |
| 12-25 08:06 | +10 stop | HYPE | UP | 0.60 | 0.37 | -2.64 |
| 12-25 08:05 | +10 stop | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-25 08:05 | +20 | BNB | UP | 0.70 | 0.94 | 2.21 |
| 12-25 08:05 | +15 | BNB | UP | 0.70 | 0.85 | 1.26 |
| 12-25 08:05 | +10 | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-25 08:05 | +5 | BNB | UP | 0.70 | 0.76 | 0.32 |
| 12-25 08:04 | +5 | DOGE | DOWN | 0.60 | 0.67 | 0.37 |
| 12-25 08:04 | +10 stop | ETH | DOWN | 0.58 | 0.72 | 1.07 |
| 12-25 08:04 | +10 | ETH | DOWN | 0.58 | 0.72 | 1.07 |
| 12-25 08:04 | +10 stop | HYPE | UP | 0.58 | 0.42 | -1.96 |
| 12-25 08:04 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-25 08:04 | +10 | BTC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-25 08:03 | +5 | BTC | DOWN | 0.63 | 0.69 | 0.28 |
| 12-25 08:03 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-25 08:03 | +5 | ETH | DOWN | 0.67 | 0.72 | 0.20 |
| 12-25 08:02 | +10 stop | ZEC | UP | 0.62 | 0.45 | -2.05 |
| 12-25 08:02 | +10 stop | XRP | UP | 0.62 | 0.26 | -3.91 |
| 12-25 08:02 | +5 | BTC | DOWN | 0.52 | 0.59 | 0.35 |
| 12-25 08:02 | +5 | ETH | DOWN | 0.51 | 0.58 | 0.34 |
| 12-25 08:02 | +5 | DOGE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-25 08:02 | +10 stop | NEAR | UP | 0.60 | 0.72 | 0.88 |
| 12-25 08:02 | +10 stop | ZEC | UP | 0.56 | 0.67 | 0.76 |
| 12-25 08:02 | +10 stop | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-25 08:02 | +20 | BTC | DOWN | 0.60 | 0.81 | 1.82 |
| 12-25 08:02 | +15 | BTC | DOWN | 0.58 | 0.75 | 1.38 |
| 12-25 08:02 | +10 | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-25 08:02 | +5 | BTC | DOWN | 0.58 | 0.64 | 0.25 |
| 12-25 08:02 | +10 stop | ETH | DOWN | 0.55 | 0.66 | 0.76 |
| 12-25 08:02 | +20 | ETH | DOWN | 0.55 | 0.92 | 3.46 |
