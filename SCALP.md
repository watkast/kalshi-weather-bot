# Range-Scalp Bot

*Updated Thu Dec 10 00:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83513 | 72827 | 10686 (200) | 0 | $-22741.46 | -4.3% |
| **+10¢** | 62011 | 49502 | 12509 (252) | 1 | $-21546.84 | -5.5% |
| **+15¢** | 51938 | 38473 | 13465 (316) | 1 | $-19472.27 | -6.0% |
| **+20¢** | 46239 | 32076 | 14163 (391) | 1 | $-17605.92 | -6.1% |
| **+10¢ (15¢ stop)** | 101380 | 101110 | 270 (162) | 0 | $-37526.11 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 00:07 | +10 stop | ZEC | DOWN | 0.60 | 0.74 | 1.09 |
| 12-10 00:06 | +10 stop | NEAR | DOWN | 0.68 | 0.84 | 1.34 |
| 12-10 00:06 | +20 | NEAR | DOWN | 0.68 | 0.89 | 1.87 |
| 12-10 00:06 | +15 | NEAR | DOWN | 0.71 | 0.89 | 1.58 |
| 12-10 00:06 | +10 | NEAR | DOWN | 0.71 | 0.84 | 1.05 |
| 12-10 00:06 | +5 | NEAR | DOWN | 0.71 | 0.76 | 0.22 |
| 12-10 00:05 | +10 stop | ZEC | UP | 0.64 | 0.39 | -2.84 |
| 12-10 00:02 | +10 stop | ZEC | DOWN | 0.58 | 0.43 | -1.87 |
| 12-10 00:02 | +20 | ZEC | DOWN | 0.58 | 0.88 | 2.73 |
| 12-10 00:02 | +15 | ZEC | DOWN | 0.58 | 0.74 | 1.27 |
| 12-10 00:02 | +10 | ZEC | DOWN | 0.58 | 0.74 | 1.28 |
| 12-10 00:02 | +5 | ZEC | DOWN | 0.58 | 0.74 | 1.24 |
| 12-10 00:02 | +5 | XRP | DOWN | 0.62 | 0.76 | 1.10 |
| 12-10 00:01 | +5 | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 12-10 00:01 | +5 | BNB | DOWN | 0.71 | 0.85 | 1.16 |
| 12-10 00:01 | +10 stop | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-10 00:01 | +20 | HYPE | DOWN | 0.68 | 0.91 | 2.03 |
| 12-10 00:01 | +15 | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-10 00:01 | +10 | HYPE | DOWN | 0.70 | 0.84 | 1.15 |
| 12-10 00:01 | +5 | HYPE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-10 00:01 | +10 stop | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-10 00:01 | +20 | ETH | DOWN | 0.71 | 0.94 | 2.05 |
| 12-10 00:01 | +10 stop | XRP | DOWN | 0.58 | 0.76 | 1.48 |
| 12-10 00:01 | +20 | XRP | DOWN | 0.58 | 0.80 | 1.89 |
| 12-10 00:01 | +15 | XRP | DOWN | 0.58 | 0.76 | 1.48 |
| 12-10 00:01 | +10 | XRP | DOWN | 0.58 | 0.76 | 1.48 |
| 12-10 00:01 | +5 | XRP | DOWN | 0.58 | 0.64 | 0.24 |
| 12-10 00:01 | +15 | ETH | DOWN | 0.71 | 0.87 | 1.38 |
| 12-10 00:01 | +10 | ETH | DOWN | 0.70 | 0.87 | 1.47 |
| 12-10 00:01 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-10 00:01 | +10 stop | NEAR | DOWN | 0.61 | 0.81 | 1.72 |
| 12-10 00:01 | +20 | NEAR | DOWN | 0.61 | 0.81 | 1.72 |
| 12-10 00:01 | +15 | NEAR | DOWN | 0.61 | 0.81 | 1.72 |
| 12-10 00:01 | +10 | NEAR | DOWN | 0.61 | 0.81 | 1.72 |
| 12-10 00:01 | +5 | NEAR | DOWN | 0.61 | 0.67 | 0.27 |
| 12-10 00:01 | +10 stop | BNB | DOWN | 0.67 | 0.85 | 1.55 |
| 12-10 00:01 | +20 | BNB | DOWN | 0.67 | 0.87 | 1.76 |
| 12-10 00:01 | +15 | BNB | DOWN | 0.67 | 0.85 | 1.58 |
| 12-10 00:01 | +10 | BNB | DOWN | 0.66 | 0.85 | 1.65 |
| 12-10 00:01 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
