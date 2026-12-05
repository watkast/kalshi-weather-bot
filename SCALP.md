# Range-Scalp Bot

*Updated Sat Dec 05 22:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79808 | 69592 | 10216 (183) | 0 | $-21798.81 | -4.3% |
| **+10¢** | 59352 | 47390 | 11962 (229) | 0 | $-20671.64 | -5.5% |
| **+15¢** | 49721 | 36850 | 12871 (290) | 0 | $-18588.77 | -6.0% |
| **+20¢** | 44268 | 30724 | 13544 (364) | 0 | $-16842.01 | -6.1% |
| **+10¢ (15¢ stop)** | 97016 | 96774 | 242 (145) | 0 | $-35929.52 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 22:47 | +5 | SOL | DOWN | 0.71 | 0.76 | 0.23 |
| 12-05 22:46 | +10 stop | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-05 22:46 | +20 | ZEC | DOWN | 0.69 | 0.92 | 2.09 |
| 12-05 22:46 | +15 | ZEC | DOWN | 0.69 | 0.86 | 1.46 |
| 12-05 22:46 | +10 | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-05 22:46 | +5 | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-05 22:46 | +10 stop | BTC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-05 22:46 | +20 | BTC | DOWN | 0.61 | 0.83 | 1.93 |
| 12-05 22:46 | +15 | BTC | DOWN | 0.61 | 0.83 | 1.93 |
| 12-05 22:46 | +10 | BTC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-05 22:46 | +5 | BTC | DOWN | 0.61 | 0.70 | 0.58 |
| 12-05 22:46 | +10 stop | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-05 22:46 | +20 | BNB | DOWN | 0.66 | 0.87 | 1.86 |
| 12-05 22:46 | +15 | BNB | DOWN | 0.66 | 0.84 | 1.54 |
| 12-05 22:46 | +10 | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-05 22:46 | +5 | BNB | DOWN | 0.66 | 0.75 | 0.60 |
| 12-05 22:46 | +10 stop | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-05 22:46 | +20 | NEAR | DOWN | 0.67 | 0.88 | 1.86 |
| 12-05 22:46 | +15 | NEAR | DOWN | 0.67 | 0.82 | 1.23 |
| 12-05 22:46 | +10 | NEAR | DOWN | 0.67 | 0.78 | 0.81 |
| 12-05 22:46 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 12-05 22:46 | +10 stop | XRP | DOWN | 0.63 | 0.74 | 0.79 |
| 12-05 22:46 | +20 | XRP | DOWN | 0.64 | 0.85 | 1.86 |
| 12-05 22:46 | +15 | XRP | DOWN | 0.64 | 0.80 | 1.33 |
| 12-05 22:46 | +10 | XRP | DOWN | 0.64 | 0.74 | 0.71 |
| 12-05 22:46 | +5 | XRP | DOWN | 0.64 | 0.74 | 0.71 |
| 12-05 22:46 | +10 stop | DOGE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-05 22:46 | +20 | DOGE | DOWN | 0.60 | 0.82 | 1.92 |
| 12-05 22:46 | +15 | DOGE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-05 22:46 | +10 | DOGE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-05 22:46 | +5 | DOGE | DOWN | 0.61 | 0.69 | 0.48 |
| 12-05 22:46 | +10 stop | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-05 22:46 | +20 | SOL | DOWN | 0.55 | 0.76 | 1.79 |
| 12-05 22:46 | +15 | SOL | DOWN | 0.55 | 0.72 | 1.37 |
| 12-05 22:46 | +10 | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-05 22:46 | +5 | SOL | DOWN | 0.55 | 0.62 | 0.35 |
| 12-05 22:46 | +10 stop | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 12-05 22:46 | +20 | ETH | DOWN | 0.62 | 0.84 | 1.93 |
| 12-05 22:46 | +15 | ETH | DOWN | 0.63 | 0.84 | 1.83 |
| 12-05 22:46 | +10 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
