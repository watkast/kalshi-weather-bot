# Range-Scalp Bot

*Updated Wed Dec 23 22:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97873 | 85374 | 12499 (251) | 2 | $-26402.61 | -4.3% |
| **+10¢** | 72439 | 57811 | 14628 (307) | 2 | $-25054.63 | -5.5% |
| **+15¢** | 60645 | 44915 | 15730 (391) | 3 | $-22419.55 | -5.9% |
| **+20¢** | 53928 | 37385 | 16543 (483) | 4 | $-20199.24 | -6.0% |
| **+10¢ (15¢ stop)** | 118067 | 117725 | 342 (203) | 1 | $-42492.55 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 22:38 | +10 stop | NEAR | DOWN | 0.60 | 0.70 | 0.68 |
| 12-23 22:36 | +10 stop | HYPE | UP | 0.69 | open |  |
| 12-23 22:36 | +10 stop | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 22:36 | +10 | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 22:36 | +5 | ZEC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-23 22:35 | +5 | NEAR | DOWN | 0.71 | open |  |
| 12-23 22:34 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-23 22:34 | +5 | ZEC | DOWN | 0.71 | 0.80 | 0.63 |
| 12-23 22:34 | +10 stop | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-23 22:34 | +20 | ETH | DOWN | 0.68 | 0.88 | 1.76 |
| 12-23 22:34 | +15 | ETH | DOWN | 0.68 | 0.88 | 1.76 |
| 12-23 22:34 | +10 | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-23 22:34 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-23 22:33 | +10 stop | HYPE | DOWN | 0.64 | 0.47 | -2.04 |
| 12-23 22:33 | +10 | HYPE | DOWN | 0.62 | open |  |
| 12-23 22:33 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-23 22:33 | +10 | NEAR | DOWN | 0.64 | open |  |
| 12-23 22:33 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-23 22:33 | +10 stop | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-23 22:33 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-23 22:33 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-23 22:33 | +10 | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-23 22:33 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-23 22:30 | +10 stop | HYPE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 22:30 | +20 | HYPE | DOWN | 0.67 | open |  |
| 12-23 22:30 | +15 | HYPE | DOWN | 0.67 | open |  |
| 12-23 22:30 | +10 | HYPE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-23 22:30 | +5 | HYPE | DOWN | 0.67 | 0.72 | 0.19 |
| 12-23 22:30 | +10 stop | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-23 22:30 | +20 | SOL | DOWN | 0.70 | 0.90 | 1.82 |
| 12-23 22:30 | +15 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-23 22:30 | +10 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-23 22:30 | +5 | SOL | DOWN | 0.70 | 0.75 | 0.21 |
| 12-23 22:30 | +10 stop | NEAR | DOWN | 0.69 | 0.50 | -2.23 |
| 12-23 22:30 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-23 22:30 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-23 22:30 | +10 | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-23 22:30 | +5 | NEAR | DOWN | 0.68 | 0.74 | 0.30 |
| 12-23 22:30 | +10 stop | ZEC | DOWN | 0.69 | 0.53 | -1.93 |
| 12-23 22:30 | +20 | ZEC | DOWN | 0.69 | open |  |
